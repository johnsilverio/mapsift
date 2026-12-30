# Mapsift delivery plan

> **Status:** written 2026-12-29 as a proposal, on the owner's direction to finish the PRD scope soon and
> spend rigour only where it pays, and **ruled on by the owner the same day: all eight verdicts of section 8
> were approved as recommended.** The decisions do not live here. They live in **foundation v0.20** (the
> scope policy, section 14, the reading guide to open questions) and in **ADR-0008 sections 2, 4 and 8**, and
> where this document and either of them disagree, this document is the one that is wrong. What stays here
> is the evidence, the scope map, the wave order and the spending ceiling.
> **Amended 2026-12-30:** the interface's framework changed (foundation v0.21, ADR-0016), which adds the
> scaffold swap to section 6.1 and changes packages 19, 29 and 35. No verdict of section 8 moved.
> **Authority:** below the foundation, the PRD and the ADRs. Where this document and any of them disagree,
> they win and this document is the one that is wrong.
> **What it is not:** a roadmap with dates, a scope cut, or an architectural argument. The scope stays the
> whole PRD and the constraints C1 to C14 stay exactly as `CLAUDE.md` states them.

## 1. Why this exists, measured

Every number below came from a command run on 2026-12-29 against `main` at `a70822e`.

| Fact | Value | Source |
| --- | --- | --- |
| First and last commit on `main` | 2026-08-01, 2026-09-25 | `git log` |
| Commits on `main` | 309: 196 `docs` (63%), 39 `test`, 29 `feat`, 16 `fix` | `git log --format=%s` by type |
| Newest work anywhere | `origin/js/MAP-15-durable-operation-queue`, 30 commits ahead of `main`, last commit 2026-11-04, unmerged | `git rev-list --left-right --count` |
| Issues finished per ISO week | 13, 8, 6, then 1 to 2 from W35 to W39 | research pass, `git log` keyed on `MAP-<n>` |
| Hours from first to last commit per issue | median 4.6, p75 23.5 (n=25) | same |
| Worst ratio seen | MAP-51: 59 production lines against 2,736 spec lines, 6.1 days, 13 of 17 commits `docs` | same |
| Product surface | one route (`POST /api/operations`) plus two probes; the web client is a smoke page | inventory, section 7 |
| PRD work packages | 38: 1 built, 9 partial, 28 absent | inventory, section 7 |

**The reading.** The typing is not the bottleneck and never was. A window runs in minutes to hours; what
takes days is everything around it: one task at a time, the owner's go before each window, a task spec with
its own adversarial read, three review axes on every task whatever it touches, and a documentation round per
task appended to one shared file. At one to two issues a week, the roughly 345 issues section 10 estimates
are a matter of years.

## 2. What the evidence says

Two research passes ran on 2026-12-29. Their sources were opened by those passes and **not re-opened by the
orchestrator**, so each line carries its URL for whoever wants to check it.

**The hypothesis "complex software is built in days or weeks with agents" is true for a first version and
false for done.** It holds when an executable oracle already exists and the work splits into independent
failing checks: a C compiler in two weeks against GCC and its torture tests
(<https://www.anthropic.com/engineering/building-c-compiler>, 2026-02-05), a Rust rewrite of a production
API drafted in about a week (<https://www.anthropic.com/research/migrating-api-to-rust>, 2026-11-25). The
same rewrite then ran April to September before taking production traffic, and a product of about one
million lines took five months with three to seven engineers
(<https://openai.com/index/harness-engineering/>, 2026-02-11). Without an oracle, agent scores fall from
above 80% on isolated tasks to 38% on continuous ones (<https://arxiv.org/abs/2603.13428>).

**What buys speed at scale is not more specification.** It is, in the order the evidence is strongest:

1. **A verifier built first.** "Verification is the new bottleneck" is the stated lesson of the Rust rewrite.
   Mapsift already owns two oracles of this kind: the golden vectors of C10 and PostGIS as the geometry
   reference.
2. **Parallel work over disjoint files, one git worktree each.** Sequential or same-file work is still faster
   in one session (<https://code.claude.com/docs/en/agent-teams>).
3. **Review tiered by risk, where the change sets the tier and never the author.** Low risk ships on automated
   review, sensitive paths need a human (<https://claude.dev/blog/solving-code-review-at-anthropic/>,
   2026-10-15).
4. **Review rounds capped.** Three rounds, then the approach is reconsidered (same post).
5. **A short always-loaded map plus mechanical constraints.** Context files raise cost by more than 20% with
   no general gain (<https://arxiv.org/abs/2602.11988>). This repository's `CLAUDE.md` is 49.6 KB.
6. **Tests first only when an independent tester writes them.** One agent prompted to do TDD showed no gain
   at three to eight times the tokens; a separate tester gained 15 to 24 points
   (<https://arxiv.org/abs/2605.17242>). **This is the two-window separation, and it is the part of the
   current method the evidence supports.** The ceremony around it is the part it does not.

**The failure modes to design against:** an agent declaring done early and grading itself leniently, an
agent weakening the verifier (more than one hundred weakened assertions found in the Rust rewrite),
regressions that compound, architectural drift, and the review queue becoming the new bottleneck.

**Ecobalance**, the sibling repository this method was ported from, diagnosed the same slowness on
2026-11-11 and changed what surrounds the windows, not the windows. Its measured result: 2 to 10 issues a
week before, 21 and 19 in the two weeks after, with a median of 1.1 hours per issue against 4.6 here. What
it changed is section 3. What it paid: about 178 US dollars for one wave by its own estimate, five boundary
decisions missed by a batched ruling, and nothing deployed yet, so the effect on quality is unmeasured.

## 3. What changes and what does not

**Does not change.** The closed scope. The constraints C1 to C14 and their acceptance tests. The authority
chain. The container as the source of truth for running. The rule that a window may not edit a test to make
it pass. The pull request with green required checks as the only path to `main`.

**Changes, each one a verdict in section 8.**

| Today | Proposed | What it buys |
| --- | --- | --- |
| Every task gets the full protocol | **Lanes**: the change sets the rigour (section 4) | the three-axis review and the mutant work land on the moral line and nowhere else |
| One task at a time, sequential dispatch | **Waves**: three to five task orchestrators, one worktree each, under one integrator (section 5) | throughput scales with disjoint work |
| The owner's go before each window | **One batched ruling per wave**, then dispatch without asking | the owner is consulted once per wave, on decisions, never on dispatch |
| A task spec plus an adversarial read per task | A full spec in the critical lane only; a pointer stub elsewhere | the orchestrator's own documents stop being the largest source of defects |
| One documentation round per task into `specs/log.md` | One log file per task, merged without conflict | removes the shared insertion point that makes parallel branches collide |
| A blocked open question stops the work | **A provisional default recorded as data**, flagged, revisited | building never waits on a value; only legal attestation waits |

## 4. The lanes

**Ratified 2026-12-29. The table that binds is in ADR-0008 section 4, and it is wider than the one below
on one point:** the critical lane also takes C1, C2, C3 and C9, the sync spine, which the package table of
section 7 already assumed. The table below is the proposal as it was ruled on, kept for the record.

**The change sets the lane, never the author and never the hurry.** A change that touches a critical path is
critical whatever else it does.

| Lane | What is in it | Protocol | Review | Who merges |
| --- | --- | --- | --- | --- |
| **Critical** | C4, C7, C10, C12, C13, C14; M5 metric frames; M7, M15, M16; the tile role under row-level security; user SQL under the wall; migrations on tenant-owned tables | the full two-window protocol of `specs/testing.md` section 1, unchanged | machine gates, then Canon, Spec and Craft, with mutants | the owner |
| **Standard** | product behaviour with a contract: routes, import and export, analysis, styling logic, the capability layer | two windows (the independent tester stays), a pointer-stub spec | machine gates, then one review pass; two correction rounds at most, a third means the slice is wrong | the integrator, on green |
| **Fast** | interface chrome, the design system, infra, generated contracts, documentation, chores | one window writes tests and code together | machine gates plus the end-to-end check | the integrator, on green |

Sorting the 38 packages of section 7 by lane puts 20 of them wholly in the critical lane and 3 more partly,
which is the honest limit of this proposal: **more than half of Mapsift is moral line, so lanes alone buy
less here than they bought Ecobalance.** The larger gain is the waves.

## 5. The waves

- **One integrator session** in the main checkout. It reviews by running, merges, and owns the wave's log.
- **Three task orchestrators to start, five once isolation is proven**, each in its own worktree with its
  own compose project name, database and ports.
- **Disjoint by construction.** One migration-carrying task per Django app per wave. A change to the
  operation envelope (`libs/core/schema/envelope.schema.json` and the generated `sync/envelope.py`) is a
  contract task that runs alone at the start of a wave. `apps/api/conftest.py` is a shared file and a task
  that edits it says so at pickup.
- **A wave closes on a measurement:** minutes, rounds and cost per role, and the count of findings that
  reached `main`.

## 6. Wave 0: what makes parallel work possible

Nothing in sections 4 and 5 works until these exist. Each is small and none needs the engineer.

1. **The host runs on Linux and on Windows.** Decided by the owner on 2026-12-29. What a Windows host met
   on first boot, each measured, is in `specs/log.md` under that date: unquoted hook paths, a checkout
   converted to CRLF, the executable bit, and `just` resolving `bash` to the WSL launcher from PowerShell.
2. **MAP-15 is finished and merged.** Thirty commits of the client queue, ADR-0015 included, have sat on a
   branch since 2026-11-04 owing one test-only round, and section 6.1 says exactly which.
3. **Worktree isolation in the `justfile`:** a compose project name and port offsets per worktree, because
   `infra/compose.yaml` names the project `mapsift` and two worktrees would share one database.
4. **`specs/log.md` stops being a shared insertion point:** one file per task under a log directory.
5. **An end-to-end oracle for the web client.** The browser driver is one decision away and Playwright is
   the standing recommendation; without it the fast lane has no verifier, which is the one thing the
   evidence says a fast lane cannot lack.
6. **A gate that runs only what a diff touched,** so a window in `libs/ui` does not wait on `cargo test`.
7. **Agent definitions per model tier,** so the tier is a property of the definition and not a parameter.
   **Done 2026-12-29:** `.claude/agents/window-fast.md`, pinned to Sonnet, for the single window of a
   fast-lane task; everything else stays on `window`, pinned to Opus (ADR-0008 section 4).
8. **The tracker reachable from this machine.** **Done 2026-12-29:** the owner added the local-scope Linear
   MCP and it answered, one team and 78 issues.

### 6.1 Where the work resumes, reconciled with the tracker on 2026-12-29

**The tracker and the tree agree.** Linear holds 78 issues, MAP-1 to MAP-78: 40 Done, 36 Backlog, and two
In Progress, **MAP-15 and MAP-17**, which are the two issues the stranded branch carries. Nothing is In
Review. Read through the Linear MCP by titles and statuses; **no issue body was opened.**

**The order, one task at a time until section 5's preconditions hold:**

1. **The pull request that carries this plan merges first**, and it is the owner's to merge because it
   revises the foundation. It goes first for a practical reason: the MAP-15 branch predates the host fixes,
   so on a Windows host its hooks refuse every tool call and `just contracts` fails.
2. **MAP-15's branch is rebased onto that `main`, and the rebase was rehearsed in a throwaway worktree on
   2026-12-29.** Both sides changed `CLAUDE.md`, `.claude/skills/orchestrate/SKILL.md`, `specs/index.md`
   and `specs/log.md`; the first three merge cleanly and only the log conflicts. A plain rebase stops at
   the log's tail on every commit that appends to it. With the one line `specs/log.md merge=union` in
   `.git/info/attributes` for the duration of the rebase, all thirty commits replay with no stop, and the
   result owes one tidy commit: the 2026-12-29 block sits above the branch's own lines, and the MAP-68
   line of 2026-09-25 appears twice, once as `main` has it and once as the branch corrected it. Remove the
   attribute afterwards. **Rehearsed again on 2026-12-30 against the round that carries foundation v0.21, as
   one three-way merge of the two trees rather than a replay of thirty commits, so it names the files and
   not the stops.** Eleven files are changed on both sides. Eight merge cleanly (`CLAUDE.md`,
   `specs/PRD.md`, `specs/dependencies.md`, ADR-0006, ADR-0009, ADR-0010, the `orchestrate` skill and the
   review axes' prompts) and three conflict: `specs/log.md`, which the union attribute answers,
   `specs/index.md` at the line where both sides add an ADR, and `.claude/rules/rust-core.md`. **A clean
   merge is not an agreement**, since the branch was written before the framework changed: its ADR-0015
   names Dart twice (a refused alternative, and the half that "waits on ADR-0009 section 6's trigger") and
   owes a dated note, and the docstring of its `operation-queue.spec.ts` names `ng test`. The rebase closes
   by running the read half of ADR-0016 section 10's residue check over what the branch added.
3. **MAP-15's owed round, critical lane.** The owner's ruling of 2026-11-04 on the refactor review
   authorized one test-only round of Window A before the pull request: a case that opens a store written
   under `contract_version` 1 as literal text, born green against `212e776` and red against the mutant the
   Craft axis measured (the key prefixes renamed on both sides). Then the pull request, **with MAP-15 and
   MAP-17 both in its title**, since the GitHub automation moves only the identifiers a title carries.
4. **The scaffold swap from Angular to React, MAP-79, standard lane, one task** (decided 2026-12-30; foundation
   v0.21, ADR-0016 section 10). It runs after MAP-15 merges, because that branch adds two web test files to
   the set the swap must move byte-identical, and **before any interface work**, which is why it sits ahead
   of Wave 1's fast lane. Its acceptance is the residue check ADR-0016 section 10 gives as a command, and it
   brings Playwright in for the WASM boundary case. Estimated at two to four session-days and measured at
   its close.
5. **Eight dependency pull requests, 78 to 85, are open with every check green.** The two under `apps/api`
   are merged in the fast lane, the Django security line among them (5.2.16 to 5.2.20); the `api` image
   bakes `uv.lock`, so `just build api` follows. **The six npm ones are bumps inside a lockfile the swap
   regenerates, one of them of the Angular CLI itself, and are closed at the swap rather than merged.**
6. **The rest of Wave 0**, fast lane and one at a time: items 3, 4, 6 and then 5, which the swap shrinks
   to writing the first end-to-end journey over a Playwright that is already installed.
7. **The spike of foundation OQ-25**, the binding between the Rust core and React Native, can run any time
   after MAP-15 merges and must run before package 35 opens. It is a throwaway under `specs/spikes/`.
8. **Wave 1 opens** when the four facts of ADR-0008 section 8 hold. Two do (the tracker, `gh`); two do
   not (worktree isolation, the ceiling).

## 7. The scope, as 38 work packages, and the order

Inventory taken read-only on 2026-12-29 by reading the PRD and counting files. **Nothing was run to produce
it**, so a status is what the tree shows and not what a test proves. Status: B built, P partial, A absent.

| # | Package | PRD | Status | Needs | Size | Lane | Blocked by |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Tenant wall, account tree | M1, T6.1, N2, A2 | B (tile-role half A) | none | S | critical | none |
| 2 | Session, offline credential, revocation | A1, T5.2, N6 | P | 1 | M | critical | PRD 10.6, OQ-18 |
| 3 | Server flush spine | T2.2, T2.3, M4, M8, M10, M15, N10 | P, advanced | 1 | M | critical | M4 window |
| 4 | Operation catalog completion | M9 | P (2 members) | 3 | L | critical | none |
| 5 | Client queue and store | T1.1 to T1.3, M3, M4 | A on `main`, built on the MAP-15 branch | 3, 4 | M | critical | none |
| 6 | Resync pull, WebSocket notify | T2.1, T2.2 | A | 3, 5 | M | critical | none |
| 7 | Conflict rule, golden corpus | T3.1 to T3.4, T4, M13 | A | 4, 6 | L | critical | OQ-13, OQ-8 |
| 8 | Authorship and authorization at flush | T5.1 to T5.3, T3.5 | A | 2, 3 | M | critical | OQ-18, OQ-12 |
| 9 | Upcaster, force-upgrade | T9, S9, T4.3 | P | 3 | M | critical | OQ-15 |
| 10 | Legal-weight marker, jurisdiction package | M7, M16, T3.2 | A | 3, 12 | M | critical | OQ-8, OQ-20 |
| 11 | Metric frames, authoritative metrics | M5, D8, G1 | P | 10 | M | critical | SGL ADR |
| 12 | Attribute schema | M6 | A | 4 | M | standard | object-reference ADR |
| 13 | Permissions, sharing | A3, T6.2 to T6.5 | P | 1 | L | critical | OQ-7, PRD 10.6 |
| 14 | Snapshots, restore, undo, duplicate | T3.5, D7, J3 | A | 4, 7 | M | critical | OQ-20 |
| 15 | Import | B2, M2 | A | 11, 12, 17 | L | standard (CRS path critical) | element budget |
| 16 | Export, receiving-body presets | J1 | A | 10, 11, 15 | M | standard | preset content |
| 17 | Served tile path | B4, N1 | A | 1 | M | critical | tile-server ADR, MAP-55 |
| 18 | Data sources, default imagery | B1, B3 | A | 17, 23 | M | standard | OQ-3 |
| 19 | Web map shell, map components | U6, U11, N11 | A | 29, the swap | M | fast | none |
| 20 | Editing on MapLibre, working set | D1 to D3, T3.6, M14, M11 | A | 5, 19 | L | critical | editing-library ADR, MAP-33 |
| 21 | Shared topology, online | D6 | A | 7, 20 | L | critical | OQ-1 |
| 22 | Inspect, filter, insight | E1 to E3, I1 to I3 | A | 12, 17, 19 | M | fast | none |
| 23 | Raster, imagery, indices | F2, E2, G2 | A | 17 | L | standard | OQ-3 |
| 24 | Spatial SQL | E4 | A | 17, 31 | L | critical | client SQL engine ADR |
| 25 | Styling | F1 to F4 | A | 4, 19 | M | fast | none |
| 26 | Analysis kit, promote | G2, G3 | A | 11, 23, 31 | XL | standard (authoritative half critical) | OQ-5, OQ-6 |
| 27 | Collaboration interface | H1 to H3 | A | 6, 7 | M | standard | none |
| 28 | Work output, report | J2 | A | 10, 11, 16 | L | standard | OQ-5 |
| 29 | Design system, catalog | U1 to U5, U8 to U10, U12 | A once the swap lands: the 45 Angular components are discarded and a component enters with its first consumer (ADR-0016) | the swap | L | fast | catalog ADR |
| 30 | Layout, panels, experience level | K1, K2, U7, S8 | A | 19, 29 | M | fast | PRD 10.6, 10.7 |
| 31 | Capability layer | T7, M11, N4 | A | 3, 4 | M | critical | none |
| 32 | AI agent | T8 | A | 8, 31 | L | critical | OQ-19 |
| 33 | Extensions | PRD section 3, N4 | A | 31 | XL | critical | OQ-14 |
| 34 | Desktop shell | S3 | A | the web client | M | fast | OQ-9, OQ-21 |
| 35 | Mobile field app, React Native since foundation v0.21 | S4 to S7 | A | 5, 29 | XL | standard (S5 critical) | OQ-25, OQ-17, OQ-21 |
| 36 | Operations: observability, backup, TLS | N3, N9, N10, N12 | P | none | M | fast | deployment target |
| 37 | Privacy, internationalization, accessibility | N5 to N8 | A | 29 | M | standard | OQ-16, OQ-17 |
| 38 | Generated contracts | M12 | P | none | S | fast | none |

**The order is by dependency and by risk, which is sequence and never scope.** Packages on one line of a
wave touch disjoint files and run in parallel.

- **Wave 1, the spine exit and the first map a user can open.**
  Critical: 3 (MAP-38, MAP-53, MAP-76, MAP-37, MAP-42) | 5 (MAP-77 and MAP-18, then MAP-19, MAP-16, all
  after MAP-15 merges) | 2 with the account routes of 13. Then the part of 6 the exit needs (MAP-21,
  MAP-22) and the surface that produces an element (MAP-20), in that order behind MAP-19.
  Fast, behind the scaffold swap of section 6.1: 29 tokens, then 19 | 36 infra (Redis, object storage, the tile server as compose services) | 38 (MAP-35).
  **Exit:** MAP-23 green, and a signed-in user opens a project and sees a map.
- **Wave 2, edit and collaborate.**
  Contract task first: 4. Then critical: the rest of 6 | 7 | 8 | 17 | 20 | 31. Standard: 12. Fast: 22 | 25 | 30.
  **Exit:** two users edit one project, a conflict on legal-weight geometry keeps both versions (C7).
- **Wave 3, data in, data out, analysis.**
  Critical: 10 | 11 | 13 | 14. Standard: 15 | 16 | 18 | 23 | 26 | 27 | 28.
  **Exit:** an import becomes an analysis becomes a delivered package, with authoritative metrics.
- **Wave 4, reach.**
  9 | 21 | 24 | 32 | 34 | 35 | 37, and 33 only when OQ-14 closes.
- **Wave 5, hardening.** The five measurements of PRD 10.5, a drift sweep against the canon, a security
  review, and the deployment that package 36 still lacks a target for.

## 8. The verdicts, each the owner's, all eight approved as recommended on 2026-12-29

**Where each was registered.** 1 and 2: foundation v0.20, the scope policy and section 14. 3 and 4:
ADR-0008 sections 4 and 8. 5: the foundation's reading guide to open questions; **no provisional value has
been given yet**, the mechanism is what was approved, and OQ-8 still needs the engineer. 6 and 7: the order
in section 7 and in the handoff. 8: approved as "set one before Wave 1", and **the ceiling is unset**; it is
written on the line below when the owner gives it, and no wave of more than one task opens before then
(ADR-0008 section 8).

**Spending ceiling per wave:** unset.

**One reading the owner did not rule on in so many words, recorded so it can be refused.** Verdict 2 was
approved as "the fast lane, once an end-to-end check of the web client exists". ADR-0008 section 4 applies
the condition per kind of work: the lane is open now for the toolkit, infrastructure, generated artifacts
and documentation, whose executable check is the gate itself, and closed for interface work until that
end-to-end check exists. Wave 0 is made of exactly that first kind of work.

**A second one, taken on the owner's instruction of 2026-12-29 to adapt the agents, and equally refusable.**
The fast lane's window runs on Sonnet through its own agent definition, and every critical and standard
dispatch, review axis and pre-dispatch read stays on Opus. The method was measured on Opus only, so the
lower tier is a hypothesis taken where the gate is the verifier; the first wave's close confirms it or
returns the lane to `window`. Refusing it is deleting `.claude/agents/window-fast.md`.

| # | Decision | Recommendation | Cost of yes | What would make no the right answer |
| --- | --- | --- | --- | --- |
| 1 | The foundation's scope policy says "shipping sooner is not a goal of this product" (line 45). The owner's direction of 2026-12-29 says it now is. | Revise to: delivery speed is a goal of the **process**, and is still never an argument for cutting scope or bending an invariant. A foundation revision, v0.20. | one sentence and its fan-out | the owner meant speed inside the existing rule, in which case nothing changes and lanes 2 and 3 are still open |
| 2 | Foundation section 14 says two windows "always". The fast lane is one window. | Amend section 14 to name the lanes, with two windows mandatory in critical and standard. | the independent-tester property is given up for interface chrome and infra | the end-to-end oracle of Wave 0 item 5 does not exist yet; until it does, the fast lane has no verifier and should not open |
| 3 | Waves: parallel orchestrators instead of sequential dispatch (ADR-0008 sections 4 and 8). | Yes, three to start. | money: one wave cost Ecobalance about 178 US dollars; and decisions missed by a batched ruling surface mid-wave | the owner's review time, not the agents, turns out to be the limit, which the first wave will show |
| 4 | Who merges. | The integrator merges standard and fast on green at a pinned head; the owner merges critical. | an agent is the last gate on non-critical code | any package the owner wants to read before it lands; it then moves to critical |
| 5 | Provisional defaults for blocking open questions, recorded as data in a jurisdiction package and flagged. | Yes, for OQ-3, OQ-5, OQ-7, OQ-13, OQ-15, OQ-18. **OQ-8 needs the engineer even for a provisional value.** | a provisional rule may be wrong; because it is data (M16), correcting it is a package revision and not a rewrite | a value that would be attested to a receiving body; none is before Wave 3 |
| 6 | MAP-15 first. | Yes: finish the owed round and merge before anything else. | half a day | none found |
| 7 | Desktop, mobile and extensions last. | Yes. Order is backlog and the scope is unchanged. | the cross-runtime boundary (FFI, and Dart generation until foundation v0.21 retired it for the binding of OQ-25) is met late, and it is the low-leverage axis the handoff already names | the field tablet is what the first real users need first |
| 8 | A spending ceiling per wave. | Set one before Wave 1 and measure against it at the close. | none | none |

## 9. What no agent speed removes

Each of these is a person's decision, and a wave that needs one stops at it.

- **The engineer:** OQ-8 (blocks C7 on real features, required fields, S5), OQ-5 (analysis beyond the core,
  J2), OQ-1's exit (package 21).
- **The owner or product:** OQ-3, OQ-6, OQ-7, OQ-9, OQ-13, OQ-14, OQ-15, OQ-17, OQ-18, OQ-19, OQ-21, the
  PRD 10.6 and 10.7 items, and a deployment target.
- **Legal:** OQ-12, OQ-16, OQ-20.
- **Measurement:** the three budgets of PRD N1 need the reference devices `specs/dependencies.md` does not
  name yet.

**The single highest-leverage hour in this plan is one sitting with the engineer on OQ-8 and OQ-5.**

## 10. Throughput arithmetic, which is not a commitment

Sizing the 38 packages at 3, 6, 12 and 25 issues for S, M, L and XL gives about 345 issues. At the rate
`main` held from W35 to W39, one to two a week, that is three to six years. At the rate Ecobalance measured
after its change, about twenty a week, it is about seventeen weeks. Both figures assume the decisions of
section 9 arrive on time, and **the second assumes a rate another repository reached with a smaller critical
share than this one has**. ADR-0008 section 2 drops estimates for a reason that still holds; this section
exists to show the order of magnitude of the gap and nothing finer.

## 11. What was read and what was not

**Opened by the orchestrator on 2026-12-29:** `CLAUDE.md`, `README.md`, `justfile`, `infra/compose.yaml`,
`.claude/settings.json`, `.claude/hooks/block-main-push.sh`, `.claude/skills/README.md`, the `fan-out` and
`session-handoff` skills, ADR-0008 lines 1 to 131, ADR-0001 section 3, foundation lines 36 to 47 and
section 14, `specs/session-handoff.md` sections 0 and 2 to 9, the head and tail of `specs/log.md`.

**Read by a delegated pass and not re-opened:** the PRD in full, foundation section 13, the code tree, the
Ecobalance repository, and every web source in section 2.

**Not read by anyone in this round:** `specs/testing.md` sections 2 onward, ADR-0008 section 9, the ADR
bodies other than those named, `specs/dependencies.md`, `specs/domain-questions.md`, the task specs.

**On 2026-12-30, for the React decision:** the tree was measured by `git ls-files` and line counts; the
sibling repository's ADR-0026 was read in its header, context, sections 9 and 10 and consequences, with its
manifest and its React rule; foundation sections 9.6 and 10, the PRD items the revision names, ADR-0003 and
the passages of ADR-0001, 0002, 0009 and 0010 that received notes. **Not opened:** the PRD's S and U items
in full, `specs/dependencies.md` section 3 below its headings, and any release page for a React-side
dependency, whose versions here are another repository's manifest and search summaries.

**Linear, reached late on 2026-12-29:** titles, statuses and priorities of the 78 issues, through the
Linear MCP, and section 6.1 rests on them. No issue body was opened, so the issue identifiers the wave
order names in section 7 are placed by title and by what the specs say of them. Of the MAP-15 branch, the
orchestrator read the task spec's Trace and scope and the last three lines of its `specs/log.md`; its code,
its tests and ADR-0015 were not opened.
