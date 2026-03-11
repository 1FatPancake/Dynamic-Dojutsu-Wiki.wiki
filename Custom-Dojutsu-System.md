<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Custom Dojutsu Lineages Guide</h1>
<p>This guide explains how to create custom Sharingan lineages (Tomoe → Mangekyo → EMS → Rinnegan / Rinne-Tomoe / Rinne Sharingan) and Byakugan lineages (Byakugan → Tenseigan → TCM) for <strong>Dynamic Dojutsu</strong>.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#getting-started">Getting Started</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#finding-your-uuid">Finding Your UUID</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#custom-sharingan-lineages">Custom Sharingan Lineages</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#rinnegan-progression">Rinnegan Progression</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#custom-byakugan-lineages">Custom Byakugan Lineages</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#custom-ketsuryugan-lineages">Custom Ketsuryugan Lineages</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#available-abilities">Available Abilities</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#creating-textures">Creating Textures</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#example-resource-packs">Example Resource Packs</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#complete-example-config">Complete Example Config</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#admin-commands">Admin Commands</a></li>
<li><a href="https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#troubleshooting">Troubleshooting</a></li>
</ol>
<hr>
<h2>Getting Started</h2>
<p>All custom dojutsu are defined in a single JSON file located at:</p>
<pre><code>.minecraft/config/shinobiaddon/Custom_Dojutsu.json
</code></pre>
<p>If this file doesn't exist, it will be created automatically when the game starts.</p>
<h3>New Unified Structure</h3>
<p>The config now uses a <strong>unified lineage system</strong> where each entry defines the complete progression path:</p>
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
ems_abilities | No | Abilities available at EMS stage — must include "susanoo" to enable Susanoo
rinnegan_texture | No | Custom pure Rinnegan texture (both eyes become Rinnegan)
rinne_tomoe_texture | No | Custom Rinne-Tomoe texture (one Rinnegan + one EMS eye, pattern-specific)
rinne_sharingan_texture | No | Custom Rinne Sharingan texture (nine-tomoe forehead eye from Ten Tails / Chakra Fruit)
can_evolve_to_rinnegan | No | Whether EMS can evolve to Rinnegan (default: true)
susanoo_color | No | Susanoo color: red, blue, purple, gold, green, etc.


<h3>Two Options for Resource Packs</h3>
<p><strong>Option 1: Use Mod's Namespace</strong> (Recommended)</p>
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
                ├── rinnegan/
                │   ├── rinnegan_example.png
                │   ├── rinnetomoe_example.png
                │   └── rinne_sharingan_example.png
                └── tenseigan/
                    └── custom/
                        ├── tenseigan_example.png
                        └── tenseigan_example_tcm.png
</code></pre>
<p>Config texture path: <code>"shinobiaddon:textures/dynamic/ems/ems_example.png"</code></p>
<p><strong>Option 2: Use Custom Namespace</strong></p>
<pre><code>MyPack/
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
</code></pre>
<p>Config texture path: <code>"mycustompack:textures/dojutsu/ems_example.png"</code></p>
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
<p><strong><a href="https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_1">examplepack_option_1.rar</a></strong></p>
<p>Uses <code>shinobiaddon:textures/dynamic/...</code> paths:</p>
<ul>
<li><code>shinobiaddon/textures/dynamic/ms/mangekyo_example.png</code></li>
<li><code>shinobiaddon/textures/dynamic/ems/ems_example.png</code></li>
<li><code>shinobiaddon/textures/dynamic/rinnegan/rinnegan_example.png</code></li>
<li><code>shinobiaddon/textures/dynamic/rinnegan/rinnetomoe_example.png</code></li>
<li><code>shinobiaddon/textures/dynamic/rinnegan/rinne_sharingan_example.png</code></li>
<li><code>shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example.png</code></li>
<li><code>shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png</code></li>
</ul>
<h3>Option 2: Custom Namespace Structure</h3>
<p><strong><a href="https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_2">examplepack_option_2.rar</a></strong></p>
<p>Uses <code>mycustompack:textures/dojutsu/...</code> paths:</p>
<ul>
<li><code>mycustompack/textures/dojutsu/mangekyo_example.png</code></li>
<li><code>mycustompack/textures/dojutsu/ems_example.png</code></li>
<li><code>mycustompack/textures/dojutsu/rinnegan_example.png</code></li>
<li><code>mycustompack/textures/dojutsu/rinnetomoe_example.png</code></li>
<li><code>mycustompack/textures/dojutsu/tenseigan_example.png</code></li>
</ul>
<h3>Using Built-in Textures</h3>
<p>You can also use the mod's built-in textures without a resource pack:</p>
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
<p>Here's a full <code>Custom_Dojutsu.json</code> example:</p>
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

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_itachi.png",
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
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png",
      "tcm_armor_texture": "shinobiaddon:textures/models/armor/tenseigan_chakramode.png",
      "tcm_particle_color": "0x20E0FFFF"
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
<h3>Custom Dojutsu Commands</h3>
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

# Reload config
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
<li><strong>Check resource pack:</strong> Make sure it's enabled in-game and the <code>resourcepacks</code> folder exists inside your <code>run/</code> directory</li>
<li><strong>Check folder structure:</strong> Must be inside <code>assets/namespace/</code></li>
<li><strong>Check file format:</strong> Must be PNG, 2048x512 pixels</li>
<li><strong>Re-equip the helmet:</strong> After deploying config changes, remove and re-equip the helmet to trigger a lineage NBT refresh</li>
</ol>
<h3>Rinnegan Textures Not Working</h3>
<ol>
<li><strong>Make sure you're using the right field:</strong> <code>rinnegan_texture</code> is NOT the same as <code>rinne_tomoe_texture</code> or <code>rinne_sharingan_texture</code> — they are three separate forms!</li>
<li><strong>Check evolution path:</strong> Custom patterns can only evolve to pure Rinnegan, not Rinne-Tomoe (unless the pattern is in the supported list)</li>
<li><strong>Rinne Sharingan</strong> requires Ten Tails jinchuriki status or Chakra Fruit — it won't activate just from having EMS/Rinnegan</li>
</ol>
<h3>Abilities Not Working</h3>
<ol>
<li><strong>Check spelling:</strong> Ability IDs are lowercase with underscores</li>
<li><strong>Check array format:</strong> Must be <code>["ability1", "ability2"]</code></li>
<li><strong>Check form:</strong> MS abilities require MS form, EMS abilities require EMS form</li>
<li><strong>Susanoo missing:</strong> Custom lineages <strong>must</strong> include <code>"susanoo"</code> in <code>ems_abilities</code> — it is not automatic</li>
</ol>
<h3>Susanoo Showing When It Shouldn't (or Not Showing When It Should)</h3>
<ul>
<li>Susanoo visibility in the tooltip and ability activation are both controlled by whether <code>"susanoo"</code> appears in <code>ms_abilities</code> or <code>ems_abilities</code></li>
<li>If Susanoo is showing for a lineage that shouldn't have it, verify the entry does <strong>not</strong> contain <code>"susanoo"</code> in either list</li>
<li>If Susanoo is missing for a lineage that should have it, add <code>"susanoo"</code> to <code>ems_abilities</code></li>
</ul>
<h3>Reload Without Restart</h3>
<pre><code class="language-bash">/dojutsu reload
</code></pre>
<h3>Check What Loaded</h3>
<pre><code class="language-bash">/dojutsu custom list
/dojutsu custom info &lt;id&gt;
</code></pre>
<hr>
<h2>Migration from Old Config</h2>
<p>If you have an old config with <code>ms_patterns</code>, <code>ems_patterns</code>, and <code>tenseigan_patterns</code>, the mod will still read them for backwards compatibility. However, we recommend migrating to the new unified format.</p>
<p><strong>Old format:</strong></p>
<pre><code class="language-json">{
  "ms_patterns": { "my_ms": { ... } },
  "ems_patterns": { "my_ems": { ... } },
  "tenseigan_patterns": { "my_tenseigan": { ... } }
}
</code></pre>
<p><strong>New format:</strong></p>
<pre><code class="language-json">{
  "custom_sharingan": { "my_lineage": { /* MS + EMS + Rinnegan all in one */ } },
  "custom_byakugan": { "my_lineage": { /* Byakugan + Tenseigan + TCM in one */ } }
}
</code></pre>
<hr>
<h2>Tips &amp; Best Practices</h2>
<ol>
<li><strong>Start simple:</strong> Create one lineage first and test it</li>
<li><strong>Backup your config:</strong> Keep a copy before making changes</li>
<li><strong>Use unique IDs:</strong> Lineage IDs should be lowercase with underscores (<code>my_lineage</code>)</li>
<li><strong>Test with built-in textures first:</strong> Then create custom ones</li>
<li><strong>Balance abilities:</strong> Don't give one lineage all the best abilities</li>
<li><strong>Set <code>allow_others: false</code></strong> on all player-specific entries to prevent incorrect lineage assignment</li>
<li><strong>Use <code>allow_others: true</code></strong> for server-wide patterns that admins can assign to anyone</li>
<li><strong>Use empty strings <code>""</code> instead of <code>null</code></strong> for texture fields you want to leave as default — this keeps the field visible in the JSON for future editing</li>
<li><strong>Re-equip after config changes:</strong> Existing helmet items cache the lineage NBT — players must remove and re-equip the helmet after a config change or <code>/dojutsu reload</code></li>
</ol>
<hr>
<h2>Need Help?</h2>
<ul>
<li>Check the console for <code>[CustomDojutsu]</code> error messages</li>
<li>Verify your JSON syntax at <a href="https://jsonlint.com/">jsonlint.com</a></li>
<li>Make sure UUIDs are correct (with dashes)</li>
<li>Ensure resource pack is enabled if using custom textures</li>
<li>Download the example packs from GitHub as templates</li>
</ul>
<p>Happy creating! 🔴⚫</p></body></html><!--EndFragment-->
</body>
</html># Custom Dojutsu Lineages Guide

This guide explains how to create custom Sharingan lineages (Tomoe → Mangekyo → EMS → Rinnegan / Rinne-Tomoe / Rinne Sharingan) and Byakugan lineages (Byakugan → Tenseigan → TCM) for **Dynamic Dojutsu**.

---

## Table of Contents

1. [[Getting Started](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#getting-started)](#getting-started)
2. [[Finding Your UUID](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#finding-your-uuid)](#finding-your-uuid)
3. [[Custom Sharingan Lineages](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#custom-sharingan-lineages)](#custom-sharingan-lineages)
4. [[Rinnegan Progression](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#rinnegan-progression)](#rinnegan-progression)
5. [[Custom Byakugan Lineages](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#custom-byakugan-lineages)](#custom-byakugan-lineages)
6. [[Custom Ketsuryugan Lineages](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#custom-ketsuryugan-lineages)](#custom-ketsuryugan-lineages)
7. [[Available Abilities](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#available-abilities)](#available-abilities)
8. [[Creating Textures](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#creating-textures)](#creating-textures)
9. [[Example Resource Packs](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#example-resource-packs)](#example-resource-packs)
10. [[Complete Example Config](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#complete-example-config)](#complete-example-config)
11. [[Admin Commands](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#admin-commands)](#admin-commands)
12. [[Troubleshooting](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#troubleshooting)](#troubleshooting)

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
| `ems_abilities` | No | Abilities available at EMS stage — **must include `"susanoo"` to enable Susanoo** |
| `rinnegan_texture` | No | Custom **pure Rinnegan** texture (both eyes become Rinnegan) |
| `rinne_tomoe_texture` | No | Custom **Rinne-Tomoe** texture (one Rinnegan + one EMS eye, pattern-specific) |
| `rinne_sharingan_texture` | No | Custom **Rinne Sharingan** texture (nine-tomoe forehead eye from Ten Tails / Chakra Fruit) |
| `can_evolve_to_rinnegan` | No | Whether EMS can evolve to Rinnegan (default: `true`) |
| `susanoo_color` | No | Susanoo color: `red`, `blue`, `purple`, `gold`, `green`, etc. |

*Use either `player_uuid` OR `player_uuids` (or both)

### ⚠️ Important: Susanoo Requires Explicit Entry

For custom lineages, **Susanoo is NOT granted automatically**. You must include `"susanoo"` in the `ems_abilities` list or the player will not be able to use it and it will not appear in the tooltip:

```json
"ems_abilities": ["amaterasu", "tsukuyomi", "susanoo"]
```

> **Note:** `"susanoo"` is treated as a special flag — it is tracked separately from the 4 regular ability slots (R/G/V/C keys). You can have up to 4 regular abilities AND Susanoo simultaneously. The position of `"susanoo"` in the list doesn't matter; its presence alone is enough to enable it.

Built-in patterns (itachi, sasuke, madara, etc.) always have Susanoo access without needing it listed.

### Using Byakugan Abilities on a Sharingan

Custom Sharingan lineages can use Byakugan abilities in their ability slots. This allows a player to have Byakugan-style techniques while still wearing a Sharingan helmet and having access to Susanoo (if `"susanoo"` is also included):

```json
"ems_abilities": ["byakugan_vision", "vacuum_palm", "eight_trigrams_64_palms", "kaiten"]
```

See the [[Available Abilities](https://claude.ai/chat/a1321582-5366-4b93-9346-acef30b041fb#available-abilities)](#available-abilities) section for the full list of Byakugan ability IDs.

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
    "example_full": {
      "display_name": "Full Progression Example",
      "player_uuid": "your-uuid-here",
      "allow_others": false,

      "ms_texture": "mycustompack:textures/dojutsu/ms_example.png",
      "ms_abilities": ["amaterasu", "limbo"],

      "ems_texture": "mycustompack:textures/dojutsu/ems_example.png",
      "ems_abilities": ["amaterasu", "limbo", "susanoo"],

      "rinnegan_texture": "mycustompack:textures/dojutsu/rinnegan_example.png",
      "rinne_tomoe_texture": "mycustompack:textures/dojutsu/rinnetomoe_example.png",
      "rinne_sharingan_texture": "mycustompack:textures/dojutsu/rinnesharingan_example.png",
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
      "ems_abilities": ["amaterasu", "kamui", "limbo", "kotoamatsukami", "susanoo"],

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
| `byakugan_texture` | No | Custom Byakugan eye texture — shown when Byakugan is **active** (leave `""` for default) |
| `tenseigan_texture` | No | Custom Tenseigan eye texture |
| `tcm_texture` | No | Custom TCM eye texture |
| `tcm_armor_texture` | No | Custom TCM robe/armor texture path |
| `tcm_particle_color` | No | Hex ARGB color for TCM particles (e.g. `"0x20FF8C00"` for orange) |

> **Note:** `byakugan_texture` only applies when the Byakugan is **active**. The inactive/deactivated state always uses the default white eye texture.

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
| `susanoo` | Giant chakra avatar — **required in `ems_abilities` for custom lineages** | All MS users |

> **Important:** Built-in patterns (itachi, sasuke, etc.) always have Susanoo access. Custom lineages **must** include `"susanoo"` in their `ems_abilities` list or they won't be able to manifest Susanoo and it won't appear in the tooltip.

### Byakugan Abilities

These can be used in Sharingan lineages as well as Byakugan lineages:

| Ability ID | Description |
|------------|-------------|
| `byakugan_vision` | Enhanced 360° vision and chakra sight |
| `vacuum_palm` | Repelling air pressure palm strike |
| `eight_trigrams_64_palms` | Rapid 64-hit chakra point strike combo |
| `kaiten` | Eight Trigrams Revolving Heaven defensive spin |

### Ketsuryugan Abilities

| Ability ID | Description |
|------------|-------------|
| `exploding_human` | Turn targets into living bombs |
| `blood_transformation` | Blood manipulation technique |
| `blood_prison` | Blood-based genjutsu prison |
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
**[[examplepack_option_1.rar](https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_1)](https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_1)**

Uses `shinobiaddon:textures/dynamic/...` paths:
- `shinobiaddon/textures/dynamic/ms/mangekyo_example.png`
- `shinobiaddon/textures/dynamic/ems/ems_example.png`
- `shinobiaddon/textures/dynamic/rinnegan/rinnegan_example.png`
- `shinobiaddon/textures/dynamic/rinnegan/rinnetomoe_example.png`
- `shinobiaddon/textures/dynamic/rinnegan/rinne_sharingan_example.png`
- `shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example.png`
- `shinobiaddon/textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png`

### Option 2: Custom Namespace Structure
**[[examplepack_option_2.rar](https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_2)](https://github.com/1FatPancake/Dynamic-Dojutsu-Wiki/tree/main/examplepack_option_2)**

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

      "ms_texture": "shinobiaddon:textures/dynamic/ms/mangekyo_itachi.png",
      "ms_abilities": ["amaterasu", "tsukuyomi"],

      "ems_texture": "shinobiaddon:textures/dynamic/ems/ems_itachi.png",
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
      "tcm_texture": "shinobiaddon:textures/dynamic/tenseigan/custom/tenseigan_example_tcm.png",
      "tcm_armor_texture": "shinobiaddon:textures/models/armor/tenseigan_chakramode.png",
      "tcm_particle_color": "0x20E0FFFF"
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

1. **Check JSON syntax:** Use [[jsonlint.com](https://jsonlint.com/)](https://jsonlint.com/) to validate
2. **Check console:** Look for `[CustomDojutsu]` messages on startup
3. **Verify UUID format:** Must include dashes (`xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`)
4. **Check `allow_others`:** Set to `false` on all real player entries to prevent incorrect lineage assignment

### Texture Not Showing

1. **Check path format:** `namespace:textures/path/file.png`
2. **Check resource pack:** Make sure it's enabled in-game and the `resourcepacks` folder exists inside your `run/` directory
3. **Check folder structure:** Must be inside `assets/namespace/`
4. **Check file format:** Must be PNG, 2048x512 pixels
5. **Re-equip the helmet:** After deploying config changes, remove and re-equip the helmet to trigger a lineage NBT refresh

### Rinnegan Textures Not Working

1. **Make sure you're using the right field:** `rinnegan_texture` is NOT the same as `rinne_tomoe_texture` or `rinne_sharingan_texture` — they are three separate forms!
2. **Check evolution path:** Custom patterns can only evolve to pure Rinnegan, not Rinne-Tomoe (unless the pattern is in the supported list)
3. **Rinne Sharingan** requires Ten Tails jinchuriki status or Chakra Fruit — it won't activate just from having EMS/Rinnegan

### Abilities Not Working

1. **Check spelling:** Ability IDs are lowercase with underscores
2. **Check array format:** Must be `["ability1", "ability2"]`
3. **Check form:** MS abilities require MS form, EMS abilities require EMS form
4. **Susanoo missing:** Custom lineages **must** include `"susanoo"` in `ems_abilities` — it is not automatic

### Susanoo Showing When It Shouldn't (or Not Showing When It Should)

- Susanoo visibility in the tooltip and ability activation are both controlled by whether `"susanoo"` appears in `ms_abilities` or `ems_abilities`
- If Susanoo is showing for a lineage that shouldn't have it, verify the entry does **not** contain `"susanoo"` in either list
- If Susanoo is missing for a lineage that should have it, add `"susanoo"` to `ems_abilities`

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
  "custom_byakugan": { "my_lineage": { /* Byakugan + Tenseigan + TCM in one */ } }
}
```

---

## Tips & Best Practices

1. **Start simple:** Create one lineage first and test it
2. **Backup your config:** Keep a copy before making changes
3. **Use unique IDs:** Lineage IDs should be lowercase with underscores (`my_lineage`)
4. **Test with built-in textures first:** Then create custom ones
5. **Balance abilities:** Don't give one lineage all the best abilities
6. **Set `allow_others: false`** on all player-specific entries to prevent incorrect lineage assignment
7. **Use `allow_others: true`** for server-wide patterns that admins can assign to anyone
8. **Use empty strings `""` instead of `null`** for texture fields you want to leave as default — this keeps the field visible in the JSON for future editing
9. **Re-equip after config changes:** Existing helmet items cache the lineage NBT — players must remove and re-equip the helmet after a config change or `/dojutsu reload`

---

## Need Help?

- Check the console for `[CustomDojutsu]` error messages
- Verify your JSON syntax at [[jsonlint.com](https://jsonlint.com/)](https://jsonlint.com/)
- Make sure UUIDs are correct (with dashes)
- Ensure resource pack is enabled if using custom textures
- Download the example packs from GitHub as templates

Happy creating! 🔴⚫