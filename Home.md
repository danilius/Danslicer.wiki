# Danslicer user guide

Danslicer prepares models for resin printing in three workspaces: **Layout**, **Support**, and **Slicing**. Start with a model, arrange it on the plate, add supports, then inspect and export its layers. **[Download the latest release](https://github.com/danilius/Danslicer/releases/latest)** to get started: **[v1.0.0 — Build 1](https://github.com/danilius/Danslicer/releases/tag/v1.0.0)** provides a portable Windows x64 app with no installer or separate .NET installation required. See [Getting started](https://github.com/danilius/Danslicer/wiki/Getting-started) for download and launch instructions.

![Horse bust with supports in Danslicer's Support workspace](https://raw.githubusercontent.com/wiki/danilius/Danslicer/images/horse-bust.png)

Horse model: [Horse Bust 2 by Ninomalbinho](https://www.printables.com/model/1529173-horse-bust-2).

## Learn the workflow

| Page | What you will find |
| --- | --- |
| [Getting started](https://github.com/danilius/Danslicer/wiki/Getting-started) | Download or build, launch, and follow the first model-to-print workflow |
| [Layout and projects](https://github.com/danilius/Danslicer/wiki/Layout-and-projects) | Import, save, reload, select, transform, duplicate, mirror, and place objects |
| [Navigation and visibility](https://github.com/danilius/Danslicer/wiki/Navigation-and-visibility) | Camera, view cube, support display, isolation, and selection through models |
| [Support settings](https://github.com/danilius/Danslicer/wiki/Support-settings) | Presets and every exposed contact, member, base, grid, reinforcement, and generation setting |
| [Manual and guided supports](https://github.com/danilius/Danslicer/wiki/Manual-and-guided-supports) | Single contacts, lines, polygons, edges, rings, contours, densify, thin, and editing |
| [Regions and islands](https://github.com/danilius/Danslicer/wiki/Regions-and-islands) | Paint support or keep-clean areas and find unsupported islands |
| [Parenting and bracing](https://github.com/danilius/Danslicer/wiki/Parenting-and-bracing) | Structure previews, grouping contacts, automatic and manual braces |
| [Rafts](https://github.com/danilius/Danslicer/wiki/Rafts) | Plate and web rafts, dimensions, and scraper lips |
| [Printers, resins, and slicing](https://github.com/danilius/Danslicer/wiki/Printers-resins-and-slicing) | Printer editor, resin recipes, print settings, layers, estimates, and UVtools |
| [Printer compatibility](https://github.com/danilius/Danslicer/wiki/Printer-compatibility) | Native formats and their limits |
| [Preferences](https://github.com/danilius/Danslicer/wiki/Preferences) | Appearance, rendering, keymap, external tools, and SpaceMouse |
| [Keyboard shortcuts](https://github.com/danilius/Danslicer/wiki/Keyboard-shortcuts) | Application shortcuts, mode-specific keys, and mouse gestures |
| [Command line](https://github.com/danilius/Danslicer/wiki/Command-line) | Slicing, inspection, checks, tips, routing, and benchmarks |
| [Troubleshooting](https://github.com/danilius/Danslicer/wiki/Troubleshooting) | Common causes of unavailable commands, missing supports, and export problems |

## Conventions

- Lengths are **millimetres**, angles **degrees**, exposure/delay **seconds**, and peel speeds **mm/min**, unless a field explicitly says otherwise.
- A **tip/contact** touches the model; a **branch** connects it to a **trunk**; a **base** anchors a trunk to the plate. **Parenting** reorganizes those connections. **Bracing** joins neighbouring support members.
- Shortcuts assume the default keymap and focus in the viewport. Text editors and active tools consume keys differently.
- Screenshots are existing September 2026 UI/renderer captures. They illustrate controls and sample geometry; example values are not calibrated print recipes. Some UI captures omit the GPU-rendered model.
- The guide describes the September 15 source. Release v1.0.0 Build 1 includes manual braces and structure previews; older builds may differ.

The Markdown source and images also live in the main repository under `docs/wiki`.
