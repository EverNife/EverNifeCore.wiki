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

Your code never sees any of that - it calls `FCEcoUtil`:

```java
import br.com.finalcraft.evernifecore.util.FCEcoUtil;

if (!FCEcoUtil.ecoTake(player, 500).warnIfInsufficient(player)) {
    return; // the player already got the localized "not enough money" message
}
```

The full contract, the semantics every implementation owes and what happens on a server without
economy are on **[Economy](Economy)**.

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

`WorldEditIntegration` provides schematic pasting. It initializes only when WorldEdit is present (the
Bukkit entry point guards the call and swallows any load error), exposing an `apiLoaded` flag and a
`worldEditPlugin` handle:

```java
import br.com.finalcraft.evernifecore.minecraft.integration.WorldEditIntegration;

if (WorldEditIntegration.apiLoaded) {
    WorldEditIntegration.pasteSchematic(schematicFile, targetLocation, customMask);
}
```

This path is written against the WorldEdit 6 API (`com.sk89q.worldedit.*`), so it targets servers running
that generation of WorldEdit; guard your calls with `apiLoaded`. The version-specific WorldGuard
compatibility used by the protection layer lives separately - see
[Version Compatibility](Version-Compatibility).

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

## BossShopPro

EverNifeCore ships a BossShopPro customizer (`ECItemStackTranslator`) and its own shop types
(`ECShop` / `ECConfigShop`) that let a shop item carry EverNifeCore NBT data parts. This is an advanced,
opt-in integration for servers already running BossShopPro; see [Items and NBT](Items-and-NBT) for the
data-part layer it builds on.

## See also

- [Placeholders](Placeholders) - resolving and registering placeholders.
- [Items and NBT](Items-and-NBT) - the data-part system BossShop items use.
- [Version Compatibility](Version-Compatibility) - WorldGuard/WorldEdit version wrappers.
- [Architecture Overview](Architecture-Overview) - where integrations are initialized in the startup
  sequence.
