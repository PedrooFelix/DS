# tools/design-md — source-grounded DESIGN.md generator

A pipeline that produces one auditable `design.md` per design system, **from its source code** rather than from a marketing URL.

## Why "superior" to the URL-based skill

The reference [`design-md`](https://github.com/PedrooFelix/DS/blob/main/design-md.zip) skill (Alan Nicolas, MIT) extracts a Google-spec `DESIGN.md` from any public URL via static HTML/CSS analysis. That's the right tool when you only have a live site.

This pipeline runs over the **39 cloned repos** under `/home/user/DS/`. Trade-offs:

| Dimension | URL skill | This pipeline |
|---|---|---|
| Input | Public marketing/docs page | Cloned repo (shallow) |
| Token source | Regex over rendered CSS | Canonical `tokens.json` / Style Dictionary configs |
| Component inventory | Inferred from DOM | Read from package exports |
| Theming model | Inferred from CSS variables | Read from `ThemeProvider`/`data-theme`/Sass mixins source |
| Provenance | "from `--cds-text-primary` CSS var" | `packages/styles/scss/themes/_white.scss:42` |
| Refresh | Re-fetch URL | `./update.sh` then re-run |
| Cost | One LLM call + CSS scraping | One Claude subagent per lib (parallel) |

The URL skill answers "what does this site look like?" — this pipeline answers "what is the canonical design system, as committed?".

## Architecture

- **`PROMPT.md`** — single source-of-truth prompt template handed to each subagent.
- **Driver** — the main Claude session orchestrates one Explore subagent per library, in parallel batches. No standalone CLI is required because the subagent dispatch is the orchestrator.
- **Outputs** — `docs/design/<lib>.md`, one file per library. Centralized so the shallow clones stay disposable (re-runnable via `./update.sh`).

## Re-running

To regenerate one library:

> "Re-run design-md for `carbon`"

The session reads `tools/design-md/PROMPT.md`, dispatches one Explore subagent against `/home/user/DS/carbon/`, and overwrites `docs/design/carbon.md`.

To regenerate all libraries:

> "Re-run design-md for every library in `repos.tsv`"

Subagents run in parallel batches. Total wall time ≈ 2–4 min depending on batch size.

## Output spec

Each `docs/design/<lib>.md` follows the skeleton in `PROMPT.md`:

1. YAML frontmatter (name, vendor, stack, license, repo, tags)
2. Executive summary
3. Architecture (monorepo layout, build system)
4. Token system (source of truth, format, layers, platforms, theme variants)
5. Component inventory (categorized, not exhaustive)
6. Theming model (consumer-facing API)
7. Accessibility posture
8. Distinctive patterns
9. Consumption (install + minimal usage)
10. Provenance (every file path read)

## Index

`docs/design/INDEX.md` lists all 39 generated files with the one-paragraph summary from each.
