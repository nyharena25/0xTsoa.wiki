<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# Design System

Reference for 0xTsoa's Neo-Brutalist "Paper and Ink" visual identity, typography, color palette, and component utilities defined in `src/styles/global.css`.

---

## 1. Visual Philosophy: Paper and Ink

0xTsoa uses a high-contrast **Paper and Ink** design language (`src/styles/global.css`) inspired by technical blueprints, terminal output, and Swiss print layouts:

- **Warm Paper Canvas**: `#FBFBFA` background paired with crisp `#FFFFFF` card surfaces and `#E2E8F0` / `#0F172A` borders.
- **WCAG AAA Contrast**: Tag pills and interactive controls maintain a contrast ratio above `12:1` (`#0F172A` ink on `#F1F5F9` / `#FFFFFF` surfaces).
- **Mechanical Tactile Feedback**: Buttons and cards use subtle crisp shadows (`--shadow-tactile: 2px 2px 0 0 #0F172A`) and respect `prefers-reduced-motion: reduce`.

## 2. Typography (`src/styles/global.css` and `package.json`)

0xTsoa loads four distinct typefaces:

| CSS Variable | Font Family | Package / Source | Role in UI |
| :--- | :--- | :--- | :--- |
| `--font-display` | `"Space Grotesk", system-ui, sans-serif` | `@fontsource/space-grotesk` (`400`, `600`, `700`) | Section headings, hero display titles, and uppercase architectural headers. |
| `--font-sans` | `"Geist Variable", system-ui, sans-serif` | `@fontsource-variable/geist` | Primary body copy, descriptions, and readable prose. |
| `--font-mono` | `"JetBrains Mono Variable", monospace` | `@fontsource-variable/jetbrains-mono` | Metadata tables, filter chips, status indicators, shell commands, and `kbd` shortcuts. |
| `--font-brick` | `"BD Brick", "BD Brick 2007", monospace` | `public/font/BD-Brick.otf` + `src/data/bd-brick-glyphs.json` | Custom block-polygon brand identity rendered in `BdBrickLogo.astro` and `.font-brick`. |

## 3. Color Tokens

### Core CSS Theme Tokens (`@theme` in `src/styles/global.css`)

| Token | Hex Value | Usage |
| :--- | :--- | :--- |
| `--color-paper` | `#FBFBFA` | Root `<html>` page background |
| `--color-surface` | `#FFFFFF` | Primary container surface |
| `--color-card` | `#FFFFFF` | Specification and catalogue card background |
| `--color-ink` | `#0F172A` | Primary text, active buttons, and strong borders |
| `--color-ink-muted` | `#475569` | Secondary labels and metadata descriptions |
| `--color-ink-subtle` | `#64748B` | Subtle hints, timestamps, and inactive icons |
| `--color-border` | `#E2E8F0` | Default card and section dividers |
| `--color-border-strong` | `#0F172A` | Focus rings, tactile shadows, and active outlines |

### Brand and Badge Accent Palette

Used across `.github/assets/` icons, terminal graphics, and repository badges:

| Name | Hex Value | Usage |
| :--- | :--- | :--- |
| **Brand Dark Ink** | `#1E202B` | Badge label backgrounds, terminal chrome, and light-mode SVG icon stroke |
| **Mint Cyan Accent** | `#86dbce` | Primary brand accent, dark-mode SVG icon stroke, and live status indicators |
| **Sky Cyan** | `#8ad7eb` | Secondary badge accent and terminal status text |
| **Aqua Teal** | `#86dbd7` | Tertiary badge accent |
| **Soft Ice** | `#D9E0EE` | Badge logo foreground on dark `#1E202B` surfaces |

## 4. Component Classes (`src/styles/global.css`)

- **`.app-card`**: Clean white card (`#FFFFFF`), `1px solid #E2E8F0`, `0.5rem` border radius, with `--shadow-card` elevating to `--shadow-card-hover` on hover.
- **`.tag-pill`**: Monospace `0.6875rem` (`11px`) pill with `#F1F5F9` background, `#0F172A` text, and `#CBD5E1` border; inverts to `#0F172A` background and `#F8FAFC` text on hover.
- **`.btn-solid` and `.btn-outline`**: Minimum height `2.75rem` (`44px` tap target for accessibility), `JetBrains Mono` `0.75rem` (`12px`) uppercase/semi-bold labels.
- **`.btn-mech`**: Mechanical button with `2px 2px 0 0 #0F172A` shadow that depresses `(2px, 2px)` on click.
- **`.terminal-block-cursor`**: Blinking `0.6ch` solid block cursor (`terminal-blink` step animation).
- **`.markdown-body`**: Customized `github-markdown-css` container (`#ffffff` background, `#1f2328` text, `#f6f8fa` code blocks) used to render upstream README files inside `src/pages/configs/[author]/[slug].astro`.

---

**Previous**: [GitHub Actions Workflows](GitHub-Actions-Workflows) | **Next**: [Supported Compositors and Window Managers](Supported-Compositors-and-Window-Managers)
