# Animus theme packs

Download [Amber Desk](https://github.com/AuraBit/animus-theme-registry/releases/tag/amber-desk-v1.0.1) or export an installed theme from **Settings → Themes**. Unzip the pack and edit the JSON and assets in a text editor. Use your own ID, name, author and license for a new theme. Keep the ID and increase the release version when updating your own pack.

ZIP the manifest, both appearances, the license and any assets at the archive root, without a wrapping folder. Open **Settings → Themes → Import ZIP**, review the package and use **Preview light** and **Preview dark** in the installed theme’s menu. Select its row to apply it. Check the library, reader and editor in both appearances.

A theme pack has four required files. Animus reads versions 1 through 3 and exports the earliest version that supports the pack's settings.

| File | Contents |
| --- | --- |
| `manifest.json` | `formatVersion` (1, 2, or 3), stable lowercase `id`, `name`, `author`, release `version` such as `1.0.0`, and `license` |
| `light.json` | Complete style values for light appearance |
| `dark.json` | Complete style values for dark appearance |
| `LICENSE.txt` | License terms and attribution for the theme and assets |

The ZIP has a maximum size of 24 MiB compressed or unpacked and allows up to 20 fonts and images. Optional files belong directly under `assets/`. Use letters, numbers, underscores, or hyphens in their filenames. Images must be still PNG or WebP, at most 4096 pixels per side. Fonts must be TTF or OTF. Each font or image can be at most 8 MiB.

## Style roles

| Roles | Used for |
| --- | --- |
| `paper`, `panel`, `raised`, `surface` | Writing surface, secondary surfaces, raised controls, and menus or dialogs |
| `text`, `ink`, `muted`, `border` | Interface text, passage text, secondary text, and dividers |
| `accent`, `onAccent`, `link` | The default accent for that appearance, its labels, and note links |
| `focus`, `selection`, `caret` | Keyboard focus, selected text or rows, and the writing cursor |
| `error`, `warning`, `disabled` | Feedback and unavailable controls |
| `grid`, `gridColor`, `gridSpacing` | Dotted paper on/off, dot color, and pitch from 8 to 30 logical pixels |
| `size`, `spacing`, `uiScale` | Passage text size 14–32, line height 1–2, and interface font multiplier 0.9–1.3 |
| `radius`, `pagePadding` | Corner radius 0–28 and paper inset 4–36 logical pixels |
| `interfaceStyle` | Optional in version 2. Use `modern`, `pastel`, `catppuccin`, `pocket-organizer`, or `classic` for the icon drawings, menu treatments, and toolbar grouping. Version 1 packs use `classic`. |
| `uiFont`, `headingFont`, `writingFont` | `Inter`, `Kalam`, `serif`, `sans-serif`, `monospace`, or a path such as `assets/display.ttf` |
| `icon`, `background` | Optional paths to a library icon and note paper artwork |
| `design` | Optional component settings available in version 3 |

Use `#RRGGBB` for colors. Test text, focus, and selection in each appearance. Android launcher widgets use platform fonts for their text and the active theme's colors and sizing.

## Component styles and icons

Each appearance can define its own `design`. Set `iconFamily` or a component's `motif` to `plain`, `paper`, `pastel`, `retroma`, or `pocket`. For example, set `design.components.button` to style buttons. The other component keys are `tab`, `noteCard`, `search`, `menu`, `library`, `page`, `toolbar`, `graph`, `heading`, and `checklist`.

Each component has an optional `style` and optional overrides in `states` for `rest`, `hover`, `pressed`, `focus`, `selected`, and `disabled`. Style keys include `fill`, `ink`, `edge`, `highlight`, `shadow`, `side`, `depth`, `radius`, `stroke`, and `inset`. Put `controlSize`, `scanlines`, and `noteColors` directly under `design`. Each entry in `noteColors` is an array with the face, edge, and bevel colors.

Optional `light-icons.json` and `dark-icons.json` map action or file roles to paths such as `assets/note.svg`. Use the roles listed in the application icon registry in `app/lib/theme_icon.dart`. Roles with no SVG use the appearance's icon family. An SVG can be up to 64 KiB and must contain a positive `viewBox` and local paths, rectangles, circles, ellipses, polygons, polylines, or lines. Use solid hex colors, `currentColor`, or `none` for fills and strokes. Flatten groups, transforms, and gradients before importing.

Open **Settings → Themes → Component preview** to compare both modes, inspect button states, and preview desktop and foldable widths.

For community publication, publish the ZIP as a versioned GitHub release asset and submit the release link, checksum, license and preview to the [Animus theme registry](https://github.com/AuraBit/animus-theme-registry).
