# PotionManager Wiki

Complete reference for commands, permissions, and configuration.

---

## Table of Contents

- [Commands](#commands)
- [Permissions](#permissions)
- [Configuration Files](#configuration-files)
  - [config.yml](#configyml)
  - [messages.yml](#messagesyml)

---

## Commands

### `/potion` - Main Command
Apply or remove potion effects on yourself or other players.

**Aliases:** `/pot`, `/peffect`

**Usage:**
```
/potion <effect> [duration] [power] [player]
/potion list
/potion clear <effect/all> [player]
```

**Examples:**
```bash
# Apply speed to yourself (default: 30s, Level 1)
/potion speed

# Apply speed for 60 seconds
/potion speed 60

# Apply speed for 60 seconds at Level 5 (amplifier 4)
/potion speed 60 4

# Apply speed to another player
/potion speed 60 4 PlayerName

# Apply infinite duration (if your tier allows)
/potion speed -1

# List all available effects with your tier
/potion list

# Clear effect or all or your active potion effects
/potion clear effect
/potion clear all

# Clear another player's effects
/potion clear effect PlayerName
/potion clear all PlayerName
```

**Parameters:**
- `<effect>` - The potion effect name (e.g., speed, regeneration, strength)
- `[duration]` - Duration in seconds (default: 30), use `-1` for infinite
- `[power]` - Amplifier level (0 = Level I, 1 = Level II, etc.)
- `[player]` - Target player name (requires `potionmanager.other` permission)

---

### `/potionmanager` - Admin Command
Manage the plugin configuration.

**Aliases:** `/potmgr`

**Usage:**
```
/potionmanager
/potionmanager help
/potionmanager reload
```

**Subcommands:**
- `help` - Display help menu with all commands
- `reload` - Reload config.yml and messages.yml without restarting

---

## Permissions

### Base Permissions

Required for basic potion usage:

| Permission | Description | Default |
|------------|-------------|---------|
| `potionmanager.self` | Use potion effects on yourself | `true` (all players) |
| `potionmanager.self.clear` | Clear potion effects on yourself | `true` (all players) |
| `potionmanager.other` | Use potion effects on other players | `op` only |
| `potionmanager.other.clear` | Clear potion effects on other players | `op` only |
| `potionmanager.reload` | Reload plugin configuration | `op` only |

---

### Tier Permissions

Control maximum duration and power limits for all effects:

| Permission | Tier Level | Description | Default |
|------------|------------|-------------|---------|
| *(none required)* | **Tier 1 - Basic** | Default tier with basic limits | `true` (all players) |
| `potionmanager.tier.vip` | **Tier 2 - VIP** | Unlocks VIP limits (longer durations, higher power) | `false` |
| `potionmanager.tier.premium` | **Tier 3 - Premium** | Unlocks Premium limits (even longer durations, higher power) | `false` |
| `potionmanager.tier.unlimited` | **Tier 4 - Ultimate** | Infinite duration, maximum power, no cooldowns | `false` |

**How Tiers Work:**
- Players are automatically assigned the **highest tier** they have permission for
- If a player has both `tier.vip` and `tier.premium`, they get Tier 3 limits
- Console always bypasses all tier restrictions
- Each tier has different limits per effect (configured in config.yml)

---

### Effect Permissions

Individual effect permissions are configured in `config.yml`:

| Permission Format | Example | Description |
|-------------------|---------|-------------|
| `potionmanager.effect.<effectname>` | `potionmanager.effect.speed` | Required to use specific effect |
| `potionmanager.effect.<effectname>` | `potionmanager.effect.regeneration` | Required to use regeneration |
| `potionmanager.effect.<effectname>` | `potionmanager.effect.invisibility` | Required to use invisibility |

**Note:** Each effect in config.yml has a `permission` field. If left blank (`""`), no effect-specific permission is required (only base permissions).

---

### Wildcard Permissions

Convenient permission groups:

| Permission | Grants | Default |
|------------|--------|---------|
| `potionmanager.tier.*` | All tier permissions (Tier 4 limits) | `op` only |
| `potionmanager.*` | **All** PotionManager permissions | `op` only |

---

### Permission Setup Examples

#### Basic Player (Default)
```yaml
permissions:
  - potionmanager.self
  - potionmanager.effect.speed
  - potionmanager.effect.jump_boost
# Gets Tier 1 limits for speed and jump_boost
```

#### VIP Rank
```yaml
permissions:
  - potionmanager.self
  - potionmanager.tier.vip
  - potionmanager.effect.*
# Gets Tier 2 limits for all effects
```

#### Premium Rank
```yaml
permissions:
  - potionmanager.self
  - potionmanager.other
  - potionmanager.tier.premium
  - potionmanager.effect.*
# Gets Tier 3 limits, can apply to other players
```

#### Unlimited Rank
```yaml
permissions:
  - potionmanager.self
  - potionmanager.tier.unlimited
  - potionmanager.effect.*
# Gets Tier 4 (infinite duration, no cooldowns, all effects)
```

---

## Configuration Files

### config.yml

The main configuration file for PotionManager.

**Location:** `plugins/PotionManager/config.yml`

#### Global Settings

```yaml
# Configuration version (do not modify)
config_version: 1

# Global tier display names shown to players
tier_display_names:
  tier1: "Basic"
  tier2: "VIP"
  tier3: "Premium"
  tier4: "Ultimate"

# Maximum active potion effects a player can have at once
# Note: Effects from beacons/conduits count toward this limit
# Set to 0 to disable (unlimited)
MaxActivePotions: 1

# Check for plugin updates on startup
Update_Checker: true

# Enable debug logging in console
Debug: false
```

---

#### Effect Configuration

Each effect has this structure:

```yaml
effects:
  effect_name:
    enabled: true/false              # Whether effect can be used
    permission: "permission.node"    # Required permission (blank for none)
    tiers:
      tier1:
        permission: ""               # Tier-specific permission (blank for none)
        max_duration: 180            # Max duration in seconds (-1 = infinite)
        max_power: 1                 # Max amplifier (0 = Level I, 1 = Level II)
        cooldown_seconds: 300        # Cooldown in seconds (0 = no cooldown)
      tier2:
        permission: "potionmanager.tier.vip"
        max_duration: 600
        max_power: 3
        cooldown_seconds: 180
      tier3:
        permission: "potionmanager.tier.premium"
        max_duration: 1200
        max_power: 5
        cooldown_seconds: 60
      tier4:
        permission: "potionmanager.tier.unlimited.effectname"
        max_duration: -1             # INFINITE duration
        max_power: 10
        cooldown_seconds: 0          # NO cooldown
```

**Field Descriptions:**

| Field | Type | Description | Values |
|-------|------|-------------|--------|
| `enabled` | boolean | Whether the effect can be used | `true` or `false` |
| `permission` | string | Permission required to use this effect | Permission node or `""` for none |
| `max_duration` | integer | Maximum duration in seconds | `1-999999` or `-1` for infinite |
| `max_power` | integer | Maximum amplifier level | `0` = Level I, `1` = Level II, etc. |
| `cooldown_seconds` | integer | Cooldown after using effect | `0` = no cooldown, `1+` = seconds |

---

#### Supported Effects

**Positive Effects (enabled by default):**
- `speed`, `regeneration`, `fire_resistance`, `strength`, `jump_boost`
- `night_vision`, `invisibility`, `water_breathing`, `haste`, `resistance`
- `slow_falling`, `absorption`, `health_boost`, `luck`, `dolphins_grace`
- `conduit_power`, `hero_of_the_village`, `glowing`

**Negative Effects (disabled by default):**
- `slowness`, `mining_fatigue`, `weakness`, `poison`, `wither`
- `nausea`, `blindness`, `hunger`, `levitation`, `unluck`
- `bad_omen`, `darkness`

**Special Cases:**
- `saturation` - Instant food restoration (disabled by default, very powerful)

---

#### Example: Configuring Speed Effect

```yaml
effects:
  speed:
    enabled: true
    permission: "potionmanager.effect.speed"
    tiers:
      tier1:                               # Basic players
        permission: ""
        max_duration: 180                  # 3 minutes max
        max_power: 1                       # Level II max
        cooldown_seconds: 300              # 5 minute cooldown
      tier2:                               # VIP players
        permission: "potionmanager.tier.vip"
        max_duration: 600                  # 10 minutes max
        max_power: 3                       # Level IV max
        cooldown_seconds: 180              # 3 minute cooldown
      tier3:                               # Premium players
        permission: "potionmanager.tier.premium"
        max_duration: 1200                 # 20 minutes max
        max_power: 5                       # Level VI max
        cooldown_seconds: 60               # 1 minute cooldown
      tier4:                               # Ultimate players
        permission: "potionmanager.tier.unlimited.speed"
        max_duration: -1                   # INFINITE duration
        max_power: 10                      # Level XI max
        cooldown_seconds: 0                # NO cooldown
```

---

### messages.yml

The messages configuration file using MiniMessage format.

**Location:** `plugins/PotionManager/messages.yml`

#### Message Format

PotionManager uses the **MiniMessage** format for rich text formatting:

**Common Tags:**
- Colors: `<red>`, `<green>`, `<blue>`, `<yellow>`, `<gray>`, `<white>`, `<gold>`, `<aqua>`, `<dark_gray>`
- Formatting: `<bold>`, `<italic>`, `<underlined>`, `<strikethrough>`
- Gradients: `<gradient:red:blue>Text</gradient>`
- Hover: `<hover:show_text:'Tooltip'>Text</hover>`

**Documentation:** https://docs.advntr.dev/minimessage/format.html

---

#### Placeholders

Messages support dynamic placeholders:

| Placeholder | Description | Example Value |
|-------------|-------------|---------------|
| `<prefix>` | Global message prefix | `[Potions]` |
| `<player>` | Target player name | `Steve` |
| `<target>` | Target player name | `Steve` |
| `<effect>` | Potion effect name | `Speed` |
| `<tier>` | Player's tier name | `Premium` |
| `<tier_label>` | Tier display label | `Premium` |
| `<tier_color>` | Tier color code | `<gold>` |
| `<duration>` | Effect duration | `60s` or `Infinite` |
| `<level>` | Effect level | `II`, `V` |
| `<max>` | Maximum allowed value | `600`, `5` |
| `<time>` | Remaining cooldown time | `2m 30s` |
| `<count>` | Number count | `5` |
| `<version>` | Plugin version | `4.3.0` |
| `<latest>` | Latest available version | `4.4.0` |
| `<url>` | Download URL | `https://...` |

---

#### Message Structure

```yaml
# Global prefix
prefix: "<aqua>[<white>Potions<aqua>]<reset>"

# Command messages
commands:
  potionmanager:
    help:
      header:
        - "<aqua>========================="
        - "<aqua><white>Potion Manager Commands<aqua>"
      commands:
        - "<yellow>/potion <white><effect> <gray>[duration] [power]"
    reload:
      success: "<prefix> <green>Success! <gray>Configuration reloaded."

# Potion command messages
potion:
  usage: "<red>Usage: <gray>/potion <yellow><effect> <gray>[duration] [power] [player]"

  errors:
    no_permission_effect: "<red>Permission Denied! <gray>You lack permission for <yellow><effect><gray>."
    player_not_found: "<red>Player Not Found! <gray>Cannot find player: <yellow><player>"

  duration:
    too_long: "<red>Duration Too Long! <gray>Your <yellow><tier> <gray>tier limit is <yellow><max>s<gray>."

  cooldown:
    active: "<prefix> <red>Cooldown Active! <gray>Wait <yellow><time> <gray>before using <aqua><effect> <gray>again."

  applied:
    self: "<green>✓ Applied <gray><effect> <dark_gray>(<white>Level <level><dark_gray>, <white><duration><dark_gray>)"
    other_sender: "<green>✓ Applied <gray><effect> to <yellow><target><gray>!"
```

---

#### Customizing Messages

**Example: Change the prefix**
```yaml
prefix: "<gold>[<yellow>PM<gold>]"
```

**Example: Customize cooldown message**
```yaml
potion:
  cooldown:
    active: "<red>⏰ Slow down! Wait <yellow><time><red> before using <effect> again!"
```

**Example: Multi-line help header**
```yaml
commands:
  potionmanager:
    help:
      header:
        - ""
        - "<gradient:aqua:blue>╔═══════════════════════╗</gradient>"
        - "<gradient:aqua:blue>║  Potion Manager Help  ║</gradient>"
        - "<gradient:aqua:blue>╚═══════════════════════╝</gradient>"
        - ""
```

---

## Additional Files

### cooldowns.yml

**Automatically generated file** that stores active cooldowns.

**Location:** `plugins/PotionManager/cooldowns.yml`

**Structure:**
```yaml
cooldowns:
  player-uuid:
    effect_name:
      tier1: 1703123456789  # Unix timestamp in milliseconds
      tier2: 1703123456789
```

**Notes:**
- Automatically saved on server shutdown
- Automatically loaded on server startup
- Expired cooldowns are automatically cleaned up
- **Do not manually edit** this file unless troubleshooting

---

## Quick Reference

### Power Levels to Roman Numerals

| Amplifier | Level |
|-----------|-------|
| 0 | I |
| 1 | II |
| 2 | III |
| 3 | IV |
| 4 | V |
| 5 | VI |
| 6 | VII |
| 7 | VIII |
| 8 | IX |
| 9 | X |
| 10 | XI |

### Duration Examples

| Value | Result |
|-------|--------|
| `30` | 30 seconds |
| `60` | 1 minute |
| `180` | 3 minutes |
| `600` | 10 minutes |
| `3600` | 1 hour |
| `-1` | Infinite (requires Tier 4 permission) |

### Console Usage

Console bypasses **all** permissions, tier limits, and cooldowns:

```bash
# Console must always specify a target player
potion speed 9999 10 PlayerName

# Infinite duration from console
potion regeneration -1 5 PlayerName
```

---

## Support

For issues, feature requests, or questions:
- GitHub Issues: https://github.com/veteranmina/PotionManager/issues
