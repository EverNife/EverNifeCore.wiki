# Rewards

`br.com.finalcraft.evernifecore.logic.reward` pays a `RewardRule` through `Rewards.pay(rule, context)`. The rule itself
(eligibility, distribution, absent, moment, leaver/joiner, effects) is described in [Groups](Groups#rewards); this page
covers how a plugin describes **who takes part** in a payment and **what its texts read**: the scene and the occasion.

## Occasion

A `RewardOccasion` is a kind of payment the plugin declares in code, once: its id, the marks a participant may carry
and the `{variables}` a scene of it fills.

```java
RewardOccasion raid = RewardOccasion.builder(plugin, "raid")
        .marks("alive", "mvp")
        .variables("stage", "boss")
        .build();
```

`player`, `player-uuid`, `owner` and `caller` (`RewardOccasion.ALWAYS_ACCEPTED`) are read by every reward text and
cannot be declared again.

### Reading a rule under an occasion

`RewardRule.parse(plugin, occasion, node)` reads a rule as `RewardRule.parse(plugin, node)` does, and first refuses a
`{variable}` in any of its texts that the occasion does not give. Accepted: the occasion's variables, the four above and
every registered `Variable` (`{level}`, `{finaljobs:level}`). `%placeholders%` are not checked. The refusal names the
variable, lists the accepted ones and the way out (`.variables("<name>")` on the occasion).

## Scene

A `RewardScene` describes one payment under an occasion: the participants - uuid, the name the plugin knows them by, the
contribution (zero or more) and the marks - plus the occasion's variables. A mark or variable the occasion does not
declare, a participant added twice, a blank name or a negative contribution is refused when the scene is built.

```java
RewardScene scene = RewardScene.builder(raid)
        .participant(steve, "Steve", new BigDecimal("1200"), "alive", "mvp")
        .participant(bob, "Bob", new BigDecimal("300"))           // left the raid: no "alive"
        .variable("stage", 5)
        .build();

RewardContext ctx = RewardContext.builder(Caller.of(plugin, "raid/stage-5"), ProgressOwner.global())
        .scene(scene)
        .attribute("arena", arena)                                // for a piece or effect of the plugin's own
        .build();
Rewards.pay(rule, ctx);
```

With a scene:

- **The candidates are the participants**, in the scene's order - members of no owner included. The owner's membership
  and the leaver rule are not asked; the owner still names whose reward it is (events, audit, `role:`).
- **The contributions are the participants'**: a `RewardContext` with a scene and `.contributions(...)` is refused.
- **`{player}` is the participant's name**, online or offline - it wins over the last name the server saw.
- **Every effect reads the scene's variables** (`Stage {stage} cleared!`).

## What a payment's effects see

`Rewards.pay` builds one `ExecutionContext` per paid member, and the `condition` eligibility tests that same context.
It carries the member (online) or its uuid as owner with the pending destination (offline), every attribute of the
`RewardContext` (`ctx.getAttribute("arena", Arena.class)`) and, under a scene, the scene's variables and the
participant's `{player}`. So `condition: { type: compare, variable: stage, op: '>=', amount: 5 }` reads the scene's
stage: `compare` reads a variable written in the context before a registered one, as a resolved text does.

A pending delivery (an offline member's share kept for the next login) stores the effects, not the context: a text
in it resolves with the context of the claim.
