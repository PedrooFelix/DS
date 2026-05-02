---
name: carbon
vendor: IBM
stack: React + Web Components + SCSS
license: Apache-2.0
repo: https://github.com/carbon-design-system/carbon
tags: [enterprise, monorepo, multi-framework]
---

# carbon — design.md

> Carbon is IBM's open-source enterprise design system, built on the IBM Design Language. It is a yarn/lerna monorepo that ships React (`@carbon/react`), Web Components (`@carbon/web-components`), and a Sass styles layer (`@carbon/styles`) on top of foundational element packages (colors, type, grid, motion, themes, icons). Themes are authored in JS and compiled to SCSS/CSS-vars; the design intent is shared across frameworks via this single token source. Maintained by IBM with community-contributed Angular, Vue, and Svelte ports living outside this repo (`README.md:42-46`).

## 1. Architecture

- Yarn workspaces + Lerna (independent versioning) + Nx for task orchestration. Workspaces declared in `package.json:9-14` (`actions/*`, `config/*`, `packages/*`, `www`); release config in `lerna.json:1-13`.
- ~30 packages under `packages/` (`packages/` listing). Design-bearing packages: `react`, `web-components`, `styles`, `themes`, `colors`, `grid`, `layout`, `motion`, `type`, `icons`, `pictograms`, `elements`, `feature-flags`, plus tooling (`cli`, `upgrade`, `scss-generator`).
- Higher-level packages wrap lower-level ones; this layering is documented in `AGENTS.md:38-42`.
- Build orchestration: `lerna run build --stream --prefix` (`package.json:16`); per-package builds emit ESM/CJS/SCSS (consumed via `@use '@carbon/react'`, see `packages/react/README.md:91-97`).
- Engines: Node `>=20.x`; React `~19.2.3` resolution pinned (`package.json:7,32-37`).
- Top-level dirs that matter: `packages/` (libraries), `docs/` (handbook + ADRs in `docs/decisions/`), `e2e/`, `www/` (Storybook host), `config/` (shared lint/test/babel).

## 2. Token system

- **Source of truth**: JS modules in `packages/themes/src/` — `white.js`, `g10.js`, `g90.js`, `g100.js`, plus a legacy `v10/` set, aggregated by `packages/themes/src/index.js:9-23`. Tokens are exported as named JS bindings (e.g. `export const background = white;` in `packages/themes/src/white.js:64`) and consumed by `@carbon/scss-generator` to produce SCSS.
- **Format**: proprietary JS-as-tokens (not DTCG, not Style Dictionary). A token-format scaffold lives in `packages/themes/src/tokens/` (`Token.js`, `TokenFormat.js`, `TokenGroup.js`, `TokenSet.js`, `components.js`, `layout.js`, `type.js`).
- **Layers**:
  - Primitives — IBM Design Language colors imported from `@carbon/colors` (e.g. `blue60`, `gray10`, `gray100`), see `packages/themes/src/white.js:8-57`.
  - Semantic — `background`, `backgroundHover`, `layer01..03`, `layerAccent01..03`, `field01..03`, `borderSubtle00..02`, etc., declared per-theme in `packages/themes/src/white.js:60-139`.
  - Component-specific — `packages/themes/src/component-tokens/` with `button`, `tag`, `notification`, `status`, `content-switcher` (imported in `packages/themes/src/index.js:14-18`).
- **Platforms emitted**: web only — JS (ESM/CJS) and SCSS (via `@carbon/scss-generator`); SCSS is re-forwarded by `@carbon/styles` (`packages/styles/scss/theme/_theme.scss:9-19` `@forward '@carbon/themes/scss/theme'`). No iOS/Android/Figma token emitter in this repo.
- **Theme variants**: four shipped themes — two light (`white`, `g10`) and two dark (`g90`, `g100`) — registered in `packages/themes/src/index.js:21-26`. A `v10` legacy set is kept for migration.
- **Sample real tokens** (all from `packages/themes/src/white.js`):
  - `background` → `white` (line 64)
  - `backgroundBrand` → `blue60` (line 66)
  - `layer01` → `gray10` (line 75)
  - `layerAccent01` → `gray20` (line 103)
  - `field01` → `gray10` (line 119)
  - `borderSubtle00` → `gray20` (line 132)
  - `layerSelectedInverse` → `gray100` (line 99)
  - SCSS exposes them with the `--cds-` CSS-var prefix configured in `packages/styles/scss/theme/_theme.scss:9-12` (the `$prefix` config).

## 3. Component inventory

Per-package counts:

- `packages/react/src/components/` — **126** component directories (e.g. `Accordion`, `Button`, `DataTable`, `Modal`, `Tabs`, `Tile`, …); export surface in `packages/react/src/index.ts:12-46`.
- `packages/web-components/src/components/` — **84** component directories (e.g. `accordion`, `button`, `data-table`, …).

Categorized (representative, not exhaustive):

- **Primitives / unstyled**: `AspectRatio`, `Layer`, `Stack`, `Theme`, `ClassPrefix`, `FluidForm`, `FlexGrid`, `Grid`/`Column` (`packages/react/src/components/`).
- **Form controls**: `Button`, `Checkbox`, `CheckboxGroup`, `RadioButton`, `Select`, `Dropdown`, `ComboBox`, `MultiSelect`, `TextInput`, `TextArea`, `NumberInput`, `Search`, `Slider`, `Toggle`, `DatePicker`, `TimePicker`, `FileUploader`, `Form`, plus `Fluid*` variants (`packages/react/src/components/` listing).
- **Layout & navigation**: `Breadcrumb`, `Tabs`, `ContentSwitcher`, `SideNav` (under `UIShell`), `Header`, `Pagination`, `ProgressIndicator`, `Accordion`, `TreeView`, `Menu`, `OverflowMenu`, `Link`.
- **Feedback & overlays**: `Modal`, `ComposedModal`, `Dialog`, `Tooltip`, `Popover`, `Notification`, `InlineLoading`, `Loading`, `Toggletip`, `ContextMenu`.
- **Data display**: `DataTable` (+ `DataTableSkeleton`), `StructuredList`, `Tile`, `Tag`, `BadgeIndicator`, `Tabs`, `CodeSnippet`, `ContainedList`.
- **AI / chat surface**: `AILabel`, `AISkeleton`, `ChatButton` — distinctive recent additions for AI-product UIs.
- **Patterns / templates**: none shipped here; community pattern packages live outside this repo.

## 4. Theming model

Two compatible mechanisms:

- **Sass `@use` + theme map override**: consumers `@use '@carbon/styles/scss/theme'` and pass a theme via the SCSS module config. The default fallback is `white`, configured at `packages/styles/scss/theme/_theme.scss:14-18` (`@forward '@carbon/themes/scss/theme' with ($fallback: themes.$white !default, $theme: compat.$white !default)`).
- **Runtime CSS-variable scoping**: themes resolve to CSS custom properties prefixed `--cds-*` (prefix configured in `packages/styles/scss/theme/_theme.scss:9-12`). The React `<Theme>` component (`packages/react/src/components/Theme/`) and `<ClassPrefix>` (`packages/react/src/components/ClassPrefix/`) scope those variables for nested theming.
- The `compat/` SCSS layer (`packages/styles/scss/compat/`) exposes the same theme map to the legacy v10 token surface for migration.

## 5. Accessibility posture

- Carbon enforces accessibility via IBM's own toolchain rather than axe alone: `achecker.js:11-26` configures `accessibility-checker` with `ruleArchive: 'versioned'`, `policies: ['Custom_Ruleset']`, `failLevels: ['violation']`, and a `.avt/baseline` snapshot folder. CI runs report potential-violations and recommendations as well.
- A specific WCAG version target is **not stated in source** in the files read; conformance is implied by the IBM `Custom_Ruleset` policy run by the equal-access checker.
- ARIA patterns and reduced-motion handling are implemented per-component (e.g. dedicated `Tooltip`, `Popover`, `Toggletip` directories under `packages/react/src/components/`); component-level docs live in Storybook stories beside each component, not enumerated here.
- Repo-level testing/quality gates are described in `docs/testing.md` and the developer handbook (`docs/developer-handbook.md`, listed in `AGENTS.md:18-22`).

## 6. Distinctive patterns

- **Multi-framework from one token source**: a single JS theme set in `packages/themes/src/` feeds both `@carbon/react` and `@carbon/web-components` through `@carbon/styles` SCSS — no parallel token files per framework (`packages/themes/src/index.js`, `packages/styles/scss/theme/_theme.scss`).
- **Feature-flagged / "preview" code path**: a first-class `@carbon/feature-flags` package plus `packages/react/src/components/FeatureFlags` and three documented gates — experimental, feature-flagged, preview — described in `docs/experimental-code.md`, `docs/feature-flags.md`, `docs/preview-code.md` (referenced in `AGENTS.md:25-27`). Re-exported as `unstable_*` and `preview_*` aliases (`packages/react/src/index.ts:36-44`).
- **Codemods + upgrade tooling shipped in-repo**: `packages/upgrade` and `packages/cli` provide migration commands; `docs/migration/v11.md` (referenced in `README.md:73-76`) documents the v10→v11 path.
- **Layered package graph + ADRs**: layering is policy, recorded in `docs/decisions/` (Architecture Decision Records, `AGENTS.md:21-22`); higher packages are required to wrap lower ones.
- **IBM Telemetry instrumentation**: the `@carbon/react` package embeds opt-in IBM Telemetry on install (`packages/react/README.md:136-139`).

## 7. Consumption

- **Install** (React surface):
  ```bash
  npm install -S @carbon/react
  ```
  (`packages/react/README.md:9-12`). Requires Dart Sass on the consumer side (`packages/react/README.md:22`).
- **Peer/runtime**: React `~19.2.3` is pinned in repo resolutions (`package.json:35`); consumer React peer requirements are declared in each package's own `package.json` (not read here).
- **Framework variants**: `@carbon/react`, `@carbon/web-components`, plus community Angular/Svelte/Vue ports outside this repo (`README.md:42-46`).
- **Minimal usage** (from `packages/react/README.md:80-97`):
  ```jsx
  import { Button } from '@carbon/react';

  function MyComponent() {
    return <Button>Example usage</Button>;
  }
  ```
  ```scss
  // Bring in all the styles for Carbon
  @use '@carbon/react';

  // Or bring in the styles for just one component
  @use '@carbon/react/scss/components/button';
  ```
- **Icons**: separate entry — `import { Add } from '@carbon/react/icons'` (`packages/react/README.md:108-113`).

## 8. Provenance

Files read for this extract:

- `/home/user/DS/carbon/README.md`
- `/home/user/DS/carbon/AGENTS.md`
- `/home/user/DS/carbon/package.json`
- `/home/user/DS/carbon/lerna.json`
- `/home/user/DS/carbon/achecker.js`
- `/home/user/DS/carbon/packages/themes/src/white.js` (lines 1–139)
- `/home/user/DS/carbon/packages/themes/src/index.js` (head)
- `/home/user/DS/carbon/packages/styles/scss/theme/_theme.scss`
- `/home/user/DS/carbon/packages/react/src/index.ts` (head)
- `/home/user/DS/carbon/packages/react/README.md`
- Directory listings: `/home/user/DS/carbon/packages/`, `/home/user/DS/carbon/packages/react/src/components/`, `/home/user/DS/carbon/packages/web-components/src/components/`, `/home/user/DS/carbon/packages/styles/scss/`, `/home/user/DS/carbon/packages/themes/src/`, `/home/user/DS/carbon/packages/themes/src/tokens/`, `/home/user/DS/carbon/docs/`.
