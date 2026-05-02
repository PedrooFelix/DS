---
name: polaris-tokens
vendor: Shopify
stack: TypeScript + Theo (Style Dictionary precursor) + Gulp; Ruby gem wrapper
license: MIT
repo: https://github.com/Shopify/polaris-tokens
tags: [tokens, multi-platform, theo, color-system, css-vars, sass, ios, android, figma, sketch]
---

# polaris-tokens — design.md

> Polaris Tokens is Shopify's standalone, multi-platform tokens-as-package for the Polaris design system. It is the canonical example of "tokens as a published artifact": a single repo whose only job is to compile design decisions (color, spacing, type, motion) into JS, JSON, CSS, SCSS, Android XML, iOS JSON, Figma JSON, Sketch palettes, Adobe Swatch, and macOS `.clr`. Tokens are authored once (YAML themes + a TypeScript variant config) and fanned out via Theo. The repo is now legacy/deprecated (`README.md:2,183`) — superseded by tokens living inside `@shopify/polaris`/`@shopify/polaris-tokens` v5+ — but it remains the cleanest reference for the pattern. License MIT (`package.json:33`).

## 1. Architecture

- **Single package, dual-publish.** One `package.json` at the root publishes `@shopify/polaris-tokens` to npm (`package.json:2`); a `polaris_tokens.gemspec` + `lib/polaris_tokens/` publishes the same artifacts as a Ruby gem to RubyGems (`README.md:25,42`). No monorepo, no workspaces.
- **Top-level layout** (`Bash ls`):
  - `tokens/themes/*.yml` — token *source of truth* (currently only `base.yml`).
  - `src/` — TypeScript: `color-factory.ts`, `configs/base.ts` (the variant matrix), `types.ts`, `utils.ts`, `index.ts`.
  - `formats/` — Theo format plug-ins: `android.xml.js`, `ios.json.js`, `figma.json.js`, `polaris.custom-properties.css.hbs`, `tokens.js` (`formats/tokens.js:1`).
  - `lib/polaris_tokens/` — Ruby gem entry (`polaris_tokens.rb`, `version.rb`, `rails/`).
  - `dist/` — generated multi-format output (47 files, see §2).
- **Build pipeline.** `npm run build` → `tsc -p tsconfig.build.json` then `gulp` (`package.json:13`). The Gulp pipeline registers Theo transforms and formats and emits the `dist-modern/` tree (`gulpfile.js:20-54`). Two tasks: `themes` (raw color hex per theme) and `palettes` (every theme × every platform format) (`gulpfile.js:56-101`).
- **Emit fan-out.** `colorSystemFormats` enumerates the cross-product: `web/js→json`, `android→android.xml`, `ios→ios.json`, `raw→figma.json`, `web→polaris.custom-properties.css` (`gulpfile.js:48-54`). Two color schemes (`light.yml`, `dark.yml`) are crossed with these five formats (`gulpfile.js:43-46`).

## 2. Token system

This is the reference section for "tokens-as-package."

### 2.1 Source of truth

- **Theme seed values** — `tokens/themes/base.yml`. Just **10 root colors** that anchor the entire palette: `surface`, `onSurface`, `interactive`, `secondary`, `primary`, `critical`, `warning`, `highlight`, `success`, `decorative` (`tokens/themes/base.yml:1-21`). Each is a single hex (e.g. `primary: '#008060'`).
- **Variant matrix** — `src/configs/base.ts`. A `Config` (`Record<string, Variant[]>`) that derives every named token by **HSLuv lightness adjustment** off the seed. Each variant declares `light` and `dark` lightness targets plus a `figmaName` mapping (`src/configs/base.ts:4-119`). Example:
  ```ts
  { name: 'background',          light: { lightness: 97 },  dark: { lightness: 3.3 }, … }
  { name: 'surfaceNeutralSubdued', light: { lightness: 97 }, dark: { lightness: 30 },  … }
  ```
- **Variant type** — `src/types.ts:10-19` defines `Variant { name, description?, light, dark, meta? }` with `meta.figmaName` / `meta.figmaDescription`. `HslaSetting` allows hue/saturation/lightness/alpha each as a number **or a `Lambda` (`number => number`)** (`src/types.ts:1-8`), enabling runtime hue rotations and saturation curves (used by `surface`, `interactive`, etc., via `hueRotationFn` / `saturationAdjustmentFn` imported in `src/configs/base.ts:1`).

### 2.2 Format

Proprietary YAML + TypeScript fed through **[Theo](https://github.com/salesforce-ux/theo)** (Salesforce's Style Dictionary predecessor). Not DTCG. The `colorFactory` programmatically converts the 10 hex seeds + variant matrix into a fully resolved palette per scheme via HSLuv (`hsluv` dep, `package.json:71`); see `src/color-factory.ts` and the `tokenify(scheme)` adapter that re-emits the result as Theo-compatible YAML (`formats/tokens.js:6-35`).

### 2.3 Layers

There is **no DTCG-style three-tier hierarchy**. The implicit layering is:

1. **Seed** (`tokens/themes/base.yml`) — 10 brand colors.
2. **Semantic variants** (`src/configs/base.ts`) — categorized into groups visible in the keys of the exported `Config` (the file's `surface: [...]` is the first group; other groups follow the same shape). Names like `background`, `backgroundHovered`, `surfaceNeutralSubdued`, `surfaceDisabled` describe **role**, not hue.
3. **Non-color token domains** — the `dist/` listing reveals dedicated streams for `colors`, `color-filters`, `duration`, `spacing`, `typography` (`Bash ls dist/`), each emitted as `.json`, `.scss`, `.map.scss`, `.custom-properties.css`, `.common.js`, `.raw.json`. There are no separately checked-in `tokens/spacing.yml` etc. in this shallow snapshot — those streams come from elsewhere in the build, see "shallow caveat" below.

### 2.4 Platforms emitted

Every published format, with the file that produces it:

| Platform                  | Output ext                       | Producer                                                                |
| ------------------------- | -------------------------------- | ----------------------------------------------------------------------- |
| Web — CSS custom props    | `*.custom-properties.css`        | `formats/polaris.custom-properties.css.hbs` (`--p-{kebabcase name}`)    |
| Web — SCSS variables/maps | `*.scss`, `*.map.scss`           | Theo built-ins (`gulpfile.js:48`)                                       |
| Web — JS CommonJS / ESM   | `*.common.js`, `index.esm.js`    | Theo `web/js` transform + `color/rgb` (`gulpfile.js:29`)                |
| JSON                      | `*.json`, `*.raw.json`           | Theo `json` format                                                      |
| TypeScript types          | `index.d.ts`                     | `tsc` (`package.json:13`)                                               |
| Android                   | `colors.android.xml`             | `formats/android.xml.js` (maps `color→<color>`, `size→<dimen>`, …)      |
| iOS                       | `colors.ios.json`                | `formats/ios.json.js` (RGBA composites + 8-digit hex)                   |
| Figma                     | `figma.json`                     | `formats/figma.json.js` (RGB + `figmaName` from variant `meta`)         |
| Sketch                    | `Polaris.sketchpalette`          | Theo built-in (visible in `dist/`)                                      |
| Adobe Swatch Exchange     | `Polaris.ase`, `colors.ase.json` | Theo built-in                                                           |
| macOS color list          | `Polaris.clr`                    | Theo built-in                                                           |
| Color filters             | `color-filters.*`                | Custom: CSS `filter:` strings to recolor SVGs in `<img>` (`README.md:122-174`) |

### 2.5 Theme variants

Two color schemes — **light** and **dark** — generated from the same `base.yml` by passing the scheme to `colorFactory(theme, scheme, configArg)` (`formats/tokens.js:23`). Theo formats `light.yml` / `dark.yml` are registered in `gulpfile.js:40-41`. There is **one** brand theme (`base.yml`); high-contrast is not expressed here.

### 2.6 Sample real token names (from real files)

- `--p-surface` — CSS custom prop, `dist/colors.custom-properties.css` (template `formats/polaris.custom-properties.css.hbs:6` → `--p-{{kebabcase prop.name}}`).
- `--p-background-hovered` — derived from variant `backgroundHovered` (`src/configs/base.ts:17`), light lightness 95.5 / dark 3.3.
- `--p-surface-neutral-subdued` — variant `surfaceNeutralSubdued` (`src/configs/base.ts:92-99`), `figmaName: 'Surface Neutral/Subdued'`.
- `--p-surface-disabled` — variant `surfaceDisabled` (`src/configs/base.ts:111-118`).
- `$color-blue-text` — Sass var, `dist/colors.scss` (usage `README.md:80`).
- `color-blue-lighter` — JSON key, `dist/colors.json` (usage `README.md:60`, value `"rgb(235, 245, 250)"`).
- `colorBlueLighter` — JS export from `dist/index.common.js` (usage `README.md:53`).
- `loose` — spacing map key, `dist/spacing.spacing-map.scss` (usage `README.md:94`).

Naming conventions (from `README.md:49-101`): JS = `lowerCamelCase`, JSON/Sass/CSS-vars = `kebab-case`. CSS custom properties carry the `--p-` prefix (`formats/polaris.custom-properties.css.hbs:6`); Theo-internal step prefixes with `polaris-` then strips it (`gulpfile.js:10-18`).

## 3. Component inventory

**Not applicable — this repo ships no components.** It is a tokens-only package. Its public TS surface is three exports (`src/index.ts:1-5`):

- `colorFactory` — resolves a theme + scheme + variant config into a palette.
- `mergeConfigs` — composes/overrides variant configs.
- `Config` (type) — the variant-matrix shape.

Components consuming these tokens live in the separate `@shopify/polaris` repo.

## 4. Theming model

There is **no `<ThemeProvider>` here** (no React). Consumers theme by:

1. **Importing the platform-appropriate dist file** — e.g. SCSS variables, the Sass map, or CSS custom properties — and overriding/`@import`ing the desired theme:
   ```scss
   @import '~@shopify/polaris-tokens/dist/colors.custom-properties';
   a { color: var(--color-blue-text); }
   ```
   (`README.md:103-109`).
2. **Map lookups** — `map-get($polaris-index-map, 'color-blue-text')` against the all-tokens map (`README.md:84-87`).
3. **Programmatic theme generation** — feed a custom `Config` (or merged config via `mergeConfigs`) into `colorFactory` to produce a brand-shifted palette at build time (`src/index.ts:1-3`, `formats/tokens.js:23`).
4. **Rails asset pipeline** — Ruby gem mounts JSON tokens through `Rails.application.assets_manifest` (`README.md:115-120`, `lib/polaris_tokens/rails/`).

There is no runtime `data-theme=` switch in the source; light/dark are emitted as **separate dist files** (`gulpfile.js:43-46`), and the consumer wires them up.

## 5. Accessibility posture

Not stated as a formal WCAG conformance target in `README.md`. A11y posture must be inferred from token *design intent*:

- **Light/dark parity is built in** — every variant in `src/configs/base.ts` declares paired `light`/`dark` lightness, ensuring contrast surfaces ship for both schemes.
- **Lightness-driven (HSLuv) generation** — using `hsluv` (`package.json:71`) gives perceptually uniform lightness, a contrast-friendly choice over naïve HSL.
- **Disabled and subdued states are first-class tokens** — e.g. `surfaceDisabled`, `surfaceNeutralDisabled`, `surfaceNeutralSubdued` (`src/configs/base.ts:82-118`) — preventing ad-hoc opacity hacks that hurt contrast.

No ARIA/focus-ring/reduced-motion content here — those concerns belong to the components repo.

## 6. Distinctive patterns

- **Tokens-as-package, polyglot fan-out.** A single source (10 YAML colors + a TS variant matrix) emits 12+ platform formats — the canonical reference for this approach. See the format/transform cross-product in `gulpfile.js:43-54`.
- **Programmatic palette synthesis via HSLuv.** Rather than hand-authoring every shade, `colorFactory` derives the full palette from 10 seed colors using lightness/hue/saturation lambdas in `src/configs/base.ts` and `src/types.ts:1-8`. Re-themable by overriding seeds.
- **Dual-language publishing.** Same artifacts published as **npm** (`@shopify/polaris-tokens`, `package.json:2`) **and RubyGems** (`polaris_tokens`, `README.md:25`) with a Rails asset-pipeline integration in `lib/polaris_tokens/rails/`.
- **CSS-filter color metadata.** A genuinely unusual feature: each color token ships a precomputed CSS `filter:` string (`color-filters.*` in `dist/`) that recolors monochromatic SVGs rendered as `<img>`, a workaround for the no-CSS-styling-of-`<img>` constraint (`README.md:122-174`).
- **Figma round-tripping baked into tokens.** Variant `meta.figmaName` (`src/configs/base.ts:11-14`) is preserved through the Figma format emitter (`formats/figma.json.js:6-15`), keeping design-tool node names synced to engineering tokens.

## 7. Consumption

Install (`README.md:23-45`):

```sh
npm install @shopify/polaris-tokens --save
# or
yarn add @shopify/polaris-tokens
# or, Ruby:
bundle add polaris_tokens
```

Use (JS, `README.md:51-69`):

```js
import {colorBlueLighter} from '@shopify/polaris-tokens';
// or
const tokens = require('@shopify/polaris-tokens/dist/index.json');
tokens['color-blue-lighter']; // "rgb(235, 245, 250)"
```

Use (Sass with CSS custom properties, `README.md:103-109`):

```scss
@import '~@shopify/polaris-tokens/dist/colors.custom-properties';
a { color: var(--color-blue-text); }
```

Peer-deps: none declared in `dependencies` for consumers; runtime deps are `hsluv` + `tslib` (`package.json:70-73`). Framework-agnostic — there is no React/Vue lock-in. The Ruby gem ships JSON token files into the Rails asset manifest (`README.md:113-120`).

> **Status note:** `README.md:1,183` mark this repo as *legacy* and *no longer accepting contributions*. New consumers should track the successor `@shopify/polaris-tokens` package living inside the main `Shopify/polaris` monorepo.

## 8. Provenance

Files read for this extract (all paths under `/home/user/DS/polaris-tokens/`):

- `/home/user/DS/polaris-tokens/README.md`
- `/home/user/DS/polaris-tokens/package.json`
- `/home/user/DS/polaris-tokens/gulpfile.js`
- `/home/user/DS/polaris-tokens/tokens/themes/base.yml`
- `/home/user/DS/polaris-tokens/src/index.ts`
- `/home/user/DS/polaris-tokens/src/types.ts`
- `/home/user/DS/polaris-tokens/src/configs/base.ts` (head, lines 1-120)
- `/home/user/DS/polaris-tokens/formats/tokens.js`
- `/home/user/DS/polaris-tokens/formats/android.xml.js` (head)
- `/home/user/DS/polaris-tokens/formats/ios.json.js` (head)
- `/home/user/DS/polaris-tokens/formats/figma.json.js` (head)
- `/home/user/DS/polaris-tokens/formats/polaris.custom-properties.css.hbs`
- Directory listings: repo root, `tokens/themes/`, `src/configs/`, `lib/polaris_tokens/`, `dist/`, `formats/`.

**Shallow-clone caveat.** The clone has `dist/` artifacts referencing `spacing.*`, `typography.*`, `duration.*`, and `color-filters.*` token domains, but only the color domain has a checked-in source (`tokens/themes/base.yml` + `src/configs/base.ts`). Sources for the other domains were not present in this shallow snapshot; their producer modules likely live elsewhere in the project history or were build-time inputs not included in the clone.
