# Scheduler and Threading

EverNifeCore gives you one platform-agnostic entry point - **`ECScheduler`** - for both off-thread work
and hops onto the game's main thread. Off-thread work runs on a **virtual-thread** executor when the JVM
supports it (Java 21+), and falls back to a bounded pool on older runtimes. The main-thread bridge is
platform-specific: `McFCScheduler` on Bukkit, `HyFCScheduler` on Hytale.

## ECScheduler (platform-agnostic)

`br.com.finalcraft.evernifecore.time.ECScheduler` is a static utility. Its core is a single shared
`VirtualThreadedScheduledExecutor` (from the EveryLibs `executors` package) named `"fcscheduler"`.

```java
import br.com.finalcraft.evernifecore.time.ECScheduler;

// Run now, off the main thread.
ECScheduler.runAsync(() -> {
    // safe for blocking I/O: DB call, HTTP, file read, ...
});

// Run once after a delay (milliseconds), off the main thread.
ECScheduler.scheduleAsync(() -> reloadCaches(), 5_000);

// Run after 30 s, then 30 s after each run ends, until cancelled.
ECScheduler.RepeatingTask sweep = ECScheduler.repeatAsync(() -> expireOldEntries(), 30_000, 30_000);
sweep.cancel();   // no run starts after this; one already running finishes
```

`runAsync`, `scheduleAsync` and every run of `repeatAsync` wrap your `Runnable` so an uncaught `Throwable` is
printed rather than killing the worker - a failing task never takes the pool down with it, and a repeated task
still runs the next time. `scheduleAsync` and `repeatAsync` go through `ECScheduler.Backend`, which a test swaps for
a virtual clock (`TestClock`: `advance(period)` then `runDue()` runs one pass), so a repeated job is testable
without sleeping. The underlying executor (`getScheduler()`) is still there for a fixed-rate schedule, outside
that seam.

### Virtual threads, with a fallback

The shared executor uses **virtual threads on Java 21 or newer**, which makes it ideal for tasks that
block (`Thread.sleep`, socket/JDBC I/O): a blocked virtual thread parks cheaply instead of pinning an OS
thread. On a JVM older than 21 it degrades gracefully to a **fixed thread pool bounded to the number of
CPU cores** - the detection is done through reflection, so the same JAR runs everywhere. On a Bukkit
1.7.10 server (Java 8) you get the bounded pool; on a modern Java 21 host you get virtual threads, with no
code change.

For an ad-hoc executor with the same policy, EveryLibs exposes
`FCExecutorsUtil.createVirtualExecutorIfPossible(name)` (`br.com.finalcraft.everylibs.executors.util`),
which returns an `ExecutorService` backed by virtual threads when possible and a plain pool otherwise. The
legacy-import path uses it to fan work out across a temporary pool.

## Getting onto the main thread from `:common`

Code that must not import a platform hops through `ECScheduler`; each platform installs its main thread there
(`ECScheduler.setMainThread`, from its instance initializer) before any bootstrap hook.

```java
ECScheduler.onMainThread(() -> player.sendMessage("done"));        // in place when already on the main thread
ECScheduler.onMainThreadLater(() -> warmUpCaches());               // never in place
```

| Verb | Bukkit | Hytale |
|---|---|---|
| `onMainThread(task)` | in place on the server thread, else as `onMainThreadLater` | in place on the core's own main thread (`evernifecore-main`), else as `onMainThreadLater` |
| `onMainThreadLater(task)` | a zero-delay `runSync` task: asked during enable it runs on the first tick, after every plugin enabled; asked from a running scheduler task it may run in that same tick; it holds the tick until it returns | queued on the core's own main thread - one thread for the server, tasks one at a time in the order asked; asked before the start phase (every plugin's `setup()` done, worlds loaded) it waits for it, asked after it runs next; it holds that thread until it returns |

Both return a `CompletableFuture` completed with the task's outcome (a throwable is printed too), and throw
`IllegalStateException` when no platform installed a main thread. Hytale ticks each world on its own thread and has no server thread, so the core owns one:
code written for one main thread (no lock between two main-thread tasks) is correct on both platforms. Never join an
`onMainThreadLater` future from the main thread - the task is queued behind the caller. `onMainThreadLater` is not "the next tick": to
pace work one piece per tick use `IPlatform.runOnWorldThreadNextTick(world, task)`. In tests,
`Platforms.mainThreadInline()` (and `Platforms.lenient()`) installs a main thread that runs both verbs in place for
the life of the `ECoreTestWorld`; a strict platform without it refuses the hop and names that builder call.

### Effects run on the target's thread

`Effects.apply(ctx, effect)` (see [[Logic|Logic]]) is the one place a logic effect is applied, and it picks the
thread itself: already on the world thread of the context's player it runs in place; otherwise it queues on that
world's thread (`IPlatform.runOnWorldThread` - the world's executor on Hytale, the main thread on Bukkit). A context
without a player goes through `ECScheduler.onMainThread`. A `delay` or `repeat` waits on `ECScheduler` and looks the
player up again when it fires; a player who left meanwhile goes to the `DeferredEffectSink`, never to an offline
handle. Conditions and costs (`Gate.check`/`pay`) run on the caller's thread and never block on I/O.

## Getting back onto the main thread (Bukkit)

Most Bukkit API is only safe on the server's main thread. `McFCScheduler`
(`ECScheduler.getMinecraftScheduler()`, or the static `McFCScheduler.INSTANCE`) is the bridge back.

```java
McFCScheduler mc = ECScheduler.getMinecraftScheduler();

mc.runSync(() -> player.sendMessage("done"));       // next tick, on the main thread
mc.scheduleSyncInTicks(() -> spawnReward(), 20);     // 20 ticks (~1s) later, main thread
mc.scheduleSync(() -> flush(), 5_000);               // 5s later (ms delay), then hop to main
```

| Method | Behavior |
|---|---|
| `runSync(Runnable)` | Runs the task on the main thread on the next tick (`BukkitRunnable#runTask`). |
| `scheduleSyncInTicks(Runnable, long ticks)` | Runs on the main thread after N server ticks. |
| `scheduleSync(Runnable, long delayMillis)` | Waits the delay on the async scheduler, then hops to the main thread. |

### Waiting for a main-thread result

When an async task needs a value that can only be computed on the main thread, use the
`SynchronizedAction` bridge (`mc.getSynchronizedAction()`):

```java
McFCScheduler.SynchronizedAction sync = ECScheduler.getMinecraftScheduler().getSynchronizedAction();

// Compute on the main thread and block the caller until it returns.
ItemStack held = sync.runAndGet(() -> player.getInventory().getItemInMainHand());
```

`runAndGet(Callable<T>)` runs inline when the caller is already on the main thread; otherwise it posts a
`FutureTask` to the main thread and blocks until it completes. `run(Runnable)` is the void form.
`scheduleAndGet(Callable, delayTicks)` is the delayed variant and, by contract, **must not** be called
from the main thread (it would deadlock waiting on a tick that cannot advance).

> The Hytale side mirrors this through `ECScheduler.getHytaleScheduler()` (`HyFCScheduler`). Writing
> against `ECScheduler` keeps scheduling code portable across both platforms - see
> [Platform Abstraction](Platform-Abstraction).

### Ticks on Hytale

A Hytale world's tick rate is configurable and is not Minecraft's 20, so a tick count means nothing
until you know which clock it is on. `HyFCScheduler` takes it from the world:

- `scheduleSyncInTicks(world, runnable, ticks)` and `SynchronizedAction.scheduleAndGet(world, callable,
  ticks)` (and `schedule(...)`) wait `ticks` of **that world's** own rate.
- `getMainWorldTps()` - the rate of the universe's default world, for code that needs to turn ticks into
  time itself (instead of a hardcoded `ticks * 1000 / 30`).
- `HyFCScheduler.tpsOf(World)` - a world's configured rate; `ticksToMillis(long ticks, int tps)` - the
  conversion.

With no world to ask, each falls back to the server's default rate, `TickingThread.TPS` (30).

## Moving an item: what the framework refuses off the main thread

`StoredInventory` (see [Screens](Screens#the-chest-renderer)) is the one type in the core that **enforces**
the main thread rather than trusting you: an inventory written from two threads is a duplicated item,
and a duplicated item found weeks later is unattributable.

**Three doors are guarded**, and each throws from anywhere else, naming the thread that tried:

```java
setItem(UpdateCause, int, ItemStack)
setItemSilently(int, ItemStack)
setCapacity(int)
```

**Three are not**, and that is deliberate:

```java
setMaxStackSize(int slot, int max)
onPreUpdate(Consumer<StoredInventoryItemPreUpdateEvent>)
onPostUpdate(Consumer<StoredInventoryItemPostUpdateEvent>)
```

**Describing an inventory is not moving anything.** None of those three can put an item anywhere, and
a plugin that lays its inventories out while loading is not on the main thread when it does it. Do not
read "changes are main-thread only" as covering all six - it covers the three that move an item.

**Reading is allowed from any thread** and answers a snapshot: a slot is written and copied under the
same lock, so a reader gets the whole stack before a change or the whole stack after it, never a stack
being edited. What a reader cannot have is a promise that the snapshot is still true by the time it is
used - nothing off the main thread can have that, and holding a lock across a decision would only move
the race somewhere harder to see.

Nothing is refused before the server is up, because the question is put to the server and there is
none yet to answer it.

```java
// Storage answers on a worker thread. Reading the store there is fine; writing is not.
VirtualChestStorage.of(player.getUniqueId()).thenAccept(chest ->
        McFCScheduler.INSTANCE.runSync(() ->
                chest.contents.setItem(UpdateCause.PLUGIN, slot, reward)));
```

> **Rebuilding one from storage is the exception, and it has its own door.** A decoder runs on a worker
> thread and would be refused, handing back an empty inventory that the next save then writes over the
> real data. `StoredInventory.restoring(int)` fills one that is nobody's yet, and `build()` closes
> that door the moment it becomes somebody's. The registered codec already goes through it; you only
> write it when you decode a `StoredInventory` yourself.

## Blocking on a core future: the warning

A `join()` or `get()` on a future the core handed out, made on a server thread while that future is still pending,
logs one WARN line when the wait ends:

```text
[WARNING] A join() on an EverNifeCore future blocked the server thread for 230 ms at
  com.example.shop.ShopCommand.onBuy(ShopCommand.java:42). The server cannot tick while it waits: take the value with
  thenAccept(...) and come back with ECScheduler.onMainThread(...) instead of calling join() there.
```

- **Reading it.** `at ...` is the frame that called `join()`/`get()` (the first one outside the watch and
  `java.util.concurrent`) - your code, or the core method that waited. The milliseconds are how long the tick stood
  still. A server thread is `ECScheduler.isServerThread()`: Bukkit's server thread; on Hytale the core's main thread
  or any world's thread.
- **When it stays quiet.** A future that is already complete (a cached section) costs one check and logs nothing; a
  wait on any other thread (an async task, a virtual thread) logs nothing.
- **Spam.** One line per calling frame per 60 s. The waits in between are counted, and the next line after the window
  says `(and N more time(s) from there since the last warning, the longest X ms)`.
- **What is watched.** The futures of `PlayerController` and `PlayerData` (sections, account sections, lookups,
  logins, saves), `ECScheduler.supplyAsyncFuture` / `runAsyncFuture`, and what a plugin derives from them
  (`thenApply`, `thenCompose`, ...; on a Java 8 server only the common derivations, the `...Async` and
  `...Either`/`...Both` forms are not). Another subsystem's future is not watched yet; core code that hands one out
  wraps it with `BlockingJoinWarning.watch(future)` or creates it with `BlockingJoinWarning.newFuture()`. The type
  stays `CompletableFuture`.

**Leaving it** - do not wait on the server thread; continue when the value arrives and hop back:

```java
// before: stalls the tick until storage answers
JobsSection jobs = PlayerController.getPDSection(uuid, JobsSection.class).join();
player.sendMessage("Level " + jobs.getLevel());

// after: the tick goes on; the message is sent on the main thread once the section is there
PlayerController.getPDSection(uuid, JobsSection.class)
        .thenAccept(jobs -> ECScheduler.onMainThread(() -> player.sendMessage("Level " + jobs.getLevel())));
```

A `join()` that is right where it is (an async task, a shutdown that must wait) runs off the server thread and never
warns. In tests, `Platforms.mainThreadInline()` makes the thread that built the `ECoreTestWorld` the server thread, so a
test's own `join()` on a pending core future logs the line too.

## Async configuration saves

There is no dedicated periodic save thread on this branch. Configuration files persist through
EveryConfig's own asynchronous back-store: call `config.saveAsync()` to hand the write off and return
immediately, or `config.save()` to block until it lands. See [Configuration](Configuration) for the save
model. Player data is flushed on its own schedule by the storage layer - see
[PlayerData and PDSections](PlayerData-and-PDSections).

## Choosing the right thread

- Blocking work (database, HTTP, disk): `ECScheduler.runAsync` / `scheduleAsync`.
- Recurring background work: `ECScheduler.getScheduler().scheduleAtFixedRate(...)`.
- Anything touching the Bukkit world/entities/inventories: `McFCScheduler.runSync` /
  `scheduleSyncInTicks`, or a `SynchronizedAction` when you need the return value.
- Moving an item in a `StoredInventory`: the main thread, and it says so if you do not.

## See also

- [Configuration](Configuration) - `save()` / `saveAsync()`.
- [Platform Abstraction](Platform-Abstraction) - how `ECScheduler` reaches the per-platform schedulers.
- [Architecture Overview](Architecture-Overview) - the startup sequence and provider registration.
- [Screens](Screens) - `StoredInventory`, its stored form and the chest's editable area.
