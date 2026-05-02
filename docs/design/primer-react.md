---
name: primer-react
vendor: GitHub, Inc.
stack: TS + React (CSS Modules)
license: MIT
repo: https://github.com/primer/react
tags: [react, primer, github-ui]
---

# primer-react — design.md

> Primer React is GitHub's official React implementation of the Primer Design System — the same UI library that powers github.com itself. The repo is a small npm/turbo workspace whose flagship is `@primer/react` (~95 component folders), backed by token JSON consumed from the separate `@primer/primitives` package. Distinctive traits include a first-party MCP server (`@primer/mcp`) that exposes tokens and component metadata to AI agents, a dedicated `styled-react` interop package, and a tiered API split across `/`, `/experimental`, `/deprecated`, and `/next` subpath exports. Styling has migrated from runtime CSS-in-JS to CSS Modules with CSS custom properties.

## 1. Architecture

- npm workspaces + turbo monorepo, not lerna/nx. Configured in `package.json:4` with workspace globs `packages/rollup-plugin-import-css`, `packages/react`, `packages/mcp`, `packages/*`, `examples/*`.
- Six published packages live under `packages/`: `react`, `mcp`, `doc-gen`, `postcss-preset-primer`, `rollup-plugin-import-css`, `styled-react` (`packages/` listing). The figure of "270+ packages" in the catalog refers to the broader Primer org; this repo itself is small.
- Build pipeline is `turbo run build --filter='!./examples/*'` (`package.json:13`); the React package builds with Rollup (`packages/react/rollup.config.mjs`) emitting ESM at `dist/index.js` plus subpath bundles for `experimental`, `deprecated`, `next`, and `test-helpers` (`packages/react/package.json:8-30`).
- The React package's source surface is `packages/react/src/` containing one folder per component (98 entries) plus `hooks/`, `utils/`, `internal/`, `live-region/`, `next/`, `experimental/`, `deprecated/`, `legacy-theme/`, and a single `index.ts` barrel (`packages/react/src/index.ts:1`).
- Author/license: GitHub, Inc., MIT (`package.json:39-40`).

## 2. Token system

- The token source of truth is **not** in this repo. `@primer/react` declares `"@primer/primitives": "10.x || 11.x"` as a runtime dependency (`packages/react/package.json` dependencies block) and consumes its CSS custom properties at runtime. Token JSON, Style Dictionary configs, and Figma/iOS/Android emitters live in the sibling `primer/primitives` repository.
- A small in-repo legacy theme object remains in `packages/react/src/theme.ts:1` and `packages/react/src/legacy-theme/ts/` (`color-schemes.ts`, `colors/`, `index.ts`). It is wired to the older runtime-theme API and is being phased out in favor of CSS variables.
- Format consumed by components: **CSS custom properties** (no runtime CSS-in-JS in current components). Sample names appear directly in component CSS Modules — e.g. `packages/react/src/Button/ButtonBase.module.css:5-21`:
  - `--control-medium-size`
  - `--control-medium-paddingInline-normal`
  - `--text-body-size-medium`
  - `--base-text-weight-medium`
  - `--button-default-fgColor-rest`
  - `--button-default-borderColor-rest`
  - `--borderWidth-thin`
  - `--borderRadius-medium`
  - `--base-size-8`, `--base-size-6`
- Token layering visible in the names: `base-*` primitives → semantic groupings (`text-*`, `borderRadius-*`, `borderWidth-*`) → component-scoped (`button-default-fgColor-rest`, `control-medium-*`).
- Theme variants: light + dark, plus light/dark high-contrast and colorblind variants. The runtime selects them via a "color mode" (`day` | `night` | `light` | `dark` | `auto`) and a "scheme" string (`packages/react/src/ThemeProvider.tsx:7-14`); defaults are `defaultDayScheme = 'light'`, `defaultNightScheme = 'dark'` (`packages/react/src/ThemeProvider.tsx:8-9`).
- Legacy in-repo theme tokens (still exported): `breakpoints` `['544px','768px','1012px','1280px']`, system font stack, `lineHeights {condensedUltra:1, condensed:1.25, default:1.5}`, `fontWeights {light:300, normal:400, semibold:500, bold:600}`, `borderWidths [0,'1px']`, `radii ['0','3px','6px','100px']` (`packages/react/src/theme.ts:5-49`).
- Platforms emitted by the consumed primitives package: web (CSS, JS, JSON) and Figma; not stated in this source repo.

## 3. Component inventory

Read from `packages/react/src/index.ts:1` and folder listing of `packages/react/src/` (98 directories/files at top level, minus utility folders → ~95 components). Categorized:

- **Primitives / unstyled**: `BaseStyles`, `Box` (legacy), `Text`, `Heading`, `Hidden`, `VisuallyHidden`, `Octicon`, `Portal`, `Stack`, `Truncate`.
- **Form controls**: `Autocomplete`, `Checkbox`, `CheckboxGroup`, `FormControl`, `Radio`, `RadioGroup`, `Select`, `SelectPanel`, `TextInput`, `TextInputWithTokens`, `Textarea`, `ToggleSwitch`, `SegmentedControl`.
- **Layout & navigation**: `PageLayout`, `SplitPageLayout`, `PageHeader`, `Pagehead`, `Header`, `NavList`, `SubNav`, `TabNav`, `UnderlineNav`, `SideNav`, `Breadcrumbs`, `Pagination`, `ScrollableRegion`.
- **Feedback & overlays**: `Banner`, `Flash`, `InlineMessage`, `Dialog`, `ConfirmationDialog`, `Popover`, `Overlay`, `AnchoredOverlay`, `Tooltip`, `TooltipV2`, `Spinner`, `ProgressBar`, `Skeleton`, `SkeletonAvatar`, `SkeletonText`, `Blankslate`, `Placeholder`.
- **Data display**: `ActionList`, `ActionMenu`, `ActionBar`, `Avatar`, `AvatarStack`, `BranchName`, `Card`, `CircleBadge`, `CounterLabel`, `DataTable`, `Details`, `Label`, `LabelGroup`, `Link`, `RelativeTime`, `StateLabel`, `Timeline`, `Token`, `TopicTag`, `TreeView`, `FilteredActionList`, `KeybindingHint`.
- **Patterns / templates**: none packaged separately; composite layouts (`PageLayout`, `SplitPageLayout`, `PageHeader`) and dialog patterns (`ConfirmationDialog`, `useConfirm`) serve this role.

Approximate counts and entry paths:

- `@primer/react` (default export): all categories above, ~95 components, entry `packages/react/src/index.ts:1`.
- `@primer/react/experimental`: incubating components, entry `packages/react/src/experimental/` (subpath `./experimental` in `packages/react/package.json:13`).
- `@primer/react/deprecated`: kept for migration, entry `packages/react/src/deprecated/` (subpath `./deprecated` in `packages/react/package.json:17`).
- `@primer/react/next`: forward-looking previews (`./next` subpath, `packages/react/package.json:21`).

## 4. Theming model

- A single React `ThemeProvider` component wraps the app and selects color mode + scheme. Public API: `<ThemeProvider colorMode={'auto'|'day'|'night'|'light'|'dark'} dayScheme="light" nightScheme="dark" preventSSRMismatch />` (`packages/react/src/ThemeProvider.tsx:16-21`).
- Implementation details: `colorMode` is one of `'day' | 'night' | 'light' | 'dark' | 'auto'` (`packages/react/src/ThemeProvider.tsx:13-14`); the provider holds React context with `theme`, `colorMode`, `resolvedColorMode`, `colorScheme`, `dayScheme`, `nightScheme`, plus setters (`packages/react/src/ThemeProvider.tsx:23-38`). For SSR, an `application/json` script (`__PRIMER_DATA_${id}__`) is read on hydration to avoid CSRF/inline-script issues (`packages/react/src/ThemeProvider.tsx:40-63`).
- Underneath, the actual visual theming is delivered as **CSS custom properties** scoped by `data-color-mode` / `data-light-theme` / `data-dark-theme` attributes that the provider writes onto the host element. Components consume them via CSS Modules — see `packages/react/src/Button/ButtonBase.module.css` referencing `var(--button-default-fgColor-rest)` etc.
- A `BaseStyles` component is also exported (`packages/react/src/BaseStyles.tsx`, `packages/react/src/BaseStyles.module.css`) to set base typography/colors on a wrapping element.
- Hook `useColorSchemeVar` is exported alongside `ThemeProvider` for per-component scheme overrides (`packages/react/src/index.ts:5`).

## 5. Accessibility posture

- No explicit WCAG-conformance level statement was found in `README.md`, `packages/react/README.md`, or `contributor-docs/principles.md`.
- Automated a11y testing is institutionalized: `contributor-docs/testing.md` documents an "Accessibility Verification Testing" workflow that runs **axe** (`@github/axe-github` is a devDependency, `package.json:55`) against Storybook stories under Playwright. Quote: "We use [axe] to run automated accessibility…" (`contributor-docs/testing.md`).
- ESLint-level a11y enforcement: `eslint-plugin-jsx-a11y` and `eslint-plugin-primer-react` are wired into `eslint.config.mjs` (`package.json:73,77`).
- Focus management primitives shipped as hooks: `useFocusTrap`, `useFocusZone` (with `FocusKeys`), `useOpenAndCloseFocus`, `useOnEscapePress`, plus a `focus-visible` polyfill dependency and `VisuallyHidden` component (`packages/react/src/index.ts:34-44`, dependencies block).
- Live-region utilities ship as a sibling primitive: `@primer/live-region-element` (runtime dep) plus an in-repo `live-region/` folder.
- Reduced-motion handling: not stated in the files read.

## 6. Distinctive patterns

- **First-party MCP server**: `packages/mcp/` ships `@primer/mcp`, a stdio MCP server that exposes Primer tokens, components, and patterns to AI agents; documented install commands target VS Code and VS Code Insiders (`packages/mcp/README.md:1-30`). Few mainstream design systems ship an MCP server in-repo.
- **Tiered subpath exports for API maturity**: `./`, `./experimental`, `./deprecated`, `./next` are all valid import roots, letting consumers opt into stability tiers explicitly (`packages/react/package.json:8-30`). The repo also includes `migrating.md` at the root and a `deprecated/` source tree (`packages/react/src/deprecated/`).
- **Styled-components interop as a separate package**: `packages/styled-react/` exists for legacy styled-components consumers, signalling the active migration off runtime CSS-in-JS toward CSS Modules + CSS custom properties (visible in every `*.module.css` under `packages/react/src/`).
- **Token decoupling**: tokens live in a separate package (`@primer/primitives`) so the same source of truth feeds Primer React, Primer ViewComponent (Rails), and Figma — this repo only consumes them.

## 7. Consumption

- Install: `npm install @primer/react` (`README.md:32-34`).
- Peer deps and runtime deps are declared in `packages/react/package.json`; key runtime deps include `@primer/primitives` (tokens), `@primer/octicons-react` (icons), `@primer/behaviors`, `@primer/live-region-element`, `@github/relative-time-element`, `clsx`, `color2k`, `react-intersection-observer`, `@tanstack/react-virtual`. React is a peer dependency.
- Minimal usage (composed from in-source APIs):

  ```tsx
  import {ThemeProvider, BaseStyles, Button} from '@primer/react'

  export default function App() {
    return (
      <ThemeProvider colorMode="auto" dayScheme="light" nightScheme="dark">
        <BaseStyles>
          <Button variant="primary">Click me</Button>
        </BaseStyles>
      </ThemeProvider>
    )
  }
  ```

  (APIs from `packages/react/src/index.ts:5-9` and `packages/react/src/ThemeProvider.tsx:16-21`.)

- Subpath imports: `import {…} from '@primer/react/experimental'`, `'@primer/react/deprecated'`, `'@primer/react/next'` (`packages/react/package.json:13-25`).
- Generated metadata for tooling consumers: `@primer/react/generated/components.json` and `generated/hooks.json` are also listed as exports (`packages/react/package.json:28-29`); they are produced by scripts `npm run build:components.json` / `build:hooks.json` (`package.json:23-24`).

## 8. Provenance

Files read for this extract:

- `/home/user/DS/tools/design-md/PROMPT.md`
- `/home/user/DS/primer-react/package.json`
- `/home/user/DS/primer-react/README.md`
- `/home/user/DS/primer-react/packages/react/package.json`
- `/home/user/DS/primer-react/packages/react/src/index.ts`
- `/home/user/DS/primer-react/packages/react/src/ThemeProvider.tsx`
- `/home/user/DS/primer-react/packages/react/src/theme.ts`
- `/home/user/DS/primer-react/packages/react/src/Button/ButtonBase.module.css`
- `/home/user/DS/primer-react/packages/react/src/legacy-theme/ts/index.ts`
- `/home/user/DS/primer-react/packages/mcp/README.md`
- `/home/user/DS/primer-react/contributor-docs/principles.md`
- `/home/user/DS/primer-react/contributor-docs/testing.md` (grep only)

Directory listings used: `packages/`, `packages/react/`, `packages/react/src/`, `packages/react/src/legacy-theme/ts/`, `packages/react/src/Button/`, `packages/mcp/`, `contributor-docs/`.
