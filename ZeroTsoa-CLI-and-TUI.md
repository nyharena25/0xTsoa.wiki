# ZeroTsoa CLI & Guided TUI (`zerotsoa`)

Complete guide to everything built for the **`zerotsoa`** Rust CLI, Guided Terminal Interface (TUI), Compatibility Detector Bot, Static Registry API v1, and every command available in `zerotsoa`. Also available as a concise web guide at [`https://0xtsoa.dev/docs/zerotsoa-cli/`](https://0xtsoa.dev/docs/zerotsoa-cli/).

---

## What We Built

The **ZeroTsoa CLI upgrade** turns 0xTsoa from a static web directory into a complete, zero-database Linux desktop configuration manager — while keeping every setup auditable, pinned to immutable commit SHAs, and reversible.

### Architecture & Features Implemented

1. **Additive Schema v1.1 & Static Registry API v1**
   - Added an optional declarative `deploy` block to `schema/config.schema.json` and `src/lib/schema.ts` for Tier 1 safe file deployment, while staying 100% backward-compatible with all 173 existing `install.steps` configs.
   - Built curated cross-distro package translation (`registry/packages.json`, 48 packages mapped across Arch, Fedora, Ubuntu, Debian, NixOS, Void, and openSUSE).
   - Added static build-time API endpoints with zero backend database:
     - `/api/v1/index.json` — full indexed catalog metadata
     - `/api/v1/packages.json` — cross-distro package map
     - `/api/v1/manifest.sha256` — SHA-256 attestation manifest covering all 175 API & config endpoints
     - `/configs/<author>/<slug>/config.json` — verified per-setup configuration JSON
   - Added shared TypeScript/Rust parity test fixtures (`tests/fixtures/install-lint-cases.json`, `tests/fixtures/command-classify-cases.json`) so local CLI validation matches CI rules identically.

2. **Pure-Rust Transactional Engine (`cli/crates/zerotsoa-core`)**
   - Zero C/OpenSSL dependencies (`ureq` + `rustls`, `flate2` rust backend + `tar`).
   - Verified archive extraction from pinned commit tarballs with path-traversal (zip-slip) and symlink escape guards.
   - **Copy-by-default** deployment with opt-in `--link` store-backed symlinks (`zerotsoa switch`).
   - Dry-run conflict previews, unified diffs (`zerotsoa diff`), atomic writes, write-ahead transaction logs (WAL), one-command `zerotsoa rollback` / `rollback --recover`, local `lock.toml` state, and reproducible `Zerotsoafile.toml` bundles.

3. **Creator Publishing & Ownership Verification**
   - Pure-Rust `.git/` auto-discovery (`zerotsoa publish`) inspecting remotes, HEAD commit SHA, and dotfile directories (`hypr`, `waybar`, `rofi`, `kitty`, etc.) to generate a validated Schema v1.1 manifest.
   - GitHub OAuth Device Flow (`zerotsoa login`, credentials stored with `0600` permissions) opening PRs directly against `nyharena25/0xTsoa:dev`.
   - Automated PR ownership verification workflow (`.github/workflows/pr-ownership-check.yml`).

4. **Compatibility Detector Bot (Local & GitHub PR CI)**
   - Automatically detects your laptop's OS and version (`/etc/os-release`), display server (`Wayland` / `X11` / `TTY`), active WM/DE, and installed package managers (`pacman`, `paru`, `yay`, `apt-get`, `dnf`, `zypper`, `xbps-install`, `nix-env`, etc.).
   - Filters compatible setups in real time inside the TUI, compact search, `zerotsoa filter --compatible`, and `zerotsoa compat`.
   - Multi-distro CI bot (`zerotsoa registry compat-bot` + `.github/workflows/compat-bot.yml`) automatically auditing PRs touching `configs/**` across **Arch, Fedora, Ubuntu, Debian, NixOS, and Void** and posting a sticky compatibility matrix comment.

5. **Web-Matching BD-Brick Banner, Compact Search & Guided TUI (`cli/crates/zerotsoa-cli`)**
   - Exact polygon rasterization of `src/data/bd-brick-glyphs.json` displaying **`0xTsoa`** with the web's sequential strobe lock-in (`0 → x → T → s → o → a`) and glitch burst animation on launch (skip with `--no-anim` or `ZEROTSOA_NO_ANIM=1`).
   - **Compact Inline Search (`zerotsoa search`)**: opens a compact 13-line inline `[search bar] | filter | type | sort |` bar right inside your terminal without taking over the whole screen.
   - **Guided Beginner TUI (`zerotsoa` / `zerotsoa ui`)**: 3-step guided flow (`1. Discover & Filter → 2. Inspect & Compatibility → 3. Safe Install`), clean 2-line OS header, `[ ] Name | Type | Start Date | Description` list with orange `[*]` focus highlight, detail panel with GitHub link & OS compatibility breakdown, Installed Manager (uninstall one-by-one or `--all`), persistent OS version footer, mouse + keyboard support, and universal light/dark theme contrast.
   - **Offline & Lost-Connection Resilience**: gracefully falls back from live registry → `~/.cache/0xtsoa/` → `./dist/` → `./configs/` with a clear warning banner, while keeping local commands working 100% offline.

6. **CI, Attestation & Static Releases**
   - Added `validate-cli` Rust test/Clippy/parity job in `.github/workflows/validate.yml`.
   - Added `.github/workflows/attest-installers.yml` (manifest attestation) and `.github/workflows/cli-release.yml` (static musl releases for `x86_64` and `aarch64`).
   - Added the `zerotsoa` CLI quick-install card to individual configuration web pages (`src/pages/configs/[author]/[slug].astro`).

---

## Quick Start & Instant Install

### Install via One-Line Bootstrapper (Recommended)

```bash
curl -fsSL https://0xtsoa.dev/install.sh | sh
```

Or build locally from source:

```bash
cargo build --manifest-path cli/Cargo.toml
# Binary path: ./cli/target/debug/zerotsoa
```

### Instant Direct Install (Without Search or TUI)

```bash
# Preview deployment plan and conflicts safely first
zerotsoa add alexays/waybar --dry-run

# Instant install (copy mode by default, -y skips confirmation prompt)
zerotsoa add alexays/waybar -y

# Instant install via store-backed symlinks (skip launch animation with --no-anim)
zerotsoa --no-anim install alexays/waybar --link -y

# Instant direct removal (restores your original backed-up files)
zerotsoa remove alexays/waybar -y
```

### Everyday Workflows

```bash
# 1. Launch the full beginner-friendly guided terminal interface
zerotsoa

# 2. Launch only the compact inline search bar [search bar] | filter | type | sort |
zerotsoa search
zerotsoa search hypr waybar

# 3. Check your laptop's OS compatibility across the registry or for one setup
zerotsoa compat
zerotsoa compat yalter/niri-desktop

# 4. Show all installed ricing setups
zerotsoa installed

# 5. Uninstall setups one-by-one interactively, or remove everything installed via zerotsoa
zerotsoa uninstall
zerotsoa uninstall --all
```

---

## Complete Command Reference

Run `zerotsoa --help` for the built-in summary, or `zerotsoa <command> --help` for full flags on any subcommand.

### Global Options

Available before or after any subcommand:

| Flag | Description |
| :--- | :--- |
| `--json` | Emit machine-readable JSON on stdout (automatically suppresses banner) |
| `-q`, `--quiet` | Suppress non-essential output |
| `-v`, `--verbose` | Increase diagnostic verbosity (`-v`, `-vv`) |
| `--no-color` | Disable ANSI colors (also honors `NO_COLOR`) |
| `--no-anim` | Skip the launch `0xTsoa` BD-Brick banner animation (env: `ZEROTSOA_NO_ANIM`) |
| `--registry <URL>` | Override registry origin URL — supports `https://` and `file://` (env: `SITE_URL`, default: `https://0xtsoa.dev`) |
| `-h`, `--help` | Print command help (`-h` concise, `--help` full guide) |
| `-V`, `--version` | Print `zerotsoa` version |

---

### 1. Interface, Search & Discovery

| Command | Aliases | Key Flags | Description |
| :--- | :--- | :--- | :--- |
| `zerotsoa` / `zerotsoa ui` | `tui` | `--all`, `--offline` | Launch the full beginner-friendly guided terminal interface (defaults to compatible setups for your OS) |
| `zerotsoa search [query...]` | — | `--wm`, `--distro`, `--style`, `--type` (`--category`), `--sort <votes\|stars\|updated>`, `--all`, `--plain`, `--offline` | Open compact inline search bar in a TTY, or print a plain table with `--plain` / `--json` |
| `zerotsoa filter` | — | `--wm`, `--type` (`--category`), `--distro`, `--style`, `--compatible`, `--sort`, `--offline` | Filter configurations directly from the CLI and print `[ ] Name \| Type \| Start Date \| Description` |
| `zerotsoa info <author>/<slug>` | — | `--steps`, `--readme`, `--offline` | Inspect one configuration's metadata, pinned commit, and classified install steps |
| `zerotsoa compat [author/slug]` | `check-compat` | `--distro <id>`, `--only-compatible`, `--offline` | Detect this laptop's OS/display server/package manager and check compatibility across the registry or for a single setup |
| `zerotsoa banner` | — | `--no-anim`, `--no-color` | Preview the `0xTsoa` BD-Brick terminal banner and launch animation |

---

### 2. Direct Install, Uninstall & State Management

| Command | Aliases | Key Flags | Description |
| :--- | :--- | :--- | :--- |
| `zerotsoa add <author>/<slug>` | — | `-n`/`--dry-run`, `--force`, `-y`/`--yes`, `--link`, `--skip-packages`, `--ref <sha>`, `--offline` | Directly install a configuration without opening search or the TUI |
| `zerotsoa install <author>/<slug>` | — | `-n`/`--dry-run`, `--force`, `-y`/`--yes`, `--link`, `--skip-packages`, `--ref <sha>`, `--sandbox-preview`, `--offline` | Safe transactional install with conflict diffs, automatic backups, and rollback transaction log |
| `zerotsoa remove <author>/<slug>` | — | `-n`/`--dry-run`, `-y`/`--yes` | Directly remove one installed configuration and restore prior backed-up files |
| `zerotsoa uninstall [author/slug]` | — | `--all`, `-n`/`--dry-run`, `-y`/`--yes` | Uninstall installed setups one-by-one interactively, by specific `<id>`, or `--all` at once |
| `zerotsoa installed` | `list` | `--json` | Show all currently installed ricing setups, pinned refs, mode, and drift |
| `zerotsoa status` | — | `--json` | Show installed configurations and local file drift (clean / modified / missing) |
| `zerotsoa diff [author/slug]` | — | `--json` | Show unified diffs between live dotfiles and stored snapshots |
| `zerotsoa update [author/slug]` | — | `--all`, `-n`/`--dry-run`, `--force`, `-y`/`--yes` | Update installed setups to the latest pinned commit SHA in the registry |
| `zerotsoa switch <author>/<slug>` | — | `-n`/`--dry-run`, `-y`/`--yes` | Roll back conflicting setups in the same WM/category slot and switch cleanly (symlink mode) |
| `zerotsoa history [author/slug]` | — | `--json` | List deployment and rollback transaction logs |
| `zerotsoa rollback [tx_id]` | — | `--recover`, `-n`/`--dry-run`, `-y`/`--yes` | Roll back a specific or latest transaction, or recover an interrupted WAL transaction (`--recover`) |

---

### 3. Bundles & Custom Registries

| Command | Key Flags | Description |
| :--- | :--- | :--- |
| `zerotsoa bundle export` | — | Export currently installed setups to a reproducible `Zerotsoafile.toml` on stdout |
| `zerotsoa bundle apply <file>` | `-n`/`--dry-run`, `-y`/`--yes`, `--link`, `--force` | Apply every pinned entry from a `Zerotsoafile.toml` bundle |
| `zerotsoa tap add <repo>` | `--json` | Register a custom 0xTsoa-compatible registry |
| `zerotsoa tap remove <repo>` | `--json` | Remove a custom registry tap |
| `zerotsoa tap list` | `--json` | List registered custom taps |

---

### 4. Creator Publishing & GitHub Authentication

| Command | Key Flags | Description |
| :--- | :--- | :--- |
| `zerotsoa login` | `--with-token` | Authenticate with GitHub via OAuth Device Flow (or stdin PAT with `--with-token`), saved with `0600` permissions |
| `zerotsoa logout` | — | Remove stored GitHub credentials |
| `zerotsoa whoami` | `--json` | Show currently authenticated GitHub user |
| `zerotsoa publish [path]` | `--repo`, `--name`, `--summary`, `--style`, `--distro`, `--save-manifest`, `--bump`, `-n`/`--dry-run`, `--via-issue`, `-y`/`--yes` | Auto-discover a local dotfiles Git repo, validate locally with CI parity, and open a PR directly against `nyharena25/0xTsoa:dev` |

---

### 5. Validation, CI Compatibility Bot & Shell Completions

| Command | Key Flags | Description |
| :--- | :--- | :--- |
| `zerotsoa validate` | `--scripts`, `--network`, `--only <files...>` | Validate `configs/*/*.json` locally with full CI schema and install-lint parity |
| `zerotsoa registry validate` | `--scripts`, `--network`, `--only <files...>` | Maintainer namespace alias for `zerotsoa validate` |
| `zerotsoa registry compat-bot` | `--markdown`, `--json`, `--only <files...>` | Multi-distro compatibility audit bot across Arch, Fedora, Ubuntu, Debian, NixOS, and Void (used by `.github/workflows/compat-bot.yml`) |
| `zerotsoa registry schema` | `--check` | Generate or verify `schema/config.schema.json` against `src/lib/schema.ts` |
| `zerotsoa registry issue-to-config` | `<body_file> <author> [issue_num]` | Convert a new-config GitHub issue into validated JSON |
| `zerotsoa registry claim-entry` | `<body_file> <opener> <issue_num>` | Apply author verification from a claim issue |
| `zerotsoa registry entry-change` | `<body_file> <opener>` | Verify ownership on an entry edit/removal issue |
| `zerotsoa registry sync-upstream` | `-n`/`--dry-run`, `--only <ids...>` | Sync `source.ref`, version tags, and repo stats |
| `zerotsoa registry votes` / `vote-issues` | `-n`/`--dry-run` | Fetch vote counts or ensure vote issues exist for every config |
| `zerotsoa registry check-live` | — | Check canonicals, sitemaps, and redirects on the live site |
| `zerotsoa registry indexnow` | `--changed-since <sha>`, `-n`/`--dry-run` | Submit changed or all sitemap URLs to IndexNow |
| `zerotsoa registry outreach` | `--github`, `--sent <file>`, `--batch-size <n>` | Generate maintainer outreach messages and CSV |
| `zerotsoa completions <shell>` | `bash`, `zsh`, `fish`, `elvish` | Generate shell completion scripts |

---

## Interactive Keyboard & Mouse Shortcuts

Applies to both `zerotsoa` (Guided TUI) and `zerotsoa search` (Compact Inline Search):

| Key / Action | Effect |
| :--- | :--- |
| Type any text | Filter results live across name, ID, author, summary, type, WM, style, distros, and tags |
| `Ctrl+U` | Clear the search box immediately |
| `Up` / `Down` / Mouse Scroll | Move the orange `[*]` highlight cursor |
| `Enter` / Left-click row | Open setup details (description, GitHub link, OS compatibility, Install & Quit buttons) |
| `o` (on Detail view) | Open the setup's GitHub repository URL in your default browser (`xdg-open`) |
| `Tab` / `F2` / Click Filter | Toggle between **compatible OS** setups and **all OS** setups |
| `F3` / Click Type | Cycle desktop part / category (`all`, `dotfiles`, `wm`, `bar`, `launcher`, `colorscheme`, …) |
| `F4` / Click Sort | Cycle sort order (`votes`, `stars`, `updated`) |
| `F1` / `F5` / `F6` (Full TUI) | Switch between **Discover**, **Installed**, and **Compat** pages |
| `Backspace` / `Left` / `b` | Return to the previous screen |
| `Esc` / Click `[ Quit (Esc) ]` | Quit immediately from **any** page |

---

## Offline & Local-Only Resilience

`zerotsoa` is designed to stay useful even when your internet drops or you are completely offline:

- **100% Local Commands (Zero Network Required):**
  `installed`, `status`, `diff`, `history`, `rollback`, `remove`, `uninstall`, `validate`, `registry compat-bot`, `bundle export`, `tap list`, `publish --dry-run`.
- **Automatic Discovery Fallback:**
  When `ui`, `search`, `filter`, `info`, or `compat` cannot reach the remote registry, `zerotsoa` displays a clear offline warning banner and automatically falls back in order:
  1. Cached index at `~/.cache/0xtsoa/api-v1-index.json`
  2. Local built site at `./dist/api/v1/index.json`
  3. Local repository configs at `./configs/*/*.json`
- **Clear Offline Errors:**
  If no network and no local cache/repo exists — or if a connection drops mid-download or during GitHub `login`/`publish` — `zerotsoa` prints an explicit offline/connection-lost message reminding you which local commands remain available.

---

**Previous**: [Installation and Deployment](Installation-and-Deployment) | **Next**: [Supported Compositors and Window Managers](Supported-Compositors-and-Window-Managers)
