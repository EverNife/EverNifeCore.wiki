# Building from Source

This page is for people compiling EverNifeCore itself. If you only want to *use* the framework in
your own plugin, you don't need to build it - see [[Installation]] for the Maven coordinates.

---

## Prerequisites

- **JDK 25.** Run Gradle with a Java 25 JDK. Gradle (9.5.x, via the wrapper) provisions the
  per-module compiler toolchains automatically, and a single Java 25 toolchain compiles and runs
  everything, tests included. There is no compiler pin anywhere - see
  [[Java Versions and Toolchains|Java-Versions-and-Toolchains]] for why.
- **The Gradle wrapper** (`./gradlew`) - no separate Gradle install needed.
- Network access: every dependency resolves by coordinate - see
  [Third-party dependencies](#third-party-dependencies) below.

Point `JAVA_HOME` at your JDK 25 and use the wrapper:

```bash
# example (adjust the path to your JDK 25)
export JAVA_HOME=/path/to/jdk-25
./gradlew build
```

---

## Build commands

```bash
# Build every subproject
./gradlew build

# Build the deployable Bukkit plugin JAR (this is the real artifact)
./gradlew :minecraft:shadowJar

# Build the Hytale plugin JAR
./gradlew :hytale:shadowJar

# Run all tests
./gradlew test

# Run a single test class
./gradlew :minecraft:test --tests "br.com.finalcraft.evernifecore.minecraft.screen.ChestCloseTest"
```

### The deployable artifact is the shadow jar

For the Bukkit side, `:minecraft:build` produces nothing you can deploy. The default `jar` task is
**disabled** on purpose; the real, runnable plugin is the **shadow jar**:

```bash
./gradlew :minecraft:shadowJar
```

The shadow jar bundles a curated allowlist of dependencies and **relocates** them under
`br.com.finalcraft.libs.*` (libby, kyori/adventure, NBT-API) and
`br.com.finalcraft.everydatabase.libs.*` (the EveryDatabase runtime stack). Everything else is
expected from the server or downloaded by libby at runtime. The Hytale equivalent is
`:hytale:shadowJar` (classifier `Hytale`); because Hytale has no libby, its shadow jar embeds the
full EveryDatabase stack - see [[Hytale Platform]].

---

## Tests

- `./gradlew test` runs the `minecraft` suite (config, placeholders, argumento, util - one NBT
  self-test is skipped when headless) and the `common` suite (the PlayerData / storage redesign).
- The `common` tests compile and run on the **Java 25 test toolchain** even though `common`'s `main`
  is capped to Java 8 bytecode.
- **No Docker and no external services are needed for the unit suite.** The storage tests use the
  EveryDatabase InMemory / H2 / LocalFile backends.
- The repo-root `docker-compose.yml` (MariaDB/MySQL, PostgreSQL, MongoDB, Valkey, Redis) is only for
  **manual** testing of the network storage backends - not part of `./gradlew test`.

> When re-running a specific test, add `--rerun-tasks`. `--tests "..."` alone can report the task as
> `UP-TO-DATE` and reuse a stale prior result.

---

## Third-party dependencies

Every dependency resolves by a coordinate; a clean clone builds with nothing from your machine. The plugin
APIs the Bukkit side compiles against (`compileOnly`, versions in `gradle/libs.versions.toml`) come from
their own repositories, each filtered to its groups:

| API | Coordinate | Repository |
|---|---|---|
| AuthMe | `fr.xephi:authme:5.4.0` | CodeMC `maven-public` |
| PlaceholderAPI | `me.clip:placeholderapi:2.11.6` | extendedclip `releases` |
| WorldGuard / WorldEdit 7 | `worldguard-bukkit` + `worldguard-core` 7.0.5, `worldedit-bukkit` + `worldedit-core` 7.2.5 | EngineHub |
| WorldGuard / WorldEdit 6 | `com.sk89q:worldguard:6.1`, `worldguard-legacy:6.2`, `worldedit-bukkit` + `worldedit-core` 6.0 | EngineHub |
| GriefDefender, GriefPreventionPlus | `com.griefdefender:griefdefender-bukkit:2.2.1`, `net.kaikk.mc:GriefPreventionPlus:13.3` | `EverNife/Petrus-Github-Maven` |

The WorldGuard/WorldEdit coordinates are non-transitive: the 7.x Gradle metadata pins gson/guava with
`strictly`, which fights the server API. `Petrus-Github-Maven` is a git repository in Maven layout,
served from `https://github.com/EverNife/Petrus-Github-Maven/raw/master`, for jars no public repository
carries. `checkLinkage` reads the 1.7.10 API from a Crucible release on GitHub (an `ivy` repository in
`tools/linkcheck.gradle`; the tag is `crucible` in the catalog).

The sibling FinalCraft libraries (EveryDatabase, EveryConfig, EveryLibs, ECNmsUtils) come from
`https://maven.petrus.dev/public`; `mavenLocal`, filtered to their groups, sits in front of it for
iterating across repositories.

A GitHub Actions workflow (`.github/workflows/build.yml`) runs `./gradlew build` on JDK 25 for every push
and pull request to `master`. Finished changes collect under `## [Unreleased]` at the top of
`CHANGELOG.MD`, which never releases. When the newest versioned entry names a version that has no GitHub
release yet, the same push publishes it: `v<version>`, a pre-release while the version has a `-` suffix
(`-alpha.N`), carrying `EverNifeCore-<version>.jar`, `EverNifeCore-<version>-Hytale.jar` and the entry as
`CHANGELOG-<version>.md` (also the release notes). Moving the `[Unreleased]` lines under a new
`## [<version>] - <date>` heading is how a version is released; if they are split across several new
entries, only the newest gets a release.
To prove the build locally, build a fresh clone with an empty local Maven
repository: `./gradlew build -Dmaven.repo.local=<empty dir>`.

### CraftBukkit is **not** needed

No CraftBukkit JAR is required to build. Nothing compiles against `net.minecraft.*` or
`org.bukkit.craftbukkit.*` - the only CraftBukkit references left in the sources are reflection
strings that resolve against the real server at runtime. The Bukkit API floor is `spigot-api` (plus
`bukkit` for the older version-compat modules), from the version catalog. See
[[Version Compatibility|Version-Compatibility]].

---

## Versions and publishing

- **All versions live in `gradle/libs.versions.toml`** (the version catalog), including the project
  version itself (`[versions].evernifecore`, currently **3.0.1**). Add or bump a version there, never
  inline in a module.
- **Publishing** (`./gradlew publish`) targets `https://maven.petrus.dev/public` and requires the
  env vars `PETRUSMAVEN_ACTOR` and `PETRUSMAVEN_TOKEN`. The published artifacts are
  `evernifecore-minecraft`, `evernifecore-common`, `evernifecore-common-relocated`, and
  `evernifecore-hytale`.

---

## See also

- [[Java Versions and Toolchains|Java-Versions-and-Toolchains]] - the toolchain and bytecode rules.
- [[Project Layout]] - the Gradle modules and their dependencies.
- [[Installation]] - consuming the published artifacts instead of building.
- [[Hytale Platform]] - the `:hytale:shadowJar` and its embedded dependencies.
