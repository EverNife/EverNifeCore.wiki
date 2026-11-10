# EverNifeCore

### A core agnostic platform library for making Bukkit plugins and Hytale mods.

A multi-platform framework for Minecraft and Hytale on the JVM. Write commands, configs, messages and
player data.

This wiki is the **developer guide**.

---

## Start here

1. **[Installation](Installation)** - add the repository and one `compileOnly` dependency.
2. **[Quick Start](Quick-Start)** - a minimal plugin: a `@FinalCMD` command, a config value, and a
   localized message, end to end.
3. **[Project Layout](Project-Layout)** - the Gradle modules and where the deployable JAR comes from.
4. **[Architecture Overview](Architecture-Overview)** - `common` with zero Bukkit imports, the two
   platforms, the startup sequence.

## What can it do?

| You want to…                                                  | Go to                                                              |
|---------------------------------------------------------------|--------------------------------------------------------------------|
| Run one plugin on both platforms from one lifecycle           | [Plugin Bootstrap](Plugin-Bootstrap)                               |
| Register a command from an annotated class/method             | [Command Framework](Command-Framework)                             |
| Auto-parse typed command arguments (and write custom parsers) | [Argument Parsing](Argument-Parsing)                               |
| Ship messages in multiple languages                           | [Localization](Localization)                                       |
| Build hover/click rich chat text                              | [FancyText](FancyText)                                             |
| Resolve `${placeholders}` and hook PlaceholderAPI              | [Placeholders](Placeholders)                                       |
| Store per-player data on any backend, async                   | [PlayerData & PDSections](PlayerData-and-PDSections)               |
| Link a player's data across alt accounts                      | [Accounts](Accounts)                                               |
| Let admins choose where data lives                            | [Storage Backends](Storage-Backends)                               |
| Route your own plugin's data through a storage-backend        | [Inline Stroage Backends for Plugins](Inline-Stroage-Backends-for-Plugins) |
| Cooldowns per server or per player                            | [Cooldowns](Cooldowns)                                             |
| Read/write commented YAML config                              | [Configuration](Configuration)                                     |
| Log with `{}` messages, and give admins debug switches        | [Logging & Debug Modules](Logging-and-Debug-Modules)               |
| Fire and hear events on one bus, on both platforms            | [Events](Events)                                                   |
| Protect named areas with flags, groups and sessions           | [Regions](Regions)                                                 |
| Schedule sync/async tasks (virtual threads)                   | [Scheduler & Threading](Scheduler-and-Threading)                   |
| Build item stacks with NBT                                    | [Items & NBT](Items-and-NBT)                                       |
| Open screens (chest GUIs), and regions a player may edit      | [Screens](Screens)                                                 |
| Shops and menus by name: offers, prices, buy and sell         | [Menus](Menus)                                                     |
| Hook Vault, PAPI, WorldEdit, protection plugins               | [Integrations](Integrations)                                       |
| Name an NPC of any NPC plugin, hear it talked to              | [NPCs](Npcs)                                                       |
| Talk to a player in a tree of gated options (NPC, region)     | [Dialogues](Dialogues)                                             |
| Charge, pay and read balances on any economy plugin           | [Economy](Economy)                                                 |
| Multiply a gain for a while (VIP, events, bought x2)          | [Boosters](Boosters)                                               |
| Pay a raid stage, a wave or a race place by a reward table    | [Rewards](Rewards)                                                 |
| Keep what did not fit for the player to claim later           | [Deliveries](Deliveries)                                           |
| Record who paid what to whom                                  | [Audit Log](Audit-Log)                                             |
| Prices that move with use, goals filled together              | [Dynamic Values](Dynamic-Values)                                   |
| Ask or answer "does A ignore B?" across plugins               | [Player Ignore](Player-Ignore)                                     |
| Target many Minecraft versions from one JAR                   | [Version Compatibility](Version-Compatibility)                     |
| Reach the Forge side of a hybrid server                       | [Forge Hybrids](Forge-Hybrids)                                     |
| Import a server's pre-3.0 YAML data                           | [Legacy Data Migration](Legacy-Data-Migration)                     |
| Test a plugin against the core's own apparatus                | [Testing Toolkit](Testing-Toolkit)                                 |

## Multi-platform

The framework runs on two platforms, sharing everything in `common`:

| Platform | Module | Deployable artifact |
|---|---|---|
| **Bukkit / Spigot / Paper** | `minecraft` | `minecraft:shadowJar` (the plugin JAR) |
| **Hytale** | `hytale` | `hytale:shadowJar` (classifier `Hytale`) |

How platform code plugs into the Bukkit-free core is on [Platform Abstraction](Platform-Abstraction);
the Hytale port's current state is on [Hytale Platform](Hytale-Platform).

## Storage

Player data is persisted through the external **EveryDatabase** library, so an admin can point the
same plugin at MySQL, PostgreSQL, H2, MongoDB, or local files by editing `storage.yml` - no code
change. The database-level details (entities, codecs, caching, references) live in EveryDatabase's own
guide: **[EveryDatabase wiki](https://github.com/EverNife/EveryDatabase/wiki)**.

## Related projects

EverNifeCore stands on two sibling libraries, each with its own in-depth wiki - recommended reading
whenever you want the layer beneath the framework:

- **[EveryDatabase](https://github.com/EverNife/EveryDatabase)** - the storage engine behind
  [PlayerData & PDSections](PlayerData-and-PDSections) and [Storage Backends](Storage-Backends):
  entities, codecs, caching, references, backend drivers.
- **[EveryConfig](https://github.com/EverNife/EveryConfig)** - the Jackson-first YAML layer behind
  [Configuration](Configuration): typed reads/writes, inline comments, async saves.

## Reference & help

- **[Building from Source](Building-from-Source)** - JDKs, Gradle, where every dependency comes from.
- **[Java Versions & Toolchains](Java-Versions-and-Toolchains)** - Jabel, Java 8 bytecode, the JDK 25 toolchain.
- **[Gotchas & Pitfalls](Gotchas-and-Pitfalls)** - behavioral traps worth knowing before you hit them.
