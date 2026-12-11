# Atlas

> Model the real world digitally. First domain: a digital **twin** of the IT estate.

Part of the [NaniSoft](https://www.nanisoft.com) web platform — five sites, one design language ([Prism](https://prism.nanisoft.com)).

- **Live**: https://atlas.nanisoft.com (Custom Domain, auto-created on deploy)
- **Pack**: `mint` on the document element, and it does not change. The only region of a page carrying a pack which is not the ground is the products section, which carries the three its rows name. The family's five marks live in the bar's menu now, and a closed menu paints nothing: a reader at first paint sees one pack, and the second packs reach them when they ask to leave. That is the whole five-pack layering, and `scripts/pack-map.json` is the map and the pack-boundary gate in `@nanisoft/prism-ui/gates` is the gate, checked in both light and dark mode
- **Stack**: Next 16 static export · fumadocs-mdx · pnpm · TypeScript strict · oxlint · Vitest (jsdom + Testing Library) · Cloudflare Workers
- **Chrome, every page and every section**: [@nanisoft/prism-ui](https://www.npmjs.com/package/@nanisoft/prism-ui) 1.14.0, pinned exactly. It brings [@nanisoft/prism-tokens](https://www.npmjs.com/package/@nanisoft/prism-tokens) at the exact version it was released against, so this repository declares one first-party dependency and cannot be handed a mismatched pair. This repository authors no client module: every page is a server component, so the only JavaScript this site ships is the bar's own controls, and those are client components inside the pinned package rather than a boundary drawn here
- **Typeface**: none of this site's own. Prism ships Inter as three static woff2 files under the OFL and declares the `@font-face` rules in its own emitted sheet, so `--font-sans` resolves as published and nothing here loads, re-declares or repoints a family

## What ships

- **Landing** (`/`) — the thesis and the pipeline beside it in one panel, then five numbered sections: **the twin** (three points) · **the data path** (four stages, on a rail) · **what each stage is made of** (six capabilities) · **use cases** (three rows, statuses visible) · **the graph and one walk through it** (two hand-drawn figures) · **how it is built** (sixteen composed parts and four built in-house) · **built on Nexus** (three products, each row a mark in that product's own pack and a whole-row link), then the closing call to action.
- **Docs** (`/docs`) — the section index, and then Introduction, Concepts, Architecture, Guides, Reference over `content/docs/`. The rail is the design system's, and **Architecture is nine pages under one heading**: a section with no index page of its own, which the design system renders as a label rather than as a link.
- **Blog** (`/blog`) — the four launch posts over `content/blog/` (folder-per-post, required date, drafts excluded). The post is the design system's page; the list is this site's own, because the four blog lists in this family are four deliberate designs.
- **About** (`/about`) — the product's story: estates, then twin, then traversal, with the honesty devices stated.
- **Not found** — the design system's page: the code as the page's heading, the sentence under it, and three ways out.
- **`/sitemap.xml` and `/robots.txt`** — emitted from the same two content sources the pages are rendered from, so a drafted post or a deleted page leaves the sitemap by leaving the corpus.
- **Search** (`/api/search`) — twenty-seven entries as one JSON array, prerendered because the export has no server: nineteen documents with their section's declared title as a breadcrumb, the four posts, and four pages of this site's own. The bar's search control fetches it when it opens and filters in the browser, which is a static file of about 59 KB and no request per keystroke. It is not in `sitemap.xml`, because a search index is not a page a reader navigates to.

Honesty devices are content, not chrome: use-case statuses (access traversal = available; blast radius and stale and unused access = planned) and the playground, always described as fully mocked. They are also *not* duplicated: each status is stated once, in the ledger that carries it, rather than in a strip above the fold that repeated it.

**The hero panel does not claim to be live.** It shows an architecture diagram over a node-and-edge list authored in `lib/content/landing.ts`, so its state is `neutral` and it prints no state word. The rail marker still travels. A green dot and the word `live` over a drawing of a mechanism is the one claim this page is not allowed to make.

## How it is put together

```
app/layout.tsx        the document: two theme attributes, the boot script, the page
app/page.tsx          the landing, composed from catalogue items and nothing else
app/docs/…            the section index (DS ListPanel + Item rows) and the document (the catalogue's)
app/blog/…            the blog list (this site's) and the blog post (the catalogue's)
app/api/search/route.ts  the search index, prerendered because the export has no server
components/site-chrome.tsx  the bar, the main, the footer, and the current page
lib/site.json         the ground, the default mode, the product directory
lib/site.ts           those facts, typed by the design system's pack vocabulary
lib/bar.ts            the bar's own data and every word it prints
lib/content/landing.ts every word of the landing, as data
lib/to-prism-tree.ts  fumadocs' page tree -> the documentation rail's three shapes
scripts/              the gates, the pack map, the parity expectations
test/                 the corpus from disk, the composition, the pack map, the
                      nine-page group, the absolute title, and the shape of the tree
```

Three things are worth knowing before changing anything here.

**Zero-Custom-UI: this site owns no styling.** The emitted stylesheet is
compiled from the design system's own source, and this site adds nothing to it:
no stylesheet, no inline style, no site class, no hand-drawn SVG. Composition
only — DS primitives (`DSStack`, `DSGrid`, `Diagram`, `ListPanel`, `Item`,
`Heading`, `Text`) carry layout, type and ink. `pnpm ui:check` is the gate
and `UI-GOVERNANCE.md` is the record.

**There is no site stylesheet.** Before Zero-Custom-UI it owned ~250 lines of
lists, hero layout and figure colours, with strict ownership rules. That sheet
is gone: the design system's base layer is layered and a consumer sheet is
not, so any consumer rule wins the cascade — the only honest rule left is that
there is no consumer rule. When `pnpm check` is red, `ui:check`'s message says
which code broke and why it matters.

**A pack boundary is not only colour.** It repoints the pack's corner radius beneath
it, and it wears the mode of the nearest ancestor carrying `.dark`, which is why a
server-rendered boundary has no mode class of its own. So a boundary belongs on a
fully rounded mark and nowhere else, and a page that put a second pack on a section
would be encoding its section index in its corner radius. The map says where a region
may carry a second pack; the gate says the count and the identifiers, in both modes, and
a second region fails the build. The one region left is named `landing.products`, after
the Block that draws the rows rather than after the `05` the band prints above its own
heading, because a page that renumbers itself would then have renamed a region a gate
was holding it to.

**The em dash is this site's punctuation, deliberately.** 221 of them are published
across the landing, About, the docs and the blog, and one of them is inside the
absolute page title, where `test/smoke.test.tsx` pins it as a byte rather than as
punctuation. They are not being kept out of inertia: the voice this site publishes in
is declarative and engineering-literal, an em dash is how that voice sets off a
consequence ("Atlas is one of three Nanisoft products on one platform — and the
platform has a factory behind it"), and no gate here can tell a habit from a
decision. If a reviewer wants them gone, that is a copy decision with a ledger entry
attached, not a lint rule.

**Two figures are DS Diagrams, and they draw sentences rather than decorate.** Before
them the landing carried exactly one visual, the hero's pipeline, and everything
below the fold was a heading over a grid of words. `components/estate-graph-figure.tsx` and
`components/traversal-figure.tsx` draw two claims the page had no picture for: what the
estate turns into, and what the flagship question walks through. Each transcribes copy
the page already publishes, `InstrumentPanel01` owns the frame, and every stroke is a
design-system token, so a pack boundary repaints them. Neither carries a `'use client'` line,
so neither costs the page any JavaScript.

## The bar is the design system's, and this site composes it

The bar is `@nanisoft/prism-ui/blocks/site-navbar`, and `components/site-chrome.tsx`
holds it, the `<main>` and the footer, with each page rendering that chrome against the
page it is serving. Three decisions belong to this site and the rest belong to the Block,
so they are worth separating rather than describing as one thing.

**The chrome is composed per page, and that is not a client boundary.** It used to live
in the root layout, which is rendered once per route and is handed no pathname, so the
bar could never mark the page a reader was on. Moving the chrome down one level is the
whole of that fix, and it costs no JavaScript this repository authors, because a server
render is handed the route it is rendering. The Block offers a second way to do this,
`currentPath`, which resolves the mark in the browser; that would have been this site's
first runtime, and taking the first way is why `test/server-only.test.ts` still reads
zero client modules.

**The family is a menu, and the mark is the reason.** The set used to be a row of five
marks at first paint, which put four other packs above the fold of all twenty-nine routes
and gave `scripts/pack-map.json` a `header.switcher` region to police. It is now one
control at the right-hand end, and the marks are drawn when a reader opens it. That is a
real improvement and it is also a change in what a static export contains, so the pack map
and the region resolver lost that region together rather than one at a time. The resolver
still names `header.brand` and `footer.brand`, because the wordmark is still on the page
at first paint; the switcher's rule was not moved anywhere, it was deleted, and
`test/pack-map.test.tsx` now expects one second-pack region rather than two and renders
the real pages rather than a header it assembles itself.

**The playground is the design system's own pair, and 1.9 is what made it writable.**
The bar carried the ask as a CTA in its controls cluster, and at phone width the cluster
plus that CTA measured past the panel's own trigger: the navigation was lost, not just
the ask. The design system's arrangement pairs such a CTA with a `mobileOnly` panel
entry and hides the CTA below the width it stops fitting at, but until 1.9 this
repository could write neither half: the published sheet emitted no rule for
`hidden` or `sm:inline-flex`, the panel's entry type carried no `newTab`, and the
variant gate failed a consumer variant sight unseen. The 1.9 release closed those
filings at the source, so the CTA steps out of the cluster below `sm` and the panel
holds the destination there, opening in a new context the way the cluster's anchor
does. The ask stays on the page where a reader decides: the hero's actions and the
closing band.

**Search is a static index, because this site is a static export.** There is no server to
ask, so `app/api/search/route.ts` prerenders an index of twenty-seven entries and the
dialog filters it in the browser. The mode control is the one other piece of state, and
it is the design system's: a stored choice applied by the same `PrismThemeScript` that
was already in `<head>` before this migration.

## Develop

```bash
pnpm install
pnpm dev          # dev server
pnpm build        # static export to out/
pnpm lint         # oxlint
pnpm typecheck    # next typegen && tsc --noEmit
pnpm test         # vitest
pnpm check        # the docs-tree gate and the consumer gate kit; run it after pnpm build
```

`pnpm check` runs this site's own docs-tree gate and then `prism-gates`, the gate
kit in `@nanisoft/prism-ui/gates`. The laws themselves are not in this repository:
they are the failure messages of those gates, so a fix to one reaches this site in
one release and cannot be declined here. The four repositories of the family run
the same programs and hold none of the wording. What this site holds is its own
half, in `prism-gates.json` and the two files it names: its stylesheets, its pack
map and the reason each region exists, its region resolver, and its coverage
floors. Every one of those is data.

| gate | law |
| --- | --- |
| `check:docs-tree` | The nine-page single-section group, on its own, so a reviewer of the deepest documentation tree in this family is pointed at one command. This one is this site's, not the kit's. |
| `pin` | The design system is an exact version, and the token package is the component package's dependency rather than this site's. |
| `retired-line` | No trace of the retired component library, including no sentence still telling a later implementer to route imports through a file that was deleted. The lockfile is read as a graph. |
| `stylesheet-ownership` | This site's sheet owns no surface the design system owns, and no `color-mix()` takes a `var()` as an operand. |
| `token-read` | Every custom property this sheet reads is declared. A read that resolves to nothing is not a wrong colour; it is no declaration at all. |
| `links` | Every internal destination and every in-page fragment resolves to something this site emits. |
| `pack-boundary` | The pack map, from the built export, in both modes: the region set, the identifiers, a boundary on a mark and nowhere else, and each boundary's own pack resolved against the published token contract. |
| `runtime-token-read` | No token is read at runtime, because a read resolves once and a resolved value does not follow the cascade. |

The kit's limits, which it prints on every run: it reads text rather than resolving
a cascade, it reads the emitted export rather than a browser, and it cannot see an
attribute a runtime sets after paint.

The content-parity comparison was a one-time instrument for the migration sweep and is
gone with its baseline, which lived outside the repository and was destroyed at the
close of that sweep. What it did is worth recording, because it is the reason
`links` is the gate that survived: it read the built export through a document parser
rather than a digest of `content/`, so it saw the copy in `lib/content/landing.ts`
and in JSX, which a content-tree digest would have been blind to. It read the header
**and** the footer as chrome, because the copy it shipped with read only the header
while its own documentation claimed both. Every difference had to be declared in
`scripts/content-parity-expectations.json` with the reason it was a rendering change
and not a copy change, and a declaration that matched nothing was itself a finding.
The permanent successor asks a question that is true of every future build rather
than of one migration: does a reader who follows a link on this site arrive somewhere.

## Deploy

Push to `main` → GitHub Actions runs the checks and then, as a job that needs them,
`wrangler deploy` for the `atlas-site` Worker, authenticated with the org-level
`CLOUDFLARE_API_TOKEN` / `CLOUDFLARE_ACCOUNT_ID` secrets. A push that fails its
checks cannot deploy, because the deploy job is never reached. `pnpm deploy` is the
local lane and needs wrangler auth. The Worker is assets-only: it serves `out/` and
runs no Worker script.

## Status

Live at https://atlas.nanisoft.com, serving a static export from the `atlas-site`
Worker. One use case is available today — access traversal; blast radius and stale and
unused access are planned, and the playground is a fully mocked in-browser tour rather
than a running platform. The pack is `mint` and the mode defaults to beam-dark.

The wayfinder map these sites were built from is retired, and it and its ticket numbers
are gone from this repository's documents. The standing references are `AGENTS.md`
(this repository's own scope, stack and commands), `prism-gates.json` (this site's
half of the cross-repository contract, which is data only) and this file. The laws
themselves are not a reference in this repository: they are the failure messages of
the gates in `@nanisoft/prism-ui/gates`, which this site installs by pinning that
package exactly.

## What the move cost, recorded so it is not rediscovered

Every one of these is a difference the content-parity ledger declares with a reason,
and the one catalogue gap this site hit is filed against the design system rather than
worked around:

- The eight off-the-shelf product names printed under the codenames have no slot on
  the design system's stack grid, which carries a name and a role. A real loss of
  published copy, reported rather than rewritten into the role line. Filed as
  [prism#114](https://github.com/NaniSoft/prism/issues/114): an optional second name on
  `StackPart`, counted per consumer rather than per string.
- The instrument panel's mode annotation is gone. A server cannot know the reader's
  mode, and the retired line read it in a client effect, so a panel that named the
  mode was a panel a light-mode reader was served a wrong claim about.
- The six feature cards' titles are no longer headings. A card is a surface rather
  than a section, and that is the design system's decision rather than this site's.
- The six points under the twin are a definition list now rather than three headings
  over a paragraph, and the three use-case names were never headings and still are not.
- The contents rail on every documentation page is a rail of **named** links. It used
  to be one anchor per heading with no accessible name at all.
- The two typography stacks this site vendored are gone, and so is the `next/font` load
  that replaced them. Prism named Inter and, for a while, shipped no file for it, so
  this site downloaded the family at build time and repointed `--font-sans` at the
  result. Prism 0.10.2 was the first release that shipped the typeface itself, so the
  arrangement now declared the same family twice, made every build depend on a download
  from Google, and put a second copy of the glyphs on the wire. Resolved upstream, not
  worked around here.

## What the recomposition cost

A later pass fixed what the composition above got wrong, and the changes worth
recording are the ones a future pass would be tempted to undo:

- The hero lost its eyebrow. `Hero01` draws an eyebrow as a small filled lozenge, and
  this site's was `nanisoft · atlas — Model the real world digitally`: fifty characters
  inside a pill narrower than the sentence is long. The words survive as the page's
  absolute title and About's lede. The hero now carries four text elements, which is
  its ceiling.
- The status strip under the hero is gone. It restated the three use-case statuses that
  the ledger states again further down, in the same words, and `playground → fully
  mocked` is carried by the closing band's footnote. Each status is now stated once.
- The band that held a single anchor under the ledger holds the two figures instead. It
  used to wrap a section's whole vertical rhythm around one link, with the playground
  printed for the third time on the page.
- The six cards between the data path and the use cases had no heading at all. They now
  have one, scoped to the four stages above them rather than to the platform, which is
  surveyed two bands later.
- The hero's title renders at the catalogue's own scale: `Hero01` offers no slot
  to scale one and the catalogue caps a section title at `sm:text-4xl`. The bigger
  step this page had came from a site class override; Zero-Custom-UI deleted it,
  and the DS scale stands. A `titleSize` prop is filed as a DS enhancement
  (`UI-GOVERNANCE.md` §4).
- `app/icon.svg` was Prism's mark: a white beam refracted into blue inks on a navy
  ground, shipped as the favicon for a mint site on a near-black ground. It is now
  Atlas's own, three nodes and the edges among them, in values out of the mint pack's
  dark block.
- `published()` sorts the blog by date alone, and all four launch posts share one date,
  so the index and the whole previous/next trail were ordered by directory order. The
  tie is broken on the URL now.
- The bar's `actions` slot carries the playground. The Block has a right-hand slot for
  exactly one control, it was empty, and the playground was this site's single honest ask
  and its most-named destination. It is still the slot it was: the bar now composes four
  controls of its own on that side, and the playground is the one a product owns.

Two defects were fixed rather than left standing, and one was never real.

The nav now has a current-page mark. It could not have one before, and the README said so
at length: the bar was composed once in the root layout, a layout of a static export has
no request to read a path from, and `headers()` does not exist under `output: export`.
The conclusion was wrong and the premise was beside the point. The API that cannot answer
is the one that reads the request, and a server render never needed it: each page renders
`components/site-chrome.tsx` with the route it is serving, so the mark is a prop. The bar
moved out of the root layout for this and nothing else, and no client boundary came with
it, because the Block resolves `aria-current` on the server.

The brand lockup no longer prints "Atlas" beside a row of five marks whose current entry
is also "Atlas". That was a real duplicate, and it was never something the Block forced:
the family is a menu now, and a menu is closed until a reader opens it, so the two words
are never adjacent at first paint. The marks are unchanged and appear on the same terms
as before the moment the menu opens.

What did not change is the number of packs on the page. The family still carries five
`ProductMark`s and the products section still carries three, and the difference is entirely
in when they paint rather than in what they say.
