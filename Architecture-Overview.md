# 🏗️ Architecture Overview

0xTsoa is a static, content-driven site. Everything is resolved at build time.

# Architecture Overview

`0xTsoa` is a fully static, content-driven site where all data resolution, validation, and search indexing execute strictly at build time.

---

## Build Pipeline

```mermaid
flowchart TD
    A["configs/&lt;author&gt;/&lt;slug&gt;.json"] -->|Zod + JSON Schema| B(CI Validation)
    B --> C["scripts/fetch-votes.ts"]
    C -->|Fetch issue reactions| D["src/generated/votes.json"]
    D --> E["astro build"]
    E -->|Generates| F["Static HTML + /index.json"]
    F --> G["pagefind --site dist"]
    G -->|Indexes| H[Offline Full-Text Search]
    H --> I[Deploy: GitHub Pages / Vercel]
```

## Technology stack

| Layer | Technology |
| --- | --- |
| Static site engine | Astro |
| Styling | Tailwind CSS v4 (“Paper & Ink” design tokens) |
| Validation | Zod + JSON Schema |
| Search | Pagefind |
| Markdown | Marked + sanitize-html |
| Tests | Vitest |
| Automation | GitHub Actions |

## Key directories

| Path | Role |
| --- | --- |
| `configs/` | The registry itself (licensed CC BY 4.0) |
| `schema/` | `config.schema.json` and `example.config.json` |
| `scripts/` | Validation, vote syncing, issue-to-config conversion, ingestion |
| `src/lib/` | URL rewriting, validators, vote parsing |
| `src/pages/` | Home, catalogue, setup pages, `index.json` |
| `site.config.ts` | Repo owner, site URL, base path (detected automatically for Pages and Vercel) |