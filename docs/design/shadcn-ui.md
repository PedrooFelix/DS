---
name: shadcn-ui
vendor: shadcn (Vercel)
stack: TS + React + Tailwind CSS
license: MIT
repo: https://github.com/shadcn-ui/ui
tags: [react, tailwind, radix-based, copy-paste, registry, cli, dominant-2024-2026]
---

# shadcn-ui — design.md

> shadcn/ui is not a traditional component library — it is an "Open Code" convention plus a CLI that copies React + Tailwind component source files directly into a consumer's repository (`README.md:3`, `packages/shadcn/package.json:2-3`). Components are built on top of Radix UI primitives and styled with Tailwind utilities, distributed through an HTTP-served JSON registry that the `shadcn` CLI fetches and writes to disk. The model has displaced npm-installed component packages as the dominant React DS pattern (2024–2026); the upstream repo also publishes block templates, a Model Context Protocol (MCP) server, and codemod-style migrations. License is MIT (`LICENSE.md`, `package.json:5`).

## 1. Architecture

shadcn/ui is a pnpm + turbo monorepo (`package.json:11-16`, `pnpm-workspace.yaml`, `turbo.json`). Top-level layout:

- `packages/shadcn/` — the published `shadcn` npm CLI (v4.6.0, `packages/shadcn/package.json:2-3`). This is the *only* package end-users install.
- `apps/v4/` — the Next.js app that hosts the documentation site **and** generates the public registry artifacts under `apps/v4/public/r/` (`apps/v4/registry/`, `package.json:17`).
- `templates/` — 10 starter templates (`astro-app`, `next-app`, `next-monorepo`, `react-router-app`, `start-app`, `vite-app`, plus monorepo variants) the CLI clones for `init` (`templates/` listing).
- `packages/tests/` — integration tests run against a live dev registry (`package.json:40-42`).

Crucially, this repo ships **two distinct surfaces**:

1. **The CLI** (`packages/shadcn`) — a Commander.js program with subcommands `init | add | apply | diff | docs | view | search | migrate | info | build | mcp | preset | registry` (`packages/shadcn/src/index.ts:1-46`). Built with `tsup` to ESM, with sub-paths exported for `./registry`, `./schema`, `./mcp`, `./utils`, `./icons`, `./preset`, `./tailwind.css` (`packages/shadcn/package.json:30-62`).
2. **The registry** (`apps/v4/registry/`) — TS files that compile to a tree of JSON descriptors served over HTTP from `https://ui.shadcn.com/r` (`packages/shadcn/package.json:70`). The CLI fetches these and writes the underlying `.tsx` source files into the consumer's repo.

The "package" the consumer ends up with is therefore *their own copy of `components/ui/*.tsx`* — not a node_module dependency. This inverts the typical DS distribution model.

## 2. Token system

Tokens are CSS custom properties expressed in **OKLCH** color space, defined per-theme in TypeScript and emitted as CSS-vars; there is no Style Dictionary, no DTCG JSON, no multi-platform pipeline.

- Source of truth: `apps/v4/registry/themes.ts` — exports `THEMES: RegistryItem[]` keyed by theme name (`neutral`, `stone`, …) with `cssVars.light` / `cssVars.dark` blocks (`apps/v4/registry/themes.ts:1-78`).
- Per-component "style" overlays live as CSS-vars-and-utility-class files under `apps/v4/registry/styles/style-*.css` (e.g. `style-nova.css`, `style-vega.css`, `style-luma.css`, `style-sera.css`, `style-maia.css`, `style-mira.css`, `style-lyra.css`) — these are imported into Tailwind's `@layer base` (`apps/v4/app/globals.css:6-12`).
- The CLI also ships a static Tailwind v4 stylesheet defining `@custom-variant` selectors and keyframes that the registry components depend on (`packages/shadcn/src/tailwind.css:1-95`).

**Layering** (semantic-only; no enumerated primitive scale):

- *Semantic role tokens* — `background`, `foreground`, `card`, `popover`, `primary`, `secondary`, `muted`, `accent`, `destructive`, `border`, `input`, `ring`, `chart-1..5`, `sidebar-*` (`apps/v4/registry/themes.ts:7-37`).
- *Radius tokens* — derived from `--radius` via Tailwind `@theme inline` (`apps/v4/app/globals.css:32-38`).
- *Custom data-state variants* — `data-open`, `data-closed`, `data-checked`, `data-selected`, `data-disabled`, `data-active`, `data-horizontal`, `data-vertical` (`packages/shadcn/src/tailwind.css:28-90`).

Sample real tokens (theme "neutral", light, `apps/v4/registry/themes.ts:9-35`):

```
--background: oklch(1 0 0)
--foreground: oklch(0.145 0 0)
--primary:    oklch(0.205 0 0)
--destructive: oklch(0.577 0.245 27.325)
--ring:       oklch(0.708 0 0)
--radius:     0.625rem
--chart-1:    oklch(0.87 0 0)
--sidebar-primary: oklch(0.205 0 0)
```

Platforms emitted: **web only** (CSS-vars + Tailwind utilities). No iOS/Android/Figma emitters in the source. Theme variants observed: light + dark per theme, plus 7 "style" packs (`apps/v4/styles/` listing: `base-luma`, `base-lyra`, `base-maia`, `base-mira`, `base-nova`, `base-sera`, `base-vega`, each with an `ui-rtl` sibling).

## 3. Component inventory

Components live in `apps/v4/registry/new-york-v4/{ui,blocks,charts,examples,hooks,internal,lib}/` and are categorized via a `type` field (`registry:ui`, `registry:block`, `registry:hook`, `registry:lib`, `registry:theme`, `registry:style`) declared in `apps/v4/registry.json:5-25`.

Approximate counts (file listings under `apps/v4/registry/new-york-v4/`):

- **Form controls** (~16): `button.tsx`, `input.tsx`, `textarea.tsx`, `checkbox.tsx`, `radio-group.tsx`, `select.tsx`, `native-select.tsx`, `switch.tsx`, `slider.tsx`, `toggle.tsx`, `toggle-group.tsx`, `label.tsx`, `form.tsx`, `combobox.tsx`, `input-otp.tsx`, `input-group.tsx`.
- **Layout & navigation** (~10): `tabs.tsx`, `accordion.tsx`, `breadcrumb.tsx`, `pagination.tsx`, `navigation-menu.tsx`, `menubar.tsx`, `sidebar.tsx`, `resizable.tsx`, `scroll-area.tsx`, `separator.tsx`, `aspect-ratio.tsx`.
- **Feedback & overlays** (~11): `dialog.tsx`, `alert-dialog.tsx`, `sheet.tsx`, `drawer.tsx`, `popover.tsx`, `hover-card.tsx`, `tooltip.tsx`, `dropdown-menu.tsx`, `context-menu.tsx`, `alert.tsx`, `sonner.tsx` (toasts), `progress.tsx`, `skeleton.tsx`, `spinner.tsx`.
- **Data display** (~8): `card.tsx`, `table.tsx`, `avatar.tsx`, `badge.tsx`, `chart.tsx`, `calendar.tsx`, `carousel.tsx`, `command.tsx`, `kbd.tsx`, `item.tsx`, `empty.tsx`, `field.tsx`.
- **Patterns / templates (`blocks`)**: 28 prebuilt page-level compositions at `apps/v4/registry/new-york-v4/blocks/` — `dashboard-01`, `login-01..05`, `signup-01..05`, `sidebar-01..16`. These are full multi-file directories, not single components.
- **Hooks**: under `apps/v4/registry/new-york-v4/hooks/` (e.g. `use-mobile`).
- **Charts**: separate Recharts wrappers under `apps/v4/registry/new-york-v4/charts/`.

Total `registry:ui` items roughly 56 (filename count of `apps/v4/registry/new-york-v4/ui/` minus `_registry.ts`). There is also a deprecation list in `packages/shadcn/src/registry/constants.ts` referenced by `commands/add.ts:11` (`DEPRECATED_COMPONENTS`).

## 4. Theming model

Theming is **CSS-variable-based**, switched via class names on a root element (no React `ThemeProvider` of shadcn's own; `next-themes` is the recommended driver in docs).

- Dark mode is a `@custom-variant dark (&:is(.dark *))` declaration (`apps/v4/app/globals.css:21`).
- Each "style pack" registers its own variant: `@custom-variant style-nova (&:where(.style-nova *))` etc. (`apps/v4/app/globals.css:14-20`). Applying class `style-nova` on an ancestor scopes that style pack's class-based component overrides (`apps/v4/registry/styles/style-nova.css:1-30`).
- The `@theme inline` block in `apps/v4/app/globals.css:25-40` maps semantic CSS-vars (`--background`, `--primary`, `--radius-md`) into Tailwind v4's theme so utilities like `bg-primary`, `rounded-md` resolve from them.
- Component code consumes tokens via Tailwind class names referencing those theme keys (`bg-primary text-primary-foreground hover:bg-primary/90`, `apps/v4/registry/new-york-v4/ui/button.tsx:12`).

A consumer "applies a theme" by:
1. Importing the registry-emitted CSS that declares the theme's `:root { --background: …; }` block (the CLI writes this during `init`).
2. Toggling `class="dark"` (or the style-pack class) on `<html>` or any ancestor.

There is no JS theme context to render-prop; theme switching is purely CSS-class-driven.

## 5. Accessibility posture

Accessibility is delegated to the underlying primitive libraries — shadcn's own components are thin styled wrappers around **Radix UI** primitives (`packages/shadcn/package.json:24-27` keywords `radix-ui`, `base-ui`; e.g. `import { Slot } from "radix-ui"` in `apps/v4/registry/new-york-v4/ui/button.tsx:3`). Radix provides the WAI-ARIA semantics, focus management, keyboard navigation, and dismissable-layer stacking out of the box.

What the source explicitly does add:

- A `focus-visible` ring policy baked into every variant, e.g. `focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/50` (`apps/v4/registry/new-york-v4/ui/button.tsx:8`).
- ARIA-driven validity styling via `aria-invalid:border-destructive aria-invalid:ring-destructive/20` (`apps/v4/registry/new-york-v4/ui/button.tsx:8`).
- `data-slot` / `data-variant` / `data-size` attributes on every component for selector targeting and assistive parity (`apps/v4/registry/new-york-v4/ui/button.tsx:55-57`).
- Disabled-state pointer/opacity defaults: `disabled:pointer-events-none disabled:opacity-50` (`apps/v4/registry/new-york-v4/ui/button.tsx:8`).
- An RTL migration tool (`packages/shadcn/src/migrations/migrate-rtl.ts`) and parallel `ui-rtl/` style packs (`apps/v4/styles/base-nova/ui-rtl/`).

No explicit WCAG 2.x conformance target is stated in the surveyed sources, no reduced-motion utility found in `tailwind.css`. The README does not mention accessibility (`README.md:1-18`).

## 6. Distinctive patterns

- **Convention, not library** — distribution is HTTP-fetch + filesystem-write, not `npm install`. The `shadcn add <component>` command resolves a JSON descriptor from `REGISTRY_URL` (default `https://ui.shadcn.com/r`, `packages/shadcn/package.json:70`) and writes the included `.tsx` files into the consumer's `components/ui/`. The consumer owns and edits the source. This is the explicit "Open Code" thesis of `README.md:3`.
- **Registry-as-protocol** — the registry is a versioned schema (`packages/shadcn/src/schema/index.ts`, exported as the `shadcn/schema` subpath, `packages/shadcn/package.json:38-41`). Anyone can host a compatible registry; the CLI's `registry build` command (`packages/shadcn/src/commands/build.ts`, registered at `packages/shadcn/src/index.ts:35`) compiles a registry from local TS sources. Item types include `registry:ui`, `registry:block`, `registry:hook`, `registry:lib`, `registry:theme`, `registry:style` (`apps/v4/registry.json:6-21`).
- **MCP server bundled** — `shadcn mcp` runs a Model Context Protocol server (`packages/shadcn/src/commands/mcp.ts`, `packages/shadcn/src/mcp/index.ts`, dependency `@modelcontextprotocol/sdk` at `packages/shadcn/package.json:88`) so AI agents can list/install components programmatically. Inspectable via `pnpm mcp:inspect` (`packages/shadcn/package.json:80`).
- **Shipped codemod migrations** — `shadcn migrate` runs in-tree migrations: `migrate-icons.ts`, `migrate-radix.ts`, `migrate-rtl.ts` (`packages/shadcn/src/migrations/`, command at `packages/shadcn/src/commands/migrate.ts`). They use `ts-morph` and `recast` (`packages/shadcn/package.json:109,111`) to rewrite consumer source — DS upgrades are a code-transform, not a version bump.
- **CVA + `data-slot` variant model** — components are built with `class-variance-authority` (`apps/v4/registry/new-york-v4/ui/button.tsx:2`) plus a uniform `data-slot="<component>"` attribute (`button.tsx:55`) that style packs target via class selectors (`.cn-accordion-trigger { @apply … }` in `apps/v4/registry/styles/style-nova.css:6-8`). This separates structural component code from the visual style pack and lets multiple style identities coexist.

## 7. Consumption

End users do **not** install a shadcn component package. They install the CLI and run it once.

```bash
# from packages/shadcn/package.json:2 — the published name
npx shadcn@latest init           # scaffold + write components.json + theme CSS
npx shadcn@latest add button     # fetch descriptor, write components/ui/button.tsx
```

The CLI is registered via `"bin": "./dist/index.js"` (`packages/shadcn/package.json:63`) and exposes the subcommands listed in `packages/shadcn/src/index.ts:32-44`. `init` writes a `components.json` at the project root and clones one of the framework templates from `templates/` (`packages/shadcn/src/commands/init.ts`, configured via `SHADCN_TEMPLATE_DIR` at `packages/shadcn/package.json:69`).

Per-component runtime peer-deps are declared in the registry descriptor and installed by `add`; e.g. `accordion` declares `"dependencies": ["@radix-ui/react-accordion"]` (`apps/v4/registry.json:24-25`). The `index`/`style` items declare `"dependencies": ["class-variance-authority", "lucide-react"]` and `"devDependencies": ["tw-animate-css"]` (`apps/v4/registry.json:6-13`). Tailwind CSS is a hard prerequisite (`tailwindcss` at root `package.json:69`); React 18/19 is supported via the `pnpm.overrides` in `package.json:84-89`.

Framework lock-in: none in principle — templates ship for Next.js, Vite, Astro, React Router, and TanStack Start (`templates/` listing). The components themselves are framework-agnostic React + Tailwind.

Minimal usage, after `add button` (consumer's file, `apps/v4/registry/new-york-v4/ui/button.tsx:64`):

```tsx
import { Button } from "@/components/ui/button"

export default () => <Button variant="destructive" size="sm">Delete</Button>
```

## 8. Provenance

Files read for this extract:

- `/home/user/DS/tools/design-md/PROMPT.md`
- `/home/user/DS/shadcn-ui/README.md`
- `/home/user/DS/shadcn-ui/package.json`
- `/home/user/DS/shadcn-ui/packages/shadcn/package.json`
- `/home/user/DS/shadcn-ui/packages/shadcn/src/index.ts`
- `/home/user/DS/shadcn-ui/packages/shadcn/src/tailwind.css` (head)
- `/home/user/DS/shadcn-ui/packages/shadcn/src/commands/add.ts` (head)
- `/home/user/DS/shadcn-ui/apps/v4/registry/themes.ts` (head)
- `/home/user/DS/shadcn-ui/apps/v4/registry.json` (head)
- `/home/user/DS/shadcn-ui/apps/v4/registry/styles/style-nova.css` (head)
- `/home/user/DS/shadcn-ui/apps/v4/app/globals.css` (head)
- `/home/user/DS/shadcn-ui/apps/v4/registry/new-york-v4/ui/button.tsx`
- Directory listings: `apps/`, `packages/`, `templates/`, `apps/v4/`, `apps/v4/registry/`, `apps/v4/registry/new-york-v4/{ui,blocks}/`, `apps/v4/styles/`, `apps/v4/styles/base-nova/`, `packages/shadcn/src/`, `packages/shadcn/src/{commands,mcp,migrations,schema}/`.
