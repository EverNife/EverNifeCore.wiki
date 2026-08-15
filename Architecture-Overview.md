# Architecture Overview

**What this page covers:** how EverNifeCore keeps one platform-agnostic core and lets each
platform (Bukkit, Hytale) plug its own behavior underneath - the two abstraction mechanisms that
make that possible, and the exact order things wake up in on a Bukkit server.

---

## The core never imports Bukkit

EverNifeCore is a multi-platform framework built as a Gradle multi-project. The dividing line runs
right through the middle of it:

- **`common`** holds every platform-agnostic system - commands, config, locale, cooldown,
  placeholders, player data, scheduling, utilities. It has **zero Bukkit imports**. It compiles
  and runs against nothing but the JDK, the FinalCraft sibling libraries (EveryDatabase,
  EveryConfig, EveryLibs), and its own `compileOnly` view of the platform stubs.
- **`minecraft`** is the Bukkit/Spigot/Paper implementation. It produces the deployable JAR.
- **`hytale`** is the Hytale port (in development - see [[Hytale Platform]]).

Because `common` cannot see Bukkit, everything platform-specific has to reach it through a seam.
There are exactly two seams, and every platform integration goes through one of them.

For the full module list and how they depend on each other, see [[Project Layout]].

---

## The two abstraction mechanisms

### 1. Runtime providers (`ECProviders` / `IPlatform`)

`common` asks the running platform to do things it can't do itself - look up a player, register a
command, send an action bar - through a small registry of **providers**.

- `EverNifeCore.getProviders()` returns the `ECProviders` registry.
- `EverNifeCore.getPlatform()` returns the registered `IPlatform` - the main platform contract.

`IPlatform` covers player lookup (`getPlayer`, `getOnlinePlayers`), command register/unregister,
`ECListener` register/unregister, console/player command execution, action bars, PAPI presence and
parsing, placeholder-integration creation, log-adapter creation, vec/chat adapters, main-thread and
first-tick scheduling bridges, and the two lazy bootstrap hooks `registerConfigTypes()` and
`registerArgParsers()`. `McPlatform` (minecraft) and `HyPlatform` (hytale) are the two
implementations.

Each platform's entry point registers its providers as early as possible. On Bukkit, inside the
plugin's instance initializer:

```java
EverNifeCore.getProviders().getBaseProvider().register(IECPluginExtractor.class, new McECPluginExtractor());
EverNifeCore.getProviders().getBaseProvider().register(IPlatform.class,           new McPlatform());
```

> **The event bus is deliberately not a provider.** `ECEventBus.global()` is a static holder in
> `common`, so it is there before any platform loads and a re-instantiated platform cannot orphan the
> subscriptions taken against it. Each platform instead registers its **audiences** on it at enable
> time - two on Bukkit, one on Hytale - see [[Events]].

### 2. Compile-time stubs (the "platoverride" pattern)

Some seams are not a method call but a whole class that `common` references directly. For those,
`common` declares `compileOnly project(':api-contracts')`, a module of **stub classes**. Each
platform ships the **real implementation under the same fully-qualified class name**, replacing the
stub at runtime. The stubs are never packaged into any deployable JAR.

`FPlayerAdapter`, `ArgumentoAdapter`, `McFCScheduler`, `HyFCScheduler`, `IECBaseListener`,
`GameVecPlatformAdapterConverter`, and the event bases `ECEvent` / `ECCancellable` are the stubs. For
a step-by-step account of both mechanisms - including how to add a new platform seam - see
[[Platform Abstraction]].

---

## Startup sequence (Bukkit)

The Bukkit entry point is
`br.com.finalcraft.evernifecore.minecraft.loader.EverNifeCoreBukkitPlugin`. Three phases run in
order:

**1. Static block (class load).** The very first thing, before anything else can touch the class:

```java
ECoreDependencies.initialize();        // libby runtime deps - must run first
MinecraftVersion.disableBStats();      // NBT-API tweaks
MinecraftVersion.disableUpdateCheck();
```

`ECoreDependencies.initialize()` runs here (not in `onEnable`) on purpose: other plugins may depend
on EverNifeCore and load its classes before Bukkit enables it, so the runtime libraries have to be
present the instant the class initializes.

**2. Instance initializer (construction).** When Bukkit instantiates the plugin:

1. `instance = this` - captured immediately.
2. Registers the providers (the snippet above), then the economy one through
   `VaultIntegration.register()` - early, because a plugin that loads before EverNifeCore may charge
   during its own enable.
3. Picks the region grid for the running MC version (`RegionGridOptions`).
4. `McDefaultOntimeManager.initialize()`.
5. `EverNifeCore.instance.onLoaderInstantiate(...)` - hands the core its `ECPluginData`.

**3. `onEnable()`.**

1. `EverNifeCore.instance.onLoadPre()` - the **common-side** bootstrap: `ConfigManager`, `Cooldown`,
   `CommandRegisterer`.
2. Version banner + the **NBT-API self-test** (`NBTSelfTest.run()`; a failure is logged, never
   fatal - only item/GUI NBT would be affected).
3. The two audiences, in this order - from here on the bus mirrors into this server (see [[Events]]):

   ```java
   ECEventBus.global().addNativeAudience(new McBukkitAudience());
   ECEventBus.global().addNativeAudience(new McForgeAudience());
   ```

   Bukkit first, so a Forge mod never hears an event before this server's own listeners do. The
   `forge` one is added unconditionally because it is free where there is no Forge: its gate answers
   `false` and it never loads a Forge class - see [[Forge Hybrids|Forge-Hybrids]]. Both are keyed by
   name, so a re-enable replaces an audience instead of stacking a second copy that would deliver
   every event twice.
4. The **Bukkit side**: `McConfigManager.initialize`, `McCommandRegisterer.registerCommands`.
5. Listeners: `PlayerLoginListener`, `PlayerInteractListener`, `PluginListener`, and the
   AuthMe-vs-Vanilla login variant chosen by whether AuthMe is enabled.
6. `WorldEditIntegration.initialize()` if WorldEdit is present.
7. `FCTickUtil.getTickCount()` starts the tick counter.

**Shutdown.** `onECPluginShutdownPre()` closes the open GUIs, then takes both audiences off the bus -
the mirror closes where it was opened:

```java
ECEventBus.global().removeNativeAudience(McBukkitAudience.NAME);
ECEventBus.global().removeNativeAudience(McForgeAudience.NAME);
```

and only then runs the inherited default, which unregisters this plugin's listeners and commands and
drains its bus subscriptions. `onECPluginShutdown()` then calls `EverNifeCore.instance.onUnload()` ->
`PlayerController.shutdown()`, flushing dirty player data and closing the storage backends.

> The Hytale entry point (`EverNifeCoreHytalePlugin`) follows the same shape - register providers in
> the constructor, run the enable triple (`onLoadPre()` and the Hytale extras, audience included) in
> `setup()`, flush on `shutdown()`. See [[Hytale Platform]].

---

## Where the data lives

The core no longer ships its own database layer. Persistence is delegated to the external
**EveryDatabase** project (`everydatabase-core` + `-manager`, declared as `api` dependencies of
`common`). Player data is a set of Jackson POJO sections persisted on whichever backend the server
admin configures in `storage.yml`. See [[PlayerData and PDSections|PlayerData-and-PDSections]] and
[[Storage Backends]], and the EveryDatabase
[developer wiki](https://github.com/EverNife/EveryDatabase/wiki/Architecture-Overview) for the
backend engine itself.

---

## See also

- [[Platform Abstraction]] - `ECProviders`/`IPlatform` and the platoverride pattern in depth.
- [[Events]] - the platform-agnostic event bus and the audiences each platform registers on it.
- [[Forge Hybrids|Forge-Hybrids]] - the third audience, and the by-name route to a hybrid's Forge side.
- [[Project Layout]] - the Gradle modules and how they fit together.
- [[Java Versions and Toolchains|Java-Versions-and-Toolchains]] - one JDK 25 toolchain, Java 8
  bytecode via Jabel.
- [[Building from Source|Building-from-Source]] - how to compile and where the real artifact comes
  from.
- [[Gotchas and Pitfalls|Gotchas-and-Pitfalls]] - the behavioral traps worth knowing first.
