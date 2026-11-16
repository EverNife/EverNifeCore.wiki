# Configuration

EverNifeCore reads and writes YAML configuration through the
**[EveryConfig](https://github.com/EverNife/EveryConfig)** library
(`br.com.finalcraft.everyconfig.*`). A config file is a `Config` handle: you open it, seed defaults with
inline comments, read and write typed values by path, and save. The framework wraps that library with
**`ConfigFactory`**, which bakes in a shared, type-aware codec so that framework types
(`ItemStack`, `Location`, `FancyText`, cooldowns, the vector families, ...) cross to and from config for
free. This page covers the framework-side surface; for the library itself (binding model, comment
engine, async back-store), the [EveryConfig wiki](https://github.com/EverNife/EveryConfig/wiki) is the
recommended deep dive.

## Opening a config

`ConfigManager` holds the core's `config.yml`. Your own plugin opens its
files through `ConfigFactory`. The plugin-scoped overload resolves the file under your plugin's data
folder and stamps the standard FinalCraft header:

```java
import br.com.finalcraft.evernifecore.config.ConfigFactory;
import br.com.finalcraft.everyconfig.config.Config;

// Resolved under this plugin's data folder, header seeded automatically.
Config config = ConfigFactory.open(ecPluginData, "config.yml");
```

There are also plain overloads that take a `File`, `Path` or file-name `String` (no data-folder
relocation, no header), plus overloads that accept an explicit `Codec` or a `BackStore.Durability`. The
codec is inferred from the file extension - `.yml`, `.toml`, `.json` and `.jsonc` are all supported by
the shared type-aware registry.

A file that cannot be parsed is moved aside to `<name>.bak` by EveryConfig and opened empty, so the plugin runs on
its defaults. Every `open` that takes the plugin says so with one WARNING on the plugin's log, naming the file and the
`.bak`: fix the `.bak`, put it back under the original name and reload.

## Reading and writing values

Values are addressed by a dotted path. The most useful method is **`getOrSetValueIfAbsent`**: it returns
the stored value, or writes your default (with optional comment lines) the first time the key is missing.
This is how every core setting is declared - see `ECSettings` for real examples:

```java
String zoneId = config.getOrSetValueIfAbsent(
        "Settings.Time.ZONE_ID_OF_DAY_OF_TODAY",
        ZoneId.systemDefault().getId(),
        "The timezone used for EverNifeCore and its sub-plugins!",
        "You can use GMT zones, for example 'GMT-3' or 'GMT+8'."
);

int helpPageSize = config.getOrSetValueIfAbsent("Settings.Commands.HELP_PAGE_SIZE", 8);
boolean warn = config.getOrSetValueIfAbsent("Settings.Warn.enabled", true);
```

Other common accessors mirror the usual config surface:

| Call | Purpose |
|---|---|
| `getValue(path, Type.class)` | Read a typed value (any registered type). |
| `setValue(path, value)` | Write a value; `null` removes the key. |
| `getInt` / `getBoolean` / `getString(path[, default])` | Primitive/string reads with optional default. |
| `getKeys(path)` | The child keys under a section (for iterating a map-shaped node). |
| `getFile()` | The backing `File`, or `null` for an in-memory config. |

Because the codec is type-aware, a registered type works everywhere the same way - as a solo value, a
field of another POJO, a map value, or a list element:

```java
config.setValue("spawn.icon", myItemStack);            // ItemStack -> config
ItemStack icon = config.getValue("spawn.icon", ItemStack.class);
```

An optional value nobody set yet reads as `null` - no `contains(path)` guard needed. From EveryConfig
1.2.0 on a missing key comes back `null` for every type, a plain POJO included (a POJO with its field
defaults is `getValueInto(path, new T())` or `getOrSetValueIfAbsent`). The Bukkit `Location` codec also
reads a literal empty map (`spawn: {}`) as an unset location instead of failing the whole read:

```java
Location spawn = config.getValue("spawnPoint", Location.class);   // null when absent or {}
```

A position written by hand as a map (`Location` and every vector and position type of the core and of Hytale) needs
every coordinate: a missing `y` fails the read with a message that names `y` and shows what the entry holds. A
`Location`'s `yaw` and `pitch` may be left out and read as `0`.

A settings bean read with `getOrMergeValue(path, bean)` never loses what the admin typed. A value that does not
parse as its field's type (`yMax: abc` on an `int`) leaves the field at its default in memory and is reported as a
`LoadIssue` of kind `COERCION` - delivered to the top-level bean if it implements `LoadIssueAware` - and the merge
writes the file's own `abc` back, at any depth, instead of overwriting it with the default; a `@KeyIndex` entry
that is not an element stays in the file too. A value a rule corrected (`Kind.RULE`) is still written (EveryConfig
1.4.3).

## A folder of files, and a default shipped in the jar

For a plugin that keeps one file per entity (a crate, a menu, a kit), `ConfigFactory` opens a whole
folder and seeds a default out of the plugin jar:

```java
File cratesFolder = new File(ecPluginData.getMetaInfo().getDataFolder(), "crates");

// Seed the example once; from then on the file is the admin's and is never overwritten.
ConfigFactory.copyAsset(ecPluginData, "crates/example.yml", new File(cratesFolder, "example.yml"));

// Every .yml / .yaml directly in the folder (true: sub-folders too), each opened like open(file).
List<Config> crates = ConfigFactory.openAll(ecPluginData, cratesFolder, true);
```

- `openAll(ECPluginData, File folder, boolean recursive)` returns the configs in **path order**, so the
  result does not depend on how the file system lists a folder. A folder that does not exist yet gives
  an empty list; passing a file throws `IllegalArgumentException`.
- `copyAsset(ECPluginData, String assetPath, File target)` copies only when `target` does not exist,
  creating its parent folders, and returns `target`. `assetPath` is read from the jar root with `/`
  separators and no leading slash (`crates/example.yml` for `src/main/resources/crates/example.yml`). A
  missing asset throws `IllegalArgumentException` naming the path; a failed write throws
  `UncheckedIOException`.

## Comments and the header

Comments come from two places. Inline comments are the trailing varargs on `getOrSetValueIfAbsent`
(shown above). The banner at the top of the file is the **header**; the plugin-scoped `open` overload
seeds the standard FinalCraft banner, and you can override it with `config.setHeader(String[] lines)`.

## Saving

Saving is explicit. There is no periodic auto-save thread on this branch - a config is written when you
ask it to be:

- **`config.save()`** - save synchronously.
- **`config.saveAsync()`** - hand the write to EveryConfig's async back-store and return immediately.
  This is what the framework uses for hot paths (for example the cooldown file writes with `saveAsync()`).

A common seed-then-save pattern, taken from `ECSettings.initialize()`, only writes when defaults were
actually added:

```java
// ... declare every setting with getOrSetValueIfAbsent ...
if (config.hasNewSeededDefaults()) {
    config.save();
    config.clearNewSeededDefaults();
}
```

`hasNewSeededDefaults()` reports whether any `getOrSetValueIfAbsent` call inserted a missing default
during this pass, so a first boot (or a version that adds new keys) writes the file exactly once and an
unchanged config is never rewritten.

## Custom types

EveryConfig is Jackson-first, so "teaching" the framework a new type is one serializer/deserializer pair
registered on `ConfigFactory`. Register it once during your bootstrap and the whole config surface
composes for free. There are three registration styles plus a list-element add-on:

```java
import br.com.finalcraft.evernifecore.config.ConfigFactory;

// Object-shaped: the value becomes a nested map (nested registered types recurse automatically).
ConfigFactory.register(MyData.class).asMap(MyData::toMap, MyData::fromMap);

// Scalar-shaped: the value becomes a single string, and is usable as a map key.
ConfigFactory.register(MyId.class).asString(MyId::toString, MyId::parse);

// Full control: hand Jackson the serializer/deserializer directly.
ConfigFactory.register(MyThing.class).jackson(mySerializer, myDeserializer);
```

Registration is allowed at any time. A late registration invalidates the shared codec, which is rebuilt
lazily on the next `open` (copy-on-write): configs opened afterwards see the new type; a config already
open keeps the codec it captured. The framework registers its built-ins this way - the position/vector
family, `Cooldown` and `FancyText` in `ECBuiltinTypes`, and the Bukkit types
(`ItemStack`, `Location`) during the platform's `registerConfigTypes()` hook.

### POJOs with lifecycle hooks

For a value you own end to end, the simplest path is a plain Jackson bean (no-arg constructor, accessors)
that optionally implements **`ConfigLifecycle`** (`br.com.finalcraft.everyconfig.binding.ConfigLifecycle`)
to run `postLoad` / `postSave` logic; `FCPlayerInventory` is a live example. Combined with `@JsonAnyGetter`, nested bound entities
compose without any central registration.

The same type authority also crosses into the EveryDatabase storage layer, so a type that serializes to a
config file also serializes into a player-data section unchanged - see
[PlayerData and PDSections](PlayerData-and-PDSections) and
[Storage Backends](Storage-Backends).

## The core's own `config.yml`

The core's `config.yml` keeps only what belongs to the whole server; what one plugin decides for its own feature is a
block in that plugin's `config.yml` (next section). Each key is documented once, on its subsystem's page:

| Keys | What | Page |
|---|---|---|
| `Settings.Time.ZONE_ID_OF_DAY_OF_TODAY`, `SIMPLE_DATE_FORMAT`, `DATE_FORMAT_WITH_HOURS` | the server's zone and date formats | this page (the example above) |
| `Settings.Locale.PER_PLAYER_LOCALE` | each player reads in their own language | [Localization](Localization) |
| `Settings.Storage.STOP_SERVER_IF_STORAGE_IS_UNREACHABLE` | stop the boot when the storage never answers | [Storage Backends](Storage-Backends) |
| `Settings.Commands.HELP_WORDS`, `HELP_PAGE_SIZE`, `REGISTRY_FILES_ENABLED` | help words and pages, the `commands.yml` switch | [Command Framework](Command-Framework) |
| `Settings.Commands.LIST_ALIAS` | the core's `/list` | [PageViewer](PageViewer) |
| `Settings.Cooldown.RETENTION_DAYS` | the server's default cooldown retention | [Cooldowns](Cooldowns) |
| `Settings.Waypoint.refresh-ticks` | the one clock that redraws every waypoint | [Notifications](Notifications) |
| `Regions.*` | the server-wide region keys | [Regions](Regions#settings) |
| `Screens.default-icons.<button>` | modpack items of the stock buttons | [Screens](Screens) |

Like every plugin's, it also carries the `DebugMode` block ([Logging and Debug Modules](Logging-and-Debug-Modules)).
Notifications, waypoints, region settings, provenance retention, cooldown retention and boosters have no key here.

## Blocks a plugin keeps in its own `config.yml`

The core ships one POJO per context, in `br.com.finalcraft.evernifecore.config.plugin`. A plugin binds it as a field of
its settings bean, under the block's standard section name, so it lands in the plugin's own `config.yml` - never a
file per block. Each carries its keys, comments and defaults; times are written as `FCTimeFrame` (`10s`) and read as
`Duration`.

| Block | Section | Keys (default) |
|---|---|---|
| `NotifySettings` | `notify` | `chains.<kind>` (the core's five chains), `durations.<kind>` (3s, 5s, 0s, 3s, 3s) |
| `WaypointSettings` | `waypoints` | `channels` (`compass`, `particle-path`), `particle-path-length` (16) |
| `RegionSettings` | `regions` | `disabled-worlds` (empty), `flag-settings-files` (false), `view-time` (10s), `selection.live-preview` (false), `selection.idle-time` (5m) |
| `ProvenanceSettings` | `provenance` | `retention.player-placed` (30d; the one record keeps the longest among the plugins open) |
| `CooldownSettings` | `cooldowns` | `retention-days` (null = the server's), `retention-overrides.<id>` |
| `BoosterSettings` | `boosters` | `domains.<name>.permission-factors` (seeded by `addDomain(name, factors...)`) |

```java
public class QuestsSettings {
    @Key(NotifySettings.SECTION)
    private NotifySettings notify = new NotifySettings();
    @Key(RegionSettings.SECTION)
    private Regions regions = new Regions();

    // one key more: extend the core's block; the binder reads and seeds both levels
    public static class Regions extends RegionSettings {
        @Key("foreign-access")
        @Comment("Whether a player may open containers in a claim that is not theirs.")
        private boolean foreignAccess = false;
    }
}
```

The core reads `BoosterSettings` through `BoosterDomain.Builder.permission(prefix, BoosterSettings)` (see
[Boosters](Boosters)), `NotifySettings` through `NotifyProfile.register(owner, settings)` and `WaypointSettings`
through `WaypointProfile.register(owner, settings)` (see [[Notifications]]) and `RegionSettings` through
`RegionManager.of(owner, storage, settings)` / `setSettings` (see [[Regions]]), `ProvenanceSettings` through
`ProvenanceTracker.open(owner, settings)` (see [Provenance](Provenance)) and `CooldownSettings` through
`CooldownRetention.configure(owner, settings)` (see [Cooldowns](Cooldowns)). The binder writes no comment inside a map entry, so `boosters.domains.<name>` is explained
on the `domains` key.

## See also

- [Scheduler and Threading](Scheduler-and-Threading) - `saveAsync` runs on EveryConfig's back-store; the
  framework's own scheduling primitives live here.
- [Localization](Localization) - locale files are configs too (`@FCLocale`).
- [Items and NBT](Items-and-NBT) - `ItemStack` is one of the registered config types.
- [PlayerData and PDSections](PlayerData-and-PDSections) - the same Jackson type authority, persisted via
  EveryDatabase.
- [Storage Backends](Storage-Backends) - `storage.yml`, the one config file the framework generates for
  the admin rather than for a plugin.
