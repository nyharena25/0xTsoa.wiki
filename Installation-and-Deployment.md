<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Installation and Deployment

How installation steps (`deps`, `dotfiles`, `reload`), generated `.sh` scripts, and SHA-256 script verification work in 0xTsoa.

---

## 1. How Installation Steps Are Structured

Every entry in `configs/<author>/<slug>.json` is required by `src/lib/schema.ts` to define an `install` object with at least one entry in `install.steps`. These steps render as the **02. Installation & Deployment** section on `/configs/<author>/<slug>/`.

The schema allows up to three ordered step IDs, each appearing at most once:

| Step `id` | Purpose | Required | Example Commands |
| :--- | :--- | :--- | :--- |
| `deps` | Install system packages or clone the upstream repository | **Required** | `sudo pacman -S --needed hyprland waybar kitty` |
| `dotfiles` | Copy configuration files, stow directories, or run the setup script | Optional | `cp -r ~/dots/.config/* ~/.config/` |
| `reload` | Reload the compositor, restart a status bar, or enable an extension | Optional | `hyprctl reload` or `swaymsg reload` |

### Command Constraints
- Each step contains `title` (`3` to `80` characters) and `commands` (`1` to `30` strings, each `1` to `500` characters).
- Lines starting with `#` are rendered as comments in the UI accordion (`src/components/Accordion.astro`).
- Each command line in the UI has an individual copy button so you can run commands one by one in your terminal.

## 2. How the Downloadable `.sh` Wrapper Works

On every configuration detail page (`src/pages/configs/[author]/[slug].astro`), clicking **Download script (.sh)** generates a local shell script named `<author>-<slug>-install.sh` in your browser using a `Blob` URL.

The generated script includes a metadata header (`0xTSOA AUTOMATED INSTALLER`), enables strict bash error handling (`set -euo pipefail`), and concatenates each step from `install.steps` in order:

```bash
#!/usr/bin/env bash
# ==============================================================================
# 0xTSOA AUTOMATED INSTALLER // <PROJECT NAME>
# Version: <version>
# Maintainer: <author.name> (@<author.github>)
# Source: <source.repo>
# Window Manager: <wmLabel>
# Supported Distros: <distroLabels>
# ==============================================================================
set -euo pipefail

echo "======================================================================"
echo " [0xTSOA] Starting installation of <Project Name>..."
echo "======================================================================"

# --- Step: Install dependencies ---
<deps commands>

# --- Step: Deploy dotfiles ---
<dotfiles commands>

# --- Step: Reload ---
<reload commands>

echo "======================================================================"
echo " [0xTSOA] Installation completed successfully!"
echo "======================================================================"
```

To inspect and run a downloaded script safely:

```bash
# 1. Inspect the script contents in your pager or editor
less <author>-<slug>-install.sh

# 2. Make it executable and run it
chmod +x <author>-<slug>-install.sh
./<author>-<slug>-install.sh
```

## 3. Verifying External Install Scripts (`install.script`)

Some configurations also reference an upstream installer in `install.script`:

```json
"script": {
  "url": "https://raw.githubusercontent.com/my-handle/dots/v1.0.0/install.sh",
  "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "shell": "bash"
}
```

When `install.script` is present:
1. The detail page renders an amber security banner with a **View source** link (converted from the raw URL to a browsable blob URL via `rawToBlobUrl()` in `src/lib/schema.ts`).
2. The page displays the expected 64-character `sha256` hash with a **Copy Hash** button.
3. Before running the upstream script, download it and verify the checksum yourself:

```bash
# Download the pinned script without executing it
curl -fsSL "<script.url>" -o upstream-install.sh

# Compare the local SHA-256 hash against the hash shown on the 0xTsoa page
echo "<expected-sha256>  upstream-install.sh" | sha256sum --check

# Read the script before running
less upstream-install.sh
bash upstream-install.sh
```

## 4. Alternative Package Archives (`install.packages`)

A configuration can also list up to 6 pre-packaged archives in `install.packages`. Supported package types (`src/lib/schema.ts`) are:
- `.tar.gz`
- `.zip`
- `.deb`
- `.rpm`
- `.aur`
- `.nix`
- `.flatpak`

When present, these appear as direct download badges under **Alternative Packages** in the installation section.

## 5. Installing via the Pure-Rust `zerotsoa` CLI (Option C)

Every configuration detail page also includes an **Option C: `zerotsoa` CLI** card alongside manual steps and the attested `install.sh` download:

- **Tier 1 Declarative `deploy` (Schema v1.1)**: Downloads the pinned commit tarball, verifies archive paths (blocking zip-slip and symlink escapes), expands file/directory mappings inside a `$HOME` path jail, saves BLAKE3-verified snapshots, and deploys atomically in **copy mode** (default) or **symlink mode** (`--link`).
- **Tier 2/3 Classified `install.steps`**: Translates packages through `registry/packages.json` for your host package manager (`pacman`, `paru`/`yay`, `apt-get`, `dnf`, `zypper`, `xbps-install`, `apk`), snapshots modified home targets into a WAL transaction log, executes steps safely (or isolates file changes via `--sandbox-preview`), and records the install in `lock.toml`.
- **Instant Undo & State Tracking**: Inspect drift with `zerotsoa installed` / `zerotsoa status` / `zerotsoa diff`, remove one setup with `zerotsoa remove <id>`, uninstall interactively or wipe all managed setups with `zerotsoa uninstall [--all]`, or restore backups with `zerotsoa rollback`.

```bash
# Install zerotsoa once (verifies SHA256SUMS, installs to ~/.local/bin)
curl -fsSL https://0xtsoa.dev/install.sh | sh

# Preview, install directly, or roll back
zerotsoa add alexays/waybar --dry-run
zerotsoa add alexays/waybar -y
zerotsoa rollback
```

See [ZeroTsoa CLI and TUI](ZeroTsoa-CLI-and-TUI) for the full command reference and offline capabilities.

---

**Previous**: [Getting Started](Getting-Started) | **Next**: [ZeroTsoa CLI and TUI](ZeroTsoa-CLI-and-TUI)
