# Gundam for OpenIDEA

A data-only theme plugin for [OpenIDEA](https://github.com/l0ng-ai/openidea) with two
original, Gundam-inspired palettes: **Gundam Dark** and **Gundam Light**. Both use
white armour, blue frame, red trim and yellow vents as restrained accents in the UI
and editor.

No WebAssembly, no capabilities, no permissions: the package is manifest + JSON.

## Install

- **Folder:** Settings › Plugins › gear › *Install Plugin from Disk…* → this
  directory.
- **Dev loop:** `openidea-plugin link .`, then Settings › Plugins › *Reload*.

Then pick **Gundam Dark** or **Gundam Light** in *Settings › Appearance › Theme*.

## Background behavior

Each theme includes a text-free SVG line-art composition anchored on the right, leaving
the code area open on the left. Gundam Dark uses a 32% opacity image with scaled fill;
Gundam Light uses a 22% opacity image at its native size. Gundam Dark provides glass
defaults (58% workbench solidity, 82% popup solidity, 12px blur, and 120% saturation).
A user-selected background image or glass setting overrides these theme defaults.

## Repository layout

```
plugin.toml                     manifest (id fajrizky.gundam, API ^1.0, 2 themes)
themes/                         theme JSON + editor-scheme JSON
images/                         original right-anchored background line art
```
EOF
