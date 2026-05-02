---
name: fluentui
vendor: Microsoft
stack: TS + React (v8 + v9) + Web Components (FAST-based)
license: MIT (see `LICENSE`)
repo: https://github.com/microsoft/fluentui
tags: [react, web-components, microsoft-365]
---

# fluentui — design.md

> Microsoft's official design system for the web, used across Microsoft 365, Office, and Edge. The repo is unusual in shipping **three coexisting projects** in one monorepo: `@fluentui/react-components` (v9, current), `@fluentui/react` (v8, mature/maintenance), and `@fluentui/web-components` (FAST-based custom elements). v9 standardises on Griffel (zero-runtime CSS-in-JS) over CSS variables sourced from a single `@fluentui/tokens` package, which is the design-token source of truth for every v9 component and the React/web-components theme bridges. The project explicitly supports **gradual migration** between versions in the same app, including codemod packages (`react-migration-v8-v9`, `react-migration-v0-v9`).

## 1. Architecture

Three project families coexist in a single Nx + Yarn workspace; CLAUDE.md describes them as the source of truth and labels v8 as "maintenance only" and v9 + web-components as "active" (`/home/user/DS/fluentui/CLAUDE.md`).

- **Monorepo tooling**: Nx (`/home/user/DS/fluentui/nx.json`), Yarn workspaces, Beachball for versioning (`/home/user/DS/fluentui/beachball.config.js`), Lage/just-scripts task runners. Root `package.json:1` declares it `private` and engines node `^22 || ^24` (`/home/user/DS/fluentui/package.json:8-10`).
- **Top-level layout** (`ls /home/user/DS/fluentui/`):
  - `packages/react-components/` — **v9**, ~85+ component packages, each split into `library/` source and (often) `stories/`. CLAUDE.md notes "74+ packages — search by specific component name, never read the full directory."
  - `packages/react/` — **v8** umbrella package (`@fluentui/react`); maintenance-only, runtime `mergeStyles` styling, class components.
  - `packages/web-components/` — **WC v3 (beta)**, FAST-based custom elements; one package, single `src/index.ts` enumerating all elements (`/home/user/DS/fluentui/packages/web-components/src/index.ts:1-40`).
  - `packages/tokens/` — design-token source of truth, framework-agnostic (`/home/user/DS/fluentui/packages/tokens/src/`).
  - `packages/charts/` — charting (Active per CLAUDE.md table).
  - `packages/react-components/react-migration-v8-v9/`, `react-migration-v0-v9/` — codemods shipped in-repo.
  - `packages/eslint-plugin/`, `packages/react-components/eslint-plugin-react-components/` — lint rules enforcing v9 patterns.
  - `tools/` — workspace generators (`yarn nx g @fluentui/workspace-plugin:react-component`, see root `package.json` `create-component`).
- **Build**: per-package `tsconfig.lib.json` emits ESM + CJS + `dist/` typings; root `tsconfig.base.json`, `tsconfig.base.v8.json`, `tsconfig.base.wc.json` provide separate compiler baselines for the three project families (`ls /home/user/DS/fluentui/`). Web Components uses Rollup (`packages/web-components/rollup.config.js`) and a custom-elements-manifest (`custom-elements-manifest.config.js`).
- **CI**: Azure Pipelines split per surface — `azure-pipelines.release.yml`, `azure-pipelines.release-vnext.yml`, `azure-pipelines.release.web-components.yml` (root listing).

### v8 vs v9 vs WC at a glance

| Surface          | Package(s)                                          | Status      | Styling                                | Used by         |
|------------------|-----------------------------------------------------|-------------|----------------------------------------|------------------|
| v9               | `@fluentui/react-components` (suite) + sub-packages | Active      | Griffel `makeStyles` + `tokens` CSS-vars | Microsoft 365   |
| v8               | `@fluentui/react`                                   | Maintenance | `mergeStyles`/`mergeStyleSets` runtime | Office          |
| Web Components   | `@fluentui/web-components` (3.x beta)               | Active      | FAST element styles + `tokens` CSS-vars | Edge            |

(Source: `/home/user/DS/fluentui/README.md:13-25` table; `/home/user/DS/fluentui/CLAUDE.md` "Package Layout" table.)

## 2. Token system

- **Source of truth**: `/home/user/DS/fluentui/packages/tokens/src/` — a TypeScript package, *not* DTCG/Style Dictionary JSON. Tokens are authored as TS objects and exported in two forms:
  - `tokens` map of CSS-var references (`'var(--colorNeutralForeground1)'`) for use inside Griffel `makeStyles` (`/home/user/DS/fluentui/packages/tokens/src/tokens.ts:3-5`).
  - Theme objects (`Theme` type) that materialise the same names with concrete values, consumed by `FluentProvider` to emit the CSS custom properties.
- **Format**: proprietary TypeScript token modules. CSS custom properties are the runtime carrier; there is no Style Dictionary pipeline visible at the root.
- **Layers**:
  - **Global / primitive**: `packages/tokens/src/global/` — `colors.ts`, `colorPalette.ts`, `brandColors.ts`, `borderRadius.ts`, `curves.ts` (motion easings), `durations.ts`, `fonts.ts`, `spacings.ts`, `strokeWidths.ts`, `typographyStyles.ts` (`ls .../tokens/src/global/`).
  - **Alias / semantic**: `packages/tokens/src/alias/` — per-mode palettes: `lightColor.ts`, `darkColor.ts`, `highContrastColor.ts`, plus `teamsDarkColor.ts`, `teamsFontFamilies.ts`. These map global palette entries to semantic role names like `colorNeutralForeground1`.
  - **Theme variants** (composed): `packages/tokens/src/themes/web/{lightTheme,darkTheme}.ts` and `packages/tokens/src/themes/teams/{lightTheme,darkTheme,highContrastTheme}.ts`. Each is one line — `createLightTheme(brandWeb)` — composing brand × alias palette into a `Theme` (`/home/user/DS/fluentui/packages/tokens/src/themes/web/lightTheme.ts:1-5`).
  - **Component-level tokens**: not centralised; component packages declare local CSS vars in their Griffel `makeStyles` blocks.
- **Platforms emitted**: web only (CSS custom properties via `FluentProvider`). No iOS/Android/Figma/Sketch emitter is visible in this repo.
- **Theme variants**: `webLightTheme`, `webDarkTheme`, `teamsLightTheme`, `teamsDarkTheme`, `teamsHighContrastTheme` (`packages/tokens/src/themes/{web,teams}/index.ts`). Brand themes are produced by passing a different brand ramp (`brandWeb`, `brandTeams`) into `createLightTheme`/`createDarkTheme`.

### Sample real token names

From `/home/user/DS/fluentui/packages/tokens/src/tokens.ts`:

- `colorNeutralForeground1` → `var(--colorNeutralForeground1)` (line 5)
- `colorBrandForegroundLink` → `var(--colorBrandForegroundLink)` (line 29)
- `colorNeutralBackground1Hover` → `var(--colorNeutralBackground1Hover)` (line 65)
- `colorCompoundBrandForeground1` → `var(--colorCompoundBrandForeground1)` (line 37)

From `/home/user/DS/fluentui/packages/tokens/src/global/spacings.ts`:

- `spacingHorizontalS` → `8px`, `spacingHorizontalM` → `12px`, `spacingHorizontalL` → `16px` (lines 19-30)
- `spacingVerticalXXS` → `2px`, `spacingVerticalXXXL` → `32px` (lines 33-43)

Other primitive groups: `borderRadius.ts`, `strokeWidths.ts`, `curves.ts`, `durations.ts`, `typographyStyles.ts` (motion + type ramps live alongside color).

## 3. Component inventory

### v9 — `packages/react-components/` (≈85 sub-packages; ls at `/home/user/DS/fluentui/packages/react-components/`)

- **Primitives / unstyled**: `react-aria`, `react-tabster` (focus management), `react-portal`, `react-positioning`, `react-overflow`, `react-context-selector`, `react-headless-components-preview`, `react-jsx-runtime`.
- **Form controls**: `react-button`, `react-checkbox`, `react-combobox`, `react-input`, `react-textarea`, `react-radio`, `react-select`, `react-slider`, `react-spinbutton`, `react-switch`, `react-search`, `react-rating`, `react-color-picker`, `react-swatch-picker`, `react-tag-picker`, `react-tags`, `react-field`, `react-label`.
- **Layout & navigation**: `react-accordion`, `react-breadcrumb`, `react-divider`, `react-drawer`, `react-menu`, `react-menu-grid-preview`, `react-nav`, `react-tabs`, `react-toolbar`, `react-tree`, `react-list`, `react-carousel`.
- **Feedback & overlays**: `react-dialog`, `react-popover`, `react-teaching-popover`, `react-toast`, `react-message-bar`, `react-tooltip`, `react-progress`, `react-spinner`, `react-skeleton`, `react-infolabel`.
- **Data display**: `react-avatar`, `react-badge`, `react-card`, `react-image`, `react-link`, `react-persona`, `react-table`, `react-text`, `react-tags`.
- **Compat shims** (v8→v9 bridge widgets): `react-calendar-compat`, `react-colorpicker-compat`, `react-datepicker-compat`, `react-icons-compat`, `react-portal-compat`, `react-timepicker-compat`.
- **Suite entry**: `@fluentui/react-components` re-exports the lot from `/home/user/DS/fluentui/packages/react-components/react-components/src/index.ts` (header re-exports Griffel APIs + `FluentProvider`).

### v8 — `packages/react/`

Single mature umbrella package (`@fluentui/react`). v8 also ships satellite packages: `react-cards`, `react-date-time`, `react-experiments`, `react-file-type-icons`, `react-focus`, `react-hooks`, `react-icons-mdl2`, etc. (root `packages/` listing). CLAUDE.md flags this as "Maintenance only" and forbids copying its patterns.

### Web Components — `packages/web-components/`

One package, ~40 elements enumerated in `/home/user/DS/fluentui/packages/web-components/src/index.ts:1-40` and the directory listing (`accordion`, `accordion-item`, `anchor-button`, `avatar`, `badge`, `button`, `checkbox`, `combobox`, `compound-button`, `counter-badge`, `dialog`, `divider`, `drawer`, `dropdown`, `field`, `image`, `label`, `link`, `listbox`, `menu`, `menu-button`, `menu-item`, `menu-list`, `message-bar`, `option`, `progress-bar`, `radio`, `radio-group`, `rating-display`, `select`, `slider`, `spinner`, `switch`, `tab`, `tabs`, `text`, `textarea`, `tooltip`, `tree`, …). Each element ships `Definition`, `Template`, `Styles`, and (often) a `Base` class — visible in the export shape for `Avatar`/`Accordion` (`src/index.ts:1-31`).

## 4. Theming model

- **v9**: `<FluentProvider theme={webLightTheme}>` from `@fluentui/react-components`. The provider serialises a `Theme` object into CSS custom properties on a wrapper element; component styles consume them via `tokens.colorXxx` (which are `var(--colorXxx)` strings) inside Griffel `makeStyles` (`/home/user/DS/fluentui/packages/tokens/src/tokens.ts:3-5`; CLAUDE.md "V9 Component Template"). Themes are produced by `createLightTheme(brand)` / `createDarkTheme(brand)` (`packages/tokens/src/themes/web/lightTheme.ts:1-5`).
- **Theme variants shipped**: `webLightTheme`, `webDarkTheme`, `teamsLightTheme`, `teamsDarkTheme`, `teamsHighContrastTheme` (`packages/tokens/src/themes/{web,teams}/index.ts`). `packages/azure-themes/` and `packages/fluent2-theme/` provide additional brand themes.
- **v8**: legacy theming via `loadTheme()` and `createTheme()` from `@fluentui/style-utilities` / `@fluentui/theme` packages (`packages/theme/`, `packages/style-utilities/`); runtime mergeStyles registry. CLAUDE.md flags `mergeStyles`/`mergeStyleSets` as forbidden for new work.
- **Web Components**: `packages/web-components/src/fluent-design-system.ts` (visible in directory listing) wires the same `@fluentui/tokens` CSS variables into the FAST element styles; consumers set theme by toggling the CSS custom properties on a host element.
- **Sass bridge**: `packages/react-components/react-theme-sass/` exposes the v9 token set as Sass vars for non-React/non-Griffel consumers (package listing).

## 5. Accessibility posture

- CLAUDE.md mandates: components must not access `window`/`document` directly; must use `useFluent_unstable()` to honour `targetDocument` for shadow-DOM and iframe/popout scenarios — a deliberate a11y/portal correctness rule (`/home/user/DS/fluentui/CLAUDE.md` Critical Rule #3).
- Dedicated focus-management package `packages/react-components/react-tabster/` (Tabster is Microsoft's tabindex/focus-trap engine) and `react-aria/` for ARIA primitives.
- "Accessible by default" is an explicit project tagline — Fluent UI Insights EP06 is titled "Accessible by default" (`README.md:38-40`).
- Per-package a11y testing harness: `packages/a11y-testing/` (root packages listing).
- WCAG conformance level is not stated as a top-level claim in source files I read; "high-contrast" is supported as a first-class theme variant (`teamsHighContrastTheme`, `packages/tokens/src/alias/highContrastColor.ts`).

## 6. Distinctive patterns

- **Three coexisting versions in one repo, designed to interop**: v8, v9, and Web Components ship from the same monorepo and are explicitly intended to mix in a single app for gradual migration (`README.md:9, 28`). Codemod packages `react-migration-v8-v9` and `react-migration-v0-v9` are first-class citizens in `packages/react-components/`.
- **Griffel as zero-runtime CSS-in-JS over CSS-var tokens**: v9 uniformly uses `makeStyles` from `@griffel/react`; tokens are CSS-var *strings* in TS, so authoring feels like CSS-in-JS but the runtime cost is just custom-property substitution (`CLAUDE.md` template; `packages/tokens/src/tokens.ts`). Re-exported from the suite (`packages/react-components/react-components/src/index.ts:1-15`).
- **Hook-based component pattern with `_unstable` slots**: every v9 component is a `ForwardRefComponent` driven by `useX_unstable(props, ref)` + `useXStyles_unstable(state)` + `renderX_unstable(state)` — a deliberate compound shape that allows headless re-use and slot composition (`CLAUDE.md` "V9 Component Template").
- **Per-component packages with strict layering**: `react-button` cannot depend on `react-menu`; shared logic must live in `react-utilities` / `react-shared-contexts` — enforced as a Critical Rule and via the in-repo ESLint plugin (`CLAUDE.md` Rule #4; `packages/eslint-plugin/`).
- **FAST-based Web Components share the same token package**: `@fluentui/web-components` consumes `@fluentui/tokens` (visible via `fluent-design-system.ts` in `packages/web-components/src/`), so brand/theme parity across React and WC is achieved through one token set rather than duplicated palettes.

## 7. Consumption

- **v9 (recommended for new work)**:
  ```tsx
  import { FluentProvider, webLightTheme, Button } from '@fluentui/react-components';

  export default () => (
    <FluentProvider theme={webLightTheme}>
      <Button appearance="primary">Hello</Button>
    </FluentProvider>
  );
  ```
  Install: `npm i @fluentui/react-components`. Peer-deps: React 17 or 18 (declared per-package). Framework lock-in: React.
- **v8 (legacy)**: `npm i @fluentui/react`; `import { PrimaryButton } from '@fluentui/react'`. Maintenance-only — see `README.md:18,23`.
- **Web Components**: `npm i @fluentui/web-components@beta`; register elements (`import { Button } from '@fluentui/web-components'; Button.define();`). Framework-agnostic — Edge is the named consumer (`README.md:17`).
- **Tokens directly** (Sass/non-React): `@fluentui/react-theme-sass` or consume `@fluentui/tokens` and call `createLightTheme(brand)` to emit a `Theme` you serialise yourself.
- **Mixing versions**: officially supported and is the migration story (`README.md:9, 28`); `react-portal-compat` and `react-icons-compat` exist specifically to bridge v8↔v9 inside a single tree.

## 8. Provenance

Files read for this extract:

- `/home/user/DS/fluentui/CLAUDE.md` (architecture rules, package map, v9 template, layer policy)
- `/home/user/DS/fluentui/README.md` (the v9/v8/WC comparison table, line 13-25)
- `/home/user/DS/fluentui/package.json` (workspace name, engines, scripts)
- `/home/user/DS/fluentui/packages/tokens/src/tokens.ts` (CSS-var token map, lines 1-80 sampled)
- `/home/user/DS/fluentui/packages/tokens/src/global/spacings.ts` (real spacing values)
- `/home/user/DS/fluentui/packages/tokens/src/themes/web/lightTheme.ts` (theme composition recipe)
- `/home/user/DS/fluentui/packages/web-components/src/index.ts` (WC element inventory)
- Directory listings: `/home/user/DS/fluentui/`, `/home/user/DS/fluentui/packages/`, `/home/user/DS/fluentui/packages/react-components/`, `/home/user/DS/fluentui/packages/tokens/src/{global,alias,themes,themes/web,themes/teams}/`, `/home/user/DS/fluentui/packages/web-components/src/`
- Suite entry header: `/home/user/DS/fluentui/packages/react-components/react-components/src/index.ts` (Griffel re-exports, FluentProvider re-export)
