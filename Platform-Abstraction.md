# Platform Abstraction

The `common` module never imports Bukkit. Everything platform-specific reaches it through two
mechanisms: **runtime providers** (interfaces looked up in a registry) and **compile-time stubs**
(the "platoverride" pattern). This page is the reference for both, and for how to add a new seam of
your own.

For the big picture and the startup order, start at [[Architecture Overview|Architecture-Overview]].

---

## Runtime providers: `ECProviders` / `IPlatform`

### The registry

`EverNifeCore.getProviders()` returns a single `ECProviders` instance. It wraps an `ECBaseProvider`,
a thread-safe (`ConcurrentHashMap`) map of `Class<?>` -> implementation:

```java
public <T> T register(Class<T> providerType, T something);  // register (last write wins, logs a warning if replacing)
public <T> T provide(Class<T> clazz);                        // look up (throws NoSuchElementException if absent)
```

`ECProviders` exposes typed accessors over that map:

| Accessor | Provider interface | Registered by |
|---|---|---|
| `getPlatform()` | `IPlatform` | `McPlatform` / `HyPlatform` |
| `getECPluginExtractor()` | `IECPluginExtractor` | `McECPluginExtractor` / `HyECPluginExtractor` |
| `getEconomy()` / `getEconomyOrNull()` | `IEconomyProvider` | `VaultIntegration` / `HyVaultIntegration` |

`EverNifeCore.getPlatform()` is a shortcut for `getProviders().getPlatform()`.

> `provide(...)` throws `NoSuchElementException` when a provider is missing. That only happens if
> core code runs before the platform entry point has registered its providers - which is why each
> platform registers them as early as possible (Bukkit: the plugin's instance initializer; Hytale:
> the plugin constructor).

`ECProviders.getEventBus()` sits on the same class but is **not** backed by the registry: it returns
`ECEventBus.global()`, a static holder in `common`. The bus therefore exists before any platform
loads, and a re-instantiated platform cannot orphan the subscriptions taken against it. Platforms
reach it from the other side - by registering an `ECNativeAudience` on it, see [[Events]].

### What `IPlatform` covers

`IPlatform` (in `common` at
`br.com.finalcraft.evernifecore.api.common.providers.platform.IPlatform`) is the main contract the
core calls into. Its surface, grouped:

- **Identity** - `getPlatformProviderId()` (a stable tag, `"minecraft"` / `"hytale"`, persisted
  inside account rows, so it must never change).
- **Players** - `getOnlinePlayers()`, `getPlayer(String)`, `getPlayer(UUID)` (returning `FPlayer`).
- **Plugins** - `isPluginLoaded(String)` answers whether the plugin is **installed** (its jar was
  picked up, running or not - enough to know its classes can be reached); `isPluginEnabled(String)`
  answers whether it is installed **and running** right now - the question to ask before calling its
  API. An enabled plugin is always a loaded one. Bukkit answers `getPlugin(name) != null` and
  `PluginManager.isPluginEnabled(name)`; Hytale looks the name (or identifier) up in the plugin
  manager, and for the second also asks `PluginBase.isEnabled()`. The core's own checks that need a
  running plugin use `isPluginEnabled`: `ECListener`'s required plugins and the LuckPerms lookup in
  `MinecraftFPlayer`.
- **Commands** - `registerCommand`, `unregisterCommand`, `makeConsoleExecuteCommand`,
  `makePlayerExecuteCommand`.
- **Listeners** - `registerECListener`, `unregisterECListener`.
- **Placeholders** - `isPAPIPresent`, `parse(FPlayer, String)`, `createPlaceholderIntegration(...)`.
- **Offline permissions** - `getOfflinePermissions()` returns `api.common.player.IOfflinePermissions`
  (`isSupported`, `isLoaded(uuid)`, `load(uuid)` off the calling thread, `holds(uuid, node)` from memory, never
  blocking): LuckPerms' users on Bukkit when it is enabled, the permissions module on Hytale (always loaded),
  `IOfflinePermissions.NONE` where nothing reads them. The booster permission source reads it (see
  [[Boosters|Boosters#offline-players]]).
- **HUD** - `getHud()` returns the `notify.IHudAccess` port, beside `getPlayerState()`: action bar, title,
  boss bar, sidebar, toast, quest tracker, sound and compass, each behind `supports(Capability)`. A capability
  the platform lacks throws `UnsupportedOperationException` when called; `IHudAccess.UNSUPPORTED` answers
  `false` to all of them. Plugins rarely call it directly: the `Notifier` and `Waypoints` pick the channel
  (see [[Notifications|Notifications]]).

  | `Capability` | 1.7.10 | 1.12.2 | 1.16.5 | 1.21.x | Hytale |
  |---|---|---|---|---|---|
  | `ACTION_BAR` | only with NecroTempus | yes | yes | yes | no |
  | `TITLE` | only with NecroTempus | yes | yes | yes | yes |
  | `BOSS_BAR` | no | yes | yes | yes | no |
  | `SIDEBAR` | yes (16 chars a line) | yes | yes | yes | no |
  | `TOAST` | no | yes | yes | yes | yes |
  | `TRACKER` | yes (the sidebar slot) | yes | yes | yes | yes |
  | `SOUND` | yes | yes | yes | yes | yes |
  | `COMPASS` | yes | yes | yes | yes | no |
- **Adapters** - `getVecAdapter()`, `getChatAdapter()`, `createLogAdapterFor(...)`. The log adapter is
  one method, `void log(ECLogLevel, String)`: `common` names severities with its own enum so the SPI
  imposes no logging framework, and translating the four values onto the server's own logger is the
  adapter's whole job (see [[Logging and Debug Modules|Logging-and-Debug-Modules]]).
- **Scheduling bridges** - per world only: `runOnWorldThread(world, task)` (inline when the caller already
  is that world's thread). The hop onto the platform's main thread is not here: it is
  `ECScheduler.onMainThread` / `onMainThreadLater` (see [Scheduler and Threading](Scheduler-and-Threading#getting-onto-the-main-thread-from-common)),
  which each platform installs through `ECScheduler.setMainThread`. `runOnWorldThreadNextTick(world, task)` is the one that paces work a piece per tick: it
  runs on the world's thread on its next tick, never the current one (Bukkit: a one-tick delay - a
  zero-delay task scheduled from a running one may run in the same tick; Hytale: once the world's
  tick counter moved).
- **Lazy bootstrap hooks** - `registerConfigTypes()` and `registerArgParsers()` (see below).
- **Worlds** (what the [region system](Regions) reads) - `getWorldHeight(world)` (the block Y range, both ends
  inclusive, never throws; see [Version Compatibility](Version-Compatibility#world-height-iplatformgetworldheightworld)),
  `getWorldSpawn(world)` (the world's own spawn, `null` for a world that is not loaded), `isWorldThread(world)`,
  `runOnWorldThread(world, task)` (inline on the owning thread, queued otherwise; exceptional for a world with no
  thread) and `onWorldLoaded` / `onWorldUnloaded` (process-long listeners, the core registers once).
- **Region seams** - each answers an honest "cannot" instead of `null`:
  - `getOutlineRenderer()` -> `IOutlineRenderer` (region outlines and live selections; `NONE` draws nothing);
  - `getSelectionItems()` -> `ISelectionItems` (the selection tool item; `NONE` gives none);
  - `getTerrainAccess()` -> `ITerrainAccess` (blocks and entities by position for the terrain journal and
    snapshots; `UNSUPPORTED`);
  - `getPlayerState()` -> `player.state.IPlayerStateAccess` - what the session flags, the logic engine and a plugin
    read and change on a player: clock, weather, flight, game mode (`ECGameMode`), effects, health
    (`damage(player, amount, ignoreArmor)`), food, commands, experience, statistics and the whole inventory. Each is a
    `Capability` (`TIME`, `WEATHER`, `FLIGHT`, `GAME_MODE`, `EFFECTS`, `HEALTH`, `FOOD`, `COMMAND`, `EXPERIENCE`,
    `STATISTICS`, `INVENTORY`) the platform declares through `supports(capability)`; a call outside them throws, and
    `UNSUPPORTED` supports nothing. Bukkit has all eleven (game modes as the version has them,
    `supportsGameMode(mode)`); Hytale has no `WEATHER`, `FOOD`, `EXPERIENCE` or `STATISTICS`, and a flag that needs
    one says so at boot (`Flag.getNeededCapabilities()`). Tests: `Platforms...playerState()` / `TestPlayerState`.

    `INVENTORY` is `getInventory(player)` / `setInventory(player, text)`: everything the player carries - armor,
    storage, hotbar, off-hand and every extra inventory - as the JSON of the platform's `FCPlayerInventory`, the empty
    string being an empty inventory. Held through `HeldPlayerState.INVENTORY`, it is how a plugin sets a player's own
    inventory aside for a duel kit or an arena:

    ```java
    HeldPlayerState held = HeldPlayerState.of(player.getUniqueId());
    held.hold(HeldPlayerState.INVENTORY, holder, "", p -> access.setInventory(p, ""), HoldOptions.persistent(), player);
    access.setInventory(player, "");   //or a kit another getInventory gave
    ...
    held.release(HeldPlayerState.INVENTORY, holder, player); //the own inventory is back
    ```

    The last holder to let go gives the own inventory back, and a `persistent` hold survives a server stop in
    `PlayerStateBackup` until the next join: every login gives back what the backup kept (`restoreLeftovers`), with or without
    a region around, and never writes over a slot a region holds. A give-back the platform refuses stays in the backup and is
    tried again on the next join.

    What happens on a quit is each holder's `HoldOptions.onQuit`:

    | `QuitPolicy` | On the quit |
    |---|---|
    | `giveBack()` (default) | gives back if nobody keeps the slot |
    | `keepFor(duration)` | the slot stays on the player, saved with them. Back in time, it is still held. Past the window `HeldStateQuitEvent.Expired` is posted once and the next join gives the own back. Needs `HoldOptions.persistent()`: `memory()` is refused |
    | `delegate()` | posts `HeldStateQuitEvent.Delegated` with the slot, `getBefore()`, `getCurrent()` and a writable `getPlayer()`, for `giveBack()` or `keepFor(duration)`. No answer, or a subscriber that throws, gives back |

    With two holders the slot stays while one keeps it. `HeldPlayerState.releaseAway(uuid, slot, holder)` is for the arena that
    ends during the window: the next join gives back, and no `Expired` comes.

    A death while held drops nothing, on both platforms (`HeldPlayerState.isHeld(uuid, INVENTORY)` asks): on Bukkit the
    core clears the `PlayerDeathEvent` drops at `LOWEST`, so a grave plugin later sees none; on Hytale it sets the
    `DeathComponent`'s item loss to `NONE` between `DeathSystems.PlayerDropItemsConfig` and `DropPlayerDeathItems`, so
    the items stay on the player. Either way release gives the own inventory back. The core does not teleport anyone
    back; that stays the plugin's part.

### The two lazy hooks

`registerConfigTypes()` and `registerArgParsers()` are called **once, lazily**, the first time the
subsystem that needs them initializes - not eagerly at enable time. This is so that a plugin which
loads *before* EverNifeCore still gets the types/parsers registered when it first uses them:

- `ConfigFactory`'s static initializer calls `EverNifeCore.getPlatform().registerConfigTypes()`,
  teaching the config engine about the platform's own types (Bukkit `ItemStack`/`Location`, Hytale
  vectors, ...). Implementations must be idempotent.
- `FinalCMDManager`'s static initializer calls `EverNifeCore.getPlatform().registerArgParsers()`
  after registering the global parsers, so the platform adds its own (see [[Argument Parsing]]).

---

## Compile-time stubs: the "platoverride" pattern

Some things `common` needs are not a single method call but a class it references directly - a
scheduler, a player adapter, an argument wrapper. For these, the seam is a **class whose bytecode is
swapped at runtime**.

**How it works:**

1. The `api-contracts` module holds a **stub** class - often empty, or with only the members
   `common` compiles against.
2. `common` declares `compileOnly project(':api-contracts')`, so it compiles against the stub but
   never packages it.
3. Each platform module ships the **real class under the exact same fully-qualified name**.
4. At runtime, the platform's real class is the only one on the classpath. `common`'s call sites
   resolve to it.

The stubs (all under `api-contracts`):

| Stub (FQN tail) | Real implementation lives in |
|---|---|
| `api.platoverride.player.FPlayerAdapter` | each platform's player adapter |
| `api.platoverride.argumento.ArgumentoAdapter` | each platform's argument adapter |
| `minecraft.scheduler.McFCScheduler` | minecraft |
| `hytale.scheduler.HyFCScheduler` | hytale |
| `api.platoverride.eclistener.IECBaseListener` | each platform's listener base |
| `api.platoverride.math.game.adapter.GameVecPlatformAdapterConverter` | each platform's vec converter |
| `api.events.base.ECEvent` | Bukkit: an `org.bukkit.event.Event`; Hytale: an `IEvent<Void>` - see [Events](Events) |
| `api.events.base.ECCancellable` | each platform's own `Cancellable` |

**Concretely.** The `McFCScheduler` stub in `api-contracts` is just:

```java
public class McFCScheduler {
    public static McFCScheduler INSTANCE;
}
```

The real `McFCScheduler` in `minecraft` - same package, same name - has the full Bukkit-backed
implementation (`runSync`, `scheduleSyncInTicks`, the `SynchronizedAction` async->main bridge, ...)
and assigns `INSTANCE = new McFCScheduler()`. `ECScheduler.getMinecraftScheduler()` in `common`
compiles against the stub and finds the real one at runtime.

> Because the stub is `compileOnly`, production JARs never contain it. The **test** runtime is the
> exception: `common`'s tests add `project(':api-contracts')` back so the stubs exist while no real
> platform is on the classpath.

---

## The portable sender and player

`FCommandSender` and `FPlayer` (in `common`) are what shared code talks to; each platform adapts its
own sender and player to them. Three members worth knowing beyond the obvious ones:

- **`FCommandSender.sendRawMessage(String)`** shows the text as written: section-sign codes (`§a`)
  apply, and an `&` stays plain text - where `sendMessage(String)` reads every `&` as a colour code. It
  is the call for text somebody typed (a chat relay, a Discord bridge). It is a `default` method: the
  core builds the component (`FCColorUtil.sectionCodedComponent`) and hands it to the platform's
  `sendMessage(Component)`, so shared code never touches adventure itself.
- **`FCommandSender.canSee(FPlayer)`** - whether the platform hides that player from this sender (a
  vanish). Bukkit answers `Player.canSee`, Hytale `PlayerRef.getHiddenPlayersManager().isPlayerHidden`; a
  sender that is not a player (the console) sees everyone. Anything that lists players to a sender asks it
  first - the player arguments' tab-complete does.
- **`FPlayer.hasPlayedBefore()`** - whether the server has a record of the player from an earlier
  session, as the platform keeps it. Bukkit answers from `OfflinePlayer.hasPlayedBefore()`, so during a
  first session it stays `false` until the player leaves. Hytale answers whether the universe player
  storage holds a record of the player; the server writes that on its own save schedule, so there it
  can turn `true` while the first session is still running, and each call lists every stored player -
  ask once per login, not per tick.

---

## Adding a new platform seam

When `common` needs something a platform must provide, pick the mechanism by shape:

**A single behavior (a method call)** -> add it to a provider interface.

1. Add the method to `IPlatform` (or introduce a new provider interface + an `ECProviders`
   accessor).
2. Implement it in both `McPlatform` and `HyPlatform`.
3. Call it from `common` through `EverNifeCore.getPlatform()`.

**A whole class `common` references directly** -> add a platoverride stub.

1. Add the stub class to `api-contracts` with just the members `common` compiles against.
2. Ship a real class with the **identical fully-qualified name** in each platform module.
3. Reference the stub from `common`; the real class replaces it at runtime.
4. Never let a deployable JAR bundle the stub (`api-contracts` is `compileOnly`); add it to the
   test runtime if the core tests need it.

---

## See also

- [[Architecture Overview|Architecture-Overview]] - the two mechanisms in context + startup order.
- [[Events]] - the event bus, the `ECEvent`/`ECCancellable` stubs and the `ECNativeAudience` seam.
- [[Hytale Platform]] - the second `IPlatform` implementation and its current state.
- [[Java Versions and Toolchains|Java-Versions-and-Toolchains]] - why `api-contracts`/`common` are
  Java-8-bytecode modules.
- [[Argument Parsing]] · [[Configuration]] - the subsystems behind the two lazy hooks.
- [[Logging and Debug Modules|Logging-and-Debug-Modules]] - `ECLogLevel`, `ILogAdapter` and the
  fallback logger that works before any platform is registered.
