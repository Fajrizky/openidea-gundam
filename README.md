# Gundam for OpenIDEA

A data-only **Gundam Light** and **Gundam Dark** theme plugin for [OpenIDEA](https://github.com/l0ng-ai/openidea).
Its palettes take restrained cues from RX-78-2 white armour, blue frame, red trim,
yellow vents, and green camera sensors across the UI, editor, and terminal.

No WebAssembly, no capabilities, no permissions: the package is manifest + JSON.

## Preview

| Gundam Light | Gundam Dark |
| --- | --- |
| ![Gundam Light preview](images/preview-light.svg) | ![Gundam Dark preview](images/preview-dark.svg) |

## Install

- **Folder:** Settings › Plugins › gear › *Install Plugin from Disk…* → this
  directory.
- **Dev loop:** `openidea-plugin link .`, then Settings › Plugins › *Reload*.

Then pick **Gundam Light** or **Gundam Dark** in *Settings › Appearance › Theme*.

## Background behavior

Each theme includes a text-free SVG line-art composition anchored on the right, leaving
the code area open on the left. Subtle opacity (22% light, 20% dark) and native-size fill
keep the artwork unobtrusive. A user-selected background image or glass setting overrides
theme defaults.

## Repository layout

```
plugin.toml                     manifest (id fajrizky.gundam, API ^1.2, 2 themes)
themes/                         theme JSON + editor-scheme JSON (light & dark)
images/                         original right-anchored line art, icons & previews
.github/workflows/ci.yml        manifest, token parity, and SVG validation
```
