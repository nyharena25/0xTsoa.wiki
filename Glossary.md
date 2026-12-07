<div align="center">
  <a href="https://0xtsoa.dev">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Glossary

Definitions of Linux desktop architecture, window management, and 0xTsoa terminology.

---

## Terms and Definitions

- **BLAKE3 CAS (Content-Addressed Storage)**: The local backup store used by `zerotsoa` to hash and verify existing dotfiles before any overwrite so rollbacks are bit-for-bit exact.
- **Compatibility Bot (`zerotsoa compat` / `compat-bot.yml`)**: Both the local OS/display-server/package-manager detector and the GitHub PR bot that audits changed configurations across Arch, Fedora, Ubuntu, Debian, NixOS, and Void.
- **Compositor (Wayland)**: A display server and window manager combined into a single process speaking the Wayland protocol (examples in 0xTsoa: `hyprland`, `sway`, `river`, `niri`, `wayfire`, `labwc`).
- **Desktop Environment (DE)**: An integrated suite of desktop components (window manager, panels, system settings, file manager) designed to work together (examples in 0xTsoa: `gnome`, `kde`, `xfce`, `cinnamon`, `cosmic`).
- **Desktop Part (`category`)**: The primary classification facet in 0xTsoa (`src/lib/schema.ts`), distinguishing full `dotfiles` from modular components such as `bar`, `widgets`, `launcher`, `notifications`, `dock`, `icons`, `cursors`, `gtk-theme`, `colorscheme`, `login`, `lockscreen`, `boot`, `extension`, `tool`, and `resource`.
- **Display Manager / Greeter (`login`)**: The graphical login screen started at boot before a user session begins (such as SDDM, GDM, LightDM, or `greetd` greeters like Tuigreet and ReGreet).
- **Display Server (`displayServer`)**: The underlying graphics protocol layer (`wayland`, `x11`, or `both`).
- **Dotfiles (`dotfiles`)**: User configuration files and scripts stored in hidden directories (such as `~/.config/` or `~/.bashrc`) that define the appearance, keybindings, and behavior of a Linux system.
- **Launcher (`launcher`)**: A keyboard-driven menu used to start applications, switch windows, or run scripts (such as Rofi, Fuzzel, Wofi, Walker, Ulauncher, or dmenu).
- **Notification Daemon (`notifications`)**: A background service that receives desktop notifications over D-Bus (`org.freedesktop.Notifications`) and renders popups (such as Dunst, Mako, or SwayNC).
- **Pagefind**: The static search library run after `astro build` (`pagefind --site dist`) to generate client-side full-text search indices without a backend server.
- **Paper and Ink**: 0xTsoa's Neo-Brutalist visual design system (`src/styles/global.css`), combining warm paper surfaces (`#FBFBFA`), high-contrast ink (`#0F172A` / `#1E202B`), mint cyan accents (`#86dbce`), and monospace metadata tables.
- **Pinned Reference (`source.ref`)**: An immutable 40-character hexadecimal Git commit SHA or version tag (`v1.0.0`), required by `isPinnedRef()` so configurations never point to a moving branch name.
- **Rice / Ricing**: Customizing and tuning the visual appearance, layout, status bars, color palettes, and ergonomics of a Linux desktop environment.
- **Scrollable Tiling**: A window management paradigm (used by `niri` and `paperwm`) where tiled windows are arranged on an infinite horizontal strip rather than shrinking to fit a single viewport.
- **Sign-Off (`vote`)**: Community approval on 0xTsoa. Each configuration has a dedicated GitHub issue labeled `vote` (`[0xTsoa] <author>/<slug>`), where `+1`, `heart`, and `hooray` reactions are counted at build time.
- **SPDX License Identifier**: Standardized short code from the Software Package Data Exchange list (such as `MIT`, `GPL-3.0-only`, `BSD-3-Clause`, `Apache-2.0`) required in the `license` field of every configuration.
- **Status Bar (`bar`)**: A horizontal or vertical panel displaying workspaces, clock, system tray, audio, network, and battery modules (such as Waybar, Polybar, i3bar, tint2, or gBar).
- **Tap (`zerotsoa tap`)**: A custom third-party 0xTsoa-compatible registry merged alongside the default registry during discovery and installation.
- **Tiling Window Manager**: A window manager that automatically arranges application windows into non-overlapping frames using keyboard shortcuts (such as `hyprland`, `sway`, `i3`, `bspwm`, `awesome`, `dwm`, `qtile`, `xmonad`, `river`, `herbstluftwm`).
- **WAL (Write-Ahead Log)**: Transaction JSON logs written by `zerotsoa` before mutating `$HOME`, enabling exact `zerotsoa rollback` and interrupted crash recovery (`zerotsoa rollback --recover`).
- **Wayland**: Modern Linux display server protocol where the compositor communicates directly with kernel modesetting (KMS/DRM) and clients render buffers shared with the compositor.
- **Widget Engine / Desktop Shell (`widgets`)**: A programmable toolkit for building custom desktop bars, dashboards, notifications, and OSD overlays (such as Eww, AGS / Astal, Quickshell, or Fabric).
- **X11 (X Window System / Xorg)**: Classic network-transparent display server protocol where a separate window manager (`i3`, `bspwm`, `awesome`, `openbox`, `dwm`) controls window placement and a standalone compositor (such as Picom) handles transparency and shadows.
- **`zerotsoa` / `Zerotsoafile.toml`**: The official pure-Rust CLI and guided TUI for 0xTsoa, and its portable bundle manifest format exported via `zerotsoa bundle export`.

---

**Previous**: [Troubleshooting](Troubleshooting) | **Next**: [Roadmap](Roadmap)
