# ADR-0008: Development workflow and tracking

> **Status:** accepted 2026-08-05, ratified by the owner. **Amended 2026-12-29**, ruled by the owner: the
> lanes (sections 2 and 4), the batched ruling and who merges (section 4), the waves (section 8).
> **Authority:** derives from foundation v0.17 section 14 (the development method) and section 15 (decision
> log and revisions), from `specs/testing.md` section 1 (the two-window protocol, its prompt contract in 1.1
> and task sizing in 1.2), and from the `CLAUDE.md` "Process & tracking" digest. Where this ADR and the
> foundation disagree, the foundation wins. **The amendments of 2026-12-29 were read against foundation v0.20,
> its scope policy and its section 14, and against nothing else in that version.**

## Context

The method was ported from a sibling project on 2026-08-05 and adapted to this repository. Its skills were
built to inject the Decision section of a workflow ADR at dispatch, and Mapsift had no such ADR: ADR-0004
here is the sync ordering strategy, so the decision this document holds lived only in the `CLAUDE.md` digest
and in two skills, with nothing in `specs/adr/` owning it. A skill citing an authority that does not exist
injects nothing and reads as if it had, which is the exact silent-empty failure ADR-0005 section 4 teaches
the tests to distinguish.

The Linear side was already decided and recorded (`specs/log.md`, 2026-08-03): the move to a dedicated team
in the owner's personal workspace, the MAP prefix, the eight team labels, the first project created from
foundation OQ-4. This ADR ratifies those records and the working loop as one decision.

## Decision

### 1. The boundary

**git owns the contract; Linear owns execution state; the task identifier bridges them.** The contract is
the foundation, the PRD, the ADRs and the spec per task (`specs/tasks/README.md`); it changes only through a
reviewed commit. Execution state is project, milestone, issue, status, assignee and discussion; it changes
constantly and never lives in a markdown file. `MAP-<n>` is the only field in both and never carries state.
A decision is never made in a Linear comment: it goes into the foundation or an ADR before code follows it.

### 2. Issues

An issue exists only when it traces to the canon (an invariant, a foundation decision, an ADR, a PRD
requirement, or an answered open question), and the trace is cited in the issue. One issue is **one
behaviour, one requirement, one pull request**, written as an outcome; acceptance is copied from the
requirement, never invented at creation time. No estimates and no story points; priority orders and never
promises a date. A spike is its own project with its gate as the exit criterion. The assembled task lives in
git at `specs/tasks/MAP-<n>-<slug>.md`, written at pickup rather than at backlog creation.

> **Amended (2026-12-29, ruled by the owner; foundation v0.20 section 14): an issue carries a lane, and the
> lane decides what artifact carries the task.** The lane is assigned at pickup, written on the issue's first
> line and in the task spec's first line, and a doubt resolves upward. Section 4's note of the same date
> defines the three. **Critical** keeps the task spec in its full shape and the adversarial read before
> Window A (section 9, change 2). **Standard** cuts the spec to three blocks, its trace (the requirement and
> the invariants it cites), its scope fence (what is out, and the files a window may not touch), and its
> done; nothing is transcribed, so the pre-dispatch read has nothing to compare and is not run. **Fast** has
> no task spec: the issue is the contract.

### 3. The structure in Linear

The owner's **personal workspace**, one team **Mapsift** with prefix **MAP**; the isolation wall is the API
key scoped to that team, verified by `list_teams` returning only it. Projects are delivery areas with a
start and an end; milestones are their execution phases; the eight team labels (`domain`, `api`, `sync`,
`core`, `frontend`, `geo`, `infra`, `adr`) recover the cross-cutting view; cycles are off. The Linear MCP is
a **local-scope** server keyed by this working tree, never an account-level connector.

### 4. The working loop

Work runs in the **two-window protocol under an orchestrator**: `specs/testing.md` section 1 is the method,
1.1 the prompt contract, 1.2 the sizing rule, and this ADR does not restate them. The orchestrator does not
implement and dispatches sequentially; the branch is created from the Linear issue so the identifier rides
in its name; the gate runs before every commit; commits are atomic Conventional Commits in English with no
AI attribution trailer (the `dev-workflow` skill); the change reaches `main` only through a pull request
with green required checks. Status moves **from git to Linear, one direction**: a pushed branch to In
Progress, an opened pull request to In Review, a merge to Done.

> **Changed (2026-08-06, closing the divergence the MAP-7 round recorded).** The pushed-branch wire is
> deliberately not built. Moving an issue to In Progress is a **human act**, performed through the MCP at
> pickup on the owner's OK, because starting work is a decision rather than a side effect of a push. The
> letter above is corrected to: an opened pull request moves In Review, a merge moves Done, and nothing
> moves an issue into In Progress automatically. The GitHub automation stays deliberately narrow.

> **Added (2026-08-10, MAP-41): a window may be opened by the orchestrator or by the owner, and the protocol
> does not change either way.** The method has always specified the three roles, the sequence and the review,
> and never **who opens the window**. Both modes are named now because leaving it unwritten meant the manual
> one was the method rather than a mode of it.
>
> **Automatic is the default.** The orchestrator asks, and on the owner's go dispatches the window as an
> isolated subagent carrying **the identical prompt the manual mode would have produced, from the same
> source**. It reviews what comes back **by running**, and Window B is not dispatched until that review has
> happened. What isolation buys is exactly what `specs/testing.md` section 1 wants and cannot get from an
> intention: a context that returns a result rather than its reasoning.
>
> **Manual stays a named mode and is not a legacy path**, in the `orchestrate-manual` skill. What the
> automatic mode gives up is not isolation, which it gains, but **the chance to interrupt**: to watch a
> window take a wrong turn in its second minute and stop it. That is worth little once the contract is
> written and the boundaries are closed, and a great deal while the task is still being understood, which is
> the condition rather than the preference that selects it.
>
> **Three conditions, each a fact on disk rather than a judgement of the day.** A **task spec exists** with
> its boundary decisions registered, which is what makes a prompt a pointer instead of a briefing. The
> **gate runs from the orchestrator**, never from the window, which was already true and is now load-bearing.
> And the **enforcement layer exists** (MAP-40), because unattended dispatch is the first mode with no human
> between an instruction and a file, and until 2026-08-10 this repository had none.
>
> **Two harness facts a dispatch must carry, measured rather than assumed.** A subagent's injected
> `gitStatus` block was **stale**, reporting a commit one task behind the live tree, so a prompt tells the
> window to measure the tree rather than trust its own context block. And **path-scoped rules arrive on
> demand**, delivered with the `Read` that matches their glob rather than at launch, so a window that owes a
> stack rule meets it only after it opens a file in that stack. The root `CLAUDE.md` **is** inherited, so
> tier 0 survives isolation and a prompt saying it loads on its own is telling the truth.

> **Amended (2026-12-29, ruled by the owner; foundation v0.20 section 14): the protocol a task carries
> follows its risk, in three lanes, and the owner rules once per wave instead of once per window.** Measured
> that day on `main`: 196 of 309 commits were documentation, issues finished per week had fallen from 13 to
> between 1 and 2, the median issue took 4.6 hours from first commit to last and the p75 took 23.5, and
> MAP-51 landed 59 production lines against 2,736 lines of spec. The protocol was charging the moral line's
> price for work that carries none of its risk. `specs/delivery-plan.md` holds the measurement and its
> sources.
>
> | Lane | A change is in it when | It carries | Its review | Who merges |
> | --- | --- | --- | --- | --- |
> | **critical** | it touches I1 to I4 or I8 to I11 (C1 to C4, C7, C9, C10, C12 to C14), a metric frame (PRD M5), legal weight (PRD M7, M15, M16), a migration on a tenant-owned table, or anything that reads or writes under the isolation wall, the tile role and user SQL included | the whole protocol of `specs/testing.md` section 1, unchanged | the machine gates, then Canon, Spec and Craft in isolated contexts, with mutants | the owner |
> | **standard** | it is product behaviour with a contract and none of the above | the two windows and the cut-down spec of section 2 | the machine gates, then **the Spec axis of `code-review` alone**, which is the one review context that reads the diff against the requirement (section 9, change 6, is the precedent). **Two correction rounds at most**: a third means the slice was wrong and it returns to sizing | the integrator, on green |
> | **fast** | its only contract is an observable result: interface chrome, the design system, infrastructure, generated artifacts, the toolkit, documentation | **one** window writing tests and code together, with the issue as its contract | the machine gates plus the executable check of its result, and the integrator's read of the diff | the integrator, on green |
>
> **The change sets the lane, never the author and never the hurry.** A task that mixes lanes is in the
> highest one it touches, or it is split.
>
> **The fast lane opens per kind of work, when an executable check of that kind's result exists, and that
> is a fact on disk.** It is **open** for the toolkit, infrastructure, generated artifacts and documentation,
> whose check is the gate itself (`just check`, and `.claude/hooks/hooks-test.sh` for a hook). It is
> **closed for interface work** until an end-to-end check of the web client exists in the gate; until then
> interface work runs in the standard lane.
>
> **The fast lane's window runs on its own agent definition, `window-fast`, pinned to Sonnet; every other
> dispatch stays on `window`, pinned to Opus.** The tier is a property of the definition because a pin
> beats the dispatch's `model` parameter (measured 2026-08-21). **Nobody has measured the method on that
> tier**: it is taken where the gate is the verifier and nowhere else, and the close of the first wave
> (section 8, rule 6) is what confirms it or returns the lane to `window`.
>
> **One batched ruling per wave replaces the go before each window.** The integrator (section 8) opens a
> wave by reading every task in it against the canon and brings the owner each boundary decision with its
> recommendation and its cost, in one sitting. The rulings are registered in the documents that own them
> before any window of that task runs, which is the order this ADR already held. A task's orchestrator then
> dispatches its windows without asking, and asks the owner only what the batch missed. **What does not
> change inside a task:** Window B's brief is still not written before Window A's result has been reviewed
> by running, and a window still may not edit a test to make it pass.
>
> **Who merges.** A pull request in the standard or the fast lane merges on green at the head the integrator
> reviewed, after the integrator has posted its summary on the pull request, and never on a session's own
> report. A pull request in the critical lane is the owner's to merge. **An agent's approval never stands in
> for a person's**, and the integrator's own pull requests are the owner's to merge. Any task the owner
> wants to read before it lands is moved to critical, which is the whole mechanism.

### 5. Skills inject their dependencies

A skill that depends on a spec's content to function **loads it from disk at dispatch** with a `!` command
injection, never as a paraphrase and never as a bare citation the window may skip: `test` and `implement`
inject `specs/testing.md`, `code-review` injects its section 8, `linear-workflow` injects this ADR's
Decision, `orchestrate` injects the measured tree and the handoff's section 0. A copy of a spec inside a
skill is a second copy outside the fan-out, and a citation without injection is a contract the window can
fail to read. Heavy canon (the foundation, the PRD) stays by reference, opened per cited section.

### 6. A crossing change is one pull request

A change spanning the api and the web (a serializer, the regenerated schema, the regenerated types, the
consumer) is one commit, one pull request, one CI run, in the one repository ADR-0001 section 1 defines.
Drift between the sides is prevented by generation plus the freshness gate, not detected by a schedule.

### 7. What is deliberately not adopted

**No webhook bridge that turns an issue assignment into an autonomous run opening a pull request.** It
collapses the two windows into one pass, which is the failure the protocol exists to prevent. The gate for
reconsidering: a mechanical, fully specified backlog whose tests already exist, and a quality gate with a
track record. Until both hold, agents read issues, comment and move state through the MCP, and nothing else.

> **Scoped (2026-08-10, MAP-41), because the closing sentence was read as forbidding something this refusal
> never argued against.** What is refused is the **bridge**: an assignment becoming a run that opens a pull
> request with nobody in the loop, and the stated reason is that it **collapses the two windows into one
> pass**. **Orchestrated dispatch does not collapse them, it isolates them**, which is the property the
> protocol exists to buy, and the orchestrator's review still sits between Window A and Window B. So the
> refusal stands exactly as written for the bridge, and section 4's addition of the same date covers
> dispatch. The distinction to hold: this section refuses **an issue reaching a pull request unattended**;
> it does not refuse **a window running in a context of its own**.

### 8. Parallel work

Independent issues run in independent git worktrees, so two lines of work never share a checkout or a
branch. The `worktree-commit-merge` skill is the exit path; `main` is never merged locally.

> **Amended (2026-12-29, ruled by the owner; foundation v0.20 section 14): work runs in waves.** Section 4
> said the orchestrator "dispatches sequentially", and that sentence now holds **inside a task** and no
> longer **across tasks**. Seven rules.
>
> 1. **One integrator, in the main checkout.** It plans the wave, takes the batched ruling (section 4),
>    reviews each pull request by running, merges what is its to merge, and is the single writer of
>    `specs/session-handoff.md` section 0. It edits no code: a finding goes back to the session that owns the
>    branch.
> 2. **One orchestrator per task, each in a git worktree of its own**, running the whole loop of its lane.
>    **Three to start, five once a wave of three has closed with no finding reaching `main`.**
> 3. **A worktree owns its own stack.** Its compose project, its database and its published ports are its
>    own, because a gate that writes into another task's database measures nothing.
> 4. **A wave is a set of tasks on disjoint files, and three things the file list does not show.** One
>    migration-carrying task per Django app in flight. A change to the operation envelope
>    (`libs/core/schema/envelope.schema.json` and the generated `apps/api/mapsift/sync/envelope.py`) runs
>    alone, at the start of a wave. And a task that edits `apps/api/conftest.py` says so at pickup, with at
>    most one such task per wave.
> 5. **No two branches insert at the same point of the canon.** Until the shared tails are removed, a task
>    branch does not write to `specs/log.md` or `specs/index.md`: its orchestrator hands the lines to the
>    integrator, which writes them at the merge.
> 6. **A wave closes on a measurement**, recorded in `specs/log.md`: minutes, review rounds and cost per
>    role, and the count of findings that reached `main`. A projection rests on that record and on nothing
>    else.
> 7. **A wave has a spending ceiling, set by the owner before it opens**, and the close measures against it.
>
> **A wave of more than one task is closed until four facts are on disk or on the machine**, each checked by
> the integrator at its boot rather than assumed: the `justfile` gives a worktree its own compose project
> and ports (rule 3; `infra/compose.yaml` names the project `mapsift` today, so two worktrees would share
> one database); the tracker answers from the machine in use; `gh` is authenticated, since the integrator
> merges through it; and the ceiling of rule 7 is written in `specs/delivery-plan.md`. **Until then the loop
> is one task at a time, and the lanes of section 4 apply to it already.**
>
> **This does not reopen section 7.** What that section refuses is an issue reaching a pull request with
> nobody in the loop. A wave is opened by the owner's ruling, and every pull request in it passes the
> integrator's review by running before it merges.

### 9. The orchestrator's artifacts have no gate, so four things replace the missing one

**Added 2026-08-14, at MAP-14, from a count rather than from an impression.** Every round since MAP-10 has
produced at least one **blocking** review finding in a document the orchestrator owned, and two rounds
produced nothing else: `specs/log.md` records "every blocking finding of that task's four review rounds was
the orchestrator's" at MAP-12 and "both in documents the orchestrator owned" at MAP-13. Seven instances in
seven rounds is a process defect and not a run of bad luck.

**The diagnosis, and it is structural.** Sorted by artifact rather than by lesson, the seven collapse into
two surfaces. **Four sit in the two blocks of a task spec that transcribe instead of pointing**, its
Acceptance (a copy of the requirement) and its Evidence (a transcription of a measurement); `tasks/README.md`
opens with "it cites and never restates" and then designates exactly those two as exceptions, so the defects
live in the only part of the file where they are possible. **Three sit in a fan-out**, where the artifact is
a claim that a sweep covered its targets.

**Why this role and not the windows.** Every artifact a window produces is falsifiable by a machine: `ruff`,
`mypy --strict`, `pytest`, `lint-imports`, the freshness gates and the three hooks all read code. **Nothing
reads a task spec, an ADR or a fan-out sweep**, so the orchestrator is the only role in the loop operating
with no red-or-green signal, and it is the role producing the findings. The role is also the only one that
**compresses**: a window produces, an orchestrator reduces five documents to one, and every lossy operation
is a claim about what it dropped that nothing in the loop compares against the source.

**Why no further prose rule was written, which is the load-bearing half.** "A sentence about a set has to be
re-read against the set" was already written down after MAP-12 and was violated again at MAP-14 by the
orchestrator that had read it. The `fan-out` skill already prescribes both greps and already names the
second as the one people skip, and it was skipped three times in the session that quoted it. **The prose
layer is saturated on both surfaces**, and `.claude/skills/README.md` already carries the law that decides
this: a prompt instruction is a request, a hook or a gate is enforcement.

So, six changes, each removing a surface or moving a discovery rather than asking for more care. The fourth,
fifth and sixth were all added on 2026-08-17 by the surfaces they name, none of which had been counted when
the first three were written; the sixth is about the cost of the machinery rather than about a defect.

1. **A task spec's Acceptance block is a delta, never a copy.** It cites the requirement by identifier and
   lists **only what this task does differently**: what is split, what has no runtime here, what is deferred,
   each with its reason. The window reads the criteria from the PRD, where they are law. Under a copy the
   orchestrator must reproduce N clauses and any omission is invisible; under a delta **there is nothing to
   omit**, because the full set is never transcribed. It is also shorter, and it restores that file's own
   first rule. **This does not change the Linear issue**, whose acceptance stays copied from the requirement
   (section 2): an issue is read standalone in a tracker by a human, a task spec is read beside the canon.
2. **The task spec is adversarially reviewed before Window A, not after.** The Spec axis already reads it,
   but only once a window has consumed it, and `specs/testing.md` section 1.1 tells that window handed-over
   evidence is not its to question, so **a spec defect rides through by construction** and surfaces a full
   window later. That late discovery is the correction round this section exists to stop. One pass over the
   spec alone, with the requirement open, before the dispatch.
3. **A fan-out reports the commands it ran, never that it swept.** This project's oldest rule is that a
   state claim is written with the command that verified it, and it had never been applied to the fan-out's
   own completeness claim. The sweep pastes its greps and their hit counts.
4. **Before writing into a target, grep that target for the content, never only for the anchor** (added
   2026-08-17; the mechanical form is in the `fan-out` skill). **A third surface, found by the first three
   catching it.** The pre-dispatch read of change 2 fired for the first time and its blocking findings were
   caused by the orchestrator that had just written the step: two edits matched a unique, valid `Edit`
   anchor and each inserted a block that already existed further down the same file **in a corrected form**,
   so both were superseded content and both were reverted. **The false assurance is specific and worth
   naming: `Edit` proves its `old_string` is unique and proves nothing about the text being added.** The
   case it guards is **your own earlier work in the same session**, which no existing rule covered: the
   canon rule forbids answering from memory about the canon, and the verification rule targets another
   agent's report, while a long session makes the orchestrator's own output a source to re-read rather than
   a memory to cite.
5. **A fan-out sweeps `apps/` and `libs/`, and a count is re-read against its set every time the set is
   touched** (added 2026-08-17; the mechanical form is in the `fan-out` skill). **Two holes, one round.**
   The skill's target table and both its verification greps covered the canon documents and `docs/`, a
   directory that does not exist in this repository, and never covered code. **Code is a fan-out target by
   this canon's own requirement rather than by tolerance:** `CLAUDE.md` tells a comment to cite the decision
   and let the document hold the reasoning, and `specs/testing.md` section 6 requires a test to name its
   requirement, so a docstring is a citation that goes stale exactly like a document and nothing was
   looking. And the same round produced the second hole in its own fix: a count corrected to three was made
   false an hour later **by the same session adding a fourth note to the section it counted**, which is
   MAP-13's recorded lesson that a verdict refined later needs its own sweep, met again because a completed
   sweep leaves the memory of having swept. **The sharper statement the three misses of that session share:
   a fan-out reaches the decision being closed and misses the facts the decision changed in passing**, which
   is why the trigger is now the set being touched rather than the decision being closed.
6. **A correction round that touches no production file closes with the Spec axis alone** (added
   2026-08-17). The three axes stay the rule for any round that changes production code, and nothing about
   their independence is reconsidered. **What changed is a measurement, not an opinion.** Across MAP-14 the
   axes over implementation found two blocking defects in ordinary traffic, a binding that never reached the
   record Django writes about a response and a carrier the dedup loop overwrote, both of which would have
   shipped. The axes over **test-only** correction rounds found stale docstring counts and a missing
   idempotent create, at three full runs each, and **the Spec axis is the one that found both blocking
   defects of the task**. A correction round also creates prose defects at close to the rate it repairs
   them, measured: the round that existed to remove four stale counts left a new false one behind in the
   same file. **The cap that comes with it, so this does not become a licence to stop caring:** after a
   round's second pass, an advisory that is prose only is recorded in `specs/log.md` and does not gate the
   merge. A requirement met with green gates is not held hostage to docstring accuracy, and the accuracy is
   still written down where the next reader meets it.

**What this costs:** one subagent pass per task before Window A, and a fan-out report that is longer than a
sentence. **What it does not buy:** anything on the two surfaces a machine could have checked instead, and
the residual is named rather than hidden. A gate comparing an Acceptance block against the PRD was
considered and refused: the PRD's acceptance lines are semicolon-separated prose rather than structure, so
the parser would be brittle, and a brittle gate is one people switch off (section 5's rule about a guard
wider than its rule, in `.claude/skills/README.md`).

## Consequences

The `linear-workflow` and `dev-workflow` skills are the enforceable restatements of this decision and inject
or cite it rather than deciding; where a skill and this ADR disagree, the ADR wins, and where this ADR and
the foundation disagree, the foundation wins. The port's residue rule is recorded with this ADR's creation:
a fan-out after adapting borrowed material sweeps for **state claims** (repository layout, stack names,
invariant ranges, version numbers), not only for the donor's name, because a false state claim executes
while a wrong name merely offends.
