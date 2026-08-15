# Events

**What this page covers:** the `ECEventBus` - one platform-agnostic bus that every EverNifeCore
plugin subscribes to - how an event of yours becomes visible to the Bukkit or Hytale server, the
order things are delivered in, and the traps that come with mirroring one event into two worlds.

The bus lives in `br.com.finalcraft.evernifecore.eventbus` (`common`); the events it carries live
under `br.com.finalcraft.evernifecore.api.events`.

---

## The two halves of a post

`ECEventBus.post(event)` runs two phases, in this order:

1. **The local phase** - every handler subscribed on the bus, in priority order.
2. **The native phase** - the registered `ECNativeAudience`s, in registration order. Bukkit, Hytale
   and the Forge side of a hybrid server are audiences like any other, and anything else plugs into
   the same seam.

```mermaid
flowchart TD
    P["producer: bus.post(event)"] --> L["local phase<br/>every subscriber, priority order"]
    L --> G{"instanceof ECEvent<br/>and this bus mirrors?"}
    G -->|"no"| R["return the event"]
    G -->|"yes"| A1{"audience.hasListeners(eventClass)?"}
    A1 -->|"no"| A2["next audience"]
    A1 -->|"yes"| D["audience.dispatch(event)"]
    D --> A2
    A2 --> R
```

`post` returns the event, so a producer can read back whatever the handlers changed on it. A handler
or an audience that throws is logged and skipped - it never breaks the producer, and it never stops
the ones queued behind it.

### The audiences that ship

Three of them exist; a Bukkit server registers two, a Hytale server one.

| Name | Registered by | What it does with the event |
|---|---|---|
| `bukkit` | the Bukkit entry point | fires it on the server, so a plain Bukkit listener hears it |
| `forge` | the Bukkit entry point, right after `bukkit` | holds the seam to the Forge side of a hybrid Bukkit+Forge server. **Nothing crosses it yet**, so its gate answers "no listeners" on every server, whatever the Forge side registered - a hybrid says once that the audience is wired and idle, and `dispatch` never runs. See [Forge Hybrids](Forge-Hybrids) |
| `hytale` | the Hytale entry point | dispatches on Hytale's registry, climbing the event's supertype chain |

The order is the registration order, and on Bukkit it is deliberate: the server's own listeners hear
an event before anything bridging outwards does.

### Getting the bus

```java
ECEventBus bus = EverNifeCore.getEventBus();   // same object as ECEventBus.global()
```

`ECEventBus.global()` is a static holder in `common`, created once per classloader. It exists before
any platform loads, which is why it is **not** a registered provider: a re-instantiated platform
cannot orphan the subscriptions taken against it.

`ECEventBus.create()` builds a **scoped** bus for a subsystem's own traffic. It never mirrors: an
audience added to it is accepted and never called.

---

## Two shapes of event, and the hierarchy is the policy

There is no `mirrorsToPlatform()` flag and no per-event configuration. What an event extends is the
whole statement:

| Declaration | Reaches the bus subscribers | Reaches the platforms |
|---|---|---|
| `implements IECEvent` | yes | **never** - by construction |
| `extends ECEvent` | yes | yes, when an audience has listeners |

`ECEvent` is a [platoverride stub](Platform-Abstraction): `api-contracts` holds an abstract class
with no body, and each platform ships the real one under the same fully-qualified name. On Bukkit
that real class **is** an `org.bukkit.event.Event`; on Hytale it **is** an `IEvent<Void>`.

**In a platform-agnostic module you write both clauses:**

```java
public class ShopPurchaseEvent extends ECEvent implements IECEvent {

    private final PlayerData buyer;

    public ShopPurchaseEvent(PlayerData buyer) {
        this.buyer = buyer;
    }

    public PlayerData getBuyer() {
        return buyer;
    }
}
```

The stub deliberately does not implement `IECEvent`: that interface lives in `common`, which already
depends on `api-contracts`, and the reverse dependency is a build cycle. Inside a platform module
(`minecraft`, `hytale`) the real base already carries `IECEvent`, so `extends ECEvent` alone
compiles - but the two-clause form compiles and runs **everywhere**, and the one-clause form does
not. Write both unless you are certain the class will never leave the platform module.

An event that must stay inside your plugin - the hot one fired thousands of times a tick - stops at
`implements IECEvent`. No audience can ever see it, and nothing has to remember to keep it out.

### Cancellation

Cancelling goes through `ECCancellable`, which is a platoverride stub too - the real one extends
Bukkit's `Cancellable` / Hytale's `ICancellable`, so a native listener cancels through the API it
already knows and the bus sees it.

```java
public class ShopPurchaseEvent extends ECEvent implements IECEvent, ECCancellable {

    private boolean cancelled;

    @Override
    public boolean isCancelled() {
        return cancelled;
    }

    @Override
    public void setCancelled(boolean cancelled) {
        this.cancelled = cancelled;
    }
}
```

A bare `isCancelled`/`setCancelled` pair **without** `ECCancellable` is cancellation nobody honours:
the bus only steps a handler aside for an `ECCancellable`, and a platform only offers "cancel" for
its own `Cancellable`. See [Names an event may not take](#names-an-event-may-not-take).

---

## Subscribing

### Functionally, with a handle

```java
ECEventSubscription<ECPlayerQuitEvent> subscription =
        EverNifeCore.getEventBus().subscribe(ECPlayerQuitEvent.class, event -> {
            event.getPlayerData().markDirty();
        });

subscription.unsubscribe();   // idempotent; isActive() answers false afterwards
```

Four overloads, so priority and plugin ownership are independent choices:

| Overload | What it adds |
|---|---|
| `subscribe(Class, Consumer)` | NORMAL priority, nobody owns it |
| `subscribe(Class, ECEventPriority, Consumer)` | a priority |
| `subscribe(ECPluginData, Class, Consumer)` | ownership: dropped on that plugin's shutdown |
| `subscribe(ECPluginData, Class, ECEventPriority, Consumer)` | both |

**Prefer the owned overloads inside a plugin.** The default `IECPluginBootstrap.onECPluginShutdownPre()`
calls `unsubscribeAll(getPluginData())` alongside the listener and command cleanup, so an owned
subscription cannot outlive the plugin that took it:

```java
EverNifeCore.getEventBus().subscribe(getPluginData(), ECPlayerFullyLoggedInEvent.class, event -> {
    event.getPlayer().sendMessage("welcome back");
});
```

If you override `onECPluginShutdownPre()`, call `super.onECPluginShutdownPre()` or you take that
drain away.

### Annotated, on a listener

Any `ECListener` registered through `ECListener.register(...)` is handed to the bus automatically -
its `@ECEventHandler` methods taking an `IECEvent` are subscribed, and `unregisterThis()` drops
them:

```java
public class ShopListener implements ECListener {

    @ECEventHandler(priority = ECEventPriority.LAST)
    public void onLogin(ECPlayerFullyLoggedInEvent event) {
        Player player = event.getPlayer().getDelegate(Player.class);
        //...
    }
}
```

For an object that is not an `ECListener`, `bus.register(listener)` / `bus.unregister(listener)`
scan it by hand. That scan only takes methods whose single parameter is an `IECEvent`; anything else
is left to the platform route below.

### Subscribing to a supertype or a marker interface

The dispatch index matches with `isAssignableFrom`, which covers superclasses **and** interfaces:

- subscribing to `ECPluginReloadEvent` hears both `Pre` and `Post`;
- subscribing to an interface your events carry hears every one of them.

A subscription taken while a delivery is running only hears the **next** post: the plan a post
iterates is a snapshot, so subscribing (or posting again) from inside a handler is safe.

---

## Priority

`ECEventPriority` is a five-step scale over `short` values, lowest first:

| Step | Value | Bukkit equivalent |
|---|---|---|
| `FIRST` | -21844 | `LOWEST` |
| `EARLY` | -10922 | `LOW` |
| `NORMAL` | 0 | `NORMAL` |
| `LATE` | 10922 | `HIGH` |
| `LAST` | 21844 | `HIGHEST` |

Handlers at the same priority run in the order they subscribed.

`@ECEventHandler` also takes a raw `priorityValue()` for the handler that has to sit right before or
after another one; it wins over `priority()` when set. Every route that registers an
`@ECEventHandler` - the bus, the Bukkit route and the Hytale route - resolves it through the same
`ECEventPriority.of(annotation)`, so none of them can honour only half of it.

```java
@ECEventHandler(priorityValue = -30000)   // earlier than FIRST
public void veryEarly(ECPlayerQuitEvent event) { }
```

> `-1` is the sentinel meaning "no raw value given", so it is the one `short` you cannot ask for -
> a handler declaring `priorityValue = -1` gets the `priority()` step instead. Use `0` or `-2`.

`toBukkitPriority` cuts the EC scale at the midpoints between its own steps. **`MONITOR` is
unreachable on purpose**: it is Bukkit's watch-never-change slot, and an EC handler asking for
`LAST` is asking to be last among handlers, not to stop being one. `McECEventHandlers.toBukkitPriority(short)`
is public for a plugin building a bridge of its own. On Hytale the `short` is passed straight
through, because Hytale uses the same scale.

---

## Where an `@ECEventHandler` method ends up

One annotation, three destinations. **The parameter type decides**, and it is asked in this order:

```mermaid
flowchart TD
    M["@ECEventHandler method<br/>on a registered ECListener"] --> Q1{"parameter is an IECEvent?"}
    Q1 -->|"yes"| BUS["subscribed on the ECEventBus"]
    Q1 -->|"no"| Q2{"parameter is the platform's<br/>own event type?"}
    Q2 -->|"yes"| NAT["registered on the native bus<br/>Bukkit registerEvent / Hytale registerGlobal"]
    Q2 -->|"no"| ERR["logged, and the WHOLE listener<br/>is rolled back"]
```

`IECEvent` is asked **first**, and that is not an accident: an `ECEvent` is both an `IECEvent` and a
platform event, so registering it on the native bus as well would deliver it twice - once from the
bus, once from the mirror the bus feeds.

| Parameter type | Registered by | Notes |
|---|---|---|
| `IECEvent` subtype | `ECEventBus` | the platform route skips it |
| `org.bukkit.event.Event` | `pluginManager.registerEvent(...)` | executor filters by the exact parameter type |
| Hytale `IEvent` | `eventRegistry.registerGlobal(...)` | `ignoreCancelled` honoured for `ICancellable` |
| anything else | nothing | severe log + `RuntimeException`, listener rolled back |

**The rollback is total.** A listener with one unregisterable `@ECEventHandler` method gets
`HandlerList.unregisterAll(listener)` (Hytale: every registration undone) and the registration
throws - the plain `@EventHandler` methods it also had go with it. Half a listener answering events
is worse than one that plainly did not load.

Bukkit's own `@EventHandler` keeps working exactly as before, on the same listener if you like. The
Bukkit route exists because a `@ECEventHandler` method carries no `@EventHandler`, so the server's
own scan never sees it.

---

## The canonical events

Three events ship with the core. All of them are `extends ECEvent`, so a plain platform listener
hears them too.

| Event | Fired when |
|---|---|
| `api.events.player.ECPlayerFullyLoggedInEvent` | the player is in-game **and** their `PlayerData` is attached |
| `api.events.player.ECPlayerQuitEvent` | the player leaves, **before** the detach and flush |
| `api.events.reload.ECPluginReloadEvent.Pre` / `.Post` | around an ECPlugin reload |

**`ECPlayerFullyLoggedInEvent`** is the point where `PlayerData.getPlayer()` answers. Each platform
decides when that point is reached - the join plus a tick on Bukkit, the connect plus the loaded
data on Hytale - and a player who left in between is never announced at all. `getPlayerData()`,
`getPlayer()` (an `FPlayer`) and `getPDSection(Class)` (the section, waited for) are on it.

`isExternalAuthLogin()` answers whether the login only completed once an external authentication
flow did - AuthMe on Bukkit today. It is a platform-agnostic question: a platform with no such flow
answers `false`.

**`ECPlayerQuitEvent`** is fired while the data is still attached and its sections still cached, so a
handler can read it - and whatever it dirties there rides the flush that immediately follows. That
ordering is the whole reason the event exists at that spot.

**`ECPluginReloadEvent`** declares the platoverride clause on the outer class, and `Pre`/`Post`
extend it. Subscribing to the outer type hears both halves.

### Bukkit-only events

Six more are posted only on Bukkit and live in the `minecraft` module. They are `ECEvent`s carried by
the bus like any other:

| Event | Fired when |
|---|---|
| `minecraft.api.events.ECPlayerChangeChunkEvent` | a player moves from one chunk to another |
| `minecraft.api.events.ECPlayerCraftItemEvent` | a craft completes, with the recipe, the craft count and the amount produced |
| `minecraft.api.events.damage.ECPlayerDamagedByPlayer` | a player's property damages a player |
| `...damage.ECPlayerDamagedByPet` | a pet damages a player |
| `...damage.ECPetDamagedByPet` | a pet damages a pet |
| `...damage.ECPetDamagedByPlayer` | a player damages a pet |

The first two declare a `getHandlerList` of their own. The last four declare none: they share the one
on their base, `damage.ECPlayerdataDamagePlayerdata`, so a listener on that base hears all four - the
family rule at work.

All six are **produced only while somebody listens** - on the bus or on the server. The core hooks
`PlayerMoveEvent`, `CraftItemEvent` and `EntityDamageByEntityEvent` through
`ECListener.registerWhileListened(...)`, so on a server where nobody asked for them those hot
listeners are not registered at all.

Your existing Bukkit `@EventHandler` for any of them keeps working untouched - that is the whole point
of them being `ECEvent`s. What is new is that `@ECEventHandler` and `bus.subscribe(...)` hear them
too, and either of those is what switches the producer on. Which also means
[migrate per event, never per plugin](#migrating-consumers-per-event-never-per-plugin) applies to them:
do not keep a native listener and a bus subscription for the same event.

## Threading

**The producer's contract: build and post on the same thread.**

`ECEvent()` snapshots the thread that built it - on Bukkit, `!Bukkit.isPrimaryThread()` becomes the
event's async flag. `ECEvent(boolean async)` declares it explicitly, for an event that is
asynchronous by nature whichever thread happens to build it. (Hytale has no per-event async flag: it
accepts the value and ignores it.)

```java
public class BackgroundSyncEvent extends ECEvent implements IECEvent {
    public BackgroundSyncEvent() {
        super(true);   // always asynchronous, wherever it is built
    }
}
```

When the flag and the posting thread disagree, the Bukkit audience **logs the mismatch with the
producer's stack and skips only the native phase** - the local phase already ran, and its
subscribers already had the event. Skipping is the lesser evil: a sync event fired off the main
thread does not throw on the old servers, it silently serializes every caller on the plugin
manager's global monitor.

See [Scheduler & Threading](Scheduler-and-Threading) for getting back onto the main thread.

---

## Names an event may not take

On Bukkit, an `ECEvent` **is** an `org.bukkit.event.Event`. Its plumbing is off limits, and a clash
is not a compile error - it is a server that fails at classload, or an event nobody hears.

An `ECEvent` subtype must not declare:

- `isAsynchronous` - **final** on Bukkit's `Event`; redeclaring it is a `VerifyError` the moment the
  class loads;
- `getEventName`, `getHandlers`, `callEvent` - how the server finds and fires listeners;
- `isCancelled` / `setCancelled` **without** implementing `ECCancellable`.

`getHandlerList` is the one Bukkit member an event **may** declare - and should, for a gate of its own
(see [the Bukkit side](#the-bukkit-side-one-handler-list-per-event-if-the-event-asks-for-one)). Only
in one shape, though: the server finds it by name up the hierarchy, invokes it **static** and casts
what comes back, so it must be **public, static, take no parameter and return something**. Anything
else is a listener that fails to register on the server.

Your events are written against the stub, which has none of those members, so nothing but a test
stands between a harmless-looking method and a refused class. The [Testing Toolkit](Testing-Toolkit)
publishes the guard - it checks the reserved names, the cancellation pair and the `getHandlerList`
shape. Point it at your own events:

```java
@Test
void myEventsDeclareNothingReserved() {
    assertEquals(Collections.emptyList(), ECEventConformance.checkAll(
            ShopPurchaseEvent.class,
            ShopRestockEvent.class));
}
```

`ECEventConformance.check(Class)` returns one line per violation and an empty list when the type
conforms - it reports, it does not throw. It checks **the classes you name**; there is no classpath
scan, so a new event is only guarded once it is added to that list.

---

## Asking before building: hasListeners, postIfListened and the listener watch

An event that costs something to build should not be built for nobody. The bus can say **who is
there** per event class and before any event exists, and it offers that answer in two shapes: a
question to ask on the spot, and a pair of actions to run when the answer changes.

### `hasListeners(Class)` - would a post of exactly this type reach anyone?

```java
if (EverNifeCore.getEventBus().hasListeners(ShopStockSnapshotEvent.class)) {
    //...
}
```

It answers yes when a handler is subscribed to **that exact type, to a supertype of it, or to a
marker interface it carries** - the same `isAssignableFrom` match a post runs - and, on a mirroring
bus and only for an `ECEvent`, when a native audience answers yes for that class. A handler
subscribed to a **subtype** does not count: it would not hear that post.

- A bus from `ECEventBus.create()` never mirrors, so its presence is that of its own subscribers
  alone.
- A plain `IECEvent` is never mirrored either, so no audience is asked about it even on the global
  bus.

One index lookup plus one question per audience: cheap enough to ask on every occasion.

### `postIfListened(Class, Supplier)` - build only on a yes

```java
public class ShopStockSnapshotEvent extends ECEvent implements IECEvent {

    public static Object getHandlerList() {
        return ECEvent.getHandlerListOf(ShopStockSnapshotEvent.class);
    }

    private final Map<String, Integer> stock;

    public ShopStockSnapshotEvent(Map<String, Integer> stock) {
        this.stock = stock;
    }

    public Map<String, Integer> getStock() {
        return stock;
    }
}
```

```java
EverNifeCore.getEventBus().postIfListened(ShopStockSnapshotEvent.class,
        () -> new ShopStockSnapshotEvent(scanAllShops()));
```

Nobody subscribed on the bus, no Bukkit `@EventHandler`, no Hytale consumer? **`scanAllShops()` never
runs** and the call returns `null`. With a listener it builds, posts and returns the event, so a
producer can read back what the handlers changed - `null` is the one thing to check for.

### `watchListeners(...)` - switch the source off while nobody cares

The `if` only saves the event. A watch saves the **whole machine behind it**: `onFirstListener` runs
when the first listener of the type appears, `onLastListenerGone` when the last one leaves.

```java
private ECListenerWatch stockWatch;
private ScheduledFuture<?> stockTask;

@Override
public void onECPluginEnable() {
    stockWatch = EverNifeCore.getEventBus().watchListeners(getPluginData(), ShopStockSnapshotEvent.class,
            () -> stockTask = FCScheduler.getScheduler()
                    .scheduleAtFixedRate(this::publishSnapshot, 30, 30, TimeUnit.SECONDS),
            () -> stockTask.cancel(false));
}
```

What the contract guarantees:

- **`onFirstListener` also fires immediately** when somebody already listens at the moment the watch
  is taken. A watch is born absent and is evaluated at once, so a producer never has to ask
  `hasListeners` itself first.
- **Exactly one callback per transition**, on the thread that caused it and outside every lock of the
  bus - so a callback may subscribe, unsubscribe or register a native listener of its own without
  deadlocking.
- **A callback that throws is logged, and the watch keeps the state it had just moved to**: it does
  not retry, and the next transition still fires.
- **`onLastListenerGone` is nullable**, for a producer with nothing to undo.
- **`stop()` is silent and idempotent**: no callback fires for a stopped watch, whatever the presence
  does afterwards. `getEventTypes()`, `hasListeners()` and `isActive()` are the rest of the handle.
- **The owned overloads are drained on shutdown.** `watchListeners(ECPluginData, ...)` ties the watch
  to a plugin, and `unsubscribeAll(plugin)` stops it - the same drain the owned subscriptions get.
  Prefer them inside a plugin; a watch taken without an owner is yours to `stop()`.

For a producer of a **family**, the multi-type overload is present while *any* of the types has a
listener - and it must name the **concrete types actually posted**, not the base:

```java
EverNifeCore.getEventBus().watchListeners(getPluginData(),
        Arrays.asList(ArenaStartEvent.class, ArenaEndEvent.class),
        arenaTicker::start,
        arenaTicker::stop);
```

Someone subscribing to the base `ArenaEvent` still opens that watch, because `hasListeners` counts a
supertype subscriber. Watching the base instead would be the broken direction: a subscriber of
`ArenaStartEvent` alone is a subtype, and would not open it.

### `ECListener.registerWhileListened(...)` - the producer idiom

When the expensive source is a native listener, the watch is already written for you: the listener is
registered on the first listener of what it produces and unregistered with the last.

```java
ECListener.registerWhileListened(ecPluginData, new PlayerMoveListener(), ECPlayerChangeChunkEvent.class);
```

The three core producers hooked on hot Bukkit events use exactly this - `PlayerMoveListener`,
`PlayerCraftListener` and, over the four concrete damage events, `PlayerDamageByEntityListener`. On a
server where nobody asked for `ECPlayerChangeChunkEvent`, no `PlayerMoveEvent` handler is registered
at all. It returns the `ECListenerWatch`, and the watch belongs to the plugin, so shutdown drains it.

### `refreshListenerWatches()` - telling the bus the native side moved

The bus re-evaluates the watches on its own mutations. It cannot see a **native** registration, so an
audience that can observe its own calls it - on Bukkit, `ECHandlerList` reports every registration and
unregistration, which is why a watch follows a Bukkit `@EventHandler` exactly as it follows a bus
subscriber. It is idempotent: a call that changes nothing costs one pass and fires nothing.

A test drives the same seam by hand, through the [Testing Toolkit](Testing-Toolkit)'s
`RecordingAudience`:

```java
ECEventBus bus = EventBuses.mirroring();
RecordingAudience audience = new RecordingAudience();
audience.setHasListeners(false);
bus.addNativeAudience(audience);

List<String> log = new ArrayList<>();
bus.watchListeners(SampleEvent.class, () -> log.add("first"), () -> log.add("last"));
assertEquals(Collections.emptyList(), log);

audience.setHasListeners(true);
bus.refreshListenerWatches();          //what a real native audience does when its listeners change
assertEquals(Collections.singletonList("first"), log);
```

### The Bukkit side: one handler list per event, if the event asks for one

On Bukkit an `ECEvent` **is** an `org.bukkit.event.Event`, and the server finds the `HandlerList` a
listener registers into by walking up the hierarchy to the first class that **declares** a static
`getHandlerList`. Every EC event may declare one, and should - that is what buys it a gate that
answers for that event alone.

In a platform-agnostic module the return type is `Object`, because the module cannot name
`HandlerList`:

```java
public static Object getHandlerList() {
    return ECEvent.getHandlerListOf(ShopStockSnapshotEvent.class);
}
```

Inside the `minecraft` module the compiler sees the base's own `static HandlerList getHandlerList()`
and demands a compatible return type, so the same line reads:

```java
public static HandlerList getHandlerList() {
    return (HandlerList) ECEvent.getHandlerListOf(ECPlayerChangeChunkEvent.class);
}
```

**Declare it once, on the class native listeners subscribe to.** A subclass that declares its own
**leaves the family**: a Bukkit listener on the parent stops hearing it, because the parent's list is
no longer the one it registers into. `ECPluginReloadEvent` declares it on the outer class only, so
`Pre` and `Post` share it and a Bukkit listener on the base hears both - the same thing subscribing to
the base does on the bus. The bus itself has no such split: `isAssignableFrom` always hears the whole
subtree, whatever the lists look like.

An event that declares **nothing** falls back to the family list of `ECEvent`, shared by every other
undeclared EC event. That still works, but the gate becomes conservative: it opens for your event as
soon as a sibling has a listener, and the post costs a `callEvent` whose executors then filter by the
handler's parameter type - so a listener still only ever hears its own event.

Registration, dispatch and the gate all resolve through the **same** lookup (`McHandlerLists`),
computed the way the plugin manager computes it, so the three can never disagree about which list an
event uses. A `getHandlerList` of the wrong shape is reported once, in a message that names the fix,
and the family list stands in for it.

For an event fired often enough that any of this matters:

| Option | How | What you give up |
|---|---|---|
| Give it a list of its own | declare `getHandlerList` as above | nothing, unless it is a subclass - then it leaves its parent's family |
| Keep it off the mirror | `implements IECEvent`, do not extend `ECEvent` | no platform listener can ever hear it |
| Skip the mirror per post | `bus.postLocal(event)` | the platforms miss *that* post; the type stays mirrorable |
| Keep it native | a plain platform event, outside the bus | it is not portable to the other platform |

### The Hytale side

Hytale dispatches by **exact** class, so the audience climbs the chain from the concrete class up to
(and not including) `ECEvent` and asks each level for its dispatcher - which is also what keeps
"subscribe to the base, hear the family" true there. The gate is per class and by **poll**: asking
`dispatchFor(...).hasListener()` is a map read and **creates nothing** on the server's bus. Polling is
what the platform allows - Hytale offers no callback for a registration, so a bus subscription or an
`@ECEventHandler` drives the listener watches, while a raw `registerGlobal` straight on the server is
seen the next time somebody asks and never pushes a watch by itself.

---

## Migrating consumers: per event, never per plugin

While the ecosystem moves from platform-native events to the bus, a producer and a consumer can
disagree about which world an event lives in. The failure mode is **double delivery**:

> A plugin that both subscribes to `ECPlayerFullyLoggedInEvent` on the bus **and** keeps a Bukkit
> `@EventHandler` for the same event runs its logic twice - the bus delivers once, and the mirror
> makes the server deliver again.

The six [Bukkit-only events](#bukkit-only-events) are in exactly that position: they used to be fired
straight at the server and are now posted through the bus, so a plugin that keeps its old
`@EventHandler` for `ECPlayerCraftItemEvent` and adds a `subscribe(ECPlayerCraftItemEvent.class, ...)`
alongside it hears every craft twice.

The rule that avoids it: **migrate consumers one event at a time, not one plugin at a time.** For a
given event, move every listener of it to the bus in the same change, and delete the native one.
Two events of the same plugin may sit in different states without any harm; two listeners of the
same event may not.

The same hazard is why the `@ECEventHandler` router asks `IECEvent` first: within one listener it
picks the bus and stays there.

---

## Writing your own native audience

`ECNativeAudience` is the seam Bukkit, Hytale and the Forge bridge themselves go through. Anything
else that speaks a native bus - a test double, a metrics tap, another modding platform - registers
the same way:

```java
public class MyAudience implements ECNativeAudience {

    @Override
    public String name() {
        return "my-bus";
    }

    @Override
    public boolean hasListeners(Class<? extends IECEvent> eventType) {
        return MyNativeBus.hasSubscribers(eventType);
    }

    @Override
    public void dispatch(IECEvent event) {
        MyNativeBus.publish(event);
    }
}
```

```java
ECEventBus.global().addNativeAudience(new MyAudience());     // in your enable
ECEventBus.global().removeNativeAudience("my-bus");          // in your shutdown
```

- The SPI is typed on `IECEvent`, not `ECEvent`. An audience that wraps the event rather than
  casting it needs nothing from `api-contracts` on its classpath.
- **`hasListeners` takes the class, not an instance** - the bus asks it before any event exists, for
  `hasListeners(Class)` and for the listener watches. An audience that can see its own native
  registrations calls `ECEventBus.global().refreshListenerWatches()` when they change, so a watch
  follows them; one that cannot answers by polling, and says so in its own documentation.
- `addNativeAudience` is **idempotent by `name()`**: re-registering replaces the audience in place,
  keeping delivery order stable across a re-enable instead of stacking a second copy that would
  deliver everything twice.
- `dispatch` receives the **same instance** the producer posted, and is only called after
  `hasListeners` said yes. An audience is expected to swallow and log its own errors; the bus catches
  whatever escapes anyway, and the remaining audiences still run.
- `getNativeAudiences()` returns the current list, in delivery order.

---

## Lifetime and reloads

The global bus is a static holder: it lives as long as its classloader does. Each platform loader
registers its audiences in `onECPluginEnablePost()` and removes them in `onECPluginShutdownPre()` -
two on Bukkit (`bukkit` and `forge`), one on Hytale - so a normal enable/disable cycle leaves no
stale audience behind. The same shutdown hook calls `unsubscribeAll(getPluginData())`, which is the
one drain for a plugin: it drops the subscriptions it owns **and stops the listener watches it owns**,
subscriptions first, so a watch closed by their departure still hears it before detaching.

> **Reloading the core itself with a plugin manager (plugman and friends) is not supported.** It
> builds a new classloader, and with it a second `ECEventBus.global()` that knows none of the earlier
> subscriptions - producers post into one bus while the subscribers wait on the other. Restart the
> server; this is the same reason [Installation](Installation) says never to `/reload`.

---

## See also

- [Platform Abstraction](Platform-Abstraction) - the platoverride pattern `ECEvent` and
  `ECCancellable` are built on.
- [PlayerData & PDSections](PlayerData-and-PDSections) - what the login and quit events hand you.
- [Scheduler & Threading](Scheduler-and-Threading) - main thread, async work, and the tick.
- [Testing Toolkit](Testing-Toolkit) - `RecordingAudience`, `EventBuses.mirroring()` and
  `ECEventConformance`.
- [Hytale Platform](Hytale-Platform) - the Hytale audience and its exact-class dispatch.
- [Forge Hybrids](Forge-Hybrids) - the `forge` audience, the inbound `ForgeListener` API, and which
  hybrids either of them has been run on.
