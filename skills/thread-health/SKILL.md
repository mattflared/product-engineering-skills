---
name: thread-health
description: Assess whether an AI/Cursor/agent conversation should continue in the same thread or rotate to a fresh one, especially during long engineering, product, eval, debugging, control-tower, and release workflows. Use when the user asks about thread health, context/token burn, same-thread vs new-thread decisions, stale or overloaded conversations, handoff timing, context compression, or whether an agent is thrashing because too much historical state is in one thread. Produce a decisive recommendation and, when rotating, a compact handoff that preserves current truth without dragging forward obsolete history.
---

# Thread Health

Treat a thread as a temporary execution workspace, not the durable project memory.

Optimize for **minimum relevant context with no loss of current truth**. Do not favor long continuity or fresh threads by default.

## Assess the thread

Classify the thread as one of:

- **HEALTHY** — one coherent objective; current state is obvious; recent context materially helps the next action.
- **AGING** — useful continuity remains, but superseded states, long logs, old hypotheses, or repeated recaps are accumulating.
- **ROTATE_NOW** — the objective/phase has materially changed, or old context is actively causing confusion, reopened work, duplicated investigation, or oversized prompts needed to override history.

Base the classification on semantic coherence, not message count.

## Prefer the same thread when

Continue when most of these are true:

- the product objective is unchanged;
- the agent is working the same causal problem or tightly related problems;
- the thread contains evidence needed for the current discriminator;
- bounded repair passes are still in progress;
- the agent is not reopening banked-green work without new evidence;
- current truth is not competing with multiple obsolete baselines;
- a fresh agent would have to rediscover significant local state to make the next decision.

Do not rotate merely because a test failed, the thread is long, or one repair pass is needed.

## Prefer a fresh thread when

Recommend rotation when one or more high-signal conditions apply:

1. **Phase boundary** — a coherent vertical is banked and the next task is materially different. Examples: implementation -> release hardening; router infrastructure -> top-five real support intents.
2. **Different product question or owner** — the new work belongs to a different lane, system, or decision surface.
3. **Superseded-state burden** — the thread contains many old candidates, architectures, catalogs, manifests, or baselines and only the newest matters.
4. **Context-induced mistakes** — the agent cites obsolete state, proposes rejected approaches, reopens solved work, or needs repeated instructions to ignore earlier context.
5. **Repeated reconstruction** — substantial turns are spent recapping or reconciling what is currently true instead of executing the next discriminator.
6. **Release handoff** — implementation is complete and exact-candidate/reconciliation/release work should be isolated from exploratory engineering context.
7. **New vertical after banked infrastructure** — existing infrastructure becomes preservation evidence while a new user-visible product outcome becomes the roadmap.

Do not rotate merely to escape a failing discriminator, manufacture a clean slate, or reset a repair budget.

## Preserve causal continuity

Repair budgets follow the **root problem**, not the conversation.

A fresh thread does not make the same failure a new problem. Carry forward:

- the causal classification;
- repair passes already used;
- exact failing discriminator;
- banked-green evidence relevant to that problem.

## Evaluate token/context economics correctly

A fresh thread can reduce context processing because later turns no longer carry large amounts of obsolete conversation history. This often improves both cost efficiency and attention quality.

Do not claim a guaranteed billing percentage or exact savings. Provider caching, model pricing, and agent implementation can change the billing effect.

A fresh thread is only efficient if it starts from a good compressed handoff. Avoid:

`fresh thread -> reread whole repo -> reconstruct history -> repeat experiments`

Prefer:

`bank current truth -> compact handoff -> start at next unresolved discriminator`

If continuity would prevent expensive rediscovery, keeping the current thread may be cheaper even when it is long.

## Detect thrashing versus legitimate continuity

Do not call a thread unhealthy merely because it contains multiple tests or retries.

Legitimate continuation follows:

`one hypothesis -> one probe -> one decision`

Thrashing signals include:

- rerunning until stochastic wording happens to satisfy a scorer;
- reopening banked-green areas without new evidence;
- repeatedly inspecting the same files without a new hypothesis;
- creating a broader suite instead of resolving a targeted failure;
- changing product behavior to satisfy a brittle harness;
- repeatedly overriding old thread assumptions with giant corrective prompts.

When a single new probe would still materially distinguish hypotheses, let it finish before rotating unless the context itself is causing errors.

## Bank state before rotation

Do not recommend a fresh thread until the useful state can survive outside the conversation.

Require a compact handoff containing:

1. **Current truth** — exact candidate/version, branch/worktree when relevant, local vs live state.
2. **Banked evidence** — only goldens/canaries relevant to the next task.
3. **Next product question** — one plain-English outcome or failure class.
4. **Permitted diff** — what may change.
5. **Preservation contract** — what must remain green.
6. **Known seams** — files, tools, endpoints, fixtures, or artifacts the next agent should reuse rather than rediscover.
7. **Unresolved discriminator** — exact failing test/evidence and causal status.
8. **Repair-budget state** — passes already used for any carried-forward root problem.
9. **Release/safety boundary** — preserve all project-specific production authority and approval rules.

Describe less history. Encode more invariants.

## Recommend a model/thread combination only when asked

Thread choice and model choice are separate decisions.

- Prefer the same model when continuity and instruction-following are good.
- Change model only when the task itself benefits from a different capability or the current model is demonstrably failing.
- Do not use a new model merely because the thread is rotating.
- Do not use a fresh thread as an excuse to restart already-completed investigation.

## Default response format

When asked whether to keep or rotate a thread, answer decisively:

### Recommendation
`SAME THREAD` or `NEW THREAD`

### Health
`HEALTHY`, `AGING`, or `ROTATE_NOW`

### Why
Give the 2-4 highest-leverage reasons, tied to the actual work in flight.

### Token/context effect
State whether rotation is likely to reduce irrelevant context, while noting that exact billing savings are not guaranteed.

### Carry forward
List only the state the next thread needs.

### Leave behind
Identify obsolete history, logs, superseded candidates, or already-banked investigation that should not be pasted forward.

If the user wants to rotate, draft the compact handoff directly.

## Control-tower guidance

When defining thread-health policy for another control tower, require it to track:

- current thread objective;
- model;
- phase the thread started for;
- health: `HEALTHY / AGING / ROTATE_NOW`;
- one-sentence reason;
- if rotating, handoff path and exact next discriminator.

The control tower should proactively recommend rotation when context becomes a liability instead of waiting for the operator to notice token burn or confusion.
