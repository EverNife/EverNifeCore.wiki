# Boosters

A booster makes a gain bigger for a while: a bought x2 on a duel win, an event's +50% on a job's pay, a VIP
permission, a region with a bonus. The core keeps the **engine** (package `br.com.finalcraft.evernifecore.booster`):
the domains plugins declare, where boosters come from, how the boosters of one domain join into one multiplier, the
explanation and the audit. It keeps no booster of its own and multiplies nothing by itself - a plugin's boosters live
in its own storage, and the plugin applies the multiplier where it pays.

## `BoosterDomain` - one gain of one plugin

A booster always boosts a **domain**: one gain of one plugin, declared in code by that plugin. Its id is
`<plugin>:<name>`, lowercase (`duels:win`). There is no booster that crosses plugins: a server-wide "x2 on every
money" is not a thing the core knows; a third plugin that wants it integrates each plugin's domains.

```java
// once, at the plugin's start - keep it in a static field
public static BoosterDomain WIN;

WIN = BoosterDomain.of(getPluginData(), "win")
        .join(BoosterJoin.sumBonus().cap(new BigDecimal("3")))                   // how its boosters join
        .permission("duels.booster.win", 1.5, 2, 3)                              // duels.booster.win.2 doubles it
        .register();

// a bought booster: x2 on WIN for one player, for an hour, kept in the plugin's storage
BoosterManager boosters = BoosterManager.of(getPluginData(), storage);
boosters.grant(Booster.on(WIN)
        .factor(2)
        .forOwner(ProgressOwner.player(player.getUniqueId()))
        .lasting(Duration.ofHours(1))
        .build());

// where the plugin pays the gain
BoosterResult boost = WIN.resolve(ctx);          // or WIN.resolve(playerUuid)
BigDecimal pay = boost.apply(base);              // money, points
int planks = boost.applyToCount(4, CountRounding.CHANCE); // items, kills
```

| `BoosterDomain` call | What it does |
|---|---|
| `BoosterDomain.of(plugin, name)` | the builder; `name` is `[a-z0-9_-]{1,64}` once lowercased |
| `.join(BoosterJoin)` | how its boosters join (default `sumBonus()`) |
| `.permission(prefix, factors...)` | `<prefix>.<factor>` boosts it, for exactly the factors listed; a prefix with no factor is refused by `register()` |
| `.permission(prefix, BoosterSettings)` | the factors the plugin's `boosters` block lists for this domain (`boosters.domains.<name>.permission-factors`); no entry or an empty list leaves no permission booster |
| `.register()` | makes it count until its plugin shuts down; the same id twice is refused, naming who registered it |
| `getId()`, `getName()`, `getOwner()`, `getJoin()`, `getPermissionPrefix()`, `getPermissionFactors()` | what was declared |
| `resolve(ExecutionContext)` | every active booster of the domain that counts for the context, joined |
| `resolve(UUID)` | the same for a player: online, as their context; offline, the boosters a `BoosterManager` granted to them or to everyone, and their permission booster when the platform holds their permissions in memory (see [Offline players](#offline-players)); never blocks |

`Boosters.findDomain("duels:win")` finds a registered domain, `Boosters.getDomains(plugin)` lists a plugin's. A
domain leaves with its plugin (`Boosters.unregisterAll`, run by the plugin's shutdown).

## `Booster`

Immutable; any thread. Built with `Booster.on(domain)`:

| Builder call | Meaning |
|---|---|
| `factor(2)` | multiplies the gain - x2 |
| `bonus(0.25)` | adds to the multiplier - +25% (exactly one of `factor` / `bonus`) |
| `forOwner(ProgressOwner)` | whose gain: a player, a group, a region, `global` (the default) |
| `lasting(Duration)` / `until(Instant)` | when it ends; neither means until revoked |
| `during(Season)` | counts only while the season is open |
| `from(Caller)` | who granted it (set by the manager) |

`getDomainId()`, `getMultiplier` (the factor, or `1 + bonus`), `isActiveAt(now)` / `isOverAt(now)`. In a config it is
written `{on: duels:win, factor: 1.5, owner: global, lasting: 1h}` (codec registered by the core); `on` must be
`<plugin>:<domain>`, and a domain not declared yet is fine there.

## Where boosters come from - `BoosterSource`

`domain.resolve(ctx)` asks every registered source for the boosters of the domain that count for the context:

| Source | Boosters |
|---|---|
| `BoosterManager` of each plugin (`<plugin>:manager`) | the ones it granted, for the context's owner |
| `PermissionBoosterSource` (core) | for a domain declared with `permission(prefix, factors...)`: `<prefix>.<factor>` held by the player - `duels.booster.win.2` or `.2.0`; only the factors the domain listed are tried (a platform cannot list a player's permissions), the largest held counts. A node counts only when it is set on the player (`FCommandSender.isPermissionSet`) and granted: a Bukkit op without the node gets no booster, and a node negated outright gets none. A Hytale operator still gets it - `hytale:Admin` grants `*`, a set node |
| `RegionBoosterSource` (core) | the region flag `boosters` where the player stands, each entry boosting the domain its `on` names (see [Regions](Regions)) |

A plugin adds its own with `Boosters.addSource(owner, source)` (`getId()`, `boostersFor(ctx, domain)`; it must not
block; `getUnreadReason(ctx, domain)` says what it could not read, for `explain()`). A source that throws is skipped
with a warning, except for an `UnsupportedOperationException` (a platform refusing the call, such as an untaught strict
test double), which reaches the caller of `resolve` - a rank bonus is a source; it goes away with the owner. Factors a server should tune are the plugin's
config: its `BoosterSettings` section (see [Configuration](Configuration)), passed to `permission(prefix, settings)`.

## Offline players

A permission booster of a player who is not online is read from `IPlatform.getOfflinePermissions()`
(`IOfflinePermissions`), only from what the permission store holds in memory - never a blocking load:

| Platform | Offline permissions |
|---|---|
| Bukkit with LuckPerms | LuckPerms' users in memory (online, or loaded a moment ago); `load` runs on LuckPerms' threads |
| Bukkit without LuckPerms | none (`isSupported()` false): an offline player gets no permission booster |
| Hytale | the permissions module answers by uuid from its grants, online or not: always loaded |

`Boosters.loadPermissions(domains, players)` loads the offline players who are not in memory, off the calling thread,
and completes when `resolve` can read them (at once when no domain is permission-boosted or nothing is missing). A
reward payment does it by itself: a step boosted by `boostedBy` loads its offline candidates first and, when one had to
be loaded, settles back on the main thread (`ECScheduler.onMainThread`); with nothing to load it settles at once. `preview` loads nothing. When a player's permissions were not read,
`BoosterResult.getUnread()` says why and `explain()` adds a line
`! not read: evernifecore:permission: the permissions of the offline player <uuid> were not loaded - ...`.

## How a domain joins its boosters - `BoosterJoin`

| Join | Multiplier |
|---|---|
| `BoosterJoin.sumBonus()` (default) | `1 + sum of (multiplier - 1)` - x2 and +25% give 2.25 |
| `BoosterJoin.max()` | the largest |
| `BoosterJoin.product()` | the product |
| `.cap(max)` | any of the above, never above `max` |

The core keeps no booster key in its `config.yml`: the join (and the permission factors) are what the plugin declared
on the domain. A plugin that lets a server tune them reads its own config and passes them - `BoosterJoin.parse("max")`
reads `sum-bonus`, `max` or `product`, and `.cap(...)` adds the ceiling.

## `BoosterResult`

What `resolve` answers: `getDomain()`, `getMultiplier` (`1` when nothing counts), `getParcels()` (the boosters that
counted), `getJoin()`, `getUnread()` (what a source could not read), `explain()` (`duels:win x2.5 (sum-bonus cap 3)`,
one line per parcel - the lines `/ecore logic trace` shows - and one `! not read:` line per unread source), and:

| Call | Result |
|---|---|
| `apply(BigDecimal amount)` | `amount x multiplier` |
| `applyToCount(int base, CountRounding)` | a whole count: `FLOOR` drops the fraction, `ROUND` rounds half up, `CHANCE` adds one more with the fraction as its chance (an overload takes the random source, `DoubleSupplier`); a negative base is refused |

## Who applies a booster

The core multiplies nothing on its own: the stock `money` effect and cost pay what they say, and a shop sale is boosted
only by the domains its offer names (`Offer.Builder.boostedBy(domain...)`, see [Menus](Menus)). A reward is boosted only
by the domains its payment names (`RewardContext.Builder.boostedBy(domain...)`, see
[Rewards](Rewards#boosted-payments-boostedby)): the multiplier is frozen on the receipt and `money` pays `{amount}`. The
plugin that pays any other gain resolves its domain there.

The mold of a duel plugin, end to end:

```java
// onEnable
BoosterManager boosters = BoosterManager.of(getPluginData(), storage);
WIN = BoosterDomain.of(getPluginData(), "win").join(BoosterJoin.sumBonus().cap(new BigDecimal(3)))
        .permission("duels.booster.win", 2).register();

// a duel won
RewardContext ctx = RewardContext.builder(Caller.of(getPluginData(), "duel"), ProgressOwner.global())
        .scene(scene).boostedBy(WIN).build();
rewards.getTable(round).pay(ctx);
```

Ana with `duels.booster.win.2` and a granted `+50%`: multiplier 2.5 (sum-bonus, cap 3), `{base-amount}` 500,
`{amount}` 1250 - in her wallet, her message, the receipt and, were she offline, the pending delivery.

## `BoosterManager`

One per plugin; any thread.

| Call | What it does |
|---|---|
| `BoosterManager.of(owner, storage)` | the plugin's manager, kept in its storage (collection `ec_boosters`, key the booster id) |
| `BoosterManager.of(owner)` | the same, in memory only - no plugin needs to call it: a `BoosterCommandNode` opens it on each verb and a domain needs nothing opened |
| `ofIfPresent(owner)` / `closeOwnedBy(owner)` | look it up / close it (done for you when the owner leaves, by its shutdown hook or by `removePluginData`) |
| `grant(booster)` | completes when the storage has it; posts a `BoosterGrantedEvent`; recorded in the owner's [audit log](Audit-Log) as `BOOSTER_GRANTED` (subject: the domain id) |
| `revoke(id)` | completes with whether it existed |
| `getActive(owner)` / `getAll()` | what counts now for an owner / everything kept |

A booster past its end stops counting at once; a sweep drops it from the storage once a minute.

## `BoosterCommandNode` - the verbs a plugin mounts

The core mounts no booster command; a plugin hangs the node on its own tree, and it sees only that plugin's domains
and `BoosterManager` (`BoosterManager.of(plugin)`):

```java
@FinalCMD(aliases = {"duels"})
public class DuelsCommand {
    @FinalCMD.Node(subcmd = {"boosters"}, permission = "duels.boosters")
    private final BoosterCommandNode boosters = new BoosterCommandNode(ecPluginData, "duels.boosters");
}
```

| Verb | What it does |
|---|---|
| `give <player> <domain> <factor> <duration>` | grants through the manager (audited as `BOOSTER_GRANTED`, origin `boosters give by <sender>`): `2`/`x2` multiplies, `+0.5`/`+50%` is a bonus; `<duration>` as `1h`, `2h30m`, `1d` |
| `list [player]` | the active boosters of the manager, of everyone or of one player, with their ids |
| `revoke <id>` | takes one away by the id `list` shows |
| `explain <player> <domain>` | the multiplier, each parcel and what was not read; an offline player's permissions are loaded first |

`<player>` is a `PlayerData` argument: any player the server has seen, by name or UUID, and tab completes them offline
too. `<domain>` is `win` or `duels:win`, and tab offers both spellings of this plugin's domains only; a domain of
another plugin is refused with the list of this plugin's. Every argument describes itself on the help line (en_US,
pt_BR). With a `permissionBase`, each verb also needs
`<base>.<verb>` (`NodeVerbAccess`). `give` grants any factor: only the permission source is limited to the factors
the domain declared.

## Testing

`LogicWorld.boosters()` is a `BoosterManager` of the fake plugin, in memory, closed with the world; the core's
engine and the stock sources are registered for it. Register a domain on `world.getOwner()` in the test; it leaves
when the world closes. Permissions come from `TestFPlayerSender.grant("duels.booster.win.2")`; an offline player's
from `Platforms.offlinePermissions()` (or `platform.useTestOfflinePermissions()` on a command harness):
`TestOfflinePermissions.grant(uuid, nodes...)` stores them, `preload(uuid)` puts the player in memory, and `load`
completes on another thread 50 ms later, like LuckPerms. The lenient platform answers `IOfflinePermissions.NONE`. See
[Testing Toolkit](Testing-Toolkit).
