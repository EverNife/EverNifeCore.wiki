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
        .join(BoosterJoin.sumBonus().cap(new BigDecimal("3")), BoosterJoin.max()) // declared join + what config.yml may switch to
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
| `.join(default, accepted...)` | how its boosters join (default `sumBonus()`), and the strategies `config.yml` may switch it to |
| `.permission(prefix, factors...)` | `<prefix>.<factor>` boosts it, for exactly the factors listed; a prefix with no factor is refused by `register()` |
| `.register()` | makes it count until its plugin shuts down; the same id twice is refused, naming who registered it |
| `getId()`, `getName()`, `getOwner()`, `getJoin()`, `getPermissionPrefix()`, `getPermissionFactors()` | what was declared (`getJoin()` is the one in use) |
| `resolve(ExecutionContext)` | every active booster of the domain that counts for the context, joined |
| `resolve(UUID)` | the same for a player: online, as their context; offline, only the boosters a `BoosterManager` granted to them or to everyone (a permission counts online only) |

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
block) - a rank bonus is a source; it goes away with the owner. Factors a server should tune are the plugin's
config: it reads them and passes them to `permission(...)`.

## How a domain joins its boosters - `BoosterJoin`

| Join | Multiplier |
|---|---|
| `BoosterJoin.sumBonus()` (default) | `1 + sum of (multiplier - 1)` - x2 and +25% give 2.25 |
| `BoosterJoin.max()` | the largest |
| `BoosterJoin.product()` | the product |
| `.cap(max)` | any of the above, never above `max` |

A server overrides a domain's join in the core's `config.yml`, keyed by the domain id and only within what the domain
accepted (anything else keeps the declared join and warns once). A key of a domain nobody registered is never read:

```yaml
Boosters:
  join:
    duels:win:
      strategy: max
      cap: 3
```

## `BoosterResult`

What `resolve` answers: `getDomain()`, `getMultiplier` (`1` when nothing counts), `getParcels()` (the boosters that
counted), `getJoin()`, `explain()` (`duels:win x2.5 (sum-bonus cap 3)` and one line per parcel - the lines
`/ecore logic trace` shows), and:

| Call | Result |
|---|---|
| `apply(BigDecimal amount)` | `amount x multiplier` |
| `applyToCount(int base, CountRounding)` | a whole count: `FLOOR` drops the fraction, `ROUND` rounds half up, `CHANCE` adds one more with the fraction as its chance (an overload takes the random source, `DoubleSupplier`); a negative base is refused |

## Who applies a booster

The core multiplies nothing on its own: the stock `money` effect and cost pay what they say, and a shop sale is boosted
only by the domains its offer names (`Offer.Builder.boostedBy(domain...)`, see [Menus](Menus)). The plugin that pays a
gain resolves its domain there.

## `BoosterManager`

One per plugin; any thread.

| Call | What it does |
|---|---|
| `BoosterManager.of(owner, storage)` | the plugin's manager, kept in its storage (collection `ec_boosters`, key the booster id) |
| `BoosterManager.of(owner)` | the same, in memory only |
| `ofIfPresent(owner)` / `closeOwnedBy(owner)` | look it up / close it (done for you when the owner leaves, by its shutdown hook or by `removePluginData`) |
| `grant(booster)` | completes when the storage has it; posts a `BoosterGrantedEvent`; recorded in the owner's [audit log](Audit-Log) as `BOOSTER_GRANTED` (subject: the domain id) |
| `revoke(id)` | completes with whether it existed |
| `getActive(owner)` / `getAll()` | what counts now for an owner / everything kept |

A booster past its end stops counting at once; a sweep drops it from the storage once a minute.

## Testing

`LogicWorld.boosters()` is a `BoosterManager` of the fake plugin, in memory, closed with the world; the core's
engine and the stock sources are registered for it. Register a domain on `world.getOwner()` in the test; it leaves
when the world closes. Permissions come from `TestFPlayerSender.grant("duels.booster.win.2")`. See
[Testing Toolkit](Testing-Toolkit).
