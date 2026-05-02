---
name: canvas-kit
vendor: Workday
stack: TS+React (Emotion)
license: Apache-2.0
repo: https://github.com/Workday/canvas-kit
tags: [react, enterprise, compound-components]
---

# canvas-kit — design.md

> Workday Canvas Kit is the React implementation of the Workday Canvas Design System, maintained by
> Workday under Apache-2.0 (`/home/user/DS/canvas-kit/package.json:4`, `LICENSE`). It is a Lerna-managed
> monorepo of ~13 packages spanning components, styling utilities, codemods, and an MCP server. Its
> distinctive contribution to the DS landscape is a deeply-documented Compound Components pattern
> (with shared models and behavior hooks) that has influenced how other React-based design systems
> structure flexible component APIs. Tokens come from a sibling Workday package (`@workday/canvas-tokens-web`)
> and are layered as base → brand → system → component CSS variables.

## 1. Architecture

- Monorepo managed by **Lerna** with `npmClient: yarn`, single version line shared across all packages
  (`/home/user/DS/canvas-kit/lerna.json:1`). Current line: `15.0.1`.
- Packages live under `modules/**` (`lerna.json:3`). The 13 modules are:
  `codemod`, `css`, `docs`, `labs-css`, `labs-react`, `mcp`, `popup-stack`, `preview-css`,
  `preview-react`, `react`, `react-fonts`, `styling`, `styling-transform`
  (`/home/user/DS/canvas-kit/modules/`).
- `react/` is the primary component package; `preview-react/` and `labs-react/` are graduation
  stages for new components; `css/` and `preview-css/` provide framework-agnostic CSS; `mcp/`
  exposes a Model Context Protocol server for IDE assistants
  (`/home/user/DS/canvas-kit/modules/mcp/README.md:1`).
- Build tooling visible in root config: `babel.config.js`, `vite.config.ts`, `vitest.config.ts`,
  `cypress.config.ts`, `eslint.config.js`, `styling.config.ts`. Storybook 8.4.7 is used for docs/dev
  (`/home/user/DS/canvas-kit/package.json:18-21`).
- Output formats per package: ESM (`tsconfig.es6.json`) and CJS (`tsconfig.cjs.json`) — visible e.g.
  in `/home/user/DS/canvas-kit/modules/react/tsconfig.es6.json` and `tsconfig.cjs.json`.
- Peer support is documented in the README: React `>=16.8 < 17`, TypeScript `>=5.0` optional, Emotion
  `^11.7.0` (`/home/user/DS/canvas-kit/README.md:27-31`).

## 2. Token system

- **Source of truth lives outside this repo**: tokens are consumed from the sibling package
  `@workday/canvas-tokens-web`, imported by both the styling layer and the React provider
  (`/home/user/DS/canvas-kit/modules/react/common/lib/CanvasProvider.tsx:5`,
  `/home/user/DS/canvas-kit/README.md:62-66`).
- Inside this repo, `modules/react/tokens/lib/` holds **legacy/typed token shapes** still re-exported
  for backward compatibility: `colors.types.ts`, `depth.ts`, `radius.ts`, `space.ts`, `type/`,
  `types.ts` (`/home/user/DS/canvas-kit/modules/react/tokens/lib/`).
- **Format**: CSS custom properties, layered into four tiers loaded as separate stylesheets in the
  consuming app:
  - `@workday/canvas-tokens-web/css/base/_variables.css` (primitive palette/scale)
  - `.../brand/_variables.css` (brand-themable layer)
  - `.../system/_variables.css` (semantic system tokens)
  - `.../component/_variables.css` (component-level tokens)
  (`/home/user/DS/canvas-kit/README.md:62-66`).
- **Platforms emitted**: web only from this repo (CSS variables consumed by Emotion via the
  `@workday/canvas-kit-styling` `cssVar()` helper — `README.md:67`). The upstream
  `canvas-tokens-web` package is the web emitter; iOS/Android/Figma channels are not present in this
  repo (not stated in source).
- **Theme variants**: theming is primarily *brand* override on the `brand` layer; light/dark or
  high-contrast variants are not declared in this repo (not stated in source).
- **Sample real token names** (in-repo legacy types — actual values):
  - Spacing scale: `zero` `0`, `xxxs` `0.25rem`, `xxs` `0.5rem`, `xs` `0.75rem`, `s` `1rem`,
    `m` `1.5rem`, `l` `2rem`, `xl` `2.5rem`, `xxl` `4rem`, `xxxl` `5rem`
    (`/home/user/DS/canvas-kit/modules/react/tokens/lib/space.ts:9-20`).
  - System token namespaces accessed in code: `system.fontFamily.default`, `system.type.body.sm`
    (`/home/user/DS/canvas-kit/README.md:69, 78`).
  - Brand-key remapping: legacy palette keys `primary/error/success/alert/neutral` are mapped to
    new brand tokens `primary/critical/positive/caution/neutral`
    (`/home/user/DS/canvas-kit/modules/react/common/lib/CanvasProvider.tsx:52-58`).
  - Numerical brand scale: legacy `lightest→25`, `lighter→50`, `light→200`, `main→600`, `dark→700`,
    `darkest→800` (`CanvasProvider.tsx:34-41`).

## 3. Component inventory

Categorized from the directory listing of `/home/user/DS/canvas-kit/modules/react/`. The `react/`
package alone exposes ~40 component folders (entry: `modules/react/index.ts`).

- **Primitives / unstyled**: `common`, `layout`, `text` — base building blocks and typography.
- **Form controls**: `button`, `checkbox`, `color-picker`, `combobox`, `form-field`, `radio`,
  `segmented-control`, `select`, `switch`, `text-area`, `text-input`.
- **Layout & navigation**: `action-bar`, `breadcrumbs`, `pagination`, `side-panel`, `tabs`.
- **Feedback & overlays**: `banner`, `dialog`, `disclosure`, `expandable`, `information-highlight`,
  `loading-dots`, `modal`, `popup`, `skeleton`, `status-indicator`, `toast`, `tooltip`.
- **Data display**: `avatar`, `badge`, `card`, `collection`, `icon`, `menu`, `pill`, `table`.
- **Patterns / templates**: not a separate bucket here — pattern-level composition is achieved via
  the Compound Components model rather than templated layouts.

Additional packages:

- `modules/preview-react/` — staging area for components nearing GA.
- `modules/labs-react/` — experimental components (`/home/user/DS/canvas-kit/modules/labs-react/README.md`).
- `modules/css/` and `modules/preview-css/` — framework-agnostic styles.
- `modules/styling/lib/` — runtime helpers like `cs.ts`, `calc.ts`, `colorSpace.tsx`, `px2rem.ts`
  (`/home/user/DS/canvas-kit/modules/styling/lib/`).

## 4. Theming model

Two layered mechanisms, both visible in `CanvasProvider.tsx`:

1. **Global theming via CSS variables** (recommended). Consumers import the four
   `@workday/canvas-tokens-web/css/**/_variables.css` stylesheets at the app root and override
   custom properties as needed (`/home/user/DS/canvas-kit/README.md:62-66`).
2. **Scoped theming via `<CanvasProvider>`**. The `theme` prop accepts a
   `PartialEmotionCanvasTheme` and wraps Emotion's `ThemeProvider` plus a styling cache provider:
   `import {CacheProvider, Theme, ThemeProvider} from '@emotion/react';`
   (`/home/user/DS/canvas-kit/modules/react/common/lib/CanvasProvider.tsx:1`).

The provider explicitly notes a preference for global CSS-variable theming and treats `theme` as an
escape hatch: *"While we support theme overrides, we advise to use global theming via CSS
Variables."* (`CanvasProvider.tsx:14`). Legacy palette keys are auto-mapped to the new brand-token
naming (`CanvasProvider.tsx:34-58`) so v14→v15 consumers keep working.

## 5. Accessibility posture

- A11y is encoded primarily *in the components* via the Compound Components pattern — subcomponents
  align to ARIA roles. The compound-components guide explicitly walks through `Tabs` mapping to
  `tablist`/`tab`/`tabpanel` and `IconButton` using `IconButton.Text` as the visually-hidden
  accessible name (`/home/user/DS/canvas-kit/modules/docs/mdx/COMPOUND_COMPONENTS.mdx:84-89`).
- A formal WCAG conformance level is not declared in the in-repo docs (not stated in source).
- Cypress is the e2e harness with `cypress-axe` typing pulled in as a dev dep, indicating
  accessibility checks run in browser tests (`/home/user/DS/canvas-kit/package.json:31`).
- Reduced-motion / focus-ring policies: not stated in source.

## 6. Distinctive patterns

1. **Compound Components as a first-class architectural pattern.** Canvas Kit ships an entire
   guide (`modules/docs/mdx/COMPOUND_COMPONENTS.mdx`) plus a creation tutorial
   (`modules/docs/mdx/CREATING_COMPOUND_COMPONENTS.mdx`). The guide formalizes four roles: a
   **container component** that owns context, **subcomponents** that map 1:1 to ARIA roles, an
   optional shared **model** exposed through React context, and optional **behavior hooks**
   (`COMPOUND_COMPONENTS.mdx:7-15`). The canonical example contrasts the configuration API
   `<Tabs items={[…]}/>` with the compound API
   `<Tabs><Tabs.List><Tabs.Item>…</Tabs.Item></Tabs.List><Tabs.Panel>…</Tabs.Panel></Tabs>`
   (`COMPOUND_COMPONENTS.mdx:25-45`). The container exposes the model via context so subcomponents
   can subscribe (`COMPOUND_COMPONENTS.mdx:73-81`). Implementation primitives `createContainer`
   and `createSubComponent` are documented as the public API for authoring new compounds
   (`/home/user/DS/canvas-kit/modules/docs/llm/canvas-kit.mdc`).
2. **Codemod package shipped in-repo for major-version upgrades.** `@workday/canvas-kit-codemod`
   provides versioned transforms invokable as `npx @workday/canvas-kit-codemod <transform> [path]`
   (`/home/user/DS/canvas-kit/modules/codemod/README.md:1-15`).
3. **Native MCP server** (`@workday/canvas-kit-mcp`) for AI-assisted development. Cursor, Windsurf,
   VS Code, and Claude Code installs are all documented; tools include
   `get-canvas-kit-upgrade-guides` (`/home/user/DS/canvas-kit/modules/mcp/README.md:1-40`). An LLM
   rules file (`modules/docs/llm/canvas-kit.mdc`) ships as IDE/agent context.
4. **Promotion pipeline** for components: `labs-react` → `preview-react` → `react`, with parallel
   CSS packages (`labs-css`, `preview-css`, `css`) for framework-agnostic consumers.

## 7. Consumption

Install (React entry):

```sh
yarn add @workday/canvas-kit-react @workday/canvas-tokens-web
```

(`/home/user/DS/canvas-kit/README.md:38`)

Bootstrapping in `index.js` — load the four token CSS layers, inject Roboto, then mount the app:

```jsx
import {createRoot} from 'react-dom/client';
import {injectGlobal} from '@emotion/css';
import {fonts} from '@workday/canvas-kit-react-fonts';
import {system} from '@workday/canvas-tokens-web';
import {cssVar} from '@workday/canvas-kit-styling';

import '@workday/canvas-tokens-web/css/base/_variables.css';
import '@workday/canvas-tokens-web/css/brand/_variables.css';
import '@workday/canvas-tokens-web/css/component/_variables.css';
import '@workday/canvas-tokens-web/css/system/_variables.css';
```

(`/home/user/DS/canvas-kit/README.md:55-66`)

Peer-deps and framework lock-in:

- React `>=16.8 <17` (note: still on 16/17 line per README), Emotion `^11.7.0`, TypeScript `>=5.0`
  optional (`/home/user/DS/canvas-kit/README.md:27-31`). Note: dev deps reference
  `@types/react ^18.3.0` (`package.json:36`), so 18 is supported in practice despite the README
  upper bound.
- Framework lock: React-only for `@workday/canvas-kit-react`. Use `@workday/canvas-kit-css`
  (and `preview-css`/`labs-css`) for non-React consumers.
- Styling lock: Emotion 11 + the in-house `@workday/canvas-kit-styling` runtime.

## 8. Provenance

Files read for this extract:

- `/home/user/DS/tools/design-md/PROMPT.md`
- `/home/user/DS/canvas-kit/package.json`
- `/home/user/DS/canvas-kit/lerna.json`
- `/home/user/DS/canvas-kit/README.md`
- `/home/user/DS/canvas-kit/modules/` (directory listing)
- `/home/user/DS/canvas-kit/modules/react/` (directory listing)
- `/home/user/DS/canvas-kit/modules/react/tokens/lib/space.ts`
- `/home/user/DS/canvas-kit/modules/react/common/lib/CanvasProvider.tsx`
- `/home/user/DS/canvas-kit/modules/docs/mdx/COMPOUND_COMPONENTS.mdx`
- `/home/user/DS/canvas-kit/modules/docs/llm/canvas-kit.mdc` (referenced via grep)
- `/home/user/DS/canvas-kit/modules/mcp/README.md`
- `/home/user/DS/canvas-kit/modules/codemod/README.md`
- `/home/user/DS/canvas-kit/modules/docs/mdx/` (directory listing — confirms
  `CREATING_COMPOUND_COMPONENTS.mdx`, `API_PATTERN_GUIDELINES.mdx`, `CODEMODS.mdx`, version upgrade
  guides 4.0–15.0)
- `/home/user/DS/canvas-kit/modules/styling/lib/` (directory listing)
