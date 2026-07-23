# Integrations

EverNifeCore hooks into the common server plugins so your code can talk to economy, placeholders, world
editing and land protection through one stable API - without hard-depending on any of them. Each
integration is optional: when the target plugin is missing, the integration degrades quietly rather than
crashing.

## Economy - Vault and VaultUnlocked

`VaultIntegration` bridges both Vault generations behind a single `IVaultEconomy` interface. On enable it
prefers **VaultUnlocked** (`net.milkbowl.vault2.economy.Economy`, "V2") and falls back to classic
**Vault** (`net.milkbowl.vault.economy.Economy`, "V1").

```java
import br.com.finalcraft.evernifecore.minecraft.integration.VaultIntegration;

VaultIntegration.IVaultEconomy econ = VaultIntegration.getEcon();
if (econ != null) {
    econ.ecoGive(player, new BigDecimal("100"));
    boolean ok = econ.ecoHasEnough(player, 50.0);
    double balance = econ.ecoGet(player);
}
```

The interface exposes `ecoGive` / `ecoTake` / `ecoSet` / `ecoGet` / `ecoHasEnough`, each in `BigDecimal`
and `double` forms and keyed by either an `OfflinePlayer` or a `UUID`.

**Degradation.** If Vault is not installed, `initialize()` logs a warning and `getEcon()` returns `null` -
callers must null-check. If Vault is present but no economy provider is registered, the same warning path
fires (with a hint pointing at CMI's economy module or FinalEconomy). Economy is the one integration
EverNifeCore initializes eagerly at startup ("Hooking into Vault").

## Permissions

Permission checks use standard Bukkit permissions (`player.hasPermission(...)`), which most permission
plugins - LuckPerms, PermissionsEx, GroupManager - implement transparently. For reading a player's
LuckPerms **meta** values, the optional `LuckPermsIntegration` helper
(`br.com.finalcraft.evernifecore.integration.LuckPermsIntegration`) wraps the LuckPerms API:

```java
String prefix = LuckPermsIntegration.getMetaValue(uuid, "prefix");
```

It calls the LuckPerms API directly, so it must only be used when LuckPerms is present (the API throws if
it is not installed).

## PlaceholderAPI

`McPAPIIntegration` both **resolves** placeholders and **registers** your plugin's own. Resolution is
null-safe on the plugin's presence:

```java
import br.com.finalcraft.evernifecore.minecraft.integration.placeholders.McPAPIIntegration;

String text = McPAPIIntegration.parse(fPlayer, "Hello %player_name%, balance %vault_eco_balance%");
```

`parse` resolves PAPI placeholders when PlaceholderAPI is installed, then applies color codes either way.
**When PAPI is absent, the text is still color-translated and returned with the `%...%` tokens left
intact** - no exception. Registering your own placeholder namespace is done through
`createPlaceholderIntegration(...)`, which detects legacy vs. modern PAPI and registers the appropriate
expansion for you. See [Placeholders](Placeholders) for the replacer side of the same system.

## WorldEdit

`WorldEditIntegration` provides schematic pasting. It initializes only when WorldEdit is present (the
Bukkit entry point guards the call and swallows any load error), exposing an `apiLoaded` flag and a
`worldEditPlugin` handle:

```java
import br.com.finalcraft.evernifecore.minecraft.integration.WorldEditIntegration;

if (WorldEditIntegration.apiLoaded) {
    WorldEditIntegration.pasteSchematic(schematicFile, targetLocation, customMask);
}
```

This path is written against the WorldEdit 6 API (`com.sk89q.worldedit.*`), so it targets servers running
that generation of WorldEdit; guard your calls with `apiLoaded`. The version-specific WorldGuard
compatibility used by the protection layer lives separately - see
[Version Compatibility](Version-Compatibility).

## Land protection

`ProtectionAll` aggregates every supported land-protection plugin behind the `ProtectionHandler`
interface, so a single call answers "can this player act here?" regardless of which plugin is installed:

```java
import br.com.finalcraft.evernifecore.minecraft.protection.ProtectionAll;

ProtectionHandler protection = ProtectionAll.getInstance();
if (protection.canBuild(player, location)) {
    // place the block
}
```

`ProtectionHandler` covers `canBuild`, `canBreak`, `canInteract`, `canAttack`, `canUseAoE`, and the
region-wide `canBuildOnRegion` / `canBreakOnRegion`. The bundled handlers are:

| Plugin | Handler |
|---|---|
| WorldGuard | `WorldGuardHandler` (with per-version compatibility wrappers) |
| GriefDefender | `GriefDefenderHandler` |
| GriefPreventionPlus | `GriefPreventionPlusHandler` |

**Degradation.** `ProtectionAll` includes only the handlers whose plugin is enabled. Each check is the
**AND** of the present handlers - the action is allowed only if every installed protection plugin allows
it. With no protection plugin installed, the handler set is empty and every check returns `true` (there is
nothing to deny). Individual handlers (`ProtectionWorldGuard`, `ProtectionGPP`) are also available if you
need to target one plugin directly.

## BossShopPro

EverNifeCore ships a BossShopPro customizer (`ECItemStackTranslator`) and its own shop types
(`ECShop` / `ECConfigShop`) that let a shop item carry EverNifeCore NBT data parts. This is an advanced,
opt-in integration for servers already running BossShopPro; see [Items and NBT](Items-and-NBT) for the
data-part layer it builds on.

## See also

- [Placeholders](Placeholders) - resolving and registering placeholders.
- [Items and NBT](Items-and-NBT) - the data-part system BossShop items use.
- [Version Compatibility](Version-Compatibility) - WorldGuard/WorldEdit version wrappers.
- [Architecture Overview](Architecture-Overview) - where integrations are initialized in the startup
  sequence.
