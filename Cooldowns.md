# Cooldowns

A cooldown in EverNifeCore is a small counter: it remembers *when* something was used and *how many times*,
and answers *"may it be used now?"*. There is **one handle, `Cooldown`**, built from a
[`RepeatPolicy`](#policies) - a bare gap between two uses, a limit of uses, a window that starts the count
over. Where its value lives is a **2x2 matrix** - a counter belongs either to the **server** or to a
**player**, and its reach is either **local** (this server only) or **network** (shared across a network on
the shared backend).

```
                   LOCAL (this server)               NETWORK (shared across the network)
  SERVER-wide      Cooldown.of(owner, id)            Cooldown.network(owner, id)
  PLAYER-owned     Cooldown.of(owner, uuid, id)      Cooldown.network(owner, uuid, id)
```

**Every cooldown has an owner**: the plugin that counts it, passed as its `ECPluginData`. The counter is stored as
`<Plugin>#<id>` (`Cooldowns.keyOf(owner, id)`), so two plugins that both say `daily` keep two counters. A server-wide
counter of nobody in particular names the core as its owner:

```java
Cooldown daily   = Cooldown.of(getPluginData(), "daily");                              // the plugin's own
Cooldown restart = Cooldown.of(EverNifeCore.getEcPluginData(), "restart-warning");    // the server's, global
```

The handle is only a *view* over a `CooldownEntry` (start, duration, uses, window); where that entry lives (a
config file, a PDSection row, an account row, the shared server-cooldown collection) is the route the factory
picked, kept as a field of the handle. Counters owned by a **region, a world or a group** live in the owning
plugin's storage instead - see [Counters of other owners](#counters-of-other-owners-cooldowns).

---

## The four factories

### Server, local - `Cooldown.of(ECPluginData, String)`

Server-wide, this-server-only. Stored in the owner's own `plugins/<Plugin>/Cooldowns.yml` under
`AllCooldowns.<Plugin>#<id>` (only while persistent); the file is opened on the owner's first server cooldown and
let go when the plugin leaves. Synchronous.

```java
Cooldown eventGate = Cooldown.of(getPluginData(), "weekly_event");
if (eventGate.isInCooldown()) {
    eventGate.warnPlayer(sender);          // "you need to wait more ..."
} else {
    eventGate.startWith(7 * 24 * 60 * 60); // start a 7-day cooldown (seconds)
    eventGate.setPersist(true);            // survive a restart
}
```

### Server, network - `Cooldown.network(ECPluginData, String)`

Server-wide and network-wide: a handle over a row in the shared `ec_server_cooldowns` collection on the
account backend, so every instance reads and writes the same state. Synchronous (the collection is warm).

When the network storage is not bootstrapped - a single server with no shared backend - it **collapses to
`Cooldown.of(owner, id)`**: one server *is* the whole network, so a local cooldown already has network reach.

```java
Cooldown global = Cooldown.network(getPluginData(), "global_boss");
global.startWith(300);            // that's it - the handle is born persistent, so this replicates
```

> **A network handle is born persistent.** A network cooldown only means anything if it replicates, so the
> row reaches storage the moment the cooldown is actually **started** (never on a bare read). You do **not**
> need `setPersist(true)` on it; `/eccooldown set ... --network` still calls it, harmlessly.

### Player, local - `Cooldown.of(ECPluginData, UUID, String)`

Owned by one player, this server only: a handle over the player's `PlayerCooldownsLocal`
[PDSection](PlayerData-and-PDSections) row. **Async**, because the row may have to be read from the
backend on a cache miss; for an online player the row is hot-loaded at login, so `.join()` is a cache
hit and safe on the main thread.

```java
Cooldown.of(getPluginData(), uuid, "kit_daily").thenAccept(cd -> {
    if (!cd.isInCooldown()) {
        cd.startWith(24 * 60 * 60).setPersist(true);
    }
});
```

**Not persistent by default** - call `setPersist(true)` to outlive a restart. A non-persistent player
cooldown is still **one value per player, owner and id**: every handle over it (`getCooldown(owner, "x").join()` twice)
sees the same uses and gap until the process ends.

### Player, network - `Cooldown.network(ECPluginData, UUID, String)`

Owned by the player's account and seen by every instance: a handle over the account-shared
`PlayerCooldownsNetwork` [account section](Accounts) row. Async, same as above, and **born persistent**.

### From a `PlayerData` - `getCooldown(owner, id)` / `getNetworkCooldown(owner, id)`

`IPlayerData#getCooldown(owner, id)` and `#getNetworkCooldown(owner, id)` are the shortcuts for the two player
routes, each with a `RepeatPolicy` overload:

```java
Cooldown invite = playerData.getCooldown(getPluginData(), "invite:" + target.getName()).join(); // the sender is online: a cache hit
if (invite.isInCooldown()) {
    invite.warnPlayer(player);
    return;
}
invite.startWith(60);

Cooldown chest = playerData.getNetworkCooldown(getPluginData(), "daily-chest",
        RepeatPolicy.limited(3).window(Window.daily(LocalTime.of(4, 0), Window.getServerZone()))).join();
if (!chest.tryUse()) {
    chest.warnPlayer(player);              // "You already used this 3 of 3 times, until 04:00!"
    return;
}
```

For an offline target, bridge the async result back with
`PlayerController.whenCompleteOnMainThread(future, callback)` instead of blocking.

### Kept in memory only - `Cooldown.inMemory(String)`

A handle that is never stored, never listed by `/eccooldown` and gone with the object: one per command
(`DynamicCommand.getCooldown()` - the link itself is owned, `DynamicCommand.builder(owner)`, and leaves with its
plugin), a parser's throttle. It takes no owner - nothing but the object can reach it.

---

## Policies

A `RepeatPolicy` (`br.com.finalcraft.evernifecore.logic`) says what a use is allowed to be:

| Builder | Meaning |
|---|---|
| `RepeatPolicy.unlimited()` | no limit of uses - only a gap, when set, holds a use back (the default of every factory) |
| `RepeatPolicy.limited(n)` / `once()` | `n` uses (1), forever - or per window when one is set |
| `.cooldown(Duration)` | the least time between two uses |
| `.window(Window)` | the count starts over at each window boundary (`daily at 04:00`, weekly, monthly, cron, season - see [Logic](Logic#windows)) |
| `.reach(LOCAL\|NETWORK)` | where a player's or the server's counter lives |
| `.persistent(boolean)` | outlives a restart; default `true` with a limit, `false` for a bare gap |

`RepeatPolicy.parse(node, zone)` reads `{limit: 3, cooldown: 10m, window: "daily at 04:00", reach: network}`.
The window is evaluated on read: a use in a new window finds the count back at zero, no task resets it.

## The handle API

Two vocabularies on the same `Cooldown`. The **policy** one:

| Method | Effect |
|---|---|
| `canUse()` | the gap has passed and the limit has uses left |
| `tryUse()` / `tryUse(n)` | takes one use / `n` uses at once, all or nothing; `false` and nothing taken when the policy refuses |
| `giveBack()` | gives back one use (the refund of a gate) and closes the gap it opened |
| `getUsesLeft()` | uses left in the current window (`Integer.MAX_VALUE` when unlimited) |
| `getRemaining()` | time until `canUse()`: zero, the gap left, or the window's end when the uses ran out (forever for a limit without a window) |
| `getLastUseAt()` / `seed(Instant)` | the last use / adopt one from elsewhere (a plugin migrating its own date): the gap counts from it, and a limited policy counts that one use in the window of that instant - a use seeded in an older window leaves the current window's count as it is. Do not `tryUse()` and then `seed()` the same use: it counts twice |
| `reset()` | the admin verb: forgets uses, window and gap |
| `explain(Locale)` | "Wait 4m 12s more.", "3 of 3 used until 04:00." |

And the **bare cooldown** one, unchanged since 2.x:

| Method | Effect |
|---|---|
| `startWith(seconds)` / `startWith(value, TimeUnit)` | set the duration and stamp one use now |
| `start()` | stamp one use now with the current duration, counted against a limit |
| `stop()` | clear the gap (see semantics below) |
| `setDuration(millis)` | change the nominal duration |
| `setPersist(boolean)` | whether it outlives the process / reaches storage |
| `isInCooldown()` | true while time is still left on the stored duration |
| `isInCooldown(customWaitSeconds)` | ask against a *different* duration (e.g. a VIP early-access window) |
| `getTimeLeft()` / `getFCTimeFrame()` | remaining time (millis / formatted) |
| `warnPlayer(sender)` | the localized "you must wait N", or "you already used this N of N times" when a limit ran out |

### `stop()` semantics

`stop()` is a **tombstone**, not a delete of nothing: it sets the start anchor to `0`, clears the persist
flag, and stamps the mutation clock. If there *was* a stored row, the route is still told (to drop it) -
and on a network route the tombstone itself is written so peers see the stop rather than resurrecting the
old state.

### The start is an anchor, not a deadline

`CooldownEntry.timeStart` is an absolute epoch **anchor**, and that is deliberate: a read can reinterpret
the same anchor against a duration of its own. Asking `isInCooldown(150)` on a cooldown that was started
for 300 s lets you, say, wave a VIP through at the halfway mark - something an entry that only stored the
expiry could never answer.

---

## Counters of other owners: `Cooldowns`

A [logic](Logic) gate counts per `ProgressOwner`. `Cooldowns.resolve(caller, owner, id, policy)` routes by
the owner's kind: `player` goes to the player's row above (`LOCAL` or `NETWORK` by the policy's reach),
`global` to the server's, and `region`, `world` or a plugin's kind (`group`) to the `ec_cooldowns` collection
of the calling plugin's own storage:

```java
Cooldowns counters = Cooldowns.of(getPluginData(), storage);   // once, on enable; closed with the plugin
Cooldown door = counters.resolve(ProgressOwner.region(arenaId), "vip-door",
        RepeatPolicy.limited(10).window(Window.daily(LocalTime.of(4, 0), Window.getServerZone())));
```

Without `Cooldowns.of(plugin, storage)` only a non-persistent policy resolves for those owners (in memory);
a persistent one is refused with the text that says to open it. Rows are pruned by retention once a minute.
A player's and the server's id is `<plugin name>#<counter id>`, the same key the factories store under, so
`resolve` and `Cooldown.of(owner, ...)` reach one counter.

In a gate, the policy is a cost: `policy.asCost("vip-door")` in Java, or the stock cost
`{type: repeat, counter: vip-door, limit: 3, window: "daily at 04:00"}` in a definition - the use is given
back when a later cost does not come out.

---

## Persistence & replication

| Route | Lives in | Written | Convergence |
|---|---|---|---|
| `Cooldown.of(owner, id)` | the owner's `plugins/<Plugin>/Cooldowns.yml` | on mutation (async save) | none (single file) |
| `Cooldown.network(owner, id)` | `ec_server_cooldowns` on the shared [`network`](Storage-Backends#network) backend | immediately on mutation | last-write-wins merge |
| `Cooldown.of(owner, uuid, id)` | `PlayerCooldownsLocal` PDSection (loaded at login) | on the flush tick, once dirtied | ADOPT_WINNER (per-player) |
| `Cooldown.network(owner, uuid, id)` | `PlayerCooldownsNetwork` account section | on the flush tick, once dirtied | last-write-wins merge |
| `Cooldowns.of(plugin, storage)` | `ec_cooldowns` in the plugin's storage, key `<owner>\|<id>` | on mutation | none (one plugin) |

**The server-network collection is the admin's to rename.** `network.server-cooldowns.collection` in
`storage.yml` is generated on first boot and exists so a name collision with another plugin has a way
out; `cache: { policy: TTL, ttlSeconds: N }` next to it bounds how stale another server's write may look
here when the backend has no change feed. `NOCACHE` is refused - the flush iterates the cached values,
so a route without a cache would lose every write. See
[Storage Backends](Storage-Backends#network).

**Last-write-wins convergence.** Two servers mutating the same cooldown converge through
`CooldownEntry.latest(a, b)`: newest `updatedAt` wins, with fixed tiebreakers (expiry, then start, then
persist, then window start, uses and window end) so `latest(a, b)` and `latest(b, a)` always settle on the
same state. It is deliberately **not**
a max over expiry - that would resurrect a cooldown a newer `stop()` has already tombstoned.

**Read-through / freshness (network routes).** A cache miss is never answered as "no cooldown". The
server-network route reads through to the backend first: a cell the cache-sync marked stale (because a
peer just wrote that very cooldown) misses exactly like a never-seen id, and answering "free" there would
be the cross-server bypass the route exists to prevent. So a miss costs a single point read, only for an
id no row exists for yet or one a peer just wrote.

### Retention

A stored entry is pruned once it can change no answer: its retention window after its nominal end.
`Settings.Cooldown.RETENTION_DAYS` in the core's `config.yml` is the server's default (30). A plugin declares its own
in the `cooldowns` section of its `config.yml` (`CooldownSettings`: `retention-days`, `retention-overrides: {<id>: <days>}`)
and installs it on enable and reload:

```java
CooldownRetention.configure(getPluginData(), settings.getCooldowns());
```

It reaches only that plugin's counters: the same id of another plugin keeps that plugin's retention. It is dropped
when the plugin leaves.

---

## Admin command: `/eccooldown`

Aliases `/eccooldown`, `/eccooldowns`. Covers every quadrant of the matrix - `set`/`setplayer` take the
network reach through a `--network`/`-n` [[flag|Flags]] instead of a separate subcommand. A cooldown is named by its
full key `<Plugin>#<id>`; the plugin part completes from the loaded plugins, and one that names none is refused with
the list:

| Subcommand | Reach |
|---|---|
| `viewserver` | show the server cooldowns (local, every plugin's file, and network), with their uses and window |
| `viewplayer <player>` | show a player's cooldowns, with their uses and window |
| `set <Plugin#id> <duration> [--network\|-n]` | set a server cooldown - **local** by default, **network** with the flag |
| `setplayer <player> <Plugin#id> <duration> [--network\|-n]` | set a player cooldown - **local** by default, **network** with the flag |
| `reset <Plugin#id>` | clear a server cooldown (uses, window and gap) |
| `resetplayer <player> <Plugin#id>` | clear a player cooldown |
| `reload` | read every plugin's `Cooldowns.yml` again |

```
/eccooldown set MyPlugin#myid 5m              -> server, local
/eccooldown set MyPlugin#myid 5m --network    -> server, network
/eccooldown setplayer Notch MyPlugin#myid 5m -n   -> player, network (short alias)
```

---

## See also

- [PlayerData & PDSections](PlayerData-and-PDSections) - the per-player rows the local player route uses.
- [Accounts](Accounts) - the account-shared rows the network player route uses.
- [Storage Backends](Storage-Backends) - where the network cooldown rows live.
- [Localization](Localization) - the `warnPlayer` message and its placeholders.
- [Logic](Logic) - gates that charge a use, `Window`, and the other owners of a counter.
