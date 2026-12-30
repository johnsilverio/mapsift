---
paths:
  - "apps/web/**"
  - "libs/ui/**"
---

# React checklist (apps/web and libs/ui)

Actionable per-path rules, every one a restatement of the ADR cited beside it. **This file decides nothing**
(ADR-0002 section 5): if a rule here needs to change, the ADR is amended first and this follows.

**Until the scaffold swap of ADR-0016 section 10 lands, the files on disk here are the Angular workspace,
and this file has stood in for `angular.md` since 2026-12-30 because the next file written under these
paths is React.** Nothing new is built on it: a task that would add to it waits for the swap or is the swap. The commands in
`CLAUDE.md` describe that workspace until then.

## The boundary that outranks everything below

- DON'T put client logic in a component, a hook, a context or a store. The operation queue, optimistic
  apply, conflict detection and client-side geometry live in `libs/core` (C11, foundation 9.6.4, ADR-0016
  section 6). A hook that starts to look like a sync engine is a defect however idiomatic it is.
- DO reach the core through its one port, with serializable data only crossing (PRD M11, ADR-0016
  section 6). DON'T keep an element's state in the query cache: the working copy is the core's (ADR-0016
  section 4).

## The application

- DO write a single-page application rendered in the browser. DON'T add server-side rendering, server
  components, a router's framework mode or a meta-framework (ADR-0016 section 1).
- DO treat `tsc` as its own gate. Vite strips types and never checks them, so a green build proves nothing
  about types (ADR-0016 section 1, C5).
- DO hold server state in TanStack Query and everything else in component state. DON'T add a global
  client-state library: one arrives only through the dependency gate with the case that needs it (ADR-0016
  sections 4 and 5).
- DO route with TanStack Router and code-split every feature route. DON'T reach for React Router (ADR-0016
  section 3).
- DO read the server through this system's own `fetch` wrapper, typed by the generated contract, which
  sends the session cookie and reads `csrftoken` at every unsafe request to send `X-CSRFToken`. DON'T keep
  the token: signing in rotates it (ADR-0016 section 4; ADR-0010 decision 3).

## The component library

- DO import UI from `@mapsift/ui` by package name, from its public entry point. DON'T deep-import its
  internals, reach it by a relative path, or add a second UI library (PRD U10, ADR-0016 section 2).
- DO bring a component into `libs/ui` with its **first consumer** and never ahead of it, through the shadcn
  CLI at an exact version. DON'T make the CLI a dependency, and DON'T run `add` over a file this system
  already owns: an upstream fix is ported by hand (ADR-0016 section 2).
- DO build on Base UI primitives. DON'T introduce Radix (ADR-0016 section 2).
- DO bring every imported component under PRD section 9 as it lands: tokens for every colour, radius and
  size, the one glass material, no scheme-specific override. `design-system.md` is the rule for that.
- DON'T copy a file, a class or a structure from `tests/prototypes/editor`. It is a visual reference and
  is built on another framework; recreate, never copy (PRD section 9).

## The map

- DO own the live MapLibre GL JS instance in a ref inside the map component, and expose serializable props
  and callbacks. DON'T let the handle reach a context, a store or a query cache, and DON'T set React state
  per pointer-move event (ADR-0016 section 7, C11).
- DON'T adopt a React wrapper library for the map or pick the editing library here: the second is its own
  ADR (ADR-0016 section 7).

## What does not cross to mobile

- DON'T write a component meant to serve the web and React Native at once, and DON'T propose
  react-native-web for it. The interface is written per platform (foundation 9.6.2, ADR-0016 section 9).
