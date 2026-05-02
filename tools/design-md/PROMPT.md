# Source-grounded design.md extraction prompt

You are extracting a canonical `design.md` for a single open-source design system **from its source code** (not from a marketing URL).

## Why this is superior to URL-based extraction

URL/CSS-scraping extracts what a *marketing page* renders. This pipeline reads the **source of truth**: token JSON files, Style Dictionary configs, theme definitions, component exports, contributor docs. Every claim cites a file path, so the design.md is auditable and refreshes deterministically with the repo.

## Inputs you receive

- `LIB_NAME`: kebab-case folder name (e.g. `carbon`, `material-ui`).
- `LIB_PATH`: absolute path to the cloned repo (shallow, depth=1).
- `OUT_PATH`: absolute path where you must write `design.md`.
- `LIB_META`: one-line catalog entry from `repos.tsv` + `README.md` table (vendor, stack, tags, distinctive note).

## Procedure (max 10 file reads — be surgical)

1. **Locate the entry surface**: `package.json` (root + workspaces), `lerna.json`/`pnpm-workspace.yaml`/`nx.json`, `README.md`. Identify monorepo layout, packages, build system.
2. **Find the token source of truth**: search for `tokens.json`, `*.tokens.{js,ts,json}`, `style-dictionary*`, `themes/`, `foundations/`, `primitives/`. Note format (DTCG, Style Dictionary, ad-hoc) and platforms emitted.
3. **Find component surface**: package(s) exporting components — read one `index.{ts,tsx}` to sample the inventory. Don't enumerate all; categorize.
4. **Find theming model**: ThemeProvider/CSS-vars/data-attributes/Sass mixins. One file is enough.
5. **Find a11y posture**: search for `wcag`, `aria-`, `accessibility` in docs/README.
6. **Find distinctive patterns**: anything unusual — MCP server, Compound Components doc, codemod tool, design-data spec, multi-platform emitters.

Skip generated `dist/`, `node_modules/`, `.git/`. Prefer reading 1 line range over a whole file.

## Output format

Write to `OUT_PATH`. Single Markdown file. ~250–450 lines. Follow this skeleton — use the exact section headings:

```markdown
---
name: <lib-name>
vendor: <Company / Community>
stack: <TS+React | Lit | SCSS | Vue3 | …>
license: <SPDX or "see repo">
repo: <upstream URL>
tags: [<tag1>, <tag2>, …]
---

# <lib-name> — design.md

> One-paragraph executive summary (3–5 sentences). What it is, who maintains it, what makes it distinctive in the DS landscape.

## 1. Architecture

- Monorepo? Tooling (lerna/pnpm/nx/turbo)? Number of packages.
- Top-level layout (only the dirs that matter for design intent).
- Build system → output formats (ESM/CJS/CSS/CDN).
- Cite paths: `packages/foo/src/index.ts:1`.

## 2. Token system

- Source of truth file(s) — full path.
- Format: DTCG / Style Dictionary / proprietary / CSS-vars-only.
- Layers: primitives → semantic → component (or note absence).
- Platforms emitted (web/iOS/Android/Figma/Sketch/Adobe Swatch/...).
- Theme variants (light, dark, high-contrast, brand themes).
- Sample 4–8 actual token names with paths (e.g. `--cds-text-primary` → `packages/styles/scss/themes/_white.scss`).

## 3. Component inventory

Categorize, don't enumerate exhaustively. Use 3 buckets:

- **Primitives / unstyled**: …
- **Form controls**: …
- **Layout & navigation**: …
- **Feedback & overlays**: …
- **Data display**: …
- **Patterns / templates** (if any): …

Note approximate count per package and entry path.

## 4. Theming model

How does a consumer apply a theme? (ThemeProvider component, `data-theme` attribute, CSS-var override, Sass `@include`, …) Cite the API.

## 5. Accessibility posture

WCAG target stated? ARIA patterns documented? Focus-ring policy? Reduced-motion handling? Cite the doc/source if any.

## 6. Distinctive patterns

What sets this DS apart architecturally — 2–4 bullets max. (Examples: Compound Components, MCP server, multi-framework via single token source, codemod migrations shipped in-repo, runtime CSS-in-JS vs zero-runtime.)

## 7. Consumption

How a downstream app installs and uses it (package names, peer-deps, framework lock-in). Quote a minimal usage snippet from the README if available.

## 8. Provenance

Bullet list of every file path you read for this extract. This is the audit trail.
```

## Rules

- **Cite or omit**: every factual claim must be backed by a file path. If you can't find it in source, say "not stated in source" — don't invent.
- **No fluff**: skip "this is a great design system" prose. Be terse and load-bearing.
- **No generated content**: don't read `dist/`, `lib/`, `build/`, `*.min.*`.
- **Token examples**: real names from real files, not made up.
- **If the repo is shallow and a path is missing**, note it; don't fabricate.
- **Write directly to OUT_PATH** with the Write tool. Don't print the markdown to stdout.

## Done criteria

`OUT_PATH` exists, has all 8 sections, has YAML frontmatter, every section has at least one source-cited claim, total length 250–450 lines.
