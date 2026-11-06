# Placeholders

**What this page covers:** the placeholder engine - `Replacer` / `RegexReplacer` and the `Manipulator`
extension - plus how it bridges to PlaceholderAPI. A `RegexReplacer<O>` scans a string for closures
(`${key}`, `%key%` or `{key}`), looks each one up against parsers you registered, and substitutes the
result.

There is **one** such engine in the project. The `${key}` placeholders of a [[Localization]] message
are this same `RegexReplacer`, bound to `Closures.DOLLAR_CURLY` and to a `RenderContext` - what
changes between the two pages is only the object `O` the engine resolves against.

---

## The 30-second version

```java
import br.com.finalcraft.evernifecore.placeholder.replacer.RegexReplacer;

// A replacer bound to some object type O (here: a Guild).
RegexReplacer<Guild> guildReplacer = new RegexReplacer<Guild>()
        .addParser("guild_name",    Guild::getName)
        .addParser("guild_members", guild -> guild.getMembers().size())
        .addParser("guild_level",   Guild::getLevel);

String line = guildReplacer.apply("&e%guild_name% &7(lvl %guild_level%, %guild_members% members)", guild);
// -> "&eDragons (lvl 4, 12 members)"
```

Each `%key%` in the text is resolved by the parser registered under `key`, passing your object. A
placeholder with no matching parser is left untouched.

---

## Closures: which delimiters the engine reads

A closure is the delimiter pair the engine looks for. Three are built in:

| Closure | Delimiters | Used for |
|---|---|---|
| `DOLLAR_CURLY` | `${key}` | EverNifeCore's **canonical** form - what every message resolves. |
| `PERCENT` | `%key%` | PlaceholderAPI pass-through, and the default of a bare `new RegexReplacer<>()`. |
| `BRACKET` | `{key}` | Manipulator templates (see [Manipulators](#manipulators---parametric-placeholders)). |

Pick one when you build the replacer:

```java
RegexReplacer<Guild> canonical = new RegexReplacer<>(Closures.DOLLAR_CURLY)
        .addParser("guild_name", Guild::getName);
canonical.apply("Welcome to ${guild_name}", guild);  // -> "Welcome to Dragons"

RegexReplacer<Guild> braces = new RegexReplacer<>(Closures.BRACKET)
        .addParser("guild_name", Guild::getName);
braces.apply("Welcome to {guild_name}", guild);      // -> "Welcome to Dragons"
```

A replacer always knows which delimiters it speaks - `getClosures()` gives them back, and
`closures.quote("guild_name")` writes the token the way that replacer would match it. Key lookup is
**case-insensitive**; two keys differing only in case throw at registration rather than silently
shadowing each other.

A candidate that no parser answers for is left untouched, and scanning resumes just after its opening
delimiter - so in `"100% of %total%"` the stray `%` pairing with the next one does not swallow
`%total%`, which still gets its turn.

`apply(List<String>, O)` runs the same substitution over a whole list (e.g. an item lore).

---

## Built-in replacers

`FCRegexReplacers` ships ready-made replacers for the common player types, so you rarely start from
scratch:

```java
import br.com.finalcraft.evernifecore.placeholder.FCRegexReplacers;

String s = FCRegexReplacers.PLAYER_DATA.apply("&a%player% &7last seen %player_last_seen%", playerData);
```

`FCRegexReplacers.PLAYER_DATA` (an `RegexReplacer<IPlayerData>`) provides:

| Placeholder | Value |
|---|---|
| `%player%` / `%player_name%` | Player name |
| `%player_uuid%` | Player UUID |
| `%player_is_online%` | Whether the player is online |
| `%player_ontime%` | Formatted play time |
| `%player_last_seen%` / `%player_last_seen_millis%` | Last-seen timestamp |
| `%player_first_seen%` / `%player_first_seen_millis%` | First-seen timestamp |

`FCRegexReplacers.PLAYER` (an `RegexReplacer<FPlayer>`) provides `%player%`, `%player_name%`,
`%player_uuid%`, `%player_isonline%`.

---

## Registering parsers

`RegexReplacer` implements a small provider API. The parser you register receives your object and
returns the value (any type - it's stringified):

```java
replacer.addParser("key", obj -> obj.something());                 // dynamic value
replacer.addParser("key", "static description", obj -> obj.x());   // + a description (docs/help)
replacer.addParser("static_key", "literal value");                 // constant value
replacer.addParser(new String[]{"hp", "health"}, obj -> obj.hp()); // several aliases -> one parser
```

A **default parser** handles any closure that no named parser matched - useful for a computed family
of keys:

```java
replacer.setDefaultParser((obj, key) -> key.startsWith("stat_")
        ? obj.getStat(key.substring("stat_".length()))
        : null);   // return null to leave the placeholder untouched
```

### Listing what a replacer answers for

`describeAll()` returns every registered key mapped to its description (`""` when undescribed), in
registration order. This is **public contract**: it is what an integrating plugin reads to show a
user which placeholders it can offer, so a key registered without a description still shows up.

```java
replacer.describeAll().forEach((key, description) ->
        sender.sendMessage("&e" + key + " &7- " + description));
```

A [[Localization]] message exposes the same thing for its own declarations through
`getPlaceholderProvider().describeAll()`.

Manipulators are listed apart: `describeManipulators()` maps every template to its description, in registration
order (`addManipulator(template, description, parser)` gives one; the other overloads leave `""`).
`Manipulator.bareForm()` is the placeholder a template answers with every optional block left out
(`battle_win_[filters?]` -> `battle_win`), or null when a `{gap}` or a mandatory `[block]` has none - so a listing
can show both the template and the key the user may type as is:

```java
replacer.describeManipulators().forEach((template, description) ->
        sender.sendMessage("&e" + template + " &7- " + description));
replacer.getManipulators().stream()
        .map(parser -> parser.getManipulator().bareForm())
        .filter(Objects::nonNull)
        .forEach(keys::add);
```

---

## Combining replacers - `CompoundReplacer`

A single message often needs several data sources (the player, a guild, a PlaceholderAPI user). A
`CompoundReplacer` chains multiple `RegexReplacer`s, each **bound to its own object**, and applies them
in order:

```java
import br.com.finalcraft.evernifecore.placeholder.replacer.CompoundReplacer;

CompoundReplacer compound = FCRegexReplacers.PLAYER_DATA.compound(playerData) // replacer + its object
        .appendReplacer(guildReplacer, guild)
        .usePAPI(fplayer);                                                    // optional, see below

String result = compound.apply("&a%player% of &e%guild_name%: %vault_eco_balance%");
```

A `CompoundReplacer` is what [[FancyText]] and [[Localization]] messages accept via
`addReplacer(compoundReplacer)` - so you can push a fully-composed set of placeholders into a message
in one call. It runs **after** the message's own `${key}` pass, on the same payloads (text, hover and
click value alike).

---

## Manipulators - parametric placeholders

For placeholders that carry an argument inside the token - `%top_kills_1%`, `%balance_of_Alice%` - use
a **manipulator**. You give a template with a `{closure}` where the argument sits, and read the
captured value from the context:

```java
guildReplacer.addManipulator("member_rank_{memberName}", (guild, ctx) -> {
    String memberName = ctx.getString("{memberName}");  // the captured argument
    return guild.rankOf(memberName);
});

guildReplacer.apply("&7Rank: %member_rank_Alice%", guild); // -> "&7Rank: Officer"
```

`ctx.getString("{closure}")` returns the captured text; `ctx.getArgumento("{closure}")` wraps it as an
`Argumento` for typed access. A template may contain multiple closures (`kills_{world}_{player}`).

When more than one template fits a token, they are tried in a fixed order and the first that answers non-null
wins: the longer literal prefix first (`job_miner_{x}` before `job_{x}`), then the template with more `_`; two
templates that tie on both keep their **registration order** - the one registered first answers first, however
many manipulators are added after it.

> 📌 **Note** - manipulators are an advanced tool for a *family* of placeholders keyed by an argument.
> For a fixed set of keys, plain `addParser(...)` is simpler and faster.

### Blocks - `[x]` and `[x?]`

A `{closure}` takes one or more of any character and is cut by the literal that follows it, so an argument
with an `_` in it splits in the wrong place. A **block** does not: `[x]` starts at `[` and ends at the `]`
that balances it, and `ctx.getArgs("[x]")` reads it as `PlaceholderArgs`. `[x?]` is a block that may be
left out together with the `_` before it - `battle_win` and `battle_win_[top=3]` are one manipulator.

```java
replacer.addManipulator("players_[region]_top_[options?]", (data, ctx) -> {
    String region = ctx.getArgs("[region]").getValue();              // positional: [arena_red]
    PlaceholderArgs options = ctx.getArgs("[options]").allowOnly("index", "sort");
    int index = options.getInt("index", 1);                          // [index=2|sort=entry]
    Sort sort = options.getEnum("sort", Sort.class, Sort.NAME);
    return topOf(region, sort, index);
});
```

| written in the block | read as |
|---|---|
| `[arena_red]` | positional `arena_red` |
| `[index=2\|sort=entry]` | `index=2`, `sort=entry` |
| `[sort=name,entry]` | `sort` = `name`, `entry` |
| `[abra[ca]dabra]` | `abra[ca]dabra` (a balanced pair is text) |
| `['abra]cadabra']` or `[abra\]cadabra]` | `abra]cadabra` (quotes or a backslash keep `] [ \| = , {` as text) |
| `[fallback={player_name}]` | the replacer's own `player_name`, resolved first; `\{` keeps it literal |

`%` never fits inside: PlaceholderAPI closes the token at the first `%`. A block that breaks the grammar
(no closing `]`, a quote never closed) leaves the placeholder as written. A value the parser refuses -
`getInt`/`getEnum`/`getBoolean` on the wrong text, a key outside `allowOnly` - answers
`[<block>: <what failed>]` where the value would be, e.g. `[options: index must be a number, got 'x']`.
`PlaceholderArgs` is immutable and equal by content whatever the key order, so it can key a cache.

A filter block of boolean flags reads a bare word as the flag itself with `bareWordsAsTrue(flags...)`:
`[shiny]` equals `[shiny=true]` (cache key included), `[shiny|legendary]` turns both on, `[shiny=false]` is
unchanged, and a bare word that is none of the flags answers `[filters: 'banana' is none of the flags shiny, ...]`.
A block that does not call it keeps reading `[arena_red]` as a positional value.

```java
PlaceholderArgs filters = ctx.getArgs("[filters]")
        .bareWordsAsTrue("shiny", "legendary")
        .allowOnly("shiny", "legendary", "name");
boolean shiny = filters.getBoolean("shiny", false);
```

### Region placeholders

`RegionPlaceholders.register(replacer, scope)` adds the 35 region placeholders to any replacer:
`in_region`, `in_region_[name]`, `region_count`, and every operation on the player's region
(`region_<op>`) or a named one (`region_[name]_<op>`) - `name` (display name, else the id),
`name_[fallback='...']`, `has_display_name`, `description`, `id`, `full_id`, `plugin_owner`, `world`, `priority`,
`parent`, `expires_in`, `min_x`..`max_z`, `center_x`..`center_z`, `volume`, `players_count`, `players_<n>`
(alphabetical), `players_[index=n|sort=entry]`, `players_list`, `time_inside`, `has_player_[name]`,
`flag_[flag]` (the region's effective value, no player), `has_flag_[flag]`, `flags_count`, `groups_count`,
`group_[group]_members_count`. `RegionPlaceholderScope.everyRegion()` sees every region by full id
(`[theduel:arena1]`); `ownedBy(plugin)` sees only that plugin's, by bare name (`[arena1]`). What does not exist
answers `""`. The players inside a region and a flag's value are read at most once a second per region.
The core serves `%evernifecore_region_...%` over every region whenever PlaceholderAPI is present; a plugin
adds its own prefix in one line (declare PlaceholderAPI a soft dependency so it enables first):

```java
RegionPlaceholders.register(PAPIIntegration.createPlaceholderIntegration(pluginData, "theduel", IPlayerData.class),
        RegionPlaceholderScope.ownedBy(pluginData));
```

### Quest placeholders

`QuestPlaceholders.register(replacer, QuestPlaceholderScope.ownedBy(pluginData))` adds a plugin's quests by short name:
`quest_[quest]_status|stage|percent|times|cooldown|time_left|name|description|progress_[obj]|goal_[obj]|param_[k]`,
`tracked_<op>` (plus `tracked_id`), `quests_active_count`, `quests_completed_count`, `pool_[pool]_<n>|count|reroll_in`.
The core serves the same over every engine by full id - `%evernifecore_quest_[finalquests:mine-iron]_percent%` - for
debugging. What does not exist answers `""`. See [[Quests]].

### Product placeholders: FinalParty

FinalParty serves `%finalparty_...%` over the viewer's party: `%finalparty_name%`, `%finalparty_leader%`,
`%finalparty_size%`, `%finalparty_max%`, `%finalparty_role%`, `%finalparty_members%`, `%finalparty_online%` and
`%finalparty_flag_[flag]%` (the party's effective value, its kind's default included). A viewer in no party reads the
plugin's lang text (`§7no party`), not `""`. Its registration takes any replacer plus how to read the viewer's uuid -
`FinalPartyPlaceholders.register(RegexReplacer<O>, parties, Function<O, UUID>)` - so the same parsers serve
PlaceholderAPI (`IPlayerData::getUniqueId`) and a test (`RegexReplacer<UUID>`, identity).

### Product placeholders: FinalQuests

FinalQuests registers the core's `QuestPlaceholders` with `QuestPlaceholderScope.ownedBy` its own plugin, so its quests
read by short name:

- `%finalquests_quest_[mine-iron]_status%`, `%finalquests_quest_[mine-iron]_stage%`
- `%finalquests_quest_[mine-iron]_progress_[ore]%` (`5` at 5/32) and `%finalquests_quest_[mine-iron]_goal_[ore]%`
- `%finalquests_tracked_name%`, `%finalquests_quests_active_count%`, `%finalquests_quests_completed_count%`

and the rest of the list above. Unlike the core, a quest it does not have does not answer `""`: a manipulator of the same
shape registered first answers `no quest <name> (quests: ...)`, naming the plugin's quests.

### Product placeholders: FinalMenus

FinalMenus serves its shops' numbers: `%finalmenus_price_[shop]_[offer]_buy%` and `%finalmenus_price_[shop]_[offer]_sell%`
(one unit, as the offer's `Currency.format` writes it), `%finalmenus_stock_[shop]_[offer]%` and
`%finalmenus_stock_[shop]_[offer]_max%`, `%finalmenus_limit_[shop]_[offer]_left%` (the viewer's units left in the limit's
window) and `%finalmenus_menus%` (how many menus and shops are loaded). The shop is its menu name or its file path -
`%finalmenus_price_[shop/blocks]_[stone]_buy%` reads `shop-blocks` - and an offer that is not there answers a text
naming the shop's offers. `FinalMenusPlaceholders.register(RegexReplacer<O>, files, Function<O, FPlayer>)` takes any
replacer, so a test reads them with a `RegexReplacer<FPlayer>`.

### Ranked-list placeholders

`RankedPlaceholders.register(replacer, plugin)` serves every named `RankedList` of `plugin` by its name (see [[Ranking]]):

| Placeholder | Answers |
|---|---|
| `top_[list]_{n}_name` | the n-th entry's player name, otherwise the entry's text |
| `top_[list]_{n}_value` | what the list is ordered by |
| `top_[list]_{n}_[key]` | a value the list declared with `addValue` |
| `top_[list]_size` / `top_[list]_total` | entries kept / entries the source returned |
| `top_[list]_position` | the asking player's place, `""` when off the list |
| `top_[list]_age` | seconds since the snapshot was read |

What does not exist - list, entry, key - answers `""`. The placeholders read the shared snapshot and
never wait: a list whose read is still running answers `""`, and asking is what starts the read. The
core serves every list by full id whenever PlaceholderAPI is present, as
`%evernifecore_top_[owner:name]_1_name%`:

```java
RankedPlaceholders.register(PAPIIntegration.createPlaceholderIntegration(pluginData, "finaljobs", IPlayerData.class),
        pluginData);                                          // %finaljobs_top_[miner-level]_1_name%
```

---

## PlaceholderAPI integration

Two independent directions, both routed through the [[Platform Abstraction]] (`IPlatform`):

**Consuming** other plugins' `%papi%` placeholders inside your text - add a PAPI user to a
`CompoundReplacer`, or parse directly:

```java
compound.usePAPI(fplayer);                                   // PAPI runs after your own replacers
// or, one-off:
String parsed = EverNifeCore.getPlatform().parse(fplayer, "&aBalance: %vault_eco_balance%");
boolean papiHere = EverNifeCore.getPlatform().isPAPIPresent();
```

**Publishing** your own data so *other* plugins can read it through PAPI - register an integration
under a base identifier; it returns a `RegexReplacer` you populate, and each parser becomes a
`%<baseId>_<key>%` PlaceholderAPI placeholder:

```java
RegexReplacer<PlayerData> papi = EverNifeCore.getPlatform()
        .createPlaceholderIntegration(ecPluginData, "myplugin", PlayerData.class);

papi.addParser("coins", pd -> pd.getPDSection(Profile.class).join().coins);
// other plugins can now use %myplugin_coins%
```

The integration auto-detects legacy vs modern PlaceholderAPI and registers the hook accordingly; you
just add parsers. On Bukkit `isPAPIPresent()` answers true only once PlaceholderAPI is enabled - its classes
alone are not enough, and it is asked anew on every call.

On Bukkit the expansion leaves with your plugin: when it is disabled, the core unregisters every expansion its
`createPlaceholderIntegration` calls registered, so a plugin disabled and enabled again at runtime registers a
fresh one instead of leaving the old instance answering. This is best effort - a PlaceholderAPI build that cannot
unregister (the old ones on 1.7.10) keeps the expansion until a restart and the core logs a warning naming the plugin.

---

## See also

- [[Localization]] - `@FCLocale` messages, their `${key}` declarations, and `addReplacer(...)`.
- [[FancyText]] - `addPlaceholder`/`addParser`/`addReplacer` on rich text.
- [[Platform Abstraction]] - `IPlatform.parse` / `isPAPIPresent` / `createPlaceholderIntegration`.
- [[Integrations]] - PlaceholderAPI and the other third-party hooks EverNifeCore ships with.
