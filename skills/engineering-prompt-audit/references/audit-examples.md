# Audit calibration examples

Use these examples to resolve common tensions in engineering-prompt audits.

## 1. Too defensive

**Prompt behavior:** Before changing anything, map every caller, add a compatibility wrapper, create a feature flag, build a fallback path, build a shadow version, and run the full test suite.

**Audit:** FAIL.

Why: it delays the vertical and creates architecture before evidence earns it. Prefer identifying the existing seam, changing it directly if appropriate, and running a targeted historical/golden canary first. Add compatibility machinery only when a concrete consumer requires it.

## 2. Cheap hotfix / overfit

**Prompt behavior:** If tenant `ABC` has field `123`, special-case that field and return the desired value.

**Audit:** FAIL.

Why: the example exposed a reusable concept but the implementation encodes the example. Implement the semantic resolver or configuration boundary; keep tenant `ABC` as a regression fixture.

## 3. Good fast vertical

**Prompt behavior:** Reuse the existing configuration seam, add the missing semantic resolution, assemble it into the real packet, replay one historical target case plus one variation through the real read path, repair each distinct in-scope problem up to two passes, then run focused preservation checks.

**Audit:** PASS.

Why: it reaches real behavior quickly, proves the change directly, generalizes the concept, and bounds repairs.

## 4. Too modest

**Prompt behavior:** Add a helper function and unit test. Do not touch the assembler or consumer path.

**Audit:** FAIL or WEAK depending on context.

Why: if wiring the helper into the real packet is straightforward and testable, stopping at the helper is artificial underscoping. Finish the coherent vertical.

## 5. Too broad

**Prompt behavior:** Since one location needs semantic field mapping, build a universal schema platform for all CRM providers and migrate every field consumer.

**Audit:** FAIL.

Why: this is speculative generalization. Build the minimal durable seam for the known semantic variation and prove it on the needed path.

## 6. Correct use of two repair passes per problem

**Problem A:** a historical record replay fails because inbound state overwrites a derived field.

- Repair A1: fix the suspected state-write bug; rerun the same historical replay.
- If Problem A still fails, Repair A2 may address the same root cause/discriminator.
- If Problem A still fails after A2, stop widening Problem A and report it.

**Problem B:** after A is green, a different canary reveals sibling opportunity data leaking into the target record.

Problem B is causally distinct, so it gets its own repair budget:

- Repair B1: fix the existing opportunity pin usage; rerun the sibling discriminator.
- If needed, Repair B2 may address the same Problem B.

Do not treat A1 + B1 as the entire ticket's repair budget. The limit is per distinct problem, while anti-thrashing prevents endless retries on the same root cause. Do not game the rule by relabeling the same problem as a new one.

## 7. Anti-thrashing

**Bad:** inspect five more directories, run three broad suites, reread the same logs, then invent a new abstraction without a sharper hypothesis.

**Good:** state the suspected seam, create one discriminator that separates two hypotheses, act on the result, and preserve the evidence.

## 8. Bounded ambition

**Situation:** while adding a canonical fact to a packet, the agent finds a nearby serialization bug on the same path. The fix is small, clearly causal, and the same canary plus preservation checks prove both behaviors.

**Audit:** allow the fix. Do not force a separate ticket merely because it was not named initially.

**Counterexample:** the agent notices an unrelated ranking algorithm could be redesigned. That is not the same vertical; do not absorb it.

## 9. Shadow harness when historical replay is available

**Prompt behavior:** Build a parallel shadow evaluator, mirror production events into it for a week, compare outputs, then consider enabling the real path.

**Audit:** FAIL when equivalent replay is safe and adequate, unless a concrete risk or an otherwise unobservable behavior justifies shadowing.

Why: if the behavior can be exercised immediately against real historical records and goldens, the shadow system adds delay and a second environment without adding much information. Replay the real cases through the actual path, repair each distinct discovered problem up to two passes, run focused preservation checks, then prepare the real candidate.

## 10. Waiting for organic traffic

**Prompt behavior:** Deploy the feature disabled or observationally, wait until enough new records naturally reach the state, then evaluate whether it behaves correctly.

**Audit:** FAIL when equivalent historical cases already exist.

Why: this turns a deterministic testable problem into a calendar delay. Use existing historical records/goldens now. Do not wait for production traffic to recreate known states.

## 11. Correct production maturity with a human-send gate

**Situation:** the feature changes ranking/recommendation logic. Historical real-lead replays are green, focused regressions are green, and outbound messages cannot be sent without explicit human approval.

**Audit:** favor preparing the exact production candidate and using the system's actual release mechanism plus a targeted real-path canary. Do not invent a shadow messaging stack or extended staging observation merely because production is involved.

The human-send gate materially contains outbound side effects. Release approval is a separate concern and must follow the specific system's real policy rather than an invented universal human gate.

## 12. Respect actual release authority

**Situation:** a release candidate is green on historical/golden canaries and focused preservation tests.

**Bad prompt:** assume passing tests automatically grants permission to merge or deploy, or invent a new human gate that contradicts the documented release policy.

**Audit:** FAIL.

Why: release policy is a human-owned constraint. Prepare the exact candidate and evidence, follow the authorized release workflow, and use a separate release review when the team's rules or concrete risk warrant it. If authority is unknown, surface the gap rather than assuming permission. No audit itself authorizes a release.
