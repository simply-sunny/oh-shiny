<div align="center">

<img src="screenshots/sunset.webp" width="720" alt="A sunset over the sea with oh shiny!" />

# oh shiny!

[![Modrinth](https://img.shields.io/modrinth/dt/oh-shiny-shaders?logo=modrinth&label=Modrinth&color=1bd96a)](https://modrinth.com/shader/oh-shiny-shaders)
[![CurseForge](https://img.shields.io/curseforge/dt/1769227?logo=curseforge&label=CurseForge&color=f16436)](https://www.curseforge.com/minecraft/shaders/oh-shiny)
[![Release](https://img.shields.io/github/v/release/simply-sunny/oh-shiny?label=release&color=2ea44f)](https://github.com/simply-sunny/oh-shiny/releases)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

</div>

A standalone shader pack based on [Metallum Extra](https://github.com/ohjey/metallum-extra), with colored lighting, soft shadows, reflective water and a customizable sky.

## Features

- Soft or pixel-aligned sun, moon and mob shadows
- Colored block lighting and held item lighting
- Reflective water with ripples and caustics
- Customizable sunsets, sun rays, fog and waving foliage
- Bloom, ambient occlusion, TAA, FXAA, sharpening and color grading
- [Distant Horizons](https://modrinth.com/mod/distanthorizons) and [Voxy](https://modrinth.com/mod/voxy) support with Iris
- Low, Medium, High and Ultra presets

## Installation

1. Install [Iris](https://modrinth.com/mod/iris) and [Sodium](https://modrinth.com/mod/sodium).
2. Download the shader pack from [Modrinth](https://modrinth.com/shader/oh-shiny-shaders) or [GitHub Releases](https://github.com/simply-sunny/oh-shiny/releases) and drop the zip into your `shaderpacks` folder.
3. Enable oh shiny! under Video Settings → Shader Packs.

For Minecraft 1.20.1–26.3, use the OpenGL renderer with Iris builds that do not support Vulkan. [Vitrail](https://modrinth.com/mod/vitrail-shaders) is also an option for Vulkan on 26.2–26.3. On 26.4, Iris 1.12 and newer support Vulkan.

On Apple Silicon, Metallum and Leadlight are no longer recommended. With Iris supporting Vulkan and MoltenVK translating Vulkan to Metal, there is little reason to use a separate renderer for shaders. In my experience, Leadlight offers little performance improvement at the cost of mod compatibility.

Medium is the default preset. Lower the shadow distance or disable mob shadows if you need better performance.

## Credits

Based on the shaders originally built into [Metallum Extra](https://github.com/ohjey/metallum-extra) by [ohjey](https://github.com/ohjey) and contributors. Adapted into a standalone shader pack and maintained by simply-sunny.

Published with the original author's [permission](docs/permission.png) under the [MIT License](LICENSE). The original copyright notice and license are preserved.
