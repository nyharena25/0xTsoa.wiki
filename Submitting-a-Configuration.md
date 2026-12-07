<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Submitting a Configuration

Step-by-step guide to adding a Linux desktop setup, theme, bar, launcher, or utility to 0xTsoa via the GitHub Issue Form or a direct Pull Request.

---

## Before You Begin

Make sure your project meets these four requirements enforced by `src/lib/schema.ts` and `scripts/validate-configs.ts`:

1. **Public Git Repository**: Hosted on `github.com`, `gitlab.com`, or `codeberg.org`.
2. **Pinned Git Reference**: Either a full 40-character commit SHA (get it with `git rev-parse HEAD`) or a version tag (`v1.0.0`, `release-1`). Branch names like `main` or `master` are rejected.
3. **Allowed Screenshot Host**: At least 1 screenshot (up to 8) hosted on `raw.githubusercontent.com`, `user-images.githubusercontent.com`, `private-user-images.githubusercontent.com`, `github.com`, `i.imgur.com`, `i.redd.it`, `codeberg.org`, or `gitlab.com`.
4. **Reproducible Install Commands**: At least one command for the `deps` step (`Install: Dependencies`).

---

## Method 0: Instant CLI Publishing (`zerotsoa publish`)

If you already maintain a dotfiles Git repository locally, you can auto-discover, validate, and open a pull request directly against `dev` without writing JSON by hand:

```bash
# 1. Authenticate with GitHub once (OAuth Device Flow, stored with 0600 permissions)
zerotsoa login

# 2. Preview and validate your auto-discovered Schema v1.1 manifest locally
zerotsoa publish --dry-run

# 3. Open a pull request against nyharena25/0xTsoa:dev (save .0xtsoa.json for repeatable --bump updates)
zerotsoa publish --save-manifest
```

When your PR opens against `dev`, both `.github/workflows/pr-ownership-check.yml` (verifying repository ownership) and `.github/workflows/compat-bot.yml` (posting a 6-distro compatibility matrix) run automatically.

---

## Method 1: GitHub Issue Form (No Git or JSON Required)

Open the [Submit a Linux Desktop Project](https://github.com/nyharena25/0xTsoa/issues/new?template=new-config.yml) issue template (`.github/ISSUE_TEMPLATE/new-config.yml`).

### Step 1: Fill Out Identity Fields
- **Project Name** (`name`, required): A descriptive title between 3 and 80 characters (for example, `Hyprland Paper Minimal`).
- **Slug** (`slug`, required): The URL slug used for `configs/<your-username>/<slug>.json`. Must be 3 to 48 characters using lowercase letters, digits, and hyphens only (`^[a-z0-9][a-z0-9-]{2,47}$`).
- **Short Summary** (`summary`, required): One sentence (10 to 200 characters) summarizing the project.
- **Description** (`description`, optional): Up to 2000 characters explaining layout philosophy, ergonomics, or architecture.
- **License (SPDX)** (`license`, optional in form, defaults to `MIT`): Valid SPDX license identifier such as `MIT`, `GPL-3.0-only`, `BSD-3-Clause`, or `Apache-2.0`.

### Step 2: Select Environment Facets
- **Desktop Part** (`category`, required): Choose the single category that best describes the project (`Dotfiles & full rices`, `WM & compositors`, `Bars & panels`, `Widgets & shells`, `Launchers & menus`, `Notifications`, `Docks`, `Icon themes`, `Cursor themes`, `GTK & shell themes`, `Color schemes & generators`, `Login & greeters`, `Lock screens`, `Boot (GRUB / Plymouth)`, `DE extensions`, `Tools & utilities`, or `Lists & guides`).
- **Window Manager** (`wm`, required): Select the target compositor or window manager, or `Any WM / DE` (`any`) if the project works across window managers.
- **Theme Style** (`theme_style`, required): Select the primary color palette (`Minimalist`, `Cyberpunk`, `Nord`, `Gruvbox`, `Dracula`, `Tokyo Night`, `Catppuccin`, `Solarized`, `Monochrome`, `Rosé Pine`, `Material`, `macOS-like`, `Wallpaper-based`, or `Other`).
- **Display Server** (`display_server`, required): `wayland`, `x11`, or `both`.
- **Distributions** (`distros`, required): Check 1 to 8 tested Linux distributions (or `Any`).
- **Tags** (`tags`, optional): Up to 10 comma-separated or space-separated lowercase keywords naming specific components or features (`waybar`, `rofi`, `quickshell`, `auto-install`). Do not repeat the WM, distribution, display server, or theme style.

### Step 3: Paste Screenshot URLs
- **Screenshots URLs** (`screenshots`, required): Paste 1 to 8 direct `https://` image URLs, one per line.
- Tip: You can drag and drop images into any GitHub issue or pull request comment box to get a permanent `https://github.com/user-attachments/assets/<uuid>` link.

### Step 4: Provide Source and Installation Commands
- **Source Repository** (`source_repo`, required): Full `https://` URL to your repository on GitHub, GitLab, or Codeberg.
- **Git Ref** (`source_ref`, required): Full 40-character commit SHA or version tag (`v1.0.0`).
- **Install: Dependencies** (`install_deps`, required): One shell command per line (1 to 30 lines) to install packages or clone the repository.
- **Install: Deploy** (`install_dotfiles`, optional): Commands to copy files or run the installer.
- **Install: Reload** (`install_reload`, optional): Commands to reload the compositor or apply changes.
- **Install Script URL** (`script_url`, optional): Raw `https://` URL to a `.sh` script pinned to a commit SHA or tag.
- **Script SHA-256** (`script_sha256`, optional): 64-character hex SHA-256 checksum. If you leave this blank while providing `Install Script URL`, `scripts/issue-to-config.ts` downloads your script and computes the SHA-256 automatically.

### Step 5: Optional Components and Checklist
- Fill in optional component names (**Status Bar**, **Terminal**, **Launcher**, **Shell**, **Theme**).
- Check all five boxes in **Submission Checklist** and click **Submit new issue**.

### What Happens Next
`.github/workflows/issue-to-pr.yml` triggers immediately, runs `scripts/issue-to-config.ts` and `npm run validate`, opens a pull request on branch `config/issue-<number>`, and replies on your issue with confirmation.

---

## Method 2: Direct Pull Request

If you prefer working with Git directly or want to submit a third-party open-source project under its original author's GitHub username:

1. **Fork and Clone**:
   ```bash
   git clone https://github.com/<your-username>/0xTsoa.git
   cd 0xTsoa
   npm install
   ```
2. **Create the JSON File**:
   Create `configs/<author.github>/<slug>.json` (where `<author.github>` is the upstream author's exact GitHub username). You can copy `schema/example.config.json` as a starting template.
3. **Validate Locally**:
   ```bash
   # Fast offline schema and path validation (TypeScript or Rust CLI — identical parity)
   npm run validate
   zerotsoa validate --json

   # Full remote verification (checks screenshot URLs, README URL, and script SHA-256)
   npx tsx scripts/validate-configs.ts --network
   zerotsoa validate --scripts --network --only configs/<author>/<slug>.json
   ```
4. **Open a Pull Request**:
   Commit your file (`feat(config): add <author>/<slug>`) and open a pull request against **`dev`** (never `main` directly — `.github/workflows/main-gate.yml` enforces the `dev` → `main` → `production` release pipeline), completing the checklist in `.github/PULL_REQUEST_TEMPLATE.md`.

---

**Previous**: [Installation and Deployment](Installation-and-Deployment) | **Next**: [Configuration Schema Reference](Configuration-Schema-Reference)
