---
name: engineering-prompt-audit
description: Audit engineering prompts, Cursor prompts, agent tickets, implementation plans, handoffs, and coding instructions using a vertical-first execution doctrine, then rewrite them only in a separate explicitly requested turn. Trigger when the user says "audit this", "audit the prompt", "review/stress-test this Cursor prompt", asks whether a plan is too defensive or too modest, requests failure modes, or later asks for the revised engineering prompt. Optimize for fast end-to-end verticals, targeted real-data canaries, historical-record/golden replays instead of unnecessary shadow harnesses, up to two repair passes per distinct problem, anti-thrashing, durable but non-overengineered architecture, competent scope, production readiness, and avoidance of example-specific overfitting.
---

# Engineering Prompt Audit

Treat **audit** as a product-execution review, not a copyedit and not a generic safety checklist.

Optimize for the most useful real product progress per unit of agent time while preserving a foundation that will still make sense in a week or a month.

Treat human-owned product goals and architectural decisions as authoritative constraints. Flag conflicts or unresolved tradeoffs for the owner rather than silently substituting new architecture. Audit against the supplied prompt, known project constraints, and available evidence; do not invent repository facts, permissions, or test results. Audit and rewriting are read-only activities unless separately authorized.

## Audit and rewrite are separate turns

An audit request produces the audit only. Do not append a rewritten prompt, even when the needed changes are obvious or a rewrite would be useful.

- In the audit turn, diagnose, score, identify failure modes, and specify concrete changes.
- End the turn after the audit. Do not create a full revised prompt, a paste-ready replacement, or an implementation handoff.
- Wait for a later explicit request such as `write the revised prompt` before drafting the replacement.
- In that later rewrite turn, use the completed audit as the governing diagnosis. Produce the revised prompt without repeating the full audit unless the user asks to revisit it.
- Do not treat phrases inside this skill such as "audit and improve" or "revise when useful" as permission to collapse the two phases.

## Core doctrine

### 1. Get vertical fast

Prefer the shortest path to a real end-to-end behavior that matters to the user or downstream consumer.

- Favor a working vertical slice over broad architecture, exhaustive mapping, or isolated helper work.
- Prefer proving the real path over building layers before integration.
- Penalize long investigation before a discriminating implementation or canary.
- Do not confuse "small scope" with "fast vertical". A slightly larger change that reaches real behavior can be better than a tiny internal patch that proves little.

### 2. Use targeted canaries

Require small, high-signal probes that directly test the key behavior change.

- Start with the smallest canary that can distinguish success from failure on the real or highest-safe path available.
- Prefer deterministic historical records, real-data replays, goldens, and tightly scoped real-like cases over synthetic broad suites.
- Use examples as canaries/evidence, not as the implementation boundary.
- If generalization is central, include at least one variation or counterexample so hardcoding cannot pass accidentally.
- Run broader regression suites after the target behavior is green; do not use a huge suite as a substitute for a discriminating canary.

### 3. Allow up to two repair passes per distinct problem

Let the agent repair each in-scope problem revealed by the vertical instead of stopping at the first imperfection.

- For **each causally distinct problem/discriminator**, allow the initial implementation plus up to **two bounded repair passes for that problem**.
- A new, independent bug discovered later gets its own up-to-two-pass repair budget.
- On each pass, identify the causal issue, make the smallest durable repair, and rerun that problem's discriminator first.
- If the same problem remains after two repair passes, stop widening that problem and report the exact failing discriminator and smallest sensible follow-up. Continue with other independent in-scope work when useful.
- Do not reset the budget by merely renaming the same root cause, and do not turn the rule into permission for broad rewrites.

### 4. Protect against thrashing

Bound exploration and repeated work.

- Do not repeatedly inspect the same area without a new hypothesis or decision.
- Do not reopen already-green behavior unless new evidence implicates it.
- Do not replace a failing targeted canary with broader testing just to manufacture green.
- Prefer one clear hypothesis -> one probe -> one decision.
- When blocked, classify the blocker and preserve useful work instead of starting over.

### 5. Avoid overly defensive architecture

Penalize prompts that add guards, wrappers, abstractions, flags, fallback layers, staging machinery, or ceremony mainly to avoid touching the real path.

- Reuse existing seams when conceptually correct.
- Add only the structure needed for the earned behavior and known near-term variation.
- Do not build a platform, generalized registry, shadow pipeline, or new service before the vertical proves it is needed.
- Do not demand exhaustive archaeology when a bounded probe can answer the question faster.
- Real release/safety constraints still apply; this rule rejects unnecessary defensive engineering, not required approvals.

### 6. Avoid cheap hotfixes that will be ripped out

Move fast on a durable semantic foundation.

- Prefer the **minimal durable seam**, not the minimum number of changed lines.
- Generalize the underlying concept when it is clearly reusable.
- Respect system ownership and existing data/configuration abstractions.
- Avoid hardcoding example-specific IDs, names, tenants, records, or one-off branches except as legitimate configuration or fixtures.
- A fast patch that knowingly creates near-term rework is an audit failure unless the user explicitly wants a disposable experiment.

### 7. Do not underscope competent work

Penalize prompts that are so cautious they leave obvious value on the table.

- If adjacent work is clearly earned, low-risk, on the same path, and verifiable by the same canary/preservation gates, allow it.
- Let the agent repair in-scope bugs discovered while taking the vertical through the real path.
- Prefer finishing the coherent vertical over stopping at an arbitrary file/function/ticket boundary.
- Keep ambition bounded: extra work must improve the same vertical or foundation and remain verifiable within the relevant per-problem repair budgets.

Call this **bounded ambition**: do as much coherent work as can be done competently, not as little as possible.

### 8. Avoid overfitting to examples

Examples should prove behavior, not define it.

- Ask whether the implementation remains correct if the record, tenant, user, field ID, property, or input changes.
- Separate universal semantics from tenant-specific bindings/configuration.
- When a known example exposes a general concept, implement the concept and keep the example as a regression fixture.
- Require a second shape/variation when that is the cheapest way to catch bespoke logic.

### 9. Test against reality; do not default to shadow harnesses

When equivalent historical or golden cases can exercise the relevant behavior safely, **unnecessary shadow-harness-first, shadow-deployment, and wait-for-organic-traffic strategies are audit failures**. Shadowing, staged rollouts, and live observation remain appropriate when they provide distinct evidence or contain concrete risks.

- Prefer real historical leads/records, golden examples, deterministic replays, and targeted canaries against the actual code path.
- Do not wait for new production events to arrive organically when historical cases can exercise equivalent behavior immediately.
- Do not create a parallel shadow system merely to avoid testing the real path.
- Once a release candidate is otherwise ready, prefer the project's actual release mechanism and a targeted production canary over prolonged staging/shadow observation.
- Where outbound messages/actions already require explicit human approval before execution, treat that human-send gate as a major side-effect safety boundary. Do not add architectural caution as though autonomous sends were possible.
- Preserve the project's actual release policy, security requirements, authorization boundaries, and human-review gates. Do not invent approvals or bypass existing ones. If release complexity or risk merits separation, hand the exact candidate and evidence to an authorized release process for lineage verification, deployment, reconciliation, and rollback planning.

## Supporting principles

Use these to sharpen the audit without replacing the core doctrine:

- **Preserve banked green behavior.** Do not casually reopen working systems.
- **Use the correct owner/seam.** Put logic where the domain concept belongs instead of duplicating ownership.
- **Prefer consumer-path evidence.** A helper-unit green is weaker than the assembled behavior the user depends on.
- **Prefer real historical evidence.** Historical record replay and goldens usually beat synthetic shadow infrastructure.
- **Distinguish source/harness/product failures.** Do not change product code to compensate for bad data, fixtures, or a broken test path.
- **Respect project-specific release and production rules.** These are hard constraints but are not the definition of audit.

## Audit workflow

1. **State the intended vertical.** Identify the real behavior the prompt is trying to make true.
2. **Read the prompt literally.** Predict where a competent agent may stall, overbuild, underbuild, overfit, or retreat into shadow testing.
3. **Score the core doctrine.** Use `PASS`, `WEAK`, or `FAIL` with a short reason.
4. **Identify the highest-leverage failures.** Focus on speed, proof, durability, scope, generalization, and reality of validation.
5. **Check the canary/repair loop.** Require a discriminating historical/golden/real-like canary and allow up to two bounded repair passes for each distinct problem it exposes.
6. **Check architecture balance.** Reject both defensive overengineering and disposable hotfixes.
7. **Check scope ambition.** Ask whether a coherent larger vertical can be completed and verified competently.
8. **Check validation maturity.** Reject unnecessary shadow harnesses or waiting for organic traffic when historical replay can safely prove equivalent behavior now.
9. **Check overfitting.** Ensure examples are regression evidence rather than hardcoded semantics.
10. **Stop at the audit boundary.** State the concrete changes the later rewrite should make, then end the turn without producing the revised prompt.

## Default audit output

Use this compact structure unless the user asks for another format:

### Audit verdict
One paragraph: overall judgment and the biggest reason.

### Doctrine check
Use these rows:
- Vertical speed
- Targeted canaries
- Two-pass repair loop per problem
- Anti-thrashing
- Avoids defensive architecture
- Durable foundation / avoids throwaway hotfixes
- Bounded ambition / not underscoped
- Avoids overfitting
- Reality-based validation / no shadow theater

Columns: `Principle | Verdict | Why | Change needed`.

### Biggest failure modes
List only the 2-5 highest-leverage risks. Do not bury the answer in generic hygiene.

### What I would change
Give concrete edits and priorities, but not the full replacement prompt. The rewritten prompt belongs in a later, separately requested turn.

## Separate rewrite turn

When the user later asks to write or rewrite the prompt:

1. Carry forward the audit's verdict, failure modes, and required changes.
2. Preserve the original prompt's useful constraints and already-green decisions.
3. Produce the complete revised prompt as the main deliverable.
4. Do not re-run or restate the full audit unless new evidence has appeared or the user explicitly asks for another audit.

## Calibration examples

See `references/audit-examples.md` when the distinction between vertical speed, durable foundations, production maturity, and overengineering is ambiguous.

## Important interpretation rules

- Do **not** turn every audit into a release-process review, repo-hygiene checklist, or production-safety lecture unless materially relevant.
- Do **not** praise a prompt merely because it is cautious or merely because it is fast.
- Do **not** recommend a shadow harness just because production is involved.
- Do **not** recommend waiting for organic traffic when real historical cases can be replayed now.
- Treat existing human approval before outbound messaging/action as meaningful safety leverage; do not behave as though a tested production path can autonomously contact users when it cannot. A human-send gate does not eliminate unrelated security, privacy, data-integrity, or availability risks.
- Follow the team's existing release and authorization rules. A prompt audit never authorizes implementation, merge, deployment, or changes to architectural decisions.
- The best prompt usually combines: **fast vertical + real historical/golden discriminator + bounded per-problem repair + durable seam + bounded ambition + prompt movement to the real path**.
- If forced to choose between a cheap one-off patch and a modest amount of additional work that creates the correct reusable seam, prefer the durable seam when it still gets vertical quickly.
