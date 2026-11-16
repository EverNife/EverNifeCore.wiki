# Items and NBT

EverNifeCore builds `ItemStack`s through a fluent **recipe** that adds NBT support and color-code
parsing. The same description drives the **item-data-part** system: a string-list representation of an
item you can store in config and rebuild later, plus the item-comparison layer built on it.

## Building items

`FCItemFactory` is the entry point. Every factory method returns an `FCItemBuilder`:

```java
import br.com.finalcraft.evernifecore.minecraft.itemstack.FCItemFactory;
import br.com.finalcraft.evernifecore.minecraft.itemstack.itembuilder.FCItemBuilder;

FCItemBuilder builder = FCItemFactory.from(Material.DIAMOND_SWORD);
FCItemFactory.from("minecraft:diamond_sword");   // Bukkit OR Minecraft identifier (no NMS bridge: vanilla ids only)
FCItemFactory.from(existingItemStack);           // clones the stack into a recipe
FCItemFactory.from(itemDataLines);               // a block of "key:value" lines, read now
```

The builder is fluent; `build()` produces the finished `ItemStack`:

```java
ItemStack reward = FCItemFactory.from(Material.DIAMOND_SWORD)
        .displayName("&bExcalibur")              // color codes are translated for you
        .lore("&7A legendary blade", "&7+10 damage")
        .amount(1)
        .addEnchant(Enchantment.DAMAGE_ALL, 5)
        .addItemFlags(ItemFlag.HIDE_ATTRIBUTES)
        .setGlow()
        .setUnbreakable()
        .build();
```

Common builder methods:

| Method | Effect |
|---|---|
| `displayName(String)` | Sets the name; color codes translated via `FCColorUtil`. |
| `lore(String...)` / `lore(List<String>)` | Sets lore; color-translated, split on `\n`. |
| `lore(Consumer<List<String>>)` / `lore(Function<...>)` | Edit the lore the recipe holds so far. |
| `amount(int)` / `durability(int)` | Stack size / durability. |
| `material(Material \| String \| ItemStack)` | Start over from another base; the recipe replays over it. |
| `addEnchant(Enchantment[, level[, ignoreLevelRestriction]])` | Add an enchantment. |
| `removeEnchantment(Enchantment)` | Remove an enchantment. |
| `addItemFlags(ItemFlag...)` | Hide attributes/enchants/etc. Repeated calls pile up. |
| `setGlow([boolean])` | Enchant-glow without visible enchants (uses a durability enchant on 1.7.10). |
| `setUnbreakable([boolean])` | Unbreakable flag (falls back to raw NBT below 1.11). |
| `setCustomModelData(int)` | Custom model data (1.14+; refused by name below). |
| `setColor(Color)` | Dye color for leather armor. |
| `setPDC(Consumer<PersistentDataContainer>)` | Edit the persistent data container (1.14+). |
| `editNbt(Consumer<ReadWriteNBT>)` | Write into the item's tag. |
| `queryNbt(Function<ReadableNBT, T>)` | Read the item's tag. |

### Nothing happens until `build()`

A builder is a **recipe**: every call remembers an intention, and `build()` is the one moment an item
exists. That is what lets a recipe be written and passed around on a JVM with no server behind it.
What can be judged without a server still is - `FCItemFactory.from("dirtt")` throws right there, on
the line that wrote it, and a block of lines is read at `from(...)` and not three calls later.

`material(...)` **replaces the base and the recipe replays over it**, so everything asked for before
it survives the change:

```java
FCItemFactory.from(Material.STONE)
        .setGlow()
        .addItemFlags(ItemFlag.HIDE_ENCHANTS)
        .material(Material.DIAMOND)      // the flag and the glow are still there
        .build();
```

### When the server cannot do everything

`build()` always answers an `ItemStack`, applying whatever this runtime supports. When you need to
know that something was left out, ask one step further:

```java
BuiltItem built = FCItemFactory.from(lines).materialize();
built.getItemStack();      // what this runtime could build
built.getRefused();        // each: the part key + why this runtime refused it
built.getProblems();       // lines of the source block that could not be read
built.isComplete();        // whether it is everything that was asked for
built.requireComplete();   // the strict door: throws IncompleteItemException naming what is missing
```

A refusal is a **capability answer**, not a complaint about your file: `enchant:` on a 1.12.2 server
answers with the version it needs and the way to write it anyway (the `nbt:` hatch).

### Converting to other shapes

`FCItemBuilder` can hand the finished stack to any class with a single-`ItemStack` constructor:

```java
builder.as(MyHolder.class);   // any class with a (ItemStack) constructor
```

There are also `apply(Consumer<FCItemBuilder>)` and `applyIf(Supplier<Boolean>, Consumer<...>)` for
conditional builder branches, and `applyMaterialIfExists(String)` which swaps the base only if the
identifier resolves on this server.

## NBT

NBT support is provided by the bundled **Item-NBT-API** (`de.tr7zw.changeme.nbtapi`). Tag writes are
staged like every other edit and applied **after** the metadata, in a single round trip:

```java
ItemStack tagged = FCItemFactory.from(Material.PAPER)
        .displayName("&eQuest Token")
        .editNbt(nbt -> {
            nbt.setString("quest_id", "find_the_key");
            nbt.setInteger("stage", 2);
        })
        .build();
```

`editNbt(Consumer<ReadWriteNBT>)` writes; every call joins the same batch. `queryNbt(Function<ReadableNBT, T>)`
reads, and it is the one door that refuses out loud - a query has no reduced answer, so on a runtime
with no working NBT it throws naming what is missing instead of answering an empty tag.

A recipe that writes into the tag builds a server-backed stack (a `CraftItemStack`): a plain Bukkit
`ItemStack` can only carry a tag through its `ItemMeta`, and the 1.7.10 metadata drops every key it does
not know. Keep the stack `build()` returned - see
[On 1.7.10 a custom tag written onto a plain `ItemStack` is lost](Gotchas-and-Pitfalls#on-1710-a-custom-tag-written-onto-a-plain-itemstack-is-lost).

### `FCNBTUtil` - nbt outside a recipe

`minecraft.util.FCNBTUtil` is the one door for nbt anywhere else. Every read and write on a live object is
scoped: `read*` hands the tag to a function and returns its answer, `modify*` hands it to an editor and applies
every change in one round trip. A tag never leaves its scope - returning it, or a piece of it, from a `read*`
function throws - so nothing holds a stale view of an object that changed meanwhile.

| Target | Read | Write | Needs |
|---|---|---|---|
| SNBT text | `parse(String)`, `isEmpty(ReadableNBT)` | `createEmpty()` | - |
| Item | `readItem(item)` (read-only copy), `readItem(item, fn)` | `modifyItem(item, editor)` -> `ItemStack` | - |
| Entity, players included (whole tag) | `readEntity(entity, fn)` | `modifyEntity(entity, editor)` | - |
| Entity plugin data (PDC) | `readEntityData(entity, fn)` | `modifyEntityData(entity, editor)` | 1.14 |
| Tile entity (whole tag) | `readTileEntity(state, fn)` | `modifyTileEntity(state, editor)` | - |
| Tile entity plugin data (PDC) | `readTileEntityData(state, fn)` | `modifyTileEntityData(state, editor)` | 1.14 |
| Plugin data on any block position | `readBlockData(block, fn)` | `modifyBlockData(block, editor)` | 1.16.4 |
| Plugin data on a chunk | `readChunkData(chunk, fn)` | `modifyChunkData(chunk, editor)` | 1.16.4 |
| Gzipped `.dat` file | `readFile(file)` (a missing file reads empty) | `writeFile(file, nbt)` | - |

Below the version in the last column the call throws an `NbtApiException` naming the version it needs.

```java
String questId = FCNBTUtil.readItem(item, nbt -> nbt.getString("quest_id"));

ReadableNBT nbt = FCNBTUtil.readItem(item);          // several values, one copy
String id = nbt.getString("quest_id");
Integer stage = nbt.getInteger("stage");

item = FCNBTUtil.modifyItem(item, tag -> tag.setInteger("stage", 3));
```

**Continue with the stack `modifyItem` returns.** On a stack the server owns - what
`player.getInventory().getItem(slot)` hands out - the write lands on the player's item in place and the same
object comes back: no `setItem` needed. A `new ItemStack(...)` is copied into a server-owned stack that carries
the write, and is left as it was.

`nbt:` means **custom data on every version**. From 1.20.5 on the server keeps that under
`minecraft:custom_data` and offers a typed side as well, which has its own key: `components:`.

> The NBT layer needs Item-NBT-API to resolve the server's NMS mappings. On startup the plugin runs an
> NBT self-test and logs the outcome; if it fails (some non-standard forks), item/GUI NBT is disabled but
> the rest of the plugin still starts. See [Version Compatibility](Version-Compatibility).

## Item data parts

An item is described **once, in both directions**. `ItemDataPart<V>` is one concept - a name, a lore,
a tag - with a value type of its own and four methods over it:

| Method | Direction | Needs a server |
|---|---|---|
| `parse(String)` | text to value | no |
| `format(V)` | value to text | no |
| `apply(V, ItemStack)` | value to item | yes |
| `extract(ItemStack)` | item to value | yes |

The pure pair is a law - `parse(format(v))` answers `v` - and it is what stops reading and writing
from drifting apart. `ItemEngine` derives the whole text layer from it, once:

```java
import br.com.finalcraft.evernifecore.minecraft.itemstack.engine.ItemEngine;

// Item -> string list (round-trips through config), plus what could not be answered.
ItemDescription description = ItemEngine.get().read(item);
description.getLines();      // [ "type:DIAMOND_SWORD", "amount:1", "name:&bExcalibur", ... ]
description.getRefusals();   // parts this server is new enough for but lacks a capability to read
description.getFailures();   // parts that broke - a defect to report, not a gap to live with
description.isComplete();

// String list -> item.
ItemStack rebuilt = FCItemFactory.from(description.getLines()).build();
```

A part the server is **too old** for is not a gap in a read: no item there carries its concept, and
whatever older form of it exists is still in the tag, which `nbt:` emits. The hatch leaves out only
what an active key already writes - on 1.7.10 an enchanted sword reads as `nbt:{ench:[...]}`, and a
leather armour's `display.color` survives next to its `name:`. From 1.20.5 the tag is custom data only
and the hatch leaves out nothing.

`FCItemBuilder.toDataPart()` is the same reading of the item the recipe builds.

The canonical key is the **one spelling a read emits**; aliases are absorbed on parse and never
written back:

| Key | Aliases | Requirement |
|---|---|---|
| `type` | `id`, `material`, `identifier` | any |
| `durability` | `damage`, `subid` | item metadata |
| `amount` | `number` | any |
| `CustomModelData` | - | 1.14+ |
| `hideflags` | `itemflag`, `hideflag`, `flag`, `itemflags`, `flags` | 1.8+ |
| `name` | `text`, `title` | item metadata |
| `lore` | `description` | item metadata |
| `nbt` | `rawnbt` | the NBT library |
| `components` | - | 1.20.5+ |
| `enchant` | - | 1.13+ and an enchantment registry |

A few shapes are worth knowing:

- **`amount:1` is always written.** The canonical file is a surface to edit, not a minimal dump: a
  line that is already there costs one keystroke to change, an absent one costs the whole line.
- **`lore:` is one line of the file per line of lore.** `\n` breaks a line; `#` is an ordinary
  character. Many `lore:` lines pile into one block, and the block **replaces** the item's lore.
- **`name:` and `lore:` keep the spaces around their value**, because that is how text is centred.
  Every other key drops them: a number, a material or a flag has no space of its own.
- **`hideflags:` still joins several with `#`**, because no flag name contains one. `all` hides
  everything. The block **replaces** the item's flags, the same way the lore does, so a flag the
  block does not name is shown again. A flag this server has no name for is left out with a warning;
  a line naming none it knows is refused.
- **`amount:` counts from 1 and `durability:` from 0.** A value below the floor is refused naming
  it, instead of producing a stack that vanishes or an item at maximum damage.
- **`type:AIR` is refused**: AIR is the absence of an item, so retyping into it would erase
  everything else the block wrote.
- **`enchant:` is `namespace:key:level`** - the level is what follows the *last* `:`.
- **`nbt:` and `components:` are SNBT leaves**, braces included.
- **`!` is a reserved first character of a key** and registering one is refused.

Whether a part works here is negotiated **once per runtime** and kept, refusals included, so a line
naming a part this server cannot support gets an answer that names the limit.

## Comparing items

`ComparableItem` is a lightweight value-matcher: two items match when their material (and, for
`ComparableItemComplex`, their NBT) agree. `ItemEngine.get().isSimilar(base, other, exceptKeys, compareAmount, considerNbt)`
compares two stacks part-by-part - each part answering with the very value it reads and writes - and
lets you exclude specific keys. These are the primitives shops and reward systems use to recognise a
configured item at runtime.

### The data value of an `ItemSpec` and an `ItemMatcher`

The platform-neutral `item.ItemSpec` (`:common`) carries an optional data value: the colour of a pre-1.13 wool
(`minecraft:wool` with `14` is red), the damage of a tool - what Bukkit's `ItemStack.getDurability()` answers.
`getData()` is `-1` when unspecified (the default, and always on Hytale); `withData(int)` sets it (below `-1` is
refused). `ItemSpec.equals` includes it.

```java
ItemSpec redWool = ItemSpec.of("minecraft:wool", 16).withData(14);
ItemMatcher onlyRed = ItemMatcher.of("minecraft:wool", 14);   // or ItemMatcher.of("minecraft:wool").withData(14)
ItemMatcher anyWool = ItemMatcher.of("minecraft:wool");       // getData() == -1: any colour
```

A matcher compares the data only when both sides specify one, so `of("minecraft:wool", 14)` no longer takes white
wool, and a spec with `-1` matches any. The Bukkit inventory describes every stack with its `getDurability()` (0 for
a plain one) and builds what it hands out with the spec's data; the chest draws a spec's data before 1.13 (from 1.13
the colour is in the id). The stock `give-item` effect and `item` cost take an optional `data`
(`{type: give-item, item: minecraft:wool, amount: 4, data: 14}`), and a pending delivery keeps it.

## Registering your own part, extra inventory or inv item

Each is owned by the plugin that registers it and leaves when that plugin does - no call on disable:

```java
ItemEngine.get().register(pluginData, PartRegistration.of("mykey", ItemRequirement.base(), new String[]{}, MyPart::new));
ExtraInvManager.registerFactory(pluginData, new MyBackpackFactory());   // id taken by another plugin -> IllegalStateException
InvItemManager.register(pluginData, new MyBackpackItem());              // same for its id or material
```

The parts the engine ships with have no owner (`RegisteredPart.getOwner()` is `null`) and never leave. The same plugin
registering an extra inventory or inv item again (a reload) replaces its own.

## Testing item code

`ItemEngine.install(ItemRuntime)` puts the engine on a runtime you name, and `ItemEngine.uninstall()`
hands the JVM back. That is how a test stands on a 1.12.2 server it is not running, or on a JVM with
no server at all, without a single reflection hack in the item path. See `ItemRecipeScenariosTest` and
`ItemDataPartRoundTripTest` for what that buys.

## See also

- [Configuration](Configuration) - `ItemStack` is a registered config type, so you can store one directly.
- [Version Compatibility](Version-Compatibility) - which item features exist on which Minecraft version.
- [Integrations](Integrations) - the optional third-party plugins EverNifeCore talks to.
