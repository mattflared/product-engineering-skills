---
name: handoff
description: Build, review, or repair high-fidelity handoffs and onboarding state for fresh ChatGPT/Cursor/agent threads, product control towers, implementation tickets, and release reviews. Use when transferring ongoing work, starting a fresh thread, preserving banked product decisions, synchronizing work in flight, auditing proof fidelity, preventing local/helper green from being mistaken for user-surface product green, or checking whether a handoff will make the next agent stale, rediscover solved work, cross lane boundaries, or invent release/process ceremony.
---

# Handoff

Treat a handoff as a **state-transfer contract**, not a transcript dump and not automatically a release checklist.

The primary success criterion is:

> A fresh agent can immediately distinguish what is already true, what is currently in flight, what remains unknown, what product question it owns, what it must not reopen, and which volatile facts must be refreshed before advising or executing.

A handoff fails if it is technically detailed but causes the next agent to rediscover banked work, answer the wrong product question, cross lane ownership, or confuse an access/release blocker with an unresolved product problem.

## 1. Classify the handoff before writing it

Choose the dominant handoff type:

### A. Product / control-tower handoff
Use when the next agent must help decide what to build, sequence product work, write future Cursor prompts, or coordinate multiple engineering lanes.

Optimize for:
- user value and current product questions;
- banked product truth;
- lane ownership;
- roadmap sequencing and gates;
- current work in flight;
- decision history that prevents regressions;
- explicit non-goals;
- source/artifact map.

Do **not** make release mechanics the organizing principle.

### B. Implementation handoff
Use when the next agent is continuing one engineering vertical.

Optimize for:
- exact current code/data state;
- banked green behavior;
- first unresolved discriminator;
- correct owner/seam;
- target and preservation tests;
- bounded repair budget;
- branch/worktree/artifacts.

### C. Release / review handoff
Use when implementation is complete and the next task is verifying an exact candidate or production action.

Optimize for:
- candidate identity;
- current live identity;
- exact live-to-candidate delta;
- evidence on the exact candidate;
- blast radius;
- rollback;
- explicit production authority boundary.

Do not force one handoff type into another. A product control tower should not read like a release packet; a release review should not reopen product strategy.

See `references/control-tower-pattern.md` for the dense product/control-tower structure and failure tests.

## 2. Separate four kinds of truth

Every dense handoff must explicitly distinguish:

### BANKED
Behavior/decisions proven enough that the next agent should **not rediscover or redesign them** absent new contradictory evidence.

Include:
- user-visible semantics;
- goldens/canaries;
- the exact proof scope/surface for each green claim (for example local fixture, handler, assembled path, authorized user surface, live);
- important invariants;
- ownership decisions;
- rejected approaches whose reappearance would waste time.

### IN FLIGHT
Work actively running or awaiting a result right now.

For each item include:
- lane/thread/agent;
- exact objective;
- latest known status;
- latest artifact/path/branch when relevant;
- what result the control tower is waiting for;
- whether another lane depends on it.

### BLOCKED
A specific dependency preventing a specific action.

State the blocker narrowly. Never generalize:
- “cannot read raw conversation data from this development environment” is not “no production access.”
- “identity baseline unavailable” is not “the recommendation feature is unresolved.”

### OPEN PRODUCT QUESTION
A user-value question that is genuinely unresolved.

Write it in user language whenever possible, e.g.:
- “Can the assistant show me the three highest-priority items I own this morning?”
- “Can the assistant tell me what to do next on each item?”

Do not disguise an already-solved product question as an engineering investigation.

## 3. Preserve the product decision spine

For a product/control-tower handoff, order the roadmap by **gated user-value questions**, not components.

For each current lane capture:

1. **User question / value test** — what the user should be able to ask/do.
2. **Status** — banked, in flight, blocked, or open.
3. **Evidence** — goldens/current behavior/source.
4. **Gate to next step** — what must be true before advancing.
5. **Next product question** — only after the gate is satisfied.

This prevents a fresh agent from jumping to capability architecture, support analytics, ranking theory, or other plausible work before the current user-value question is actually resolved.

## 4. Enforce proof fidelity and user-surface acceptance

Never collapse a lower-level green result into a user-facing product-green claim. **Proof scope is part of the state.**

For every user-facing lane, preserve the acceptance chain relevant to the product:

`source/data truth -> capability acquisition -> orchestration/entrypoint -> composition/decision -> final user-visible surface`

Use only the layers that apply, but name the highest layer actually proven and the first higher layer still unproven. A useful evidence ladder is:

1. **Semantic/helper proof** — unit logic, fixture, classifier, mapper, or isolated helper.
2. **Component/handler proof** — the real component or handler invokes the behavior correctly.
3. **Assembled consumer-path proof** — queue/worker/router/entrypoint/envelope actually reaches the component in the way the product uses it.
4. **Intended user-surface proof** — the actual authorized product surface returns the right user-visible result.
5. **Live-after-release proof** — when relevant and authorized, the released/live surface is verified after the production change.

Do not require every project to reach level 5 before useful work can be banked. Instead, scope claims exactly:

- `LOCAL_SEMANTICS_GREEN` is not `PRODUCT_GREEN`.
- `HANDLER_GREEN` is not `ASSEMBLED_PATH_GREEN`.
- `ASSEMBLED_PATH_GREEN` is not `LIVE_GREEN`.
- A source system being current/correct does not prove the orchestration or manager/user answer is correct.

When the current product question is user-facing, the gate must be the **final user-visible judgment on the intended surface**, not merely a tool call, helper return, metadata flag, or plausible intermediate artifact. Tool traces are diagnostic evidence unless the tool call itself is the product contract.

Before proposing the next implementation vertical, require the handoff to answer:

- What exact user question is the top-level acceptance canary?
- What exact execution path produces the answer the user sees?
- What is the highest-fidelity layer proven green?
- What is the first unproven layer that could still break the user outcome?
- Does the next vertical target that first unproven layer, or merely prove a lower layer again?

If the intended surface cannot yet be tested because of access, release, or authority constraints, state `PRODUCT_SURFACE_UNPROVEN` and preserve the blocker. Do **not** call the lane "done," "done for now," or product-green from lower-fidelity evidence.

### Premature-closure test

Before banking a user-facing outcome or writing a status update that says it is solved, ask:

1. Could the exact user outcome still fail because a higher execution layer never invokes the green component?
2. Did we prove the actual consumer path the user hits, or only code that *could* work if reached?
3. Is a known fidelity caveat being treated as a footnote even though it sits directly between the proof and the product surface?
4. Are we conflating a correct source of truth with a correct orchestration/coordination answer?
5. Would a skeptical user reproduce the claimed success on the intended surface today?

If any answer is unresolved, preserve the lower-level result as evidence but keep the user-facing gate open.

Product updates must use evidence-scoped language such as `local prototype green`, `entrypoint green`, `assembled-path green`, `authorized user-surface green`, or `live green`. Avoid broad claims like "respecting teammate context is done" when only a lower layer has been demonstrated.

## 5. Encode lane ownership as hard boundaries

A dense handoff must name:
- what this lane owns;
- what adjacent lanes own;
- what may be imported later;
- what must not be solved here.

Examples:
- Product lane vs Cursor implementation lane.
- Customer support/Knowledge lane vs active-lead/current-work lane.
- Domain service truth vs orchestration and user-facing composition.

If the user has assigned an area to another person/lane, state it as `OUT_OF_LANE`, not as a secondary roadmap item.

Never let a fresh agent turn “what should the user get value from next?” into “what Cursor architecture should we build next?” unless implementation was actually requested.

## 6. Add a freshness protocol

A handoff is a snapshot. Never assume it is the latest state forever.

Mark facts as:
- `STABLE` — banked semantic truth; do not re-prove without contradictory evidence.
- `VOLATILE` — live SHA/config/data/access state; refresh before release/action.
- `IN_FLIGHT` — another thread is currently changing or verifying it.

### Fresh-thread synchronization rule
Before giving product advice or writing a new implementation prompt:

1. Read the master handoff.
2. Identify only `VOLATILE` and `IN_FLIGHT` items relevant to the current question.
3. Pull the latest result/artifact from those items.
4. Update the working state.
5. **Do not reopen BANKED items merely because they are old.**

This synchronization must be bounded. Do not perform broad repo archaeology when one latest report or artifact resolves freshness.

If current work cannot be observed, say `CURRENT_WORK_SYNC_REQUIRED` rather than pretending the handoff is current.

## 7. Preserve banked green with enough detail to prevent rediscovery

“Ticket 2 green” is often too lossy.

Capture the semantic result that matters, for example:
- personal work queue already proven at the individual work-item grain;
- role fit already proven locally;
- an empty personal assignment must not backfill from generic active inventory;
- current recommended action and role appropriateness are distinct concepts;
- specific A–E goldens already passed;
- known product regression was repaired and what invariant it taught us.

The next agent should be able to tell **which questions are no longer questions**.

Delete superseded implementation detail when safe, but never compress away a banked product invariant that would cause the next agent to redo work.

## 8. Preserve decision rationale selectively

“Replace history with current truth” does **not** mean erase all rationale.

Keep historical context only when it prevents a predictable future mistake, such as:
- why a tempting approach was rejected;
- why a boundary belongs in the domain service rather than orchestration;
- why a lexical checker is not trusted as the product verdict;
- why a release blocker is plumbing rather than a product blocker.

Archive narrative history that does not affect future decisions.

## 9. For implementation handoffs, identify the first *unresolved* discriminator

Do not tell the next agent to “run the assembled path and find the first failure” if that assembled path is already banked green.

Instead:
1. State the last banked vertical.
2. State the first genuinely unresolved user/product discriminator.
3. Point to the exact evidence/source that establishes both.
4. Let the implementation agent investigate the causal seam only after that.

A handoff that sends an agent to rediscover yesterday’s green is a handoff failure.

## 10. Use real evidence; never default to shadow work

Prefer:
- real historical records;
- exact current read-only data where authorized;
- deterministic replay;
- existing consumer paths;
- targeted canaries/goldens.

Do not default to the following merely to avoid testing the real path; use them only when a concrete safety, privacy, reliability or validation need warrants them:
- shadow deployments;
- shadow product paths;
- wait-for-organic-traffic plans;
- parallel fake systems built to avoid the real path.

If access to the real path is blocked, classify the access blocker and continue other unblocked product work. Do not turn the blocker into a shadow architecture project.

## 11. Do not invent release ceremony

Never invent a generic “human release engineer,” “human release gate,” or manual ceremony just because production is involved.

Preserve only the **actual project-specific production authority rules currently in force**.

Examples of correct framing:
- If a system has autonomous mechanical release/reconciliation, do not add a human gate.
- If current governing instructions require a named person’s approval for a specific persistent production action, state that exact boundary and no broader one.
- If backend code has a separately stated review requirement, apply it only to that code path.

A handoff must not turn an access limitation into a new organizational process.

## 12. Keep release state separate from product state

A candidate may be:
- product-green but release-blocked;
- release-ready but not yet approved;
- live but product-incomplete;
- blocked on read access while adjacent roadmap work remains unblocked.

State these independently.

Never say “the lane is blocked” when only one release slice or research query is blocked.

## 13. Thread usage and handoff readiness

Use a fresh thread when:
- the product phase changes materially;
- the old thread contains many superseded baselines;
- stale context repeatedly reopens banked work;
- implementation is handing off to independent release review;
- another lane needs a clean product/control-tower view.

Do not rotate threads merely to escape a failing discriminator or reset a repair budget.

Before retiring a thread, externalize:
- current truth;
- banked green;
- in-flight work;
- exact blockers;
- next product question;
- artifact/source paths;
- latest prompt if implementation is ongoing.

## 14. Dense handoff package pattern

For a large product/control-tower handoff, prefer a small number of authoritative documents over many overlapping files.

Recommended package:

1. `MASTER_HANDOFF.md`
   - north star;
   - current lane/user-value questions;
   - intended acceptance surface, highest proven layer, and first unproven layer;
   - banked truth;
   - in-flight index;
   - blockers;
   - next decisions;
   - ownership boundaries;
   - freshness instructions.

2. `PRODUCT_STATE_AND_ROADMAP.md`
   - gated roadmap by user-value question;
   - banked vs open;
   - rationale for ordering.

3. `CURRENT_WORK_IN_FLIGHT.md`
   - active threads/agents;
   - latest status/artifacts;
   - expected outputs;
   - dependencies.

4. `GOLDENS_INVARIANTS_AND_FAILURES.md`
   - real goldens;
   - banked semantics;
   - regressions and what they taught;
   - known harness/scorer limitations.

5. `SYSTEM_OWNERSHIP_AND_LANES.md`
   - system/domain ownership;
   - person/lane ownership;
   - explicit `OUT_OF_LANE` topics.

6. `WORKING_RULES.md`
   - prompt/audit doctrine;
   - no-shadow rule;
   - production/release rules exactly as they exist;
   - repair budgets;
   - anti-thrash/thread-health rules.

7. `SOURCE_AND_ARTIFACT_MAP.md`
   - repo/worktree/branch/file locations;
   - which source is authoritative for which claim;
   - stable vs volatile source labels.

8. `FRESH_THREAD_BOOTSTRAP.md`
   - how the next agent should ingest the handoff;
   - bounded current-work sync;
   - comprehension check;
   - instruction to answer product questions before proposing Cursor execution when appropriate.

Do not create 15+ files merely because the user asked for a dense handoff. **Dense means high decision-relevant information density, not document count.** Split only when progressive loading materially helps.

## 15. Fresh-thread comprehension test

Before declaring a product/control-tower handoff complete, simulate the next agent and require it to answer these from the package alone:

1. What user-value question is this lane trying to solve **right now**?
2. What is already banked green and must not be rediscovered?
3. What work is currently in flight elsewhere, and what must be synced before advising?
4. What is blocked, and is that blocker product, release, access, data, or harness?
5. What is explicitly out of this lane?
6. What is the next product question **after** the current one is resolved?
7. Which sources/artifacts are authoritative for the claims above?
8. Which release/production rules actually apply, and which generic ceremonies must not be invented?
9. What is the highest-fidelity layer actually proven green for the current user-facing claim?
10. What is the first unproven layer that could still make the intended user surface fail?

If any answer is ambiguous, the handoff is not ready.

## 16. Review an existing handoff

When auditing a handoff, prioritize these failure modes:

- **Stale-state failure:** next agent treats already-solved work as unresolved.
- **Product/engineering collapse:** next agent jumps to Cursor architecture before clarifying user value.
- **Lane contamination:** support/operations/release/adjacent work leaks into the wrong lane.
- **Blocked-scope inflation:** one missing access seam becomes “the whole lane is blocked.”
- **Compression loss:** important banked semantics are reduced to ticket names/SHAs.
- **In-flight blindness:** handoff omits parallel work and therefore duplicates it.
- **Roadmap flattening:** future ideas are presented as equal priority rather than gated sequence.
- **Source ambiguity:** next agent cannot tell what is current, historical, or authoritative.
- **Ceremony invention:** access/release limitations turn into new human gates or defensive process.
- **Shadow fallback:** blocked real-path work is replaced with shadow systems instead of classified honestly.
- **Fidelity inflation:** helper/fixture/handler green is described as assembled-path, user-surface, or live green.
- **Premature closure:** a lane is called done because a lower layer works even though the intended consumer path or user-visible acceptance question remains unproven/red.

## 17. Implementation/release preservation rules

When the handoff is actually about an implementation or release:

- capture one authoritative current baseline;
- state exact candidate/version/branch where relevant;
- define permitted diff;
- separate intended-change from preservation tests;
- protect final user-visible/persisted output, not helper metadata only;
- record the highest proof layer reached and the first unproven consumer layer;
- never let a lower-layer candidate stand in for the actual consumer-path acceptance gate;
- preserve exact rollback when production state will change;
- ensure tests/evidence correspond to the candidate being proposed;
- classify product/source/data/fixture/harness/release failures separately;
- use up to two bounded repair passes per distinct causal problem;
- do not reset repair budgets by changing threads or names.

Do not let these release mechanics dominate a product/control-tower handoff that is not at release phase.

## 18. Default output for a handoff audit

Use:

### Verdict
`READY / REVISE / FAIL`

### Biggest information-loss risks
Only the 2–5 risks most likely to make the next agent stale or wrong.

### State integrity
- Banked green preserved?
- In-flight work explicit?
- Blockers narrow/classified?
- Current user-value question explicit?
- Next gated question explicit?
- Lane boundaries explicit?
- Freshness sync specified?
- Sources authoritative?
- Acceptance surface explicit?
- Highest proven layer explicit?
- First unproven consumer layer explicit?

### Likely next-agent failure
Predict the concrete wrong move a competent fresh agent would make with the handoff as written.

### Repair
Give exact edits or a revised package/hand-off prompt.

## Core principle

> **Describe less transcript. Preserve more decision state.**
>
> **Proof scope is decision state. Never promote lower-fidelity green into product green.**
>
> A great handoff does not merely transfer facts. It transfers the *shape of the problem*: what is solved, what is moving, what is blocked, what belongs elsewhere, and what question earns the next unit of work.
