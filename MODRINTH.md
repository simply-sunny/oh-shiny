# Modrinth release sheet

This file is the source of truth for the Modrinth project settings, version metadata, and listing body. The listing body starts after the horizontal rule. Also on [CurseForge](https://www.curseforge.com/minecraft/shaders/oh-shiny) (project `1769227`, slug `oh-shiny`), with the same icon and gallery.

## Project settings

| Field | Value |
| --- | --- |
| Title | **oh shiny!** |
| Slug | `oh-shiny-shaders` (`oh-shiny` belongs to another author's mod) |
| Project type | Shader |
| Project ID | `1YIPfAv7` (approved) |
| Summary | A Minecraft shader pack derived from ohjey’s Metallum Extra shaders, with colored lighting, soft shadows, reflective water, and a cinematic sky. |
| License | MIT |
| Environment | Client-side only |
| Featured categories | `colored-lighting`, `realistic`, `reflections` |
| Additional categories | `atmosphere`, `bloom`, `foliage`, `medium`, `shadows` |
| Source | https://github.com/simply-sunny/oh-shiny |
| Issues | https://github.com/simply-sunny/oh-shiny/issues |
| Wiki / docs | *(none)* |
| Discord | *(none)* |
| Donation links | *(none)* |
| Icon | `branding/icon.png` (512×512, also the pack icon in the zip) |
| Gallery | Sunset (featured), Moon, Night sky, Village at night (`screenshots/village.webp`) |

## Version metadata

Upload one Modrinth version per release zip, version number as in `VERSION`, channel `release`, loader `iris`. The name is `oh shiny!` everywhere, the zip (`oh shiny! <version>.zip`, from `tools/build.py`) included. Only 1.5.2 was named `oh shiny 1.5.2.zip`.

| File | Version ID | Modrinth `game_versions` |
| --- | --- | --- |
| `oh shiny! 1.5.3.zip` | `C3cDfb3J` | `26.1`, `26.1.1`, `26.1.2`, `26.2`, `26.3` |
| `oh shiny! 1.5.4.zip` | `fZXojQjS` | `1.20.1` to `1.21.11`, `26.1`, `26.1.1`, `26.1.2`, `26.2`, `26.3` |
| `oh shiny! 1.5.5.zip` | `hluG0SYr` | `1.20.1` to `1.21.11`, `26.1`, `26.1.1`, `26.1.2`, `26.2`, `26.3`, `26.4`, `26.4.1` |
| `oh shiny 1.5.2.zip` | `TLPia51L` | `26.1`, `26.1.1`, `26.1.2`, `26.2`, `26.3` |
| `oh shiny! 1.5.1.zip` | `U2kVimHR` | `26.1`, `26.1.1`, `26.1.2`, `26.2`, `26.3` |

Version name format: `oh shiny! 1.5.3`. Versions before 1.5.1 are on GitHub Releases only.

Upload with `tools/publish.py`.

| File | CurseForge file ID |
| --- | --- |
| `oh shiny! 1.5.3.zip` | `9423433` |
| `oh shiny! 1.5.4.zip` | `9446418` |
| `oh shiny! 1.5.5.zip` | `10609884` |

Earlier CurseForge file IDs aren't recorded.

---

# oh shiny!

A standalone shader pack based on [Metallum Extra](https://github.com/ohjey/metallum-extra), with colored lighting, soft shadows, reflective water and a cinematic sky.

## Features

- Colored lighting and held item lighting
- Soft and pixelated shadows
- Reflective water, ripples and caustics
- Customizable skies, sunsets, fog and sun rays
- Bloom, ambient occlusion and waving foliage
- TAA, FXAA, sharpening and color grading
- Distant Horizons and Voxy support
- Low, Medium, High and Ultra presets

## Changes from Metallum Extra

- Standalone shader pack with configurable settings
- Improved shadow stability and filtering
- Additional anti-aliasing and post-processing options
- Improved water, shadows, ambient occlusion and emissive lighting performance
- Expanded lighting and atmospheric customization
- Distant Horizons and Voxy compatibility

## Installation

1. Install Iris and Sodium.
2. Place the downloaded ZIP in your `shaderpacks` folder.
3. Enable oh shiny! under Video Settings → Shader Packs.

For Vulkan, Iris 1.12.3 or newer on Minecraft 26.3 – 26.4.1 is recommended. [Vitrail](https://modrinth.com/mod/vitrail-shaders) is not recommended.

[Metallum](https://modrinth.com/mod/metallum-mc) and [Leadlight](https://github.com/ohjey/leadlight) are no longer recommended on Apple Silicon, now that Iris supports Vulkan.

Medium is the default preset. Lower shadow distance or disable entity shadows for better performance.

## Credits

Originally developed by [ohjey](https://github.com/ohjey) and the Metallum Extra contributors. Adapted into a standalone shader pack and maintained by simply-sunny.

Distributed with the original author's [permission](https://github.com/simply-sunny/oh-shiny/blob/main/docs/permission.png) under the MIT License. The original copyright notice and license are preserved.
