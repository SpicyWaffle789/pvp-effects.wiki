<html><head></head><body><h1>PvPEffects Wiki</h1>
<p>PvPEffects is a PvP plugin for Paper servers. Killing players earns you permanent potion effects, dying costs you them, and a Vault-powered shop lets players buy effects or cure debuffs. Anti-farming limits stop players from abusing the system.</p>
<p><strong>Contents</strong></p>
<ol>
<li><a href="https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#1-overview--core-mechanics">Overview &amp; Core Mechanics</a></li>
<li><a href="https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#2-installation--requirements">Installation &amp; Requirements</a></li>
<li><a href="https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#3-commands--permissions">Commands &amp; Permissions</a></li>
<li><a href="https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#4-configuration-guide-configyml">Configuration Guide</a></li>
<li><a href="https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#5-storage--persistence-playersyml">Storage &amp; Persistence</a></li>
<li><a href="https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#6-updating-from-an-older-version">Updating from an Older Version</a></li>
<li><a href="https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#7-troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>1. Overview &amp; Core Mechanics</h2>
<h3>Permanent effects</h3>
<p>Permanent effects have infinite duration, show no particles, and are always level I. They are split into two groups:</p>
<ul>
<li><strong>Positive effects</strong> (speed, strength, regeneration, ...) are earned through kills or bought with <code>/buyeffect</code>.</li>
<li><strong>Negative effects</strong> (slowness, weakness, poison, ...) are received as a PvP death penalty and can be removed with <code>/cureone</code> or <code>/cureall</code>.</li>
</ul>
<p>Permanent effects are restored automatically when a player joins, respawns, drinks milk, or uses a Totem of Undying (both of which normally wipe all effects).</p>
<h3>PvP kills</h3>
<p>When a player kills another player, two things happen, in this order:</p>
<ol>
<li><strong>Killer reward.</strong> The killer gains one random permanent positive effect from the positive pool that they don't already own. This is skipped if:
<ul>
<li>the killer already holds <code>max-positive-effects</code> positive effects,</li>
<li>the killer has already reached <code>max-kills-per-victim</code> rewards from this victim, or</li>
<li>the killer already owns every effect in the pool.</li>
</ul>
</li>
<li><strong>Victim penalty.</strong>
<ul>
<li>If the victim holds any permanent positive effects, <strong>one random positive effect is removed</strong>.</li>
<li>If the victim has <strong>no</strong> positive effects, they receive a random permanent <strong>negative</strong> effect, unless they already hold <code>max-negative-effects</code> negative effects.</li>
</ul>
</li>
</ol>
<blockquote>
<p>The victim penalty always applies, even when the killer is blocked from a reward by the anti-farming limit or the positive cap.</p>
</blockquote>
<h3>Anti-farming limit</h3>
<p><code>max-kills-per-victim</code> (default <code>1</code>) limits how many times a killer can earn a reward from the same victim. A kill is only counted against the limit when a reward is actually granted, so a killer who is at the positive cap does not use up their slot. Set it to <code>0</code> for unlimited rewards.</p>
<h3>Effect caps</h3>

Setting | Default | Meaning
-- | -- | --
max-positive-effects | 3 | Max permanent positive effects per player (0 = unlimited)
max-negative-effects | 3 | Max permanent negative effects per player (0 = unlimited)

</body></html># PvPEffects Wiki

PvPEffects is a PvP plugin for Paper servers. Killing players earns you permanent potion effects, dying costs you them, and a Vault-powered shop lets players buy effects or cure debuffs. Anti-farming limits stop players from abusing the system.

**Contents**

1. [[Overview & Core Mechanics](https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#1-overview--core-mechanics)](#1-overview--core-mechanics)
2. [[Installation & Requirements](https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#2-installation--requirements)](#2-installation--requirements)
3. [[Commands & Permissions](https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#3-commands--permissions)](#3-commands--permissions)
4. [[Configuration Guide](https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#4-configuration-guide-configyml)](#4-configuration-guide-configyml)
5. [[Storage & Persistence](https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#5-storage--persistence-playersyml)](#5-storage--persistence-playersyml)
6. [[Updating from an Older Version](https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#6-updating-from-an-older-version)](#6-updating-from-an-older-version)
7. [[Troubleshooting](https://claude.ai/chat/9dc8b5c8-e8cc-4840-aa80-861873b79e2f#7-troubleshooting)](#7-troubleshooting)

---

## 1. Overview & Core Mechanics

### Permanent effects

Permanent effects have infinite duration, show no particles, and are always level I. They are split into two groups:

- **Positive effects** (speed, strength, regeneration, ...) are earned through kills or bought with `/buyeffect`.
- **Negative effects** (slowness, weakness, poison, ...) are received as a PvP death penalty and can be removed with `/cureone` or `/cureall`.

Permanent effects are restored automatically when a player joins, respawns, drinks milk, or uses a Totem of Undying (both of which normally wipe all effects).

### PvP kills

When a player kills another player, two things happen, in this order:

1. **Killer reward.** The killer gains one random permanent positive effect from the positive pool that they don't already own. This is skipped if:
   - the killer already holds `max-positive-effects` positive effects,
   - the killer has already reached `max-kills-per-victim` rewards from this victim, or
   - the killer already owns every effect in the pool.
2. **Victim penalty.**
   - If the victim holds any permanent positive effects, **one random positive effect is removed**.
   - If the victim has **no** positive effects, they receive a random permanent **negative** effect, unless they already hold `max-negative-effects` negative effects.

> The victim penalty always applies, even when the killer is blocked from a reward by the anti-farming limit or the positive cap.

### Anti-farming limit

`max-kills-per-victim` (default `1`) limits how many times a killer can earn a reward from the same victim. A kill is only counted against the limit when a reward is actually granted, so a killer who is at the positive cap does not use up their slot. Set it to `0` for unlimited rewards.

### Effect caps

| Setting | Default | Meaning |
| :--- | :--- | :--- |
| `max-positive-effects` | `3` | Max permanent positive effects per player (`0` = unlimited) |
| `max-negative-effects` | `3` | Max permanent negative effects per player (`0` = unlimited) |

The caps apply to kills, purchases, and penalties. Admin commands (`/pvpeffects add`) bypass them.

### Natural deaths

Deaths without a player killer (mobs, fall damage, lava, void, suicide) do not change permanent effects. Instead the player receives a **temporary** random negative effect when they respawn, lasting `natural-death.duration-seconds` (default 300 seconds).

### Economy shop

Costs are a percentage of the player's balance with a minimum floor:

`cost = max(min-cost, balance x percentage / 100)`

A player must be able to afford the cost. The plugin checks that the payment actually succeeded before granting or curing anything.

---

## 2. Installation & Requirements

| Requirement | Details |
| :--- | :--- |
| Server software | Paper (or a fork such as Purpur) **26.3** |
| Java | **25** or higher |
| Required plugin | [[Vault](https://www.spigotmc.org/resources/vault.34315/)](https://www.spigotmc.org/resources/vault.34315/) |
| Economy provider | Any Vault-compatible economy (EssentialsX, CMI, CraftConomy, ...) |

> Paper 26.3 is currently on Paper's alpha/beta channel. Back up your world before running it.

**Steps**

1. Install Vault and an economy plugin.
2. Drop `PvPEffects-<version>.jar` into your `plugins/` folder.
3. Start the server once to generate `plugins/PvPEffects/config.yml`.
4. Edit the config, then run `/pvpeffects reload`.

The economy provider is looked up whenever a shop command is used, so the plugin works regardless of plugin load order. If no economy is registered, shop commands tell the player so instead of crashing.

---

## 3. Commands & Permissions

### Player commands

| Command | Aliases | Description | Default cost |
| :--- | :--- | :--- | :--- |
| `/buyeffect` | `/buygood` | Buy a random permanent positive effect you don't own | 20% of balance (min $50,000) |
| `/cureone` | none | Remove one permanent negative effect | 10% of balance (min $25,000) |
| `/cureall` | none | Remove all permanent negative effects | 30% of balance (min $75,000) |

Permission: `pvpeffects.use` (default: everyone).

### Admin commands

Aliases: `/pvpadmin`, `/peadmin`. Permission: `pvpeffects.admin` (default: op).

| Command | Description |
| :--- | :--- |
| `/pvpeffects reload` | Reload `config.yml` without restarting |
| `/pvpeffects add <player> <positive\|negative> <effect>` | Grant a permanent effect (ignores caps) |
| `/pvpeffects remove <player> <positive\|negative> <effect>` | Remove a permanent effect |
| `/pvpeffects reset <player>` | Clear all permanent effects and kill history |

- The target player must be **online**, and the name must be exact.
- `<effect>` accepts current names (`strength`) and old names (`INCREASE_DAMAGE`). Tab completion suggests configured effects, or the player's own effects for `remove`.

---

## 4. Configuration Guide (`config.yml`)

Located at `plugins/PvPEffects/config.yml`.

```yaml
# Max permanent positive effects per player. 0 = unlimited.
max-positive-effects: 3

# Max permanent negative effects per player. 0 = unlimited.
max-negative-effects: 3

# Max times a killer can earn a reward from the same victim.
# 1 = unique kills only. 0 = unlimited.
max-kills-per-victim: 1

# Effects awarded on kills or bought via /buyeffect
positive-effects:
  - "speed"
  - "strength"
  - "regeneration"
  - "haste"
  - "resistance"
  - "fire_resistance"
  - "night_vision"

# Effects applied on PvP death (permanent) or non-PvP death (temporary)
negative-effects:
  - "slowness"
  - "weakness"
  - "poison"
  - "mining_fatigue"
  - "blindness"

natural-death:
  duration-seconds: 300

pricing:
  buy-effect:
    percentage: 20.0
    min-cost: 50000.0
  cure-one:
    percentage: 10.0
    min-cost: 25000.0
  cure-all:
    percentage: 30.0
    min-cost: 75000.0
```

### Effect names

Use Minecraft's current effect names in lowercase. Invalid names are skipped, and a warning is printed to the console on startup or reload.

Old names are still accepted and converted automatically:

| Old name | Current name |
| :--- | :--- |
| `INCREASE_DAMAGE` | `strength` |
| `FAST_DIGGING` | `haste` |
| `DAMAGE_RESISTANCE` | `resistance` |
| `SLOW` | `slowness` |
| `SLOW_DIGGING` | `mining_fatigue` |
| `JUMP` | `jump_boost` |
| `CONFUSION` | `nausea` |

---

## 5. Storage & Persistence (`players.yml`)

Player data is stored in `plugins/PvPEffects/players.yml`.

- Data is loaded when a player joins and unloaded when they leave.
- Changes are written to disk **every 30 seconds**, when a player leaves, and on shutdown, rather than on every single change. A hard crash can lose up to 30 seconds of changes.

### File structure

Effects are stored by their current name, in lowercase.

```yaml
550e8400-e29b-41d4-a716-446655440000:
  positives:
    - speed
    - strength
  negatives: []
  claimed-kills:
    7c9e6679-7425-40de-944b-e07fc1f90ae7: 1
```

`claimed-kills` maps each victim's UUID to the number of rewards the player has earned from them.

---

## 6. Updating from an Older Version

- **Existing `config.yml`:** old effect names keep working, but updating to the current names is recommended.
- **Existing `players.yml`:** old names are converted when a player's data loads, and saved in the new format. Unknown effect names are dropped, with a console warning.
- **Behavior changes:**
  - The victim penalty now applies even when the killer is blocked by `max-kills-per-victim`.
  - Kills only count toward `max-kills-per-victim` when a reward is actually granted.
  - Milk and Totem of Undying no longer remove permanent effects.

---

## 7. Troubleshooting

| Problem | Likely cause and fix |
| :--- | :--- |
| `Invalid effect '...' in positive-effects` on startup | A name in `config.yml` doesn't exist. Check the spelling against the current effect names. |
| "No economy provider is available" | Vault is installed but no economy plugin is registered. Install EssentialsX or similar. |
| `/pvpeffects ...` says "Player not found" | The player must be online, with their exact name. |
| Plugin refuses to load | Check you are on Paper 26.3 with Java 25, and that Vault is installed. |
| A player lost effects after `/effect clear` | Vanilla commands can remove permanent effects. Rejoining, respawning or `/pvpeffects add` restores them. |