# AGENTS.md — Operational Guide for Local & Remote Coding Agents

This file defines the mandatory repository workflows, authoring conventions, design system rules, and validation gates for any AI coding agent (local or remote) working in `kumarshaz/kumarshaz.github.io`.

---

## 1. Author Persona & Architectural Charter

Before writing content or modifying UI templates, read **[`docs/shashi-kumar.md`](docs/shashi-kumar.md)** to align with Shashi Kumar's architectural voice and philosophies:

- **Core Mission**: Transitioning engineering culture from **"Master Blacksmiths"** (manual, effort-based labor on boilerplate) to **"Master Goldsmiths"** (high-precision logic, spec-driven intent, and handling business uncertainty).
- **The "Lego" Framework**: Standardized, rigid skeletons (.NET, REST, SQL, internal NuGet/npm feeds) paired with modular joints defined via Spec-Driven Development (SDD) so features can be built and replaced ("plastic surgery") without compromising the core anatomy.
- **Architectural Focus**: Hexagonal (Ports & Adapters) architecture, DDD, CQRS, Packaged Business Capabilities (PBC), MACH architecture, Wardley Mapping, and pragmatic enterprise modernization.
- **Communication Style**: Prioritize **diagrams, structured lists, and executive technical clarity** over dense or casual hobbyist prose.

---

## 2. Workflow for Creating a New Blog Post

Whenever the user asks a local or remote agent to create or draft a new blog post, follow these steps strictly:

### Step 1: Create a New Topic Branch from `origin`

1. Fetch the latest state from `origin`:
   ```bash
   git fetch origin
   ```
2. Create and switch to a new branch based on `origin/main` using the naming pattern **`blogs/{topic-name}`** (or **`bolgs/{topic-name}`** if explicitly requested by the user), where `{topic-name}` is a lowercase kebab-case slug:
   ```bash
   git checkout -b blogs/{topic-name} origin/main
   ```
   > **Important**: Never commit directly to `main`. Pushing to `main` triggers the production GitHub Pages deployment workflow (`.github/workflows/deploy.yml`).

### Step 2: Activate Writing & Mermaid Diagramming Skills

Before drafting the article or its diagrams:

1. **Discover Installed Skills**:
   - If your agent environment provides skill discovery tools (`list_skills`, `lookup_skill`, `lookup_skills`), call them first and load any **writing**, **editorial**, or **Mermaid diagramming** skills available in the environment.
   - Check local/workspace skill directories if present (e.g., `.agent/skills/`, `.agents/skills/`, `~/.gemini/antigravity/skills/`, `~/.claude/skills/`).
2. **Apply the Mermaid Diagramming Skill**:
   - Use your Mermaid diagramming skill to translate architectural concepts, system topologies, evolutionary stages, and socio-technical flows into clear, well-structured Mermaid diagrams.
   - Pair visual diagrams with structured breakdowns and concise executive takeaways as modeled in [`src/content/blog/why-i-love-wardley-mapping.md`](src/content/blog/why-i-love-wardley-mapping.md) and [`src/content/blog/what-is-blacksmith-to-goldsmith.md`](src/content/blog/what-is-blacksmith-to-goldsmith.md).

### Step 3: Initialize the Markdown File with Standard Frontmatter

Create the post at `src/content/blog/{topic-name}.md`. Every blog post **must** begin with frontmatter conforming to the Zod schema in [`src/content.config.ts`](src/content.config.ts):

```markdown
---
title: "Your Architectural Title Here"
description: "A concise 1–2 sentence executive abstract summarizing the architectural thesis and value proposition."
pubDate: YYYY-MM-DD
heroImage: '../../assets/your-image.png'
category: "Essay"
tags: ["Architecture", "SDLC", "AI"]
readingTime: "6 min read"
status: "Published"
docId: "ARCH-YYYY-NN"
---
```

#### Frontmatter Field Reference

| Field | Required | Type / Allowed Values | Notes |
| :--- | :--- | :--- | :--- |
| `title` | Yes | `string` | Headline displayed in the article masthead and index ledger. |
| `description` | Yes | `string` | Executive abstract displayed under the title and in RSS/SEO metadata. |
| `pubDate` | Yes | `YYYY-MM-DD` | Publication date (coerced to `Date`). |
| `updatedDate` | No | `YYYY-MM-DD` | Optional last-updated date shown in the left metadata rail. |
| `heroImage` | No | Relative path (`../../assets/...`) | Optional hero diagram/illustration stored in `src/assets/`. |
| `category` | Yes | `"Essay"` \| `"Practitioner Note"` \| `"Research"` \| `"Perspective"` | Defaults to `"Essay"`. Use `"Practitioner Note"` for hands-on engineering patterns (do **not** use `"Field Note"`). |
| `tags` | Yes | `string[]` | Array of topic tags (e.g., `["Architecture", "DDD", "SDLC", "AI"]`). Generates `/blog/tag/[tag]/` routes automatically. |
| `readingTime` | Recommended | `string` (e.g., `"6 min read"`) | Displayed in the article masthead and blog index ledger. |
| `status` | Yes | `"Published"` \| `"Evergreen"` \| `"Draft"` | Defaults to `"Published"`. |
| `docId` | Recommended | `string` (e.g., `"ARCH-2026-04"`) | Sequential document identifier in `ARCH-YYYY-NN` format. |

> **Foundry ("What I Build") Collection (`src/content/foundry/`)**: Architecture products, platforms, and toolkits live in `src/content/foundry/{slug}.md` and render at `/foundry` and `/foundry/{slug}/`. Foundry frontmatter uses the same structure with `category` (`"Platform"` | `"Architecture Toolkit"` | `"Developer Tool"` | `"Open Source"`), `status` (`"Active"` | `"Evergreen"` | `"Production"` | `"Open Source"`), optional `repoUrl`, optional `liveUrl` (renders the `Product UI ↗` button beside `GitHub Repo ↗`), and `docId` (`"FNDRY-YYYY-NN"`).

### Step 4: Authoring Mermaid Diagrams & Code Blocks

- **Mermaid Diagrams**:
  - Write standard fenced ```` ```mermaid ```` code blocks directly in Markdown.
  - [`src/layouts/BlogPost.astro`](src/layouts/BlogPost.astro) automatically transforms every ```` ```mermaid ```` block into a `.mermaid-blueprint` figure container with a dot-matrix blueprint background, an interactive zoom & exporter toolbar (`−`, zoom `%`, `+`, `Reset`, `SVG`, high-DPI `PNG`, and fullscreen lightbox `Expand`/`Collapse` with `Esc`/backdrop dismissal), and live Light/Dark theme token synchronization via Mermaid v12 (`theme: 'base'`, `@mermaid-js/layout-elk`, and `@mermaid-js/layout-tidy-tree`).
  - **Descriptive Figure Titles & Export Filenames**: Every `.mermaid-blueprint` header bar displays a meaningful plain descriptive title rather than a generic counter. Authors can declare an explicit title with a Mermaid comment (`%% title: Clean-Core Sidecar Interaction`) or `accTitle:` (on supported types such as `flowchart`); otherwise [`src/layouts/BlogPost.astro`](src/layouts/BlogPost.astro) resolves one automatically from YAML `title:`, `timeline` `title`, `mindmap` `root(...)` label, or the nearest preceding Markdown heading (falling back to `Figure N`). Exported `.svg`/`.png` filenames inherit the slugified title automatically.
  - **Copyright Watermark & Export Fidelity**: Every rendered diagram and toolbar export (`.svg` and high-DPI `.png`) automatically appends a theme-synchronized copyright footer band (`© YYYY Shashi Kumar · shashinkumar.com`) via `applyCopyrightWatermarkToSvg`. Live page diagrams keep a transparent backdrop over the `.mermaid-blueprint` grid, while downloaded standalone `.svg` and `.png` exports embed the active Light/Dark `--bg-surface` canvas background so dark-mode diagrams remain self-contained and legible.
  - **Uniform Subgraph Node Sizing Standard**: Within every Mermaid subgraph containing two or more sibling nodes, the largest-content sibling dictates the uniform dimensions (width & height) for all siblings in that subgraph so smaller nodes receive balanced padding rather than jagged box sizes. [`src/layouts/BlogPost.astro`](src/layouts/BlogPost.astro) enforces this automatically via pre-ELK two-pass measurement/equalization (`createUniformSubgraphRender`). Keep sibling nodes inside a subgraph visually comparable in structure so automatic sizing aligns cleanly.
  - For multi-stage `flowchart` diagrams, opt into ELK via diagram frontmatter (`---\nconfig:\n  layout: elk\n---`) and prefer `flowchart TB` when chaining 3+ subgraphs so SVGs remain readable inside the main prose column. `accTitle:` and `accDescr:` are supported in `flowchart` blocks under Mermaid `12.3.0`.
  - For `mindmap` diagrams, opt into Tidy-Tree via diagram frontmatter (`---\nconfig:\n  layout: tidy-tree\n---`) so branches render cleanly with the bidirectional `@mermaid-js/layout-tidy-tree` engine ([`src/layouts/BlogPost.astro`](src/layouts/BlogPost.astro) also enforces `tidy-tree` automatically at runtime if omitted). **Do NOT add `accTitle:` or `accDescr:` inside `mindmap` blocks**—Mermaid `12.3.0`'s mindmap lexer lacks those rules and will misparse them; rely on `%% title:` or `root(...)` instead. Verify any unfamiliar Mermaid directive against the installed `node_modules/mermaid` package before committing.
  - Quote node labels that contain parentheses, colons, slashes, or special characters (e.g., `A["Domain Service (Hexagonal Port)"] --> B["Event Bus"]`).
  - Do **not** embed hardcoded theme overrides (`%%{init: {'theme': 'dark'}}%%`) that prevent automatic Light/Dark mode token synchronization.
- **Code & ASCII Blocks**:
  - Always include a language identifier on fenced blocks (e.g., ```` ```text ````, ```` ```csharp ````, ```` ```typescript ````, ```` ```yaml ````).
  - Syntax highlighting uses Shiki dual themes (`github-light` in Light Mode, `github-dark` in Dark Mode) configured in [`astro.config.mjs`](astro.config.mjs) and [`src/styles/global.css`](src/styles/global.css) to ensure high contrast on both surfaces.

### Step 5: Build, Validate, Commit, and Push

Before finishing the task, run the build and automated validation suite:

```bash
npm run build
npm run validate
```

Once all checks pass (`0 failed`), stage, commit, and push the topic branch to `origin`:

```bash
git add src/content/blog/{topic-name}.md
git commit -m "feat(blog): add {topic-name} post"
git push -u origin blogs/{topic-name}
```

---

## 3. Design System & UI Architecture ("Engineering Notebook" — Option D)

The site implements a **Token-Driven Editorial Design System** inspired by technical RFCs and architectural monographs, built on three CSS layers without heavy UI component libraries:

1. **Tier 1–3 Design Tokens ([`src/styles/tokens.css`](src/styles/tokens.css))**:
   - **Typography (SIL Open Font License 1.1)**:
     - `--font-display`: `'Space Mono', 'IBM Plex Mono', monospace` (headlines & mastheads)
     - `--font-sans`: `'IBM Plex Sans', -apple-system, BlinkMacSystemFont, sans-serif` (long-form prose)
     - `--font-mono`: `'IBM Plex Mono', 'Space Mono', monospace` (metadata rails, badges, code, and Mermaid diagrams)
   - **Color Themes**:
     - **Light Mode (*Engineering Paper & Signal Rust*)**: Warm technical paper canvas (`#F2F1EC`), elevated surface (`#E7E5DD`), deep carbon ink (`#111111`), and signal rust accent (`#C84B20`).
     - **Dark Mode (*Anvil Carbon & Signal Amber*)**: Deep anvil carbon canvas (`#111214`), elevated slate surface (`#181A1E`), warm off-white ink (`#EFECE6`), and signal amber accent (`#E87A48`).
   - **Mermaid Tokens**: `--mermaid-node-bg`, `--mermaid-node-border`, `--mermaid-line`, `--mermaid-cluster-bg`.
2. **Layout Primitives ([`src/styles/layout.css`](src/styles/layout.css))**:
   - `.notebook-container`: Open `1120px` container without outer boxy wireframe walls.
   - `.architect-grid`, `.architect-rail`, `.architect-main`: Asymmetric 2-column specification layout (`230px` sticky left metadata/TOC rail + `72ch` main prose column) separated by a single interior hairline rule and anchored by bold `2px solid var(--border-strong)` horizontal section dividers.
   - `.mermaid-blueprint`: Dot-matrix technical figure container for Mermaid diagrams.
3. **UI Cleanliness Guardrails**:
   - Do **not** add decorative pseudo-code strings (such as `MONOGRAPH // SYS.ARCH`, `SECTION // TAXONOMY`, or `DOM-01` serial numbers) to the UI.
   - When adding or modifying categories in [`src/pages/blog/index.astro`](src/pages/blog/index.astro), ensure `categoryCounts` includes every category rendered in the filter rail so `.taxonomy-count` badges are always populated.

---

## 4. Commands & Validation Gate

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Start the local Astro development server at `http://localhost:4321`. |
| `npm run build` | Build the production static site into `dist/`. |
| `npm run validate` | Run [`scripts/validate-ui.mjs`](scripts/validate-ui.mjs) (315+ automated checks covering CSS token tiers, layout primitives, Zod content schema, static route generation, internal link integrity, taxonomy badge counts, Shiki dual-theme contrast, and Mermaid blueprint rendering). |
| `npm run check` | Convenience alias for `npm run build && npm run validate`. |

---

## 5. Multi-Part Series, Empirical Rigor & Cohesion Guardrails

Apply these mandatory rules whenever authoring, editing, or reviewing multi-part blog series or empirical posts:

1. **Cross-Linking, Series Navigation & `#fragment` Verification**:
   - Place a standardized `> **Series Navigation:**` bar immediately beneath the opening provenance callout on every post in a series (bolding the current part and linking all sibling parts).
   - Never leave plain-text references to other parts (`"Part 1"`, `"Part 2"`, `"Part 3"`, or a referenced config pack). Convert every cross-reference into a clickable internal link.
   - After `npm run build`, verify that every newly added `#fragment` deep-link anchor exists as a literal `id="..."` attribute inside `dist/blog/*/index.html` (`scripts/validate-ui.mjs` verifies page links, not section `#fragment` IDs).
2. **Shared Series Tags & Deterministic Sort Order**:
   - Ensure every post in a series carries the series' core discovery tags (e.g., `"SDLC"`, `"Code Review"`) so `/blog/tag/[tag]/` routes never silently omit an installment.
   - Preserve genuine `pubDate` values rather than fabricating sequential dates; [`src/pages/blog/index.astro`](src/pages/blog/index.astro) breaks `pubDate` ties deterministically using `docId` (descending), then `id` (descending).
3. **Standardized Provenance & Promise-to-Artifact Parity**:
   - Reuse one consistent provenance citation template across every post in a series (identical SSRN label, repo link, Zenodo DOI + `records/` URL, and verification counts) instead of ad hoc shortened variants.
   - Never promise platforms, rules, or config snippets in Part N (e.g., *"GitHub/GitLab"*, *"Branch Protection"*, or *"structured PR template"*) that Part N+1 does not deliver. Match platform API/config keys verbatim across prose, tables, and code blocks (e.g., GitHub Repository Ruleset's `dismiss_stale_reviews_on_push`, not legacy `dismiss_stale_reviews`).
4. **Empirical Rigor & Observational Caveat Parity**:
   - When an empirical result is observational and carries a caveat or paired control in one post (e.g., `Human_First` vs. `Bot_First` anchored by the `191`-repo paired intra-repository control), carry that caveat—and non-causal wording (*"is associated with"*, *"correlates with"*, not *"causes"* / *"buys you"*)—into **every** post in the series, especially executive/board-level pieces.
5. **Direct Verification of Cross-Post Attributions**:
   - Never attribute a specific brand name, multiplier, or dollar metric (e.g., `TypeSafe Jev`, `4.20x–10.09x`, `$0.0262/PR`) to an earlier blog post without opening that file and confirming verbatim. Clearly separate what the earlier post stated from new findings introduced by the current study.
6. **Disambiguate Counts, Units, Subsets & Shorthand Labels**:
   - Distinguish distinct units explicitly on first mention: e.g., PR counts vs. review *events* (`6,004` human-reviewed PRs vs. `16,886` formal review events), per-comment averages vs. full walkthrough summaries (`968.6` chars/comment vs. `3,000+`-char walkthroughs), overlapping sample frames (`N = 312` hydrated across 3 repos vs. `N = 348` wider pooled coding-agent subset from `553` reparsed PRs), and PR-level rates vs. file-level churn (`56.16%` 30d SZZ bugfix rate vs. `42.24%` bugfix file churn).
   - Define shorthand cohort labels (`Cohort B`, `Cohort C`) and scorecard subset labels (e.g., `agent cold-file`, `Bot+Human force-push`) inline on first use.
7. **Prose, Table & Diagram Alignment**:
   - Keep hyphenation (`Tier-1`, `Tier-2`, `Tier-3`), full tier enumerations (e.g., `Rust/C++/Go/Zig`, not selectively dropped subsets), numeric rounding (`51.41%`, not `51.4%`), and subset qualifiers inside Mermaid nodes (e.g., `61.22% 30d SZZ if Force-Pushed`) aligned with prose and tables.
   - Ensure every edge in a causal/mapping Mermaid diagram (`Vanity Metric → Hidden Liability → Board KPI`) mirrors the exact relationship explained in the prose and summary table.
8. **Preserve Existing Hero Images**:
   - Never update, overwrite, or regenerate existing `heroImage` assets during editorial, cohesion, or metadata updates unless the user explicitly asks for image changes.
