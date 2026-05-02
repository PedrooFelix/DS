---
name: radix-ui
vendor: WorkOS (Radix)
stack: TS + React 19
license: MIT
repo: https://github.com/radix-ui/primitives
tags: [react, headless, primitives, unstyled]
---

# radix-ui — design.md

> Radix Primitives is an unstyled, accessibility-first React component library — the canonical "headless primitives" library and the substrate beneath shadcn/ui, Linear, and Vercel's design surfaces. Maintained by WorkOS, it ships ~35 separately-versioned `@radix-ui/react-*` packages plus an aggregated `radix-ui` umbrella package. Each primitive is a Compound Component (`Dialog.Root` / `Dialog.Trigger` / `Dialog.Content` …) wired to WAI-ARIA patterns, with state surfaced as `data-state` attributes for consumer styling. The library deliberately ships **zero presentational tokens** — theming, color, and spacing are entirely the consumer's responsibility (see `philosophy.md:48-52`).

## 1. Architecture

- **Monorepo**: pnpm workspace + Changesets. Workspace globs in `pnpm-workspace.yaml:1-4` cover `apps/*`, `internal/*`, `packages/*/*`.
- **Two top-level package roots**: `packages/core/` (framework-agnostic helpers — `number`, `primitive`, `rect`) and `packages/react/` which holds every React primitive + hook (60 dirs, see `ls packages/react/`).
- **Primitive packages** are flat, single-purpose, and individually versioned: `accordion`, `alert-dialog`, `dialog`, `dropdown-menu`, `select`, `slider`, `tooltip`, `toast`, etc. — each contains a `src/<name>.tsx`, `src/index.ts`, and a co-located `*.test.tsx` (e.g. `packages/react/dialog/src/dialog.tsx`, `packages/react/dialog/src/index.ts`, `packages/react/dialog/src/dialog.test.tsx`).
- **Umbrella package**: `packages/react/radix-ui/` re-exports each primitive under a namespaced alias (`export * as Dialog from '@radix-ui/react-dialog'`) — see `packages/react/radix-ui/src/index.ts:1-35`. This lets consumers `import { Dialog } from 'radix-ui'` and use `Dialog.Root`, `Dialog.Trigger`, etc.
- **Build outputs**: ESM + CJS + `.d.ts`/`.d.mts` per package, generated to each package's `dist/`. See the dual `import`/`require` `exports` map in `packages/react/radix-ui/package.json:8-37`.
- **Test stack**: Vitest (unit/RTL) + Cypress + cypress-axe + vitest-axe for accessibility regressions (`package.json:36-66`).
- Build orchestrated via `pnpm -r --parallel --filter "./packages/**/*" run build` (`package.json:23`).

## 2. Token system

**This library has no token system.** Radix Primitives is unstyled by design.

- The philosophy doc states this explicitly: "Components are built to be themed; no need to override opinionated styles, as primitives ship with zero presentational styles applied by default." (`philosophy.md:49`) and "we do not enforce a particular methodology or library" (`philosophy.md:52`).
- There is no `tokens.json`, no Style Dictionary, no `themes/`, no `foundations/` directory in the repo. Color, typography, spacing, radius, motion — all left to the consumer.
- The only color-adjacent dependency is `@radix-ui/colors` (a *separate* package, not in this repo) declared as a devDependency for Storybook examples (`package.json:30`).
- What primitives **do** ship instead of tokens: deterministic state hooks for styling. Every stateful component renders `data-state="open|closed|on|off|checked|unchecked|active|inactive"` on its DOM nodes — e.g. `dialog.tsx:109,208,409` all emit `data-state={getState(context.open)}`. Consumers target these from CSS (`[data-state="open"] { … }`) or Tailwind (`data-[state=open]:…`).
- Other styling hooks emitted by primitives: `data-disabled`, `data-orientation`, `data-side`, `data-align`, `data-highlighted` (varies per primitive). This is the de-facto "token surface" — it is a **state vocabulary**, not a value vocabulary.

A consumer-built design system (e.g. shadcn/ui, Radix Themes) layers tokens on top; the primitives themselves intentionally do not.

## 3. Component inventory

Counted from `packages/react/` (60 directories, of which ~35 are end-user components and ~25 are internal hooks/utilities) and the umbrella re-export list at `packages/react/radix-ui/src/index.ts:1-35`.

- **Primitives / unstyled root utilities**: `Slot` (`react/slot/`), `Primitive` (`react/primitive/`), `Portal` (`react/portal/`), `Presence` (`react/presence/`), `VisuallyHidden` (`react/visually-hidden/`), `AccessibleIcon` (`react/accessible-icon/`), `Label` (`react/label/`), `Separator` (`react/separator/`), `AspectRatio` (`react/aspect-ratio/`), `Arrow` (`react/arrow/`), `Direction` (`react/direction/`).
- **Form controls**: `Checkbox`, `RadioGroup`, `Switch`, `Slider`, `Toggle`, `ToggleGroup`, `Form`, `unstable_OneTimePasswordField`, `unstable_PasswordToggleField` — all under `packages/react/<name>/src/`. The `unstable_` prefix in `packages/react/radix-ui/src/index.ts:17-18` flags pre-stable APIs.
- **Layout & navigation**: `Tabs`, `NavigationMenu`, `Menubar`, `Toolbar`, `ScrollArea`, `Collapsible`, `Accordion`.
- **Feedback & overlays**: `Dialog`, `AlertDialog`, `Popover`, `HoverCard`, `Tooltip`, `Toast`, `DropdownMenu`, `ContextMenu`, `Select`, `Menu` (the shared menu engine under `react/menu/`). Overlays compose `DismissableLayer` + `FocusScope` + `Portal` + `Presence` + `react-remove-scroll` + `aria-hidden` — visible at `packages/react/dialog/src/dialog.tsx:7-15`.
- **Data display**: `Avatar`, `Progress`, `Announce` (live-region helper at `react/announce/`).
- **Patterns / templates**: none — by policy. `philosophy.md:89` rules out `Box`/`Chip`/`Badge`-style visual-language components.
- **Internal hooks (also published, but auxiliary)**: `compose-refs`, `context`, `id`, `use-callback-ref`, `use-controllable-state`, `use-effect-event`, `use-escape-keydown`, `use-is-hydrated`, `use-layout-effect`, `use-previous`, `use-rect`, `use-size`, `roving-focus`, `focus-scope`, `focus-guards`, `dismissable-layer`, `popper`, `collection` (each is its own dir under `packages/react/`).

Approximate count: **~35 user-facing primitives** + **~22 internal building blocks**, all individually published under `@radix-ui/react-*`, plus the umbrella `radix-ui` (`packages/react/radix-ui/package.json:2`, currently `1.4.3`).

## 4. Theming model

Radix has **no `<ThemeProvider>` and no theme API** — the primitives are themeless. There are three orthogonal contexts the library *does* provide:

- **Direction**: `<Direction.Provider dir="ltr"|"rtl">` for RTL behavior, exposed via `react/direction/` and re-exported at `packages/react/radix-ui/src/index.ts:10`. This affects keyboard navigation and popper placement, not visuals.
- **Scoped contexts**: every primitive uses `createContextScope` so multiple instances can be composed/nested without collision. Example: `dialog.tsx:26` — `const [createDialogContext, createDialogScope] = createContextScope(DIALOG_NAME)`. Consumers re-export the scope helper to build composite primitives.
- **State-as-attribute styling**: instead of theme tokens, components emit machine-readable `data-state` / `data-disabled` / `data-orientation` attributes (cited above at `dialog.tsx:109,208,409`). Consumers attach styles via CSS attribute selectors — that **is** the entire theming contract.

Concretely, "applying a theme" means: write your own CSS (or Tailwind utilities, or CSS-in-JS) targeting Radix's data attributes and structural class names you supply via `className`. Every primitive forwards refs and merges `className` because each renders exactly one DOM node (`philosophy.md:42-44`).

## 5. Accessibility posture

Accessibility is the headline principle, not an afterthought.

- **WAI-ARIA conformance** is the explicit target (`philosophy.md:5,15,27`): "Components adhere to WAI-ARIA guidelines and are tested regularly in a wide selection of modern browsers and assistive technologies."
- **No specific WCAG level** (AA/AAA) is declared in the repo source — instead the policy is "adhere to WAI-ARIA guidelines"; where ARIA gaps exist, prior research informs the pattern (`philosophy.md:28`).
- **Screen reader testing**: VoiceOver, JAWS, NVDA explicitly listed (`philosophy.md:33`).
- **Automated a11y**: `axe-core`, `cypress-axe`, `vitest-axe` are devDependencies (`package.json:34,40-41,65`), wired into the Vitest + Cypress suites.
- **Focus management** is built in via dedicated primitives: `react/focus-scope/` (focus trap), `react/focus-guards/` (sentinel guards), `react/roving-focus/` (composite-widget arrow-key navigation), `react/dismissable-layer/` (escape + outside-click). Dialog wires these together at `packages/react/dialog/src/dialog.tsx:7-12`.
- **RTL support**: `react/direction/` primitive (also a stated principle at `philosophy.md:57`).
- **Reduced-motion**: not stated as a global policy in `philosophy.md`; individual components rely on consumer CSS (since all animation is consumer-supplied).
- **Naming policy**: APIs mirror ARIA/HTML naming where possible so usage is itself a learning surface (`philosophy.md:32`).

## 6. Distinctive patterns

- **Compound Components with namespace re-exports**: each primitive ships a flat parts API (`Dialog.Root`, `Dialog.Trigger`, `Dialog.Portal`, `Dialog.Overlay`, `Dialog.Content`, `Dialog.Title`, `Dialog.Description`, `Dialog.Close`) — visible in the export list at `packages/react/dialog/src/index.ts:1-23`. The umbrella package realizes this by `export * as Dialog from '@radix-ui/react-dialog'` (`packages/react/radix-ui/src/index.ts:9`).
- **One component = one DOM node + ref forwarding**: a hard architectural rule (`philosophy.md:42-44`). Enabled by the `Primitive` and `Slot` packages (`react/primitive/`, `react/slot/`) — `Slot` lets any primitive merge into a consumer-supplied element via `asChild`.
- **State as an enumerated string surfaced via `data-state`**: instead of booleans, components use finite-state strings exposed on the DOM (`philosophy.md:64-69`); becomes the styling hook (`dialog.tsx:109`).
- **Scoped contexts (`createContextScope`)**: composition without prop-drilling or context collisions, used by every stateful primitive (`dialog.tsx:26`).
- **Controllable-by-default state**: every stateful primitive can be controlled or uncontrolled via the shared `useControllableState` hook (`react/use-controllable-state/`), used at `dialog.tsx:61-66`. This is a stated principle (`philosophy.md:60-62`).
- **Per-package versioning + Changesets**: ~35 independently-published `@radix-ui/react-*` packages plus the aggregated `radix-ui` umbrella, managed via `@changesets/cli` (`package.json:31`) with scripts `bump:stable`, `release:stable`, `release:next` (`package.json:25-29`).
- **`'use client'` directives**: every primitive's `index.ts` is marked client-only (e.g. `packages/react/dialog/src/index.ts:1`) for Next.js / React Server Components compatibility.

## 7. Consumption

Two install shapes are supported:

- **Single umbrella**: `npm install radix-ui` then `import { Dialog } from 'radix-ui'` and use `<Dialog.Root>...<Dialog.Content>` (`packages/react/radix-ui/src/index.ts:9`, package metadata in `packages/react/radix-ui/package.json:2`).
- **Per-primitive**: `npm install @radix-ui/react-dialog` then `import * as Dialog from '@radix-ui/react-dialog'`. Each package is independently versioned.

Peer dependency: React 19 (devDependency `react: ^19.2.0` in `package.json:55`; types at `^19.2.2` line 47). Framework lock-in: React-only — there is no Vue/Svelte/Solid build in this repo.

The README does not include a usage snippet (`README.md:25-27` redirects to `radix-ui.com/primitives/docs`); install instructions are pnpm-only for repo development (`README.md:11-23`).

A minimal usage shape, reconstructed from the export surface at `packages/react/dialog/src/index.ts:3-12`:

```tsx
import { Dialog } from 'radix-ui';

<Dialog.Root>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Portal>
    <Dialog.Overlay />
    <Dialog.Content>
      <Dialog.Title>...</Dialog.Title>
      <Dialog.Description>...</Dialog.Description>
      <Dialog.Close>Close</Dialog.Close>
    </Dialog.Content>
  </Dialog.Portal>
</Dialog.Root>
```

Styling is brought by the consumer (CSS / Tailwind / CSS-in-JS) — typically by targeting `[data-state="open"]` etc. on each part.

## 8. Provenance

Files read for this extract:

- `/home/user/DS/radix-ui/README.md`
- `/home/user/DS/radix-ui/philosophy.md`
- `/home/user/DS/radix-ui/package.json`
- `/home/user/DS/radix-ui/pnpm-workspace.yaml`
- `/home/user/DS/radix-ui/packages/react/radix-ui/src/index.ts`
- `/home/user/DS/radix-ui/packages/react/radix-ui/package.json`
- `/home/user/DS/radix-ui/packages/react/dialog/src/dialog.tsx` (lines 1-80 + grepped state attributes)
- `/home/user/DS/radix-ui/packages/react/dialog/src/index.ts`
- Directory listings: `/home/user/DS/radix-ui/`, `/home/user/DS/radix-ui/packages/`, `/home/user/DS/radix-ui/packages/react/`, `/home/user/DS/radix-ui/packages/core/`, `/home/user/DS/radix-ui/packages/react/dialog/src/`, `/home/user/DS/radix-ui/packages/react/radix-ui/src/`
