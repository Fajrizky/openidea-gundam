# Gundam for OpenIDEA

A data-only Gundam theme collection for [OpenIDEA](https://github.com/l0ng-ai/openidea),
with coordinated UI palettes, editor schemes, terminal ANSI colors, and original right-anchored line-art backgrounds.

No WebAssembly, no capabilities, no permissions: the package is manifest + JSON.

## Themes

| Theme | Kind | Palette |
| --- | --- | --- |
| **Gundam Light** | Light | RX-78-2 white armour, blue frame, red trim, yellow vents, green sensors |
| **Gundam Dark** | Dark | RX-78-2 dark slate, cockpit blue, red trim, V-fin gold, green sensors |
| **Gundam Char's Zaku II** | Dark | Charcoal-plum, Char crimson, mono-eye pink, Zeon gold, green sensors |
| **Gundam Mk-II Titans** | Dark | Midnight navy, Titans cobalt, crimson trim, amber vents, green sensors |

## Preview

### Gundam Light

![Gundam Light](images/preview-light.png)

### Gundam Dark

![Gundam Dark](images/preview-dark.png)

## Install

- **Folder:** Settings › Plugins › gear › *Install Plugin from Disk…* → this
  directory.
- **Dev loop:** `openidea-plugin link .`, then Settings › Plugins › *Reload*.

Then pick any theme in *Settings › Appearance › Theme*.

## Background behavior

Each theme includes a text-free SVG line-art composition anchored on the right, leaving
the code area open on the left. Subtle opacity (22% light, 20% dark) and native-size fill
keep the artwork unobtrusive. A user-selected background image or glass setting overrides
theme defaults.

## Repository layout

```
plugin.toml                     manifest (id fajrizky.gundam, API ^1.2, 4 themes)
themes/                         theme JSON + editor-scheme JSON (4 variants)
images/                         optimized right-anchored line art, icons & previews
locales/                        Marketplace translations (id, ja, zh-CN)
.github/workflows/ci.yml        manifest, token parity, SVG & locale validation
LICENSE                         MIT License
```
