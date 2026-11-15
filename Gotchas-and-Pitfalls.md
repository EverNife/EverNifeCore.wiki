# Gotchas and Pitfalls

The behavioral traps worth knowing before you hit them. These are **by-design constraints** of how
EverNifeCore works, not bugs - understanding them up front saves a confusing debugging session.

---

## Player data only persists after `markDirty()`

A `PDSection` is a plain Jackson POJO. Mutating one of its fields changes the in-memory object but
does **not** schedule a save. Persistence happens on the periodic flush (and on quit/shutdown) only
for sections that have been **marked dirty**:

```java
public void addCoins(int amount) {
    this.coins += amount;
    markDirty();          // <-- without this, the change is never written
}
```

The idiomatic pattern is to `markDirty()` inside every mutator. If you forget it, the data looks
correct in memory for the rest of the session and silently disappears on the next load. See
[[PlayerData and PDSections|PlayerData-and-PDSections]].

---

## `getPDSection(...)` is async - never `.join()` it on the main thread

Every section read returns a `CompletableFuture`, because it may have to consult the storage backend
(a database on a shared server). Blocking on it from the server's main thread freezes the whole
server for the duration of that I/O:

```java
// DON'T - blocks the main thread until storage answers
CoinsSection s = player.getPDSection(CoinsSection.class).join();

// DO - stay async; the callback runs when the data is ready
player.getPDSection(CoinsSection.class).thenAccept(coins -> {
    // use coins here
});
```

If you genuinely need a value *right now* and only want it when it is already in memory, use the
non-blocking loaded-only accessors (`getPDSectionIfLoaded` / `hasPDSectionIfLoaded`) instead of
blocking a future. The whole player-data layer was designed to be 100% async; a `.join()` on the
main thread defeats that.

---

## `getPDSection` seeds a default; use `hasPDSection` to tell "absent" from "default"

`getPDSection(cls)` never completes with a missing section for an existing player: on a true backend
miss it **seeds a transient default** (a cache-only instance, no I/O). That default is persisted only
once something marks it dirty - so a brand-new player who never earned a coin doesn't get a wasted
row written for them.

The consequence: a seeded default is **not** the same as a stored section, and the accessors
distinguish the two:

- `getPDSection(cls)` - always gives you a usable instance (seeding a default on a miss).
- `getPDSectionIfPresent(cls)` - async `Optional`, empty on a true miss, **seeds nothing**.
- `hasPDSection(cls)` - async `Boolean`; a transient default counts as **absent** (only a genuinely
  stored row returns `true`).

Reach for `getPDSectionIfPresent` / `hasPDSection` when "has this player ever had this data?" is the
actual question. See [[PlayerData and PDSections|PlayerData-and-PDSections]].

---

## The login waits for your sections - and says so when it drags

Every section that loads at login (the default, `ONLINE`) is resolved **inside the platform's async
pre-login event**, which holds the connection until it finishes. That is what makes the cell reliably
in memory when the player lands, but it also means a slow backend or a heavy section is time the player
spends on the connecting screen. The whole chain is bounded by `playerdata.login-timeout-seconds` (15s);
past it the login is denied rather than served with data missing.

Past `playerdata.slow-login-report-seconds` (3s) the console gets a table of that login: each section,
its load time, the plugin that declared it, that plugin's author, and the backend it lives on. Read it
before concluding EverNifeCore is slow - it is usually one plugin or one database, and the report names
which. Declare `.lifecycle(SectionLifecycle.LAZY)` for cold data you do not want on that path.

---

## A write on a released section instance is a LOST WRITE (and now says so)

The flush persists the **cached** values. Holding a section reference across ticks and writing to it
after the cache released the cell - idle release, a cache TTL, the `maxCached` ceiling, a plugin
re-registration - means the flush never sees that write. Since 3.0.1 this is reported: `markDirty()` on
such an instance logs `LOST WRITE` naming the section, the key and the likely cause, once per pair.
It is logged, never thrown. Re-resolve the section where you use it; for an online player that is an
already-completed future.

---

## Where player data lives is the admin's decision

A `PDSection` does not choose its own database. It is persisted on whichever backend the server admin
configured in `storage.yml` (MySQL/MariaDB, PostgreSQL, H2, MongoDB, files, or in-memory). Your
plugin code is backend-agnostic by design - do not assume a particular engine, a SQL dialect, or that
two sections even share a backend. See [[Storage Backends]] and, for routing a plugin's own data,
[[Inline Backends for Plugins|Inline-Stroage-Backends-for-Plugins]].

> **On Hytale, MySQL/MariaDB is not available** (the GPL driver is excluded from the shadow jar and
> there is no libby to fetch it). Use PostgreSQL/H2/MongoDB/files there. See [[Hytale Platform]].

---

## Restart the server - don't `/reload`

Install and update EverNifeCore with a full server **restart**, not Bukkit's `/reload`. As a
framework that owns long-lived state (storage backends, player-data caches, registered commands and
listeners), it - like most non-trivial plugins - is not designed to survive `/reload`. Use `stop`
and start again.

---

## A plugin on EverNifeCore `depend`s on it - never `loadbefore` it

Every enable hook of a plugin built on the core (`onECPluginEnable`, section registration, `PlayerController`)
needs the core already bootstrapped, so `plugin.yml` lists `EverNifeCore` under `depend`. With
`loadbefore: [EverNifeCore]` Bukkit enables the plugin first and its enable fails with
`PlayerController is not bootstrapped yet!`. An economy plugin needs no early slot either: the core resolves the
Vault economy on first use, not at its own enable. The core survives such a plugin - a section it registered and
whose jar Bukkit closed after the failed enable is dropped with a SEVERE line naming the plugin - but the plugin
itself stays down.

---

## Platform types and argument parsers register lazily, on first use

Two bootstrap hooks fire the **first time** the subsystem that needs them initializes, not eagerly at
enable:

- **Config types** (`registerConfigTypes()`) register when `ConfigFactory` first initializes -
  before any config is opened.
- **Argument parsers** (`registerArgParsers()`) register when `FinalCMDManager` first initializes -
  the first time a command is registered.

This lazy timing is deliberate: it lets a plugin that loads *before* EverNifeCore still get the
platform's types and parsers when it first uses them. The practical takeaway is that these are
available by the time you register a command or open a config - which is the only time you need them.
See [[Argument Parsing]] and [[Configuration]].

---

## First boot after upgrading runs a one-time legacy import

The first time a server starts on the new storage layer, EverNifeCore imports any legacy YAML player
data and consolidates it. This is a one-time migration; on a large server, run that **first** boot in
a maintenance window rather than at peak. Subsequent boots skip it. See
[[Legacy Data Migration|Legacy-Data-Migration]].

---

## An unreachable storage backend stops the server at boot

A backend declared `enabled: true` in `storage.yml` that does not answer at boot makes the server
stop, with a report naming every unreachable one. It only happens on a **boot**: a failed reload
never stops anything, because the previously loaded storage is still live. The switch is
`Settings.Storage.STOP_SERVER_IF_STORAGE_IS_UNREACHABLE` in `plugins/EverNifeCore/config.yml`,
default `true` - and turning it off does *not* make the server run without a database, it only trades
a clean stop for EverNifeCore staying disabled. See [[Storage Backends|Storage-Backends]].

---

## Two file backends in one directory stop the boot - and that is the mild outcome

Two **enabled** file backends (`groupedfile`/`localfile`) whose `path` resolves to the same directory,
or one whose directory sits **inside** the other's, cancel the boot with a report naming both and the
absolute path each resolved to. It costs one edited `path` to fix, and it is fatal rather than a warning
because everything it prevents is **silent**:

- a `groupedfile`'s per-key lock lives in a store **per Storage instance**, so two backends over one
  directory are two independent lock maps over the same files. Mutual exclusion stops existing and two
  concurrent writes to the same key overwrite each other with no error at all;
- each backend lists every file in the directory carrying the resolved extension, so each starts trying
  to decode the other's files as its own.

A warning in a boot log nobody reads would not protect against that, and the data would already be
corrupt by the time someone noticed. A **disabled** backend is exempt (it opens nothing), and an `h2`
file sitting in such a directory is deliberately allowed: it does not match the extension a file backend
lists, so it is neither read nor overwritten. See [[Storage Backends|Storage-Backends]].

---

## `network.storage-backend-id` is required, and never inherits

The block that routes the account family and the network cooldowns names its backend **explicitly**.
Absent, empty, naming an undeclared backend or a disabled one - each cancels the boot. There is no
"empty means `default-backend`", on purpose: that implicit fallback is what would let an unrelated edit
to `default-backend` silently migrate the whole network family to another database. A `storage.yml`
still carrying the old `multi-platform-accounts` block is refused outright, with a message mapping each
of its keys onto the replacement. See [[Storage Backends|Storage-Backends]].

---

## A placeholder key is declared BARE - with delimiters it never matches

`addPlaceholder("amount", 50)` declares the key; `${amount}` is how the text cites it. A key written
with its delimiters (`"%amount%"`, `"${amount}"`, `"{amount}"`) is registered exactly like that, so it
never matches anything. It is not silent - the registration warns once per key, naming the bare form -
but the warning is in the console, not at the call site. This is the same rule for a
[[Localization]] message, a raw [[FancyText]] and a `PageViewer` line.

Related: two keys of the same message differing **only in case** (`amount` and `Amount`) throw at
registration. The alternative would be one silently shadowing the other, with the winner depending on
registration order.

---

## A path separator right before a `{}` **is** the escape

A log message is a template: `\{}` is how you write a literal `{}`. Which means a Windows path whose
backslash lands immediately before a placeholder escapes it, and the argument that was meant for it
spills into the surplus list instead:

```java
// Java source; the message the formatter reads is  Wrote C:\logs\{}
log.info("Wrote C:\\logs\\{}", file.getName());
// -> Wrote C:\logs{} [latest.log]
```

Double the separator and the placeholder is a real one again:

```java
log.info("Wrote C:\\logs\\\\{}", file.getName());
// -> Wrote C:\logs\latest.log
```

Nothing else about backslashes changed - a message that just *contains* them comes out untouched
(`"C:\\logs\\latest.log"` logs as written). Only the exact sequence backslash-`{}` is an escape. See
[[Logging and Debug Modules|Logging-and-Debug-Modules]].

---

## Text you did not write goes in as a **parameter**, not as the message

The first argument is the template. Handing it a string that came from somewhere else - a report
another library formatted, a user-supplied name, an exception's own message - asks the formatter to
read that text as template syntax:

```java
log.warning(report.format());          // wrong: the report's own text is now the template
log.warning("{}", report.format());    // right: rendered verbatim, whatever is in it
```

With no varargs after it the damage is small (a `{}` inside the text simply stays literal), but a
`\{}` in there loses its backslash, and the moment somebody adds an argument to that call the
foreign text starts consuming it in a position nobody chose. A parameter is never re-read as a
template, so the second form cannot misbehave.

---

## An op holds every node through `hasPermission` - ask `isPermissionSet` before granting by an undeclared node

On Bukkit, `hasPermission` answers true to an op for any node nobody declared, so a factor read by
`hasPermission("duels.booster.win.3")` would hand every op the largest booster. `FCommandSender.isPermissionSet(node)`
answers whether the node is actually set (by a node, a group or a wildcard the permission plugin knows; Bukkit
through `Permissible.isPermissionSet`), never by "an op answers everything". The core's `PermissionBoosterSource`
counts a node only when it is set **and** granted - see [Boosters](Boosters). A platform with no notion of an unset
node answers `hasPermission` (the default). On Hytale an operator's `hytale:Admin` group grants `*`, a set node, so
an op there still holds it. In tests, `TestFPlayerSender.op(true)` reproduces the Bukkit op.

---

## A page button runs a command, and which one is your choice to get right

Turning a [PageViewer](PageViewer) page runs something. The three strategies pay very different
prices, and the wrong one is not refused - it just misbehaves later:

- **`PageNavigation.command("/baltop %page%")` re-runs the caller's own command line, side effects
  and all.** A command that charges the player, consumes a cooldown or writes an audit entry must not
  use it: page 2 charges them again.
- **`RankedList.of(owner, name, ...)` promises the list means the same thing tomorrow.** Its id resolves
  straight out of `RankedLists` with no arguments, so naming a list whose content depends on a command
  argument makes every link point at whatever that list was last built from. Such a list is
  `RankedList.anonymous(...)`.
- **A session handle does not survive a relog**, by construction: nothing exists that could rebuild
  the page. The reader gets "this page is no longer open, run the command again" rather than silence
  - but if that matters for your command, name the page instead.

A list with no ceiling declared does not compile: `maxEntries(...)` or `unlimitedEntries()` is a step
of the `RankedList` builder, because any default the core picked would silently truncate somebody's list.

---

## `CloseReason.DISCONNECTED` and `WORLD_CHANGED` never arrive on any server we have measured

`onClose` runs whether the player closed the window, left the server or changed world - that part is
true. What is not true is that the `CloseReason` tells those apart. A screen goes away **once**, so
the first event to reach the framework names the reason and the later ones find nothing left to
close. On every build measured - 1.7.10 Crucible, 1.8.8, 1.12.2, 1.16.5, 1.21.1 Paper and the Forge
hybrids - the platform fires the inventory close **before** the quit and **before** the world change:

| Trigger | Order the server fired them | Reason delivered |
|---|---|---|
| player quits with the screen open | inventory close, then quit | `PLAYER_CLOSED` |
| player changes world with the screen open | inventory close, then world change | `PLAYER_CLOSED` |

So this never runs:

```java
.onClose(ctx -> {
    if (ctx.getReason() == CloseReason.DISCONNECTED) {  // dead branch
        giveBackTheDeposit(ctx.getViewer());
    }
})
```

Put teardown under `PLAYER_CLOSED`, or off the close handler entirely - a `PlayerQuitEvent` listener
of your own still fires normally, and it is the honest place for "the player left" work. The two
constants stay in the enum because they are what a build that does *not* fire that inventory close
would deliver, and no framework can rule that out for a server it has never run on.

---

## A screen close that fails loses the item to the console, not to the player

Closing a screen reads its editable regions back into their stores and gives back whatever is on the
cursor. That whole step runs inside a `catch (Throwable)` in `BukkitScreenSurface.released(...)`: a failure there is
logged `severe` with its stack trace, and then the close **continues** - `onClose` still runs, the
teardown still happens, the player still gets a clean-looking window close.

Which means the failure mode is asymmetric, and both halves are bad in a different way:

- **On a real server**, the item is simply gone. The player saw the window shut normally and has no
  signal at all; the only trace is a console line nobody was watching.
- **In a test**, it does not throw either. It surfaces as an item count that is one short, in an
  assertion somewhere downstream - and a test that only asserts "the screen closed" passes.

The reason the `catch` is there is real: everything after it is teardown - `onClose`, the stores being
released, the `Player` reference being dropped - and a store that threw on the way out must not stop
that from running. But it makes the console the only witness. If you own an `ItemStore` whose write
can fail - a remote backend, a validating setter - **do not let it throw on the close path**; degrade
and report inside your own handler, where you still know which item it was.

---

## A `StoredInventory` decoded off the main thread comes back empty unless you use `restoring(...)`

`StoredInventory` refuses an item write from anywhere but the main thread. Storage answers on a worker
thread. Those two facts collide in exactly one place: a **decoder**.

A hand-written codec that fills the inventory through `setItemSilently` is refused by the thread rule.
On the file route that surfaces as a `BindException`; on the storage route the binder records the
issue, keeps the field at its default - **an empty inventory** - and lets the load continue. The next
save then writes that emptiness over the real data, permanently.

`StoredInventory.restoring(int)` is the door for this: it fills one that is nobody's yet, and
`build()` shuts the door the moment it becomes somebody's. The codec EverNifeCore registers already
goes through it, so a `StoredInventory` field on a plain Jackson POJO is safe as-is. Write it only
when you decode one yourself.

It is worth knowing why this hid for so long: with no live server there is nobody to put the
main-thread question to, so the guard is skipped and decoding works. The failure depends on **when**
the load happens, not on the code path - which is also why the test doubles never reached it. See
[Testing Toolkit](Testing-Toolkit).

---

## The Forge route is resolved by name, so a broken one only shows up on a real hybrid

Everything EverNifeCore does on a hybrid Bukkit+Forge server - picking the adapter for the running
hybrid, reading `MinecraftForge.EVENT_BUS`, calling that hybrid's register method - starts from a
**string** and is looked up at runtime. No Forge type is compiled in, which is what lets one adapter
serve eras that disagree about types.

The price is that **nothing checks it until a server of that era runs it.** Not the compiler, not
`checkLinkage`, not the unit suite - a wrong class name, a renamed method or a type an era moved
compiles green and passes every test, then fails on somebody's server. This is the one place the core
accepts that trade deliberately; on the Bukkit side [Version Compatibility](Version-Compatibility)
refuses reflection for exactly this reason.

What that means in practice:

- **`ForgeListener.isAvailable()` answering `true` is not a promise the route works.** It says a
  hybrid was detected by its API class, nothing more. The detection identifies the server's *flavor*,
  and one branch can claim several Minecraft eras - so an adapter can be picked and still speak the
  wrong era's vocabulary. There is a measured case of exactly that.
- **A failure is not always a good message.** Where the lookup answers, the refusal names the class
  and the member it wanted. Where the *server* breaks the lookup - a hybrid that rewrites reflection
  through a classloader of its own - what surfaces is the raw JVM error, which can name a type that
  has nothing to do with the real cause.
- **Test on the hybrid you support.** Which ones have actually been run, and which have never been
  touched, is on [Forge Hybrids](Forge-Hybrids); an untested branch there is unknown, not fine.

## `checkLinkage` does not see NMS: an ECNmsUtils era class can break on a server and still build green

`checkLinkage` asks every runtime of the matrix whether the `org/bukkit/` references of the jar exist there. An
ECNmsUtils era package (`v1_*`) loads only on the revision it was written for, so its `org/bukkit/` references are
asked of that revision's release alone (`linkageEraRuntimes` in `tools/linkcheck.gradle`: `v1_7_R4` 1.7.10,
`v1_12_R1` 1.12.2, `v1_16_R3` 1.16.5, `v1_20_R1` 1.20.1, `v1_20_R2` 1.20.2, `v1_21_R1` 1.21.1; an unmapped era
fails the check). The Bukkit API jars know nothing of the NMS and CraftBukkit classes it names, so those stay
unasked. So a `NoSuchMethodError` inside an era
package - the 1.21 anvil prompt reaching its view by a method that era renamed was one - compiles, passes the unit
suite and `checkLinkage`, and fails only on that server. The proof for an era class is the in-server matrix
([In-Server Conformance](In-Server-Conformance)); ECNmsUtils checks itself against the CraftBukkit jar of each era,
an owner-only setup.

## On 1.7.10 a late anvil rename sends an empty payload, and the server kicks the player

The 1.7.10 client sends the anvil's item name (`MC|ItemName`) as soon as it draws the anvil. If that packet reaches
a Crucible server after the anvil already closed - a prompt answered or closed before the client got to send it -
the server hands an empty payload to the plugin messenger and kicks the player. A plugin that opens an anvil prompt on
1.7.10 and closes it at once (a timeout of a few ticks, a close right after the open) lets the client draw it first;
the conformance suite waits a second for that before it closes the anvil.

---

## Hover does not exist on Hytale

The Hytale server API has no hover, so a message rendered there drops its tooltip. A hover kind that
declares a degrade falls back to it once; one that does not simply renders without a hover. Nothing
throws, and the same code keeps working on Bukkit - but do not build a UI whose only affordance is a
tooltip if the plugin is meant to run on both. See [[FancyText]].

---

## No shift-click on a Hytale page

A screen on Hytale is a page whose cells report primary, secondary and double clicks - the page has no shift or
middle click. A `ClickRule` that answers only `SHIFT_PRIMARY` never fires there; give the action a plain click, or
a button of its own. See [Screens on Hytale](Hytale-Platform#screens-on-hytale).

---

## A Hytale page is not storage

A page shows items; it does not move them between the player and a container. A screen with
`storage(...)` asks for `STORAGE_SLOTS`, which only the Bukkit chest has, so on Hytale its open is refused with a
text naming the capability. Declare `onMissingCapability(ScreenFallback.open(readOnlyScreen))` to show the same
content read-only there.

---

## On Hytale the regions stop only what the public API lets them

The core reaches the Hytale server through its **public API only**: no Hyinit, no mixin. Hyinit is a
third-party mixin bootstrapper - the server starts through `Hyinit-X.jar` instead of `HytaleServer.jar`
and loads mixin jars from `earlyplugins/` - and region plugins built on it rewrite server methods to
close what no event reports. The core does not, so on 0.7.1 these happen inside any region, whatever
its flags say:

| What passes | Why nothing can stop it | Where the server does it |
|---|---|---|
| Walking over an item picks it up | the automatic pickup ticks with no event; only the manual pickup has one (`InteractivelyPickupItemEvent`), and `deny-item-pickup` decides that one | `PlayerItemEntityPickupSystem` |
| Fire spreading, a fluid flowing in from next door | fire is a fluid, and fluid ticks fire no event - there is no FLUID source on Hytale | `FluidTicker` |
| Items dropped on death (keep-inventory) | no event before the drop | `DeathSystems$DropPlayerDeathItems` |
| Tools wearing down | no event before durability drops | `ItemUtils.canDecreaseItemStackDurability` |
| Commands run inside a region | no event before a command runs: only EverNifeCore (`FinalCMD`) commands raise `COMMAND` | `CommandManager.runCommand` |
| An explosion as a whole | there is no explosion event: **`deny-explosion` has no effect**; the blocks are still kept one by one as a BREAK by `environment:explosion` | - |

Every flag that needs a source Hytale never raises - `spawn-point` (RESPAWN), the `deny-vehicle` family (VEHICLE),
`deny-fire-spread` (FIRE_SPREAD), `deny-fluid-flow` (FLUID), `deny-explosion` (EXPLOSION), a plugin's flag on any of
them - says so at boot, one WARN line per flag: `HyActionSystems.SERVED_SOURCES` is what Hytale raises, declared through
`ActionSupport.declare`. A region may still hold such a flag; nothing enforces it there.

The session flags warn the same way for what Hytale cannot do to a player: `weather-lock` (no weather override that can
be cleared), `feed` and `hunger-over-time` (no food stat), each through `Flag.getNeededCapabilities()` and
`FlagRegistry.setMissingCapabilities`; `force-fly` warns for its FLIGHT_TOGGLE source (entering still puts the player
flying; only the landing is not stopped). A plugin's OWN source is never judged by `ActionSupport.declare`, so a plugin
whose flag cannot work on Hytale logs that line itself.

Two cases are covered by an event but not proven on a server, because they need a real client's
interaction chain (the test framework has no Hytale client): a harvest with the use key reaches the
regions only if it fires `UseBlockEvent.Pre`, and failing the chain of a denied use
(`InteractionChain.setServerState(Failed)`) is what keeps the client from playing it out.

A spawn is **not** a gap: the creature the regions deny is removed in `onEntityAdded`, before it ever
ticks (measured: 0 of 5 ticks). See [[Hytale Platform|Hytale-Platform]] for what the regions do cover.

---

## A denied block on Hytale is denied on every hit, but told once a second

Breaking a block on Hytale is a run of hits, and each one is a `DamageBlockEvent` the regions decide:
a denied block gets no crack at all. Without a floor the `deny-message` would go out on every hit (5
messages for 5 hits, measured). `deny-block-break` therefore starts with a trigger interval of 1 s
(`DenyBlockBreakFlag.getDefaultTriggerInterval()`): the denial is never spaced, only the message. It
is the flag's `triggerInterval` setting, so it changes like any other flag setting.

---

## The settings files of the core's flags live in the core's folder

A flag keeps its server-wide settings in `regions/flags/<flag>.yml` inside the data folder of the plugin
that **owns the flag** - and only while its owner has files in use (`Regions.generate-global-settings-configuration-files`
in EverNifeCore's `config.yml` for the core's flags, `regions.flag-settings-files` in a plugin's own config for its
flags, both `false` by default; a flag can force its own file on or off through `getSettingsFilePolicy()`). The core owns the 56 flags of `CoreFlags`, so `deny-block-break.yml`,
`deny-entry.yml` and the rest are written under `plugins/EverNifeCore/regions/flags/`, never under the folder
of the protection plugin whose regions use them. Only a plugin's own flags (FinalProtection's
`blocked-commands`) land in that plugin's folder. A file left behind while files are off is ignored, and
the log says so. A reload of the owner, or new settings on its `RegionManager`, re-reads its flags' files; a reload of
EverNifeCore re-reads only the core's flags, since its key no longer decides a plugin's files. See
[[Regions|Regions#settings]].

---

## `CuboidSelection` keeps the real Y

`math.game.selection.CuboidSelection` stores the two corners as given and clamps Y only to the height of
the region grid (`RegionGridOptions.getCurrent()`, which follows the server's world height). A selection
from y 60 to y 70 is 11 blocks tall, and `getVolume()` counts them - older builds flattened it to the top
of the world. Code that wants the whole column says so: `expandVert()` stretches the selection to the grid's
floor and ceiling. The region system's own selection (`SelectionTool`) keeps the real Y too; convert it to a
full column in your `onConfirm` (`CuboidShape.ofUnboundedY`).

---

## An animal spawned through the API vanishes within a second on crucible-1.7.10 and mohist-1.16.5

`world.spawnEntity(location, EntityType.PIG)` returns a valid pig, and about one second later - before any
restart - it is no longer among the world's entities, on the `crucible-1.7.10` and `mohist-1.16.5` servers
of the conformance matrix. A control pig nobody touched vanishes the same way, so it is not what a plugin
wrote to it. `mohist-1.12.2`, `arclight-1.21.1` and `paper-1.21.1` keep both, across a restart too. The
cause was not investigated (the test servers' world settings, or the hybrid). A test or feature that needs
an entity to stay there on those two servers uses one that never despawns - the NBT battery switched to a
minecart, which persists on all five.

---

## On Crucible a plugin's log line has no `[Plugin]` prefix

The core logs through each plugin's own `JavaPlugin.getLogger()`. On Paper and Spigot the line comes out as
`[FinalProtection] ...`; on Crucible 1.7.10 the plugin name is not printed, so a warning has to say by itself
what it is about. That is why the region system's warnings name their subject in the text
(`Region overlaps: the <source> provider failed ...`, `Ignoring <file>: ... flag <key> runs on its defaults ...`) instead of relying on
the prefix to tell a reader which plugin, and which part of it, spoke.

---

## For contributors: the Hytale jar links against the server's `org.bson`

`:hytale:shadowJar` embeds the EveryDatabase stack relocated, except `org.bson`: the Hytale server ships
its own and its API takes and returns it (`ItemStack.getMetadata()`, `withMetadata(BsonDocument)`,
`Codec.encode/decode`), so the jar carries none of the bson core and the embedded Mongo driver links
against the server's copy. `Bson*` passed to the server API therefore works, as in
`ItemDataPartMetadata` and `ComparableItemComplex` (proved in a live server by the
`platform/metadata-*` cases of the Hytale `ECoreConformance`). Two things follow:

- Do not add a `relocate 'org.bson'` to `hytale/build.gradle` - it brings back `NoSuchMethodError` on
  every call that hands a `Bson*` to the server, which the unrelocated unit tests never see.
- The server has no `bson-record-codec` (`org.bson.codecs.record`), so the jar carries that one module,
  unrelocated, for the driver's probe by name to find it. The Kotlin codecs are absent on both sides: the
  driver probes for them and goes on without.

---

## For contributors: never answer a teleport for the synthetic Hytale player

A real client answers every teleport, and only then does the server drop its `PendingTeleport`;
`HyRegionMoveSystem` leaves a player alone while one is pending. The test framework's synthetic player
answers each teleport itself, as a client would, so a server-side check only reads whether one is
still pending (`HyWorld.isTeleportPending(playerRef)` in the Hytale `ECoreConformance`). Removing the
`PendingTeleport` by hand races that answer and leaves the check measuring nothing.

---

## A message sent from an async task loses `${label}` unless you pass the context

`${label}` and `${subcmd}` come from the command scope of the **sending thread**. A message delivered
later, from a scheduled or asynchronous task, has no such scope and renders them empty. Build the
context while you still have it and hand it to the send:

```java
RenderContext context = RenderContext.of(sender, CommandMessageContext.of(label, "give"));
ECScheduler.runAsync(() -> message.send(context, sender));
```

Each recipient still gets their own render; what the explicit context contributes is the command
scope, not the recipient.

---

## Upgrading a command: the language file keeps the old entries, and they do nothing

A help-line entry is filed under the **command path** (`lp.user.permission.SET`) and a static
`LocaleMessage` field under the chain of enclosing simple names. Anything filed under the old scheme -
or under a path you have since changed - is not read, is not deleted, and is not reported: the new key
is simply created next to it with the annotation's default text.

This is the one upgrade step that bites someone who never recompiles, only updates the jar. After a
version that moves keys, diff the language file and move your translated text onto the new keys; the
orphans are then safe to delete.

---

## Disabling a command moved to an opt-in file, and a disabled parent always wins

The single `commands.yml` that used to gate every command of every plugin is **no longer read**
(it is not migrated and not deleted either). Its replacement is off by default: set
`Settings.Commands.REGISTRY_FILES_ENABLED: true` and rewrite the entries under
`plugins/EverNifeCore/commands/<PluginName>.yml`, nested like the tree. A server that disabled a
command through the old file gets that command **back** on the first boot after the upgrade.

Inside the new file, a branch with `enabled: false` takes its whole subtree with it, and a child
that says `enabled: true` underneath it does **not** come back - the parent wins, because a revived
child would sit at the end of a path nobody can type. The console only reports how many entries
changed; turn on the `COMMAND_REGISTRY` debug module to see which ones, and why each was ignored.

---

## `argumentos.get(0)` is the first token after the PATH, not after the label

The `MultiArgumentos` a method receives is the window that executable owns. For a leaf under a node,
`/mycmd user Steve set a b`, `getStringArg(0)` is `a` - the label, the literals and the captured tokens
are all already gone. The same is true of `ArgInfo.getIndex()` inside a parser.

This one compiles fine and reads the wrong token, which is the worst kind. Grep your commands for
`argumentos.get` before assuming an upgrade was source-compatible.

---

## A command registered after startup needs a command tree sync on Arclight

Arclight (measured on NeoForge 1.21.1) dispatches player commands against a command tree it only
rebuilds at the end of startup. A command put in the `CommandMap` later - on the first tick, to win an
alias from another plugin - runs from the console but answers `Unknown or incomplete command` to
players. Paper and Youer run it.

`FinalCMDManager.registerCommand` handles it: after the core enabled, on Arclight 1.13+, it calls
`CraftServer#syncCommands` on the next tick, once for every registration of that tick. A plugin that
registers a command straight in the `CommandMap` does not get that, and has to call `syncCommands`
itself (`minecraft:reload` on the console also fixes it).

---

## A command's name is visible to players who cannot run it

The `@FinalCMD` permission is checked by the framework, not by Bukkit: the Bukkit command carries no
permission. From 1.13 a Bukkit permission removes the command from the player's command tree, and the
player gets the vanilla `Unknown or incomplete command` instead of the message naming the missing
permission. The cost is that the command NAME is offered to everyone: in the command tree a 1.13+
client tab-completes from, and in the command-name completion of a pre-1.13 server. Arguments and
subcommands stay hidden - the framework's own tab answers those, by the same access rules as the
dispatch. Running it still refuses, and says why.

---

## Tab-complete answers nothing rather than answering wrong

Where the framework cannot say what a position holds, the answer is an **empty list**. There is no
fallback to the platform's "list the online players", because that reply looks exactly like a correct
one: a player learns to trust a tab that suggests a player name where a backend id was expected.

And what tab hands your parser is the **raw token** an ancestor captured -
`TabContext.getCaptureToken("user")` - never a resolved value. Tab runs once per keystroke; resolving
a player, a region or a database row on every one of them is a cost the traversal never needed. If you
want the object, resolve it yourself, with your own cache.

---

## `@Arg(fromSender = true)` only fires when its own position is empty

An inferred argument does not hand the token back to the argument after it. In practice it has to be
the **last** positional (or optional): put one in the middle and the tokens after it shift onto the
wrong parameters. The parser also has to override `fromSender(ParseCall)` - one that does not is
refused at registration rather than silently eating a token.

---

## A contextual parameter resolves BEFORE the tokens, and that `null` is the contract

A contextual parameter runs before the tokens by default (`ResolutionPhase.BEFORE_ARGUMENTS`), and that
is what lets a positional's parser read what the invocation produced. The price is symmetric: inside such
a parser, `previouslyParsed(...)` for anything a token or a flag produced answers **`null`** - those have
not run yet. It is a contract, not a missing value, so there is nothing to null-check your way out of.

An ancestor's **capture** is the exception, and not an accident: it was resolved while the path was being
walked, before any parameter of the method, so it is already in the bag when the first contextual runs.

If your parser needs a typed value, say so once, on the parser:

```java
@Override
public ResolutionPhase defaultPhase() {
    return ResolutionPhase.AFTER_ARGUMENTS;
}
```

A single parameter can override it either way with `@Arg.Contextual(value = "...", phase = ...)`, and
the annotation always wins. Answering `PARSER_DEFAULT` from `defaultPhase()` is refused at registration -
that value is the question, not an answer to it.

---

## A contextual parser that does I/O should declare `AFTER_ARGUMENTS`

The early phase runs for **every** dispatch of the method, before the framework knows whether the tokens
are even parseable. A parser that hits a database, a web service or a world thread on the early phase
pays that cost on every mistyped command - and then the dispatch aborts on a bad token anyway.

Declaring `AFTER_ARGUMENTS` puts the expensive parameter behind the cheap refusals: the positionals have
already parsed (or already aborted) by the time it runs. Keep the early default only for what is
genuinely free - the sender, the label, the path, the help line.

---

## On 1.7.10 a custom tag written onto a plain `ItemStack` is lost

Below 1.20.5 an item's tag lives in the server's own item. A plain Bukkit `ItemStack` (`new ItemStack(...)`,
or a `clone()` of one) has no such item: the nbt library writes into a server copy and brings the result back
through the stack's `ItemMeta`. On 1.7.10 (Crucible included) the metadata keeps only the keys it knows, so
every custom key is dropped on the way back - no error, the tag is simply not there. Newer servers keep
unknown keys, which is why the same code works everywhere else.

The core's own writes are immune: `editNbt`, `nbt:`, `setUnbreakable` below 1.11 and the region selection
tool all land in a server-backed stack (a `CraftItemStack`), and the builder hands that stack back - keep the
one `build()` returned. `FCNBTUtil.modifyItem` does the same and returns the stack that carries the write.
What still hits it is your own write through `ItemMeta`, or through a raw `NBTItem` in direct-apply mode:
both bring the tag back through the metadata whatever the stack is, so on 1.7.10 the custom key is lost even
on an item taken from an inventory (measured on Crucible).

---

## Hybrids: `getBlockReplacedState()` names the new block, and Crucible skips small moves

Two Bukkit events lie on the Forge hybrids, both measured in a live server:

- On Crucible 1.7.10 and Arclight 1.21.1, `BlockPlaceEvent.getBlockReplacedState()` is read from the world
  after the place, so it reports the block just placed (stone over air reads as stone). The core's
  `track-changes` journal therefore takes a place's original from what the player's right click found at
  that position before the place (`PlayerInteractEvent`), falling back to the event. Your own listener that
  needs the replaced block has to do the same.
- Crucible fires no `PlayerMoveEvent` for a step under about 1/16 of a block, and compares each packet with the
  previous one, not with the last fired position. The drift a player keeps after releasing the keys can cross a
  block border with no event at all. The core's region movement watches a player for 40 ticks after each denied
  step and sends such a drift back; a listener of yours that gates on `PlayerMoveEvent` alone can be crossed.

---

## For contributors: `mavenLocal` + a version that never moves compiles green against an API that is gone

The project version is **3.0.1 and stays 3.0.1** - it is not bumped for an API break, a rename or a
removed class. Sibling projects (a plugin, the template, another FinalCraft library) resolve
EverNifeCore from `mavenLocal` at that one coordinate. Put those two together and you get a build that
is green and wrong:

- You change or delete something in EverNifeCore and **do not** run `publishToMavenLocal`. The sibling
  keeps compiling against the jar from last week: an API you already removed still resolves, and code
  written against the API you just added does not.
- Gradle has nothing to notice. The coordinate did not change, so there is no "newer version
  available", no cache miss, no warning.

The failure surfaces later as `NoSuchMethodError` or `NoClassDefFoundError` at runtime, on a server,
against a jar that compiled cleanly.

```bash
# In EverNifeCore, after any change a sibling compiles against:
./gradlew publishToMavenLocal

# And when a sibling build disagrees with the source you are reading, check the jar's age first:
ls -la ~/.m2/repository/br/com/finalcraft/evernifecore-minecraft/3.0.1/
```

If the mtime is older than the change you are looking for, the compiler is telling you the truth about
a jar that is not the code. Republish before debugging anything else.

---

## For contributors: the Java 8 API floor bites in the dual-target modules

`common`, `minecraft`, `api-contracts`, and `libby` compile to **Java 8 bytecode with a Java 8 API
floor** (`options.release = 8`). Modern *syntax* is allowed (via Jabel), but a Java 9+ *library API*
- `List.of`, `Optional.isEmpty`, `String.strip`, ... - will not compile there, and `record`/`sealed`
are unavailable.

The four version-compat modules (`minecraft:modules:*`) are the opposite trap: they have **no API
floor** at all (they can't use `options.release` because they need `sun.misc.Unsafe`). A Java 9+ API
compiles cleanly there and then fails at runtime on a 1.7.10 server - only code review catches it.
`hytale` is plain Java 25 with no cap. See
[[Java Versions and Toolchains|Java-Versions-and-Toolchains]].

---

## See also

- [[PlayerData and PDSections|PlayerData-and-PDSections]] - the async section model in full.
- [[Storage Backends]] - where data lives and how the admin picks a backend.
- [[Command Framework]] - the tree, the five dispatch phases, and what each shape error refuses.
- [[Argument Parsing]] - the window, `fromSender`, the variadic tail, the four `ArgParser` methods,
  and the `ResolutionPhase` that decides when a contextual parameter runs.
- [[Architecture Overview|Architecture-Overview]] - startup order and the two abstraction seams.
- [[Java Versions and Toolchains|Java-Versions-and-Toolchains]] - the bytecode/API-floor rules.
- [[Screens]] - the chest's editable areas, `StoredInventory` and its thread contract.
- [[Testing Toolkit|Testing-Toolkit]] - the published test engine, and why a lenient double hides bugs.
- [[Logging and Debug Modules|Logging-and-Debug-Modules]] - the `{}` format in full, and the debug
  switches an admin flips.
- [[Forge Hybrids|Forge-Hybrids]] - the by-name Forge route in full, and the hybrids it has run on.
- [[Hytale Platform|Hytale-Platform]] - what the region protection covers on Hytale, and how.
