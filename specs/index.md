# Mapsift specs index

A one-line catalog of the documents in `specs/`. Read the document itself for its content; this index only
says what each is and where it lives. It is a convenience, not an authority.

## The ID namespaces

Every prefix used across the canon, so a newcomer does not have to derive the map by reading everything.

| Prefix | Lives in | What it is |
|---|---|---|
| **I1 to I11** | foundation section 11 | invariants, each with the scar of the bug it prevents |
| **OQ-1 to OQ-25** | foundation section 13 | open questions, deliberately not answered |
| **C1 to C14** | `CLAUDE.md` | the enforceable constraints, one per invariant, each with a pass/fail test |
| **A to K** | PRD section 1 | Layer 1 capability families (access, map and import, schema, editing, inspect, styling, analysis, collaboration, insight, output, workspace) |
| **AR1 to AR5** | PRD section 2 | anti-requirements, behaviours deliberately rejected |
| **T1 to T9** | PRD section 5 | Layer 2, transversal system behaviours |
| **M1 to M16** | PRD section 6 | Layer 3, the data model and the contracts |
| **S1 to S10** | PRD section 7 | Layer 4, surfaces and platform |
| **N1 to N12** | PRD section 8 | non-functional requirements |
| **U1 to U12** | PRD section 9 | the design system |
| **ADR-NNNN** | `adr/` | code-shape decisions, kept current and edited with dated change notes |
| **MAP-NNN** | `tasks/` | the spec-per-task an implementing window reads, one file per Linear issue that needs one |
| **SP-N** | `spikes/` | risk spikes, throwaway code and a surviving ADR |
| **MC-01 to MC-05** | `market-reserarch.md` | market codes standing in for competitor names |
| **FAM-xx, REQ-xx, Z.x, DEV-A/B/C** | `market-reserarch.md` | the reverse-engineered competitor catalog those codes index |

A bare "section N" always means the foundation unless it is written as "PRD section N" or names another document.

---

- **`mapsift-foundation.md`** — the constitution and single source of truth: the what and the why, the
  invariants (I1 to I11, each with a scar), and the open-question log (OQ-1 to OQ-25). Every other document
  derives from it and must not contradict it.
- **`PRD.md`** — the product requirements, one layer above code (the how). Derives from the foundation; turns
  closed decisions into pass/fail requirements and marks open questions as gaps. Drafted: Layer 1 (native
  capability floor), the anti-requirements, the extension catalog, Layer 2 (transversal system behaviors,
  T1 to T9), Layer 3 (data model and contracts, M1 to M16), Layer 4 (surfaces and platform, S1 to S10), the
  non-functional requirements (N1 to N12), and the design system (U1 to U12). The prose is complete; section 10
  is the document's own gap list (decisions, artifacts, and measurements).
- **`tasks/`** — the spec-per-task the authority chain ends at, one file per Linear issue that needs one, named
  by its issue ID. It **assembles and cites** what the foundation, the PRD and the ADRs already decided into the
  one contract two windows read, and it decides nothing of its own; where it disagrees with a document it cites,
  the cited document wins. Not every issue needs one: it earns its place when the requirements an implementer
  must hold at once are spread across several documents. On disk:
  - **`tasks/README.md`** — the shape of one of these files and the two rules that make it worth having: it
    cites and never restates, and it is written at pickup rather than at backlog creation, because task specs
    written twenty at a time go stale before anybody reads them. **The first rule stopped having exceptions on
    2026-08-14** (ADR-0008 section 9): the Acceptance block is the **delta** rather than a copy of the
    requirement, because four of the seven blocking findings recorded against an orchestrator-owned document
    sat in the two blocks this file had exempted from its own first rule.
  - **`tasks/MAP-3-account-tree.md`** — the first product code in the repository: the five entities of M1, the
    tenant identifier, and the ADR-0005 wall in the same migration, with the split between what window A tests
    and what window B implements written out.
  - **`tasks/MAP-5-layers-and-features.md`** — the layer and the feature as persisted shapes, with the storage
    class that decides whether a feature enters the operation queue at all (M2), the geometry in the M5 storage
    frame, and both tables inside the same wall. It scopes the slice explicitly (the attribute schema, the
    legal-weight marker, style and import provenance are each deferred with the owner that holds them) and
    carries the two things reading the code found: `Project` lacks the `UNIQUE (tenant_id, id)` a composite
    reference needs, and `django.contrib.gis` is absent from `INSTALLED_APPS` while the engine is already the
    PostGIS backend.
  - **`tasks/MAP-7-operation-envelope.md`** — the envelope of M8 as a generated cross-language contract, with
    the acceptance split between what a Rust test can pin and what only the generated Python and TypeScript
    forms can, and the ADR-0009 section 5 guard rules carried as part of the task's acceptance.
  - **`tasks/MAP-8-operation-catalog.md`** — the closed operation catalog of M9 and the one target path per
    operation, whose review turned the type-to-target-kind pairing from a metadata reading into structural
    contract and sharpened M9's acceptance in the process.
  - **`tasks/MAP-9-version-axes.md`** — the five version axes of M10 as five types rather than five field
    names, and the per-project version reaching code for the first time. Its evidence block is the worked
    example of the rule this folder's README states: a handed-over measurement was generalized past the
    configuration it was taken in, and the block was rewritten mid-task rather than left to be believed.
  - **`tasks/MAP-10-transactional-flush.md`** — the first server-side write path: a batch of client
    operations persisted as an append-only log inside the wall, with the projection, the version allocation,
    the dedup, the contiguity and the atomicity assertion each deferred to the issue that owns them. Its
    boundary block is the worked example of the rule that a task spec cites rather than restates, and of the
    rule that a task spec may not invent an acceptance clause the requirement it cites does not carry: the
    atomicity clause it added to T2.2 was struck on 2026-08-10 and moved to MAP-11, where a failure can
    actually reach it. Its evidence block carries the probe that proved the generated envelope types bind as
    a django-ninja body.
  - **`tasks/MAP-11-per-project-version.md`** — the server-owned key that orders what MAP-10 appends,
    allocated in one statement and taken last, with the four boundary decisions of its pickup pointing at the
    ADR sections that hold them rather than restating any. Its evidence block is the worked example of the
    rule that a spec hands over what cost a measurement and **says so when nothing was measured**: the
    instrument for making the allocation fail after the append is named as Window A's to choose, precisely so
    it is not mistaken for handed-over knowledge. Its acceptance carries the correction MAP-10 earned, naming
    T2.2's *requirement sentence* rather than T2.2's acceptance list as the upstream of the atomicity clause.
  - **`tasks/MAP-12-dedup-and-echoed-cursor.md`** — the server's memory of how far each installation got,
    and the first response body this API carries. Its out-of-scope block is where two halves of M4 left for
    named issues rather than being built at half strength, and its acceptance carries the rule that a clause
    with no runtime for half of it is **split and said so**, not quietly shortened. **Its boundary block is
    the worked example of the opposite lesson**, earned at its own review: two of the pickup's decisions were
    defective, one recorded only in the tracker and one that contradicted M10 in the same pass that edited
    it, and both were found by a reader who had not written them.
  - **`tasks/MAP-13-contiguity-and-the-typed-resend.md`** — the rule that closes the last silent-loss shape on
    the flush path: a stream is applied only in contiguous order, and a hole is asked for back rather than
    skipped. Its boundary block is where a decision the issue itself had collapsed was taken apart again, the
    gap and the absent cursor being one comparison and two remedies, and its evidence block is the worked
    example of handing over a **fact** about the suite while refusing to hand over the conclusion, which is
    the correction MAP-12's review earned.
  - **`tasks/MAP-14-correlation-keys-on-the-flush-path.md`** — the log path created rather than extended, and
    the flush's decisions put on it so one operation identifier from a report reaches what the server decided.
    Its boundary block is the shortest in this folder because **ADR-0011 was written first**, which is the
    fan-out rule working as intended rather than an omission. Two things it does deliberately: it **splits the
    acceptance** where N9's per-background-task half has no runtime, Celery being uninstalled, rather than
    shortening the clause; and its evidence block hands over the MAP-45 rollback measurement **while refusing
    to hand over the conclusion**, because whether a record survives a rolled-back transaction is a property
    of the path this task builds and nobody has measured it.
  - **`tasks/MAP-43-two-connection-harness.md`** — the suite's first second database connection, and the
    cursor's backwards guard witnessed under a real race rather than read. The first task in this folder
    to write a **new** case that is **green against `main` from its first run** (MAP-45 repointed an
    existing one), because the guard it witnesses already exists, so red is defined against a mutant and
    the exit is a run the orchestrator performs; its evidence
    block is a research round transcribed as **readings, dated and sourced**, with the one presence it could
    not verify named as such, and it hands over the fact that shapes the harness (a Python signal cannot reach
    a thread blocked in `execute`, only the server can) while leaving the sequencing mechanism to the window.
  - **`tasks/MAP-45-the-unwitnessed-claim-and-the-copied-status.md`** — the two corrections MAP-13's
    post-merge review left, run as one pass over one package. The first file here to cover **two** issues,
    under the batching allowance of `specs/testing.md` section 1.2, and its evidence block is the worked
    example of a handed-over reading **labelled as a reading and then refuted by the window it was handed
    to**, which is the whole purpose of the label. *Reworded 2026-08-14, in the round that produced the
    refutation, where this line still advertised the lesson the rewrite had retired; found by a review axis
    and not by the fan-out that rewrote the block.*
  - **`tasks/MAP-47-project-and-workspace-creation.md`** — the first sanctioned path that creates a workspace
    and a project, published as two services in `accounts` under the client-minted identifier and inside the
    wall, after a pickup measurement showed the fixture was the only writer of **both** rows and not only of
    the project the issue named. Its boundary block points at a research round (canon plus four external
    sweeps) whose findings are in `specs/log.md` under 2026-08-18, and its acceptance names the half of C4
    that has no principal on this path and stays at the route.
  - **`tasks/MAP-39-the-project-claim-on-the-flush-path.md`** — the flush route made to refuse a project the
    verified tenant does not hold, the hole one level below C4 that the wall does not close because the wall
    keys on the tenant. Its pickup put the check inside the binding rather than ahead of it, because `Project`
    is tenant-owned and an unbound read answers with nothing, and ADR-0010 decision 6 gained the addition of
    2026-08-20 for the same reason. *Registered 2026-08-20, at MAP-46's round; it had been on disk unlisted
    since its own merge, which is the gap this line closes.*
  - **`tasks/MAP-46-the-cursor-a-refused-flush-must-not-have-advanced.md`** — the second of the two writes a
    refusal must not leave behind, after the append MAP-45 witnessed. The first spec here whose instrument
    could not simply be repointed from its twin: the flush **reads** the cursor to detect the gap, so the
    empty-recording shape does not transfer, and a reader that separates the writes was measured into
    existence rather than assumed. Its fourth boundary decision was closed **after** the first review round,
    when the new instrument was measured to permit a false green of its own.
  - **`tasks/MAP-27-login-membership-policy.md`** — the login question answered without a hole in the wall,
    the single deliberate exception ADR-0005 section 8 names, `FOR SELECT` only.
  - **`tasks/MAP-34-authenticated-request-seam.md`** — the principal on a request and the tenant claim
    verified against it, opened after a review found the first write path had no source for its tenant but
    the request body. Its evidence block carries the probe that shows Django's default test client hiding the
    CSRF check, and its out-of-scope block is deliberately long, because a missing line in a sibling's is what
    caused the round it exists to fix.
  - **`tasks/MAP-59-the-index-key-columns-one-gate-reads-wrong.md`** — one reading of an index's key columns
    for every catalogue gate, published as a helper because two hand-rolled joins failing the same way are one
    defect with two copies rather than two fixes. It converts four call sites and not the two that are unsafe
    today, on the argument that each of the other two is safe for a reason a later edit removes without anyone
    noticing. Runs **before** MAP-51, which consumes the helper, so that round's window does not publish it as
    a side effect. Its own Window B is the worked example of a window **declining to convert a fifth call site
    and asking instead**, which corrected this file's count from five to four.
  - **`tasks/MAP-51-the-container-scoped-spatial-read.md`** — the round that turns ADR-0013's refusal into
    something the tree can express: the container btrees the ADR rests on, the published selector whose
    container argument is required, and decision 5's two cases over both. **The most corrected file in this
    folder, and each correction is dated in it.** Its first version sized the migration from an index shape the
    ADR has since retracted; its Acceptance then ratified two cases that were measured passing on a schema
    violating the property they exist to prove; and a third pass called a regression guard red. **Every one of
    the three was found by a reader who had not written it**, twice by the pre-dispatch read and once by a
    research round, which is the argument for both mechanisms in one file.
  - **`tasks/MAP-64-layer-creation-path.md`** — the sanctioned path that creates a layer, inside the wall and
    under the identifier the client minted, so the flush, the web client and the fixtures stand on a service
    instead of building the row by hand. It publishes the path and moves nothing onto it: its first caller is
    MAP-65's. Its Out of scope block is where **both refusals a layer's declarations make** are handed to
    MAP-66 by name, the two pure rules being already on disk with no caller, and its Trace carries a
    correction dated 2026-08-28 in which the requirement line credited M1 with a layer's project while the
    Acceptance credited M1 with the isolation clause alone; M2's Shape was the upstream and the Acceptance was
    the half that was right.
  - **`tasks/MAP-65-projection-at-the-flush.md`** — the centre of ADR-0012 reaching code: the flush stops
    producing only a log and starts leaving the current state behind it, in the same transaction. Its
    Acceptance is the folder's cleanest worked example of the delta rule in **three** directions at once, one
    per failure the rule exists to catch: a clause **split** because two of its qualifiers have no runtime
    (M15's legal-weight and attributed halves, owned by OQ-8, MAP-53 and MAP-37), a clause **removed** because
    it is already green and belongs to a different table (M15's grant, witnessed by five cases in
    `test_append_only_log.py`), and a requirement cited at its **requirement sentence** rather than its
    acceptance list (T2.2, the correction MAP-10 earned). It also carries the first behaviour in this folder
    with **no upstream PRD criterion at all**, the unknown-layer refusal, which exists because the projection
    write makes a constraint reachable that was inert before it, and says so rather than inventing one.
  - **`tasks/MAP-72-per-operation-verdict.md`** — the flush stops refusing whole batches for what one client
    authored: the unknown-layer refusal becomes a verdict on its own operation, kept on the log, with the
    cursor passing it. The first spec in this folder written **after** its round's canon was already closed,
    read against the foundation and corrected, so its Boundary block points at seven decisions that all
    predate it. Its Acceptance is a delta of five bullets and **lost one and gained one**: a bullet claiming the
    resend-dedup clause had no upstream criterion was struck at the pre-dispatch read, which found that
    clause in PRD M10's own Acceptance, added there hours earlier by the same fan-out. That is the third
    finding in this folder's history against a claim the orchestrator made about a set.
  - **`tasks/MAP-66-layer-declaration-refusals.md`** — the two refusals a layer's declarations make, its
    storage class and its geometry family, wired onto the flush as verdicts on one operation rather than on
    the batch. **The first file here written twice**: its first pickup built both as whole-batch refusals,
    whose final review found them stalling an append-only stream against I2, which is what opened MAP-72.
    The second pickup, after MAP-72 merged, replaced the file rather than amending it, keeps the first
    branch as evidence rather than rebasing it, and retires one Acceptance reading the first version
    carried: that the server's log never holds an operation naming a served layer.
  - **`tasks/MAP-68-address-verdicts.md`** — the flush judges each operation against the feature it names, so
    nothing re-files, re-creates or conjures a feature, and an operation the log already decided changes
    nothing. The second file here to cover **two** issues (MAP-68 and MAP-74), and the first whose Evidence
    measures what the suite already authors against the new rules with a **non-behavioural instrument**
    rather than a grep. Its pickup carries a recommendation of the orchestrator's reversed within the hour
    and the one exception to T6.5 the owner accepted in consequence, owned by MAP-75.
- **`spikes/`** — the plan for each risk spike: the question it answers, the harness, the pass/fail exit criteria,
  and what it delivers. Spike code is throwaway; what survives is the ADR and the numbers. On disk:
  - **`spikes/SP-1-postgres-ordered-sync.md`** — **closed 2026-07-31.** Answered foundation OQ-10 and the
    resync-cursor hole it exposed in PRD M10, in two stages (the database ordering strategy first, with a negative
    control that had to catch the known sequence trap, then the protocol loop under deliberate chaos). The plan
    stays on disk so a reader can check that what ran is what was planned; the decision lives in ADR-0004.
  - **`spikes/map-50-projection-strategy/`** — not a spike plan but the **experiment** behind ADR-0012: the
    parameterised fixture, the compared queries, the known-wrong variant and the negative control that grades
    it. Kept because a decision resting on a measurement should be re-runnable, which SP-1's throwaway-harness
    rule covers for the code and not for the result; ADR-0004 promised result files that exist nowhere, and
    MAP-54 is where that gap is settled for the canon rather than per ADR. **Its `sweep.sh` invokes
    `sweep_index.sql` and `sweep_shape.sql`, neither of which is in the directory** (found 2026-08-25 by the
    round that built the MAP-51 experiment against it as a precedent), so the sweep half cannot be run as
    committed while the headline comparison, which goes through `run.sh`, can. That belongs to MAP-54.
  - **`spikes/map-51-spatial-read-under-the-policy/`** — the experiment behind ADR-0013, kept for the same
    reason: the fixture, the sweep, the leak probe, the covering-index and vertex-limit probes, and the
    nearest-neighbour probe that found the ordering-path exception. Two things it has that the MAP-50 one does
    not, both earned at review. A **committed baseline** of 252 cells carrying buffers, index entries, plan
    shape and the index condition per cell, so a fresh run is graded by `report.py check` rather than against
    prose; keeping the condition per cell is what makes the checker notice a plan that stopped building it out
    of `uuid_eq`, which is the security property the ADR rests on. And a **fixture guard**: the result key is
    not unique across fixture generations, sixteen cells of the round's own pre-v2 files collide with this
    baseline while describing a fixture five times smaller, so `check` compares the largest prefix first and
    refuses with exit 2 rather than reporting sixteen differences that are the wrong fixture.
    **It gained `version-and-order/` on 2026-08-25**, the sweep that corrected the ADR's own condition 2: the
    same fixture and the same queries run against PostgreSQL **17.11** and **18.6** and against three index
    shapes, 28 cells each. It is what establishes that the security half of decision 2 is version-independent
    while its performance half was not, that the buried container key depended on PostgreSQL 18's nbtree skip
    scan, and that the skip pays nothing once a tenant holds a few hundred projects.
- **`testing.md`** — the canonical method document: Red/Green/Refactor in two clean-context windows, behaviour over
  implementation, the decision-versus-effect split that makes it possible, the kinds of test in this project
  (including the shared cross-runtime golden corpus and why measurements are not CI gates), where tests live,
  and the traceability rule from a requirement ID to a test. **Section 1.1 is the contract every window brief
  satisfies**, and since 2026-08-14 also the rule that the task spec is read against its requirement **before**
  Window A rather than after, because a window is told not to question handed-over evidence and a spec defect
  therefore rides through by construction. **1.2 is why sizing the slice is a first-class step** rather than
  something discovered afterwards. Read before writing any test or any code.
- **`dependencies.md`** — the dependency survey: the canonical home for external-dependency versions and for the
  particularity of each one that bites, serving the external-dependency rule. Distinguishes a **ratified choice**
  from a **pinned version** (only a lockfile pins), carries a verification date on every claim, and ends with the
  dependency-gated ADR agenda.
- **`data-and-tooling-references.md`** — the reference catalog for the test corpus (data sources, formats,
  CRS, fixtures) and for per-tool expected behavior (the analysis tools' canonical docs and the CRS rule). A
  reference, not a test plan; the test plan points here.
- **`domain-questions.md`** *(internal, kept out of version control since 2026-08-01, like the market research)* — the questions whose owner is the domain authority rather than software engineering, each one blocking a decision the canon deliberately left open (OQ-8, OQ-5, OQ-1's exit criterion, OQ-11, OQ-12, OQ-20, and the PRD J2 acceptance). Written to be answered asynchronously: every item carries what is **verified** with its source, the **proposal** the software side offers for confirmation or correction, and what is explicitly **not pinned**, so nobody confirms something the software side invented. It asks and decides nothing; the answers close their OQs by the normal fan-out. **It is the one document in `specs/` written in Brazilian Portuguese, and the exception is written rather than assumed** in its own header: the reader is the Brazilian specialist, the norms it cites are in Portuguese, and round-tripping terms like "área de uso consolidado" through English introduces error in the document that arms legal weight. The answers enter the canon in English. It also carries **section V, the verification of the answer round against primary sources**, which is where a claim is graded before it is allowed into the canon; one input failed that grading and did not enter.
- **`session-handoff.md`** *(internal, kept out of version control since 2026-08-01)* — bootstraps a fresh clean-context session with the working context that lives
  outside the foundation and PRD: the method, the empirical base, the settled objections, the governance
  discipline, the Linear workflow, and the .claude inheritance discipline. Section 0 is the live state, updated
  each window.
- **`log.md`** — a grep-able derived index of what the canon has closed and learned, one line per entry, in
  the entry types and the format **its own header states** rather than any list kept here. Not a source of
  truth; the foundation's changelog is. *Reworded 2026-08-14, where this line enumerated the changelog plus
  the closed decisions and therefore described two of the four types in use, the same staleness the file's
  header carried; a pointer is what stops it recurring.*
- **`delivery-plan.md`** — the plan the owner ruled on 2026-12-29, and **not where its decisions live**: the
  measured throughput of the loop, the research on agent-driven delivery read against it, the PRD scope as 38
  work packages with their status, dependencies, lane and blocker, the wave order, and the eight verdicts with
  the document each was registered in (foundation v0.20, ADR-0008). It also holds the per-wave spending
  ceiling, which is unset. Below the ADRs in authority.
- **`market-reserarch.md`** — the internal market-research document that defines the MC-xx codes the specs use
  in place of competitor names. Internal by nature and kept out of version control (the on-disk filename
  carries the historical misspelling `reserarch`, referenced as-is by the foundation and CLAUDE.md).
- **`adr/`** — code-shape decisions in Context/Decision/Consequences form, numbered `NNNN-kebab-title.md`. An
  ADR is kept current: a changed decision is edited in place with a dated note of what changed and why
  (convention revised 2026-08-05 in ADR-0001). On disk:
  - **`adr/0001-architecture-baseline.md`** — the immutable baseline the scaffold is created from: the repository
    layout by unit of deploy, the language roles, containerised from the first commit, configuration and secrets,
    generated contracts, the CI gates, test placement, and the explicit list of what must not be scaffolded yet
    with the gate that unlocks each. It states the ADR conventions, being the first one.
  - **`adr/0002-code-layout-and-generation.md`** — code shape inside a stack: CLI-first generation in every
    stack, the Angular component file layout with its bounded inline exception (**superseded 2026-12-30 by
    ADR-0016**, with the Angular clause of sections 1 and 4), the countable folder-split
    threshold, naming from the installed schematic, and the three-level split between the ADR (the decision),
    the path-scoped `.claude/rules/*.md` (the enforcement), and a per-stack `CLAUDE.md` (operational residue,
    after the scaffold). **Section 5 gained a fourth mechanism on 2026-08-10**, `.claude/hooks/`, which
    refuses a tool call and therefore outranks the three that are only read, with the three rules that keep
    one alive: a committed suite that trips it, a pattern no wider than its rule, and a stated guarantee
    rather than the one the author wishes it gave.
  - **`adr/0003-angular-project-conventions.md`** — the Angular decisions that are Mapsift's own rather than the
    official style guide restated: every feature route lazy loaded, signal-based data access as the default with
    `HttpClient` as the exception, one forms API per surface with an interim no-mixing rule, and library imports
    from the barrel only. Draws the line between citing an external authority and taking a decision.
    **Superseded whole on 2026-12-30 by ADR-0016** and kept as the record of what the Angular tree followed.
  - **`adr/0004-sync-ordering-strategy.md`** — the ordering strategy the SP-1 spike decided: the per-project
    version, chosen on failure mode rather than throughput, with the two engineering rules that are part of the
    decision (allocate the whole range in one statement, take the allocation last), the eliminated candidates and
    why, and the two conditions that would bring the rejected one back. Delivers the spike's exit and the fifth
    version axis PRD M10 had declared missing.
  - **`adr/0005-tenant-isolation-and-the-tile-session.md`** — the I4 wall as it is actually built: row-level
    security with per-tenant views rejected, four unprivileged roles with `BYPASSRLS` granted to none, the
    tenant bound transaction-scoped and parameterised through a guarded cast, composite keys closing the
    referential-integrity channel that no policy closes, and the contract any tile server must satisfy to
    carry a verified tenant into its own database session. Its defeat conditions were measured against
    PostgreSQL 18.4 rather than argued, and the measurements are in the ADR.
  - **`adr/0006-client-generated-identifier-variant.md`** — the client-minted identifier is a random 128-bit
    value rather than a time-ordered one, decided on a measurement that inverted the expected trade: the index
    locality a time-ordered identifier buys is contingent on the device clock being right, and with a fifth of
    the rows minted on a skewed clock the index came out 2.45 times the well-behaved ordered one and roughly
    twice the random one. Also records that a time-ordered identifier is not opaque, since PostgreSQL reads
    its creation instant back out, which M3 forbids and N9's logging path would carry everywhere.
  - **`adr/0007-api-layout-and-the-dependency-direction.md`** — where a file goes in `apps/api` and what it may
    import: one application package `mapsift/` with a subpackage per domain and never per layer, `config/` never
    holding domain code, the per-package file roles (`rules.py` pure, `selectors.py` reads, `services.py` writes,
    `capabilities.py` the published surface, one django-ninja `api.py`), the tier direction enforced by an
    `import-linter` contract rather than by a reviewer, and the home a named capability gets before the first one
    exists. Fires the trigger ADR-0002 section 5 named for itself.
  - **`adr/0008-development-workflow-and-tracking.md`** — the working method as one decision: git owns the
    contract and Linear owns execution state bridged by the task identifier, what may become an issue and what
    one issue is, the personal-workspace team structure with its labels, the two-window protocol under an
    orchestrator with sequential dispatch inside a task (the method itself stays in `specs/testing.md` section 1),
    **and since 2026-12-29 the three lanes that set how much of it a task carries, the batched ruling per wave,
    who merges, and the waves of parallel task orchestrators with the four facts that open them**, the rule
    that a skill injects the spec it depends on, the one-pull-request rule for crossing changes, the refusal
    of autonomous issue-to-pull-request automation with its reopening gate, and worktrees for parallel work.
    **Section 4 gained the two dispatch modes on 2026-08-10** and section 7 was scoped rather than reversed
    in the same pass: it refuses an issue reaching a pull request unattended, and never a window running in a
    context of its own.
  - **`adr/0009-type-generation-toolchain.md`** — the envelope contract's generation toolchain, decided after
    a verification round refuted two survey assumptions: Rust is the single source; schemars pinned to JSON
    Schema 2020-12 emits the schema; datamodel-code-generator generates the Pydantic v2 model with its native
    check as the CI freshness gate; tsify lands the named TypeScript in the wasm-pack pkg with ts-rs into
    `libs/contracts` as the recorded exit path; the OpenAPI side references the core-generated type and never
    redeclares it; the mobile half stays open on the `apps/mobile` trigger, Rust to Dart until 2026-12-30 and
    since then the binding between the core and React Native (foundation OQ-25).
  - **`adr/0010-the-authenticated-request.md`** — the authenticated request as one decision: Django's session
    with CSRF on, over a **same-origin premise recorded as a requirement while what satisfies it in production
    stays open**, the CSRF names left as Django's with the web client adapting because CSRF is a browser
    concern only, the mechanism confined to one swappable point with the bearer-token exit triggered by the
    first non-browser client, and the tenant read from the envelope and **verified** against the principal
    rather than trusted or duplicated. Its measurements are the reason it exists: a suite using Django's
    default test client goes green while the real browser POST is refused.
  - **`adr/0011-the-logging-path.md`** — the log path as one decision, taken at the first code that logs
    rather than at the deferred observability backend, because it is the half of N9 that cannot be
    retrofitted: the standard library with a JSON formatter, the correlation keys bound once per context and
    never passed by a caller, redaction as a **closed allowlist on the root handler** so it holds for Django's
    own records, one record per decision rather than per operation, and the probe paths exempt. **Section 4
    also carries the wire vocabulary as a closed set** (added 2026-08-14, after a review found the field and
    event names fixed by a test suite and by no document, which is a contract MAP-37, MAP-38 and MAP-39 read
    to add their own decisions). It reverses
    the dependency survey's own leaning and carries the reason: `django-structlog` requires `django-ipware`
    and binds the client address by default, which is the data the requirement exists to keep out.
  - **`adr/0012-the-operation-log-projection-strategy.md`** — how the current state the application reads is
    materialized from the append-only log, and where the applied server half is stored. Closes the
    materialization half of M15's `Open / ADR` (its retention half is OQ-20 and stays open) on the number
    foundation section 10 demands before a materialised projection may be built at all: a maintained
    current-state table, with replay on read rejected at 96 times in its best correct form. **The first ADR
    here whose own research figures were refuted by the probe sent to reproduce them**, each having been
    measured with the isolation policy bypassed or against a log shaped differently from this one, which is
    why the experiment is kept beside it rather than described. It also says twice what it does *not* fix:
    M15's reproducibility clause does not discriminate between the two strategies, and the projection read
    takes no spatial index under the policy (MAP-51). *That second one was closed on 2026-08-25 by ADR-0013
    and is narrower than this line said: an unqualified read takes none, a container-scoped one does.*
  - **`adr/0013-the-spatial-read-under-the-isolation-policy.md`** — the first decision in this canon that is a
    **refusal** at length: no PostGIS predicate is marked `LEAKPROOF` by this product, on any connection and
    through any path, and the container-scoped spatial read is the sanctioned shape instead. Row security will
    not take a non-`leakproof` qual as an index condition, so a bounding-box read under the wall takes no
    spatial index; naming a layer, a layer set or a project as well as the tenant builds the condition out of
    `uuid_eq` alone, visits **zero entries belonging to a tenant the reader cannot see**, and costs 0.035
    buffers per prefix row independent of the box. It carries the four conditions the result depends on, says
    which have an owner and which do not, and points at foundation section 6's tiling gate rather than closing
    it. Extends ADR-0005 decision 5 and corrects that ADR's own Consequences note of 2026-08-21.
  - **`adr/0014-the-per-operation-verdict-at-the-flush.md`** — the flush stops being all-or-nothing about what
    it accepts: a refusal that judges what a client authored falls on that one operation, which is recorded on
    the append-only log with its verdict and its reason and never dropped, while the rest of the batch applies
    and the per-client cursor passes it. Opened because a whole-batch refusal meets an append-only queue and
    M10's contiguity and stalls that installation's stream permanently, which is the divergence I2 forbids,
    found at MAP-66's final review and reproduced. It carries the criterion separating a batch refusal from an
    operation verdict, the rename of the echoed cursor to the last-**decided** mutation number, and the
    research that made the cursor's move evidence rather than preference: Replicache, Zero, PowerSync and
    ElectricSQL all advance past a refused mutation and **none of them keeps it**, so the retention is
    Mapsift's own and stricter than the pattern the foundation cites. Extends ADR-0010 decision 6 (whose third
    reason it moves out of the stream set), ADR-0004 decision 4, ADR-0011 section 4 and ADR-0012 decision 3.
  - **`adr/0016-the-web-runs-react.md`** — the interface's framework, reversed on 2026-12-30 under foundation
    v0.21: the web and the desktop run React on Vite, client-rendered, with shadcn/ui over Base UI copied into
    `libs/ui` and owned as `@mapsift/ui`, TanStack Router and TanStack Query over a `fetch` wrapper this
    system writes. A component enters the library with its first consumer, the map owns its instance in a
    ref, and client logic never settles in React (C11). Its section 9 fixes what the web may not assume about
    the React Native surface, which is its own ADR behind foundation OQ-25, and its **section 10 is the path
    from the Angular tree on disk**: what is registered now, what the in-place scaffold swap rewrites or
    deletes, and the residue check that is the swap's acceptance. Supersedes ADR-0003 and ADR-0002 section 2;
    amends ADR-0001, ADR-0006, ADR-0009 section 6 and ADR-0010 decisions 2 and 3. The number 0015 belongs to the
    client queue's record contract, which is on its own branch until that pull request merges.
