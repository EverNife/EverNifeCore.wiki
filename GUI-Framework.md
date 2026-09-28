# GUI Framework

**What this page covers:** the inventory-screen framework in `br.com.finalcraft.evernifecore.minecraft.gui`
- how a screen is described, how the server owner restyles it without touching code, how a screen that
is *about* a player differs from one that is merely *shown to* one, and how a region the player may
really take items out of works.

The framework is Bukkit-only: it lives entirely in `:minecraft` and nothing in `common` knows about
it. It wraps no third-party library.

---

## The one idea to hold on to

**A `Gui` is a description, not a window.** It holds no `Inventory`, it is not an `InventoryHolder`,
and the same `Gui` instance opens for any number of players. What owns a container is a **`GuiView`**,
one per viewer, created when the screen opens and torn down when it closes.

Everything that follows is a consequence of that: state declared inside a component belongs to one
viewer, `open` answers a future rather than a window, and a screen re-renders by writing only the
slots whose contents changed.

---

## Three levels, and only the level you need

| Level | What you write | Buy it when |
|---|---|---|
| 1 - base API | one method: `Gui.of(3).title(...).icon(...).open(player)` | the screen fits in the command that opens it, and nobody will restyle it |
| 2 - layout | a `@GuiLayout` class + the yml it seeds | the server owner will want to move an icon, rename it or translate it |
| 3 - a screen class | a subclass of `Gui` / `ResultGui` / `LayoutGui` / `LayoutResultGui` | the screen is about a player, answers a value, or is opened from more than one place |

Nothing forces you up a level. Level 1 needs no second file.

---

## Level 1 - the base API

```java
import br.com.finalcraft.evernifecore.minecraft.gui.Gui;
import br.com.finalcraft.evernifecore.minecraft.itemstack.FCItemFactory;

Gui.of(3)                                              // three rows of nine
        .title("§9Your Profile")
        .icon(13, FCItemFactory.from(Material.DIAMOND)
                .displayName("§bLevel: §a" + profile.level)
                .lore("§7Coins: §6" + profile.coins, "", "§eClick to earn +10 coins")
                .onClick(ctx -> {
                    profile.addCoins(10);
                    ctx.getViewer().sendMessage("§a+10 coins!");
                    ctx.close();
                }))
        .open(player);
```

No listener registration, no `setCancelled`, no `InventoryHolder`.

`FCItemFactory` is the project's item builder, unchanged. What is new is the end of the chain:
`asIcon()` turns the built item into an `Icon`, and `onClick(...)` / `every(ticks)` do the same thing
and configure the icon in one step.

### Naming a slot

| Form | Meaning |
|---|---|
| `icon(int slot, Icon)` | the raw slot, **0-based** |
| `icon(SlotSet, Icon)` | every slot of the set |
| `Slots.of(10, 11, 12)` | those raw slots |
| `Slots.at(row, column)` | **1-based** on both coordinates |
| `Slots.box(firstRow, firstColumn, lastRow, lastColumn)` | a rectangle, 1-based |
| `Slots.row(n)` / `Slots.column(n)` | a whole row / column |
| `Slots.border()` | the outer ring |
| `Slots.all()` | every slot of the window |

The raw form and the row/column form are **different methods on purpose**: an `int` is always a raw
0-based slot, and `Slots.at` is always 1-based, so the two can never be confused at a call site.

### Window types

`Gui.of(int rows)` is a chest of 1-6 rows. `Gui.of(GuiType)` is one of the fixed-size windows:
`CHEST`, `HOPPER`, `DISPENSER`, `BREWING`, `WORKBENCH`. `rows` is ignored by everything but `CHEST`,
and an illegal row count fails on the line that wrote it, not later when the window is asked for.

### Nothing is clickable until it is opened up

The default click policy is `ClickPolicy.DENY_ALL`: items cannot be taken, placed, dragged or
shift-moved anywhere on the screen. `policy(...)` changes the default for slots no region claims;
[an editable region](#editable-regions---storage) is the normal way to open a specific area up.

### Opening

```java
CompletableFuture<GuiView> opened = gui.open(player);
```

The future completes **once the server has confirmed the window is open**, not when `open` returns.
It completes exceptionally when the platform refuses - the player is sleeping, is leaving, or another
plugin cancelled the open - and the refusal is logged either way, so ignoring the future is fine.
Until that confirmation nothing is registered and nothing is scheduled, which is what stops a refused
open from leaking a task and a `Player` reference.

### Other declarations on `Gui`

| Method | What it does |
|---|---|
| `title(String)` / `title(Supplier<String>)` | the window title; the supplier form is read again on every render. On a screen built from a layout, a title set here outranks the file's for every viewer - left alone, the title follows each viewer's own language |
| `debounce(long millis)` | how long after an accepted click the next one is ignored. Default `Gui.DEFAULT_DEBOUNCE_MILLIS` (200); `0` switches it off |
| `onClose(Consumer<CloseContext<L>>)` | runs when the screen goes away for **any** reason - closed, disconnected, world change, framework shutdown. It does **not** follow that `CloseContext.getReason()` tells those apart: see [the gotcha](Gotchas-and-Pitfalls#closereasondisconnected-and-world_changed-never-arrive-on-any-server-we-have-measured) |
| `addReplacer(...)` | placeholders the whole screen answers for, title included; replacers compose instead of replacing |
| `addRegion(Region)` | a named area with its own click policy |

> **A title change costs a reopen.** The vanilla protocol has no way to rename an open window, so the
> container is replaced and the player sees one frame of flicker. The view itself survives - component
> state, scheduled tasks and the back stack are all preserved. A title that changes every tick will
> flicker every tick.

---

## State and components

A **component** is a group of slots that render together and re-render alone. The lambda runs **once
per viewer**, when their view is built.

```java
gui.addComponent(c -> {
    MutableState<Integer> page = c.remember(0);          // this viewer's own page
    c.render(w -> w.icon(22, pageIcon(page.get())));
});
```

| Call | What it gives you |
|---|---|
| `c.remember(T initial)` | a `MutableState<T>` created here - **private to this view** |
| `c.remember(State<T>)` | subscribes to a state declared outside - **shared** |
| `c.watch(Supplier<T>)` | a state that polls a snapshot of something the gui does not own |
| `c.watch(Supplier<T>, long intervalTicks)` | the same, on a slower clock |
| `c.every(long ticks)` | re-render this component on a fixed interval |
| `c.invalidate()` / `c.renderNow()` | mark stale / render immediately |

`State` itself has two static factories:

```java
State.of(initial)                        // a standalone state any number of components may share
State.bound(section::getPage, section::setPage)   // read and written somewhere else; survives the screen
```

`State.bound` is the one for a value that lives in a `PDSection`: it owns nothing, so closing the
menu and opening it again reads the same value back, and the section's own setter is where
`markDirty()` already happens.

> **There is no "global remember", by design.** A `Gui` is a description that opens for everybody; a
> state created inside `addComponent(...)` is created once per viewer. If one existed and were the
> default, one player turning a page would move everyone else's screen - a bug that is invisible in a
> test with a single player. State meant to be shared is named, and naming it is `State.of(...)`.

A shared state does not leak: subscribing through `remember(State)` registers a listener the view
cancels when it closes. What it does cost is breadth - one `set` wakes every subscribed view.

---

## Icons: click, states, visibility, animation

`icon(...)` on a screen with a layout answers an **`IconBinder`**; the same configuration also exists
directly on an `Icon`.

```java
icon(l -> l.MODE)
        .states(Mode.class, mode::get)            // a typed alternative look per enum constant
        .visibleWhen(() -> player.isOp())         // re-checked once a tick while the screen is open
        .dependsOn(mode)                          // re-render when this state is invalidated
        .every(20)                                // ... and once a second regardless
        .onClick(ctx -> { mode.set(next); ctx.refresh(); });
```

| Call | Meaning |
|---|---|
| `onClick(Consumer<ClickContext>)` | what a click runs |
| `states(Class<E>, Supplier<E>)` | typed states; `state(Supplier<String>)` is the dynamic form |
| `cycle(Class<E>)` / `cycle(String...)` | a click that advances to the next state |
| `visibleWhen(Supplier<Boolean>)` | live visibility, looked at once per tick |
| `visibleWhen(Supplier<Boolean>, long checkEveryTicks)` | the same on a cheaper clock; `0` means "only when a `dependsOn` state says so" |
| `dependsOn(State<?>...)` | re-render when any of them is invalidated |
| `every(long ticks)` | re-render on a fixed interval |
| `render(Consumer<Icon>)` | how the icon is rebuilt on each render |

`visibleWhen` **composes** with `IconData.permission` - both have to say yes.

### `ClickContext`

```java
ctx.getViewer()      // the Player with the window open. Always exists
ctx.getSlot()        // the raw slot clicked
ctx.getClickType()   // the Bukkit ClickType
ctx.getCursor()      // what is on the cursor
ctx.getIcon()        // the icon that was clicked
ctx.allowMove()      // let THIS click move items, overriding the screen's policy
ctx.close()          // close on the next tick
ctx.refresh()        // render every icon again
ctx.sound(Sound)     // ... and the volume/pitch overload
ctx.open(gui)        // push a screen on top; see Navigation
ctx.back() / ctx.back(value)
ctx.replace(gui)
ctx.askOnChat(...)   // ask for a value no button can express
```

---

## Lists and pagination

```java
gui.list(() -> shop.getProducts())
        .into(l -> l.PRODUCT)                              // the icon's slots ARE the page
        .pagedBy(l -> l.PREVIOUS_PAGE, l -> l.NEXT_PAGE)
        .render((product, icon) -> icon
                .addScope(PRODUCT_REPLACER, product)
                .onClick(ctx -> buy(ctx, product)));
```

`list(Supplier<List<T>>)` and `list(List<T>)` take the whole list. `list(ListComponent.PageSource<T>)`
answers one page at a time for a catalogue too big to materialise, and then needs `total(Supplier)` -
one page cannot say how many pages there are.

`spillIntoPageArrows(true)` lets the page-button slots hold entries while the whole list fits on one
page counting them: a 24-slot region with two arrows shows up to 26 entries on one screen (region
first, then previous, then next), and from 27 on it pages over the region alone with the arrows drawn.
Every page of a list keeps the same size either way.

The source is read whenever the list renders. What makes it render again is a `dependsOn(...)` state,
a page turn, a refresh, or the list's own clock - the source is never polled otherwise.

For entries that read a clock (a countdown, a cooldown left), give the list one with `every(long ticks)`:
while the screen is open it draws again every `ticks` (`every(20)` is once a second), reading the
source again on each pass.

```java
gui.list(() -> rewards.pending(player))
        .into(l -> l.REWARD)
        .every(20)                                         // countdowns tick once a second
        .render((reward, icon) -> icon.addScope(REWARD_REPLACER, reward));
```

---

## Level 2 - the layout the admin owns

A layout is appearance and position, seeded into a yml the server owner edits. **A layout never
carries an `onClick`**: behaviour belongs to the screen that opens the layout.

```java
@GuiLayout(title = "§9Profile of §f%playerdata_name%", rows = 3)
public class ProfileLayout extends LayoutBase {

    @IconData(slot = {13})
    public Icon LEVEL = FCItemFactory.from(Material.DIAMOND)
            .displayName("§bLevel: §a%profile_level%")
            .lore("§7Coins: §6%profile_coins%",
                    "",
                    "§eClick to earn +10 coins")
            .asIcon();

    @IconData(slot = {22})
    public Icon CLOSE = DefaultIcons.back();

    // ---- BackGround ----
    @IconData(slot = {0, 1, 2, 3, 4, 5, 6, 7, 8,
            9, 10, 11, 12, 14, 15, 16, 17,
            18, 19, 20, 21, 23, 24, 25, 26}, background = true)
    public Icon BACKGROUND = EnumStainedGlassPane.BLUE.asIcon();
}
```

*(from the plugin template, `minecraft/.../template/minecraft/gui/ProfileLayout.java` at `60d7b5d`)*

### `@GuiLayout`

| Attribute | Default | Meaning |
|---|---|---|
| `title()` | required | the window title, in whatever language `locale()` does not cover |
| `rows()` | `6` | rows of nine, 1-6; ignored by every `GuiType` but `CHEST` |
| `type()` | `GuiType.CHEST` | the window type |
| `integrateToPAPI()` | `false` | whether PlaceholderAPI runs over this screen's text, with the viewer as subject |
| `locale()` | `{}` | the title per language; `FCLocale.text` is the title |

### `@IconData`

| Attribute | Default | Meaning |
|---|---|---|
| `slot()` | required | raw, 0-based slots. An empty array is an icon that starts switched off |
| `permission()` | `""` | checked against **whoever is looking**, not the subject |
| `background()` | `false` | paints on the background layer, under the content |
| `order()` | `0` | who wins a slot two icons claim - lowest first, field name breaking a tie |
| `group()` | `""` | icons that knowingly share a position: same group never disputes |
| `locale()` | `{}` | name and lore per language - `text` is the name, `hover` the lore |

Declaring any language in `locale()` forbids naming that same icon through the builder: pick one
channel.

### The file the class seeds

The class **is** the file: `ProfileLayout` answers `guis/ProfileLayout.yml` under the owning plugin's
data folder, generated on first use. Everything the annotations declare is a **default** - whatever
the admin writes there wins.

```yaml
Settings:
  title: '§9Profile of §f%playerdata_name%'
  type: CHEST
  rows: 3
  integrateToPAPI: false
Layout:
  LEVEL:
    Slot: '[13]'
    DisplayItem:
      - 'type: DIAMOND'
      - 'name: §bLevel: §a%profile_level%'
      - 'lore: §7Coins: §6%profile_coins%'
  CLOSE:
    Slot: '[22]'
    DisplayItem:
      - 'type: ARROW'
```

The header the framework writes into the file is the only documentation the admin is guaranteed to
read, so it names each key and lists every `%placeholder%` the screen's own text mentions.

| Key under an icon | What it holds |
|---|---|
| `Slot` | `"[10,11]"`, a yaml list, or a bare number. An empty list switches the icon off |
| `Permission` | who sees it; absent means everyone |
| `DisplayItem` | the item, one entry per line: `type:`, `name:`, `lore:`, `nbt:`, `durability:`, ... |
| `States` | alternative looks, picked by the plugin at runtime. Each one takes a `DisplayItem` and a `Locale` of its own |
| `Locale` | name and lore per language; overrides the `name:`/`lore:` of `DisplayItem` |

Seeding is **key by key**, never section by section, so a plugin version that adds one icon adds one
key to a file that already exists. An icon the plugin no longer declares is **moved to
`_Quarantine`**, dated and commented, so the admin's customisation can be copied onto whatever
replaced it. Nothing is deleted.

Both `Settings.type` and `Settings.rows` are always written: an admin turning a chest into a hopper
needs the key to be there to change. `rows` means something only to a `CHEST`; every other type has a
size of its own and ignores it. A row count outside 1..6 costs one warning naming `Settings.rows` and
the screen opens with what the plugin declared - no icon is blamed for a setting none of them wrote.

### Two levels of localisation

1. **A `Locale:` block per icon, inside the base file.** Seeded automatically from the Java
   `@FCLocale`. It carries **text only** - `name:` and `lore:`, plus `Settings.Locale.<lang>.title`.
   The material, NBT, durability and model data live in `DisplayItem`, which is single: **a stone
   cannot become a sword here**, and the slot does not move. A named state has a `Locale:` of its
   own under `States.<name>.Locale.<lang>`, and while that state is on screen its words are the ones
   that answer - the icon's own text never paints over another appearance.
2. **An overlay at `guis/locale/<lang>/X.yml`.** The framework **never creates the folder, never
   creates the file and never writes anything into it**, however many languages the plugin declares.
   It is opt-in for the admin, forever. It is a partial override of **any** key - `Slot`,
   `DisplayItem`, `States`, `Settings.title` - so this is where a stone does become a sword and where
   a whole screen can differ per language.

Precedence: **overlay > the icon's `Locale:` block > `DisplayItem`/default**, and within each level
the yml (admin) beats the `@FCLocale` (Java). The overlay answers **key by key**, sections included:
naming one icon of `Background:` does not take the others away from that language. The overlay has
**no quarantine**: an unknown key there only warns, and is never moved. The file belongs to the admin.

A screen resolves the exemplar for the **viewer's own language** when it opens, so an overlay reaches
a player without a line of Java. An icon a binder (`icon(l -> l.X)`) or a list took over keeps the
copy the plugin bound to it: that copy is the plugin's to edit, and the overlay's answer would throw
those edits away.

### Two icons on one slot

Slot collision is a legitimate declaration, and it is declared:

```java
@IconData(slot = {52}, group = "mode") public Icon MODE_SELL   = ...;
@IconData(slot = {52}, group = "mode") public Icon MODE_AUCTION = ...;
```

- `group` says the position is shared on purpose: **members of one group do not dispute it**, and any
  icon from outside that lands there still warns - naming the group, not a member.
- `visibleWhen` is what decides at runtime which of them is on screen.
- With no `visibleWhen`, the winner of a contested slot is `(order, field name)` - the same winner the
  scan log and the click both name.

Reach for `group` + `visibleWhen` when the icons are genuinely different (own click, own permission,
own slot in the yml, and the admin able to separate them). Reach for **states** when it is the same
position and the same function with a different face: one entry under `States:` in the yml,
restyleable on its own, and no second `onClick` to keep in sync.

### Reading a layout

```java
Layouts.of(ProfileLayout.class)                       // cached; reads and seeds the file on first use
Layouts.of(ProfileLayout.class, "pt_br")              // with one language's overlay on top
Layouts.ifAvailable(ProfileLayout.class, () -> hasThatMod())   // Optional, empty when the condition is false
Layouts.reload(type) / Layouts.reloadAll(plugin)      // re-read the file; open screens re-render
```

`ifAvailable` is for a screen that depends on something this server may not have - a mod's registry,
another plugin. It is **absent rather than broken**, and empty is an answer the caller has to handle
instead of a null that fails later, far from whatever made it null.

`reload` drops every language of a layout from the cache, reads the file again and **re-renders the
screens that are open**, so nobody has to be kicked out of a menu to see a change.

`Gui.of(MyLayout.class)` is the short form of `Gui.of(Layouts.of(MyLayout.class))`.

---

## Level 3 - a screen class

Four base classes, one per combination of two questions:

| Is the screen about a player? | Does it answer a value to whoever opened it? | Base class |
|---|---|---|
| no | no | `Gui<L>` |
| no | yes | `ResultGui<R, L>` |
| yes | no | `LayoutGui<P, L>` |
| yes | yes | `LayoutResultGui<R, P, L>` |

```java
public class ProfileGui extends LayoutGui<PlayerData, ProfileLayout> {

    private static final RegexReplacer<PlayerProfile> PROFILE = new RegexReplacer<PlayerProfile>()
            .addParser("profile_level", profile -> profile.level)
            .addParser("profile_coins", profile -> profile.coins);

    public ProfileGui(PlayerData subject, PlayerProfile profile) {
        super(Layouts.of(ProfileLayout.class), subject);
        addReplacer(PROFILE, profile);

        icon(l -> l.CLOSE).onClick(ClickContext::close);

        icon(l -> l.LEVEL).onClick(ctx -> {
            profile.addCoins(10);
            ctx.refresh(); //the lore is read again from the replacer, so the new balance is on screen
        });
    }
}
```

*(from the plugin template, `minecraft/.../template/minecraft/gui/ProfileGui.java` at `60d7b5d`)*

### `getViewer()` is not `getPlayerData()`

| Method | Who it is |
|---|---|
| `ctx.getViewer()` (on the view and the `ClickContext`) | the `Player` with the window open. Always exists |
| `getPlayerData()` (on `LayoutGui` / `LayoutResultGui`) | the owner of the data on screen. **May be offline** |

Icon permissions are checked against the **viewer**; `%playerdata_*%` speaks about the **subject**.
Both at once, in one class, is what lets a staff member open somebody else's menu with no extra line.

A screen that is not about a particular player is a `Gui` and drags no `IPlayerData` along.

### `icon(l -> l.FIELD)` is checked by the compiler

The selector has to answer one of the layout's own `@IconData` fields. Moving the icon in the yml
therefore cannot orphan the click that belongs to it, and renaming the field is a refactor rather
than a broken string.

An icon a binding takes over stops being painted by the layout on its own, and the binding works on a
**copy, per viewer**, so two screens sharing a cached layout never write into each other.

---

## Navigation

`ctx.open(gui)` pushes a screen on top of the current one. The one underneath is **set aside whole** -
its page, its filter and everything its components remembered - and `ctx.back()` gives it back exactly
as it was.

```java
ctx.open(ConfirmGui.of("§eSell it for §6$500§e?"))
        .thenAccept(yes -> { if (yes) sell(); });
```

- `open(Gui<?>)` answers `CompletableFuture<Object>`; `open(ResultGui<R, ?>)` answers
  `CompletableFuture<R>`.
- The future is **cancelled** when the player walks away without answering, so `thenAccept` only ever
  runs on an answer somebody actually gave.
- `back(value)` hands the value to whoever opened this screen. At the bottom of a chain there is
  nothing underneath, so the screen simply closes.
- `replace(gui)` puts a screen where this one is: the one underneath is untouched, so a later `back()`
  goes there and not to the screen just replaced.

### `ConfirmGui`

"Are you sure?", as one screen the whole server shares:

```java
ctx.open(ConfirmGui.of("§eDelete this kit?")
        .display(kitIcon)      // shows what the question is about
        .dangerous())          // confirming now takes a shift-click
   .thenAccept(yes -> { if (yes) delete(); });
```

What it looks like is the admin's: `ConfirmLayout.yml` restyles the two buttons, the background and
the size, and the plugin keeps saying only what it is asking.

### Asking for a value no button can express

```java
icon(l -> l.EDIT_PRICE).onClick(ctx -> ctx.askOnChat(
        ChatPrompt.of("§eType the new price, or 'cancel':")
                .parse(Double::parseDouble)
                .timeout(Duration.ofSeconds(30))
                .cancelWord("cancel")
                .onTimeout(view -> { /* ... */ })
                .onQuit(() -> { /* ... */ }))
        .thenAccept(price -> auction.setPrice(price)));
```

The screen goes away while the question is out and comes back with its state intact once it is
answered, called off or timed out. The future completes **on the main thread**, and is cancelled when
there was no answer - the player said the cancel word, ran out of time or left.

There is deliberately **no anvil/enchanting/cartography input**: the NMS matrix for those down to the
1.7.10 floor is not worth its price. `askOnChat` sits on a `PromptChannel` SPI, so another channel can
be added later without promising one now.

---

<a id="editable-regions---storage"></a>

## Editable regions - `storage(...)`

This is the **one place in the framework where a click is not cancelled**, so the rule is the reverse
of everywhere else: nothing moves until the declaration names the gestures that may.

```java
gui.storage(l -> l.AREA)                       // or storage(SlotSet) on a screen sized by hand
        .backedBy(backpack.getContents())      // an ItemStore the plugin actually persists
        .policy(ClickPolicy.EDIT_ALL)
        .denyPlace(item -> Blacklist.contains(item))
        .onChange(ctx -> backpack.markDirty());
```

| Call | Meaning |
|---|---|
| `backedBy(ItemStore)` / `backedBy(GenericInventory)` | the store filled from when the region opens and written back into after every change |
| `policy(ClickPolicy)` | which gestures go through. Whatever is not named is cancelled |
| `denyPlace(Predicate<ItemStack>)` / `allowPlace(...)` | which **items** may enter. Filters **add up**: an item gets in only when every declared filter lets it |
| `onChange(Consumer<StorageContext>)` | runs after every accepted change, on the tick that follows it, and once more when the screen goes away for any reason |

`ClickPolicy.EDIT_ALL` is everything a player needs in order to move an item, minus the two that
would duplicate one. `ClickPolicy.builder()` is the granular form
(`allowTake`, `allowPlace`, `allowSwap`, `allowDrag`, `allowDrop`, `allowEverything`, `denyEverything`,
`allowIfPresent("SWAP_OFFHAND")` for a click type an older server does not have).

Three things are worth knowing before the first bug report:

- **The item filter is not part of `ClickPolicy`.** The policy says which *kind* of click passes; the
  filter says which *item* passes. They live one link apart because `gui/model` carries no
  `org.bukkit` name at all, and a `Predicate<ItemStack>` would write one into the class file.
- **A double click (`COLLECT_TO_CURSOR`) is refused on the whole screen**, whatever the policy says.
  It gathers every matching stack of the entire window at once, this screen's own icons included, and
  no per-slot rule can express that.
- **A shift-move is judged by direction**: `TAKE` when it leaves the region, `PLACE` when it arrives
  from the viewer's own inventory.

`onChange` never saves anything on its own. Persisting is the plugin's call - which is also what makes
a disconnect mid-drag as safe as a normal close, because the handler runs one last time on the way
out. `StorageContext.isLast()` is how a consumer that saves lazily knows to flush.

### The invariant

Over any sequence of clicks the sum of the region, the viewer's own inventory and their cursor does
not change: nothing is created and nothing is lost. Three things buy it. Nothing paints over an
editable slot - the buffer disowns it, so a render, a resync or a replaced container can neither blank
it nor duplicate what is in it. Every gesture the framework has to take apart itself - a drag divided
slot by slot, a shift-click arriving from below - adds to the region exactly what it takes from the
source, in one step. And the store is only ever written from what the container actually holds.

One case it does not cover: **two screens open on the same store at once.** Each seeds its own
container from the same items and the last to close is the one whose contents survive. The framework
says so in the log and does not prevent it.

---

## `ItemStore`: the two kinds of store

`backedBy` takes an **`ItemStore`**, and there are two of them.

| | `GenericInventory` (via `ItemStore.of(...)`) | `StoredInventory` |
|---|---|---|
| Capacity | unbounded | declared, and enforced |
| Maximum per slot | whatever the item says | per slot, overridable |
| Asked before a change | no | `onPreUpdate`, which may refuse it |
| Told after a change | no | `onPostUpdate` |
| Stored as | a bare slot map | a versioned envelope |

`GenericInventory` itself is untouched by all of this. It is mirrored on another platform and composed
into player data all over the place, so what it lacks was added **around** it, never to it.
`StorageBinding.getBacking()` and `StorageContext.getBacking()` answer `ItemStore`; code holding a
`GenericInventory` unwraps with `((GenericInventoryStore) ctx.getBacking()).getInventory()`.

---

## `StoredInventory`

Storage a player may really take from and fill: a number of slots it knows, a maximum stack size per
slot, handlers that see a change coming and may refuse it, and a serialized form that carries the
number of the schema it was written with.

```java
StoredInventory backpack = new StoredInventory(27);
backpack.setMaxStackSize(0, 1);                       // a slot that holds one of anything
backpack.onPreUpdate(event -> event.setCancelled(locked));
backpack.onPostUpdate(event -> owner.markDirty());

gui.storage(l -> l.AREA).backedBy(backpack).policy(ClickPolicy.EDIT_ALL);
```

| Method | Notes |
|---|---|
| `getCapacity()` | how many slots there are - the name the `ItemStore` seam uses |
| `snapshotForWrite()` | the whole inventory read under one lock: what the stored form is written from |
| `getItem(int)` / `getContents()` / `getOccupiedSlots()` / `isEmpty()` | reads, answered as **copies** |
| `setItem(UpdateCause, int, ItemStack)` | asks `onPreUpdate`, writes when it agrees, then tells `onPostUpdate`. Answers whether the change happened |
| `setItemSilently(int, ItemStack)` | writes without asking and without telling |
| `setCapacity(int)` | grows freely; shrinking is refused when it would drop an item, naming the slot. An editable region wider than the store grows it on its own when the screen opens - the region is what declares how big the area is |
| `setMaxStackSize(int slot, int max)` | `StoredInventory.ITEM_DEFAULT` (0) gives the slot back to the item |
| `onPreUpdate` / `onPostUpdate` | one handler each - declaring another replaces it |

Both handlers are handed an event carrying `getInventory()`, `getCause()`, `getSlot()`,
`getPreviousItem()`, `getNewItem()`, `getAddedAmount()` and `getRemovedAmount()`. Only the
**pre**-update event has `isCancelled()` / `setCancelled(boolean)` - the post-update one is being
told, not asked.

`UpdateCause` is `PLAYER` (a viewer's own gesture in an open screen) or `PLUGIN` (code changing the
store). It is the one thing a handler cannot work out for itself, and usually the one it decides on:
a plugin refilling a shop is a restock, a player taking from the same slots is a sale.

A declared maximum is what the framework fills a slot **up to** - a shift-click or a drag stops there
and the rest stays where it was. It is not a wall the world is measured against: an item already
sitting in the slot is never cut down to size, because cutting it down is destroying it.

### The stored form

`StoredInventory` persists as a versioned envelope through the codec registered in
`McConfigTypes`, so it is a plain field on any Jackson POJO and crosses to any storage backend:

```yaml
version: 2
size: 27
items:
  '0': [ 'type: DIAMOND', 'amount: 5' ]
  '4': [ 'type: DIRT' ]
maxStackSizes:
  '0': 16
```

Version 1 is the shape this project stored every inventory in **before** the envelope existed: a bare
`GenericInventory` slot map with no version key at all. A file with no `version` key **is** a version 1
file, and nothing will ever be written that way again.

```java
StoredInventorySchema.registerMigration(2, stored -> {
    stored.put("version", 3);
    // ... whatever 3 says that 2 did not
    return stored;
});
```

Migrations chain: a version 1 file read by a server that knows version 3 runs 1 to 2 and then 2 to 3.
Three things are refused loudly rather than read as something they are not, because reading one wrong
is how a chest is emptied by an upgrade:

- a `version` that is present but not a number;
- a version with no registered way up;
- a version **newer** than the reader knows.

### Restoring one from what was stored

`StoredInventory.restoring(int)` builds one **that is nobody's yet**, and `Restoring.build()` hands
it over:

```java
StoredInventory.Restoring restoring = StoredInventory.restoring(27);
restoring.setItem(0, storedItemAt(0));
restoring.setMaxStackSize(0, 16);
StoredInventory backpack = restoring.build();
```

This is the door a **decoder** uses, and the reason it exists is the thread rule below. Storage answers
on a worker thread and never on the main one, so a read that filled the inventory through
`setItemSilently` would be refused by the rule and hand back an **empty** inventory - which the next
save then writes over the real data. There is nothing for the rule to protect while an inventory is
being rebuilt: what is being filled is reachable only from the thread filling it, so no second thread
can be writing it and no window can be showing it.

`build()` is where that stops being true. It hands the inventory over and **refuses to fill another
slot**, so the one door that skips the thread rule closes exactly when the inventory becomes
somebody's. `Restoring.build()` a second time, or `Restoring.setItem` after a `build()`, throws and
says so.

Most plugins never write this: the registered codec already goes through it. Reach for it when you
decode a `StoredInventory` yourself.

### The thread contract

**Moving an item happens on the server main thread.** Three doors enforce it and throw from anywhere
else, naming the thread that tried:

| Guarded by the thread rule | Not guarded |
|---|---|
| `setItem(UpdateCause, int, ItemStack)` | `setMaxStackSize(int, int)` |
| `setItemSilently(int, ItemStack)` | `onPreUpdate(Consumer)` |
| `setCapacity(int)` | `onPostUpdate(Consumer)` |

The right-hand column is not an oversight: **describing an inventory is not moving anything.** None of
those three can put an item anywhere, and a plugin that lays its inventories out while loading is not
on the main thread when it does it.

**Reading is allowed from any thread** and answers a snapshot. A slot is written and copied under the
same lock, so a reader gets the whole stack before a change or the whole stack after it, never a stack
being edited. What a reader cannot have is a promise that the snapshot is still true by the time it is
used - nothing outside the main thread can have that.

Nothing is refused before the server is up, because the question is put to the server and there is
none yet to answer it. See [Scheduler and Threading](Scheduler-and-Threading) for the hop.

---

## A complete example: a persisted chest

`/virtualchest` from the plugin template, copied verbatim from
`minecraft/src/main/java/br/com/finalcraft/template/minecraft/command/VirtualChestCommand.java`
at commit `60d7b5d`:

```java
public class VirtualChestCommand {

    //a command with subcommands answers a bare /virtualchest with its help by default, and here the
    //bare form IS the command - opening the chest is what the player typed it for
    @FinalCMD(
            aliases = {"virtualchest", "vchest"},
            permission = PermissionNodes.GUI,
            useDefaultHelp = CMDHelpType.EXCEPT_EMPTY
    )
    public void open(Player player) {
        VirtualChestStorage.of(player.getUniqueId()).thenAccept(chest -> {
            Gui<LayoutBase> gui = Gui.of(VirtualChest.ROWS).title("§9Virtual Chest");

            gui.storage(Slots.all())
                    .backedBy(chest.contents)
                    .policy(ClickPolicy.EDIT_ALL)
                    .onChange(ctx -> VirtualChestStorage.save(chest));

            gui.open(player);
        });
    }

    /**
     * Moves what the player is carrying into the chest without opening anything - the plugin writing
     * to the store itself, which is what a quest reward, a shop restock or a death-drop rescue does.
     *
     * <p>The write hops to the main thread: the backend answers on whatever thread it finished on,
     * and items move where the server moves them. Reading the store needs no such hop.</p>
     */
    @FinalCMD.SubCMD(subcmd = "stash")
    public void stash(Player player) {
        VirtualChestStorage.of(player.getUniqueId()).thenAccept(chest -> McFCScheduler.INSTANCE.runSync(() -> {
            ItemStack[] carried = player.getInventory().getContents();
            int stashed = 0;

            for (int slot = 0; slot < carried.length; slot++) {
                int free = firstFreeSlot(chest.contents);
                if (free < 0) {
                    break;
                }
                if (carried[slot] == null || carried[slot].getType() == Material.AIR) {
                    continue;
                }
                if (chest.contents.setItem(UpdateCause.PLUGIN, free, carried[slot])) {
                    player.getInventory().setItem(slot, null);
                    stashed++;
                }
            }

            VirtualChestStorage.save(chest);
            player.sendMessage("§aStashed §e" + stashed + "§a stack(s). The chest now holds §e"
                    + chest.contents.getOccupiedSlots().length + "§a of §e" + chest.contents.getCapacity()
                    + "§a slots.");
        }));
    }

    private static int firstFreeSlot(StoredInventory contents) {
        for (int slot = 0; slot < contents.getCapacity(); slot++) {
            if (contents.getItem(slot) == null) {
                return slot;
            }
        }
        return -1;
    }
}
```

What it is stored as is a plain POJO -
`minecraft/.../template/minecraft/storage/VirtualChest.java`, same commit:

```java
public class VirtualChest {

    /** How many rows the chest shows, and therefore how many slots it stores. */
    public static final int ROWS = 3;

    public UUID owner;
    public StoredInventory contents = new StoredInventory(ROWS * 9);

    public VirtualChest() {
        //required by Jackson
    }

    public VirtualChest(UUID owner) {
        this.owner = owner;
    }
}
```

Two things in `stash` are the whole lesson of this page:

1. **The read needs no hop, the write does.** `VirtualChestStorage.of(...)` answers on whatever thread
   the backend finished on. Reading the store from there is fine; `setItem` is not, hence
   `McFCScheduler.INSTANCE.runSync`.
2. **`setItem` answers a boolean.** `stashed++` only counts the changes a handler did not refuse.

For how `VirtualChestStorage` routes to a backend the plugin declares in its own config, see
[Inline Backends for Plugins](Inline-Stroage-Backends-for-Plugins).

---

## `@ConfigSetting`

Numbers a screen reads out of the owning plugin's config, scanned into static fields:

```java
SettingsScanner.load(ecPluginData, config, instance);
```

`context()` and `parser()` no longer exist on the annotation: validation is a semantic rule of
EveryConfig now, not a command-line parser reading a file. See [Configuration](Configuration).

---

## What this framework deliberately does not build

- **Anvil / enchanting / cartography input.** The NMS matrix down to the 1.7.10 floor is not worth its
  price. Free text is `askOnChat`, and the channel SPI leaves another input open without promising it.
- **Item identity by UUID or NBT as a default.** Only inside a movable region.
- **String art or `Structure` as a layout syntax.** It would be a third grammar for position.
- **Anything in `common` or `api-contracts`.** The GUI framework is `:minecraft`, whole.

`gui/model`, `gui/state` and `gui/nav` carry **no `org.bukkit` name at all**, and a bytecode test scans
the constant pool to keep it that way. That is the Hytale door, kept by discipline rather than by an
abstraction nobody has needed yet.

---

## See also

- [Items and NBT](Items-and-NBT) - `FCItemFactory`, the item-data lines a `DisplayItem` is written in
- [Localization](Localization) - `@FCLocale`, `LocaleMessage` and per-player language
- [Placeholders](Placeholders) - the replacer engine a screen's text is resolved through
- [Configuration](Configuration) - the yml layer a layout file is written through
- [Scheduler and Threading](Scheduler-and-Threading) - the main-thread hop `StoredInventory` requires
- [Inline Backends for Plugins](Inline-Stroage-Backends-for-Plugins) - persisting a store on a backend
  the plugin declares
- [Gotchas and Pitfalls](Gotchas-and-Pitfalls) - what a GUI close can lose, and why
