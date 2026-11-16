# PlayerData & PDSections

Per-player data in EverNifeCore is split into a small **base** entity (`PlayerData`) plus any number of
**pluggable sections** (`PDSection`) that plugins register. Each section is an independent entity,
persisted on the backend the admin picked in `storage.yml`, keyed by the player's platform UUID.

The storage engine underneath is **[EveryDatabase](https://github.com/EverNife/EveryDatabase/wiki)** -
this page is the EverNifeCore-side layer over it. Where the admin chooses *where* the rows live is on
[Storage Backends](Storage-Backends); account-shared data is on [Accounts](Accounts).

---

## A PDSection is a plain Jackson POJO

A `PDSection` is a plain object that Jackson (de)serialises by
**field access**. The contract for a subclass:

1. Declare a **no-arg constructor** (Jackson decodes through it).
2. Persisted fields are picked up **directly by Jackson** - getters are never serialised.
3. Runtime-only fields are marked `@JsonIgnore`.
4. Persistence is **automatic on the flush tick** (about every 30 s, jittered) once you call
   `markDirty()`.

```java
import br.com.finalcraft.evernifecore.playerdata.PDSection;

public class JobsSection extends PDSection {
    public int level;              // persisted (Jackson reads the field)
    public String job = "none";    // persisted; a field default is the "new player" value

    public void levelUp() {
        level++;
        markDirty();               // the ONLY way to schedule a save
    }
}
```

`markDirty()` is the whole persistence API: mutate the fields, mark the section dirty, and the flush
pipeline writes it out. A section that is never dirtied is never written.

A `BigDecimal` field reads back from storage with the scale it was written with (EveryDatabase 1.5.0 on),
not as a `double` - so `10.50` comes back `10.50`, and `equals` on a round-tripped value holds.

> 📌 **Hard size rule** - large data does **not** belong in a PDSection. A section is meant to hold the
> *id* of a robust entity (a guild, an inventory blob, an analytics row) that lives in its own
> collection. A section that never releases its cells (`RESIDENT`/`PRELOADED`) and grows past 100,000
> cached cells logs a DEBUG warning (it never cuts).

---

## Registering a section

Register the section's configuration once, at plugin enable, through `PlayerController`. The
**section id** is required: it is the stable storage identity, so you can rename the class whenever
you like without moving a single row.

```java
import br.com.finalcraft.evernifecore.playerdata.PlayerController;

// ecPluginData is your plugin's metadata handle (IECPlugin#getPluginData()).
// you can get by passing your JavaPlugin (Bukkit or Hytale) like this

ECPluginData ecPluginData = ECPluginManager.getOrCreateECorePluginData(yourPluginInstance);
PlayerController.registerPDSectionCfg(ecPluginData, JobsSection.class, "jobs");
// on the database the collection will be 'pd_yourplugin_jobs'
```

That id must match `[a-zA-Z0-9_]{1,32}` (it is lowercased for you) and be unique within your plugin;
anything else is rejected at registration rather than quietly sanitised. Together with your plugin
name it produces the collection (`pd_myplugin_jobs`), the `pdsections.myplugin.jobs` entry in
`storage.yml` and the id admin commands take (`/ecstorage transfer section myplugin:jobs <backend>`).

For anything beyond the defaults, build a `PDSectionConfiguration`:

```java
import br.com.finalcraft.evernifecore.playerdata.PDSectionConfiguration;
import br.com.finalcraft.evernifecore.playerdata.storage.SectionLifecycle;

PlayerController.registerPDSectionCfg(
    PDSectionConfiguration.builder(ecPluginData, JobsSection.class, "jobs")
        .lifecycle(SectionLifecycle.ONLINE)    // when cells enter/leave memory (see below)
        .defaultBackend("playerdata")          // advises; the admin decides in storage.yml
        .description("Job level and progress") // documents the generated storage.yml entry
        .build());
```

The developer **advises** (default backend, lifecycle, suggested backends); the admin **decides**
through `storage.yml`. The one hard constraint the developer can impose is
`allowedBackendTypes(BackendType...)` - e.g. an ephemeral section that must only ever live on an
in-memory backend, never a database.

### Registering again reloads the section

Plugins usually register from their own config initialisation, which also runs on their reload. A
second registration of an already-bound class is therefore treated as a **reload**: the section's
dirty cells are flushed, its cache is dropped, and the binding is rebuilt from the fresh
configuration (so a changed backend or lifecycle actually takes effect). The previous session's
in-memory state never survives - a derived value your reload re-applies cannot be counted twice.

If a section's in-memory state is genuinely derived and must not be written back on a reload,
declare `.discardDirtyOnReload()`; the default flushes first, because the flush window is about 30
seconds and dropping it would cost every online player whatever they earned since the last tick.

A plugin's sections are unregistered as it leaves the registry (`ECPluginManager.removePluginData`, the last step
of `runECPluginShutdown`): the registry stops holding the plugin's classes and its collection claim is released.
The sections answer through the plugin's whole teardown; the plugin makes no call.

---

## Reading a section

Resolution is **100% async** - every accessor returns a `CompletableFuture`. On the hot path (an online
player, section already cached) the future is already completed, so `.join()` is a cache hit.

```java
// The canonical read: resolve (or transient-default-seed) this player's section.
PlayerData player = PlayerController.getLoaded(uuid);
player.getPDSection(JobsSection.class).thenAccept(jobs -> {
    jobs.levelUp();
});

// Static shortcut that lazy-loads the player itself when needed:
PlayerController.getPDSection(uuid, JobsSection.class);   // CompletableFuture<JobsSection>
```

### The transient default

`getPDSection(...)` never completes with `null` for a known player: when the backend has nothing yet it
seeds a **transient default** - a fresh instance living **only in the cache**, with **no write**. It is
persisted only once you `markDirty()` it. This is what lets "new player" defaults (field initialisers)
work without an I/O round-trip.

```mermaid
flowchart TD
    GET["getPDSection(cls)"] --> CACHED{"cell already cached?"}
    CACHED -->|"yes"| HIT["already-completed future - no I/O"]
    CACHED -->|"no"| READ["read the row from the backend"]
    READ --> EXISTS{"stored row?"}
    EXISTS -->|"yes"| BIND["bind it into the cache"]
    EXISTS -->|"no"| SEED["transient default:<br/>fresh instance, cache only, NO write"]
    HIT --> USE["your code mutates it"]
    BIND --> USE
    SEED --> USE
    USE --> DIRTY{"markDirty called?"}
    DIRTY -->|"no"| NEVER["never written"]
    DIRTY -->|"yes"| FLUSH["flush tick - about 30s, jittered"]
    FLUSH --> ROW[("row on the backend")]
```

Because a transient default is cache-only and unsaved, the presence primitives treat it as **absent**:

| Accessor | Returns | Seeds a default? | Notes |
|---|---|:---:|---|
| `getPDSection(cls)` | `CompletableFuture<T>` | ✅ | the canonical read; per-online-player |
| `getPDSectionIfPresent(cls)` | `CompletableFuture<Optional<T>>` | ❌ | bulk-safe "does it exist?" read |
| `hasPDSection(cls)` | `CompletableFuture<Boolean>` | ❌ | a cache-only transient default counts as absent |
| `getPDSectionIfLoaded(cls)` | `T` or `null` | ❌ | sync, cache-only, never touches storage |
| `hasPDSectionIfLoaded(cls)` | `boolean` | ❌ | sync peek: `false` means "not loaded", not "absent" |

> ⚠️ **Do not loop `getPDSection` over the whole player base** for an aggregate - it seeds a default per
> key. Use `getPDSectionIfPresent(...)` for a bulk-safe presence read, or the indexed
> `PlayerController.querySections(...)` for a real aggregate.

To force a flush of a single section without waiting for the tick: `section.forceSave()` (that row
only - the one name on `PDSection` and `AccountSection`; a lost optimistic race fails the future with
`OptimisticConflictException` after the winner was adopted) or `section.forceSavePlayerData()` (the
whole player).

### Hooks for a network

Every `PDSection` and `AccountSection` (both extend `StoredSection`) can override two hooks and read
two versions - what a plugin running on several servers builds on:

```java
public class WalletSection extends PDSection {

    @Override
    protected void onFlushed() {
        //this row was just written to the backend
    }

    @Override
    protected void onRemoteChange(ChangeEvent event) {
        //another server wrote (SAVE) or deleted (DELETE) this row; this instance is about to go stale
    }
}
```

| Member | What it answers |
|---|---|
| `onFlushed()` | Runs after a successful write of this row, on the flush completion thread (never the main thread), after the dirty flag was cleared. Not called for a row that lost an optimistic race; the later write that lands calls it. |
| `onRemoteChange(ChangeEvent)` | Another server changed this row, told by the multi-server cache-sync while this instance is still the cached one, right before the cell is marked stale (`SAVE`) or evicted (`DELETE`). `event.version()` is the version after the remote write. Never for this server's own writes. |
| `getLockVersion()` | The optimistic-lock version this instance last adopted; `null` when never persisted. |
| `readStoredVersion()` | `CompletableFuture<Long>`: the version the backend holds now - one key+version read, never the body; `null` for a missing row. |

`onRemoteChange` **only fires with cache-sync on**: a file or H2 backend, or a SQL backend without a
`redis:` block, has none, and there the flush conflict is the only signal. Both hooks run on a
storage thread and hold up what comes after them: keep them cheap; a throw is logged and swallowed.
Tests drive them with `PlayerDataWorld.remoteChange(section, key, op, version)` and
`PlayerDataWorld.flushAll()` ([[Testing Toolkit]]).

Which of those signals this server actually gets is a question of the backend, and
`PlayerController.getRemoteSignal(WalletSection.class)` answers it: `RemoteSignal.LIVE` (a cache-sync
covers the collection, so `onRemoteChange` fires), `CONFLICT_ONLY` (a shared network backend without
cache-sync: only the next flush conflict tells) or `NONE` (file, H2, memory - no other server writes
there). A plugin decides from it how careful a debit has to be.

---

## Cache lifecycle

A section declares **one** `SectionLifecycle`, which answers the only two questions there are: when
a cell enters memory, and when it leaves.

| Lifecycle | Enters | Leaves | Use for |
|---|---|---|---|
| `ONLINE` **(default)** | the player's login (the async pre-login is held until it completes) | an idle grace after the owner goes offline | the normal case: anything the player's session actually uses |
| `LAZY` | the first effective access | an idle grace after the owner goes offline | cold data most players never touch, or that only an admin command reads |
| `RESIDENT` | the player's login | never | a small section constantly read for players who are offline |
| `PRELOADED` | the whole collection, at bind time | never | an aggregate that scans everything anyway |

**The `ONLINE` default is a guarantee, and that is the point.** The login pipeline runs inside the
platform's async pre-login event and holds the connection until every `ONLINE` section has been
resolved. So by the time the player is in the world, the cell is already in memory and every later
`getPDSection` completes from cache - your code never has to plan around a section arriving late.
The bound on that wait is `playerdata.login-timeout-seconds` (15s): if storage does not answer in
time the login is **denied**, never served with data missing.

```mermaid
sequenceDiagram
    participant P as Player
    participant L as Async pre-login
    participant S as Storage
    P->>L: connect
    L->>S: PlayerData + every ONLINE section
    Note over L,S: LAZY sections are not on this path
    alt answered within login-timeout-seconds
        S-->>L: rows
        L-->>P: join allowed - every ONLINE cell is already in memory
    else timeout
        L-->>P: login DENIED
    end
    Note over L: slower than slow-login-report-seconds?<br/>console gets a per-section breakdown
    P->>L: quit
    L->>S: flush the dirty cells
    Note over L,S: the cell is released after the idle grace<br/>RESIDENT and PRELOADED never leave
```

**Every login loads them, a rejoin included.** The login sections are loaded on every login, also when
the player's `PlayerData` is still in memory - a rejoin after the idle grace released the sections, or the
first login after a boot with `load-mode: ALL` put every `PlayerData` in the cache. A lookup does not:
`PlayerController.getPlayerData(...)` and `getOrCreate(...)` resolve the `PlayerData` and load no section
at all, so an admin command reading an offline player never drags that player's `ONLINE` sections in.
`reloadPlayerData(uuid)` is the explicit reload: it drops the in-memory state and loads the login sections
again.

The price is one read per section at every login. `LAZY` is how you opt out for cold data; it runs
exactly the same resolution, just later. The admin can override your choice per section with
`pdsections.<plugin>.<id>.lifecycle` - what a server can afford on the login path is their call, not
yours.

When a login crosses `playerdata.slow-login-report-seconds` (3s), the console gets a breakdown of it:
each section's load time, which plugin declared it, its author, and the backend it sits on. That is
what tells an admin whether a slow login is EverNifeCore, one specific plugin, or one specific
database - and it prints on a timeout too, where the sections still loading are the evidence.

Two optional knobs go with it: `idleGrace(Duration)` and `maxCached(int)` (a hard LRU ceiling; a dirty
cell is never dropped by it). The idle grace resolves as **admin per-section
(`pdsections.<plugin>.<id>.idle-grace-seconds`) > your `idleGrace(...)` > admin default
(`playerdata.default-idle-grace-seconds`) > one hour** - so leave it unset unless this section has a
reason to differ, and the admin still gets the last word either way. An admin `cache:` override in `storage.yml` sets **freshness only** - the lifecycle stays yours.
`cache.policy: NOCACHE` is refused for a PDSection: the cached cell *is* the instance the flush
pipeline persists, so bypassing the cache would lose every write.

> ⚠️ **Do not hold a section reference across ticks.** Once a cell is released the instance you kept
> is no longer the cached one, and a `markDirty()` on it is invisible to the flush. Re-resolve the
> section where you need it - for an online player that is a completed future.
>
> This no longer fails quietly: `markDirty()` on an instance the cache has released logs a
> `LOST WRITE` naming the section, the key and the likely cause (idle release, cache TTL, the
> `maxCached` ceiling, a plugin re-registration or `clearPDSections`). It is reported, never thrown -
> breaking a plugin mid-tick would be worse than the write it is warning you about.

### Freeing memory on purpose

A bulk read (an admin sweep, a one-off report) leaves cells behind for players who are not online.
They are released by themselves after the idle grace, but you can force it:

```java
PlayerController.releasePDSection(JobsSection.class);   // CompletableFuture<Integer> cells released
```

It flushes the dirty cells and evicts only the ones whose owner is offline - an online player's cell
has to stay canonical. For an actual aggregate prefer `PlayerController.querySections(...)`, an indexed
backend query that never populates the cache to begin with.

### A queried row is detached

`querySections` decodes its rows straight from the backend and never loads their players - that is the
whole reason it can aggregate without filling the cache. Such a row carries no `PlayerData`, so what
it can answer follows from what is stored **on the section itself**:

| Member | On a detached row |
|---|---|
| `getUniqueId()`, `getStorageKey()` | the player's UUID - a persisted field of the section |
| `getName()`, `getPlayer()` | `null` |
| `isPlayerOnline()` | `false` |
| `getFirstSeen()`, `getLastSeen()`, `getLastSaved()`, `forceSavePlayerData()`, the `getPDSection*` family | `IllegalStateException` naming what is missing |

The name is deliberately not among them. It is not identity: it lives on the `PlayerData`, it is
mutable, and a rename never touches the section. **Key an aggregate by `getUniqueId()`** - comparing
players by name also breaks on a rename, on a name collision after an OnlineMode flip (the boot log
warns about those) and across linked accounts. Resolve names only to display them:

```java
String name = UUIDsController.getNameFromUUID(section.getUniqueId());
```

That index holds every player under the default `playerdata.load-mode: ALL`. Under `RECENT` it holds
those seen within `playerdata.recent-days` plus whoever logged in during this run, and it is never
pruned when a player's data is deleted - so a deleted player still answers a name until the next boot.

### Querying the whole player base

`PlayerController.getAllLoaded()` answers what is in memory, and that is every player only under
`load-mode: ALL`. `PlayerController.getLoadMode()` tells which one this server runs
(`PlayerDataAdminConfig.LoadMode.ALL` or `RECENT`). To reach every stored player regardless, query
the base itself:

```java
import br.com.finalcraft.everydatabase.query.Query;

// every player not seen since the cutoff, loaded or not
List<PlayerData> idle = PlayerController.queryPlayers(Query.range("lastSeen", null, cutoff)).join();
```

`queryPlayers(Query)` returns a `CompletableFuture<List<PlayerData>>` and runs on the **stored** rows,
so it filters on indexed fields (`lastSeen`, `name`, ...) and judges a loaded player by what was last
flushed for him. A match that is loaded comes back as the live instance; one that is not comes back as
a detached copy read for this call - never cached, so changing it persists nothing. Resolve it with
`PlayerController.getPlayerData(uuid)` to edit him. The future fails with `IllegalStateException`
before the controller is bootstrapped, or with the backend's error for a field it does not index;
`getLoadMode()` throws `IllegalStateException` before bootstrap.

To aggregate ONE section over every stored player - a ranking - without loading anybody:

```java
CompletableFuture<List<WalletSection>> richest = PlayerController.querySections(WalletSection.class, Query.all(),
        QueryOptions.builder().descending("balanceIndex").limit(100).build());
```

`querySections` (and `queryAccountSections` for an `AccountSection`) is static, waits for the
controller to be ready, and fails with the backend's `IllegalArgumentException` when a field of the
query or of `orderBy` is not `@Indexed`. Its rows are detached (above). It is the usual source of a
[[Ranking]] list.

The section key is not an indexed field, so a known set of players (a clan's members) is not a query:
`PlayerController.findSections(WalletSection.class, uuids)` reads their rows in ONE backend call by key,
without filling the cache and without `@Indexed`. A player with no stored row is simply absent, and the
rows come back detached, as from `querySections`.

A section declared `.lifecycle(SectionLifecycle.PRELOADED)` holds its whole collection in memory by
contract, so it has a synchronous answer too: `PlayerController.getAllSections(WalletSection.class)` -
every stored row, from memory, any thread, transient defaults left out. Any other lifecycle refuses it
with an `IllegalStateException` that names `PRELOADED` and `querySections` as the ways out.

---

## Account keying is always on, and costs you nothing

Every UUID resolves through the account layer, on every boot - there is no switch for it. That is not a
behaviour change to plan around: a UUID that was never linked resolves to a **singleton account whose
`accountId == uuid`**, so an account-scoped key is byte-for-byte the key plain UUID keying would have
produced. Until an admin runs `/ecaccount link`, `ec_accounts` stays empty and nothing about your
sections changes.

A `PDSection` is keyed by the player's UUID either way - the account key only applies to an
`AccountSection`. See [Accounts](Accounts).

`PlayerData.accountId` is indexed, so the identities of one account are a query rather than a scan:

```java
List<PlayerData> members = PlayerController.getAccountMembers(accountId).join();
```

An `AccountSection` cannot answer this itself - it holds one row for the account and knows nothing
about the players sharing it. A member already in the cache comes back as that live instance, so you
never end up holding a second copy of one player; the rest are read-only snapshots and are not cached.

---

## Conflict resolution: ADOPT_WINNER

When two writers race the same row, EveryDatabase's optimistic lock lets one win. EverNifeCore resolves
the conflict with a single, visible policy: **ADOPT_WINNER** (first-wins). The stored winning state is
re-adopted **into your live instance** - plugins keep their references; the losing local changes are
discarded rather than silently merged. If you still want your change, re-apply it and `markDirty()`
again. (Account sections converge differently - they *merge*, and are told why; see [Accounts](Accounts).)

The write-back and conflict model is EveryDatabase's -
[Write-Back & Conflict Resolution](https://github.com/EverNife/EveryDatabase/wiki/Write-Back-and-Conflict-Resolution)
has the full picture.

---

## Deleting a player (cascade)

```java
PlayerController.deletePlayerData(uuid);   // CompletableFuture<Void>
```

Deletes the base `PlayerData` **and every registered section row** for that player (cascade), evicting
each cell from its cache. Rules that matter:

- **Offline only** - deleting an online player throws (their live references would resurrect the rows).
- **The base row is deleted last** - a failed section delete fails the whole operation before the base
  is gone, so the base always survives as the anchor a retry (or the reaper) keys off.
- **Account sections cascade by identity.** For a **singleton** account (not yet linked) the
  account-wide rows are keyed by the uuid and are deleted with it. For a **linked** member the shared
  canonical row (keyed by the account's canonical `accountId`) is **kept** - it belongs to the other
  identities too - and you do **not** need to unlink first: the delete also drops that member's own
  **former-key** row (the one under its *own* uuid, written as a singleton *before* the link and never
  absorbed because the member never logged in again), so it cannot leak. The reaper never sweeps account
  sections, which is exactly why this former-key row has to be dropped here rather than later.

An optional, opt-in **orphan reaper** (`playerdata.orphan-reaper.enabled` in `storage.yml`, off by
default, default interval 360 min) periodically sweeps PDSection rows whose base no longer exists - the
leftovers of an out-of-band base delete. Account sections are never swept (their rows belong to an
account, not one base).

---

## Schema versioning

Every stored section carries an on-disk `schemaVersion`. When you change a section's shape, register a
migration chain so old rows upcast lazily on read:

```java
PDSectionConfiguration.builder(ecPluginData, JobsSection.class)
    // upgrade a payload written at v1 into v2 (a file-less, type-aware ConfigSection)
    .migration(1, section -> section.setValue("job", section.getString("profession", "none")))
    .build();
```

Steps form a contiguous chain from the initial version; adding one bumps the section's current version.
A step runs on the raw payload before binding (no legacy fields on your POJO). This wraps EveryDatabase's
EntitySchema layer - the concepts and the eager-sweep option are documented on
[Payload Schema Evolution](https://github.com/EverNife/EveryDatabase/wiki/Payload-Schema-Evolution) and
[Schema Migrations](https://github.com/EverNife/EveryDatabase/wiki/Schema-Migrations).

---

## See also

- [Accounts](Accounts) - account-wide sections shared across linked identities.
- [Storage Backends](Storage-Backends) - where `storage.yml` sends PlayerData and each section.
- [Cooldowns](Cooldowns) - built on per-player and account sections.
- [Configuration](Configuration) - the YAML config layer and its shared type authority (a different concern).
- [Legacy Data Migration](Legacy-Data-Migration) - importing pre-3.0 `PlayerData/*.yml` files.
