<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Roadmap

Current capabilities implemented in the 0xTsoa codebase and planned future milestones.

---

## 1. Implemented in the Current Codebase (`v0.2.0` + ZeroTsoa CLI)

Everything listed below is implemented and verified in the repository:

- **173 Validated Registry Entries (`configs/*/*.json`)**: Spanning 17 desktop categories (`dotfiles`, `wm`, `bar`, `widgets`, `launcher`, `notifications`, `dock`, `icons`, `cursors`, `gtk-theme`, `colorscheme`, `login`, `lockscreen`, `boot`, `extension`, `tool`, `resource`).
- **Pure-Rust `zerotsoa` CLI, Guided TUI & Compact Inline Search (`cli/`)**: Static musl Linux binary (`x86_64` & `aarch64`), web-matching BD-Brick launch animation, 3-step beginner TUI (`zerotsoa`), compact inline search bar (`zerotsoa search`), universal light/dark theme contrast, instant installs (`zerotsoa add`), interactive & bulk uninstall (`zerotsoa uninstall [--all]`), offline fallback, and custom registry taps (`zerotsoa tap`).
- **Safe Transactional Deployment Engine (`zerotsoa-core`)**: Schema v1.1 declarative `deploy` (Tier 1) and classified `install.steps` executor (Tier 2/3), BLAKE3 CAS backups, `$HOME` path jail, WAL transaction logs, `--sandbox-preview`, one-command `zerotsoa rollback` / `--recover`, `lock.toml` drift & diffs, and `Zerotsoafile.toml` bundles.
- **Static Registry API v1 & SHA-256 Attestation**: `/api/v1/index.json`, `/api/v1/packages.json` (48 cross-distro packages), `/api/v1/manifest.sha256` (175 verified digests), `/configs/<author>/<slug>/config.json`, SHA-256-verified `/install.sh` bootstrapper, and `/cli/` page.
- **Compatibility Detector Bot (Local & CI)**: Automatic host OS/Wayland/X11/package-manager detection (`zerotsoa compat`) and automated 6-distro PR audit bot (`zerotsoa registry compat-bot` + `.github/workflows/compat-bot.yml`).
- **Creator Auto-PR Publishing & Ownership Verification**: `zerotsoa login` (OAuth Device Flow), `zerotsoa publish` targeting `dev`, and `.github/workflows/pr-ownership-check.yml`.
- **SEO-Engineered `/docs/` Guides & Universal Code Copy Buttons**: Hand-written editorial MDX guides (`/docs/ricing/`, `/docs/zerotsoa-cli/`, `/docs/install-dotfiles-safely/`, `/docs/match-gtk-qt-themes/`) with `TechArticle` + `FAQPage` JSON-LD and universal Copy buttons on every guide and README code block.
- **Hardened CI & Release Pipeline**: PR `--network` validation, `validate-cli` (`cargo test` + `clippy -D warnings` + parity check), ShellCheck on installers, `main-gate.yml` (`dev` → `main` → `production`), `attest-installers.yml`, and `cli-release.yml`.

---

## 2. Open Catalog Gaps (Supported in `src/lib/schema.ts`, Awaiting First Entries)

The schema and catalogue filters already support these window managers, compositors, and theme styles, which currently have `0` entries in `configs/`:

- **Window Managers / Desktop Environments (`WMS`)**:
  - `river` (River Wayland compositor)
  - `xmonad` (XMonad X11 tiling window manager)
  - `herbstluftwm` (herbstluftwm X11 manual tiling window manager)
  - `xfce` (Xfce desktop environment)
  - `cinnamon` (Cinnamon desktop environment)
  - `cosmic` (System76 COSMIC Wayland desktop environment)
- **Theme Styles (`THEME_STYLES`)**:
  - `solarized` (Solarized Dark / Light palettes)

---

## 3. Next Planned Milestones

- **Tier 1 `deploy` Adoption**: Progressively add declarative Schema v1.1 `deploy` mappings to top dotfile configurations for zero-shell installs and instant `zerotsoa switch` profile switching.
- **Expanded Cross-Distro Package Registry**: Grow `registry/packages.json` beyond the initial 48 curated packages to cover additional desktop utilities across Arch, Fedora, Ubuntu, Debian, NixOS, Void, and openSUSE.
- **Multi-Locale Documentation**: Expand `en` / `fr` guide and interface localization on `https://0xtsoa.dev`.

---

**Previous**: [Glossary](Glossary) | **Next**: [Maintainers Guide](Maintainers-Guide)
