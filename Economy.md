# Economy

Money, a plugin's points, a clan vault and experience are all the same thing to the core: a **`Currency`**, in
`br.com.finalcraft.evernifecore.economy`. A plugin finds one by id, names whose wallet it touches with a
`CurrencyOwner` and says who is asking with a `Caller`:

```java
import br.com.finalcraft.evernifecore.economy.Currencies;
import br.com.finalcraft.evernifecore.economy.Currency;
import br.com.finalcraft.evernifecore.economy.CurrencyOwner;
import br.com.finalcraft.evernifecore.economy.EcoResponse;
import br.com.finalcraft.evernifecore.logic.Caller;

Currency money = Currencies.money();                      // always there, registered or not
Caller caller = Caller.of(getPluginData(), "shop/buy");

EcoResponse paid = money.take(CurrencyOwner.player(player.getUniqueId()), new BigDecimal("500"), caller);
if (!paid.warnIfInsufficient(player)) {
    return;                                               // the player already got "not enough <currency>"
}

BigDecimal balance = money.getBalance(CurrencyOwner.player(uuid));
money.give(CurrencyOwner.player(uuid), new BigDecimal("250"), caller);
money.transfer(CurrencyOwner.player(buyer), CurrencyOwner.player(seller), price, caller);
FancyText pretty = money.format(balance);
```

Your plugin never imports Vault. The one-line shortcuts of [`FCEcoUtil`](#fcecoutil---the-one-liner-facade) still
work and go through the same `Currencies.money()`.

## `Currency`

| Member | Contract |
|---|---|
| `getId()` | `owner:name` - `evernifecore:money`, `finaleconomy:gold` |
| `getDisplayName()` / `format(amount)` | how the currency names itself and renders an amount |
| `getSpec()` | the `NumericSpec` (scale, rounding, floor, ceiling) every amount follows |
| `isAvailable()` | false while nothing can move - `money` with no economy plugin behind it |
| `supports(kind)` | whether it keeps wallets for `PLAYER`, `GROUP` or `GLOBAL` (`money`: players only) |
| `getBalance(owner)` | never null; zero for an owner it has no wallet for, and while unavailable |
| `has(owner, amount)` | true for zero or less; a hint - only `take` decides |
| `take` / `give` / `set(owner, amount, caller)` | move money; answer an `EcoResponse` |
| `transfer(from, to, amount, caller)` | take, then give; when the give fails the take is given back |

A `Currency` is also a `MutableVariable<BigDecimal>` of the same id: `{evernifecore:money}` in a definition, or a
`compare` condition, reads the balance of the context's owner (see [Logic](Logic)).

**Thread:** the verbs run on the caller's thread and never block on I/O. A currency that needs a specific thread says
so on its class (the experience currencies need the main thread).

### `CurrencyOwner`

`CurrencyOwner.player(uuid)`, `group(id)`, `global()`. `CurrencyOwner.of(progressOwner)` maps a logic owner (empty for
a region or a world, which have no wallets). In a config it is written `player:<uuid>`, `group:<id>` or `global`
(`CurrencyOwner.parse` / `toString`).

### `EcoResponse`

| Member | What it gives you |
|---|---|
| `isSuccess()` | whether money ended where you asked |
| `getReason()` | `SUCCESS`, `INSUFFICIENT_FUNDS`, `INVALID_AMOUNT`, `PROVIDER_ERROR`, `UNSUPPORTED_OWNER`, `UNAVAILABLE` |
| `getAmount()` | the amount the call asked for |
| `getBalance()` | the balance after the call, or the current one when it failed (never null) |
| `getDetail()` | the text that explains a failure (the provider's error, what to install, which owner kinds work) |
| `getCurrency()` | the `Currency` that answered |
| `warnIfInsufficient(FPlayer)` | sends the localized "not enough" message, formatted by that currency, when funds were short; returns `isSuccess()` |

## The rules every currency keeps

Every implementation extends **`AbstractCurrency`**. Its public verbs are `final` and apply the rules in this order,
before the implementation runs:

| Call | Result |
|---|---|
| negative amount | `INVALID_AMOUNT`; nothing is called |
| an owner kind the currency does not `supports` | `UNSUPPORTED_OWNER`, the detail naming the kinds it has |
| the currency is not `isAvailable()` | `UNAVAILABLE`, the detail saying what to install |
| zero | success, nothing moves |
| `take` without funds | `INSUFFICIENT_FUNDS`; the balance never goes below the floor |
| `set` to the balance the wallet already has | success |
| a refusal by the economy plugin | `PROVIDER_ERROR` carrying its text - never a silent success |

**Nothing throws for a missing economy.** A move answers `UNAVAILABLE`, a read answers zero, `has` answers false.
Gate on availability to degrade on purpose:

```java
if (Currencies.money().isAvailable()) {
    registerShopCommands();
}
```

## Events

Each only when something listens, on `ECEventBus.global()` (and mirrored to the platform bus):

- **`BalanceChangeEvent`** - exactly one per change: `getCurrency()`, `getOwner()`, `getBefore()`, `getAfter()`,
  `getDelta()`, `getCause()` (`GIVE`, `TAKE`, `SET`, `TRANSFER_OUT`, `TRANSFER_IN`, `TRANSFER_REFUND`), `getCaller()`.
  `take`/`give`/`transfer` round the amount to the currency's `NumericSpec` before the wallet moves, so `getBefore()`
  is a balance a reader saw (`take(0.015)` at `100.00`, scale 2: before `100.00`, after `99.98`); an amount that rounds
  to zero moves nothing and posts nothing.
- **`TransferEvent`** - one per `transfer`: `getFrom()`, `getTo()`, `getAmount()`, `getTake()`, `getGive()`,
  `getRefund()` (the give-back when the second leg failed), `isSuccess()`, `getCaller()`.

An [`AuditLog`](Audit-Log) records the ones its own plugin caused.

## `Currencies` - the registry

| Call | What it does |
|---|---|
| `Currencies.money()` | the `money` currency (`evernifecore:money`, alias `vault`), present even before the core registers it |
| `register(owner, currency, aliases...)` | adds a currency **and** a variable of the same id; gone when the owner shuts down |
| `find(idOrAlias)` / `require(idOrAlias)` | look one up; `require` throws a text listing what is registered |
| `getAll()` / `registry()` | every currency / the `TypeRegistry<Currency>` behind it |
| `unregisterAll(owner)` | called for you at the owner's shutdown |

Registered by the core: `evernifecore:money` (alias `vault`). On Bukkit also `evernifecore:exp-levels` (alias
`levels`) and `evernifecore:exp-points` (alias `xp`): an online player's experience, players only, main thread.

## Your own currency

Extend `AbstractCurrency` and write the five storage verbs; the rules and the events come from the base. An
`everylibs` `Balance` gives a wallet whose `tryTake` checks and takes in one step, so two racing takes never spend the
same funds:

```java
public final class GemsCurrency extends AbstractCurrency {

    private final Map<CurrencyOwner, Balance> wallets = new ConcurrentHashMap<>();

    public GemsCurrency() {
        super("myplugin:gems", FancyText.of("Gems"), NumericSpec.POINTS);   // 2 decimals, floor 0
    }

    @Override public boolean supports(CurrencyOwner.Kind kind) { return kind == CurrencyOwner.Kind.PLAYER; }

    @Override public BigDecimal getBalance(CurrencyOwner owner) {
        Balance balance = wallets.get(owner);
        return balance != null ? balance.get() : BigDecimal.ZERO;
    }

    @Override protected EcoResponse withdraw(CurrencyOwner owner, BigDecimal amount) {
        Balance balance = wallet(owner);
        return balance.tryTake(amount)
                ? EcoResponse.success(amount, balance.get())
                : EcoResponse.insufficientFunds(amount, balance.get());
    }

    @Override protected EcoResponse deposit(CurrencyOwner owner, BigDecimal amount) {
        return EcoResponse.success(amount, wallet(owner).give(amount));
    }

    @Override protected EcoResponse overwrite(CurrencyOwner owner, BigDecimal amount) {
        return EcoResponse.success(amount, wallet(owner).set(amount));
    }

    private Balance wallet(CurrencyOwner owner) {
        return wallets.computeIfAbsent(owner, key -> Balance.of(getSpec()));
    }
}

// on enable
Currencies.register(getPluginData(), new GemsCurrency(), "gems");
```

Persisting the wallets is the plugin's job (a `PDSection` with a `Balance` field, a repository of its own).
`isAvailable()` defaults to true; override `describeUnavailable()` / `describeUnsupported(kind)` for the texts.

## `LevelCurve`

Maps experience to a level: `LevelCurve.linear(expPerLevel)`, `quadratic(a, b)` (the total for level `n` is
`a*n^2 + b*n`), `table(totals)`. `levelOf(exp)`, `expFor(level)`, `progressWithin(exp)`; a table has a `getMaxLevel()`.

## Config codecs

Registered by the core, so a plugin config can hold these types directly:

| Type | Written as |
|---|---|
| `Currency` | its id: `money`, `finaleconomy:gold` |
| `CurrencyOwner` | `player:<uuid>`, `group:<id>`, `global` |
| `LevelCurve` | `{ type: linear, per-level: 1000 }`, `{ type: quadratic, a: 2.5, b: 40 }`, `{ type: table, totals: [100, 300, 700] }` |
| `Balance` | the plain number, read back under `NumericSpec.MONEY` (reapply another spec in `postLoad`) |

## `money` and the economy bridge

`money` reads, on every call, the `IEconomyProvider` the platform registered: `VaultIntegration` on Bukkit prefers
**VaultUnlocked** (V2) and falls back to classic **Vault** (V1); Hytale has `HyVaultIntegration` (VaultUnlocked). The
bridge is internal: plugins talk to `Currency`. An economy plugin that does not go through Vault still registers its
own bridge:

```java
EverNifeCore.getProviders().getBaseProvider().register(IEconomyProvider.class, myProvider);
```

`IEconomyProvider` is BigDecimal-only and UUID-keyed; the amount rules live in `AbstractCurrency`, so a bridge only
reaches the economy. `LazyEconomyProvider` resolves the economy on first use. `getHandle()` is the escape hatch to the
underlying economy object, for a feature the contract does not cover - what you do with it is tied to that API.

## `FCEcoUtil` - the one-liner facade

`br.com.finalcraft.evernifecore.util.FCEcoUtil` stays as the shortcut over `Currencies.money()`: `ecoGive`, `ecoTake`,
`ecoSet`, `ecoHasEnough`, `ecoGet` / `ecoGetInBigDecimal`, `ecoFormat`, `isEcoAvailable`, each taking an `IPlayerData`,
a `UUID` or an `FPlayer`, in `double` and `BigDecimal` forms, and answering an `EcoResponse`. Every move (`ecoGive`,
`ecoTake`, `ecoSet`) takes first the `Caller` of the plugin that makes it - the one an [audit log](Audit-Log) and the
`BalanceChangeEvent` name; the reads take none.

```java
Caller buy = Caller.of(getPluginData(), "shop/buy");
if (!FCEcoUtil.ecoTake(buy, player, 500).warnIfInsufficient(player)) {
    return;
}
```

Use `Currency` directly for another currency, a group or global wallet, or a transfer.

## Testing

`evernifecore-common-tests` has the doubles (see [Testing Toolkit](Testing-Toolkit#economy)):
`Economies.currency(id[, kinds])` builds a `TestCurrency` (in-memory wallets, `balance(owner, amount)` seeds one,
`getTakes()` counts the takes that moved funds), `ECoreTestWorld.withCurrency(owner, currency, aliases...)` registers it
for the world, `Economies.inMemory()` / `Economies.absent()` are the `money` bridge doubles.
`EconomyConformance.check(currency)` is read-only; `checkMutating(currency, scratchOwner, caller)` exercises the rules
on a wallet you name - run both against your own currency.

## See also

- [Menus](Menus) - shops that buy and sell for a `Price` in any registered currencies
