# Accounts

The **account layer** links platform identities that belong to the same human - Minecraft ⇄ Hytale ⇄
external providers (Discord, a website) - into **one account**, and lets a plugin store data that is
**shared** by every linked identity.

It is the counterpart to [PlayerData & PDSections](PlayerData-and-PDSections): a `PDSection` belongs to
one player (keyed by platform UUID); an **`AccountSection`** belongs to the account (keyed by a canonical
`accountId`).

---

## The canonical accountId

Every platform UUID resolves to an `Account`. A UUID that has **never been linked** resolves to a
**singleton account** whose `accountId == uuid`. So until a link actually happens, an account-scoped
section keys by exactly the same value plain UUID keying would - **account scoping only changes behavior
once identities are linked**.

The first real link persists the canonical account row and writes one alias row per identity, so every
member stays resolvable by its own key. Its id is a **brand-new random UUID** unless the integration
dictates one (see [External identities](#external-identities)). `accountId`s are **opaque** - the core
reads no meaning into one.

```mermaid
flowchart TD
    subgraph single["Never linked - accountId == uuid"]
        direction LR
        U0["uuid A"] --> P0["pd_* rows keyed by uuid A"]
        U0 --> A0["acs_* rows keyed by uuid A"]
    end
    subgraph linked["Linked - one canonical accountId"]
        direction LR
        UA["uuid A"] --> PDA["pd_* rows keyed by uuid A"]
        UB["uuid B"] --> PDB["pd_* rows keyed by uuid B"]
        UA -.->|"alias row"| ACC["account row<br/>accountId = brand-new random UUID<br/>(or the id the integration dictated)"]
        UB -.->|"alias row"| ACC
        EXT["discord:12345"] -.->|"alias row"| ACC
        ACC --> ACS["acs_* - ONE row keyed by accountId"]
    end
    single ==>|"first /ecaccount link"| linked
```

A `PDSection` is keyed by the platform UUID in both states - only the `AccountSection` row collapses
into one.

```java
import br.com.finalcraft.evernifecore.playerdata.account.Accounts;

// Async resolve of the stored account (NEVER null - an unlinked uuid gets its singleton account):
Accounts.get().account(playerUuid).thenAccept(account -> {
    UUID accountId = account.getAccountId();
    account.getMembers().forEach(m -> { /* provider, providerUid, name */ });
});

boolean layerUp = Accounts.isEnabled();   // has the layer bootstrapped yet?
```

`PlayerData#getAccountId()` gives the same canonical id for an already-resolved player.

---

## There is nothing to enable

The layer bootstraps on every boot; there is **no switch** for it in `storage.yml`. A flag would have
had nothing to control: without a link, every identity is its own singleton account and keys exactly as
plain UUID keying would - so "on with no links" and "off" were the same server. Linking is not a
setting, it is an **operation**: an account exists once an admin runs `/ecaccount link`.

`Accounts.isEnabled()` survives with the narrower meaning it always had in practice: whether the layer
has bootstrapped. It is `false` before the storage boot and in tests, where `Accounts.get()` returns a
no-op facade resolving each UUID to its own singleton (mutating operations on that facade fail with a
clear error). It is not an admin's answer to anything.

What *is* configured is where the family lives - the one backend under
[`network.storage-backend-id`](Storage-Backends#network), shared with the network cooldowns:

```yaml
network:
  storage-backend-id: networkdata   # REQUIRED - no implicit fallback
  # idle-grace-seconds: 3600        # absent = follow playerdata.default-idle-grace-seconds
```

> ⚠️ On a real network that backend **must be a database shared by every instance**
> (MariaDB/MongoDB/PostgreSQL/…), never a local-file backend - the account family lives on that one
> backend and every server has to agree on it. This is a separate concern from multi-server cache-sync
> (same platform, shared DB); accounts is about linking *different* identities and is meaningful even on
> a single server (e.g. linking Discord).
>
> Note what the backend alone already buys you: two **Minecraft** servers pointed at one shared database
> share account data with **no link at all**, because they already agree on a player's UUID. Linking is
> what you need when the UUID itself differs - a Hytale server, a Discord identity. Moving the family
> to that shared database later is one command:
> [`/ecstorage transfer network`](Storage-Backends#moving-the-whole-network-ecstorage-transfer-network-backend).

---

## Account sections

An `AccountSection<T>` is a section owned by the account rather than a player. It carries no player
reference, and two linked players online at once share the **same live instance**. Because it can be
written from several servers, consistency is **eventual** and convergence is driven by a `merge(...)`
method you implement.

```java
import br.com.finalcraft.evernifecore.playerdata.AccountSection;
import java.util.List;

public class NetworkStatsSection extends AccountSection<NetworkStatsSection> {
    public long globalKills;

    /**
     * Pure. Return a NEW instance; never mutate this or the inputs.
     * The framework tracks what was already merged, so it need NOT be idempotent.
     */
    @Override
    public NetworkStatsSection merge(List<NetworkStatsSection> others, MergeReason reason) {
        if (reason == MergeReason.WRITE_CONFLICT) {
            return others.get(0);   // the backend's version of this same row: adding would count twice
        }
        NetworkStatsSection result = new NetworkStatsSection();
        result.globalKills = this.globalKills;
        for (NetworkStatsSection other : others) result.globalKills += other.globalKills;
        return result;
    }
}
```

`merge` *is* the section's convergence policy, and `AccountSection.MergeReason` tells it which of the
two situations called it:

| `MergeReason` | When | What `others` holds |
|---|---|---|
| `IDENTITY_LINK` | linked identities' rows are coalesced, or an absorbed account's rows move into the canonical one | separate histories the account should hold all of - a counter adds up here. The order is undefined, so the combination must be **associative and commutative** (union sets, max/min timestamps, sum counters - fine; "keep the first one" - not). |
| `WRITE_CONFLICT` | two servers wrote the **same** row concurrently | exactly the version the backend kept; `this` is the local one that lost the race. One history seen twice, so summing counts what both share twice - keeping the backend's version is a valid answer. |

A section whose combination is the same either way (a set union, a latest-timestamp pick) ignores
`reason`. Contrast this with a `PDSection`, which resolves conflicts by ADOPT_WINNER (first-wins)
rather than merging.

Register and read it through `PlayerController`:

```java
// "netstats" is the stable section id, same contract as a PDSection's
PlayerController.registerAccountSectionCfg(ecPluginData, NetworkStatsSection.class, "netstats");
// on the database the collection will be 'acs_yourplugin_netstats'

// keyed by the player's canonical accountId:
PlayerController.getAccountSection(playerUuid, NetworkStatsSection.class);          // CompletableFuture<T>
PlayerController.getAccountSectionByAccountId(accountId, NetworkStatsSection.class);// CompletableFuture<T>
NetworkStatsSection cached = PlayerController.getLoadedAccountSection(uuid, NetworkStatsSection.class);
```

The whole account family lives on the ONE `network` backend (no per-section routing), the
cache lifecycle is fixed (resident while any member is online, released once none is - after the last
member quits, or after `network.idle-grace-seconds` of nobody using a row that was read
for an offline account), and the row is always loaded at a member's login - so
`AccountSectionConfiguration` is deliberately smaller than a `PDSectionConfiguration` (collection name,
`description()`, `discardDirtyOnReload()` and schema migrations).

The admin side is smaller too, and lives under [`accountsections`](Storage-Backends#accountsections)
in storage.yml: the collection, and a `cache` policy. Reach for `cache: { policy: TTL, ttlSeconds: N }`
on a network without Redis - an account row is written by every instance, and a TTL is what bounds how
long this server may keep serving a version another server has already moved past.

Re-registering the class reloads it exactly like a PDSection: the rows are flushed, the cache is
dropped and the binding is rebuilt. `discardDirtyOnReload()` skips that flush - weigh it harder here
than on a PDSection, because an account row is shared by every linked identity and written from the
whole network, so what you discard may not even be this server's write.

### As a command parameter

The [command framework](Argument-Parsing) resolves an account section like any other player-scoped
row: the token names a **player**, and the value is that player's **account** row - so two linked
identities typed into the same command are handed the same live instance.

```java
@FinalCMD(aliases = {"netstats"})
public void stats(FCommandSender sender, @Arg("<player>") NetworkStatsSection stats) { ... }
```

Drop the `@Arg` and the parameter is injected from the sender's own account (which makes the command
player-only); declare `@Arg(value = "[player]", fromSender = true)` and an omitted token means "me".

The value carries **no player identity** - `getName()`, `getPlayer()` and `getUniqueId()` belong to the
player, not to the shared account row. A command that needs both takes the player and reads the section
off it, which still costs one token:

```java
public void stats(FCommandSender sender, @Arg("<player>") PlayerData target) {
    NetworkStatsSection stats = target.getAccountSection(NetworkStatsSection.class).join();
}
```

---

## The `/ecaccount` command

Permission node `evernifecore.command.account`; the mutating subcommands additionally require
`evernifecore.command.account.link`.

| Subcommand | Usage | What it does |
|---|---|---|
| `info` | `/ecaccount info <player>` | Shows the stored account a player belongs to and its linked members. |
| `link` | `/ecaccount link <target> <source>` | Links two identities into one account. Data follows at each member's next login. |
| `unlink` | `/ecaccount unlink <player>` | Removes a member: it stands alone and starts fresh next login; the account keeps the shared data. |
| `migrate` | `/ecaccount migrate <player>` | Forces the account-data reconciliation of an offline player (it runs at login otherwise). |

Implications worth stating plainly:

- **Link is identity-only; data follows lazily.** A link moves identity immediately but the account-wide
  data a member accumulated as a singleton (under its own UUID) is **absorbed** into the canonical rows
  at that member's next login, or eagerly via `/ecaccount migrate`. The absorption is recorded in a
  per-row ledger, so an interrupted or repeated migration never double-applies a non-idempotent `merge`.
- **Merging accounts is transitive.** Linking two already-populated accounts unions their members; the
  ledger keeps convergence correct.
- **Unlink is a fresh start for the member, not a data transfer** - the account retains the shared row.

```mermaid
sequenceDiagram
    participant Admin
    participant Acc as Account layer
    participant B as Identity B
    Admin->>Acc: /ecaccount link A B
    Acc->>Acc: canonical row + one alias row per identity
    Acc-->>Admin: linked - identity only
    Note over Acc,B: B's account-wide rows still sit under uuid B
    B->>Acc: next login, or /ecaccount migrate B
    Acc->>Acc: merge B's rows into the canonical row
    Note over Acc: a per-row ledger records the absorption -<br/>an interrupted or repeated run never merges twice
```

### External identities

Beyond platform UUIDs, an identity from an external provider can be linked from code:

```java
Accounts.get().linkExternal(playerUuid, "discord", discordUserId, AccountActor.system());
Accounts.get().findByExternal("discord", discordUserId);   // CompletableFuture<Optional<Account>>
Accounts.get().unlinkExternal("discord", discordUserId, AccountActor.system());
```

#### Dictating the `accountId`

A five-argument overload takes a `desiredAccountId`, for an integration that mints its own ids and
wants the account born under one of them. It only applies to the link that **creates** the account:
against a live account the same id is a no-op and a different one is an error, because an account is
never re-keyed.

```java
Accounts.get().linkExternal(playerUuid, "site", siteUserId, siteAccountId, AccountActor.system());
```

The id must not already exist in the account collection, and it must not be the UUID of a stored
player **other than** `playerUuid`. Passing `playerUuid` itself is allowed: that is how a network
whose own backend mints the platform UUIDs keeps `accountId == platform UUID` past the first link.

That choice has one consequence worth knowing before making it: the account row then lives **under
that UUID**, which makes that member the account's key. Every other member is an ordinary alias and
can be unlinked; the member the account is keyed by cannot leave it.

---

## See also

- [PlayerData & PDSections](PlayerData-and-PDSections) - per-player sections and ADOPT_WINNER conflict.
- [Storage Backends](Storage-Backends) - the shared account backend and `storage.yml`.
- [Cooldowns](Cooldowns) - network cooldowns ride on an account section.
- [Command Framework](Command-Framework) - how `/ecaccount` is declared.
