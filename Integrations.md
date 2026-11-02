# Integrations

EverNifeCore hooks into the common server plugins so your code can talk to economy, placeholders, world
editing and land protection through one stable API - without hard-depending on any of them. Each
integration is optional: when the target plugin is missing, the integration degrades quietly rather than
crashing.

## Economy - Vault and VaultUnlocked

`VaultIntegration` (Bukkit) and `HyVaultIntegration` (Hytale) find whatever economy the server has and
register it as an `IEconomyProvider`. Bukkit prefers **VaultUnlocked**
(`net.milkbowl.vault2.economy.Economy`, "V2") and falls back to classic **Vault**
(`net.milkbowl.vault.economy.Economy`, "V1"); Hytale only has VaultUnlocked.

That provider is the internal bridge behind the `money` currency. Your code never sees any of it - it
talks to `Currencies.money()` (or `FCEcoUtil`, the one-liner facade over it):

```java
import br.com.finalcraft.evernifecore.economy.Currencies;
import br.com.finalcraft.evernifecore.economy.CurrencyOwner;

EcoResponse paid = Currencies.money().take(CurrencyOwner.player(player.getUniqueId()), price, caller);
if (!paid.warnIfInsufficient(player)) {
    return; // the player already got the localized "not enough money" message
}
```

`Currency`, `CurrencyOwner`, the rules every currency keeps and what happens on a server without
economy (nothing throws: a move answers `UNAVAILABLE`) are on **[Economy](Economy)**.

## Permissions

Permission checks use standard Bukkit permissions (`player.hasPermission(...)`), which most permission
plugins - LuckPerms, PermissionsEx, GroupManager - implement transparently. For reading a player's
LuckPerms **meta** values, the optional `LuckPermsIntegration` helper
(`br.com.finalcraft.evernifecore.integration.LuckPermsIntegration`) wraps the LuckPerms API:

```java
String prefix = LuckPermsIntegration.getMetaValue(uuid, "prefix");
```

It calls the LuckPerms API directly, so it must only be used when LuckPerms is present (the API throws if
it is not installed).

## PlaceholderAPI

`McPAPIIntegration` both **resolves** placeholders and **registers** your plugin's own. Resolution is
null-safe on the plugin's presence:

```java
import br.com.finalcraft.evernifecore.minecraft.integration.placeholders.McPAPIIntegration;

String text = McPAPIIntegration.parse(fPlayer, "Hello %player_name%, balance %vault_eco_balance%");
```

`parse` resolves PAPI placeholders when PlaceholderAPI is installed, then applies color codes either way.
**When PAPI is absent, the text is still color-translated and returned with the `%...%` tokens left
intact** - no exception. Registering your own placeholder namespace is done through
`createPlaceholderIntegration(...)`, which detects legacy vs. modern PAPI and registers the appropriate
expansion for you. See [Placeholders](Placeholders) for the replacer side of the same system.

## WorldEdit

WorldEdit is reached through `WEPlatform` - ask `WEPlatform.isPresent()` first; `getInstance()` throws without it.
Its adapter matches the installed generation (WorldEdit 6 up to 1.12, WorldEdit 7 after).
`FCBlockArrayClipboard.paste(world, to, pasteAir, copyEntities, transform)` pastes through WorldEdit's own
`ClipboardHolder` and returns the `EditSession`, so `editSession.undo(...)` takes the paste back. Formats are
`.schematic` (both generations) and `.schem` (WorldEdit 7), picked per file by `getClipboardManager().getFormat(file)`.
`WEPlatform.adaptWorld(world)` is the WorldEdit world every copy, paste and restore of the core works on - pass it to
WorldEdit yourself (an `EditSession` for an undo) so you work on the same one.

**1.7.10 needs WorldEdit Forge in `mods/`.** On Crucible the WorldEdit 6 plugin loads without its NMS adapter, and its
world reads and writes no tile entity data: a copy, a paste or a region snapshot keeps the chest and loses its items,
keeps the sign and loses its text, with no error. Install [WorldEdit Forge](https://github.com/GTNewHorizons/worldedit-gtnh)
(`worldedit-gtnh`) in `mods/` next to the plugin, as Crucible's maintainers advise; `adaptWorld` then answers the mod's
world, which carries that data. With the plugin and without the mod the core logs one warning at boot naming the mod.
Other versions, 1.12.2 included, keep the plugin's world.
The version-specific WorldGuard compatibility lives separately - see [Version Compatibility](Version-Compatibility).

### Region terrain

`RegionManager.getTerrain()` is the `RegionTerrain` of one owner's regions: two ways to put a region's ground back,
neither of which takes part in protection.

- **The journal.** `track(region[, TrackChangesSettings])` turns the `track-changes` core flag on. The core then keeps
  the original state of every position changed inside it - the first change wins - but only for a change that
  happened: on Bukkit a `MONITOR` listener (`ignoreCancelled = true`) records breaks, places, the blocks an explosion
  destroys, and armor stands and hanging entities broken; on Hytale a System ordered after the deciding one records
  breaks, hits and places (blocks, and with `nbt` their block entity - a chest's items - but no entities). Fire, fluids and pistons are not recorded.
  `restoreJournal(region, blocksPerTick)` puts it back in reverse order, a budget per tick on the world thread; what a
  stop leaves undone stays in the journal. `TrackChangesSettings` choose `persistence` (`MEMORY`, the default, or
  `DISK`: `<owner data>/regions/terrain/<region>/journal.json`) and the content (`blocks`, `nbt`, `entities`, all on).
- **Snapshots.** `snapshot(region[, TerrainContent])` saves the region's bounding box as
  `<owner data>/regions/terrain/<region>/<stamp>.<ext>`, keeping the `getSnapshotRetention()` newest (3 unless set).
  On Bukkit it is a WorldEdit `.schem` (`.schematic` on WorldEdit 6) plus a `.entities` file beside it, with the tile
  entities' data left out when `nbt` is off (on 1.7.10 that data is kept only with WorldEdit Forge, above); without WorldEdit it fails, naming WorldEdit and the journal (listing
  still works). On Hytale it is a `.prefab.json` written by the server's `PrefabStore` with the box's prefab-copyable
  entities and, only while `nbt` is on, each block's entity (a chest's items), its corners in a `.box` file (a prefab keeps no world position). Every snapshot has a `.version` file with
  the game version that took it (`ITerrainAccess.getGameVersion()`).
  `restoreSnapshot(region, index, blocksPerTick)` puts the `index`-th newest back block by block, never one paste in
  one tick, and refuses a snapshot taken on another game version. The file holds the bounding box, but the restore
  puts back only the blocks and entities the region's shape holds: a polygon leaves the corners of its box as they
  are. It completes with the blocks it wrote.

Both post a `RegionTerrainEvent` (`SNAPSHOT`, `RESTORE_START`, `RESTORE_TICK`, `RESTORE_END`; `isJournal()` tells which):
`getNanos()` is how long the snapshot's write or one restore tick took on the world thread, `getBlocks()` what that tick
put back. A restore runs its first tick at once and each next one through `IPlatform.runOnWorldThreadNextTick`, so
`blocksPerTick` is a real per-tick budget. Blocks are
read and written through `IPlatform.getTerrainAccess()` (`ITerrainAccess`); the test engine answers it with
`TestTerrain`. A captured state is opaque and belongs to the server version that captured it.

**Reading a player's selection.** `McWorldEditSelectionBridge.selectionOf(Player)` returns the player's WorldEdit
selection in the world they stand in as a region `Shape` - a polygonal selection keeps its Y span, any other
selection (cuboid, sphere, cylinder, convex) is the box of its extremes - or `null` without WorldEdit or while the
selection is incomplete. It works on WorldEdit 6 and 7; what to do with the shape (create a region, seed a
selection) is the calling plugin's choice:

```java
Shape shape = McWorldEditSelectionBridge.selectionOf(player);
if (shape != null) {
    manager.create(name, player.getWorld().getName(), shape);
}
```

`WEPlatform`, the version adapter behind it, never fails to load without WorldEdit: check
`WEPlatform.isPresent()` before `WEPlatform.getInstance()`, which throws `IllegalStateException` when the plugin
is missing.

## Land protection

`ProtectionAll` aggregates every supported land-protection plugin behind the `ProtectionHandler`
interface, so a single call answers "can this player act here?" regardless of which plugin is installed:

```java
import br.com.finalcraft.evernifecore.minecraft.protection.ProtectionAll;

ProtectionHandler protection = ProtectionAll.getInstance();
if (protection.canBuild(player, location)) {
    // place the block
}
```

`ProtectionHandler` covers `canBuild`, `canBreak`, `canInteract`, `canAttack`, `canUseAoE`, and the
region-wide `canBuildOnRegion` / `canBreakOnRegion`. The bundled handlers are:

| Plugin | Handler |
|---|---|
| WorldGuard | `WorldGuardHandler` (with per-version compatibility wrappers) |
| GriefDefender | `GriefDefenderHandler` |
| GriefPreventionPlus | `GriefPreventionPlusHandler` |
| EverNifeCore regions | `McRegionProtectionHandler` (named `EverNifeCore`) |

**Registration.** `ProtectionAll` is a registry of handlers, each owned by a plugin. A bundled handler is
registered when its protection plugin enables - before or after EverNifeCore - and leaves when that plugin
disables. EverNifeCore registers `McRegionProtectionHandler` for its own regions, which answers from the
region flags (an area check samples the center and the eight corners). A plugin adds its own the same way:

```java
ProtectionAll.getInstance().register(ecPluginData, new MyClaimsHandler());
```

Registering the same instance twice is one registration. When a plugin disables, every handler it
registered goes with it (`ProtectionAll.getInstance().unregisterAll(ecPluginData)` runs from the core's
disable hook); `unregister(handler)` removes one earlier. `getProtectionHandlers()` is an unmodifiable
snapshot in registration order.

**Degradation.** Each check is the **AND** of the registered handlers - the action is allowed only if
every one of them allows it. With nothing registered every check returns `true` (there is nothing to
deny). Individual handlers (`ProtectionWorldGuard`, `ProtectionGPP`) are also available if you need to
target one plugin directly.

## Play time (ontime)

`%player_ontime%` and every other play-time read go through one `IOntimeProvider`
(`br.com.finalcraft.evernifecore.ontime`), answering `long getOntime(IPlayerData)` in milliseconds. On
Bukkit the core installs a default at startup that reads the online player's play-time statistic (`0`
for an offline player). A plugin that tracks play time itself replaces it, and takes it back in its own
shutdown:

```java
IOntimeProvider provider = playerData -> tracker.millisPlayed(playerData.getUniqueId());

OntimeManager.setOntimeProvider(provider);   // enable
OntimeManager.removeProvider(provider);      // shutdown -> boolean
```

`removeProvider` acts only if that provider is still the one answering, so a plugin disabling after a
successor registered never evicts it (and gets `false`). After a removal the answer is the core's
fallback - **zero for everyone** - not the Bukkit statistic default.

## NPC plugins

The core recognises the NPCs of three Bukkit plugins, all by reflection - none is a dependency, and the three are in
the core's `softdepend` so they load first. `McNpcProviders` registers the three on every server; one whose plugin is
absent answers `isAvailable() == false` (the API class is looked up once) and is never asked anything else.

| Provider | Plugin | NPC | `NpcRef` | Location / name | Click (`interact-npc`) |
|---|---|---|---|---|---|
| `citizens` | Citizens 2 | an entity | `citizens:<numeric id>` | `getStoredLocation()` / `getFullName()` | `NPCRightClickEvent` / `NPCLeftClickEvent` |
| `fancynpcs` | FancyNpcs | a packet NPC | `fancynpcs:<NpcData id>` | `NpcData.getLocation()` / `getDisplayName()` | `NpcInteractEvent`, `RIGHT_CLICK` and `LEFT_CLICK` |
| `znpcsplus` | ZNPCsPlus 2 | a packet NPC | `znpcsplus:<entry id>` | `Npc.getLocation()` in its world / the entry id | `NpcInteractEvent`, `RIGHT_CLICK` and `LEFT_CLICK` |

- **Entity or packet.** A Citizens NPC is a real entity: `Npcs.resolve(entity)` names it, a kill of it carries its
  `NpcRef`, and any entity with the `NPC` metadata is classified `ECEntityType.NPC`. FancyNpcs and ZNPCsPlus draw their
  NPCs with packets - there is no entity on the server, so they are only ever heard clicked.
- **Clicks.** Each provider subscribes to its plugin's click (`registerEvent` on the event class by name) only while
  `interact-npc` is needed, and posts `InteractNpcActionEvent.Pre` (a cancel cancels the plugin's click) and `Post`.
  Citizens is heard through its own event because it cancels the Bukkit interact of an NPC that runs commands.
- **Left clicks** are raised too, as `getClickType() == LEFT` (the punch); `RIGHT` is the use. Denying `interact-npc`
  cancels the NPC plugin's click event, never the hit: a punch's damage is decided by the `damage` source, on the NPC's
  entity when it has one.
- **Your own provider.** A plugin that owns NPCs implements `NpcProvider` and calls `Npcs.register(plugin, provider)`;
  see [NPCs](Npcs#registering-a-provider).

## See also

- [Placeholders](Placeholders) - resolving and registering placeholders.
- [NPCs](Npcs) - `NpcRef`, `Npcs`, `Actor.getNpc()`, `near-npc`.
- [Version Compatibility](Version-Compatibility) - WorldGuard/WorldEdit version wrappers.
- [Architecture Overview](Architecture-Overview) - where integrations are initialized in the startup
  sequence.
