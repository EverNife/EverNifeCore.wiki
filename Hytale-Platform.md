# Hytale Platform

EverNifeCore has a second platform implementation for **Hytale**, alongside the Bukkit one. It lives
in the `hytale` module and provides the same `common` core to a Hytale server through its own
`IPlatform` implementation.

> **Maturity.** The Hytale port is **under active development**. It mirrors the Bukkit bootstrap, and
> its region protection is proven on a real 0.7.6 server by `ECoreConformance` (flavor `hytale-0.7.6`,
> see [[In-Server Conformance|In-Server-Conformance]]); other subsystems have not had the real-server
> validation the Bukkit platform has. The Bukkit platform is the mature, validated target.

For how a platform plugs into the core in general, see [[Platform Abstraction]].

---

## What's in the module

| Piece | Role |
|---|---|
| `EverNifeCoreHytalePlugin` | The plugin entry point (`com.hypixel.hytale...JavaPlugin` subclass). |
| `HyPlatform` | The `IPlatform` implementation (`getPlatformProviderId()` returns `"hytale"`). |
| `HyECPluginExtractor` | The other provider registered in the constructor. |
| `HyHytaleAudience` | The Hytale side of the [Events](Events) bus: mirrors an `ECEvent` into the server's own bus. |
| `HyConfigTypes` | Registers Hytale's config types (vectors, locations) on `ConfigFactory`. |
| `HyFCScheduler` | The real class behind the `api-contracts` scheduler stub. Ticks are counted on the world's own clock - see [Scheduler and Threading](Scheduler-and-Threading#ticks-on-hytale). |
| `HytaleFPlayer` | The `FPlayer` adapter for a Hytale `PlayerRef`. |
| `HyVaultIntegration` / `HyPAPIIntegration` | Economy (VaultUnlocked) and PlaceholderAPI hooks. |
| `HyCommandRegisterer` | Registers the Hytale-only debug command; the shared commands come from the core (below). |
| `HyFinalCMDPluginCommand` | A `@FinalCMD` on the server: the first label is the command's name, every other label an alias (`AbstractCommand.addAliases`, before registration - the server takes none after). A player's command (chat or `sudo`) arrives with the `PlayerRef` as the sender - `Player` is not a `CommandSender` - and `FCHytaleUtil.adapt(CommandSender)` turns it into that player's `FPlayer`. |
| `hytale.screen` | The screen renderer: `HyPageRenderer` (`evernifecore:page`) draws every `Screen` as a server page, and `HyPagePrompt` asks on one - see [Screens on Hytale](#screens-on-hytale). |
| `hytale.action` / `hytale.region` | The region protection: `HyActionSystems` (in `hytale.action`, the ECS Systems that feed every event source), `HyRegionMoveSystem`, `HyActionContexts` (in `hytale.action`), `HySelectionItems`, `HyParticleOutlineRenderer` - see [Regions on Hytale](#regions-on-hytale). |

### Bootstrap

`EverNifeCoreHytalePlugin` follows the same shape as the Bukkit loader
([[Architecture Overview|Architecture-Overview]]):

- **Constructor** - registers `IECPluginExtractor` and `IPlatform`, then the economy provider through
  `HyVaultIntegration.register()`, sets the Hytale region grid, and calls `onLoaderInstantiate(...)`.
- **`setup()`** - runs the enable triple. `EverNifeCore.instance.onLoadPre()` is the common bootstrap
  (`ConfigManager`, `Cooldown`, `CommandRegisterer`); the Hytale extras then register
  `HyHytaleAudience` on the event bus, `HyCommandRegisterer.registerCommands(...)` and the login
  listener.
- **`shutdown()`** - removes the audience from the bus, unregisters this plugin's listeners, commands
  and bus subscriptions, then calls `onUnload()`, which flushes dirty player data and closes storage.

Because `onLoadPre()` runs the shared `CommandRegisterer`, the framework's own admin commands
(`/account`, the storage transfer/status commands, the cooldown command, ...) are registered on
Hytale the same way they are on Bukkit. `HyCommandRegisterer` only adds a Hytale-specific debug
command on top.

---

## Java 25, and why the shadow jar is heavier

`hytale` is **plain Java 25** - the Java 25 toolchain with no Jabel and no bytecode cap, unlike the
dual-target Bukkit modules. Records and modern APIs are fine here. See
[[Java Versions and Toolchains|Java-Versions-and-Toolchains]].

The Hytale runtime has **no libby** (the runtime dependency loader the Bukkit side uses) and does
not ship the common libraries a Bukkit server provides. Two consequences shape the shadow jar:

- **The whole EveryDatabase stack is embedded** in the jar and relocated to
  `br.com.finalcraft.everydatabase.libs.*` - the same relocation pairs `minecraft/build.gradle` and
  `EDBDependencies` use, so the classes and their rewritten references line up. On Bukkit those
  heavy deps are downloaded by libby at runtime; on Hytale they are baked in.
- **The jar carries `commons-lang3` and `guava`.** The bundled `:common` code uses
  `StringUtils`/`Validate`/Guava, which a Bukkit server already provides but Hytale does not - so
  the Hytale jar must supply them itself. (This is why `hytale/build.gradle` declares them even
  though the module's own sources barely touch them.)

The shadow jar uses classifier `Hytale` (artifact base name `EverNifeCore`) and is published as
`evernifecore-hytale`.

---

## Backends available on Hytale

Storage backends work the same way as on Bukkit - the admin picks one in `storage.yml` (see
[[Storage Backends]]) - **with one exception**:

> **MySQL / MariaDB is not available on Hytale.** The MySQL driver is GPLv2, so it is deliberately
> excluded from the shadow jar to avoid imposing GPL on the artifact - and there is no libby to fetch
> it at runtime. Use **PostgreSQL, H2, MongoDB, or the file/memory backends** on Hytale instead.
> (On Bukkit the driver is downloaded by libby, so MySQL works there.)

---

## Regions on Hytale

The region engine is the one in `:common` - the same `RegionManager`, flags and `RegionLookup` the
Bukkit side asks. What the Hytale module adds is the part that asks it, so a plugin's regions protect
on Hytale with the API it already uses on Bukkit.

Region terrain (`RegionTerrain`, see [Integrations](Integrations)) works here too: `HyTerrainAccess` reads and writes
blocks through the chunk sections, one terrain System per block event (each its own class - the server refuses a
System class twice) feeds the journal after the deciding System, and a snapshot is a prefab saved through
`PrefabStore`, entities included (collected as the builder tools do, spawned back with `AddReason.LOAD`). The
prefab always keeps each block's block entity - a chest's items; `nbt` does not apply to it - and the journal keeps it
with `nbt` on. Both read it with `BlockComponentSection.copyBlockHolder` and put it back with
`BlockEntity.setBlockEntity` over the empty one placing the block seeds; the journal stores it as
`ChunkStore.REGISTRY.serialize` JSON. The journal keeps no entities: the server
fires no event when an entity is removed.

### ECS Systems, registered once, gated by need

Blocks, damage and spawns are ECS events on Hytale, handled by Systems, and **the server takes a
System only during `setup()`**, before the worlds start. `HyActionSystems.register(plugin)` therefore
puts every region System on the core's entity store once, from
`EverNifeCoreHytalePlugin.onECPluginEnablePost` (still inside `setup()`); a second call returns `false`.
The Systems stay on the server for its whole life. What switches one on and off is `EventSourceUsage`:
every `handle` first asks `EventSourceUsage.get().isNeeded(source)` and, while no region needs that
source, returns before building a context. On Bukkit the same need registers and unregisters a
listener; here it is a boolean read per event.

| Game event | System | Source | Actor |
|---|---|---|---|
| `BreakBlockEvent`, `DamageBlockEvent` (each hit) | `EntityEventSystem`, query `Archetype.empty()` | BREAK | whoever acts: player or NPC |
| `DamageBlockEvent` dispatched at the store, nobody acting | `WorldEventSystem<EntityStore, DamageBlockEvent>` | BREAK | `environment:explosion` |
| `EnvironmentBreakBlockEvent` (fire burning a block away, a harvest nobody did), at the store | `WorldEventSystem<EntityStore, EnvironmentBreakBlockEvent>` (`EnvironmentBreakSystem`) | BREAK (`.Post` only) | `environment:break`; the event is not cancellable, so it cannot be denied: the block reaches the `track-changes` journal and the `.Post` |
| `PlaceBlockEvent` | `EntityEventSystem` | PLACE | the placer; the block key is the item in hand |
| `UseBlockEvent.Pre`, `UseEntityEvent.Pre` | `EntityEventSystem` | INTERACT | the user; a denied block use also fails its interaction chain |
| `InteractionChainStartEvent` (`Secondary`, `Ability1-4`) | `EntityEventSystem` | INTERACT | the user - hammer, bucket, hoe, light, portals; the target is the block or entity the client aimed at, read from the chain data (the context's target meta is filled only after the event) |
| `Damage` | `DamageEventSystem` in `DamageModule.get().getFilterDamageGroup()` | DAMAGE | the attacker (a projectile, with its shooter as root); else `environment:<cause>` |
| `DropItemEvent.PlayerRequest` | `EntityEventSystem` (`ItemDropRequestSystem`) | ITEM_DROP (decided, `.Pre`) | the player; the key and amount are the stack in the slot it names, which is still there - a denial keeps the item |
| `DropItemEvent.Drop` | `EntityEventSystem` (`ItemDropSystem`) | ITEM_DROP (`.Post`, never denied) | the dropper; the stack has left the slot, so this event is never cancelled for a denial. `destroy-dropped-items` cancels only the `Drop` that came from a `PlayerRequest`; any other `Drop` lands and still posts its `.Post` |
| `InteractivelyPickupItemEvent` | `EntityEventSystem` | ITEM_PICKUP | the one picking up - only the pickup asked for; walking over an item raises nothing |
| an `NPCEntity` added with `AddReason.SPAWN` | `RefSystem.onEntityAdded` | SPAWN | `environment:spawn`, the creature as victim |
| `CraftRecipeEvent.Pre` / `.Post` | `EntityEventSystem` (`CraftSystem`, `CraftedSystem`) | CRAFT | the crafter; the amount is the primary output times the crafts |
| a `DeathComponent` added | `DeathSystems.OnDeathSystem` (`KillSystem`) | KILL (`.Post` only) | the killer named by the death's damage, else `environment:death` |
| `RespawnEvent` | `EntityEventSystem` (`RespawnSystem`) | RESPAWN | the player; a cancelled `.Pre` keeps them dead; a `spawn-point` where they died sends them there - see below |
| a chunk change in the region tick | `HyRegionMoveSystem` | EXPLORE (`.Post` only) | the player; first sight, a world change and a teleport only remember |
| a `FinalCMD` command run by a player | `FCDefaultExecutor` | COMMAND | the player; the server has no command event, so other commands are not seen |

A denial cancels the event - damage is cancelled, never zeroed, which would still knock back and play
the hit. The `deny-message` comes from the flag, inside `RegionLookup.decide`, not from the System.
A plugin's `regions.disabled-worlds` works as on Bukkit: a System skips a world only when every open manager disabled
it (`HyActionContexts.isDisabled(world)`). Worlds report
themselves to the core: `AddWorldEvent`/`RemoveWorldEvent` call `HyPlatform.fireWorldLoaded` /
`fireWorldUnloaded`.

### Actors and keys

`HyActionContexts` builds the contexts. A player acts as himself and is his own root
(`ECEntityType.PLAYER`). An NPC gets its type from what the server exposes,
`WorldSupport.getDefaultPlayerAttitude()`: `HOSTILE` is `MONSTER`, every other attitude `ANIMAL`, an NPC
with no `WorldSupport` is `NPC` - and it never has a player behind it. An NPC also carries `hytale:<uuid>` as its
`Actor.getNpc()` (`hytale.npc.HyNpcProvider`, registered on enable): a `Use` of it raises `interact-npc` (`RIGHT`) from the
same use System, with the held item, and a hit a player lands on it with his hand raises it as `LEFT` from the
DAMAGE System, and `find`/`getLocation`/`getName` read the live entity on its world thread -
Hytale stores no NPC position apart from it. See [NPCs](Npcs). Anything else is `OTHER`. Keys
are `hytale:<asset id>` exactly as the server spells it (`hytale:Sheep`, `hytale:Tool_Hoe_Crude`). The
public API names no block type for a placement, nor for the block an interaction chain starts at: a
placement is keyed by the item in hand, and a chain's block is `hytale:Unknown`. Where that block is comes from the
chain data the client sent (`InteractionChain.getChainData()`: `blockPosition`, `entityId`, negative for none), the
only place it exists while the chain's start event runs - the server puts `TARGET_BLOCK`/`TARGET_ENTITY` in the
context only after the event. It is the block clicked, not the root of a multiblock the server maps it to later.

### Spawn-point after the server's own respawn

The server answers an uncancelled `RespawnEvent` off the event: its respawn controller picks a point
asynchronously and only then adds a `Teleport`, and removes the player's `DeathComponent` once that is done. A
`Teleport` put at the event would be overwritten, so `RespawnSystem` keeps the `spawn-point` resolved where the
player died, and `RespawnedSystem` (a `DeathSystems.OnDeathSystem`) acts when the `DeathComponent` goes. The server's
teleport is still on the player then, and its teleport system removes it through its own buffer: a `Teleport` set
over it is a replacement that system never plays. So the point waits, a world tick at a time, until the player
carries no `Teleport` nor `PendingTeleport`, and only then gets its own; past 60 ticks (two seconds) it is dropped
with a warning, and a player who leaves ends the wait. A `RespawnEvent` with no death behind it (a plugin firing it
at a live player) has no respawn of the server's to wait for: the teleport goes at once.

### The flags that cannot act here

`HyActionSystems.register` declares the sources it serves and the actor kinds it never builds (`fake-player`) with
`ActionSupport.declare`, and `FlagRegistry.isSupported` derives the rest. An unsupported flag says nothing at boot and
leaves the completions and the flag listings of the verbs: one that needs no served source, one a required source of
which is missing (`owner-only-pickup`: `PlayerItemEntityPickupSystem` calls `Player.giveItem` with no cancellable event
and `PreventPickup` stops the owner too, read in the 0.7.6 bytecode; the flow waits commented out next to `ItemPickupSystem`), a
refinement only about actors the platform never classifies (`deny-block-break-fake-players`,
`deny-block-place-fake-players`), one that lacks a capability (`weather-lock`, `feed`, `hunger-over-time`) and the group
flags with nothing to act through (`glow-members`: no glow provider, `share-xp`: no XP source). Only a
flag with some sources served logs a line, that it **acts in part** - `track-changes` (no EXPLOSION: an explosion is still journaled block by block) and
`force-fly` (no FLIGHT_TOGGLE: entering puts the player flying, landing is not cancelled), once each.

### Explosions come block by block

0.7.1 fires **no explosion event**. An explosion reaches the regions only as one `DamageBlockEvent` per
block, dispatched at the whole store with no actor, which the core decides as a BREAK by
`environment:explosion`: a `deny-block-break` region keeps its blocks while the outside breaks.
**`deny-explosion` has no effect on Hytale** - there is no event to cancel the whole explosion with -
and its javadoc says so.

### Borders: a per-tick System

There is no move event either. `HyRegionMoveSystem` is an `EntityTickingSystem` over every
`PlayerRef`: each tick it reads where the player stands, and asks `RegionMovementTracker` only when that
is another block or another world. A denied step puts a `Teleport` back to the verdict's `revertTo`
through the `CommandBuffer`. The first tick a player is seen is a `JOIN` (a login inside a region, or
the first tick after some region came to need MOVE), and a `deny-entry` region with `expelFoundInside`
sends him out from that same tick; a position reached through a teleport is a
`TELEPORT`, one in another world a `WORLD_CHANGE`. While a teleport is still pending the player is
left alone - his position has not caught up. `PlayerDisconnectEvent` ends his session (`onQuit`). The
tick has no event object, so `nativeEvent` is `null` on Hytale.

### Wand, outline and spawn

- **Wand.** `HySelectionItems` marks a game item with the metadata `enc:selection`; an `ItemSpec` that
  names another platform's item (`minecraft:golden_hoe`) becomes `Tool_Hoe_Crude`. The public API has
  no display name on an item, so the spec's name and lore are not written. A left click
  (`DamageBlockEvent`/`BreakBlockEvent`) adds a point, a right click (`UseBlockEvent.Pre` or a
  `Secondary` chain) removes the last, crouching + right click confirms - all through
  `SelectionTool.handleClick`, and the click is cancelled. A held left click hits the same block again
  and again; clicking the last point again adds nothing.
- **Outline.** `HyParticleOutlineRenderer` sends one particle system per point to the viewer alone
  (`ParticleUtil.spawnParticleEffect` with only his `Ref`): `Dust_Sparkles_Fine` for the viewer's own
  regions, `Torch_Fire` for someone else's, `Torch_Fire_Green` for an intersection,
  `Block_Gem_Sparks` for a selection.
- **Spawn.** A creature the regions deny is removed in `onEntityAdded`, through the `CommandBuffer` of
  the same tick. Measured on 0.7.1 it never ticks (0 of 5 ticks seen; the server's own spawn call
  returns nothing). A creature added on `LOAD` - out of a chunk or a prefab - already existed and is
  never asked.

### Client prediction: why there is no `client-prediction` setting

On Hytale the server decides and the client learns afterwards: a denied break or placement flickers
for a moment on the client. The server's TriggerVolumes could instead push rules the client predicts
by itself (`NoDestroyRule`/`NoBuildRule`, sent as `UpdateClientRuleVolumes`). Measured with 100 regions,
median of 200 ticks, in two runs: publishing them as native rules cost 0.93 and 1.36 ms per
publication and -0.004 / +0.010 ms per tick (inside the noise), against about 23-24 ms per publication
for the core's own path - so it passes on cost. It is **discarded on meaning**: the server applies those
rules to *everyone* inside the volume, with no members, no owner, no bypass and no `DenySettings`, so it
would deny on the server a player the region allows. A flicker is cheaper than a wrong denial: there is
no `Regions.hytale.client-prediction` setting, and the core's check is the only one.

### A plugin's own event source

A plugin that adds a source for an event only it produces registers the `EventSource` and its flag as
on Bukkit, then puts **its own System on its own entity store in its `setup()`**, once, with
`EventSourceUsage.get().isNeeded(source)` as the first line of `handle` and `HyActionContexts` to build
the context. There is no `ActionListeners.follow` on Hytale: the server takes the System only in
`setup()`, so it stays registered and the need is read per event.

---

## Screens on Hytale

`HyPageRenderer` (`evernifecore:page`, priority 0, in `hytale.screen`) draws every [[Screens|Screens]] `Screen` as a
server page: an `InteractiveCustomUIPage` opened through the player's `PageManager`. It is registered in
`onECPluginEnablePost` (not a System, so it does not need `setup()`), with its `PlayerDisconnectEvent` handler.

- **Layouts.** The page is built from the core's own layouts in its asset pack (`IncludesAssetPack: true`):
  `Common/UI/Custom/EverNifeCore/Screen.ui` (frame, title, grid), `Cell.ui` (one per slot: an `ItemSlotButton`
  with the item and its amount) and `Prompt.ui` (question, field, OK, Cancel). The server jar carries no `.ui` of
  its own - the game's layouts live in the client's assets - so the core ships the three it needs.
  `HyPageLayout` writes the commands and bindings and is a pure function, tested line by line.
- **What a cell shows.** The item by its asset id (`hytale:<id>`; a fallback with a Hytale id; otherwise the neutral
  `Rock_Stone`, never the selection tool), the amount above one, and the name, lore and - on a closed `Choice` -
  the reason as the button's tooltip. Text goes without colour codes.
- **Clicks.** Each cell binds `Activating`, `RightClicking` and `DoubleClicking`: `PRIMARY`, `SECONDARY`, `DOUBLE`.
  A page has no shift or middle click, so a `ClickRule` that needs one never fires there.
- **Updates.** A patch is sent as `sendUpdate(commands, false)` with only the cells it touched; a title change
  sets the title label (`TITLE_CHANGE` is declared).
- **Closing.** Escape is `PLAYER_CLOSED`; `view.close()` and another screen opened over the page are `REQUESTED`;
  a quit is `DISCONNECTED`. The server calls `onDismiss` on every teardown, so a page remembers when the core was
  the one closing it.
- **Not storage.** A page shows items; it does not move them. `STORAGE_SLOTS` is not declared, and a screen with an
  editable area is refused with the text that names it - or opens its `onMissingCapability` alternative.
- **Questions.** `HyPagePrompt` is the `PAGE` channel of `PromptRegistry` (registered at enable; it serves a player
  who is in a world): the registry sets the screen aside and the channel opens a question page; OK sends the field's
  text (`@Value`) to the spec's parser, whose refusal is shown under the field. Cancel, escape and the cancel word are
  `CANCELLED`; then the screen comes back. Hytale has no chat channel, so a page is the only way to ask there.

**Threads.** The screen SPI wants one render thread and Hytale has none - every world ticks on its own. Screens on
Hytale live on a serial thread of their own (`EverNifeCore Screens`, a tick being a tick of the default world).
Every call into the server hops to the viewer's world thread through `IPlatform.runOnWorldThread`, and every
click or dismissal hops back. So `open` promises the window before the server shows it; a player who left in
between closes the view as `DISCONNECTED`. `Screens.closeAll()` / `closeOwnedBy(owner)` from the shutdown thread hop
to that thread too, so each `onClose` runs where its screen lives; the call waits up to 5 s.

The `screen` suite of the `hytale-0.7.6` conformance flavor proves this on a live server through the page manager
(see [[In-Server Conformance|In-Server-Conformance]]). The synthetic player there swallows the pages: that a
client draws them is checked with a real client and `/ecc screen sample <player>`.


---

## HUD and notifications

`HyHudAccess` answers `getHud()`: **title** (`EventTitleUtil`, ticks turned into seconds), **toast**
(`NotificationUtil`, one `NotificationStyle` per `ToastStyle`), **quest tracker** (`TrackOrUpdateObjective` on the
objective panel) and **sound** (`SoundUtil.playSoundEvent2dToPlayer` by the asset's index). Action bar, boss bar
(the server's packet is tied to an entity and has no progress), sidebar and compass are unsupported, so a notify
chain falls to its next step and a waypoint uses the particle path. The `HudSounds` aliases map to sound events the
server ships (`SFX_Memories_Unlock_Local`, `SFX_Lever_Metal_On`, `SFX_MemoryMote`, `SFX_Creative_Play_Error`). The
waypoint path is drawn with `Lore_Note_Glow`. See [[Notifications|Notifications]].

---

## Pinned server API

The Hytale server API is pinned in the version catalog:

```toml
hytale-server = "0.7.6"
```

The pin keeps an unannounced API change from breaking the module while nothing in this repository
moved - but it always follows the **latest** server release. The server is in beta and moves fast: when
`https://maven.hytale.com/release/com/hypixel/hytale/Server/maven-metadata.xml` lists a newer
`<release>`, bump `hytale-server` and fix what breaks. Older Hytale versions are not supported, and
there is no module per version.

The Hytale-specific dependencies (`VaultUnlocked` 2.20.1, `placeholderapi-hytale` 1.0.8) are
`compileOnly` with `transitive = false` (VaultUnlocked 2.20.1 names a metrics artifact no public
repository carries). The `manifest.json` declares a required dependency on `Hytale:EntityModule` and
optional dependencies on the PlaceholderAPI and VaultUnlocked Hytale plugins.

---

## See also

- [[Platform Abstraction]] - how `HyPlatform` and the platoverride stubs plug into the core.
- [[Events]] - the event bus, and why the Hytale audience climbs the event's supertype chain (this
  server's bus dispatches by exact class).
- [[Java Versions and Toolchains|Java-Versions-and-Toolchains]] - why Hytale is plain Java 25.
- [[Building from Source|Building-from-Source]] - `:hytale:shadowJar` and the Hytale repositories.
- [[Storage Backends]] - the `storage.yml` backend picker (and the MySQL caveat above).
- [[In-Server Conformance|In-Server-Conformance]] - the `hytale-0.7.6` flavor that proves the regions on a real server, and a persistent hold over its restart.
- [[Gotchas and Pitfalls|Gotchas-and-Pitfalls]] - what the public Hytale API leaves the regions unable to stop.
