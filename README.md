# c4ish

**c4ish** is a JSON model and renderer for **reviewable architecture diagrams of a planned software change**. It is C4-inspired, not C4-strict. One model shows:
- what changes for the user: product concepts;
- how it is built: containers, components and data;
- which project-defined pattern each piece follows;
- what is new, modified, reused or removed.

A reviewer should be able to look at one diagram and say "yes, I understand what you're doing, go ahead".

> **Status: phase 1.** Schema v0, validation and lint, ELK layout, a static SVG renderer and a CLI work; there is no viewer yet. See [`docs/VISUAL_SPEC.md`](docs/VISUAL_SPEC.md) for the notation, and also [`docs/DESIGN.md`](docs/DESIGN.md) (concepts and JSON contract, draft), [`docs/DECISIONS.md`](docs/DECISIONS.md) (decision log) and [`docs/PLAN.md`](docs/PLAN.md) (build plan).

## What it is for
- **Plan review.** An agent or engineer writes a model of a proposed change. c4ish validates it against the project's catalog and notation and renders it. A human approves the change from the diagram.
- **Requirements first.** A model lists the requirements the design was built on: what it was asked to do, the decisions it was handed, and what its author inferred. Every view, the viewer and every tour show them before the design, because a design built on a wrong requirement is wrong however well it is drawn.
- **Pattern visibility.** Every element names the project pattern it follows, so review can focus on deviations and new patterns.
- **Throwaway by design.** A model belongs to one change. It isn't a maintained inventory of the whole system.

## Planned pieces
| Piece | What |
|---|---|
| JSON Schema and validator | The model, plus project profiles: element types, relationship kinds, notation |
| Lint | Notation rules, such as "every connector states its enforcement" |
| Layout | Automatic layout (elkjs now; TALA adapter and pins later), with manual adjustments kept in a sidecar layout file |
| Renderer | Svelte components and a standalone SVG export |
| Viewer | A small offline SvelteKit app: open a model, review it, adjust the layout, export |
| CLI | `validate`, `lint`, `render` for agents and CI |
| Code references | An element names the code it stands for; `c4ish code` resolves the names by parsing and reports what changed since a commit |

Editing the model itself in the viewer comes later.

## Install

With Nix, from any directory:

```bash
nix run github:smantzavinos/c4ish -- validate plan.c4ish.json
nix profile install github:smantzavinos/c4ish     # or add the flake's `packages.<system>.default` to your config
```

The package holds the CLI and the prebuilt viewer, so `c4ish view` works offline. In a checkout, use `pnpm c4ish …` as below.

## Usage

```bash
c4ish guide            # the authoring reference (docs/AUTHORING.md): how to write a model, with one complete example
c4ish schema model     # the JSON Schema of a model; `schema profile` for a profile
c4ish --version        # tool version and the schema versions it reads
pnpm c4ish validate examples/paged-reads/model.c4ish.json
pnpm c4ish render examples/versioned-wiring/model.c4ish.json --view product --out product.svg --png
pnpm c4ish render examples/versioned-wiring/model.c4ish.json --sequence write-pin --out seq-write-pin.svg
pnpm render:examples   # every example view and sequence -> examples/*/<view>.svg, seq-<id>.svg (+ --png)
pnpm c4ish render <model> --view engineering --out eng.svg --appendix   # + eng.svg.appendix.md (details, contracts, notes)
pnpm c4ish export <model> --tour --out design.html   # one self-contained interactive HTML file (works offline over file://)
pnpm c4ish tour <model> --png   # guided review tour -> <model dir>/tour/: NN-<step>.svg (+png), index.html, tour.md
pnpm c4ish view <model> --tour  # local viewer with this model, in tour mode; live-reloads on save (--step id, --port n, --no-open)
pnpm c4ish code <model> --base <commit>   # resolve the model's code references; what changed in each since <commit> (--json; --head <commit> in place of the working tree)
pnpm c4ish code <profile>                 # do the reference implementations its patterns name resolve?
pnpm c4ish profile <profile>              # the profile as c4ish reads it, default merged in (no file: the default)
pnpm c4ish diff <old> <new> --only structure   # what differs between two versions of a model, by id (--json; --base <commit>; --out review.json for a tour of the differences)
pnpm dev               # demo page with the example diagrams; /viewer is the interactive viewer
pnpm build             # static site in build/ (open build/viewer/index.html via any static server; works offline)
pnpm check && pnpm test
```

### Viewer

`/viewer` opens a model (and optionally its profile) from a file picker or drag-and-drop, or one of the bundled examples. Ctrl/Cmd + wheel zooms around the cursor; a plain wheel pans. Drag to pan freely at any zoom, including beyond the diagram edges; dragging continues outside the canvas until release. **Fit** centres the whole diagram with a margin. Click a card or connector for its details, pattern (with catalog reference), libraries, fields, contract, enforcement and notes. Hover shows its neighbourhood. Click key rows to highlight a pattern, connector style or change state; **Only changes** hides reused context. **Export SVG** writes the same page as the CLI, and **Export HTML** downloads a self-contained interactive HTML file with the model, profile and viewer embedded (works offline over `file://`). Deep links: `?example=versioned-wiring&view=engineering&select=rewire&highlight=pattern:api/tenant-query&only=changes`.

**Requirements.** A model's `requirements` sit at the top of the left column, above the review focus, grouped by kind, with derived ones tagged **DERIVED · CONFIRM**. Clicking one that elements or connectors `satisfy` lights them (deep link `?highlight=requirement:R1`), and the details panel lists the requirements an item meets. Every tour starts with a generated **Requirements** step (`#tour=review&step=requirements`), and each later step lists the requirements it meets.

**Tours.** When the model has `tours`, a **▶ Tour** button appears. The step card replaces the notes column (step n / N, narration, the step's notes, Prev/Next, the step list), ←/→ step and Esc exits. The camera glides to the step and path connectors are numbered in order. Click around freely: the card offers **Back to this step**. Deep link: `?example=versioned-wiring#tour=review&step=write-path`. The same tour exports as static pages with `c4ish tour` (see `examples/*/tour/`).

**Sequences & Flow.** Models can define top-level `sequences[]` linking steps to `relationships[]` (with `data` payloads, `return` arrows, `alt`/`opt`/`loop`/`par` blocks and inline notes). Sequence tabs appear beside structural view tabs in the toolbar (`?sequence=write-pin`), and **▶ Flow** (`?flow=write-pin`) animates any sequence over a C4 view—rolling component messages up to container frames when needed—alongside a synchronized docked or floating sequence pane with three modes: **`Focus`** (pinned headers, animated accordion columns, teleprompter scroll, live synced arrows), **`Feed`** (pinned 2-actor stage and indented call-stack stream) and **`Full`** (pan/zoom 2D sequence diagram). The bottom transport bar offers Prev/Play/Next (`Space`, `←`/`→`, `Esc`), an 8-speed menu (`0.2×`–`3×`), `ALT` branch switching and pan-only **`Follow`** (preserves your zoom). On desktop, both sidebars can be collapsed with their toolbar toggles or `[` / `]`.

**On a phone.** Below 1000px wide the panels float over the diagram instead of sitting beside it: ☰ opens the title, review focus and key, and ⋯ holds the picker, **Only changes**, **Export SVG** and **Export HTML**. One finger pans; two pan and pinch-zoom. Wheel, trackpad, drag, the zoom buttons and **Fit** work as on a desktop. In a tour the step card is a sheet over the diagram (a card in the corner in landscape) with Prev and Next always in reach: tap its header to fold it to a bar, **Hide** to see the whole diagram, and the small step button to bring it back. Each step is framed in the part of the diagram the card leaves free, again after you turn the phone, unless you have panned or zoomed yourself.

**Coverage.** Lint `tour-coverage` checks each tour on its own. Every new, modified or removed element, proposed-pattern element, risk note and divergence must be pointed at by some step through `focus`, `select`, a `path` (its connectors, their endpoints and the frames they enter) or a named note. Highlights by change state or pattern are fine for an overview step but don't count.

**`c4ish view`** serves this viewer on localhost with one model (and its profile) loaded, opens the browser, and reloads when either file changes. The view, selection, tour step and camera are kept. It uses the prebuilt viewer in `build/` and builds it once if it is missing (`--rebuild` forces a build). Any static host can do the same with `/viewer/?src=<model url>&profile=<profile url>`.

**`c4ish export`** writes a single self-contained HTML file (`<model>.html` by default, or `--out <file>` / `--out -` for stdout) with the model, its resolved profile and the full interactive viewer embedded, including optional initial `--view`, `--sequence`, `--flow`, `--tour` and `--step` state. It opens directly from disk (`file://`) with no server required.

PNGs are never committed. Use `--png` for local rasters.

Library: `import { check, renderView, renderSequence, buildDiagram, buildSequenceDiagram, buildLegend } from 'c4ish'`; Svelte components from `c4ish/viewer`. `check(modelJson, profileJson)` returns diagnostics plus the resolved model and profile. `renderView(model, profile, { view })` returns `{ svg, width, height, geometry }`. A model names its profile by relative path (`"profile": "../profile.c4ish.json"`); profiles can `"extends": "default"`.

## Development
Nix provides only the toolchain (Node 22, pnpm, Git); pnpm manages JS dependencies.

```bash
nix develop
nix build              # the package; it also runs the installed CLI from outside the source tree
```

Named code references are resolved with tree-sitter. The grammars are prebuilt `.wasm` files from the `tree-sitter-*` dev dependencies; `pnpm build` copies them to `grammars/`, which the package ships.

After `pnpm-lock.yaml` changes, update the dependency hash in `nix/package.nix`: set it to `lib.fakeHash`, run `nix build`, and copy the hash it reports.
