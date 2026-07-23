# Installation

EverNifeCore is used two ways: server owners **install it as a plugin** (other plugins depend on it),
and developers **compile against its API** to build those plugins. Both are below.

---

## For server owners

EverNifeCore is a normal Bukkit/Spigot/Paper plugin - it is a library that other plugins list as a
dependency, plus a few admin commands (storage transfer, accounts, cooldowns, locale).

1. Download `EverNifeCore-<version>.jar` from the project's **Releases** page.
2. Drop it into your server's `plugins/` folder.
3. **Restart** the server - do not `/reload`. EverNifeCore loads runtime libraries and initializes
   storage during enable; a live `/reload` is not a supported way to bring it up.
4. On first boot it creates `plugins/EverNifeCore/` with `config.yml` and `storage.yml`. By default
   player data is stored in local files, so it works with zero configuration. To move it onto a real
   database, see [Storage Backends](Storage-Backends).

Any plugin that declares `depend: [EverNifeCore]` in its `plugin.yml` will only enable once
EverNifeCore is present, so install this first.

> **Hytale servers:** the Hytale build is a separate artifact (`hytale:shadowJar`, classifier
> `Hytale`). Its current state and the backends it supports are covered on
> [Hytale Platform](Hytale-Platform).

---

## For plugin developers

EverNifeCore is provided **at runtime by the server** (the installed plugin), so you compile against
it with `compileOnly` and never bundle it into your own JAR.

### The repository

All artifacts live in the public Petrus Maven repo:

```
https://maven.petrus.dev/public
```

### Gradle

The common case is a single Bukkit plugin. Depend on **`evernifecore-minecraft`** - it is a shaded
fat jar that already carries the platform-agnostic `common` API, so you need only this one coordinate:

```groovy
repositories {
    mavenCentral()
    maven { url = 'https://maven.petrus.dev/public' }
}

dependencies {
    // Provided at runtime by the installed EverNifeCore plugin.
    compileOnly 'br.com.finalcraft:evernifecore-minecraft:3.0.1'
}
```

> EverNifeCore reads command parameter names through reflection (the `@Arg(name = ...)` is the display
> name, not the resolver key). Compile your plugin with parameter names retained -
> `options.compilerArgs << '-parameters'` in Gradle - or the framework falls back to `arg0`, `arg1`.

### Maven

```xml
<repositories>
  <repository>
    <id>petrus-public</id>
    <url>https://maven.petrus.dev/public</url>
  </repository>
</repositories>

<dependency>
  <groupId>br.com.finalcraft</groupId>
  <artifactId>evernifecore-minecraft</artifactId>
  <version>3.0.1</version>
  <scope>provided</scope>
</dependency>
```

Add `<compilerArgument>-parameters</compilerArgument>` to the `maven-compiler-plugin` for the same
reason as above.

### Multi-platform (common module)

If you split your plugin into a platform-agnostic `common` module (business logic that runs on both
Bukkit and Hytale, never importing platform types), that module compiles against the shared API only:

```groovy
dependencies {
    // The RELOCATED view - Jackson resolves to the same br.com.finalcraft.everydatabase.libs.jackson.*
    // names the deployed core carries at runtime, so the schema-migration API links.
    compileOnly 'br.com.finalcraft:evernifecore-common-relocated:3.0.1'
}
```

Your `minecraft` module then bundles that `common` module and keeps `evernifecore-minecraft` external
(`compileOnly`), and your `hytale` module does the same against the Hytale build. The published module
coordinates are:

| Artifact | Use it in |
|---|---|
| `br.com.finalcraft:evernifecore-minecraft:3.0.1` | your Bukkit module (fat jar, carries `common`) |
| `br.com.finalcraft:evernifecore-common-relocated:3.0.1` | your platform-agnostic `common` module |

The layout of these modules is on [Project Layout](Project-Layout).

### The plugin.yml

Declare EverNifeCore as a hard dependency so the server loads it first:

```yaml
name: MyPlugin
version: 1.0.0
main: com.example.myplugin.MyPlugin
api-version: 1.13
depend: [EverNifeCore]
```

---

## See also

- [Quick Start](Quick-Start) - a minimal plugin end to end.
- [Project Layout](Project-Layout) - the Gradle modules and the deployable JAR.
- [Building from Source](Building-from-Source) - compile EverNifeCore itself.
