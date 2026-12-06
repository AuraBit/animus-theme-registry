# Animus theme packs

Start with [Amber Desk](https://github.com/YahiaEng/animus-theme-registry/releases/tag/amber-desk-v1.0.1) or create a theme from a preset in **Settings → Themes** and export it. Unzip the pack to edit it in any text editor. ZIP the files at the archive root and import the ZIP to preview the result.

A version 1 pack has four required files.

| File | Contents |
| --- | --- |
| `manifest.json` | `formatVersion: 1`, stable lowercase `id`, `name`, `author`, release `version` such as `1.0.0`, and `license` |
| `light.json` | Complete style values for light appearance |
| `dark.json` | Complete style values for dark appearance |
| `LICENSE.txt` | License terms and attribution for the theme and assets |

The ZIP has a maximum size of 24 MiB compressed or unpacked and allows up to 20 assets. Optional files belong directly under `assets/`. Use letters, numbers, underscores, or hyphens in their filenames. Images must be still PNG or WebP, at most 4096 pixels per side. Fonts must be TTF or OTF. Each asset can be at most 8 MiB.

## Style roles

| Roles | Used for |
| --- | --- |
| `paper`, `panel`, `raised`, `surface` | Writing surface, secondary surfaces, raised controls, and menus or dialogs |
| `text`, `ink`, `muted`, `border` | Interface text, passage text, secondary text, and dividers |
| `accent`, `onAccent`, `link` | Accent controls, their labels, and note links |
| `focus`, `selection`, `caret` | Keyboard focus, selected text or rows, and the writing cursor |
| `error`, `warning`, `disabled` | Feedback and unavailable controls |
| `grid`, `gridColor`, `gridSpacing` | Dotted paper on/off, dot color, and pitch from 8 to 30 logical pixels |
| `size`, `spacing`, `uiScale` | Passage text size 14–32, line height 1–2, and interface font multiplier 0.9–1.3 |
| `radius`, `pagePadding` | Corner radius 0–28 and paper inset 4–36 logical pixels |
| `uiFont`, `headingFont`, `writingFont` | `Inter`, `Kalam`, `serif`, `sans-serif`, `monospace`, or a path such as `assets/display.ttf` |
| `icon`, `background` | Optional paths to a library icon and note paper artwork |

Use `#RRGGBB` for colors. Test text, focus, and selection in each appearance. Android launcher widgets use platform fonts for their text and the active theme's colors and sizing.

For community publication, submit a preview, license, and versioned ZIP through the registry's review workflow. Installed themes can be edited and shared offline. [Animus theme registry](https://github.com/YahiaEng/animus-theme-registry)
