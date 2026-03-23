<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Custom Dojutsu Lineages Guide</h1>
<p>This guide explains how to create custom Sharingan lineages (Tomoe → Mangekyo → EMS → Rinnegan / Rinne-Tomoe / Rinne Sharingan) and Byakugan lineages (Byakugan → Tenseigan → TCM) for <strong>Dynamic Dojutsu</strong>.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#finding-your-uuid">Finding Your UUID</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#custom-sharingan-lineages">Custom Sharingan Lineages</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#rinnegan-progression">Rinnegan Progression</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#custom-byakugan-lineages">Custom Byakugan Lineages</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#custom-ketsuryugan-lineages">Custom Ketsuryugan Lineages</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#available-abilities">Available Abilities</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#creating-textures">Creating Textures</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#example-resource-packs">Example Resource Packs</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#complete-example-config">Complete Example Config</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#admin-commands">Admin Commands</a></li>
<li><a href="https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Getting Started</h2>
<p>All custom dojutsu are defined in a single JSON file located at:</p>
<pre><code>.minecraft/config/shinobiaddon/Custom_Dojutsu.json
</code></pre>
<p>If this file doesn't exist, it will be created automatically when the game starts.</p>
<h3>Unified Structure</h3>
<p>The config uses a <strong>unified lineage system</strong> where each entry defines the complete progression path:</p>
<pre><code class="language-json">{
  "custom_sharingan": {
    "my_lineage": {
      "display_name": "My Eyes",
      "ms_texture": "...",
      "ms_abilities": ["..."],
      "ems_texture": "...",
      "ems_abilities": ["...", "susanoo"],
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
</code></pre>
<p><strong>Key Benefit:</strong> One entry = complete eye progression (Tomoe → MS → EMS → Rinnegan all together!)</p>
<hr>
<h2>Finding Your UUID</h2>
<p>Every custom lineage requires a player UUID. Here's how to find yours:</p>
<h3>Method 1: In-Game (F3 Debug)</h3>
<ol>
<li>Press <code>F3</code> in-game</li>
<li>Look for your UUID in the debug info</li>
<li>Copy the full UUID (format: <code>xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx</code>)</li>
</ol>
<h3>Method 2: Online Tools</h3>
<ul>
<li>Visit <a href="https://mcuuid.net/">mcuuid.net</a></li>
<li>Enter your Minecraft username</li>
<li>Copy the UUID (with dashes)</li>
</ul>
<h3>Method 3: Server Logs</h3>
<p>Check your server logs for player UUIDs when players join.</p>
<hr>
<h2>Custom Sharingan Lineages</h2>
<p>A Sharingan lineage defines the complete progression: <strong>Tomoe → Mangekyo → Eternal Mangekyo → Rinnegan / Rinne-Tomoe / Rinne Sharingan</strong></p>
<h3>Basic Sharingan Lineage</h3>
<pre><code class="language-json">{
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
</code></pre>
<h3>Sharingan Lineage Fields</h3>

Field | Required | Description
-- | -- | --
display_name | Yes | Name shown in tooltips and GUI
player_name | No | Username for reference
player_uuid | Yes* | Primary player UUID
player_uuids | Yes* | List of allowed player UUIDs
allow_others | No | If true, anyone can use this lineage (default: false)
description | No | Description text
tomoe_1_texture | No | Custom 1-Tomoe Sharingan texture (leave "" for default)
tomoe_2_texture | No | Custom 2-Tomoe Sharingan texture (leave "" for default)
tomoe_3_texture | No | Custom 3-Tomoe Sharingan texture (leave "" for default)
ms_texture | No | Custom Mangekyo Sharingan texture path
ms_abilities | No | Abilities available at MS stage (up to 3 abilities, no Susanoo here)
ems_texture | No | Custom Eternal Mangekyo Sharingan texture path
ems_abilities | No | Abilities at EMS stage — must include "susanoo" to enable Susanoo
rinnegan_texture | No | Custom pure Rinnegan texture (both eyes become Rinnegan)
rinne_tomoe_texture | No | Custom Rinne-Tomoe texture (one Rinnegan + one EMS eye)
rinne_sharingan_texture | No | Custom Rinne Sharingan texture (nine-tomoe forehead eye)
rinnegan_abilities | No | Abilities in pure Rinnegan form — up to 4 on R/G/V/C keys
rinne_tomoe_abilities | No | Abilities in Rinne-Tomoe form — first entry = V key, rest = C key cycling pool
can_evolve_to_rinnegan | No | Whether EMS can evolve to Rinnegan (default: true)
can_evolve_to_ms | No | Whether this lineage awakens a custom MS (default: true)
ms_random_fallback | No | If can_evolve_to_ms is false, get a random standard pattern instead (default: false)
can_evolve_to_ems | No | Whether MS can evolve to EMS (default: true)
susanoo_color | No | Susanoo color name or hex value


<h3>Resource Pack Structure</h3>
<p><strong>Option 1: Mod Namespace</strong> (Recommended)</p>
<pre><code>MyPack/
├── pack.mcmeta
└── assets/
    └── shinobiaddon/
        └── textures/
            └── dynamic/
                ├── ms/
                │   └── mangekyo_example.png
                ├── ems/
                │   └── ems_example.png
                └── rinnegan/
                    ├── rinnegan_example.png
                    ├── rinnetomoe_example.png
                    └── rinne_sharingan_example.png
</code></pre>
<p>Config path: <code>"shinobiaddon:textures/dynamic/ems/ems_example.png"</code></p>
<p><strong>Option 2: Custom Namespace</strong></p>
<pre><code>MyPack/
├── pack.mcmeta
└── assets/
    └── mycustompack/
        └── textures/
            └── dojutsu/
                ├── ems_example.png
                └── rinnegan_example.png
</code></pre>
<p>Config path: <code>"mycustompack:textures/dojutsu/ems_example.png"</code></p>
<h3>pack.mcmeta</h3>
<pre><code class="language-json">{
  "pack": {
    "pack_format": 3,
    "description": "My Custom Dojutsu Textures"
  }
}
</code></pre>
<hr>
<h2>Example Resource Packs</h2>
<p>Download example resource packs from the GitHub:</p>
<h3>Option 1: Mod Namespace Structure</h3>
<p><strong><a href="https://claude.ai/chat/examplepack_option_1">examplepack_option_1.rar</a></strong></p>
<h3>Option 2: Custom Namespace Structure</h3>
<p><strong><a href="https://claude.ai/chat/examplepack_option_2">examplepack_option_2.rar</a></strong></p>
<h3>Using Built-in Textures</h3>
<p>You can use the mod's built-in textures without a resource pack:</p>
<p><strong>MS Textures:</strong></p>
<ul>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_itachi.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_sasuke.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_madara.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_obito.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_shisui.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_izuna.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_indra.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ms/mangekyo_fugaku.png</code></li>
</ul>
<p><strong>EMS Textures:</strong></p>
<ul>
<li><code>shinobiaddon:textures/dynamic/ems/ems_itachi.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ems/ems_sasuke.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ems/ems_madara.png</code></li>
<li><code>shinobiaddon:textures/dynamic/ems/ems_indra.png</code></li>
</ul>
<p><strong>Rinnegan Textures:</strong></p>
<ul>
<li><code>shinobiaddon:textures/dynamic/rinnegan/rinnegan_activated.png</code></li>
<li><code>shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_itachi.png</code></li>
<li><code>shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_sasuke.png</code></li>
<li><code>shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_madara.png</code></li>
<li><code>shinobiaddon:textures/dynamic/rinnegan/rinne_sharingan.png</code></li>
</ul>
<p><strong>Tenseigan Textures:</strong></p>
<ul>
<li><code>shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png</code></li>
<li><code>shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png</code></li>
</ul>
<hr>
<h2>Complete Example Config</h2>
<pre><code class="language-json">{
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

      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_itachi.png",
      "ms_abilities": ["amaterasu", "tsukuyomi"],
      "can_evolve_to_ms": true,
      "ms_random_fallback": false,
      "can_evolve_to_ems": true,

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_itachi.png",
      "ems_abilities": ["amaterasu", "tsukuyomi", "hinokagutsuchi", "susanoo"],

      "can_evolve_to_rinnegan": true,
      "rinnegan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnegan_activated.png",
      "rinnegan_abilities": ["shinra_tensei", "bansho_tenin", "preta_path"],
      "rinne_tomoe_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_itachi.png",
      "rinne_tomoe_abilities": ["amenotejikara", "shinra_tensei", "bansho_tenin"],
      "rinne_sharingan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinne_sharingan.png",

      "susanoo_color": "red"
    },

    "clan_pattern": {
      "display_name": "Clan Eyes",
      "player_uuids": [
        "member-1-uuid",
        "member-2-uuid"
      ],
      "allow_others": false,

      "ms_texture": "",
      "ms_abilities": [""],
      "can_evolve_to_ms": false,
      "ms_random_fallback": true,
      "can_evolve_to_ems": true,

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_madara.png",
      "ems_abilities": ["limbo", "coercion", "susanoo"],

      "can_evolve_to_rinnegan": true,
      "rinnegan_texture": "",
      "rinne_tomoe_texture": "",
      "rinne_sharingan_texture": "",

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
      "tenseigan_texture": "shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png",
      "tcm_armor_texture": "shinobiaddon:textures/models/armor/tenseigan_chakramode.png",
      "tcm_particle_color": "0x20E0FFFF",
      "can_evolve_to_tenseigan": true,
      "can_evolve_to_tcm": true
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

  "custom_ability_names": {}
}
</code></pre>
<hr>
<h2>Admin Commands</h2>
<pre><code class="language-bash"># List all custom lineages
/dojutsu custom list
/dojutsu custom list sharingan
/dojutsu custom list byakugan
/dojutsu custom list ketsuryugan

# View lineage details
/dojutsu custom info &lt;lineage_id&gt;

# Assign lineage to player
/dojutsu custom assign &lt;player&gt; &lt;lineage_id&gt;

# Remove lineage from player
/dojutsu custom remove &lt;player&gt;

# Show what lineages a player can use
/dojutsu custom available &lt;player&gt;

# Reload config without restart
/dojutsu reload
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>Lineage Not Loading</h3>
<ol>
<li><strong>Check JSON syntax:</strong> Use <a href="https://jsonlint.com/">jsonlint.com</a> to validate</li>
<li><strong>Check console:</strong> Look for <code>[CustomDojutsu]</code> messages on startup</li>
<li><strong>Verify UUID format:</strong> Must include dashes (<code>xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx</code>)</li>
<li><strong>Check <code>allow_others</code>:</strong> Set to <code>false</code> on all real player entries to prevent incorrect lineage assignment</li>
</ol>
<h3>Texture Not Showing</h3>
<ol>
<li><strong>Check path format:</strong> <code>namespace:textures/path/file.png</code></li>
<li><strong>Check resource pack:</strong> Must be enabled client-side</li>
<li><strong>Check folder structure:</strong> Must be inside <code>assets/namespace/</code></li>
<li><strong>Check file format:</strong> PNG, 64x32 pixels</li>
<li><strong>Re-equip the helmet:</strong> After config changes, remove and re-equip to trigger a lineage NBT refresh</li>
</ol>
<h3>Rinnegan Textures Not Working</h3>
<ol>
<li><code>rinnegan_texture</code>, <code>rinne_tomoe_texture</code>, and <code>rinne_sharingan_texture</code> are <strong>three separate forms</strong> — do not mix them up</li>
<li>Custom patterns can only evolve to <strong>pure Rinnegan</strong> by default, not Rinne-Tomoe</li>
<li><strong>Rinne Sharingan</strong> requires Ten Tails jinchuriki status or Chakra Fruit consumption</li>
</ol>
<h3>Abilities Not Working</h3>
<ol>
<li><strong>Check spelling:</strong> Ability IDs are lowercase with underscores</li>
<li><strong>Check array format:</strong> Must be <code>["ability1", "ability2"]</code></li>
<li><strong>Check form:</strong> MS abilities require MS form, EMS abilities require EMS form</li>
<li><strong>Susanoo missing:</strong> Custom lineages <strong>must</strong> include <code>"susanoo"</code> in <code>ems_abilities</code></li>
</ol>
<h3>Susanoo Showing When It Shouldn't (or Vice Versa)</h3>
<ul>
<li>Susanoo is controlled entirely by whether <code>"susanoo"</code> appears in <code>ms_abilities</code> or <code>ems_abilities</code></li>
<li>To disable: remove <code>"susanoo"</code> from both lists</li>
<li>To enable: add <code>"susanoo"</code> to <code>ems_abilities</code></li>
</ul>
<hr>
<h2>Tips &amp; Best Practices</h2>
<ol>
<li><strong>Start simple:</strong> Create one lineage first and test it before adding more</li>
<li><strong>Backup your config:</strong> Keep a copy before making changes</li>
<li><strong>Use unique IDs:</strong> Lineage IDs should be lowercase with underscores (<code>my_lineage</code>)</li>
<li><strong>Test with built-in textures first:</strong> Then create custom ones once the lineage works</li>
<li><strong>Balance abilities:</strong> Don't give one lineage all the best abilities</li>
<li><strong>Set <code>allow_others: false</code></strong> on all player-specific entries to prevent incorrect auto-assignment</li>
<li><strong>Use <code>allow_others: true</code></strong> only for server-wide patterns that admins manually assign</li>
<li><strong>Use empty strings <code>""</code></strong> for texture fields you want to leave as default — keeps the field visible in the JSON</li>
<li><strong>Re-equip after config changes:</strong> Players must remove and re-equip the helmet after a <code>/dojutsu reload</code></li>
</ol>
<hr>
<h2>Need Help?</h2>
<ul>
<li>Check the console for <code>[CustomDojutsu]</code> error messages</li>
<li>Verify JSON syntax at <a href="https://jsonlint.com/">jsonlint.com</a></li>
<li>Make sure UUIDs are correct (with dashes)</li>
<li>Ensure resource pack is enabled if using custom textures</li>
</ul>
<p>Happy creating! 🔴⚫</p></body></html><!--EndFragment-->
</body>
</html># Custom Dojutsu Lineages Guide

This guide explains how to create custom Sharingan lineages (Tomoe → Mangekyo → EMS → Rinnegan / Rinne-Tomoe / Rinne Sharingan) and Byakugan lineages (Byakugan → Tenseigan → TCM) for **Dynamic Dojutsu**.

---

## Table of Contents

1. [[Getting Started](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#getting-started)](#getting-started)
2. [[Finding Your UUID](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#finding-your-uuid)](#finding-your-uuid)
3. [[Custom Sharingan Lineages](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#custom-sharingan-lineages)](#custom-sharingan-lineages)
4. [[Rinnegan Progression](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#rinnegan-progression)](#rinnegan-progression)
5. [[Custom Byakugan Lineages](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#custom-byakugan-lineages)](#custom-byakugan-lineages)
6. [[Custom Ketsuryugan Lineages](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#custom-ketsuryugan-lineages)](#custom-ketsuryugan-lineages)
7. [[Available Abilities](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#available-abilities)](#available-abilities)
8. [[Creating Textures](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#creating-textures)](#creating-textures)
9. [[Example Resource Packs](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#example-resource-packs)](#example-resource-packs)
10. [[Complete Example Config](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#complete-example-config)](#complete-example-config)
11. [[Admin Commands](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#admin-commands)](#admin-commands)
12. [[Troubleshooting](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#troubleshooting)](#troubleshooting)

---

## Getting Started

All custom dojutsu are defined in a single JSON file located at:

```
.minecraft/config/shinobiaddon/Custom_Dojutsu.json
```

If this file doesn't exist, it will be created automatically when the game starts.

### Unified Structure

The config uses a **unified lineage system** where each entry defines the complete progression path:

```json
{
  "custom_sharingan": {
    "my_lineage": {
      "display_name": "My Eyes",
      "ms_texture": "...",
      "ms_abilities": ["..."],
      "ems_texture": "...",
      "ems_abilities": ["...", "susanoo"],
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
- Visit [[mcuuid.net](https://mcuuid.net/)](https://mcuuid.net/)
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
| `ms_abilities` | No | Abilities available at MS stage (up to 3 abilities, no Susanoo here) |
| `ems_texture` | No | Custom Eternal Mangekyo Sharingan texture path |
| `ems_abilities` | No | Abilities at EMS stage — **must include `"susanoo"` to enable Susanoo** |
| `rinnegan_texture` | No | Custom pure Rinnegan texture (both eyes become Rinnegan) |
| `rinne_tomoe_texture` | No | Custom Rinne-Tomoe texture (one Rinnegan + one EMS eye) |
| `rinne_sharingan_texture` | No | Custom Rinne Sharingan texture (nine-tomoe forehead eye) |
| `rinnegan_abilities` | No | Abilities in pure Rinnegan form — up to 4 on R/G/V/C keys |
| `rinne_tomoe_abilities` | No | Abilities in Rinne-Tomoe form — first entry = V key, rest = C key cycling pool |
| `can_evolve_to_rinnegan` | No | Whether EMS can evolve to Rinnegan (default: `true`) |
| `can_evolve_to_ms` | No | Whether this lineage awakens a custom MS (default: `true`) |
| `ms_random_fallback` | No | If `can_evolve_to_ms` is false, get a random standard pattern instead (default: `false`) |
| `can_evolve_to_ems` | No | Whether MS can evolve to EMS (default: `true`) |
| `susanoo_color` | No | Susanoo color name or hex value |

*Use either `player_uuid` OR `player_uuids` (or both)

### ⚠️ Important: Susanoo Requires Explicit Entry

For custom lineages, **Susanoo is NOT granted automatically**. You must include `"susanoo"` in the `ems_abilities` list:

```json
"ems_abilities": ["amaterasu", "tsukuyomi", "susanoo"]
```

> **Note:** `"susanoo"` is a special flag — it does not occupy one of the 4 regular ability slots (R/G/V/C). You can have up to 4 regular abilities AND Susanoo at the same time.

Built-in patterns (itachi, sasuke, madara, etc.) always have Susanoo access without needing it listed.

### Mangekyo Evolution Options

**Custom MS pattern:**
```json
"can_evolve_to_ms": true,
"ms_random_fallback": false,
"ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_example.png",
"ms_abilities": ["amaterasu", "tsukuyomi"]
```

**Random standard pattern (no custom MS):**
```json
"can_evolve_to_ms": false,
"ms_random_fallback": true
```
Player gets a random built-in pattern (itachi, madara, etc.) on awakening but their EMS is still custom.

**Locked at Tomoe (no MS ever):**
```json
"can_evolve_to_ms": false,
"ms_random_fallback": false
```

### Using Byakugan Abilities on a Sharingan

Custom Sharingan lineages can use Byakugan abilities in their ability slots. This allows mixed-eye players to have Byakugan-style techniques while still wearing a Sharingan helmet:

```json
"ems_abilities": ["byakugan_vision", "vacuum_palm", "64_palms", "kaiten"]
```

See the [[Available Abilities](https://claude.ai/chat/057af45c-8a24-4fad-8ff5-60148f06dd2e#available-abilities)](#available-abilities) section for the full list.

---

## Rinnegan Progression

There are **three separate Rinnegan-tier forms**, each with its own texture field. These are NOT interchangeable.

### The Three Rinnegan Forms

| Form | JSON Field | Description | How to Obtain |
|------|-----------|-------------|---------------|
| **Pure Rinnegan** | `rinnegan_texture` | Both eyes become Rinnegan | EMS evolution |
| **Rinne-Tomoe** | `rinne_tomoe_texture` | One Rinnegan + one EMS eye | EMS evolution (supported patterns only) |
| **Rinne Sharingan** | `rinne_sharingan_texture` | Nine-tomoe forehead eye | Ten Tails jinchuriki or Chakra Fruit |

### Rinnegan Abilities

```json
"rinnegan_abilities": ["shinra_tensei", "bansho_tenin", "preta_path"]
```
Up to 4 abilities on R/G/V/C keys. Leave empty to use the default Six Paths cycling system.

### Rinne-Tomoe Abilities

```json
"rinne_tomoe_abilities": ["amenotejikara", "shinra_tensei", "bansho_tenin", "preta_path"]
```
- **First entry** → V key (fixed)
- **Remaining entries** → C key cycling pool

Leave empty to use the default (Amenotejikara on V + standard Rinnegan cycle on C).

### Important Notes

- **Pure Rinnegan** and **Rinne-Tomoe** are mutually exclusive evolution paths from EMS.
- **Rinne Sharingan** is a further evolution beyond Rinnegan — requires Ten Tails or Chakra Fruit.
- Custom patterns can only evolve to **pure Rinnegan** by default, not Rinne-Tomoe.

### Built-in Rinne-Tomoe Patterns

These built-in MS patterns support Rinne-Tomoe:

`itachi`, `sasuke`, `madara`, `obito`, `shisui`, `fugaku`, `indra`, `naka`, `nanashi`, `naori`, `izuna`, `baru`, `rai`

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
      "tcm_particle_color": "",
      "can_evolve_to_tenseigan": true,
      "can_evolve_to_tcm": true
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
| `byakugan_texture` | No | Custom Byakugan eye texture when active (leave `""` for default) |
| `tenseigan_texture` | No | Custom Tenseigan eye texture |
| `tcm_texture` | No | Custom TCM eye texture |
| `tcm_armor_texture` | No | Custom TCM robe/armor texture path |
| `tcm_particle_color` | No | Hex ARGB aura color (e.g. `"0x20FF8C00"` for orange) |
| `can_evolve_to_tenseigan` | No | Allow Tenseigan awakening (default: `true`) |
| `can_evolve_to_tcm` | No | Allow TCM (default: `true`) |

> **Note:** `tcm_particle_color` uses format `0x20RRGGBB`. The `20` controls transparency — keep it for the standard semi-transparent look.

---

## Custom Ketsuryugan Lineages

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

### Sharingan Abilities (`ms_abilities` / `ems_abilities`)

| Ability ID | Description |
|------------|-------------|
| `amaterasu` | Inextinguishable black flames |
| `tsukuyomi` | Powerful genjutsu illusion |
| `kamui` | Space-time teleportation |
| `limbo` | Shadow clones in Limbo dimension |
| `kotoamatsukami` | Ultimate genjutsu mind control |
| `amenotejikara` | Instant position swap |
| `hinokagutsuchi` | Amaterasu flame shape manipulation |
| `bishamonten` | Protective barrier technique |
| `raijin` | Lightning enhancement jutsu |
| `jikan_modoshi` | Time reversal technique |
| `yachihoko` | Sacred spear projection |
| `kuroyume` | Dark dream genjutsu |
| `mirage_crow` | Crow-based illusion technique |
| `coercion` | Mental domination technique |
| `mirror_heaven_earth` | Genjutsu reflection |
| `shackling_stakes` | Binding technique |
| `izanagi` | Reality-warping forbidden jutsu (costs one eye) |
| `izanami` | Destiny loop forbidden jutsu (costs one eye) |
| `susanoo` | Giant chakra avatar — **required in `ems_abilities` for custom lineages** |

### Rinnegan Abilities (`rinnegan_abilities` / `rinne_tomoe_abilities`)

| Ability ID | Description |
|------------|-------------|
| `shinra_tensei` | Almighty Push |
| `bansho_tenin` | Universal Pull |
| `preta_path` | Preta Path absorption |
| `animal_path` | Animal Path summons |
| `naraka_path` | Naraka Path restoration |
| `outer_path` | Outer Path chains |
| `deva_path` | Deva Path gravity manipulation |

### Byakugan Abilities (can also be used in Sharingan lineages)

| Ability ID | Description |
|------------|-------------|
| `byakugan_vision` | Enhanced 360° vision and chakra sight |
| `vacuum_palm` | Repelling air pressure palm strike |
| `64_palms` | Rapid 64-hit chakra point strike combo |
| `kaiten` | Eight Trigrams Revolving Heaven defensive spin |

### Ketsuryugan Abilities

| Ability ID | Description |
|------------|-------------|
| `exploding_human` | Turn targets into living bombs |
| `blood_transformation` | Blood manipulation technique |
| `blood_prison` | Blood-based genjutsu prison |
| `blood_dragon` | Summon blood-based dragon constructs |

### Susanoo Colors

**Named colors:** `red` `blue` `green` `purple` `orange` `yellow` `gold` `black` `white` `pink` `cyan` `teal` `crimson` `indigo` `silver` `magenta` `lime` `navy` `coral` `turquoise` `violet` `brown`

**Hex format:** `"#FF5500"` or `"0xFF5500"` or `"FF5500"`

---

## Creating Textures

### Texture Requirements

| Property | Requirement |
|----------|-------------|
| Format | PNG with transparency |
| Size | 64x32 pixels (standard eye format) |
| Location | Inside a resource pack |

### Resource Pack Structure

**Option 1: Mod Namespace** (Recommended)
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
                └── rinnegan/
                    ├── rinnegan_example.png
                    ├── rinnetomoe_example.png
                    └── rinne_sharingan_example.png
```

Config path: `"shinobiaddon:textures/dynamic/ems/ems_example.png"`

**Option 2: Custom Namespace**
```
MyPack/
├── pack.mcmeta
└── assets/
    └── mycustompack/
        └── textures/
            └── dojutsu/
                ├── ems_example.png
                └── rinnegan_example.png
```

Config path: `"mycustompack:textures/dojutsu/ems_example.png"`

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
**[[examplepack_option_1.rar](https://claude.ai/chat/examplepack_option_1)](examplepack_option_1)**

### Option 2: Custom Namespace Structure
**[[examplepack_option_2.rar](https://claude.ai/chat/examplepack_option_2)](examplepack_option_2)**

### Using Built-in Textures

You can use the mod's built-in textures without a resource pack:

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

      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_itachi.png",
      "ms_abilities": ["amaterasu", "tsukuyomi"],
      "can_evolve_to_ms": true,
      "ms_random_fallback": false,
      "can_evolve_to_ems": true,

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_itachi.png",
      "ems_abilities": ["amaterasu", "tsukuyomi", "hinokagutsuchi", "susanoo"],

      "can_evolve_to_rinnegan": true,
      "rinnegan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnegan_activated.png",
      "rinnegan_abilities": ["shinra_tensei", "bansho_tenin", "preta_path"],
      "rinne_tomoe_texture": "shinobiaddon:textures/dynamic/rinnegan/rinnetomoe_itachi.png",
      "rinne_tomoe_abilities": ["amenotejikara", "shinra_tensei", "bansho_tenin"],
      "rinne_sharingan_texture": "shinobiaddon:textures/dynamic/rinnegan/rinne_sharingan.png",

      "susanoo_color": "red"
    },

    "clan_pattern": {
      "display_name": "Clan Eyes",
      "player_uuids": [
        "member-1-uuid",
        "member-2-uuid"
      ],
      "allow_others": false,

      "ms_texture": "",
      "ms_abilities": [""],
      "can_evolve_to_ms": false,
      "ms_random_fallback": true,
      "can_evolve_to_ems": true,

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_madara.png",
      "ems_abilities": ["limbo", "coercion", "susanoo"],

      "can_evolve_to_rinnegan": true,
      "rinnegan_texture": "",
      "rinne_tomoe_texture": "",
      "rinne_sharingan_texture": "",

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
      "tenseigan_texture": "shinobiaddon:textures/dynamic/tenseigan/tenseigan_activated.png",
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/tcm_activated.png",
      "tcm_armor_texture": "shinobiaddon:textures/models/armor/tenseigan_chakramode.png",
      "tcm_particle_color": "0x20E0FFFF",
      "can_evolve_to_tenseigan": true,
      "can_evolve_to_tcm": true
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

  "custom_ability_names": {}
}
```

---

## Admin Commands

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

# Reload config without restart
/dojutsu reload
```

---

## Troubleshooting

### Lineage Not Loading

1. **Check JSON syntax:** Use [[jsonlint.com](https://jsonlint.com/)](https://jsonlint.com/) to validate
2. **Check console:** Look for `[CustomDojutsu]` messages on startup
3. **Verify UUID format:** Must include dashes (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)
4. **Check `allow_others`:** Set to `false` on all real player entries to prevent incorrect lineage assignment

### Texture Not Showing

1. **Check path format:** `namespace:textures/path/file.png`
2. **Check resource pack:** Must be enabled client-side
3. **Check folder structure:** Must be inside `assets/namespace/`
4. **Check file format:** PNG, 64x32 pixels
5. **Re-equip the helmet:** After config changes, remove and re-equip to trigger a lineage NBT refresh

### Rinnegan Textures Not Working

1. `rinnegan_texture`, `rinne_tomoe_texture`, and `rinne_sharingan_texture` are **three separate forms** — do not mix them up
2. Custom patterns can only evolve to **pure Rinnegan** by default, not Rinne-Tomoe
3. **Rinne Sharingan** requires Ten Tails jinchuriki status or Chakra Fruit consumption

### Abilities Not Working

1. **Check spelling:** Ability IDs are lowercase with underscores
2. **Check array format:** Must be `["ability1", "ability2"]`
3. **Check form:** MS abilities require MS form, EMS abilities require EMS form
4. **Susanoo missing:** Custom lineages **must** include `"susanoo"` in `ems_abilities`

### Susanoo Showing When It Shouldn't (or Vice Versa)

- Susanoo is controlled entirely by whether `"susanoo"` appears in `ms_abilities` or `ems_abilities`
- To disable: remove `"susanoo"` from both lists
- To enable: add `"susanoo"` to `ems_abilities`

---

## Tips & Best Practices

1. **Start simple:** Create one lineage first and test it before adding more
2. **Backup your config:** Keep a copy before making changes
3. **Use unique IDs:** Lineage IDs should be lowercase with underscores (`my_lineage`)
4. **Test with built-in textures first:** Then create custom ones once the lineage works
5. **Balance abilities:** Don't give one lineage all the best abilities
6. **Set `allow_others: false`** on all player-specific entries to prevent incorrect auto-assignment
7. **Use `allow_others: true`** only for server-wide patterns that admins manually assign
8. **Use empty strings `""`** for texture fields you want to leave as default — keeps the field visible in the JSON
9. **Re-equip after config changes:** Players must remove and re-equip the helmet after a `/dojutsu reload`

---

## Need Help?

- Check the console for `[CustomDojutsu]` error messages
- Verify JSON syntax at [[jsonlint.com](https://jsonlint.com/)](https://jsonlint.com/)
- Make sure UUIDs are correct (with dashes)
- Ensure resource pack is enabled if using custom textures

Happy creating! 🔴⚫