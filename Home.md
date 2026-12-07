<div align="center">
  <a href="https://0xtsoa.vercel.app">
    <img src="https://raw.githubusercontent.com/nyharena25/0xTsoa/main/.github/assets/logo.png" alt="0xTsoa Linux Registry Logo" width="480" />
  </a>
</div>

# 0xTsoa Documentation Wiki

Official documentation for the 0xTsoa open-source, zero-database Linux desktop configuration registry (`https://0xtsoa.vercel.app`).

---

## Overview

**0xTsoa** (also called **ZeroTsoa**, tagline: *"LINUX DESKTOP ARCHITECTURE MADE SIMPLE."*) is a community-curated, zero-database registry for reproducible Linux desktop environments, dotfiles, and window manager setups across Wayland and X11. Every entry in the catalogue is stored as a validated JSON file in `configs/<author>/<slug>.json` inside the [nyharena25/0xTsoa](https://github.com/nyharena25/0xTsoa) repository and compiled at build time into a static Astro site with Pagefind offline search.

 Currently, the registry indexes **173 configurations** spanning **17 desktop categories**, **21 window manager and desktop environment options**, **14 aesthetic styles**, and **13 Linux distributions**.

## Who This Wiki Is For

- **Linux Desktop Users**: Browse, search, filter, verify, and install complete dotfile setups or modular desktop components (bars, launchers, themes, lock screens, extensions).
- **Config Authors and Ricers**: Submit your dotfiles, themes, or utilities via our no-code GitHub Issue Form (`new-config.yml`), Showcase Form (`submit-showcase.yml`), or a direct pull request.
- **Developers and Contributors**: Run the Astro 7 + Tailwind CSS v4 + Pagefind stack locally, understand the Zod schema and GitHub Actions automation, and contribute improvements.
- **Maintainers and Moderators**: Triage submissions, run network and SHA-256 checks, manage vote issues, and moderate community spaces.

## Complete Wiki Page Map

### User Guides
1. [Getting Started](Getting-Started): How to browse, search, filter, and safely install configurations from 0xTsoa.
2. [Installation and Deployment](Installation-and-Deployment): How installation steps (`deps`, `dotfiles`, `reload`), generated `.sh` installers, and SHA-256 checksums work.
3. [ZeroTsoa CLI and TUI](ZeroTsoa-CLI-and-TUI): Full guide to the `zerotsoa` Rust CLI, guided beginner TUI, compact search bar, Compatibility Bot, offline support, and complete command reference.
4. [Supported Compositors and Window Managers](Supported-Compositors-and-Window-Managers): Complete breakdown of all window managers, compositors, desktop environments, categories, and tags in `configs/`.
5. [Voting and Approval](Voting-and-Approval): How `[0xTsoa] <author>/<slug>` vote issues, positive reactions, and the Top 5 Spotlight work.

### Contributor Guides
5. [Submitting a Configuration](Submitting-a-Configuration): Step-by-step walkthrough of the `new-config.yml` issue form and direct pull request workflow.
6. [Showcase Submissions](Showcase-Submissions): How `submit-showcase.yml` issues are ingested and scored by `scripts/ingest-configs.ts`.
7. [Configuration Schema Reference](Configuration-Schema-Reference): Exhaustive reference for every field in `schema/config.schema.json` and `src/lib/schema.ts`.
8. [Security Model](Security-Model): Pinned commit SHAs, script SHA-256 verification, screenshot domain allowlisting, HTML sanitization, and vulnerability reporting.
9. [Upstream Sync](Upstream-Sync): How the nightly `sync-upstream.yml` workflow keeps commit refs, version tags, and GitHub/GitLab/Codeberg stars fresh.

### Architecture and Engineering
10. [Architecture](Architecture): End-to-end build pipeline, zero-database data flow, and Mermaid system diagrams.
11. [Local Development](Local-Development): Cloning, `.env.example` variables, `npm` scripts, Vitest unit tests, and Pagefind indexing.
12. [GitHub Actions Workflows](GitHub-Actions-Workflows): Detailed reference for `deploy.yml`, `ingest.yml`, `issue-to-pr.yml`, `sync-upstream.yml`, and `validate.yml`.
13. [Design System](Design-System): The Neo-Brutalist "Paper and Ink" visual system, typography (*Space Grotesk*, *Geist*, *JetBrains Mono*, *BD Brick*), and CSS tokens.

### Reference and Governance
14. [FAQ](FAQ): Answers to common questions about 0xTsoa, licensing, and submissions.
15. [Troubleshooting](Troubleshooting): Solutions for validation failures, broken screenshots, rate limits, and local build errors.
16. [Glossary](Glossary): Definitions of Linux desktop and ricing terminology used across the platform.
17. [Roadmap](Roadmap): Current project status and maintainer roadmap items.
18. [Maintainers Guide](Maintainers-Guide): Triage checklists, label definitions, merge procedures, and moderation practices.
19. [Community and Support](Community-and-Support): GitHub Discussions categories, Discord server, and Contributor Covenant Code of Conduct.

---

**Previous**: None | **Next**: [Getting Started](Getting-Started)
