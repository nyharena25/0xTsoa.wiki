<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Configuration Schema Reference

Complete field-by-field reference for `schema/config.schema.json` and `src/lib/schema.ts`.

---

## Source of Truth

The authoritative schema is defined with **Zod 4** in [`src/lib/schema.ts`](https://github.com/nyharena25/0xTsoa/blob/main/src/lib/schema.ts) (`configSchema`) and exported to Draft-07 JSON Schema at [`schema/config.schema.json`](https://github.com/nyharena25/0xTsoa/blob/main/schema/config.schema.json) by running `npm run schema` (`scripts/generate-schema.ts`).

### File Location and Naming Rules
- **File Path**: `configs/<author.github>/<slug>.json`
- **Folder Matching**: The parent folder `<author.github>` must match `author.github` (case-insensitive check in `scripts/validate-configs.ts`).
- **Slug Pattern (`SLUG_RE`)**: `^[a-z0-9][a-z0-9-]{2,47}$` (3 to 48 characters, lowercase alphanumeric start, lowercase letters, digits, and hyphens).
- **Strict Object Validation**: `additionalProperties: false` (`.strict()`). Any unrecognized property causes validation to fail.

---

## Top-Level Properties

| Property | Type | Required | Default | Validation Rules |
| :--- | :--- | :--- | :--- | :--- |
| `$schema` | `string` | Optional | None | Path to the JSON schema (`"../../schema/config.schema.json"`) for editor autocompletion. |
| `name` | `string` | **Required** | None | `minLength: 3`, `maxLength: 80`. Human-readable project name. |
| `author` | `object` | **Required** | None | Object with required `name` and `github` strings. |
| `lang` | `string` | Optional | `"en"` | Enum: `"fr"`, `"en"`. |
| `summary` | `string` | **Required** | None | `minLength: 10`, `maxLength: 200`. Concise one-sentence summary shown on catalogue cards. |
| `description` | `string` | Optional | None | `maxLength: 2000`. Detailed technical description shown on the specification page. |
| `license` | `string` | **Required** | None | Regex: `^[A-Za-z0-9.+-]+( (AND\|OR\|WITH) [A-Za-z0-9.+-]+)*$`. Must be an SPDX identifier (e.g. `"MIT"`, `"GPL-3.0-only"`, `"BSD-3-Clause"`). |
| `version` | `string` | Optional | None | `maxLength: 40`. Automatically updated nightly by `scripts/sync-upstream.ts` from upstream Git tags. |
| `updatedAt` | `string` | **Required** | None | Regex: `^\d{4}-\d{2}-\d{2}$` (`YYYY-MM-DD`). Automatically updated when `sync-upstream.ts` detects a newer commit. |
| `distros` | `string[]` | **Required** | None | `minItems: 1`, `maxItems: 8`. Allowed enum values listed below. |
| `category` | `string` | Optional | `"dotfiles"` | Desktop part enum (17 values listed below). |
| `wm` | `string` | **Required** | None | Window manager / compositor / DE enum (21 values listed below). |
| `themeStyle` | `string` | Optional | `"minimalist"` | Aesthetic style / palette enum (14 values listed below). |
| `displayServer` | `string` | **Required** | None | Enum: `"wayland"`, `"x11"`, `"both"`. |
| `tags` | `string[]` | Optional | `[]` | `maxItems: 10`. Each item must match `^[a-z0-9][a-z0-9-]{0,29}$` (1 to 30 chars, lowercase letters, digits, hyphens). |
| `specs` | `object` | Optional | `{}` | Component metadata object (`bar`, `terminal`, `launcher`, `notifications`, `theme`, `shell`, `editor`). |
| `screenshots` | `object[]` | **Required** | None | `minItems: 1`, `maxItems: 8`. Array of screenshot objects. |
| `source` | `object` | **Required** | None | Upstream repository metadata (`repo`, `ref`, `readme`). |
| `install` | `object` | **Required** | None | Installation steps (`steps`) and optional `script` and `packages`. |
| `keybindings` | `object[]` | Optional | `[]` | `maxItems: 30`. Array of keyboard shortcut objects. |
| `example` | `boolean` | Optional | `false` | Boolean flag for synthetic example configs. Defaults to `false`. |

---

## Nested Objects Reference

### `author` (Required)

| Property | Type | Required | Validation Rules |
| :--- | :--- | :--- | :--- |
| `author.name` | `string` | **Required** | `minLength: 1`, `maxLength: 60`. Author display name. |
| `author.github` | `string` | **Required** | Regex: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,38})$`. Must match the parent folder name under `configs/`. |

### `specs` (Optional, defaults to `{}`)

| Property | Type | Required | Validation Rules |
| :--- | :--- | :--- | :--- |
| `specs.bar` | `string` | Optional | `maxLength: 60` (e.g. `"Waybar"`, `"Polybar"`). |
| `specs.terminal` | `string` | Optional | `maxLength: 60` (e.g. `"Kitty"`, `"Foot"`, `"Alacritty"`). |
| `specs.launcher` | `string` | Optional | `maxLength: 60` (e.g. `"Rofi"`, `"Fuzzel"`, `"Wofi"`). |
| `specs.notifications` | `string` | Optional | `maxLength: 60` (e.g. `"Dunst"`, `"Mako"`, `"SwayNC"`). |
| `specs.theme` | `string` | Optional | `maxLength: 80` (e.g. `"Catppuccin Mocha"`, `"Nordic Frost"`). |
| `specs.shell` | `string` | Optional | `maxLength: 60` (e.g. `"zsh"`, `"fish"`, `"bash"`). |
| `specs.editor` | `string` | Optional | `maxLength: 60` (e.g. `"Neovim"`, `"Helix"`). |

### `screenshots[]` (Required, 1 to 8 items)

| Property | Type | Required | Validation Rules |
| :--- | :--- | :--- | :--- |
| `screenshots[].url` | `string` | **Required** | `minLength: 1`. Must start with `/` or `./` (local file in `public/`) or `https://` on one of `ALLOWED_IMAGE_HOSTS`: `raw.githubusercontent.com`, `user-images.githubusercontent.com`, `private-user-images.githubusercontent.com`, `github.com`, `i.imgur.com`, `i.redd.it`, `codeberg.org`, `gitlab.com`. |
| `screenshots[].alt` | `string` | **Required** | `minLength: 5`, `maxLength: 200`. Accessible alt text. |
| `screenshots[].caption` | `string` | Optional | `maxLength: 60`. Optional label displayed over the screenshot (e.g. `"01_DESKTOP.RAW"`). |

### `source` (Required)

| Property | Type | Required | Default | Validation Rules |
| :--- | :--- | :--- | :--- | :--- |
| `source.repo` | `string` | **Required** | None | Format `uri`, regex `^https://(?:github\.com\|gitlab\.com\|codeberg\.org)/[^/]+/[^/]+`. |
| `source.ref` | `string` | **Required** | None | Regex `^(?:[0-9a-f]{40}\|(v?\d+(\.\d+)*([-+._][0-9A-Za-z.-]+)?\|release-[0-9A-Za-z.-]+))$`. Must pass `isPinnedRef()` (never `main`, `master`, `dev`, `develop`, `HEAD`, `latest`, `trunk`). |
| `source.readme` | `string` | Optional | `"README.md"` | Regex `^[\w./-]+\.(md\|markdown)$`. Relative path to the README in the upstream repo. |

### `install` (Required)

| Property | Type | Required | Default | Validation Rules |
| :--- | :--- | :--- | :--- | :--- |
| `install.steps` | `object[]` | **Required** | None | `minItems: 1`, `maxItems: 3`. Each step `id` may appear at most once. |
| `install.steps[].id` | `string` | **Required** | None | Enum: `"deps"`, `"dotfiles"`, `"reload"`. |
| `install.steps[].title` | `string` | **Required** | None | `minLength: 3`, `maxLength: 80`. |
| `install.steps[].commands` | `string[]` | **Required** | None | `minItems: 1`, `maxItems: 30`. Each command string has `minLength: 1`, `maxLength: 500`. |
| `install.script` | `object` | Optional | None | Optional external `.sh` installer metadata. |
| `install.script.url` | `string` | **Required** (if `script` set) | None | Raw file `https://` URL on `raw.githubusercontent.com`, `github.com`, `gitlab.com`, or `codeberg.org` pinned to a 40-char commit SHA or version tag. |
| `install.script.sha256` | `string` | **Required** (if `script` set) | None | Regex `^[0-9a-f]{64}$` (64 lowercase hex characters). |
| `install.script.shell` | `string` | Optional | `"bash"` | Enum: `"sh"`, `"bash"`. |
| `install.packages` | `object[]` | Optional | `[]` | `maxItems: 6`. Each item requires `type` (`"tar.gz"`, `"zip"`, `"deb"`, `"rpm"`, `"aur"`, `"nix"`, `"flatpak"`) and `url` (`^https://`). |

### `keybindings[]` (Optional, defaults to `[]`, up to 30 items)

| Property | Type | Required | Validation Rules |
| :--- | :--- | :--- | :--- |
| `keybindings[].keys` | `string` | **Required** | `maxLength: 40` (e.g. `"SUPER + Return"`). |
| `keybindings[].action` | `string` | **Required** | `maxLength: 80` (e.g. `"exec, kitty"`). |
| `keybindings[].effect` | `string` | Optional | `maxLength: 120` (e.g. `"Open terminal"`). |

---

## Enumerated Values and UI Labels (`src/lib/schema.ts`)

### `category` (`CATEGORIES` / `CATEGORY_LABELS`)

| Schema Key | UI Label |
| :--- | :--- |
| `dotfiles` | Dotfiles & full rices |
| `wm` | WM & compositors |
| `bar` | Bars & panels |
| `widgets` | Widgets & shells |
| `launcher` | Launchers & menus |
| `notifications` | Notifications |
| `dock` | Docks |
| `icons` | Icon themes |
| `cursors` | Cursor themes |
| `gtk-theme` | GTK & shell themes |
| `colorscheme` | Color schemes & generators |
| `login` | Login & greeters |
| `lockscreen` | Lock screens |
| `boot` | Boot (GRUB / Plymouth) |
| `extension` | DE extensions |
| `tool` | Tools & utilities |
| `resource` | Lists & guides |

### `wm` (`WMS` / `WM_LABELS`)

| Schema Key | UI Label | Schema Key | UI Label |
| :--- | :--- | :--- | :--- |
| `hyprland` | Hyprland | `dwm` | dwm |
| `sway` | Sway | `herbstluftwm` | herbstluftwm |
| `river` | River | `openbox` | Openbox |
| `niri` | niri | `gnome` | GNOME |
| `wayfire` | Wayfire | `kde` | KDE Plasma |
| `labwc` | labwc | `xfce` | Xfce |
| `i3` | i3 | `cinnamon` | Cinnamon |
| `bspwm` | bspwm | `cosmic` | COSMIC |
| `awesome` | AwesomeWM | `any` | Any WM / DE |
| `qtile` | Qtile | `other` | Other |
| `xmonad` | XMonad | | |

### `themeStyle` (`THEME_STYLES` / `STYLE_LABELS`)

| Schema Key | UI Label | Schema Key | UI Label |
| :--- | :--- | :--- | :--- |
| `minimalist` | Minimalist | `solarized` | Solarized |
| `cyberpunk` | Cyberpunk | `monochrome` | Monochrome |
| `nord` | Nord | `rose-pine` | Rosé Pine |
| `gruvbox` | Gruvbox | `material` | Material |
| `dracula` | Dracula | `macos` | macOS-like |
| `tokyo-night` | Tokyo Night | `dynamic` | Wallpaper-based |
| `catppuccin` | Catppuccin | `other` | Other |

### `distros` (`DISTROS` / `DISTRO_LABELS`)

| Schema Key | UI Label | Schema Key | UI Label |
| :--- | :--- | :--- | :--- |
| `arch` | Arch Linux | `mint` | Linux Mint |
| `endeavouros` | EndeavourOS | `void` | Void Linux |
| `manjaro` | Manjaro | `opensuse` | openSUSE |
| `fedora` | Fedora | `gentoo` | Gentoo |
| `nixos` | NixOS | `alpine` | Alpine |
| `debian` | Debian | `any` | Any distro |
| `ubuntu` | Ubuntu | | |

---

## Schema v1.1 Additive Declarative Deployment (`deploy`)

Schema v1.1 adds an optional top-level `deploy` object so the pure-Rust `zerotsoa` CLI can deploy dotfiles natively (**Tier 1**, zero shell execution) with atomic BLAKE3 backups and rollback:

| Field | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `deploy.strategy` | `'copy' \| 'symlink'` | Optional (default `'copy'`) | Preferred deployment hint; `zerotsoa` uses copy mode by default unless `--link` is passed. |
| `deploy.mappings` | `Array<{ from, to, executable? }>` | `1`–`64` mappings | Repo-relative `from` file/directory mapped to a `$HOME`-relative `to` target (`~/...`). Rejects `..`, shell metacharacters, and protected paths (`~/.ssh`, `~/.gnupg`, `~/.aws`, `~/.kube`, `~/.pki`, `~/.password-store`, `~/.config/gh`, `~/.config/0xtsoa`, `~/.local/state/0xtsoa`). |
| `deploy.packages` | `Record<string, string[]>` | Optional | Canonical package names grouped by `common` or distro key (`arch`, `fedora`, `ubuntu`, etc.), translated across distributions via `registry/packages.json`. |
| `deploy.postReload` | `string[]` | Optional (`<= 5` commands) | Allowed session-reload commands (`hyprctl reload`, `swaymsg reload`, `i3-msg reload`, etc.). |

```json
"deploy": {
  "strategy": "copy",
  "mappings": [
    { "from": "waybar", "to": "~/.config/waybar" }
  ],
  "packages": {
    "common": ["waybar"]
  },
  "postReload": ["killall -SIGUSR2 waybar"]
}
```

---

## Complete Valid Example (`schema/example.config.json`)

```json
{
  "$schema": "../../schema/config.schema.json",
  "name": "My Clean Setup",
  "author": {
    "name": "My Name",
    "github": "my-handle"
  },
  "lang": "en",
  "summary": "Minimal Hyprland desktop with Waybar and Kitty on Arch Linux.",
  "description": "Optional long description: layout philosophy, workflow, ergonomics tips.",
  "license": "MIT",
  "version": "v1.0.0",
  "updatedAt": "2026-10-15",
  "distros": [
    "arch"
  ],
  "category": "dotfiles",
  "wm": "hyprland",
  "themeStyle": "monochrome",
  "displayServer": "wayland",
  "tags": [
    "hyprland",
    "arch"
  ],
  "specs": {
    "bar": "Waybar",
    "terminal": "Kitty",
    "launcher": "Rofi",
    "notifications": "Dunst",
    "theme": "Paper Monochrome",
    "shell": "zsh",
    "editor": "Neovim"
  },
  "screenshots": [
    {
      "url": "https://raw.githubusercontent.com/my-handle/dots/v1.0.0/preview.png",
      "alt": "Screenshot of my desktop",
      "caption": "01_DESKTOP.RAW"
    }
  ],
  "source": {
    "repo": "https://github.com/my-handle/dots",
    "ref": "v1.0.0",
    "readme": "README.md"
  },
  "install": {
    "script": {
      "url": "https://raw.githubusercontent.com/my-handle/dots/v1.0.0/install.sh",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "shell": "bash"
    },
    "steps": [
      {
        "id": "deps",
        "title": "Install dependencies",
        "commands": [
          "sudo pacman -S --needed hyprland waybar kitty rofi-wayland dunst"
        ]
      },
      {
        "id": "dotfiles",
        "title": "Deploy dotfiles",
        "commands": [
          "git clone --branch v1.0.0 https://github.com/my-handle/dots ~/dots",
          "cp -r ~/dots/.config/* ~/.config/"
        ]
      },
      {
        "id": "reload",
        "title": "Reload Hyprland",
        "commands": [
          "hyprctl reload"
        ]
      }
    ],
    "packages": []
  },
  "keybindings": [
    {
      "keys": "SUPER + Return",
      "action": "exec, kitty",
      "effect": "Open terminal"
    },
    {
      "keys": "SUPER + Q",
      "action": "killactive",
      "effect": "Close window"
    }
  ]
}
```

---

**Previous**: [Submitting a Configuration](Submitting-a-Configuration) | **Next**: [Security Model](Security-Model)
