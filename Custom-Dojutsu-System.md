# Custom Dojutsu Lineages Guide

This guide explains how to create custom Sharingan lineages (Tomoe → Mangekyo → EMS → Rinnegan / Rinne-Tomoe / Rinne Sharingan) and Byakugan lineages (Byakugan → Tenseigan → TCM) for **Dynamic Dojutsu**.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Finding Your UUID](#finding-your-uuid)
3. [Custom Sharingan Lineages](#custom-sharingan-lineages)
4. [Rinnegan Progression](#rinnegan-progression)
5. [Custom Byakugan Lineages](#custom-byakugan-lineages)
6. [Custom Ketsuryugan Lineages](#custom-ketsuryugan-lineages)
7. [Available Abilities](#available-abilities)
8. [Creating Textures](#creating-textures)
9. [Example Resource Packs](#example-resource-packs)
10. [Complete Example Config](#complete-example-config)
11. [Admin Commands](#admin-commands)
12. [Troubleshooting](#troubleshooting)

---

## Getting Started

All custom dojutsu are defined in a single JSON file located at:

```
.minecraft/config/shinobiaddon/Custom_Dojutsu.json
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
      "rinne_tomoe_texture": "...",
      "rinne_sharingan_texture": "...",
      "can_evolve_to_rinnegan": true,
      "susanoo_color": "red"
    }
  },
  "custom_byakugan": { },
  "custom_ketsuryugan": { },
  "custom_ability_names": { }
}
```

**Key Benefit:** One entry = complete eye progression (Tomoe → MS → EMS → Rinnegan all together!)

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

A Sharingan lineage defines the complete progression: **Tomoe → Mangekyo → Eternal Mangekyo → Rinnegan / Rinne-Tomoe / Rinne Sharingan**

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

      "tomoe_1_texture": "",
      "tomoe_2_texture": "",
      "tomoe_3_texture": "",

      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_example.png",
      "ms_abilities": ["amaterasu", "tsukuyomi"],

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_example.png",
      "ems_abilities": ["amaterasu", "tsukuyomi", "susanoo", "hinokagutsuchi"],

      "rinnegan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnegan_activated.png",
      "rinne_tomoe_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_example.png",
      "rinne_sharingan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinne_sharingan.png",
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
| `tomoe_1_texture` | No | Custom 1-Tomoe Sharingan texture (leave `""` for default) |
| `tomoe_2_texture` | No | Custom 2-Tomoe Sharingan texture (leave `""` for default) |
| `tomoe_3_texture` | No | Custom 3-Tomoe Sharingan texture (leave `""` for default) |
| `ms_texture` | No | Custom Mangekyo Sharingan texture path |
| `ms_abilities` | No | Abilities available at MS stage |
| `ems_texture` | No | Custom Eternal Mangekyo Sharingan texture path |
| `ems_abilities` | No | Abilities available at EMS stage |
| `rinnegan_texture` | No | Custom **pure Rinnegan** texture (both eyes become Rinnegan) |
| `rinne_tomoe_texture` | No | Custom **Rinne-Tomoe** texture (one Rinnegan + one EMS eye, pattern-specific) |
| `rinne_sharingan_texture` | No | Custom **Rinne Sharingan** texture (nine-tomoe forehead eye from Ten Tails / Chakra Fruit) |
| `can_evolve_to_rinnegan` | No | Whether EMS can evolve to Rinnegan (default: `true`) |
| `susanoo_color` | No | Susanoo color: `red`, `blue`, `purple`, `gold`, `green`, etc. |

*Use either `player_uuid` OR `player_uuids` (or both)

---

## Rinnegan Progression

There are **three separate Rinnegan-tier forms**, each with its own texture field. These are NOT interchangeable — they represent different eyes and different progression paths.

### The Three Rinnegan Forms

| Form | JSON Field | Description | How to Obtain |
|------|-----------|-------------|---------------|
| **Pure Rinnegan** | `rinnegan_texture` | Both eyes become Rinnegan (concentric circle pattern) | EMS evolution via near-death or Hashirama cells |
| **Rinne-Tomoe** | `rinne_tomoe_texture` | One Rinnegan eye + one EMS eye (pattern-specific, shows your MS design inside the Rinnegan rings) | EMS evolution (pattern must support it) |
| **Rinne Sharingan** | `rinne_sharingan_texture` | Nine-tomoe forehead third eye (the divine eye) | Ten Tails jinchuriki status or Chakra Fruit consumption |

### Important Notes

- **Pure Rinnegan** and **Rinne-Tomoe** are mutually exclusive evolution paths from EMS. A lineage can only evolve to one or the other based on the MS pattern.
- **Rinne Sharingan** is a further evolution beyond Rinnegan (not Rinne-Tomoe). It requires Ten Tails or Chakra Fruit.
- Each form needs its **own texture**. If you don't provide a texture for a form, the default built-in texture will be used.
- Custom patterns (not built-in) can only evolve to **pure Rinnegan**, not Rinne-Tomoe, unless they are in the supported pattern list.

### Built-in Rinne-Tomoe Patterns

These built-in MS patterns have Rinne-Tomoe textures included:

`itachi`, `sasuke`, `madara`, `obito`, `shisui`, `fugaku`, `indra`, `naka`, `nanashi`, `naori`, `izuna`, `baru`, `rai`

### Example: Lineage with Full Rinnegan Progression

```json
{
  "custom_sharingan": {
    "sage_lineage": {
      "display_name": "Sage of Six Paths Lineage",
      "player_uuid": "your-uuid-here",
      "allow_others": false,

      "ms_texture": "mycustompack:textures/dojutsu/ms_sage.png",
      "ms_abilities": ["amaterasu", "limbo"],

      "ems_texture": "mycustompack:textures/dojutsu/ems_sage.png",
      "ems_abilities": ["amaterasu", "limbo", "susanoo"],

      "rinnegan_texture": "mycustompack:textures/dojutsu/rinnegan_sage.png",
      "rinne_tomoe_texture": "mycustompack:textures/dojutsu/rinnetomoe_sage.png",
      "rinne_sharingan_texture": "mycustompack:textures/dojutsu/rinnesharingan_sage.png",
      "can_evolve_to_rinnegan": true,

      "susanoo_color": "purple"
    }
  }
}
```

---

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
      "rinne_tomoe_texture": "mycustompack:textures/dojutsu/rinnetomoe_hikari.png",
      "rinne_sharingan_texture": "",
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

      "rinnegan_texture": "",
      "rinne_tomoe_texture": "",
      "rinne_sharingan_texture": "",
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
      "ms_abilities": ["kotoamatsukami", "tsukuyomi"],

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_shisui.png",
      "ems_abilities": ["kotoamatsukami", "tsukuyomi", "susanoo"],

      "rinnegan_texture": "",
      "rinne_tomoe_texture": "",
      "rinne_sharingan_texture": "",
      "can_evolve_to_rinnegan": false,

      "susanoo_color": "green"
    }
  }
}
```

---

## Custom Byakugan Lineages

A Byakugan lineage defines: **Byakugan → Tenseigan → Tenseigan Chakra Mode (TCM)**

### Basic Byakugan Lineage

```json
{
  "custom_byakugan": {
    "my_byakugan": {
      "display_name": "My Custom Byakugan",
      "player_name": "YourUsername",
      "player_uuid": "your-uuid-here",
      "allow_others": false,

      "byakugan_texture": "",
      "tenseigan_texture": "shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png",
      "tcm_armor_texture": "",
      "tcm_particle_color": ""
    }
  }
}
```

### Byakugan Lineage Fields

| Field | Required | Description |
|-------|----------|-------------|
| `display_name` | Yes | Name shown in tooltips |
| `player_uuid` | Yes* | Primary player UUID |
| `player_uuids` | Yes* | List of allowed UUIDs |
| `allow_others` | No | If `true`, anyone can use (default: `false`) |
| `byakugan_texture` | No | Custom Byakugan eye texture (leave `""` for default) |
| `tenseigan_texture` | No | Custom Tenseigan eye texture |
| `tcm_texture` | No | Custom TCM eye texture |
| `tcm_armor_texture` | No | Custom TCM robe/armor texture path |
| `tcm_particle_color` | No | Hex color for TCM particles (e.g. `"FF6B6B"`) |

---

## Custom Ketsuryugan Lineages

### Basic Ketsuryugan Lineage

```json
{
  "custom_ketsuryugan": {
    "my_ketsuryugan": {
      "display_name": "My Custom Ketsuryugan",
      "player_uuid": "your-uuid-here",
      "allow_others": false,

      "ketsuryugan_texture": "",
      "abilities": ["exploding_human", "blood_dragon"]
    }
  }
}
```

### Ketsuryugan Lineage Fields

| Field | Required | Description |
|-------|----------|-------------|
| `display_name` | Yes | Name shown in tooltips |
| `player_uuid` | Yes* | Primary player UUID |
| `player_uuids` | Yes* | List of allowed UUIDs |
| `allow_others` | No | If `true`, anyone can use (default: `false`) |
| `ketsuryugan_texture` | No | Custom eye texture (leave `""` for default) |
| `abilities` | No | List of Ketsuryugan abilities |

---

## Available Abilities

### Mangekyo Sharingan Abilities

| Ability ID | Description | Notable Users |
|------------|-------------|---------------|
| `amaterasu` | Inextinguishable black flames | Itachi, Sasuke |
| `tsukuyomi` | Powerful genjutsu illusion | Itachi |
| `kamui` | Space-time teleportation | Obito |
| `limbo` | Shadow clones in Limbo dimension | Madara |
| `kotoamatsukami` | Ultimate genjutsu mind control | Shisui |
| `amenotejikara` | Instant position swap | Sasuke (Rinnegan) |
| `hinokagutsuchi` | Amaterasu flame shape manipulation | Sasuke, Indra |
| `bishamonten` | Protective barrier technique | Naka |
| `raijin` | Lightning enhancement jutsu | Rai |
| `jikan_modoshi` | Time reversal technique | Baru |
| `yachihoko` | Sacred spear projection | Nanashi |
| `kuroyume` | Dark dream genjutsu | Custom |
| `mirage_crow` | Crow-based illusion technique | Custom |
| `coercion` | Mental domination technique | Madara |
| `mirror_heaven_earth` | Genjutsu reflection | Naori |
| `shackling_stakes` | Binding technique | Fugaku |
| `izanagi` | Reality-warping forbidden jutsu (costs one eye) | Forbidden |
| `izanami` | Destiny loop forbidden jutsu (costs one eye) | Forbidden |
| `susanoo` | Giant chakra avatar (**required for custom lineages to use Susanoo!**) | All MS users |

> **Important:** Built-in patterns (itachi, sasuke, etc.) always have Susanoo access. Custom lineages **must** include `"susanoo"` in their `ems_abilities` list or they won't be able to manifest Susanoo!

### Ketsuryugan Abilities

| Ability ID | Description |
|------------|-------------|
| `exploding_human` | Turn targets into living bombs |
| `blood_dragon` | Summon blood-based dragon constructs |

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
                ├── rinnegan/
                │   ├── rinnegan_example.png
                │   ├── rinnetomoe_example.png
                │   └── rinne_sharingan_example.png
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
                ├── rinnegan_example.png
                ├── rinnetomoe_example.png
                ├── rinne_sharingan_example.png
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
**[examplepack_option_1.rar](https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_1)**

Uses `shinobiaddon:textures/dynamic/...` paths:
- `shinobiaddon/textures/dynamic/ms/mangekyo_example.png`
- `shinobiaddon/textures/dynamic/ems/ems_example.png`
- `shinobiaddon/textures/dynamic/rinnegan/rinnegan_example.png`
- `shinobiaddon/textures/dynamic/rinnegan/rinnetomoe_example.png`
- `shinobiaddon/textures/dynamic/rinnegan/rinne_sharingan_example.png`
- `shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example.png`
- `shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png`

### Option 2: Custom Namespace Structure
**[examplepack_option_2.rar](https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_2)**

Uses `mycustompack:textures/dojutsu/...` paths:
- `mycustompack/textures/dojutsu/mangekyo_example.png`
- `mycustompack/textures/dojutsu/ems_example.png`
- `mycustompack/textures/dojutsu/rinnegan_example.png`
- `mycustompack/textures/dojutsu/rinnetomoe_example.png`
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

**Rinnegan Textures:**
- `shinobiaddon:textures/dynamic/rinnegan/rinnegan_activated.png`
- `shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_itachi.png`
- `shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_sasuke.png`
- `shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_madara.png`
- `shinobiaddon:textures/dynamic/rinnegan/rinne_sharingan.png`

**Tenseigan Textures:**
- `shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png`
- `shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png`

---

## Complete Example Config

Here's a full `Custom_Dojutsu.json` example:

```json
{
  "custom_sharingan": {
    "example_sharingan": {
      "display_name": "Example Sharingan",
      "player_name": "YourUsername",
      "player_uuid": "12345678-1234-1234-1234-123456789abc",
      "allow_others": false,
      "description": "An example lineage - edit this!",

      "tomoe_1_texture": "",
      "tomoe_2_texture": "",
      "tomoe_3_texture": "",

      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_example.png",
      "ms_abilities": ["amaterasu", "tsukuyomi"],

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_example.png",
      "ems_abilities": ["amaterasu", "tsukuyomi", "hinokagutsuchi", "susanoo"],

      "rinnegan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnegan_activated.png",
      "rinne_tomoe_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_itachi.png",
      "rinne_sharingan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinne_sharingan.png",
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

      "rinnegan_texture": "",
      "rinne_tomoe_texture": "",
      "rinne_sharingan_texture": "",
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

      "byakugan_texture": "",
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

      "ketsuryugan_texture": "",
      "abilities": ["exploding_human", "blood_dragon"]
    }
  },

  "custom_ability_names": {},

  "_comment": "Custom Dojutsu Lineages - Define complete eye progressions here!",
  "_sharingan_help": "Each sharingan entry defines the full progression: Tomoe -> MS -> EMS -> Rinnegan / Rinne-Tomoe / Rinne Sharingan",
  "_byakugan_help": "Each byakugan entry defines Byakugan -> Tenseigan -> TCM progression",
  "_rinnegan_help": "rinnegan_texture = Pure Rinnegan (both eyes). rinne_tomoe_texture = Rinne-Tomoe (one Rinnegan + one EMS, unique per MS pattern). rinne_sharingan_texture = Rinne Sharingan (nine-tomoe forehead eye from Ten Tails/Chakra Fruit). All three are separate forms."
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

### Rinnegan Textures Not Working

1. **Make sure you're using the right field:** `rinnegan_texture` is NOT the same as `rinne_tomoe_texture` or `rinne_sharingan_texture` — they are three separate forms!
2. **Check evolution path:** Custom patterns can only evolve to pure Rinnegan, not Rinne-Tomoe (unless the pattern is in the supported list)
3. **Rinne Sharingan** requires Ten Tails jinchuriki status or Chakra Fruit — it won't activate just from having EMS/Rinnegan

### Abilities Not Working

1. **Check spelling:** Ability IDs are lowercase
2. **Check array format:** Must be `["ability1", "ability2"]`
3. **Check form:** MS abilities need MS form, EMS abilities need EMS form
4. **Susanoo:** Custom lineages MUST include `"susanoo"` in `ems_abilities` to use Susanoo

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
7. **Use empty strings `""` instead of `null`** for texture fields you want to leave as default — this keeps the field visible in the JSON for future editing

---

## Need Help?

- Check the console for `[CustomDojutsu]` error messages
- Verify your JSON syntax at [jsonlint.com](https://jsonlint.com/)
- Make sure UUIDs are correct (with dashes)
- Ensure resource pack is enabled if using custom textures
- Download the example packs from GitHub as templates

Happy creating! 🔴⚫