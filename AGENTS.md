# AGENTS.md — Atlas

## Project

**atlas.nanisoft.com** — Atlas, the Digital Twin Platform — living models of real systems. Landing + full docs + blog, in the mint pack.

Part of the five-site Nanisoft web platform (www + nexus + atlas + alphalens + prism), one design language: Prism.

## How to build here

- Items come from their own subpath, never the root barrel: `@nanisoft/prism-ui/blocks/<item>`, `/components/<item>`, `/pages/<page>`, and `/theming` for the pack and mode vocabulary. The one exception is `@nanisoft/prism-ui/pages`, which is the barrel the documentation template already imported by name, and the design system publishes `DocsShell` under it.
- `@nanisoft/prism-ui/styles.css` is imported once, in the root layout, and nothing else is. It carries every token, every utility and every base rule.
- A Block takes data and content as props.
- Zero-Custom-UI: this site owns no stylesheet, no inline style, no site class, and no hand-drawn SVG. Composition only: DS primitives (`DSStack`, `DSGrid`, `Diagram`, `ListPanel`, `Item`, `Heading`, `Text`) and the catalogue. `pnpm ui:check` is the gate; `UI-GOVERNANCE.md` is the record.
- Two attributes on `<html>`, from `lib/site.ts`: `data-pack` for the ground and `class="dark"` for the mode. A blocking `PrismThemeScript` in `<head>` applies a stored choice before first paint and is the only writer of the theme's origin.
- A pack boundary is an attribute on an element: it repoints that pack's colour **and** its corner radius beneath it, and it wears the mode of the nearest ancestor carrying `.dark`. `scripts/pack-map.json` is the map, `scripts/pack-regions.mjs` names a region from the DOM, and the gate checks the map from the built export in both modes. A region is named after the structure the catalogue publishes, never after a number the page prints.
- The bar is `@nanisoft/prism-ui/blocks/site-navbar` and this site supplies it data and copy only: `lib/bar.ts` holds the destinations, the family and every sentence the controls can say. The family is a menu rather than a row of marks, so it is not in the static export and the pack map does not declare a region for it.

## What is enforced, and where the words live

The laws are not in this file. They are the failure messages of the gates in
`@nanisoft/prism-ui/gates`, so a fix to one reaches this site in one release and
cannot be declined here. The four repositories that run them share the programs and
hold none of the wording.

This site's own halves are in `prism-gates.json` and the two files it names.

`pnpm check` runs `ui:check`, then `prism-gates`, then this repository's own docs-tree gate. The kit
carries the seven gates named in `prism-gates.json` plus `token-read`, which it always
runs, so a run reports eight. Nothing in this repository can add or remove one of them.

## Wayfinding

This file is this repository's own instructions. `README.md` is what the site is
and how it is built and deployed. `prism-gates.json` is this site's half of the
cross-repository contract, and it holds only what this site knows. The published
docs are `content/docs/`; `content/blog/` is the blog. The wayfinder map these sites
were built from is retired, so its ticket numbers are history and should not be
cited.

## Stack

- Next 16 static export (`output: 'export'`) at the repo root — flat single-app, no workspace.
- pnpm + TypeScript strict + oxlint + Vitest (jsdom + Testing Library).
- No client component anywhere: every page is a server component, so the only JavaScript this site ships is the bar's own controls, and those are client components inside `@nanisoft/prism-ui`. `test/server-only.test.ts` asserts the shape of the whole source tree, so a `'use client'` line cannot be added without failing a test.
- The chrome is `components/site-chrome.tsx` and every page renders it with the route it is serving, because a root layout is not told its own pathname and a bar that cannot be told cannot mark the reader's place. That is a server render reading its own route, not a client boundary.
- Deploys: push to main → GitHub Actions runs the checks and then the deploy (`wrangler deploy`) with the org-level Cloudflare secrets. The deploy is a job that needs the checks, so a push that fails cannot deploy.

## Commands

- `pnpm dev` — dev server
- `pnpm build` — static export to `out/`
- `pnpm lint` / `pnpm typecheck` / `pnpm test`
- `pnpm check` — the docs-tree gate and the consumer gate kit (see README); run it after `pnpm build`, because the kit reads the built export
- `pnpm deploy` — build + wrangler deploy (local wrangler auth)

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
