# Version Compatibility

EverNifeCore runs across a very wide Minecraft range - **1.7.10 through the year-based releases
(26.x)** - on Bukkit, Spigot, Paper and their Forge hybrids (for example Crucible on 1.7.10). It does
this without compiling against any CraftBukkit jar: version-specific behavior is gated behind a
runtime version check, or, when the type itself changed shape, moved into an artifact compiled
against that era.

## Detecting the running version

Two enums describe the server's Minecraft version.

**`MCDetailedVersion`** is the fine-grained one - every version this core can tell apart, from
`v1_7_R1` to `v26_2`. It resolves the running version on first use (never at class load, so nothing
forces a server to exist merely because the enum was touched) and caches it:

```java
import br.com.finalcraft.evernifecore.minecraft.version.MCDetailedVersion;

MCDetailedVersion current = MCDetailedVersion.getCurrent();  // e.g. v1_16_R3
current.getReleaseFamily();   // "1.16"
current.getLowestRelease();   // "1.16.4" - the first release this constant covers
```

Constants carry two naming schemes, because a server reports two different things. Up to 1.20.4 the
server package named the CraftBukkit revision, so those constants are named after it (`v1_16_R3`).
From 1.20.5 the package is a plain `org.bukkit.craftbukkit`, and once Minecraft moved to year-based
releases the constants are named after the release itself (`v26_1`, `v26_2`) - a revision in the name
would claim something no such server reports.

**`MCVersion`** is the coarse one - the "family" buckets used for the common comparisons
(`v1_7_10`, `v1_12`, `v1_13`, `v1_16`, `v1_19`, `v1_20`, `v1_21`). Its static helpers compare the running
server against a bucket or a detailed revision:

```java
import br.com.finalcraft.evernifecore.minecraft.version.MCVersion;

if (MCVersion.isHigherEquals(MCVersion.v1_13)) {
    // flattening-era code
}
if (MCVersion.isLowerEquals(MCVersion.v1_12)) {
    // legacy numeric-id code
}
```

The comparison helpers - `isLower`, `isLowerEquals`, `isEqual`, `isHigher`, `isHigherEquals` - accept
either an `MCVersion` bucket or an `MCDetailedVersion` revision, so you can check as coarsely or as
precisely as you need. `MCVersion.getCurrent()` returns the current `MCDetailedVersion`.

### How detection works (and its fallback)

Detection asks two questions, in order.

1. **The package.** The last segment of the server implementation's package name (the classic
   `org.bukkit.craftbukkit.v1_16_R3`) is matched against the constant names. It is the sharper
   answer - it names the revision outright - but it only exists while the server relocates
   CraftBukkit per version.
2. **The reported release.** From 1.20.5 the package is plain, so `Bukkit.getBukkitVersion()` is the
   only evidence left. The release carries the patch, and the patch is exactly what tells two
   constants of the same family apart: `1.21.8` answers `v1_21_R5`, `26.1.2` answers `v26_1_2`. A
   patch published after the table was written still lands on its family's newest, so a `1.21.99`
   server answers `v1_21_R7`.

**If neither answers, it assumes the newest known version** and logs a notice - which is what a
release from a family this core has never heard of gets.

Because the release path carries the patch, the precise constant stays reliable on an
unversioned-package server; it is only an entirely unknown family that falls back.

### Ordering, across the change of scheme

Comparisons run on the release each constant declares, compared one digit group at a time - never on
a number folded out of the constant's name. That is what keeps `v26_1.isHigher(v1_21_R7)` true:
26 is simply greater than 1, while any number built by gluing `26` and `1` together happens to sit
above one built from `1` and `21` only by luck.

`MCVersion`'s helpers answer per release **family**, so every `1.16.x` server is `v1_16` and every
`26.2.x` server is one version.

## Detecting the server software

`ServerSoftware.getCurrent()` answers which server this is, detected once by a class only that software ships:

| Constant | Marker class | Hybrid |
|---|---|---|
| `CRUCIBLE` | `io.github.crucible.api.CrucibleEventBus` | yes |
| `ARCLIGHT` | `io.izzel.arclight.api.Arclight` | yes |
| `YOUER` | `com.mohistmc.youer.Youer` | yes |
| `MOHIST` | `com.mohistmc.forge.MohistEventBus` or `com.mohistmc.api.event.BukkitHookForgeEvent` | yes |
| `CATSERVER` | `catserver.api.bukkit.ForgeEventV2` | yes |
| `PAPER` | `io.papermc.paper.configuration.Configuration` or `com.destroystokyo.paper.PaperConfig` | no |
| `SPIGOT` | `org.spigotmc.SpigotConfig` | no |
| `CRAFTBUKKIT` | `org.bukkit.craftbukkit.Main` | no |
| `UNKNOWN` | none of the above | no |

The table is the detection order and the first match wins. Every hybrid bundles a Paper or Spigot API, so hybrids
come first; Youer is a MohistMC build and comes before Mohist (Youer 1.21.1 build 920 ships none of the Mohist
markers, but nothing promises a later build will not). Paper forks such as Purpur answer `PAPER`.

```java
if (ServerSoftware.ARCLIGHT.isCurrent()) { ... }
if (ServerSoftware.getCurrent().isHybrid()) { ... }
```

`MCServerType` is something else: the owner's personal server networks, not server software.

## Writing version-aware code

The idiom is to gate a call behind a version check so the same JAR runs everywhere. The item builder does
exactly this - custom model data only exists from 1.13, so it is guarded:

```java
if (MCVersion.getCurrent().isHigherEquals(MCDetailedVersion.v1_14_R1)) {
    meta.setCustomModelData(modelData);
}
```

Some features are registered conditionally at startup for the same reason - for example the enchantment
[item data part](Items-and-NBT) is only registered on 1.21+, and enchant-glow uses a durability
enchantment on 1.7.10 where the modern approach is unavailable.

### When a version check is not enough: the class/interface flip

A version check only decides whether a line *runs*. It cannot help when a Bukkit type changed between
being a class and being an interface, because the call opcode (`invokevirtual` vs `invokeinterface`)
is chosen when the code is compiled and frozen in the `.class` file. The member is present on both
sides, so nothing at the source level sees the difference - the JVM throws
`IncompatibleClassChangeError` at the call.

Two types have done this, and not on the same release:

| type | class up to | interface from |
|---|---|---|
| `org.bukkit.inventory.InventoryView` | 1.20.6 | 1.21 |
| `org.bukkit.block.Biome` | 1.21.1 | somewhere in 1.21.2 - 1.21.11 |

There are only two cures, in this order:

1. **Reach the value without naming the flipped type.** Usually possible and always better, because
   the reference simply stops existing. `InventoryEvent.getInventory()` returns exactly
   `getView().getTopInventory()` and is declared by the event class, which never changed shape; the
   bottom half of a crafting view is the crafter's own inventory, so `getWhoClicked().getInventory()`
   answers it. All three of this core's `InventoryView` uses went away that way.
2. **One artifact per shape.** When the type has to be named - `Biome.values()` has no substitute -
   the code moves into a `minecraft/modules/*` artifact compiled against that era, and a dispatcher
   loads the matching one by `Class.forName`. `BiomeAccess` does this, and it asks
   `Biome.class.isInterface()` rather than comparing versions, because the flip points differ per
   type and a version number would pick the wrong artifact on 1.21.0.

Reflection is deliberately **not** on that list: it silences the compiler, and a compile error is the
only thing that reports a shape change before a user's server does.

### `checkLinkage` - the build refuses what a supported server cannot link

`./gradlew checkLinkage` (wired into `check`, so `build` runs it) reads the constant pool of every
compiled class and, for each `org/bukkit` reference, asks the API jar of each supported era whether
the member exists **and** whether the reference's tag matches the shape that era declares. Pinning
`spigot-api` never provided this: a pin refuses nothing, it only fails to offer.

A reference that a supported server genuinely cannot resolve but that a guard keeps it from reaching
is declared in `tools/linkage-allowlist.txt`, one line per reference, each naming the guard. A
reference with **no** guard is a defect, not an allowlist entry.

`shadowJar` then runs `checkEmbeddedLinkage` over the finished jar: every reference a class in it makes
to a `br/com/finalcraft/` class has to land on a class **and** member the jar itself carries, with the
shape the call was compiled for. That is the guard for the libraries embedded from other repositories
(EveryLibs, EveryDatabase, EveryConfig, ECNmsUtils): each compiles against its own idea of the others, and
a member missing from the version the jar actually carries would otherwise surface only on a server. The
relocated packages libby downloads at runtime (`br/com/finalcraft/everydatabase/libs/`) are not in the jar
by design and are not asked about; a class only another platform loads is declared in the same allowlist
as `embedded class <reference> <site>  # <the guard>`.

## NMS (ECNmsUtils)

What has to touch the server's own classes (`net.minecraft.*`, `org.bukkit.craftbukkit.*`) lives in
**ECNmsUtils** (`br.com.finalcraft:ECNmsUtils`), a separate library with its own repository and version
that depends on nothing of the core. `evernifecore-minecraft` embeds it unrelocated, so a plugin that
compiles against the core already sees `br.com.finalcraft.ecnmsutils.*`.

```java
import br.com.finalcraft.ecnmsutils.NMSUtils;

if (NMSUtils.isSupported()) {
    String id = NMSUtils.get().items().getRegistryName(itemStack);       // "minecraft:stone"
    Object handle = NMSUtils.get().entities().asMinecraft(entity);
    List<String> names = NMSUtils.get().registries().oreDictionary().getOreNamesFrom(itemStack);
}
```

- **One subject per accessor**: `items()` (registry name, `fromRegistryName(id, amount, meta)`, localized
  name, `asBukkit`/`asMinecraft`, `validateHandle`, `isTool/isSword/isArmor/isHelmet/isChestplate/isLeggings/isBoots`),
  `entities()` (registry name, `asBukkit`/`asMinecraft`, `isFakePlayer`), `blocks()` (the registry name of a
  block `Material`, since ECNmsUtils 2.1.0), `worlds()` (`asBukkit`/`asMinecraft`) and `registries().oreDictionary()`.
- **`NMSUtils.get()` is never `null`.** On a revision the library has no bridge for, every subject throws
  `UnsupportedOperationException` naming the server it saw; code that can run there branches on
  `NMSUtils.isSupported()`. `NMSUtils.revision()` answers which bridge is serving (`V1_7_R4`, `V1_12_R1`,
  `V1_16_R3`, `V1_20_R1`, `V1_20_R2`, `V1_21_R1`).
- **The revision is ECNmsUtils' own reading** of the CraftBukkit package and `Bukkit.getBukkitVersion()`,
  not `MCVersion`: Paper 1.21.1, which has no relocated package, resolves through the reported release.
- **The item dictionary exists on every served revision**, in that revision's own names: the Forge
  `OreDictionary` up to 1.12.2 (`logWood`, `ingotCopper`), the item tags from 1.16.5 on (`minecraft:logs`,
  `c:ingots/copper`), modded entries included on a hybrid. Nothing translates between the two vocabularies.
  On plain Spigot 1.12.2, which has neither, it answers empty.
- `items().asBukkit(Object)` is a mirror on 1.7.10 (writes reach the Minecraft stack) and a copy everywhere
  else.

The item identifier grammar `<registry name> [amount] [meta] [{snbt}]` is the core's, not the library's:
`FCItemUtils.fromMinecraftIdentifier` splits it, asks `items().fromRegistryName(...)` and applies the snbt
through the NBT-API, the same route `getMinecraftIdentifier` reads it back with. The `nms` suite of
[In-Server Conformance](In-Server-Conformance) proves the bridge on the five servers of the matrix.

## World height: `IPlatform.getWorldHeight(world)`

`EverNifeCore.getPlatform().getWorldHeight(worldName)` answers the block Y range of a world, both ends
inclusive (`WorldHeight.getMinY()` / `getMaxY()`), and never throws. On Bukkit from 1.17 it reads the world
itself (`World.getMinHeight()`, `getMaxHeight() - 1`), so the nether and the end start at 0 where the
overworld starts at -64. Below 1.17 a loaded world answers `0..getMaxHeight() - 1`; a world that is not loaded
answers `0..255`, or `-64..319` from 1.18. Hytale answers one height for every world (`ChunkUtil.MIN_Y..HEIGHT_MINUS_1`). A region shape with an
unbounded Y (`CuboidShape.ofUnboundedY`) is read against this range - the `info` verb prints both.

## CraftBukkit access by reflection

Outside the embedded ECNmsUtils, nothing in EverNifeCore compiles against `net.minecraft.*` or
`org.bukkit.craftbukkit.*`. Where the core
genuinely needs an implementation class (a handful of spots, such as resolving `CraftPlayer`), it builds
the class name as a string and looks it up at runtime - the class resolves against the real server, so no
compile-time jar is needed. This is why the build needs no CraftBukkit dependency at all - see
[Building from Source](Building-from-Source).

The package layout is version knowledge, so it lives with the version:
`MCDetailedVersion.getCraftBukkitClassNames("entity.CraftPlayer")` hands back the candidates for the
running era, most likely first, and the caller takes the first that loads. Up to 1.20.4 that is the
relocated name and then the plain one; from 1.20.5 there is only the plain one, and no relocated name
is invented for a version that never had one.

The **Forge side of a hybrid server** is the one route resolved that way from end to end - class,
field and method, all from strings, with no Forge artifact on any compile classpath. It is what lets a
single adapter serve eras that disagree about types, and it carries the full cost described above: on
that route the compiler verifies nothing at all, so a real hybrid of that era is the only test there
is. See [Forge Hybrids](Forge-Hybrids).

## The compatibility modules

Under `minecraft/modules/` sit three version-specific modules: `v1_7_10`, `v1_12_2` and `v1_16_5`. Despite
their names, **these are WorldGuard / WorldEdit compatibility layers, not NMS code** - they wrap the
region and cuboid APIs of those plugins, whose shapes changed across WorldGuard 6 / 7 and WorldEdit 6 / 7.
The core selects the right wrapper for the running server so the [protection](Integrations) and world-edit
integrations present one stable interface regardless of the installed WorldGuard/WorldEdit generation.
Neither plugin is required: `WGPlatform.isPresent()` / `WEPlatform.isPresent()` say whether it is installed, and
loading `WGPlatform` or `WGFlags` without WorldGuard does not throw. A region snapshot (`RegionTerrain.snapshot`) is the
one feature that needs WorldEdit on Bukkit; the change journal works without it.

A fourth, `modern`, exists for a different reason: it is the only module compiled against a post-flip
API, and it holds the 1.21+ shape of the types described above. Its counterpart, the pre-flip shape,
lives in `VersionedPlugins`. That is why those two do not share the project-wide `spigot-api` pin -
each names its own (`libs.spigot.api.legacy` / `libs.spigot.api.modern`), set to the *floor* of the era
it serves so nothing newer than the oldest server in that era can reach it.

Because they touch neither `net.minecraft.*` nor `org.bukkit.craftbukkit.*`, these modules are pure
plugin-API compatibility shims. They compile to Java 8 bytecode for the 1.7.10 floor - see
[Java Versions and Toolchains](Java-Versions-and-Toolchains).

## Practical range notes

- **1.7.10** is the oldest supported floor (validated on Crucible + Java 21). Item/GUI NBT depends on the
  bundled Item-NBT-API resolving the server's mappings; on some non-standard forks the NBT self-test may
  report a failure at boot, in which case only item/GUI NBT is affected - see [Items and NBT](Items-and-NBT).
  WorldEdit there keeps tile entities (chest items, sign text) only with WorldEdit Forge
  (https://github.com/GTNewHorizons/worldedit-gtnh) in `mods/` beside the plugin - see [Integrations](Integrations).
- **1.8 - 1.20.4** run on Spigot/Paper with versioned packages, so the package alone names the revision.
- **1.20.5 onwards** dropped the versioned package; the reported release is what detection reads there.
- **26.x** is the year-based scheme (year, drop, hotfix): `26.1`, `26.1.1`, `26.1.2`, `26.2`. The
  drop sits where the minor used to, so a hotfix of a known drop resolves like a patch of a known
  family, and an unheard-of drop is as unknown as an unheard-of `1.x` family.

## See also

- [Forge Hybrids](Forge-Hybrids) - what runs on a Bukkit+Forge hybrid, and on which of them it has
  been measured.
- [Items and NBT](Items-and-NBT) - version-gated item features and the NBT self-test.
- [Integrations](Integrations) - WorldGuard/WorldEdit, which the compatibility modules back.
- [Java Versions and Toolchains](Java-Versions-and-Toolchains) - the Java 8 bytecode floor and Jabel.
- [Building from Source](Building-from-Source) - why no CraftBukkit jar is required.
