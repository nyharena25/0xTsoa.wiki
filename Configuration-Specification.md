# 📐 Configuration Specification

Each setup is one JSON file that follows `schema/config.schema.json`.

## Top-level fields

| Field | Description |
| --- | --- |
| `$schema` | `"../../schema/config.schema.json"`, which turns on editor autocompletion |
| `name` | Name shown to readers |
| `author` | `{ name, github }` |
| `lang` | Content language (for example `en`) |
| `summary` | One-sentence pitch |
| `description` | Optional longer explanation |
| `license` | License of the upstream dotfiles |
| `version` / `updatedAt` | Release label and date (`YYYY-MM-DD`) |
| `distros` | For example `["arch", "fedora"]` |
| `wm` | Window manager or compositor (`hyprland`, `sway`, `niri`, `i3`, `bspwm`…) |
| `themeStyle` | Style family (`minimalist`, `monochrome`…) |
| `displayServer` | `wayland`, `x11` or `both` |
| `tags` | Free keywords |
| `specs` | Bar, terminal, launcher, notifications, theme, shell, editor, `ramIdleMiB`, `batteryProfile` |
| `screenshots` | `[{ url, alt, caption }]` from approved hosts only |
| `source` | `{ repo, ref, readme }`, where `ref` must be a commit SHA or a tag |
| `install` | Optional script `{ url, sha256, shell }`, ordered `steps[]`, `packages[]` |
| `keybindings` | `[{ keys, action, effect }]` |

## Minimal example

```json
{
  "$schema": "../../schema/config.schema.json",
  "name": "My Clean Setup",
  "author": { "name": "My Name", "github": "my-handle" },
  "lang": "en",
  "summary": "Minimal Hyprland desktop with Waybar and Kitty on Arch Linux.",
  "license": "MIT",
  "version": "v1.0.0",
  "updatedAt": "2026-10-15",
  "distros": ["arch"],
  "wm": "hyprland",
  "themeStyle": "monochrome",
  "displayServer": "wayland",
  "tags": ["hyprland", "arch"],
  "source": {
    "repo": "https://github.com/my-handle/dots",
    "ref": "v1.0.0",
    "readme": "README.md"
  }
}
```
📄 The full reference example is in schema/example.config.json.
