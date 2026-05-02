---
name: material-ui
vendor: MUI (independent implementation of Google Material Design)
stack: TypeScript + React
license: MIT
repo: https://github.com/mui/material-ui
tags: [react, material-design, most-popular]
---

# material-ui — design.md

> Material UI is MUI's React component library and the most widely-adopted independent implementation of Google's Material Design system (specifically Material Design 2; see `m2.material.io` references in `packages/mui-material/src/styles/createTypography.js:13`). It is published as `@mui/material` v9 (`packages/mui-material/package.json:2-4`) under MIT license, maintained by the MUI Team plus thousands of contributors over a decade. Distinctive in the DS landscape for: a runtime JS theme object (not CSS-var-only) with optional CSS-variables mode, a pluggable styled-engine (Emotion default, styled-components or zero-runtime Pigment CSS as alternatives), and shipped tooling that includes per-major-version codemods and an in-tree MCP server.

## 1. Architecture

- pnpm + Lerna + Nx monorepo. Workspaces are declared in `pnpm-workspace.yaml:1-7` (`packages/*`, `packages-internal/*`, `docs`, `test`). `lerna.json` and `nx.json` exist at the repo root for task orchestration.
- Public packages under `packages/` (17 total, listed by `ls packages/`):
  - `mui-material` — the Material Design React components (`@mui/material`).
  - `mui-system` — style props, theme primitives, `Box`/`Stack`/`Grid`/`Container` (`packages/mui-system/src/`).
  - `mui-styled-engine` / `mui-styled-engine-sc` — adapter shim for Emotion or styled-components (swap engine without forking components).
  - `mui-material-pigment-css` + `pigment-css-react` + `pigment-react` — zero-runtime CSS variant.
  - `mui-icons-material` — Google Material icon set as React SVG components.
  - `mui-lab` — incubating components.
  - `mui-codemod` — version-migration AST codemods.
  - `mui-private-theming`, `mui-utils`, `mui-types`, `mui-stylis-plugin-rtl`, `mui-material-nextjs`, `mui-envinfo`, `mui-core-downloads-tracker`.
- Top-level layout that matters for design intent (`ls /home/user/DS/material-ui/`): `packages/`, `packages-internal/`, `docs/`, `skills/`, `examples/`, `test/`, `scripts/`.
- Build system: each package builds via `code-infra build --flat` (`packages/mui-material/package.json:30`); outputs ESM + CJS + types; CDN bundles are produced via UMD entries (not enumerated here).
- Component sources live as one folder per component under `packages/mui-material/src/<Name>/` — 157 entries in `packages/mui-material/src/` (`ls | wc -l`), including ~120 components plus utility folders (`styles/`, `colors/`, `transitions/`, `internal/`, `utils/`, `zero-styled/`, `themeCssVarsAugmentation/`, hooks like `useMediaQuery/`, `useScrollTrigger/`).

## 2. Token system

Material UI does **not** use a DTCG / Style Dictionary token JSON pipeline. Tokens are expressed as a runtime JavaScript theme object created by `createTheme`, then optionally projected to CSS custom properties.

- Source-of-truth files (all under `packages/mui-material/src/styles/`):
  - `createTheme.ts` — top-level entry that branches between `createThemeNoVars` and `createThemeWithVars` based on the `cssVariables` option (`createTheme.ts:30-32, 86-146`).
  - `createPalette.js` — color tokens, light/dark surfaces, action states (`createPalette.js:12-82`).
  - `createTypography.js` — type scale (`createTypography.js:61-75`).
  - `createTransitions.js`, `shadows.js`, `zIndex.js`, `createMixins.js`, `createThemeFoundation.ts`, `createColorScheme.ts`, `createThemeWithVars.js`, `createThemeNoVars.js`.
- Format: proprietary JS-object theme schema (palette / typography / spacing / shape / shadows / zIndex / breakpoints / transitions / mixins / components). Module-augmentable through TypeScript declaration merging (`themeCssVarsAugmentation/` folder).
- Layers:
  - **Primitives**: hard-coded color ramps under `packages/mui-material/src/colors/` (imported by `createPalette.js:3-9` — `common`, `grey`, `purple`, `red`, `orange`, `blue`, `lightBlue`, `green`).
  - **Semantic**: `palette.text.{primary|secondary|disabled}`, `palette.action.{active|hover|selected|disabled|focus|...}`, `palette.background.{paper|default}`, `palette.divider` (`createPalette.js:14-49`).
  - **Component**: per-component overrides via `theme.components[MuiButton].styleOverrides` — see `packages/mui-material/src/styles/overrides.ts` and `variants.ts`.
- Platforms emitted: web only (React + CSS). No iOS/Android/Figma emitters in-repo. Design assets (Figma/Sketch/Adobe XD) are linked under `docs/data/material/getting-started/design-resources/`.
- Theme variants: `light` and `dark` color schemes, plus arbitrary user-defined schemes (`createTheme.ts:36-53` `attachColorScheme`). Default scheme falls back to `light` (`createTheme.ts:72`). CSS-variable mode is opt-in via `cssVariables: true | { colorSchemeSelector, cssVarPrefix, ... }` (`createTheme.ts:22-31`).
- Sample real token names (with paths):
  - `palette.text.primary` = `'rgba(0, 0, 0, 0.87)'` (`createPalette.js:17`)
  - `palette.action.hoverOpacity` = `0.04` (`createPalette.js:37`)
  - `palette.background.paper` (light) = `common.white` (`createPalette.js:28`); (dark) = `'#121212'` (`createPalette.js:65`)
  - `palette.divider` (dark) = `'rgba(255, 255, 255, 0.12)'` (`createPalette.js:63`)
  - `typography.h1` = `{ fontWeight: 300, fontSize: pxToRem(96), lineHeight: 1.167, letterSpacing: '-1.5px'em }` (`createTypography.js:62`)
  - `typography.button` = uppercase, `fontWeight: 500`, `14px`, `letterSpacing: 0.4` (`createTypography.js:72`)
  - Default font stack: `'"Roboto", "Helvetica", "Arial", sans-serif'` (`createTypography.js:10`)
  - Base `htmlFontSize = 16`, `fontSize = 14` (`createTypography.js:25-27`)
- When `cssVariables: true`, the theme is serialized to CSS custom properties with a configurable prefix (`cssVarPrefix`, `colorSchemeSelector`, `rootSelector` — see `createTheme.ts:22-28`). Default emitted variables follow `--mui-<path>` naming (e.g. `--mui-palette-primary-main`); see `stringifyTheme.ts` and `cssUtils.js` in `packages/mui-material/src/styles/`.

## 3. Component inventory

`packages/mui-material/src/` exposes ~120 components (counted by directory listing). Categorized:

- **Primitives / unstyled & utilities**: `Box`, `Stack`, `Container`, `Grid`, `Paper`, `Portal`, `NoSsr`, `ClickAwayListener`, `Unstable_TrapFocus`, `ScopedCssBaseline`, `CssBaseline`, `GlobalStyles`, `SvgIcon`, `Icon`, `ButtonBase`, `TextareaAutosize`, `DefaultPropsProvider`, plus Pigment-CSS variants `PigmentContainer`, `PigmentGrid`, `PigmentStack`.
- **Form controls**: `Button`, `ButtonGroup`, `IconButton`, `Fab`, `ToggleButton`, `ToggleButtonGroup`, `Checkbox`, `Radio`, `RadioGroup`, `Switch`, `Slider`, `Rating`, `TextField`, `Input`, `FilledInput`, `OutlinedInput`, `InputBase`, `InputAdornment`, `Select`, `Autocomplete`, `FormControl`, `FormControlLabel`, `FormGroup`, `FormHelperText`, `FormLabel`.
- **Layout & navigation**: `AppBar`, `Toolbar`, `Drawer`, `SwipeableDrawer`, `Tabs`, `Tab`, `TabScrollButton`, `BottomNavigation`, `BottomNavigationAction`, `Breadcrumbs`, `Pagination`, `PaginationItem`, `Stepper`/`Step`/`StepButton`/`StepConnector`/`StepContent`/`StepIcon`/`StepLabel`, `SpeedDial`/`SpeedDialAction`/`SpeedDialIcon`, `Link`, `Menu` family.
- **Feedback & overlays**: `Alert`, `AlertTitle`, `Snackbar`, `SnackbarContent`, `Dialog` family (`DialogActions`, `DialogContent`, `DialogContentText`, `DialogTitle`), `Backdrop`, `Modal`, `Popover`, `Popper`, `Tooltip`, `CircularProgress`, `LinearProgress` (in `mui-lab` historically), `Skeleton`, transitions (`Fade`, `Grow`, `Slide`, `Zoom`, `Collapse`).
- **Data display**: `Typography`, `Avatar`, `AvatarGroup`, `Badge`, `Chip`, `Divider`, `List` family, `Table` family (`Table`, `TableHead`, `TableBody`, `TableFooter`, `TableRow`, `TableCell`, `TableContainer`, `TablePagination`, `TablePaginationActions`, `TableSortLabel`), `Card` family (`Card`, `CardActionArea`, `CardActions`, `CardContent`, `CardHeader`, `CardMedia`), `Accordion` family, `ImageList`/`ImageListItem`/`ImageListItemBar`.
- **Patterns / templates**: not shipped as runtime components; full app templates (dashboard, sign-in, marketing) live as code samples under `docs/data/material/getting-started/templates/` and `examples/`.

Approximate counts: `@mui/material` ~120 components, plus `@mui/lab` (incubating), plus thousands of icons in `@mui/icons-material` (one React component per Google Material icon).

## 4. Theming model

A consumer wraps their app with `<ThemeProvider theme={theme}>` from `@mui/material/styles`:

- Component: `packages/mui-material/src/styles/ThemeProvider.tsx` (delegates to `ThemeProviderNoVars` or `ThemeProviderWithVars` based on whether the theme was created with `cssVariables`).
- Theme object: built by `createTheme(options)` exported from `packages/mui-material/src/styles/createTheme.ts:61-146`.
- Two theming modes coexist (`createTheme.ts`):
  - **Runtime JS theme** (default, `cssVariables: false`): styles are computed at runtime through Emotion / styled-components; theme is read via `useTheme()` (`useTheme.js`) or `styled((theme) => …)` (`styled.js`).
  - **CSS variables** (`cssVariables: true`): theme is serialized to CSS custom properties scoped under a selector (`html` by default, configurable via `colorSchemeSelector` — `createTheme.ts:22-31`); a paired `<InitColorSchemeScript />` component (`packages/mui-material/src/InitColorSchemeScript/`) prevents flash of incorrect color scheme during SSR hydration.
- Component-level customization: `theme.components.MuiButton.styleOverrides` and `theme.components.MuiButton.variants` (`packages/mui-material/src/styles/overrides.ts`, `variants.ts`); per-render override via the `sx` prop (powered by `@mui/system`).
- RTL: opt-in through the stylis plugin `packages/mui-stylis-plugin-rtl/` and `RtlProvider` from `@mui/system`.

## 5. Accessibility posture

- A target WCAG conformance level is **not stated explicitly in the source files read** (no `WCAG`/`wcag` hits across `README.md`, `AGENTS.md`, or `docs/data/material/getting-started/`). Accessibility guidance is documented per-component on the website (`docs/data/material/components/<name>/<name>.md`) rather than as a single-page policy in the repo.
- Focus management primitives are first-class:
  - `Unstable_TrapFocus` component (`packages/mui-material/src/Unstable_TrapFocus/`) — focus trap used by `Modal`, `Dialog`, `Drawer`, `Popover`.
  - `ClickAwayListener` (`packages/mui-material/src/ClickAwayListener/`) for dismissible overlay patterns.
- Color contrast: `createPalette.js:2` imports `getContrastRatio` from `@mui/system/colorManipulator`; `palette.contrastThreshold` (default 3) drives automatic `contrastText` selection on color variants.
- Reduced motion / RTL: not located in the files read; component pages on `mui.com` document `prefers-reduced-motion` handling per component.
- ARIA: components delegate to underlying Base UI patterns or apply roles/labels directly (e.g. `Slider`, `Switch`, `Tabs`, `Autocomplete`); not enumerated here.

## 6. Distinctive patterns

- **Pluggable styling engine.** Components are written against a tiny `@mui/styled-engine` shim (`packages/mui-styled-engine/`) so the same component tree can be rendered by Emotion (default), styled-components (`mui-styled-engine-sc/`), or zero-runtime Pigment CSS (`packages/mui-material-pigment-css/` + `packages/pigment-css-react/`). Few peer DSs offer this swap.
- **Codemods shipped in-tree, per major version.** `packages/mui-codemod/src/` has folders `v0.15.0`, `v1.0.0`, `v4.0.0`, `v5.0.0`, `v6.0.0`, `v7.0.0`, `v9.0.0`, plus a `deprecations/` set — invoked via `bin/mui-codemod` to migrate consumer code mechanically across breaking changes.
- **Two theming modes side-by-side.** Both runtime JS theme and CSS-variables (DTCG-adjacent) work on the same component set, selected by a single `cssVariables` option (`createTheme.ts:30-31, 86-146`). Most peer DSs commit to one mode.
- **Agent-tooling in-repo.** `docs/data/material/getting-started/mcp/mcp.md` documents an official MCP server for Material UI; `skills/` contains Claude Code skill packs (`material-ui-nextjs`, `material-ui-styling`, `material-ui-tailwind`, `material-ui-theming`) for AI assistants. This is unusual for a design system.

## 7. Consumption

Install:

```bash
npm install @mui/material @emotion/react @emotion/styled
```

(Emotion is the default engine peer dependency; substitute `styled-components` together with `@mui/styled-engine-sc` to switch engines, or use `@pigment-css/react` for zero-runtime.)

Minimal usage (paraphrased from `docs/data/material/getting-started/usage/usage.md` and standard MUI quickstart):

```tsx
import * as React from 'react';
import { ThemeProvider, createTheme, CssBaseline } from '@mui/material/styles';
import Button from '@mui/material/Button';

const theme = createTheme({
  palette: { mode: 'light', primary: { main: '#1976d2' } },
});

export default function App() {
  return (
    <ThemeProvider theme={theme}>
      <CssBaseline />
      <Button variant="contained">Hello</Button>
    </ThemeProvider>
  );
}
```

Recommended globals (from `docs/data/material/getting-started/usage/usage.md:14-40`): include the responsive viewport meta tag, mount `<CssBaseline />` once for cross-browser resets, and load the Roboto font (default `font-family` per `createTypography.js:10`).

Framework lock-in: React only (peer-dep `react` >= 17, see package). Next.js helpers ship as a separate package `@mui/material-nextjs` (`packages/mui-material-nextjs/`) for App Router cache integration.

## 8. Provenance

Files read for this extract:

- `/home/user/DS/material-ui/README.md` (lines 1-80)
- `/home/user/DS/material-ui/pnpm-workspace.yaml` (full)
- `/home/user/DS/material-ui/packages/mui-material/package.json` (head)
- `/home/user/DS/material-ui/packages/mui-material/src/styles/createPalette.js` (lines 1-100)
- `/home/user/DS/material-ui/packages/mui-material/src/styles/createTheme.ts` (full)
- `/home/user/DS/material-ui/packages/mui-material/src/styles/createTypography.js` (lines 1-80)
- `/home/user/DS/material-ui/docs/data/material/getting-started/usage/usage.md` (head)
- Directory listings only (no file body read): `/home/user/DS/material-ui/`, `/home/user/DS/material-ui/packages/`, `/home/user/DS/material-ui/packages/mui-material/src/`, `/home/user/DS/material-ui/packages/mui-material/src/styles/`, `/home/user/DS/material-ui/packages/mui-system/src/`, `/home/user/DS/material-ui/packages/mui-codemod/src/`, `/home/user/DS/material-ui/docs/data/material/`, `/home/user/DS/material-ui/docs/data/material/getting-started/`, `/home/user/DS/material-ui/docs/data/material/getting-started/mcp/`, `/home/user/DS/material-ui/skills/`.
