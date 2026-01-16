# Custom Dojutsu Lineages Guide

This guide explains how to create custom Sharingan lineages (Mangekyo → EMS → Rinnegan) and Byakugan lineages (Byakugan → Tenseigan → TCM) for **Dynamic Dojutsu**.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Finding Your UUID](#finding-your-uuid)
3. [Custom Sharingan Lineages](#custom-sharingan-lineages)
4. [Custom Byakugan Lineages](#custom-byakugan-lineages)
5. [Custom Ketsuryugan Lineages](#custom-ketsuryugan-lineages)
6. [Available Abilities](#available-abilities)
7. [Creating Textures](#creating-textures)
8. [Example Resource Packs](#example-resource-packs)
9. [Complete Example Config](#complete-example-config)
10. [Admin Commands](#admin-commands)
11. [Troubleshooting](#troubleshooting)

---

## Getting Started

All custom dojutsu are defined in a single JSON file located at:

```
.minecraft/config/shinobiaddon/custom_dojutsu.json
```

If this file doesn't exist, it will be created automatically when the game starts.

### New Unified Structure

The config now uses a **unified lineage system** where each entry defines the complete progression path:

```json
{
  "custom_sharingan": {
    "my_lineage": {
      "display_name": "My Eyes",
      "ms_texture": "...",
      "ms_abilities": ["..."],
      "ems_texture": "...",
      "ems_abilities": ["..."],
      "rinnegan_texture": "...",
      "can_evolve_to_rinnegan": true,
      "susanoo_color": "red"
    }
  },
  "custom_byakugan": { },
  "custom_ketsuryugan": { },
  "custom_ability_names": { }
}
```

**Key Benefit:** One entry = complete eye progression (MS → EMS → Rinnegan all together!)

---

## Finding Your UUID

Every custom lineage requires a player UUID. Here's how to find yours:

### Method 1: In-Game (F3 Debug)
1. Press `F3` in-game
2. Look for your UUID in the debug info
3. Copy the full UUID (format: `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)

### Method 2: Online Tools
- Visit [mcuuid.net](https://mcuuid.net/)
- Enter your Minecraft username
- Copy the UUID (with dashes)

### Method 3: Server Logs
Check your server logs for player UUIDs when players join.

---

## Custom Sharingan Lineages

A Sharingan lineage defines the complete progression: **Mangekyo → Eternal Mangekyo → Rinnegan**

### Basic Sharingan Lineage

```json
{
  "custom_sharingan": {
    "my_sharingan": {
      "display_name": "My Custom Sharingan",
      "player_name": "YourUsername",
      "player_uuid": "your-uuid-here",
      "allow_others": false,
      "description": "My personal Sharingan lineage",
      
      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_example.png",
      "ms_abilities": ["amaterasu", "tsukuyomi"],
      
      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_example.png",
      "ems_abilities": ["amaterasu", "tsukuyomi", "susanoo", "hinokagutsuchi"],
      
      "rinnegan_texture": null,
      "can_evolve_to_rinnegan": true,
      
      "susanoo_color": "red"
    }
  }
}
```

### Sharingan Lineage Fields

| Field | Required | Description |
|-------|----------|-------------|
| `display_name` | Yes | Name shown in tooltips and GUI |
| `player_name` | No | Username for reference |
| `player_uuid` | Yes* | Primary player UUID |
| `player_uuids` | Yes* | List of allowed player UUIDs |
| `allow_others` | No | If `true`, anyone can use this lineage (default: `false`) |
| `description` | No | Description text |
| `ms_texture` | No | Custom Mangekyo texture path |
| `ms_abilities` | No | Abilities available at MS stage |
| `ems_texture` | No | Custom Eternal Mangekyo texture path |
| `ems_abilities` | No | Abilities available at EMS stage |
| `rinnegan_texture` | No | Custom Rinnegan texture (if evolving) |
| `can_evolve_to_rinnegan` | No | Whether EMS can evolve to Rinnegan (default: `true`) |
| `susanoo_color` | No | Susanoo color: `red`, `blue`, `purple`, `gold`, `green`, etc. |

*Use either `player_uuid` OR `player_uuids` (or both)

### Example: Player-Exclusive Lineage

```json
{
  "custom_sharingan": {
    "hikari_eyes": {
      "display_name": "Hikari's Eternal Eyes",
      "player_name": "Hikari",
      "player_uuid": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "allow_others": false,
      
      "ms_texture": "mycustompack:textures/dojutsu/mangekyo_hikari.png",
      "ms_abilities": ["amaterasu", "kamui"],
      
      "ems_texture": "mycustompack:textures/dojutsu/ems_hikari.png",
      "ems_abilities": ["amaterasu", "kamui", "limbo", "kotoamatsukami"],
      
      "rinnegan_texture": "mycustompack:textures/dojutsu/rinnegan_hikari.png",
      "can_evolve_to_rinnegan": true,
      
      "susanoo_color": "gold"
    }
  }
}
```

### Example: Clan/Multi-Player Lineage

```json
{
  "custom_sharingan": {
    "ancient_uchiha": {
      "display_name": "Ancient Uchiha Pattern",
      "player_name": "Clan Founder",
      "player_uuids": [
        "member-1-uuid",
        "member-2-uuid",
        "member-3-uuid"
      ],
      "allow_others": false,
      "description": "Shared among clan members",
      
      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_madara.png",
      "ms_abilities": ["limbo", "coercion"],
      
      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_madara.png",
      "ems_abilities": ["limbo", "coercion", "susanoo"],
      
      "can_evolve_to_rinnegan": true,
      "susanoo_color": "blue"
    }
  }
}
```

### Example: Public/Server Pattern

```json
{
  "custom_sharingan": {
    "server_pattern": {
      "display_name": "Server Sharingan",
      "player_name": "Server",
      "player_uuid": "admin-uuid",
      "allow_others": true,
      "description": "Anyone can be assigned this pattern!",
      
      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_shisui.png",
      "ms_abilities": ["kotoamatsukami"],
      
      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_shisui.png",
      "ems_abilities": ["kotoamatsukami", "shackling_stakes"],
      
      "can_evolve_to_rinnegan": false,
      "susanoo_color": "green"
    }
  }
}
```

---

## Custom Byakugan Lineages

A Byakugan lineage defines: **Byakugan → Tenseigan → Tenseigan Chakra Mode**

### Basic Byakugan Lineage

```json
{
  "custom_byakugan": {
    "my_tenseigan": {
      "display_name": "My Celestial Eyes",
      "player_name": "YourUsername",
      "player_uuid": "your-uuid-here",
      "allow_others": false,
      "description": "My custom Tenseigan lineage",
      
      "tenseigan_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_example.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png"
    }
  }
}
```

### Byakugan Lineage Fields

| Field | Required | Description |
|-------|----------|-------------|
| `display_name` | Yes | Name shown in tooltips |
| `player_name` | No | Username for reference |
| `player_uuid` | Yes* | Primary player UUID |
| `player_uuids` | Yes* | List of allowed player UUIDs |
| `allow_others` | No | If `true`, anyone can use (default: `false`) |
| `description` | No | Description text |
| `tenseigan_texture` | No | Custom Tenseigan eye texture |
| `tcm_texture` | No | Custom Tenseigan Chakra Mode texture |

---

## Custom Ketsuryugan Lineages

Ketsuryugan lineages define custom blood dragon eye patterns.

### Basic Ketsuryugan Lineage

```json
{
  "custom_ketsuryugan": {
    "my_ketsuryugan": {
      "display_name": "My Blood Eyes",
      "player_name": "YourUsername",
      "player_uuid": "your-uuid-here",
      "allow_others": false,
      
      "ketsuryugan_texture": null,
      "abilities": ["exploding_human", "blood_dragon"]
    }
  }
}
```

---

## Available Abilities

### Mangekyo/EMS Abilities

| Ability ID | Description | Key     |
|------------|-------------|---------|
| `amaterasu` | Black flames that burn anything | R       |
| `tsukuyomi` | Powerful genjutsu | G       |
| `kamui` | Space-time manipulation | R/G     |
| `limbo` | Shadow clones in limbo dimension | R       |
| `kotoamatsukami` | Ultimate genjutsu mind control | R       |
| `amenotejikara` | Instant teleportation swap | R       |
| `hinokagutsuchi` | Flame control/shaping | G       |
| `bishamonten` | Fugaku's unique ability | R       |
| `raijin` | Lightning-based ability | R       |
| `jikan_modoshi` | Time reversal | R       |
| `yachihoko` | Weapon manifestation | G       |
| `kuroyume` | Dark dream genjutsu | R       |
| `mirage_crow` | Crow clone illusions | G       |
| `coercion` | Fear-inducing genjutsu | G       |
| `mirror_heaven_earth` | Genjutsu reflection | G       |
| `shackling_stakes` | Binding technique | V       |
| `izanagi` | Reality rewriting (costs eye) | Special |
| `izanami` | Infinite loop genjutsu (costs eye) | Special |
| `susanoo` | Giant chakra avatar | F       |

### Susanoo Colors

Available colors for `susanoo_color`:
- `red`, `blue`, `green`, `purple`, `orange`
- `yellow`, `gold`, `black`, `white`, `pink`

---

## Creating Textures

### Texture Requirements

| Property | Requirement |
|----------|-------------|
| Format | PNG with transparency |
| Size | 2048x512 pixels (standard eye format) |
| Location | Inside a resource pack |

### Two Options for Resource Packs

**Option 1: Use Mod's Namespace** (Recommended)
```
MyPack/
├── pack.mcmeta
└── assets/
    └── shinobiaddon/
        └── textures/
            └── dynamic/
                ├── ms/
                │   └── mangekyo_example.png
                ├── ems/
                │   └── ems_example.png
                └── tenseigan/
                    └── custom/
                        ├── tenseigan_example.png
                        └── tenseigan_example_tcm.png
```

Config texture path: `"shinobiaddon:textures/dynamic/ems/ems_example.png"`

**Option 2: Use Custom Namespace**
```
MyPack/
├── pack.mcmeta
└── assets/
    └── mycustompack/
        └── textures/
            └── dojutsu/
                ├── mangekyo_example.png
                ├── ems_example.png
                └── tenseigan_example.png
```

Config texture path: `"mycustompack:textures/dojutsu/ems_example.png"`

### pack.mcmeta

```json
{
  "pack": {
    "pack_format": 3,
    "description": "My Custom Dojutsu Textures"
  }
}
```

---

## Example Resource Packs

Download example resource packs from the GitHub:

### Option 1: Mod Namespace Structure
**[examplepack_option_1.rar](https://github.com/...)**

Uses `shinobiaddon:textures/dynamic/...` paths:
- `shinobiaddon/textures/dynamic/ms/mangekyo_example.png`
- `shinobiaddon/textures/dynamic/ems/ems_example.png`
- `shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example.png`
- `shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png`

### Option 2: Custom Namespace Structure
**[examplepack_option_2.rar](https://github.com/...)**

Uses `mycustompack:textures/dojutsu/...` paths:
- `mycustompack/textures/dojutsu/mangekyo_example.png`
- `mycustompack/textures/dojutsu/ems_example.png`
- `mycustompack/textures/dojutsu/tenseigan_example.png`

### Using Built-in Textures

You can also use the mod's built-in textures without a resource pack:

**MS Textures:**
- `shinobiaddon:textures/dynamic/ms/mangekyo_itachi.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_sasuke.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_madara.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_obito.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_shisui.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_izuna.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_indra.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_fugaku.png`

**EMS Textures:**
- `shinobiaddon:textures/dynamic/ems/ems_itachi.png`
- `shinobiaddon:textures/dynamic/ems/ems_sasuke.png`
- `shinobiaddon:textures/dynamic/ems/ems_madara.png`
- `shinobiaddon:textures/dynamic/ems/ems_indra.png`

**Tenseigan Textures:**
- `shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png`
- `shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png`

---

## Complete Example Config

Here's a full `custom_dojutsu.json` example:

```json
{
  "custom_sharingan": {
    "example_sharingan": {
      "display_name": "Example Sharingan",
      "player_name": "YourUsername",
      "player_uuid": "12345678-1234-1234-1234-123456789abc",
      "allow_others": false,
      "description": "An example lineage - edit this!",
      
      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_example.png",
      "ms_abilities": ["amaterasu", "tsukuyomi"],
      
      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_example.png",
      "ems_abilities": ["amaterasu", "tsukuyomi", "hinokagutsuchi", "susanoo"],
      
      "rinnegan_texture": null,
      "can_evolve_to_rinnegan": true,
      
      "susanoo_color": "red"
    },
    
    "clan_pattern": {
      "display_name": "Uchiha Clan Eyes",
      "player_uuids": [
        "member-1-uuid",
        "member-2-uuid"
      ],
      "allow_others": false,
      
      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_madara.png",
      "ms_abilities": ["limbo", "coercion"],
      
      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_madara.png",
      "ems_abilities": ["limbo", "coercion", "susanoo"],
      
      "can_evolve_to_rinnegan": true,
      "susanoo_color": "blue"
    }
  },
  
  "custom_byakugan": {
    "example_byakugan": {
      "display_name": "Example Tenseigan",
      "player_name": "YourUsername",
      "player_uuid": "12345678-1234-1234-1234-123456789abc",
      "allow_others": false,
      
      "tenseigan_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_example.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png"
    }
  },
  
  "custom_ketsuryugan": {
    "example_ketsuryugan": {
      "display_name": "Example Ketsuryugan",
      "player_name": "YourUsername",
      "player_uuid": "12345678-1234-1234-1234-123456789abc",
      "allow_others": false,
      
      "ketsuryugan_texture": null,
      "abilities": ["exploding_human", "blood_dragon"]
    }
  },
  
  "custom_ability_names": {},
  
  "_comment": "Custom Dojutsu Lineages - Define complete eye progressions here!",
  "_sharingan_help": "Each sharingan entry defines MS -> EMS -> Rinnegan progression",
  "_byakugan_help": "Each byakugan entry defines Byakugan -> Tenseigan -> TCM progression"
}
```

---

## Admin Commands

### Custom Dojutsu Commands

```bash
# List all custom lineages
/dojutsu custom list
/dojutsu custom list sharingan
/dojutsu custom list byakugan
/dojutsu custom list ketsuryugan

# View lineage details
/dojutsu custom info <lineage_id>

# Assign lineage to player
/dojutsu custom assign <player> <lineage_id>

# Remove lineage from player
/dojutsu custom remove <player>

# Show what lineages a player can use
/dojutsu custom available <player>

# Reload config
/dojutsu reload
```

---

## Troubleshooting

### Lineage Not Loading

1. **Check JSON syntax:** Use [jsonlint.com](https://jsonlint.com/) to validate
2. **Check console:** Look for `[CustomDojutsu]` messages on startup
3. **Verify UUID format:** Must include dashes (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)

### Texture Not Showing

1. **Check path format:** `namespace:textures/path/file.png`
2. **Check resource pack:** Make sure it's enabled in-game
3. **Check folder structure:** Must be inside `assets/namespace/`
4. **Check file format:** Must be PNG, 2048x512 pixels

### Abilities Not Working

1. **Check spelling:** Ability IDs are lowercase
2. **Check array format:** Must be `["ability1", "ability2"]`
3. **Check form:** MS abilities need MS form, EMS abilities need EMS form

### Reload Without Restart

```bash
/dojutsu reload
```

### Check What Loaded

```bash
/dojutsu custom list
/dojutsu custom info <id>
```

---

## Migration from Old Config

If you have an old config with `ms_patterns`, `ems_patterns`, and `tenseigan_patterns`, the mod will still read them for backwards compatibility. However, we recommend migrating to the new unified format.

**Old format:**
```json
{
  "ms_patterns": { "my_ms": { ... } },
  "ems_patterns": { "my_ems": { ... } },
  "tenseigan_patterns": { "my_tenseigan": { ... } }
}
```

**New format:**
```json
{
  "custom_sharingan": { "my_lineage": { /* MS + EMS + Rinnegan all in one */ } },
  "custom_byakugan": { "my_lineage": { /* Tenseigan + TCM in one */ } }
}
```

---

## Tips & Best Practices

1. **Start simple:** Create one lineage first and test it
2. **Backup your config:** Keep a copy before making changes
3. **Use unique IDs:** Lineage IDs should be lowercase with underscores (`my_lineage`)
4. **Test with built-in textures first:** Then create custom ones
5. **Balance abilities:** Don't give one lineage all the best abilities
6. **Use `allow_others: true`** for server-wide patterns that admins can assign

---

## Need Help?

- Check the console for `[CustomDojutsu]` error messages
- Verify your JSON syntax at [jsonlint.com](https://jsonlint.com/)
- Make sure UUIDs are correct (with dashes)
- Ensure resource pack is enabled if using custom textures
- Download the example packs from GitHub as templates

Happy creating! 🔴⚫