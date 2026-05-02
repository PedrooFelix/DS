---
name: spectrum-design-data
vendor: Adobe
stack: TypeScript + JavaScript (ESM, Node 20) + Rust (SDK)
license: Apache-2.0
repo: https://github.com/adobe/spectrum-design-data
tags: [tokens, mcp-server, json-schema, design-data, ai-tools]
---

# spectrum-design-data — design.md

> Adobe's "design data" monorepo: the source of truth for Spectrum design tokens, component API JSON Schemas, and tooling around them. Distinct from a component library — this repo ships *data*, not React/Web Components. It is the only design system in this catalog that publishes a Model Context Protocol (MCP) server (`@adobe/spectrum-design-data-mcp`), giving AI assistants structured access to tokens and schemas. Now graduated to Spectrum 2 on `main`; legacy S1 data lives on the `s1-legacy` branch (`README.md:1`).

## 1. Architecture

- pnpm + moon monorepo, ESM, Node 20.17.0, pnpm 10.17.1 (`package.json:44`, `package.json:47`).
- Workspace globs: `packages/*`, `docs/*`, `tools/*` (`pnpm-workspace.yaml:1`).
- Three top-level package roots:
  - `packages/` — published data: `tokens/`, `component-schemas/`, `design-data-spec/`, `design-system-registry/`.
  - `tools/` — 16 internal tools (diff, csv, manifest, MCP servers, transformers); see `tools/` directory listing.
  - `sdk/` — a Rust workspace (`sdk/Cargo.toml`, `sdk/core/`, `sdk/cli/`) with `rust-toolchain.toml` — multi-platform SDK for consuming the JSON token data.
- Task orchestration via moon (`moon.yml` files per package), changesets for releases, husky + commitlint for conventional commits (`README.md:7-13`).
- Root package is private aggregator named `@adobe/spectrum-dna` (`package.json:2`); the publishable token package is `@adobe/spectrum-tokens` v14.5.0 (`packages/tokens/package.json:2-3`).
- Output formats are JSON token files plus Style Dictionary–generated artifacts under `packages/tokens/dist/json/variables.json` referenced via the package's `tokens` field (`packages/tokens/package.json:7`); `style-dictionary` ^3.9.2 listed as devDependency (`packages/tokens/package.json:35`).

## 2. Token system

- **Source of truth**: per-category JSON files in `packages/tokens/src/` — `color-aliases.json`, `color-component.json`, `color-palette.json`, `icons.json`, `layout-component.json`, `layout.json`, `semantic-color-palette.json`, `typography.json` (8 files).
- **Format**: proprietary Adobe JSON schema, *not* DTCG. Each token has a `$schema` URL pointing at `https://opensource.adobe.com/spectrum-design-data/schemas/token-types/<type>.json`, plus a `uuid` and either a flat `value` or a `sets` map for theme variants (`packages/tokens/src/color-aliases.json:1-23`, `packages/tokens/src/layout.json:1-7`).
- **Schema registry**: `packages/tokens/schemas/token-file.json` plus per-type schemas in `packages/tokens/schemas/token-types/` — 19 type files including `color.json`, `dimension.json`, `font-family.json`, `font-size.json`, `font-weight.json`, `drop-shadow.json`, `gradient-stop.json`, `opacity.json`, `typography.json`, `alias.json`, `color-set.json`, `scale-set.json`, `system-set.json`. Schemas are validated with `ajv` (`packages/tokens/package.json:31-32`).
- **Layers**:
  - Primitives — `color-palette.json` (raw color ramps like `accent-color-900`).
  - Semantic — `semantic-color-palette.json`, `color-aliases.json` (e.g. `accent-background-color-default` aliases to `{accent-color-900}` in light, `{accent-color-800}` in dark).
  - Component — `color-component.json`, `layout-component.json` (e.g. `picker-border-width`).
- **Theme variants**: each color alias declares `sets: { dark, light, wireframe }` with a separate uuid and value per theme (`packages/tokens/src/color-aliases.json:4-22`).
- **Platforms emitted**: web JSON via Style Dictionary (`packages/tokens/package.json:7`) is the only platform target visible in shallow checkout; the Rust `sdk/` is positioned as a multi-platform consumer (`SPECTRUM_MULTIPLATFORM_SDK_STRATEGY.md` exists at repo root).
- **Sample real token names** (file → token):
  - `packages/tokens/src/color-aliases.json` → `accent-background-color-default` (alias, theme-aware).
  - `packages/tokens/src/color-aliases.json` → `accent-background-color-down` → `{accent-color-700}` dark / `{accent-color-1000}` light.
  - `packages/tokens/src/layout.json` → `accessory-gap-2x-large` = `9px`.
  - `packages/tokens/src/layout.json` → `accessory-gap-affixed-medium` = `4px`.
  - `packages/tokens/src/layout.json` → `accessory-gap-extra-small` = `4px`.
  - Token referenced in MCP README example: `border-width-100` = `1px`, with `picker-border-width` aliasing it (`tools/spectrum-design-data-mcp/README.md:160-167`).

## 3. Component inventory

This repo ships **no UI components**. It ships *component API contracts* as JSON Schemas, not React/Web/Lit implementations.

- **Primitives / unstyled**: n/a — not a component library.
- **Form controls / Layout / Feedback / Data display**: described as JSON Schemas in `packages/component-schemas/` (`packages/component-schemas/index.js`, `packages/component-schemas/schemas/`). The MCP server exposes `list-components`, `get-component-schema`, and `validate-component-props` tools over these (`tools/spectrum-design-data-mcp/README.md:60-66`). README example references components such as `action-button`, `radio-button`, `floating-action-button`, `picker` (`tools/spectrum-design-data-mcp/README.md:148-194`).
- **Patterns / templates**: a `templates/` directory exists at repo root for new-package scaffolding, not user-facing patterns.
- **Authoring tool**: `tools/component-options-editor/` — Figma plugin for authoring/editing the component option schemas with JSON validation (`README.md:34`).

Approximate count: not enumerable from a shallow read; see `packages/component-schemas/schemas/` for the canonical list.

## 4. Theming model

There is no runtime ThemeProvider — themes are *data*, not React context. A consumer:

- Reads theme-aware tokens by selecting a `sets` key per token (`light`, `dark`, `wireframe`) directly from the JSON, e.g. `accent-background-color-default.sets.dark.value` (`packages/tokens/src/color-aliases.json:5-10`).
- Or consumes the Style Dictionary–emitted `dist/json/variables.json` artifact declared in the `tokens` field of `packages/tokens/package.json:7`.
- Or, programmatically, imports the helpers `getAllTokens()`, `getTokensByFile()`, `getFileTokens()`, `isDeprecated()` from `packages/tokens/index.js:48-71` which glob `src/**/*.json` and merge.

Downstream component libraries (e.g. `@adobe/react-spectrum`) are responsible for binding these JSON sets to CSS custom properties or runtime style. Not stated in source for this repo.

## 5. Accessibility posture

Not stated as a WCAG target in any file read. The repo's role is data, so a11y is the responsibility of consuming component libraries. Tokens do encode a `wireframe` theme set alongside `light`/`dark` (`packages/tokens/src/color-aliases.json:14-19`), useful for low-fidelity / contrast-checking flows. No `aria-`, focus-ring, or reduced-motion policy surfaces in `README.md` or `CLAUDE.md`.

## 6. Distinctive patterns

- **MCP server (the standout in this catalog)** — `@adobe/spectrum-design-data-mcp` v1.1.7 (`tools/spectrum-design-data-mcp/package.json:2-3`). Source lives at `tools/spectrum-design-data-mcp/src/` with entrypoint `src/index.js`, CLI bin at `src/cli.js`, tools split between `src/tools/tokens.js` and `src/tools/schemas.js`, and a data-access layer in `src/data/` (`tools/spectrum-design-data-mcp/README.md:248-260`). Built on `@modelcontextprotocol/sdk` ^1.27.1 over stdio transport (`tools/spectrum-design-data-mcp/src/index.js:17-22`, `:103-105`). Exposes 8 tools to AI clients:
  - Token tools: `query-tokens`, `query-tokens-by-value` (resolves aliases), `get-token-details`, `get-component-tokens`.
  - Schema tools: `list-components`, `get-component-schema`, `validate-component-props`, `search-components-by-feature` (`tools/spectrum-design-data-mcp/README.md:55-67`).
  Pulls data from sibling workspace packages `@adobe/spectrum-tokens` and `@adobe/spectrum-component-api-schemas` (`tools/spectrum-design-data-mcp/package.json:53-54`). A second MCP server, `tools/s2-docs-mcp/`, ships Spectrum 2 component documentation to AI clients (`README.md:43`).
- **Data, not components** — repo deliberately separates the design *contract* (tokens + JSON schemas) from any framework. Only DS in this catalog with this split.
- **Rust multi-platform SDK** — `sdk/` is a Cargo workspace (`sdk/Cargo.toml`, `sdk/core/`, `sdk/cli/`) intended to consume the JSON tokens across platforms; strategy doc at `SPECTRUM_MULTIPLATFORM_SDK_STRATEGY.md`.
- **Heavy diff/release tooling** — `tools/diff-generator`, `tools/optimized-diff`, `tools/component-diff-generator`, `tools/release-analyzer`, `tools/token-changeset-generator`, `tools/spectrum-diff-core` indicate that breaking-change detection on token data is a first-class concern (`README.md:35-41`).
- **NPM provenance** — both `@adobe/spectrum-tokens` and `@adobe/spectrum-design-data-mcp` publish with `provenance: true` (`packages/tokens/package.json:21-23`, `tools/spectrum-design-data-mcp/package.json:47-51`).

## 7. Consumption

Two main consumption paths.

**As token data (humans/build pipelines):**

```bash
pnpm add @adobe/spectrum-tokens
```

```js
// Per packages/tokens/index.js:48-71
import { getAllTokens, getTokensByFile } from "@adobe/spectrum-tokens";
const tokens = await getAllTokens();
```

Or read the prebuilt `dist/json/variables.json` advertised in the `tokens` field of `packages/tokens/package.json:7`.

**As MCP server (AI assistants):**

Recommended npx config (`tools/spectrum-design-data-mcp/README.md:77-86`):

```json
{
  "mcpServers": {
    "spectrum-design-data": {
      "command": "npx",
      "args": ["-y", "@adobe/spectrum-design-data-mcp"]
    }
  }
}
```

Requires Node ≥20.12 (`tools/spectrum-design-data-mcp/package.json:32`). The server runs over stdio and registers `ListToolsRequestSchema` / `CallToolRequestSchema` handlers from `@modelcontextprotocol/sdk` (`tools/spectrum-design-data-mcp/src/index.js:53-94`).

No framework lock-in — JSON tokens and JSON schemas are framework-agnostic. The MCP server has no client-side dependency.

## 8. Provenance

Files read for this extract:

- `/home/user/DS/tools/design-md/PROMPT.md` (the spec).
- `/home/user/DS/spectrum-design-data/README.md`.
- `/home/user/DS/spectrum-design-data/CLAUDE.md` (surfaced as system reminder).
- `/home/user/DS/spectrum-design-data/package.json`.
- `/home/user/DS/spectrum-design-data/pnpm-workspace.yaml`.
- `/home/user/DS/spectrum-design-data/packages/tokens/package.json`.
- `/home/user/DS/spectrum-design-data/packages/tokens/index.js`.
- `/home/user/DS/spectrum-design-data/packages/tokens/src/color-aliases.json` (head).
- `/home/user/DS/spectrum-design-data/packages/tokens/src/layout.json` (head).
- `/home/user/DS/spectrum-design-data/tools/spectrum-design-data-mcp/README.md`.
- `/home/user/DS/spectrum-design-data/tools/spectrum-design-data-mcp/package.json`.
- `/home/user/DS/spectrum-design-data/tools/spectrum-design-data-mcp/src/index.js`.
- Directory listings of `/home/user/DS/spectrum-design-data/`, `packages/`, `packages/tokens/`, `packages/tokens/src/`, `packages/tokens/schemas/`, `packages/tokens/schemas/token-types/`, `packages/component-schemas/`, `tools/`, `tools/spectrum-design-data-mcp/`, `tools/spectrum-design-data-mcp/src/`, `sdk/`, `sdk/core/`.
