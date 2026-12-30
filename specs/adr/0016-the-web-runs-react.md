# ADR-0016: The web and desktop interface runs React on Vite, with shadcn/ui owned as `@mapsift/ui`

- **Status:** accepted (2026-12-30)
- **Deciders:** the owner, ruled on 2026-12-30 on the orchestrator's measurement of the tree that day and on the sibling repository's delivered precedent (Ecobalance ADR-0026, accepted 2026-11-10, its scaffold swap delivered 2026-11-12).
- **Authority:** derives from `specs/mapsift-foundation.md` **v0.21** (sections 9.6.2 to 9.6.5, section 10, OQ-25) and `specs/PRD.md` **v0.17** (S1 to S3, U10 to U12, M11, M12). Where this ADR and the foundation disagree, the foundation wins and this ADR is the one that is wrong.
- **Supersedes:** [ADR-0003](0003-angular-project-conventions.md) whole, whose three surviving principles (its sections 1, 4 and 5) sections 3, 2 and 6 carry forward by name; and [ADR-0002](0002-code-layout-and-generation.md) section 2, the Angular component file layout, with the Angular clause of its sections 1 and 4.
- **Amends:** [ADR-0001](0001-architecture-baseline.md) sections 1, 2, 5, 7 and 8, wherever they name the framework, the runner or the mobile language; [ADR-0006](0006-client-generated-identifier-variant.md), the one clause counting the languages the identifier's textual form spans; [ADR-0009](0009-type-generation-toolchain.md) section 6, the mobile half of the type generation; [ADR-0010](0010-the-authenticated-request.md) decisions 2 and 3, the mechanism that meets each requirement and never the requirement.
- **Superseded by:** nothing.

---

## Context

Foundation v0.21 carries the reasons. This ADR decides the shape the web takes and the path from the tree on disk to it.

**What was measured on 2026-12-30, on `main` at `a70822e`.**

- `apps/web` holds 424 lines of TypeScript, HTML and CSS in 19 tracked files, six of them non-test TypeScript. **No product screen exists.**
- `libs/ui` holds 15,581 lines of the same three in 218 tracked files, 45 components, 25 files importing the Angular CDK. **One component of the 45 has a consumer**, a button in the application shell.
- Five of the six web test files on the unmerged client-queue branch import nothing from the framework: they exercise the generated contract and the WASM module directly.
- The Rust core, its wasm-pack package, the types tsify emits, the envelope schema, the API and its 385 cases do not depend on the web framework.

**The library the web had was an adaptation.** `libs/ui` is a vendored fork of a shadcn-class library for Angular (`specs/dependencies.md` section 3), carrying the adaptation's own debt. On React the original is available, and it is the one its registry ships to first.

**The precedent, read and not re-measured.** Ecobalance estimated its swap at four to six session-days across four tasks and measured two, from 2026-11-11 to 2026-11-12, deleting 51,690 lines in 434 files. The versions it runs on 2026-12-30, read from its manifest at `94b2707`, are **evidence and not pins**: React 19.3.1, Vite 8.3.7, Vitest 5.1.0, TypeScript 6.0.3, Tailwind 4.3.0, Base UI 1.9.0, TanStack Router 1.170.46, TanStack Query 5.108.0, Playwright 1.65.0, ESLint 10.14.0 with typescript-eslint 8.72.2. **Every version is confirmed against current documentation and the lockfile by the task that installs it**, at the gate of `specs/dependencies.md`.

## Decision

### 1. A single-page application on React and Vite, in strict TypeScript, rendered in the browser

React on Vite, client-side rendering only. **Refused: server-side rendering, server components, a router's framework mode and any meta-framework.** The product is an authenticated tool over a map and a WASM core, the desktop surface is a Tauri shell of the same build (PRD S3), and neither has a use for a server that renders.

**Vite strips types and never checks them**, so the type check stops being a side effect of the build. `tsc` runs as its own gate, and a green build alone proves nothing about types (C5).

### 2. The component library is shadcn/ui, copied into `libs/ui` as `@mapsift/ui` and owned

`@mapsift/ui` keeps its name and its rule: consumed **by package name from its public entry point**, never by a deep import and never by a relative path into its source, and no second UI library enters the dependency set (PRD U10, carried forward from ADR-0003 section 4).

**A component enters the library with the task whose screen needs it, and never ahead of it.** The Angular library is the measurement behind this rule: 45 components imported, one consumed. shadcn/ui ships no tests, so a component with no consumer is code with no witness.

**The import runs through the shadcn CLI at an exact version**, recorded with the import, and the CLI is never a dependency of the workspace. A file this system owns is never overwritten by a later `add`: an upstream fix is ported by hand. The primitive layer is **Base UI**, which the precedent records as shadcn/ui's default since 2026-07-02, a reading the swap reconfirms. **Refused: Radix** as a second primitive layer.

**Every imported component is brought under PRD section 9 as it lands**, and this is where the work of an import is: its colours, radii and sizes resolve to Mapsift tokens (U1), its translucent surfaces use the one glass material (U2), and it carries no scheme-specific override (U4). An upstream component is a starting point for the markup and the accessibility, never for the look.

### 3. The router is TanStack Router, and a feature route is never in the initial payload

TanStack Router, with typed search params holding what a URL should restore. **Every feature route is code-split** (carried forward from ADR-0003 section 1), for the reason that ADR gave: the initial payload already carries a map renderer and a WASM core, and the field tablet on a bad connection is the surface with the least budget (PRD S4). Whether routes are declared in code or by file is decided at the scaffold swap, on what the installed version needs. **Refused: React Router**, on the precedent's reading of its release cadence.

### 4. Server state is TanStack Query, over a client this system writes

TanStack Query holds what the server owns and the client reads: the account tree, catalogs, served-layer metadata, job status. **The HTTP client is this system's own thin wrapper over `fetch`**, typed by the generated contract (PRD M12), and it is where the client meets ADR-0010 decision 3: it sends the session cookie, reads `csrftoken` at every unsafe request and sends it as `X-CSRFToken`.

**An element's state is never server state in this sense and never enters the query cache.** The working copy, the operation queue and the optimistic view belong to the core (section 6).

### 5. No global client-state library

Server state is the query cache's, element state is the core's, and the rest is component state. A store arrives only through the dependency gate with the case that needs it.

### 6. The core is reached through one port, and client logic never settles in React

**The rule that outranks every other section, carried forward from ADR-0003 section 5.** The operation queue, optimistic apply, conflict detection and client-side geometry live in `libs/core` (C11, foundation 9.6.4). A hook or a context in `apps/web` that starts to look like a sync engine is a defect however idiomatic its React is.

The web reaches the core through the port that exists today, an interface with a WASM implementation behind it. What crosses is serializable data (PRD M11). **How React provides the port, and how Vite loads the wasm-pack package, are measured at the scaffold swap and recorded here as a dated note**, because the Angular answers to both do not transfer.

### 7. The map keeps its isolation in React's terms

The map component owns the live MapLibre GL JS instance in a ref and exposes serializable props and callbacks. **The handle never reaches a context, a store or a query cache**, which is C11's rule about live references applied inside the web. A pointer-move handler never sets React state per event. **No React wrapper library for the map is adopted here**; the editing library, Terra Draw or Geoman, stays the ADR it already was.

### 8. The workspace

Vite and Vitest replace the Angular CLI and its builders. Testing Library for React carries the component tests and Playwright on Chromium carries what needs a real browser, the WASM boundary first. The lint is typescript-eslint's strict type-checked set with the rules of hooks, which in React are correctness rather than style. **npm stays the package manager**: nothing in this decision needs another, and a change of package manager is its own decision with its own measurement.

**The build order of `CLAUDE.md` survives in substance and changes in mechanism.** The web still cannot build or test before wasm-pack has produced `libs/core/pkg`. Whether `libs/ui` is still built as a package or is resolved as source is decided at the swap.

### 9. The desktop and the mobile surface

**Desktop** is the same React build inside the Tauri shell, unchanged in kind (PRD S3).

**Mobile is React Native, by foundation v0.21 section 9.6.3, and it is not decided here.** Its ADR is written when `apps/mobile` is reached, behind the spike of OQ-25. What this ADR fixes is the one thing the web must not assume:

- **Interface components do not cross.** `@mapsift/ui` is DOM and CSS, and React Native has neither. The mobile chrome is written for mobile. **Refused: react-native-web as the way to make one component tree serve both**, which is the shared interface foundation 9.6.2 forbids.
- **What does cross is everything that is not interface**: the generated contract types, the token set of PRD U12 in its platform-neutral form, and TypeScript that touches neither the DOM nor a native view. A module meant to cross says so by where it lives, and that place is named by the mobile ADR.

### 10. What is registered now and what moves with the scaffold swap

**This ADR, the foundation and every document that decides the interface's framework read React from 2026-12-30.** A document that **describes the tree**, its commands, its layout or its pins, stays true to the Angular workspace on disk until the swap replaces it, because a description of the tree is true of the tree. **Nothing is built on the Angular workspace meanwhile**, and the path-scoped rule for `apps/web/**` and `libs/ui/**` restates this ADR from now, since the next file written there is React.

**The swap is in place and it is one task.** The side-by-side path of the precedent bought a reference for a tree that had infrastructure worth comparing against. Here parity is six files and one button, and git keeps the originals. The Angular tree last stood at the commit the swap's pull request names.

**Parity is the infrastructure the Angular tree delivered, never its components:**

1. The application builds, type-checks, lints and passes its tests inside the container, through `just check`.
2. The core is reached through the port, and the WASM boundary case runs in a real browser.
3. **Every framework-free test file is moved and not rewritten, byte-identical by hash**, the two the client-queue branch adds included.
4. `@mapsift/ui` is consumed by package name, holding only what has a consumer.
5. Every document, rule, skill and recipe that describes the tree describes React.

**What the swap rewrites or deletes, listed so that none of it is found later.** The list was taken by grep on 2026-12-30 and the residue check below is the acceptance, never this list:

- **Code and configuration:** `apps/web/**`; `libs/ui/**` whole, its `README.md` and `ng-package.json` included; `angular.json`; the root `package.json`, its scripts, its description and every `@angular/*`, `@ng-icons/*`, `embla-carousel-angular`, `ngx-sonner`, `rxjs`, `ng-packagr` and `angular-eslint` entry; the lockfile; `tsconfig.json` and the two under `apps/web`; `eslint.config.js`; the Angular override of `.prettierrc`; the two Angular blocks of `.gitignore` and the cache entry of `.dockerignore`; and the comment in each of those two files that describes the prototype's cache by the framework's name, which is reworded since the prototype stays.
- **Infrastructure:** `infra/docker/client.Dockerfile`; the `web` service of `infra/compose.yaml` with its `web-angular-cache` volume; the web recipes of the `justfile` and the `CI=1` trap comment above them; the `web` job of `.github/workflows/ci.yml`.
- **The digest and the front page:** in `CLAUDE.md`, the Commands table and its raw-command paragraph, the build-order sentence, and the two interim sentences (in Project status and at the end of Commands) that say the tree lags the decision; in `README.md`, the interim note of 2026-12-30, the zoneless paragraph, the schematic paragraphs, the Node row and the naming line.
- **The toolkit:** the command lines of the `quality-gate`, `fix`, `dev-workflow` (with its `reference.md`), `systematic-debugging`, `implement`, `orchestrate` and `pytest-django-patterns` skills; and the one interim paragraph at the head of `.claude/rules/react.md`, which exists only while the tree lags the decision.
- **The canon's descriptions:** the sentences of ADR-0001 sections 1, 2, 5, 7 and 8 that its note of 2026-12-30 already overrides; the development-proxy sentence of ADR-0010 decision 2, which its note of the same date overrides and the swap makes true of nothing; `specs/testing.md` section 5 where it names the runner; and in `specs/dependencies.md`, section 2's Angular WASM subsection and section 3 whole, which is rewritten from the walk the swap makes through the dependency gate.
- **One citation in a test, and a second on the client-queue branch:** the docstring of `apps/web/src/app/core/operation-catalog.spec.ts` names `ng build` and `ng test`, and the branch's `operation-queue.spec.ts` names `ng test` (read from the branch on 2026-12-30). Each is a comment in a file that must stay byte-identical, so the swap reports them and the owner rules on the exception to point 3, one line a file.
- **Open pull requests the swap makes moot:** any dependency bump of an Angular package is closed rather than merged.

**The residue check, which is the swap's acceptance and two commands rather than a sentence.** Both run from
the repository root at the swap's head, over one pattern:

```bash
P='angular|ng-packag|\bng (build|lint|test|serve|generate|g )|\bzard|ng-icons|ngx-|rxjs|zone\.?js|zoneless|onpush|inline-(template|style)|flutter|\bdart\b|widgetbook'

# 1. Strict: everything that is not the canon, by content and by path. Neither line may print anything.
git grep -n -i -E "$P" -- . ':!specs' ':!package-lock.json'
git ls-files -- . ':!specs' | grep -i -E "$P"

# 2. Read: the canon, without its append-only log, the superseded ADR, this file and the closed tasks.
git grep -n -i -E "$P" -- specs \
  ':!specs/log.md' ':!specs/adr/0003-angular-project-conventions.md' \
  ':!specs/adr/0016-the-web-runs-react.md' ':!specs/tasks' ':!specs/spikes'
```

**The first is mechanical: one line of output from either half fails the swap.** It covers the code, the configuration, the
recipes, the image, CI, the rules, the skills, `CLAUDE.md` and `README.md`, and nothing in any of them is
history, so nothing in any of them is exempt.

**The second is read, and its whole output is pasted into the swap's report with each line classed.** A line
passes only as a record: the foundation's sections 9.6.3 and 9.6.5, the clause of its section 10 that counts
the languages, OQ-25 and section 15; a dated note inside an ADR, a passage an ADR keeps that a dated note in
the same ADR supersedes or overrides, or a past-tense sentence saying what an earlier decision fixed; a
measurement or a probe an ADR dates; a dated subsection, a dated advisory entry or a dated agenda entry of
`specs/dependencies.md`; a version-history clause of the PRD; an index line describing a superseded document
or a dated change to one; and the `specs/delivery-plan.md` lines that tell this decision's story. A line that
states the framework in the present tense fails it.

**The pattern is fitted to this tree and is the swap's acceptance, never a standing gate.** It names the
terms this tree carries, so a term the swap meets that the pattern misses is added to it in the swap's own
pull request. And it cannot outlive the swap unchanged, because `angular` is also a word of geodesy that the
code of PRD M5 will legitimately use.

**One thing stays and is not residue: `tests/prototypes/editor`.** It is untracked, it is an Angular application, and it remains the permitted visual reference of PRD section 9, whose rule was already to recreate and never to copy. Deleting it is the owner's call and changes no requirement, since section 9 holds the visual language in normative form.

---

## Consequences

**What this buys.** The library the interface is built from is the original rather than an adaptation of it; the mobile surface loses its fourth language; and the framework is the one the sibling product already runs, with a measured swap behind it.

**What this costs.** 15,581 lines of library are discarded, of which one component was in use. The Angular conventions this canon had ratified are superseded with no React equivalent proven on this tree yet. And the type check becomes a gate somebody must keep, where the Angular build used to carry it.

**What this forecloses.** Nothing the foundation left open. The component catalog's tool (foundation 9.6.5, PRD U12), the editing library, the client store and the mobile shape are still their own ADRs.

**What must be revisited, and when.**

1. **The versions** are confirmed at the swap and recorded in `specs/dependencies.md`, right or wrong against the evidence above.
2. **Sections 3, 6 and 8 each carry a choice left to the swap** (how routes are declared, how the port is provided and the WASM package loaded, how `libs/ui` is resolved). Each is recorded here as a dated note by the swap's fan-out.
3. **The estimate** is two to four session-days for the swap and its fan-out. It is measured at the swap's close and recorded here, right or wrong.
4. **Section 9** is reopened by the mobile ADR, and by OQ-25 if the spike fails.
