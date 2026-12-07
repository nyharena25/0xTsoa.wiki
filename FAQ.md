<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Frequently Asked Questions (FAQ)

Common questions about 0xTsoa, configuration submissions, security, and licensing.

---

## General Questions

### What does "zero-database" mean?
0xTsoa does not run a PostgreSQL, MySQL, MongoDB, or Firebase backend. Every configuration entry is a static JSON file under `configs/<author>/<slug>.json` committed to the Git repository. Community votes are collected as reactions on GitHub Issues labeled `vote` and compiled into `src/generated/votes.json` during the build step (`scripts/fetch-votes.ts`).

### Can I submit a single component (like a Waybar config, GTK theme, or Rofi menu) instead of full dotfiles?
Yes. Set the `category` field (`Desktop Part`) to match the component type: `bar`, `widgets`, `launcher`, `notifications`, `dock`, `icons`, `cursors`, `gtk-theme`, `colorscheme`, `login`, `lockscreen`, `boot`, `extension`, `tool`, or `resource`. If your component works across multiple window managers, set `"wm": "any"`.

### Can I submit someone else's open-source dotfiles or theme?
Yes, provided the project is publicly hosted on GitHub, GitLab, or Codeberg under an open-source SPDX license. When submitting a third-party project via a direct pull request, place the file in `configs/<upstream-author-github>/<slug>.json` so `author.github` credits the original creator and `license` reflects their repository's SPDX license.

### Why are branch names like `main` or `master` rejected in `source.ref`?
Branch pointers move at any time, which means an unreviewed commit could silently change a setup or its install script after it is published. Requiring a 40-character commit SHA or version tag guarantees that what was reviewed is what is referenced.

### Do I have to open a pull request every time I update my dotfiles?
No. The nightly workflow `.github/workflows/sync-upstream.yml` runs `npm run sync-upstream` at `02:23 UTC` every night. It checks `git ls-remote <source.repo> HEAD`, moves `source.ref` to your latest default-branch commit SHA, updates `updatedAt`, refreshes `version` to your newest version tag (`v1.2.0`), and updates your star count in `src/generated/repo-stats.json`.

### Why don't my vote reactions show up immediately on the live website?
Vote counts (`src/generated/votes.json`) are fetched at build time by `scripts/fetch-votes.ts` (`prebuild`). New reactions appear on the next site rebuild (which happens on every push to `main` and every night at `03:17 UTC` in `.github/workflows/deploy.yml`).

### Where are my "Favorites" stored when I click the star icon on a configuration card?
Favorites are stored entirely in your browser's `localStorage` under the key `0xtsoa_favorites`. No account or server login is required, and no personal data leaves your device.

### Is there a CLI or terminal UI so I don't have to copy commands manually?
Yes. Install the pure-Rust `zerotsoa` binary (`curl -fsSL https://0xtsoa.dev/install.sh | sh`) to launch the guided terminal interface (`zerotsoa`), search inline (`zerotsoa search`), install directly (`zerotsoa add <author>/<slug> -y`), check OS compatibility (`zerotsoa compat`), or undo installs (`zerotsoa rollback` / `zerotsoa uninstall`). See [ZeroTsoa CLI and TUI](ZeroTsoa-CLI-and-TUI).

### What happens if I lose internet connection while using `zerotsoa`?
Local state commands (`installed`, `status`, `diff`, `history`, `rollback`, `remove`, `uninstall`, `validate`, `bundle export`) work 100% offline. Discovery commands (`ui`, `search`, `filter`, `compat`) show a clear offline banner and fall back automatically to cached or local registry data.

### Which licenses apply to 0xTsoa?
- **Platform Source Code**: [MIT License](https://github.com/nyharena25/0xTsoa/blob/main/LICENSE).
- **Registry Metadata (`configs/*/*.json`)**: [CC BY 4.0](https://github.com/nyharena25/0xTsoa/blob/main/configs/LICENSE).
- **Upstream Dotfiles, Themes, Wallpapers, and Screenshots**: Retain the original licenses chosen by their respective authors.

---

**Previous**: [Supported Compositors and Window Managers](Supported-Compositors-and-Window-Managers) | **Next**: [Troubleshooting](Troubleshooting)
