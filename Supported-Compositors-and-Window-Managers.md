<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Supported Compositors and Window Managers

Complete breakdown of all window managers, Wayland compositors, desktop environments, categories, distributions, and component tags across the 173 configurations in `configs/`.

---

## 1. Schema-Supported Window Managers and Desktop Environments (`WMS`)

`src/lib/schema.ts` defines 21 valid values for the `wm` property. Below is the complete list with display server type, schema key, UI label, and current number of indexed configurations in `configs/`:

| Schema Key (`wm`) | UI Label | Primary Display Server | Indexed Entries in `configs/` |
| :--- | :--- | :--- | :--- |
| `hyprland` | Hyprland | Wayland | 19 |
| `gnome` | GNOME | Wayland / X11 (`both`) | 10 |
| `kde` | KDE Plasma | Wayland / X11 (`both`) | 6 |
| `awesome` | AwesomeWM | X11 | 5 |
| `i3` | i3 | X11 | 4 |
| `openbox` | Openbox | X11 | 3 |
| `bspwm` | bspwm | X11 | 2 |
| `dwm` | dwm | X11 | 2 |
| `sway` | Sway | Wayland | 1 |
| `niri` | niri | Wayland | 1 |
| `wayfire` | Wayfire | Wayland | 1 |
| `labwc` | labwc | Wayland | 1 |
| `qtile` | Qtile | Wayland / X11 (`both`) | 1 |
| `river` | River | Wayland | 0 (Supported in schema, awaiting submissions) |
| `xmonad` | XMonad | X11 | 0 (Supported in schema, awaiting submissions) |
| `herbstluftwm` | herbstluftwm | X11 | 0 (Supported in schema, awaiting submissions) |
| `xfce` | Xfce | X11 / Wayland | 0 (Supported in schema, awaiting submissions) |
| `cinnamon` | Cinnamon | X11 / Wayland | 0 (Supported in schema, awaiting submissions) |
| `cosmic` | COSMIC | Wayland | 0 (Supported in schema, awaiting submissions) |
| `any` | Any WM / DE | Wayland / X11 (`both`) | 117 (Cross-WM themes, bars, launchers, icons, tools) |
| `other` | Other | Any | 0 |

---

## 2. Indexed Entries by Window Manager and Compositor

### Wayland Compositors

#### Hyprland (`wm: "hyprland"`, 19 entries)
- `axenide/ax-shell`: Ax-Shell (`dotfiles`, tags: `fabric`, `python`, `notch`, `matugen`, `archived`)
- `aylur/dotfiles`: Aylur Dotfiles (`dotfiles`, tags: `ags`, `gtk`, `typescript`)
- `caelestia-dots/shell`: Caelestia Shell (`dotfiles`, tags: `quickshell`, `material-you`, `dashboard`)
- `catppuccin/hyprland-theme`: Catppuccin Hyprland (`colorscheme`, tags: `pastel`, `hyprland-theme`, `4-flavors`)
- `end-4/dots-hyprland`: Illogical Impulse Dots (`dotfiles`, tags: `quickshell`, `material-you`, `ai-sidebar`, `auto-install`)
- `flickowoa/dotfiles`: flick0 Dotfiles (`dotfiles`, tags: `eww`, `retro`)
- `hyde-project/hyde`: HyDE (`dotfiles`, tags: `waybar`, `rofi`, `multi-theme`, `auto-install`)
- `hyprland-community/awesome-hyprland`: Awesome Hyprland (`resource`, tags: `awesome-list`)
- `hyprwm/hyprland-core`: Hyprland Reference Compositor (`wm`, tags: `tiling`, `animations`, `plugins`, `dynamic-tiling`)
- `hyprwm/hyprlock`: hyprlock (`lockscreen`, tags: `gpu`, `widgets`)
- `hyprwm/hyprpaper`: hyprpaper (`tool`, tags: `wallpaper`)
- `jakoolit/arch-hyprland`: JaKooLit Arch Hyprland (`dotfiles`, tags: `waybar`, `rofi`, `swaync`, `auto-install`)
- `jas-singhfsu/hyprpanel`: HyprPanel (`bar`, tags: `ags`, `notifications`, `dashboard`, `archived`)
- `linuxmobile/hyprland-dots`: linuxmobile Hyprland Dots (`dotfiles`, tags: `eww`, `archived`)
- `misterio77/foundry`: Misterio77 nix-config (`dotfiles`, tags: `nix`, `flakes`, `home-manager`)
- `mylinuxforwork/dotfiles`: ML4W Dotfiles (`dotfiles`, tags: `waybar`, `rofi`, `matugen`, `auto-install`)
- `nwg-piotr/nwg-dock-hyprland`: nwg-dock-hyprland (`dock`, tags: `gtk`, `css`)
- `prasanthrangan/hyprdots`: HyDE Hyprdots (`dotfiles`, tags: `waybar`, `rofi`, `kitty`, `dynamic-theming`, `auto-install`)
- `scorpion-26/gbar`: gBar (`bar`, tags: `gtk`, `cpp`, `lightweight`)

#### Sway (`wm: "sway"`, 1 entry)
- `swaywm/sway-core`: Sway Wayland Workstation (`wm`, tags: `tiling`, `i3-compatible`, `wlroots`)

#### niri (`wm: "niri"`, 1 entry)
- `yalter/niri-desktop`: Niri Scrollable Wayland (`wm`, tags: `scrollable-tiling`, `rust`, `gestures`)

#### Wayfire (`wm: "wayfire"`, 1 entry)
- `wayfirewm/wayfire`: Wayfire (`wm`, tags: `wlroots`, `effects`, `plugins`)

#### labwc (`wm: "labwc"`, 1 entry)
- `labwc/labwc`: labwc (`wm`, tags: `stacking`, `wlroots`, `openbox-like`)

### X11 and Hybrid Tiling / Stacking Window Managers

#### AwesomeWM (`wm: "awesome"`, 5 entries)
- `elenapan/dotfiles-awesome`: Elena Aphelion Desktop (`dotfiles`, tags: `lua`, `widgets`, `dashboard`, `pastel`)
- `janleigh/dotfiles`: janleigh Dotfiles (`dotfiles`, tags: `lua`, `widgets`, `archived`)
- `namishh/crystal`: Crystal (`dotfiles`, tags: `lua`, `widgets`, `multi-theme`)
- `rxyhn/yoru-awesome`: Yoru AwesomeWM (`dotfiles`, tags: `lua`, `widgets`, `dashboard`, `archived`)
- `syndrizzle/hotfiles`: Hotfiles (`dotfiles`, tags: `lua`, `widgets`, `dashboard`)

#### i3 (`wm: "i3"`, 4 entries)
- `i3/i3-tiling`: i3 Tiling Classic (`wm`, tags: `tiling`, `lightweight`, `manual-tiling`)
- `ibrahimbutt/direwolf-arch-rice`: Direwolf Arch Rice (`resource`, tags: `guide`, `beginner-friendly`)
- `meskarune/i3lock-fancy`: i3lock-fancy (`lockscreen`, tags: `blur`, `bash`)
- `mitchellh/nixos-config`: mitchellh NixOS Config (`dotfiles`, tags: `nix`, `flakes`, `vm`)

#### Openbox (`wm: "openbox"`, 3 entries)
- `jgmenu/jgmenu`: jgmenu (`launcher`, tags: `root-menu`, `lightweight`)
- `o9000/tint2`: tint2 (`bar`, tags: `taskbar`, `lightweight`)
- `owl4ce/dotfiles`: owl4ce Openbox Dots (`dotfiles`, tags: `tint2`, `polybar`, `multi-theme`, `archived`)

#### bspwm (`wm: "bspwm"`, 2 entries)
- `baskerville/bspwm`: bspwm (`wm`, tags: `tiling`, `binary-tree`, `sxhkd`)
- `gh0stzk/dotfiles-bspwm`: gh0stzk BSPWM Studio (`dotfiles`, tags: `polybar`, `rofi`, `eww`, `multi-theme`, `auto-install`)

#### dwm (`wm: "dwm"`, 2 entries)
- `christitustech/dwm-titus`: dwm-titus (`dotfiles`, tags: `suckless`, `c`, `rofi`)
- `siduck/chadwm`: chadwm (`dotfiles`, tags: `suckless`, `c`, `patched`)

#### Qtile (`wm: "qtile"`, 1 entry)
- `qtile/qtile`: Qtile (`wm`, `displayServer: "both"`, tags: `tiling`, `python`)

### Full Desktop Environments

#### GNOME (`wm: "gnome"`, 10 entries)
- `aunetx/blur-my-shell`: Blur my Shell (`extension`, tags: `gnome-shell`, `blur`)
- `domferr/tilingshell`: Tiling Shell (`extension`, tags: `gnome-shell`, `tiling`)
- `eliverlara/nordic-gtk`: Nordic Dark Frost Studio (`gtk-theme`, tags: `gtk3`, `gtk4`, `gnome-shell`, `dark`)
- `home-sweet-gnome/dash-to-panel`: Dash to Panel (`extension`, tags: `gnome-shell`, `taskbar`)
- `jeffshee/gnome-ext-hanabi`: Hanabi (`extension`, tags: `gnome-shell`, `live-wallpaper`)
- `mjakeman/extension-manager`: Extension Manager (`extension`, tags: `gnome-shell`, `gtk4`)
- `paperwm/paperwm`: PaperWM (`extension`, tags: `gnome-shell`, `scrollable-tiling`)
- `schneegans/burn-my-windows`: Burn My Windows (`extension`, tags: `gnome-shell`, `kwin`, `effects`)
- `schneegans/fly-pie`: Fly-Pie (`extension`, tags: `gnome-shell`, `pie-menu`)
- `somepaulo/morewaita`: MoreWaita (`icons`, tags: `adwaita`, `libadwaita`)

#### KDE Plasma (`wm: "kde"`, 6 entries)
- `anametologin/krohnkite`: Krohnkite (`extension`, tags: `kwin`, `tiling`, `archived`)
- `bismuth-forge/bismuth`: Bismuth (`extension`, tags: `kwin`, `tiling`, `archived`)
- `luisbocanegra/plasma-panel-colorizer`: Panel Colorizer (`extension`, tags: `plasma`, `panel`)
- `matinlotfali/kde-rounded-corners`: KDE Rounded Corners (`extension`, tags: `kwin`, `effects`)
- `zeroxoneafour/polonium`: Polonium (`extension`, tags: `kwin`, `tiling`)
- `zren/plasma-hud`: Plasma HUD (`extension`, tags: `plasma`, `hud`)

---

## 3. Desktop Categories Breakdown (`configs/`)

Across all 173 entries (including the 117 cross-WM `"wm": "any"` entries), configurations are distributed across all 17 `category` values:

| Category (`category`) | UI Label | Total Entries |
| :--- | :--- | :--- |
| `dotfiles` | Dotfiles & full rices | 21 |
| `colorscheme` | Color schemes & generators | 18 |
| `gtk-theme` | GTK & shell themes | 16 |
| `icons` | Icon themes | 16 |
| `extension` | DE extensions | 14 |
| `launcher` | Launchers & menus | 13 |
| `tool` | Tools & utilities | 11 |
| `bar` | Bars & panels | 10 |
| `resource` | Lists & guides | 10 |
| `wm` | WM & compositors | 8 |
| `login` | Login & greeters | 7 |
| `lockscreen` | Lock screens | 6 |
| `notifications` | Notifications | 6 |
| `cursors` | Cursor themes | 5 |
| `boot` | Boot (GRUB / Plymouth) | 4 |
| `dock` | Docks | 4 |
| `widgets` | Widgets & shells | 4 |

---

## 4. Most Frequent Component and Feature Tags in `configs/`

Generated directly from `configs/*/*.json`:

| Tag | Count | Tag | Count | Tag | Count |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `gtk3` | 16 | `rofi` | 7 | `dmenu-replacement` | 4 |
| `archived` | 16 | `wallpaper-colors` | 7 | `templates` | 4 |
| `gtk4` | 14 | `widgets` | 6 | `daemon` | 4 |
| `gnome-shell` | 12 | `auto-install` | 6 | `macos-like` | 4 |
| `lightweight` | 10 | `plugins` | 5 | `multi-theme` | 4 |
| `tiling` | 9 | `kwin` | 5 | `waybar` | 4 |
| `python` | 9 | `terminal` | 5 | `polybar` | 3 |
| `gtk` | 9 | `dashboard` | 5 | `eww` | 3 |
| `awesome-list` | 8 | `xcursor` | 5 | `wlroots` | 3 |
| `rust` | 8 | `lua` | 5 | `sddm` | 3 |
| `palette` | 8 | `color-variants` | 5 | `greetd` | 3 |
| `css` | 4 | `dotfile-manager` | 4 | `quickshell` | 2 |

---

**Previous**: [Design System](Design-System) | **Next**: [FAQ](FAQ)
