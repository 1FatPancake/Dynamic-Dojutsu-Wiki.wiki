# Custom Dojutsu Patterns Guide

This guide explains how to create custom Mangekyo Sharingan, Eternal Mangekyo Sharingan, and Tenseigan patterns for **Shinobi Additions**.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Finding Your UUID](#finding-your-uuid)
3. [Custom Mangekyo Sharingan (MS)](#custom-mangekyo-sharingan-ms)
4. [Custom Eternal Mangekyo Sharingan (EMS)](#custom-eternal-mangekyo-sharingan-ems)
5. [Custom Tenseigan](#custom-tenseigan)
6. [Available Abilities](#available-abilities)
7. [Creating Textures](#creating-textures)
8. [Complete Example Config](#complete-example-config)
9. [Troubleshooting](#troubleshooting)

---

## Getting Started

All custom patterns are defined in a single JSON file located at:

```
.minecraft/config/shinobiaddon/custom_dojutsu.json
```

If this file doesn't exist, it will be created automatically when the game starts.

### Basic Structure

```json
{
   "ms_patterns": { },
   "ems_patterns": { },
   "tenseigan_patterns": { },
   "custom_ability_names": { }
}
```

---

## Finding Your UUID

Every custom pattern requires a player UUID. Here's how to find yours:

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

## Custom Mangekyo Sharingan (MS)

Custom MS patterns are awakened through trauma events and can evolve to EMS.

### Basic MS Pattern

```json
{
   "ms_patterns": {
      "my_mangekyo": {
         "display_name": "My Custom Mangekyo",
         "texture": "shinobiaddon:textures/dynamic/ms/mangekyo_custom.png",
         "abilities": ["amaterasu", "tsukuyomi"],
         "player_uuids": ["your-uuid-here"],
         "can_evolve_to_ems": true,
         "can_evolve_to_rinnegan": false
      }
   }
}
```

### MS Pattern Fields

| Field | Required | Description |
|-------|----------|-------------|
| `display_name` | Yes | Name shown in tooltips and GUI |
| `texture` | Yes | Path to your MS texture |
| `abilities` | Yes | List of abilities (R, G, V keys) |
| `player_uuids` | Yes | List of player UUIDs who can awaken this |
| `can_evolve_to_ems` | No | Whether this can become EMS (default: `true`) |
| `can_evolve_to_rinnegan` | No | Whether this can become Rinnegan (default: `false`) |
| `ems_texture` | No | Custom EMS texture when evolved |
| `susanoo_color` | No | Custom Susanoo color (e.g., `"purple"`) |

### MS Example: Player-Exclusive Pattern

This pattern can ONLY be awakened by the specified player:

```json
{
   "ms_patterns": {
      "hikari_mangekyo": {
         "display_name": "Hikari's Mangekyo",
         "texture": "shinobiaddon:textures/dynamic/ms/mangekyo_hikari.png",
         "abilities": ["amaterasu", "kamui", "izanagi"],
         "player_uuids": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"],
         "can_evolve_to_ems": true,
         "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_hikari.png"
      }
   }
}
```

### MS Example: Multi-Player Pattern

Multiple players can awaken this pattern:

```json
{
   "ms_patterns": {
      "clan_mangekyo": {
         "display_name": "Uchiha Clan Mangekyo",
         "texture": "shinobiaddon:textures/dynamic/ms/mangekyo_clan.png",
         "abilities": ["hinokagutsuchi", "coercion"],
         "player_uuids": [
            "uuid-player-1",
            "uuid-player-2",
            "uuid-player-3"
         ],
         "can_evolve_to_ems": true
      }
   }
}
```

---

## Custom Eternal Mangekyo Sharingan (EMS)

EMS patterns provide unique abilities and textures for players who have evolved past regular MS.

### Basic EMS Pattern

EMS patterns require BOTH new-style AND legacy fields for full compatibility:

```json
{
  "ems_patterns": {
    "my_ems": {
      "display_name": "My Eternal Mangekyo",
      "texture": "shinobiaddon:textures/dynamic/ems/ems_custom.png",
      "abilities": ["amenotejikara", "limbo", "amaterasu", "susanoo"],
      "player_uuids": ["your-uuid-here"],
      "can_evolve_to_rinnegan": true,
      "susanoo_color": "purple",
      "player_name": "YourUsername",
      "player_uuid": "your-uuid-here",
      "texture_path": "shinobiaddon:textures/dynamic/ems/ems_custom.png",
      "rinnegan_texture": null,
      "pattern_name": "My Eternal Mangekyo",
      "description": "My custom EMS",
      "allow_others": false
    }
  }
}
```

### EMS Pattern Fields

**New-style fields:**
| Field | Required | Description |
|-------|----------|-------------|
| `display_name` | Yes | Name shown in tooltips |
| `texture` | Yes | Path to your EMS texture |
| `abilities` | Yes | List of abilities (R, G, V, C keys) |
| `player_uuids` | Yes | List of player UUIDs who can use this |
| `can_evolve_to_rinnegan` | No | Whether this can become Rinnegan (default: `true`) |
| `susanoo_color` | No | Custom Susanoo color |

**Legacy fields (also required for handler compatibility):**
| Field | Required | Description |
|-------|----------|-------------|
| `player_name` | Yes | Player's username |
| `player_uuid` | Yes | Single player UUID (same as first in `player_uuids`) |
| `texture_path` | Yes | Same as `texture` |
| `rinnegan_texture` | No | Custom Rinnegan texture when evolved |
| `pattern_name` | Yes | Same as `display_name` |
| `description` | No | Description text |
| `allow_others` | No | Allow non-listed players to use if assigned (default: `false`) |

### EMS Example: Full Featured

```json
{
  "ems_patterns": {
    "legendary_ems": {
      "display_name": "Legendary Eternal Eyes",
      "texture": "shinobiaddon:textures/dynamic/ems/ems_legendary.png",
      "abilities": ["amenotejikara", "limbo", "kotoamatsukami", "kamui"],
      "player_uuids": ["owner-uuid-here"],
      "can_evolve_to_rinnegan": true,
      "susanoo_color": "gold",
      "player_name": "LegendaryPlayer",
      "player_uuid": "owner-uuid-here",
      "texture_path": "shinobiaddon:textures/dynamic/ems/ems_legendary.png",
      "rinnegan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnegan_legendary.png",
      "pattern_name": "Legendary Eternal Eyes",
      "description": "The most powerful eyes",
      "allow_others": false
    }
  }
}
```

### EMS Example: Shareable Pattern

This pattern can be assigned to other players by admins:

```json
{
  "ems_patterns": {
    "shared_ems": {
      "display_name": "Ancient Uchiha Eyes",
      "texture": "shinobiaddon:textures/dynamic/ems/ems_ancient.png",
      "abilities": ["tsukuyomi", "amaterasu", "mirror_heaven_earth"],
      "player_uuids": ["creator-uuid"],
      "can_evolve_to_rinnegan": true,
      "player_name": "CreatorName",
      "player_uuid": "creator-uuid",
      "texture_path": "shinobiaddon:textures/dynamic/ems/ems_ancient.png",
      "pattern_name": "Ancient Uchiha Eyes",
      "description": "An ancient shareable pattern",
      "allow_others": true
    }
  }
}
```

---

## Custom Tenseigan

Tenseigan patterns work similarly to EMS patterns but for Byakugan evolution.

### Basic Tenseigan Pattern

Tenseigan patterns require BOTH new-style AND legacy fields for full compatibility:

```json
{
  "tenseigan_patterns": {
    "my_tenseigan": {
      "display_name": "My Celestial Eyes",
      "texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_custom.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_custom_tcm.png",
      "player_uuids": ["your-uuid-here"],
      "player_name": "YourUsername",
      "player_uuid": "your-uuid-here",
      "texture_path": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_custom.png",
      "pattern_name": "My Celestial Eyes",
      "description": "My custom Tenseigan",
      "allow_others": false
    }
  }
}
```

### Tenseigan Pattern Fields

**New-style fields:**
| Field | Required | Description |
|-------|----------|-------------|
| `display_name` | Yes | Name shown in tooltips |
| `texture` | Yes | Path to your Tenseigan texture |
| `tcm_texture` | No | Texture for Tenseigan Chakra Mode |
| `player_uuids` | Yes | List of player UUIDs |

**Legacy fields (also required for handler compatibility):**
| Field | Required | Description |
|-------|----------|-------------|
| `player_name` | Yes | Player's username |
| `player_uuid` | Yes | Single player UUID (same as first in `player_uuids`) |
| `texture_path` | Yes | Same as `texture` |
| `pattern_name` | Yes | Same as `display_name` |
| `description` | No | Description text |
| `allow_others` | No | Allow sharing (default: `false`) |

### Tenseigan Example: With TCM

```json
{
  "tenseigan_patterns": {
    "celestial_eyes": {
      "display_name": "Celestial Divine Eyes",
      "texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_celestial.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_celestial_tcm.png",
      "player_uuids": ["uuid-here"],
      "player_name": "CelestialPlayer",
      "player_uuid": "uuid-here",
      "texture_path": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_celestial.png",
      "pattern_name": "Celestial Divine Eyes",
      "description": "Divine celestial eyes",
      "allow_others": true
    }
  }
}
```

---

## Available Abilities

Use these ability IDs in your `abilities` arrays:

### Combat Abilities
| ID | Name | Description |
|----|------|-------------|
| `amaterasu` | Amaterasu | Black flames that burn anything |
| `hinokagutsuchi` | Hinokagutsuchi | Shape and control Amaterasu flames |
| `tsukuyomi` | Tsukuyomi | Powerful time-distorting genjutsu |
| `kamui` | Kamui | Intangibility and teleportation |
| `kamui_snipe` | Kamui Snipe | Long-range Kamui attack |
| `limbo` | Limbo | Create invisible shadow clones |
| `amenotejikara` | Amenotejikara | Instant position swap |
| `kotoamatsukami` | Kotoamatsukami | Ultimate mind control |
| `bishamonten` | Bishamonten | Fugaku's unique ability |
| `raijin` | Raijin Kosen | Lightning beam attack |
| `jikan_modoshi` | Jikan Modoshi | Time reversal technique |
| `yachihoko` | Yachihoko | Spear projection ability |

### Genjutsu Abilities
| ID | Name | Description |
|----|------|-------------|
| `mirage_crow` | Mirage Crows | Crow-based genjutsu |
| `coercion` | Coercion | Force compliance genjutsu |
| `mirror_heaven_earth` | Mirror Heaven Earth | Reverse genjutsu |
| `shackling_stakes` | Shackling Stakes | Immobilization genjutsu |
| `kuroyume` | Kuroyume | Dark dream genjutsu |

### Forbidden Techniques
| ID | Name | Description |
|----|------|-------------|
| `izanagi` | Izanagi | Rewrite reality (costs an eye) |
| `izanami` | Izanami | Trap in infinite loop |

### Universal (Auto-included)
| ID | Name | Description |
|----|------|-------------|
| `susanoo` | Susanoo | Giant chakra avatar |
| `yasaka_magatama` | Yasaka Magatama | Susanoo projectile attack |

### Ability Slot Layout

```
R Key = abilities[0] (Primary)
G Key = abilities[1] (Secondary)
V Key = abilities[2] (Tertiary/Forbidden)
C Key = abilities[3] (Special - EMS only)
F Key = Susanoo (always available for MS/EMS)
```

---

## Creating Textures

### Where Do Textures Go?

Custom textures go in a **resource pack**, not inside the mod. The texture path in your config tells Minecraft where to find the file.

### Understanding Texture Paths

```
shinobiaddon:textures/dynamic/ms/mangekyo_custom.png
└────┬─────┘ └──────────────────┬─────────────────┘
  namespace              path inside assets
```

This translates to a file at:
```
assets/shinobiaddon/textures/dynamic/ms/mangekyo_custom.png
```

### Option 1: Use the `shinobiaddon` Namespace (Recommended)

Create a resource pack that adds files to the mod's namespace:

```
.minecraft/resourcepacks/MyCustomDojutsu/
├── pack.mcmeta
└── assets/
    └── shinobiaddon/
        └── textures/
            └── dynamic/
                ├── ms/
                │   └── mangekyo_custom.png      ← Your MS texture
                ├── ems/
                │   └── ems_custom.png           ← Your EMS texture
                └── tenseigan/
                    └── custom/
                        ├── tenseigan_custom.png     ← Your Tenseigan texture
                        └── tenseigan_custom_tcm.png ← Your TCM texture
```

**Config path:** `"texture": "shinobiaddon:textures/dynamic/ms/mangekyo_custom.png"`

### Option 2: Use Your Own Namespace

You can use any namespace you want:

```
.minecraft/resourcepacks/MyCustomDojutsu/
├── pack.mcmeta
└── assets/
    └── mycustompack/              ← Your own namespace
        └── textures/
            └── dojutsu/
                ├── my_mangekyo.png
                ├── my_ems.png
                └── my_tenseigan.png
```

**Config path:** `"texture": "mycustompack:textures/dojutsu/my_mangekyo.png"`

### Creating pack.mcmeta

Every resource pack needs this file in the root folder:

```json
{
  "pack": {
    "pack_format": 3,
    "description": "Custom Dojutsu Textures for [YourName]"
  }
}
```

### Texture Requirements

| Property | Requirement |
|----------|-------------|
| Format | PNG with transparency support |
| Size | 64x32 pixels (standard Minecraft skin format) |
| Location | Inside `assets/[namespace]/textures/...` |

### Step-by-Step: Creating Your First Custom Texture

1. **Create the resource pack folder:**
   ```
   .minecraft/resourcepacks/MyDojutsu/
   ```

2. **Create pack.mcmeta:**
   ```json
   {
     "pack": {
       "pack_format": 3,
       "description": "My Custom Dojutsu"
     }
   }
   ```

3. **Create the folder structure:**
   ```
   MyDojutsu/assets/shinobiaddon/textures/dynamic/ems/
   ```

4. **Add your texture:**
   - Copy an existing texture from the mod as a template
   - Edit it in an image editor (GIMP, Paint.NET, Photoshop)
   - Save as `ems_myname.png` in the folder above

5. **Update your config:**
   ```json,
   texture_path: "shinobiaddon:textures/dynamic/ems/ems_myname.png",
   texture_path: "shinobiaddon:textures/dynamic/ems/ems_myname.png"
   ```

6. **Enable the resource pack:**
   - Open Minecraft
   - Go to Options → Resource Packs
   - Move your pack to "Selected"

### Using Existing Mod Textures

If you don't want to create custom textures, you can use the mod's built-in textures:

**Available MS textures:**
- `shinobiaddon:textures/dynamic/ms/mangekyo_itachi.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_sasuke.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_madara.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_obito.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_shisui.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_izuna.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_indra.png`
- `shinobiaddon:textures/dynamic/ms/mangekyo_fugaku.png`

**Available EMS textures:**
- `shinobiaddon:textures/dynamic/ems/ems_itachi.png`
- `shinobiaddon:textures/dynamic/ems/ems_sasuke.png`
- `shinobiaddon:textures/dynamic/ems/ems_madara.png`
- `shinobiaddon:textures/dynamic/ems/ems_indra.png`
- (and more matching the MS patterns)

**Available Tenseigan textures:**
- `shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png`
- `shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png`

---

## Complete Example Config

Here's a full example `custom_dojutsu.json` with all pattern types. **Note:** The field order must match the mod's config structure.

```json
{
  "ems_patterns": {
    "my_custom_ems": {
      "display_name": "My Eternal Eyes",
      "texture": "shinobiaddon:textures/dynamic/ems/ems_sasuke.png",
      "abilities": ["amenotejikara", "limbo", "amaterasu", "kamui"],
      "player_uuids": ["12345678-1234-1234-1234-123456789abc"],
      "can_evolve_to_rinnegan": true,
      "susanoo_color": "purple",
      "player_name": "MyUsername",
      "player_uuid": "12345678-1234-1234-1234-123456789abc",
      "texture_path": "shinobiaddon:textures/dynamic/ems/ems_sasuke.png",
      "rinnegan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnegan_activated.png",
      "pattern_name": "My Eternal Eyes",
      "description": "My custom EMS pattern",
      "allow_others": false
    },
    "shared_ems": {
      "display_name": "Shareable Ancient Eyes",
      "texture": "shinobiaddon:textures/dynamic/ems/ems_madara.png",
      "abilities": ["tsukuyomi", "kotoamatsukami", "hinokagutsuchi"],
      "player_uuids": ["owner-uuid-here"],
      "can_evolve_to_rinnegan": true,
      "player_name": "OwnerName",
      "player_uuid": "owner-uuid-here",
      "texture_path": "shinobiaddon:textures/dynamic/ems/ems_madara.png",
      "pattern_name": "Shareable Ancient Eyes",
      "description": "Can be assigned to other players",
      "allow_others": true
    }
  },
  "ms_patterns": {
    "my_mangekyo": {
      "display_name": "My Mangekyo",
      "texture": "shinobiaddon:textures/dynamic/ms/mangekyo_itachi.png",
      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_itachi.png",
      "abilities": ["amaterasu", "tsukuyomi"],
      "player_uuids": ["12345678-1234-1234-1234-123456789abc"],
      "can_evolve_to_ems": true,
      "can_evolve_to_rinnegan": false,
      "susanoo_color": "red"
    },
    "clan_mangekyo": {
      "display_name": "Clan Pattern",
      "texture": "shinobiaddon:textures/dynamic/ms/mangekyo_sasuke.png",
      "abilities": ["kamui", "coercion", "shackling_stakes"],
      "player_uuids": [
        "member-1-uuid",
        "member-2-uuid",
        "member-3-uuid"
      ],
      "can_evolve_to_ems": true
    }
  },
  "tenseigan_patterns": {
    "my_tenseigan": {
      "display_name": "My Celestial Eyes",
      "texture": "shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png",
      "player_uuids": ["12345678-1234-1234-1234-123456789abc"],
      "player_name": "MyUsername",
      "player_uuid": "12345678-1234-1234-1234-123456789abc",
      "texture_path": "shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png",
      "pattern_name": "My Celestial Eyes",
      "description": "My custom Tenseigan",
      "allow_others": true
    }
  },
  "custom_ability_names": {},
  "_comment": "Custom Dojutsu Patterns - Edit this file to add custom MS/EMS/Tenseigan patterns!",
  "_texture_note": "Texture paths use resource location format: 'modid:textures/path/file.png'",
  "_abilities_note": "Available abilities: amaterasu, tsukuyomi, kamui, limbo, kotoamatsukami, amenotejikara, hinokagutsuchi, bishamonten, raijin, jikan_modoshi, yachihoko, kuroyume, mirage_crow, coercion, mirror_heaven_earth, shackling_stakes, izanagi, izanami",
  "_uuid_note": "Get player UUID from: https://mcuuid.net/ or in-game with F3+I",
  "_custom_names_note": "custom_ability_names lets you define display names for abilities"
}
```

### Important Notes on Format

1. **Field order matters**: `ems_patterns` comes first, then `ms_patterns`, then `tenseigan_patterns`
2. **EMS and Tenseigan patterns need both field sets**:
   - New fields: `display_name`, `texture`, `player_uuids`
   - Legacy fields: `player_name`, `player_uuid`, `texture_path`, `pattern_name`, `description`
3. **MS patterns only need new fields** (simpler format)
4. **Comments stay at root level** (after `custom_ability_names`)

---

## Troubleshooting

### Pattern Not Loading

1. **Check JSON syntax:** Use [jsonlint.com](https://jsonlint.com/) to validate
2. **Check console:** Look for `[CustomDojutsu]` messages on startup
3. **Verify UUID format:** Must include dashes (e.g., `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)

### Texture Not Showing

1. **Check path:** Ensure the texture path matches your file location
2. **Check resource pack:** Make sure it's enabled
3. **Check file format:** Must be PNG with correct dimensions

### Abilities Not Working

1. **Check spelling:** Ability IDs are case-sensitive (use lowercase)
2. **Check array format:** Abilities must be in a JSON array `["ability1", "ability2"]`
3. **Check prerequisites:** Some abilities require specific forms (MS/EMS)

### Reload Config Without Restart

Use the command (requires OP):
```
/dojutsu reload
```

### Check Loaded Patterns

```
/dojutsu custom-ems list
/dojutsu custom-tenseigan list
```

---

## Admin Commands

### Assign Custom Pattern
```
/dojutsu custom-ems assign <player> <pattern_id>
/dojutsu custom-tenseigan assign <player> <pattern_id>
```

### Remove Custom Pattern
```
/dojutsu custom-ems remove <player>
/dojutsu custom-tenseigan remove <player>
```

### List Available Patterns
```
/dojutsu custom-ems list [player]
/dojutsu custom-tenseigan list [player]
```

---

## Tips & Best Practices

1. **Start simple:** Create one pattern first and test it before adding more
2. **Backup your config:** Keep a copy before making changes
3. **Use unique IDs:** Pattern IDs should be lowercase with underscores (e.g., `my_pattern`)
4. **Test textures:** Use existing textures first, then create custom ones
5. **Balance abilities:** Don't give one pattern all the best abilities
6. **Document your patterns:** Add comments to remember what each pattern is for

---

## Need Help?

- Check the console for error messages
- Verify your JSON syntax
- Make sure UUIDs are correct
- Ensure textures exist at the specified paths

Happy creating! 🔴⚫