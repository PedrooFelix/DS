---
name: primer-css
vendor: GitHub
stack: SCSS
license: MIT
repo: https://github.com/primer/css
tags: [css, scss, ktlo]
---

# primer-css — design.md

> The CSS implementation of GitHub's Primer Design System, distributed as `@primer/css` (v22.1.1). It is a pure SCSS library — no JS components — providing object/utility classes, layout primitives, and color-mode themes consumed via Sass `@import`. The project is in **KTLO (keep-the-lights-on) maintenance mode**: per the README, GitHub steers consumers toward `primer/react` or `primer/view_components` for new patterns, with `@primer/css` retained for utility-class needs and existing markup. Tokens are not authored here — they are pulled in from the upstream `@primer/primitives` package as functional CSS-variable themes.

## 1. Architecture

- **Not a monorepo.** Single npm package `@primer/css` (`package.json:2`), authored by GitHub Inc. (`package.json:6`). A separate `docs/` workspace exists with its own `package.json` for the Storybook docs site (`package.json:43-44`).
- **Top-level layout** (`src/`): `base/`, `box/`, `buttons/`, `forms/`, `layout/`, `navigation/`, `pagination/`, `tooltips/`, `table-object/`, `utilities/`, plus marketing-only and product-only entries (`marketing/`, `product/`), foundational `support/` (variables + mixins), `primitives/`, and `color-modes/themes/`. The single root entry is `src/index.scss`.
- **Build pipeline.** Scripts under `script/` (`script/build-css.js`, `script/dist.js`) plus PostCSS (`postcss.config.cjs`) compile SCSS to a distributable `dist/primer.css` and a `dist/primer.js` (`package.json:11-14`). `@csstools/postcss-sass`, `postcss-import`, `autoprefixer`, `postcss-calc`, `postcss-simple-vars` are the active PostCSS plugins (`package.json:48-69`).
- **Consumption formats.** `style: dist/primer.css`, `sass: index.scss` (`package.json:11-13`) — consumers can either drop the compiled CSS in directly or import the SCSS source through their own Sass pipeline.
- **Targeted browsers.** `last 10 Chrome`, `last 4 Firefox`, `last 3 Safari` (excluding Safari 12), `last 4 Edge` (excluding ≤18), Firefox ESR (`package.json:90-98`).
- **Linting & quality.** Stylelint with `@primer/stylelint-config` (`package.json:34-36, 53`), ESLint for the JS scripts (`package.json:38`), Jest for tests against the built CSS (`package.json:41`, `__tests__/`).

Cited paths:
- `/home/user/DS/primer-css/package.json`
- `/home/user/DS/primer-css/src/index.scss`
- `/home/user/DS/primer-css/postcss.config.cjs`
- `/home/user/DS/primer-css/script/`

## 2. Token system

- **Source of truth: external.** Primer CSS does not author its own design tokens. It depends on `@primer/primitives` (`package.json:51`, `peerDependencies: 10.x || 11.x` at `package.json:78-80`). Each theme file in `src/color-modes/themes/` is a one-line re-export, e.g. `src/color-modes/themes/light.scss:1` is literally:
  ```scss
  @import '@primer/primitives/dist/css/functional/themes/light';
  ```
- **Format.** CSS custom properties (CSS variables) emitted by Style-Dictionary-style "functional" themes from `@primer/primitives`. Primer CSS itself does not run Style Dictionary — it consumes the precompiled CSS-var bundles.
- **Local Sass variables (non-token, structural only).** `src/support/variables/` holds layout, spacing, and typography Sass variables that drive the utility-class generators. Example: `$spacer: 8px` with the scale `$spacer-1 = 4px` … `$spacer-6 = 40px` (`src/support/variables/layout.scss:30-39`). These are build-time SCSS values used to *generate* class names like `.m-3`, *not* runtime tokens.
- **Theme variants emitted (from `@primer/primitives`, re-exported):** light, light_colorblind, light_high_contrast, light_tritanopia, dark, dark_dimmed, dark_high_contrast, dark_colorblind, dark_tritanopia (9 themes total — see `src/color-modes/index.scss:3-11` and the file list in `src/color-modes/themes/`).
- **Layers.** Primer CSS exposes only the *functional* (semantic) layer of `@primer/primitives`. Primitive scales, the semantic layer, and component-level token mapping all live upstream in `@primer/primitives`; this repo is the consuming SCSS skin.
- **Sample real names** (from `src/support/variables/layout.scss`, `src/support/mixins/`, and the re-exported primitives bundle):
  - `$spacer-3 = 16px` — `src/support/variables/layout.scss:36`
  - `$display-values: (block, flex, inline, …)` — `src/support/variables/layout.scss:4-12`
  - `$edges` map for border-radius corners — `src/support/variables/layout.scss:15-19`
  - Functional CSS-var names (e.g. `--bgColor-default`, `--fgColor-default`) come from `@primer/primitives/dist/css/functional/themes/light.css` — referenced via `src/color-modes/themes/light.scss:1`. Not stated in this repo's source — owned upstream.
- **Platforms emitted.** Web only. No iOS/Android/Figma emission lives in this repo (those would live in `@primer/primitives`).

## 3. Component inventory

Because this is a CSS-only library, "components" are object classes (BEM-ish selectors) and "primitives" are utility-class generators driven by Sass loops. Counts below are SCSS file counts under `src/`.

- **Object classes / "components":**
  - **Buttons** (`src/buttons/`, 4 files) — `.btn`, `.btn-primary`, `.btn-danger`, `.btn-outline`, `.BtnGroup`, plus `misc.scss` (`button.scss`, `button-group.scss`, `misc.scss`, `index.scss`).
  - **Forms** (`src/forms/`, 6 files) — `.form-control`, `.form-group`, `.form-select`, `.input-group`, `.radio-group` (`form-control.scss`, `form-group.scss`, `form-select.scss`, `input-group.scss`, `radio-group.scss`).
  - **Box** (`src/box/`) — `.Box`, `.Box-row`, `.Box-header`, etc.
  - **Layout & navigation:**
    - `src/layout/` — `app-frame.scss`, `container.scss`, `grid.scss`, `grid-offset.scss`, `page-layout.scss`, `stack.scss`.
    - `src/navigation/` — `filter-list.scss`, `sidenav.scss`, `subnav.scss`.
    - `src/pagination/`, `src/header/`.
  - **Feedback & overlays:**
    - `src/tooltips/`, `src/toasts/`, `src/loaders/`.
  - **Data display:**
    - `src/labels/`, `src/avatars/`, `src/branch-name/`, `src/markdown/`, `src/table-object/`.
  - **Other surfaces:** `src/autocomplete/`, `src/select-menu/`.
- **Utility classes** (the bulk of consumer value, `src/utilities/`, 11 generator files):
  `animations`, `borders`, `box-shadow`, `colors`, `details`, `flexbox`, `layout`, `margin`, `padding`, `typography`, `visibility-display`. Each file Sass-loops over breakpoint and scale maps to emit responsive variants — e.g. `.m-3`, `.mt-sm-2`, `.mb-n2` (negative margin) — see the loop in `src/utilities/margin.scss:5-40`. Utilities are imported **last** so they can override component styles (see comment at `src/core/index.scss:24`).
- **Bundle layers.** `src/core/index.scss` (the GitHub product chrome — base + box + buttons + forms + layout + nav + pagination + tooltips + utilities), `src/product/index.scss`, `src/marketing/index.scss`. `src/index.scss` includes all three plus `color-modes` and `primitives`.
- **Approximate counts:** ~22 component-style folders under `src/` (not counting `support`, `primitives`, `color-modes`, `utilities`). Entry path: `@primer/css/index.scss` for everything; subset entries `@primer/css/core/index.scss`, `@primer/css/product/index.scss`, `@primer/css/marketing/index.scss` (per README usage block).

## 4. Theming model

- **Theme switching is class-based**, driven by `@primer/primitives`. Each theme CSS file scopes its custom-property declarations under a selector like `[data-color-mode="light"][data-light-theme="light"]`, etc. Primer CSS pulls all 9 functional themes in via the one-liner imports listed in `src/color-modes/index.scss:3-11`.
- **Consumer pattern.** Set `data-color-mode` (and `data-light-theme` / `data-dark-theme`) on `<html>` or a wrapper element; the upstream functional theme's CSS variables resolve and cascade through Primer's components/utilities, which read them as `var(--…)`.
- **No JS ThemeProvider** — this is a CSS-only package. There is no runtime API surface.
- **Sass-level theming.** Local SCSS variables in `src/support/variables/` (layout, typography, misc) are `!default` and can in principle be overridden before importing — e.g. `$spacer: 8px !default` (`src/support/variables/layout.scss:30`) — although the project's KTLO posture and `@primer/primitives` ownership of color tokens make Sass-var overrides a niche customization path.
- **Mixins exposed.** `src/support/mixins/color-modes.scss`, `layout.scss`, `misc.scss`, `typography.scss` — used internally by component files.

## 5. Accessibility posture

- **Not stated in source.** No top-level WCAG conformance statement, ARIA pattern document, focus-ring policy, or reduced-motion guidance was found in `README.md`, `CONTRIBUTING.md`, `DEVELOP.md`, or anywhere reachable in `src/`. (`grep` for `wcag|WCAG|aria-|accessibility` across those files returned no hits.)
- **Implicit a11y signals in tokens.** Themes include high-contrast and color-blindness variants — `dark_high_contrast`, `light_high_contrast`, `dark_colorblind`, `light_colorblind`, `dark_tritanopia`, `light_tritanopia` (`src/color-modes/themes/`). These come from `@primer/primitives` and indicate a posture, but no documented WCAG target lives here.
- **Authoritative a11y guidance lives upstream** in Primer's design site and the React/View-Components packages; this repo, in KTLO mode, defers to those sources.

## 6. Distinctive patterns

- **KTLO maintenance mode (explicit).** README banner: *"This project is in KTLO mode! Use existing utility classes from this project where needed. For more complete patterns that include styling and markup, please use [primer/react](https://github.com/primer/react) or… [primer/view_components](https://github.com/primer/view_components)."* (`README.md:10`). New patterns ship in the JS/Rails packages, not here.
- **Token outsourcing.** Unlike most CSS-first systems, Primer CSS authors no tokens — it re-exports `@primer/primitives` functional themes through one-line imports (`src/color-modes/themes/light.scss:1`). Decoupling the token producer from the SCSS skin lets `primer/react` and `primer/view_components` share the exact same theme bundle.
- **Shipped deprecation registry + codemods.** `deprecations.js` plus `dist/deprecations.json` enumerate deprecated selectors, Sass variables, and mixins with replacement targets, and `migrations/v16.md`, `migrations/v18.md` document upgrade paths. `script/stylelint-add-disables.js` / `stylelint-remove-disables.js` are scripted lint-disable management for selector deprecations (`package.json:36-37`).
- **Utility-first generation via Sass loops.** Responsive utility classes (`.m-3`, `.mt-sm-n2`, `.d-md-flex`, …) are not hand-written; they're macro-generated by iterating over `$responsive-variants` × `$spacer-map-rem-extended` (see `src/utilities/margin.scss:5-40`). Utilities are imported last so they win cascade conflicts (`src/core/index.scss:24-25`).

## 7. Consumption

Install:

```sh
npm install --save @primer/css
```

(`README.md:18-20`)

Import all of Primer in a Sass entry:

```scss
@import "@primer/css/index.scss";
```

Or import bundle layers individually:

```scss
@import "@primer/css/core/index.scss";
@import "@primer/css/product/index.scss";
@import "@primer/css/marketing/index.scss";
```

(`README.md:24-35`)

Or include the prebuilt CSS directly via `@primer/css/dist/primer.css` (set as the package's `style` field at `package.json:11`).

- **Peer dependency:** `@primer/primitives` `10.x || 11.x` (`package.json:78-80`) — required at runtime for the CSS-variable theme to resolve.
- **Framework lock-in:** none — pure CSS/SCSS, framework-agnostic. Apply classes from any rendering tech.
- **Engines:** Node ≥16 for build/dev (`package.json:7-9`).
- **License:** MIT (`package.json:10`, `LICENSE`).

## 8. Provenance

Files read for this extract (all paths absolute):

- `/home/user/DS/primer-css/README.md`
- `/home/user/DS/primer-css/package.json`
- `/home/user/DS/primer-css/src/index.scss`
- `/home/user/DS/primer-css/src/core/index.scss`
- `/home/user/DS/primer-css/src/color-modes/index.scss`
- `/home/user/DS/primer-css/src/color-modes/themes/light.scss`
- `/home/user/DS/primer-css/src/support/variables/layout.scss`
- `/home/user/DS/primer-css/src/utilities/margin.scss`
- `/home/user/DS/primer-css/deprecations.js`
- Directory listings of `/home/user/DS/primer-css/`, `src/`, `src/utilities/`, `src/core/`, `src/support/`, `src/color-modes/themes/`, `src/buttons/`, `src/forms/`, `src/layout/`, `src/navigation/`, `src/product/`, `src/marketing/`, `migrations/`.
