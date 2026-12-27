# Gundam for OpenIDEA

A data-only **Gundam Light** theme plugin for [OpenIDEA](https://github.com/l0ng-ai/openidea).
Its palette takes restrained cues from RX-78-2 white armour, blue frame, red trim,
and yellow vents across the UI and editor.

No WebAssembly, no capabilities, no permissions: the package is manifest + JSON.

## Install

- **Folder:** Settings › Plugins › gear › *Install Plugin from Disk…* → this
  directory.
- **Dev loop:** `openidea-plugin link .`, then Settings › Plugins › *Reload*.

Then pick **Gundam Light** in *Settings › Appearance › Theme*.

## Background behavior

The theme includes a text-free SVG line-art composition anchored on the right, leaving
the code area open on the left. Its 22% opacity and native-size fill keep the artwork
subtle. A user-selected background image or glass setting overrides theme defaults.

## Repository layout

```
plugin.toml                     manifest (id fajrizky.gundam, API ^1.0, 1 theme)
themes/                         theme JSON + editor-scheme JSON
images/                         original right-anchored line art
```
EOF
