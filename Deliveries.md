# Deliveries

What cannot be handed over now - a full inventory, an offline recipient, money for a wallet that cannot take it -
becomes a **pending delivery** instead of being lost. The core keeps them (package
`br.com.finalcraft.evernifecore.logic.delivery`), in each player's `deliveries` section: it is the one piece of
engine state the core keeps for plugins.

Most plugins never call it: the stock `give-item` effect already does it. So does any effect with `offline: on-login` (and a
`command` with `as: player`): the line waits as a delivery, as written, with the variables its context had written
(`Delivery.getVariables()`), and runs on the claim (the login), where an unwritten `{player}` resolves to the name of that
login. By default a `command` for an offline player runs now instead, whatever `Absence.deliver()` says: see
[Logic](Logic#offline-players).

```yaml
# a quest reward, read with Effects.parseList(caller, node, zone)
effects:
  - { type: give-item, item: minecraft:diamond, amount: 100 }          # what does not fit waits as a delivery
  - { type: give-item, item: minecraft:elytra, expires: 7d }           # waits at most a week
  - { type: give-item, item: minecraft:oak_planks, amount: 600, overflow: ground }  # what does not fit drops at the feet
  - { type: money, amount: 500, to: pending }                          # straight to the deliveries: claimed later
  - { type: give-item, item: hytale:Rock_Stone, to: finalcolonies:warehouse }
```

## `Delivery`

Raw effect nodes owed to one player, parsed again when claimed:

| Member | Meaning |
|---|---|
| `getId()` / `getRecipient()` | the delivery and the player it is for |
| `getOrigin()` | a `DeliveryOrigin`: `getPlugin()` (lower-cased), `getEmitter()` (the caller's origin; from a screen `screen:<id>`, `Screen.getId()` = its key, else its layout's name, else its title without colour codes), `getReason()` |
| `getCreatedAt()` / `getExpiresAt()` / `isExpiredAt(now)` | when it was kept; when it stops waiting (null: until claimed or purged) |
| `getPolicy()` | `KEEP_SELF_CONTAINED` (default) hands out the core's effects and keeps a missing plugin's ones raw; `REQUIRES_ORIGIN` waits whole until every plugin it names is loaded |
| `getEffects()` / `isSelfContained()` | the nodes; whether every one is a core type |
| `getIcon()` | the `DeliveryIcon` it was kept with; null when none was given |
| `getDrawnIcon()` | what the deliveries screen draws it with: `getIcon()`, else its first effect's - a `give-item`'s own item (up to a stack), `MONEY` for a `money`, `COMMAND` for a `command`; null for any other effect, which draws the layout's chest |

A `DeliveryIcon` is either a theme - `DeliveryIcon.of(Theme.QUEST | MONEY | ITEM | COMMAND | AUCTION | REWARD)`, so a
plugin names the kind of delivery without naming a material - or an item of the plugin's own, `DeliveryIcon.of(itemSpec)`
(id, amount and data value kept; the layout writes the text). Each theme's item is the `THEME_<NAME>` icon of
`guis/DeliveriesLayout.yml`: placed nowhere (`Slot: "[]"`), only lent to the entries, a Minecraft item with a `hytale:`
candidate in code, swapped by the server in the file. Any icon is drawn under the `ENTRY` text.

A node is never lost - not one whose plugin is not loaded, nor one whose effect failed on the claim and stays in the delivery:
the first stays raw, and a claim tells the player what it is waiting for; the second (audited `EFFECT_FAILED`: a currency
that is not registered or cannot pay, no inventory) is logged with its failure and tried again on the next claim. A node
is one effect: a list whose one child failed comes back whole.

## `Deliveries`

`Deliveries.get()`, any thread; every verb completes a future, and a claim applies its effects on the player's thread.

| Call | What it does |
|---|---|
| `enqueue(recipient, origin, policy, ttl, icon, effects)` | keeps `effects` for a player, online or not, drawn with `icon` (null: the layout's chest) |
| `keepFor(ctx, policy, ttl, icon, node)` | what an effect does with what it could not hand over: inside a claim it stays in the claimed delivery, anywhere else it becomes a new one from the context's caller, drawn with `icon`; the core's own leftovers pass null |
| `keepOrAudit(ctx, ttl, node)` | `keepFor` self-contained, no icon, for an effect with nowhere else to put it: a store that refuses it (the players' data not loaded) is logged and audited `DELIVERY_DISCARDED`. The core's `give-item`, `money` (`to: pending` or a `to:` nobody registered), offline `command` with `as: player` and the `pending` destination all keep through it |
| `enqueueSelfContained(ctx, recipient, effects)` | keeps only the core's nodes and audits each other one as `DELIVERY_DISCARDED` - the path of a delayed effect whose player left |
| `listOf(recipient)` | every pending delivery, oldest first |
| `claim(player, id)` / `claimAll(player)` | hands out what fits now; what still does not fit, and what failed, stays pending in the same delivery; answers a `ClaimResult` (`getDelivered`, `getKept`, `getExpired`) |
| `listFrom(plugin)` | every player's deliveries from one plugin; fails when the stored ones cannot be read |
| `purge(plugin, by)` | removes every pending delivery from one plugin, logs how many on the core's log; fails with nothing removed when the stored ones cannot be read |
| `sweepExpired()` | drops the expired ones of every loaded player |

`Deliveries.start()` (the core calls it at enable) claims on every login, sweeps the expired ones once a minute and on
login, and registers the logic's `DeferredEffectSink`: a delayed or repeated effect whose player left becomes a delivery
through `enqueueSelfContained` (a share of a reward is still dropped). `Deliveries.closeAll()` stops the claim and the
sweep and puts the dropping sink back; the pending deliveries stay in the players' data. Each step posts a
**`DeliveryEvent`** (`ENQUEUED`, `DELIVERED`, `EXPIRED`, `PURGED`, `DISCARDED`; `getDelivery()`, `getBy()`) and an
[`AuditLog`](Audit-Log) of the delivering plugin records it.

## Destinations

The effect modifier **`to: <destination>`** sends what an effect gives somewhere else than the player's inventory or
wallet. It is accepted by effects whose `Effect.acceptsDestination()` is true - `give-item` and `money` - and refused,
naming them, on any other. Destinations live in `DeliveryDestinations` (a `TypeRegistry` "destination"):

| Destination | What it does |
|---|---|
| `evernifecore:inventory` | the player's inventory: an `InventoryDestination` each platform registers (Bukkit, Hytale); also counts and takes items for the `item` cost |
| `evernifecore:pending` | always pending - "claim it later" |
| `evernifecore:ground` | dropped at the player's feet through `InventoryDestination.drop(player, item)` (a full stack at a time, on the player's thread); a player who is not online has no ground, so the whole item waits pending |
| a plugin's own | `DeliveryDestinations.register(owner, destination)` |

A `to:` that no registered destination answers keeps the whole node, `to:` included, as a pending delivery, handed
out once the plugin is back.

### What does not fit: `overflow`

`give-item` hands what did not fit (in the inventory, or in its `to:`) to its **`overflow: <destination>`**, chosen by
whoever writes the delivery:

| `overflow:` | What happens to the rest |
|---|---|
| `pending` (default) | a pending delivery from the caller, kept for `expires` |
| `ground` | dropped at the player's feet; a player who is not online gets it pending |
| a plugin's destination id | the plugin decides in code: its `deliverItem(ctx, rest)` gets the context (player, caller - the delivery's origin -, variables) and the item that did not fit (`rest.getAmount()` is how much); what it hands back waits pending |

An `overflow:` no registered destination answers is refused when the effect is read, listing
`DeliveryDestinations.getIds()`. A plugin that writes the node in code picks it the same way:

```java
ObjectNode giveItem = JsonNodeFactory.instance.objectNode()
        .put("type", "evernifecore:give-item").put("item", "minecraft:oak_planks").put("amount", 600)
        .put("overflow", "ground"); //the floor, never a delivery
Effects.apply(ctx, Effects.parse(plugin, giveItem, ZoneOffset.UTC));
```

When the deliveries store itself refuses the rest (the players' data not loaded), the effect logs it and audits
`DELIVERY_DISCARDED`: nothing vanishes in silence.

A destination implements `DeliveryDestination`: `getId()`, `deliverItem(ctx, item)` (returns what did **not** fit, or
null), and optionally `deliverAmount(ctx, currency, amount)` (the default pays the context owner's wallet). Any thread;
a destination that needs the player's thread hops there itself.

## Commands

A plugin mounts the player side on its own command:

```java
@FinalCMD.Node(subcmd = "deliveries", permission = "myplugin.deliveries")
private final DeliveriesCommandNode deliveries = new DeliveriesCommandNode();
```

`/<cmd> deliveries list` opens the deliveries screen (`ScreenKey.DELIVERIES`, see below); where no screen opens for the
player (no renderer) it lists them in the chat with origin, reason and age. `claim <id>|all` (tab completes the short ids,
and `all`) hands out what fits now (an id may be shortened to its first characters). Everything both commands say is a
message of the core's language file (`DeliveriesCommandNode.*`, `CoreDeliveriesCommands.*`).

### The deliveries screen

`DeliveriesScreen` (the core's default for `ScreenKey.DELIVERIES`, layout `guis/DeliveriesLayout.yml`, 4 rows) lists the
viewer's pending deliveries, 27 per page with `PREVIOUS`/`NEXT`. Each entry is drawn as `Delivery.getDrawnIcon()` under
the `ENTRY` text, which reads `{plugin}`, `{reason}`, `{created}`, `{expires}` (`-` for never, `yyyy-MM-dd HH:mm` in the
server zone) and `{effects}` (how many); a lore line citing `{effect}` repeats once per effect still owed
(`36x minecraft:stone`, the currency's own format, `/spawn`, any other effect by its type). A click claims that delivery,
`CLAIM_ALL` claims every one, and `EMPTY` shows when nothing waits. The claim's answer (`DeliveriesScreen.CLAIMED`) goes
to the chat with the screen open - the screen is never closed to tell the player - and the page redraws from the store:
what did not fit stays listed with the amount still owed. Hytale draws the same screen through its page renderer.

The admin side is the core's: `/ecore deliveries list <plugin>` (how many each player has from that plugin) and
`/ecore deliveries purge <plugin>`, permission `evernifecore.command.deliveries`.

## Testing

`Platforms.withInventory(slots)` registers a `TestInventory` as `evernifecore:inventory` for the life of the world
(`add`, `fill`, `count`, `take`, `getContents`, `clear` per player); without it an item effect fails naming that
builder. `LogicWorld.deliveries()` brings up an in-memory PlayerData layer with the `deliveries` section;
`LogicWorld.quit(player)` / `rejoin(player)` take a player away and back, so a delayed effect can fire while they are
gone. `ECoreTestWorld.close()` restores the dropping sink. On a live
server the `deliveries` suite of [In-Server Conformance](In-Server-Conformance) proves both paths.
