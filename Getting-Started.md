<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Getting Started

How to browse, search, filter, bookmark, and safely install Linux desktop setups from the 0xTsoa registry.

---

## 1. Browsing the Live Platform

Open [https://0xtsoa.dev](https://0xtsoa.dev) in any modern browser. The landing page provides four main entry points:

- **Hero Search Bar**: Type any keyword (such as `hyprland`, `waybar`, `catppuccin`, `rofi`, or `nixos`) and press `Enter` to jump straight to the filtered catalogue.
- **Top 5 Spotlight Carousel**: Displays up to 5 featured configurations determined by `featured.json` and community vote counts (`src/lib/votes.ts`).
- **Quick Explore Bar**: One-click filter pills for popular window managers and styles (`Hyprland`, `Sway`, `Cyberpunk`, `Minimalist`, `Nord`).
- **Catalogue Page (`/catalogue/`)**: The full interactive registry browser showing 10 configurations per page (`PAGE_SIZE = 10`).

## 2. Filtering and Sorting the Catalogue

On `/catalogue/`, the left sidebar (`src/components/FilterSidebar.astro`) and top toolbar (`src/pages/catalogue.astro`) let you combine multiple facets simultaneously. All active filters are reflected in the URL query string (`src/lib/filters.ts`) so you can bookmark or share any filtered view:

| URL Parameter | Facet | Example Values |
| :--- | :--- | :--- |
| `category` | Desktop Part (17 options) | `dotfiles`, `wm`, `bar`, `widgets`, `launcher`, `notifications`, `dock`, `icons`, `cursors`, `gtk-theme`, `colorscheme`, `login`, `lockscreen`, `boot`, `extension`, `tool`, `resource` |
| `wm` | Window Manager / DE (21 options) | `hyprland`, `sway`, `river`, `niri`, `wayfire`, `labwc`, `i3`, `bspwm`, `awesome`, `qtile`, `xmonad`, `dwm`, `herbstluftwm`, `openbox`, `gnome`, `kde`, `xfce`, `cinnamon`, `cosmic`, `any`, `other` |
| `style` | Theme Style (14 options) | `minimalist`, `cyberpunk`, `nord`, `gruvbox`, `dracula`, `tokyo-night`, `catppuccin`, `solarized`, `monochrome`, `rose-pine`, `material`, `macos`, `dynamic`, `other` |
| `distro` | Distribution (13 options) | `arch`, `endeavouros`, `manjaro`, `fedora`, `nixos`, `debian`, `ubuntu`, `mint`, `void`, `opensuse`, `gentoo`, `alpine`, `any` |
| `tag` | Component or Feature Tag | `waybar`, `rofi`, `quickshell`, `gtk4`, `gnome-shell`, `kwin`, `polybar` |
| `q` | Instant Live Text Filter | Matches name, ID, author, summary, WM, style, tags, bar, terminal, or theme |
| `fav` | Saved Favorites Only | `true` (reads browser `localStorage` key `0xtsoa_favorites`) |
| `sort` | Sort Order | `votes` (default: most approved, stars break ties), `popular` (most GitHub/GitLab/Codeberg stars), `new` (newest `updatedAt`), `old` (oldest `updatedAt`) |
| `p` | Page Number | `1`, `2`, `3` (10 items per page) |

### Full-Text Search with Pagefind
In addition to client-side attribute filtering on `/catalogue/`, every configuration detail page (`/configs/<author>/<slug>/`) is indexed at build time by **Pagefind** (`pagefind --site dist`), including metadata tags for `wm`, `author`, and `distros`.

### Machine-Readable JSON & Static Registry API v1
Developers and the `zerotsoa` CLI can fetch catalogue and package metadata directly from static build-time endpoints:
- [`https://0xtsoa.dev/index.json`](https://0xtsoa.dev/index.json) — lightweight catalogue index (`src/pages/index.json.ts`)
- [`https://0xtsoa.dev/api/v1/index.json`](https://0xtsoa.dev/api/v1/index.json) — full Registry API v1 metadata with SHA-256 digests
- [`https://0xtsoa.dev/api/v1/packages.json`](https://0xtsoa.dev/api/v1/packages.json) — curated cross-distro package translation map (48 packages)
- [`https://0xtsoa.dev/api/v1/manifest.sha256`](https://0xtsoa.dev/api/v1/manifest.sha256) — SHA-256 attestation manifest covering every API & config endpoint

### Using the Pure-Rust `zerotsoa` CLI & Guided TUI
Instead of running commands by hand, you can install the static Linux `zerotsoa` binary (`curl -fsSL https://0xtsoa.dev/install.sh | sh`) to browse OS-compatible setups in a beginner-friendly guided TUI (`zerotsoa`), run compact inline searches (`zerotsoa search`), install directly (`zerotsoa add <author>/<slug> -y`), check compatibility (`zerotsoa compat`), and roll back cleanly (`zerotsoa rollback`). See [ZeroTsoa CLI and TUI](ZeroTsoa-CLI-and-TUI) for the complete command reference.

## 3. Inspecting a Setup Before Installing

Clicking any card opens `/configs/<author>/<slug>/`, which contains up to five numbered sections:

1. **Specification Overview**: Displays the project purpose (`summary`), distribution and display server compatibility (`wayland`, `x11`, or `both`), desktop part link, window manager and theme, key components (`bar`, `terminal`, `launcher`, `notifications`, `editor`), and full description.
2. **Installation and Deployment**: Step-by-step shell commands organized into `deps`, `dotfiles`, and `reload` accordions, a **Download script (.sh)** button, and (if an external installer is configured) a security notice with a **View source** link and SHA-256 checksum.
3. **Screenshots**: Interactive preview gallery of all verified screenshots and images discovered in the upstream README.
4. **Documentation (`README.md`)**: The upstream repository's README rendered at the exact pinned commit or tag (`source.ref`), with links to the raw file and upstream GitHub/GitLab/Codeberg blob.
5. **Keyboard Keybindings**: A searchable table of keyboard shortcuts (`keys`, `action`, `effect`) when defined by the author.

## 4. Installing a Setup Safely

Before applying any desktop configuration to your Linux machine:

1. **Preview First (`--dry-run` or `--sandbox-preview`)**: Use `zerotsoa add <author>/<slug> --dry-run` (or `bash install.sh --dry-run`) to inspect every package and file path before touching your system.
2. **Check Distribution Compatibility**: Run `zerotsoa compat <author>/<slug>` or inspect **Compatibility** on the specification page to verify distro, Wayland/X11, and package manager fit.
3. **Automatic Backups & Rollback**: Both `zerotsoa` (BLAKE3 CAS backups + WAL rollback) and the generated `.sh` installers back up existing dotfiles before overwriting them. If installing manually, back up `~/.config` first:
   ```bash
   cp -r ~/.config ~/.config.backup-$(date +%Y%m%d)
   ```
4. **Verify External Script Checksums**: If the setup includes an external install script, verify its SHA-256 digest locally before executing it (see [Installation and Deployment](Installation-and-Deployment) and [`/docs/install-dotfiles-safely/`](https://0xtsoa.dev/docs/install-dotfiles-safely/)).

---

**Previous**: [Home](Home) | **Next**: [Installation and Deployment](Installation-and-Deployment)
