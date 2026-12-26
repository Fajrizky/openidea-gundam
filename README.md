# Gundam for OpenIDEA

A data-only theme plugin for [OpenIDEA](https://github.com/l0ng-ai/openidea): a dark
theme inspired by the RX-78-2 Gundam (white armour, blue frame, red accent, yellow
highlights).

No WebAssembly, no capabilities, no permissions: the package is manifest + JSON.

## Install

- **Folder:** Settings › Plugins › gear › *Install Plugin from Disk…* → this
  directory.
- **Dev loop:** `openidea-plugin link .`, then Settings › Plugins › *Reload*.

Then pick **Gundam** in *Settings › Appearance › Theme*.

## Repository layout

```
plugin.toml                     manifest (id fajrizky.gundam, API ^1.0, 1 theme)
themes/                         theme JSON + editor-scheme JSON
```
EOF