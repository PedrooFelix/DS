---
name: primer-primitives
vendor: GitHub, Inc.
stack: TypeScript + JSON5 (Style Dictionary 5)
license: MIT
repo: https://github.com/primer/primitives
tags: [tokens, style-dictionary, dtcg-ish, color, typography, spacing]
---

# primer-primitives — design.md

> `@primer/primitives` is the token-only foundation of Primer, GitHub's design system. It contains no React components — only color, typography, spacing, motion, shadow and border primitives expressed as JSON5 in DTCG-shaped form, compiled by a custom Style Dictionary 5 pipeline into CSS variables, JS/TS, Figma JSON, PostCSS fallbacks, Stylelint config and an LLM-guidelines markdown emit. Distinctive features: a multi-axis theme matrix (light/dark × dimmed × high-contrast × tritanopia / protanopia-deuteranopia colorblind variants), per-token theme overrides via `$extensions['org.primer.overrides']`, and an `org.primer.llm` extension that ships machine-readable usage rules.

## 1. Architecture

- **Single package, not a monorepo**: `package.json` declares `"name": "@primer/primitives"` with `"version": "11.7.1"` (`/home/user/DS/primer-primitives/package.json:2-3`). No `workspaces`, no `lerna.json`/`pnpm-workspace.yaml`/`nx.json`.
- **Tooling**: `tsx` runs all build scripts directly from TS sources; `tsc` only compiles type definitions; `vitest` for unit + integration tests; `playwright` for e2e; `changesets` for releases (`/home/user/DS/primer-primitives/package.json:27-50,52-83`).
- **Top-level layout** (only design-relevant dirs):
  - `src/tokens/` — token JSON5 source of truth, split into `base/`, `functional/`, `component/`, `fallback/`, `removed/` (`/home/user/DS/primer-primitives/src/tokens/`).
  - `src/primerStyleDictionary.ts` — the configured Style Dictionary singleton with all custom formats, transformers and preprocessors registered (`/home/user/DS/primer-primitives/src/primerStyleDictionary.ts:52`).
  - `src/formats/`, `src/transformers/`, `src/preprocessors/`, `src/filters/`, `src/platforms/` — pipeline building blocks.
  - `scripts/buildTokens.ts`, `buildFallbacks.ts`, `buildFigma.ts`, `buildLlm.ts` — the four build entry points orchestrated by `npm run build` (`/home/user/DS/primer-primitives/package.json:28`).
  - `scripts/themes.config.ts` — the theme matrix (`/home/user/DS/primer-primitives/scripts/themes.config.ts:3`).
- **Output formats** (under `dist/` per `npm run build`): per-theme CSS files (`dist/css/functional/themes/<theme>.css`), base CSS (`dist/css/base/...`, `dist/css/functional/...`), an aggregated `dist/css/primitives.css` (`/home/user/DS/primer-primitives/scripts/buildTokens.ts:386`), Figma JSON, PostCSS fallback JSON, Stylelint JSON, doc JSON, TypeScript types and an LLM markdown guide. The npm tarball ships `dist` plus raw `src/tokens` and the spec/guide markdown (`/home/user/DS/primer-primitives/package.json:6-11`).

## 2. Token system

This is the load-bearing surface of the library; everything else is derived from it.

### 2.1 Source of truth

- **Location**: `src/tokens/` (`/home/user/DS/primer-primitives/src/tokens/`).
- **Format**: JSON5 (`.json5`), shaped to match the W3C DTCG draft (`$value`, `$type`, `$description`, `$extensions`) with Primer-specific extension namespaces. Example token (`/home/user/DS/primer-primitives/src/tokens/base/color/light/light.json5:6-15`):

  ```json5
  base: { color: { black: {
    $value: { colorSpace: 'hsl', components: [213.3, 12.7, 13.9], hex: '#1f2328' },
    $type: 'color',
    $extensions: { 'org.primer.figma': { collection: 'base/color/light' } },
  } } }
  ```

- **Tier structure** (three layers):
  1. **Base / primitive** — raw scales: `src/tokens/base/color/light/light.json5`, `src/tokens/base/size/size.json5`, `src/tokens/base/typography/`, `src/tokens/base/motion/` (`/home/user/DS/primer-primitives/src/tokens/base/`).
  2. **Functional / semantic** — references base tokens and assigns role names (`fgColor.default`, `bgColor.muted`, etc.). See `src/tokens/functional/color/fgColor.json5:2-9` where `fgColor.default.$value = '{base.color.neutral.13}'`.
  3. **Component** — token bundles per component, e.g. `src/tokens/component/button.json5`, `card.json5`, `counter.json5`, `focus.json5`, `codeMirror.json5`, `dashboard.json5`, `diffBlob.json5`, `avatar.json5`, `avatarStack.json5`, `contribution.json5` (`/home/user/DS/primer-primitives/src/tokens/component/`). These are token-only — no component code.
  - Plus `src/tokens/fallback/` (PostCSS fallback inputs) and `src/tokens/removed/` (deprecation manifests copied verbatim into `dist/`, see `/home/user/DS/primer-primitives/scripts/buildTokens.ts:358`).

### 2.2 Theme matrix

Defined in `/home/user/DS/primer-primitives/scripts/themes.config.ts:3`. Each entry has `filename`, `theme`, `exportToFigma`, `source`, `include`. Themes observed in the README import list (`/home/user/DS/primer-primitives/README.md:43-52`):

- `light`, `light-tritanopia`, `light-high-contrast`, `light-colorblind` (= protanopia/deuteranopia)
- `dark`, `dark-dimmed`, `dark-tritanopia`, `dark-high-contrast`, `dark-colorblind`
- Plus colorblind-high-contrast variants visible in `themes.config.ts:39,57` (`light-tritanopia-high-contrast`, `light-protanopia-deuteranopia-high-contrast`) — built but not exported to Figma (`exportToFigma: false`).

Theme variation is implemented via two complementary mechanisms:

1. **Per-theme include of a different base color file** (e.g. `src/tokens/base/color/light/light.high-contrast.json5` is included only for high-contrast light themes — `themes.config.ts:48-50`).
2. **Per-token overrides** under `$extensions['org.primer.overrides']` keyed by theme name. From `/home/user/DS/primer-primitives/src/tokens/functional/color/fgColor.json5:15-22`:

   ```json5
   'org.primer.overrides': {
     dark: '{base.color.neutral.12}',
     'dark-high-contrast': '{base.color.neutral.13}',
     'dark-dimmed': '{base.color.neutral.11}',
   }
   ```

   These are flattened by the `themeOverrides` preprocessor registered on the SD instance (`/home/user/DS/primer-primitives/src/primerStyleDictionary.ts:42,173`).

### 2.3 Style Dictionary pipeline

The pipeline is a custom-configured Style Dictionary 5 instance (`style-dictionary: ^5.0.0`, `package.json:76`). It is built up imperatively in `src/primerStyleDictionary.ts` and then re-extended per build pass in `scripts/buildTokens.ts`.

**Stage 1 — Configured singleton** (`/home/user/DS/primer-primitives/src/primerStyleDictionary.ts:52-176`):

- Registers **10 custom formats**: `css/advanced`, `css/customMedia`, `javascript/esm`, `javascript/commonJs`, `typescript/export-definition`, `json/nested-prefixed`, `json/one-dimensional`, `json/postCss-fallback`, `json/figma`, `json/llm-guidelines` (`primerStyleDictionary.ts:63-111`). Implementations live in `src/formats/`.
- Registers ~22 custom transformers including `colorAlphaToCss`, `color/rgbAlpha`, `color/rgbaFloat`, `color/hex`, `cubicBezierToCss`, `dimensionToRem`, `dimensionToRemPxArray`, `dimensionToPixelUnitless`, `durationToCss`, `figmaAttributes`, `jsonDeprecated`, `name/pathToCamelCase|PascalCase|DotNotation|KebabCase|SlashNotation|Figma`, `shadowToCss`, `borderToCss`, `typographyToCss`, `transitionToCss`, `fontWeightToNumber`, `fontFamilyToCss`, `fontFamilyToFigma`, `gradientToCss` (`primerStyleDictionary.ts:117-171`, sources in `src/transformers/`).
- Registers two **preprocessors**: `themeOverrides` (resolves `org.primer.overrides`) and `inheritGroupProperties` (`primerStyleDictionary.ts:173-175`).

**Stage 2 — Per-build extend** (`scripts/buildTokens.ts`). `buildDesignTokens` makes ~6 build passes, each calling `PrimerStyleDictionary.extend(...)` then `buildAllPlatforms()`:

1. **Internal CSS for code output** — one pass per theme producing `dist/internalCss/<theme>.css` with both the primary and fallback theme included (`buildTokens.ts:64-85`, fallback resolution via `scripts/utilities/getFallbackTheme.ts`).
2. **Public colors / shadows / borders** — one pass per theme writing `dist/css/functional/themes/<theme>.css` plus `docs/`, `styleLint/` (`buildTokens.ts:90-137`). Dimension tokens are filtered out of theme outputs via an inline filter using `isDimension`/`isSource` from `src/filters/`.
3. **Size tokens** — iterates `src/tokens/functional/size/*` (e.g. `border.json5`, `breakpoints.json5`, `size.json5`, `viewport.json5`); the `border` build is special-cased to also pull `src/tokens/component/focus.json5` so focus-ring widths can resolve (`buildTokens.ts:142-216`). Base size scales (`size.json5`, `z-index.json5`) are emitted unprefixed (`buildTokens.ts:218-235`).
4. **Typography** — functional + base passes, with `outputReferences: true` on functional CSS so `var(--...)` references survive into output (`buildTokens.ts:241-263`).
5. **Motion** — same shape as typography (`buildTokens.ts:271-302`).
6. **Deprecated tokens** — emits a flat `dist/deprecated/<name>.json` map for migration consumers (`buildTokens.ts:306-353`).

**Stage 3 — Aggregation**: globs all built CSS under `dist/css/{base,functional}/**` (excluding `viewport.css` and per-theme files) and writes a single `dist/css/primitives.css` with `@import` statements plus a spec header sourced from `buildLlm.ts` (`buildTokens.ts:369-396`).

**Default platforms** (per the `getStyleDictionaryConfig` factory, `buildTokens.ts:31-57`): `css`, `docJson`, `styleLint`, `fallbacks`. Platform implementations live in `src/platforms/` (`css.ts`, `docJson.ts`, `styleLint.ts`, `fallbacks.ts`, `figma.ts`, `javascript.ts`, `typescript.ts`, `llmGuidelines.ts`, `typeDefinitions.ts`, `deprecatedJson.ts`, `json.ts`) (`/home/user/DS/primer-primitives/src/platforms/`).

**Separate build entry points** (`package.json:28-33`): `build:tokens` (above), `build:fallbacks` (`scripts/buildFallbacks.ts`), `build:figma` (`scripts/buildFigma.ts`), `build:types` (tsc + a copy step), `build:llm` (`scripts/buildLlm.ts`).

**Token validation**: `npm run lint:tokens` runs `scripts/validateTokenJson.ts` (using `zod` per `package.json:81`); schemas live in `src/schemas/`. There is also `scripts/colorContrast.ts` driven by `scripts/colorContrast.config.ts` for WCAG-contrast checks (`package.json:35`).

### 2.4 Sample token names (real, from source)

- `base.color.black` → `--base-color-black` (CSS) — `src/tokens/base/color/light/light.json5:6-15`.
- `base.color.neutral.0` → emitted under `dist/css/base/...` — referenced from `light.json5`.
- `fgColor.default` → `--fgColor-default` with utility class `.color-fg-default` (codeSyntax declared in `$extensions['org.primer.figma'].codeSyntax.web`) — `src/tokens/functional/color/fgColor.json5:11-13`.
- `fgColor.muted` → `--fgColor-muted` / `.color-fg-muted` — `src/tokens/functional/color/fgColor.json5:30-37`.
- Component-token files referenced by name only (not enumerated): `button`, `card`, `counter`, `focus`, `avatar`, `avatarStack`, `codeMirror`, `contribution`, `dashboard`, `diffBlob` — all under `src/tokens/component/`.

## 3. Component inventory

**Not applicable in the React/Vue sense — this package ships zero runtime components.** The only "component-shaped" surface is the per-component token bundles in `src/tokens/component/`, which downstream packages (`@primer/react`, `@primer/css`, `@primer/view_components`) consume.

Categorizing the component-level token files (`/home/user/DS/primer-primitives/src/tokens/component/`):

- **Form / interactive controls (token sets)**: `button.json5`, `counter.json5`, `focus.json5`.
- **Content surfaces**: `card.json5`, `avatar.json5`, `avatarStack.json5`, `codeMirror.json5`, `diffBlob.json5`.
- **Data viz / dashboard**: `dashboard.json5`, `contribution.json5`, plus `src/tokens/functional/color/data-vis.json5`.

Approximate count: ~10 component token files in `src/tokens/component/`, plus functional buckets (`bgColor`, `borderColor`, `control`, `display`, `fgColor`, `selection`, `syntax`, `data-vis`) in `src/tokens/functional/color/` (`/home/user/DS/primer-primitives/src/tokens/functional/color/`).

## 4. Theming model

Consumers import one CSS file per active theme; activation is by the cascade or by `data-color-mode`/scoped selectors generated by the `css/advanced` format. Per the README (`/home/user/DS/primer-primitives/README.md:30-53`):

```css
@import '@primer/primitives/dist/css/functional/themes/light.css';
@import '@primer/primitives/dist/css/functional/themes/dark.css';
/* …plus high-contrast / colorblind / tritanopia / dimmed variants */
```

A consuming app typically toggles `data-color-mode="light|dark"` and `data-light-theme=…` / `data-dark-theme=…` attributes (the `css/advanced` format scopes variables under those selectors — see `/home/user/DS/primer-primitives/src/formats/cssAdvanced.ts`). The package itself ships no `ThemeProvider`. Per-token theme variation is authored inline in functional JSON5 via `$extensions['org.primer.overrides']` keyed by theme name (`/home/user/DS/primer-primitives/src/tokens/functional/color/fgColor.json5:15-22`), then resolved at build time by the `themeOverrides` preprocessor (`/home/user/DS/primer-primitives/src/primerStyleDictionary.ts:173`).

## 5. Accessibility posture

- **Contrast checking is part of CI**: a dedicated workflow badge `A11y contrast check` is wired to `.github/workflows/a11y-contrast.yml` (`/home/user/DS/primer-primitives/README.md:3`), driven by `scripts/colorContrast.ts` + `scripts/colorContrast.config.ts` (`/home/user/DS/primer-primitives/package.json:35`).
- **High-contrast and colorblind themes ship as first-class outputs**: tritanopia, protanopia/deuteranopia and `*-high-contrast` cross-variants are explicit themes in `scripts/themes.config.ts:48,57` and in the README import list (`README.md:44-52`).
- **No WCAG version is stated** in the README excerpt read; tooling enforces contrast pairs via the config but the pass/fail level is not surfaced in the source paths inspected. (Not stated in source within the files read.)
- **Linting**: `eslint-plugin-jsx-a11y` is a devDependency (`package.json:71`), used on docs and scripts rather than on shipped components (there are none).

## 6. Distinctive patterns

- **Token-only library**: ships JSON5 + emitted artifacts, no runtime component code. Downstream Primer packages consume the CSS variables.
- **DTCG-ish with Primer extensions**: tokens use `$value`/`$type`/`$extensions` shape but rely on three custom extension namespaces — `org.primer.figma` (collection/mode/scopes/codeSyntax), `org.primer.overrides` (per-theme value swap), and `org.primer.llm` (machine-readable `usage`/`rules` for LLM guidance, e.g. `/home/user/DS/primer-primitives/src/tokens/functional/color/fgColor.json5:24-27`).
- **Heavily customized Style Dictionary 5**: ~10 custom formats and ~22 transformers registered on a single SD instance (`/home/user/DS/primer-primitives/src/primerStyleDictionary.ts:63-171`), then re-extended per theme/category in `scripts/buildTokens.ts`.
- **LLM guidelines as a build artifact**: `npm run build:llm` (`scripts/buildLlm.ts`) consumes `org.primer.llm` extensions across the token set and emits a markdown guide (registered format `json/llm-guidelines`, `primerStyleDictionary.ts:108-110`); the same script produces a `CSS_SPEC_HEADER` injected into aggregated CSS (`scripts/buildTokens.ts:14,386`).
- **Multi-axis theme matrix** (light/dark × dimmed × high-contrast × tritanopia × protanopia-deuteranopia) materialized as separate CSS files plus a Figma export gated by `exportToFigma` per theme (`scripts/themes.config.ts:5,21,38,55`).
- **Deprecated and removed tokens are first-class**: `dist/deprecated/<group>.json` migration maps are emitted (`scripts/buildTokens.ts:306-353`) and the entire `src/tokens/removed/` directory is copied into the package for tooling to read (`scripts/buildTokens.ts:358`).

## 7. Consumption

- **Install** (`/home/user/DS/primer-primitives/README.md:14-16`):

  ```sh
  npm install --save @primer/primitives
  ```

- **Use** — import the CSS files you need from `dist/`:

  ```css
  @import '@primer/primitives/dist/css/functional/themes/light.css';
  @import '@primer/primitives/dist/css/functional/themes/dark.css';
  @import '@primer/primitives/dist/css/base/size/size.css';
  @import '@primer/primitives/dist/css/base/typography/typography.css';
  @import '@primer/primitives/dist/css/base/motion/motion.css';
  ```

  (verbatim from `/home/user/DS/primer-primitives/README.md:30-53`).

- **What ships in the tarball**: `dist/`, `src/tokens/`, `DESIGN_TOKENS_SPEC.md`, `DESIGN_TOKENS_GUIDE.md` (`/home/user/DS/primer-primitives/package.json:6-11`). Consumers can therefore read the raw token JSON5 (e.g. for their own SD pipeline) instead of being forced to consume CSS.
- **Peer-deps / framework lock-in**: none — the package is framework-agnostic. `@primer/react` and other downstream packages depend on it, not the other way around (per the connection diagram noted in `README.md:7-8`).
- **Motion caveat**: motion CSS imports are required for Primer React components with animations (`README.md:55`).

## 8. Provenance

Files read for this extract:

- `/home/user/DS/tools/design-md/PROMPT.md`
- `/home/user/DS/primer-primitives/` (directory listing)
- `/home/user/DS/primer-primitives/package.json`
- `/home/user/DS/primer-primitives/README.md` (lines 1–100)
- `/home/user/DS/primer-primitives/src/` (directory listing)
- `/home/user/DS/primer-primitives/scripts/` (directory listing)
- `/home/user/DS/primer-primitives/scripts/buildTokens.ts`
- `/home/user/DS/primer-primitives/scripts/themes.config.ts` (head)
- `/home/user/DS/primer-primitives/src/primerStyleDictionary.ts`
- `/home/user/DS/primer-primitives/src/tokens/` (directory listing — `base/`, `functional/`, `component/`, `fallback/`, `removed/`)
- `/home/user/DS/primer-primitives/src/tokens/base/color/light/` (directory listing)
- `/home/user/DS/primer-primitives/src/tokens/base/color/light/light.json5` (head)
- `/home/user/DS/primer-primitives/src/tokens/functional/color/` (directory listing)
- `/home/user/DS/primer-primitives/src/tokens/functional/color/fgColor.json5` (head)
- `/home/user/DS/primer-primitives/src/tokens/component/` (directory listing)
- `/home/user/DS/primer-primitives/src/formats/` (directory listing)
- `/home/user/DS/primer-primitives/src/platforms/` (directory listing)
