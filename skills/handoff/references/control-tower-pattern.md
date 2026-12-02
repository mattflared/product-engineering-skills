# Product / Control-Tower Handoff Pattern

Use this reference when the handoff must preserve a broad product program across fresh threads or multiple engineering lanes.

## Minimal master state

```md
# MASTER HANDOFF
AS_OF=

## North star
<one paragraph: user/product outcome>

## Current lane — gated questions
1. CURRENT: <user-value question>
   STATUS=OPEN|IN_FLIGHT|BANKED|BLOCKED
   ACCEPTANCE_SURFACE=<exact intended user/consumer surface>
   HIGHEST_PROVEN_LAYER=<semantic/helper|handler|assembled path|authorized user surface|live>
   FIRST_UNPROVEN_LAYER=<next layer that can still break the user outcome>
   EVIDENCE=
   GATE=
2. NEXT_AFTER_1: <next user-value question>
3. LATER: <only genuinely downstream questions>

## Banked product truth — DO NOT REDISCOVER
- <semantic result + evidence>
- <invariant + evidence>

## Current work in flight
| Lane/thread | Objective | Latest status | Artifact | Waiting for |

## Blockers
| Blocker | Type | Exact scope affected | What remains unblocked |

## Ownership / out of lane
- THIS LANE OWNS:
- OTHER LANE OWNS:
- OUT_OF_LANE:

## Volatile facts to refresh before action
- <live sha/config/access/status>

## Sources
- <claim> -> <authoritative path/report>

## Working rules
- real path/goldens; shadow systems only for concrete validation or safety needs
- per-problem repair budgets
- anti-thrash
- exact project-specific production rules; no invented ceremony
```

## Bootstrap prompt

A fresh agent should be told:

1. Read `MASTER_HANDOFF.md` first.
2. Read only the supporting docs relevant to the user’s current question.
3. Sync only the listed `IN_FLIGHT` / `VOLATILE` items before advising.
4. Treat `BANKED` items as settled unless newer contradictory evidence exists.
5. State the current user-value question back in one sentence before proposing work.
6. If the user asks a product question, answer product first; do not jump straight to Cursor.
7. Respect lane ownership and `OUT_OF_LANE` boundaries.
8. Do not build unnecessary shadow systems or invent release gates.
9. State the exact acceptance surface, highest proven layer, and first unproven layer before calling a user-facing outcome banked or proposing the next vertical.


## Proof-fidelity rule

For user-facing work, preserve this chain where applicable:

`source truth -> capability acquisition -> orchestration/entrypoint -> composition/decision -> user-visible surface`

A lower layer may be banked without the whole product being green. Use evidence-scoped claims:

- `LOCAL_SEMANTICS_GREEN`
- `HANDLER_GREEN`
- `ASSEMBLED_PATH_GREEN`
- `USER_SURFACE_GREEN`
- `LIVE_GREEN`

Never promote one into the next without evidence from that layer. If the next layer cannot be tested yet, write `PRODUCT_SURFACE_UNPROVEN` and make that the gate rather than calling the lane done.

### Failure example: handler green mistaken for product green

Bad:

> Coordination fixtures and the delegate handler are green, so team coordination is done for now.

But the actual scheduled/task path may never invoke that handler behavior before the model answers.

Repair:

> BANKED: coordination semantics are locally green and the delegate handler can produce the correct result.
> HIGHEST_PROVEN_LAYER=HANDLER.
> FIRST_UNPROVEN_LAYER=assembled task/worker/delegate path used by the product.
> PRODUCT_SURFACE_STATUS=UNPROVEN (or RED if a real canary already failed).
> NEXT VERTICAL: prove/fix the first unproven consumer layer, not another helper/fixture pass.

The key question is always:

> **What is the first place between the banked proof and the user's actual answer where the behavior could still disappear, be bypassed, or be overwritten?**

## Failure example: stale rediscovery

Bad handoff says:

> Ticket 2: Personalized Work Queue. Next, run the assembled path and find what prevents “What should I work on?” from being correct.

But the prior thread had already proven that assembled path A–E and fixed empty-queue substitution.

Why it fails:
- ticket label replaced semantic truth;
- banked green was not explicit enough;
- first unresolved discriminator was not named;
- next agent naturally reopened solved work.

Repair:

> BANKED: personal queue + assignment recency + currentness + role-fit + no-generic-filler behavior is locally green across A–E. Do not reopen absent contradictory evidence.
>
> CURRENT PRODUCT QUESTION: Can the user ask for their three highest-priority work items this morning and get a trustworthy top three?
>
> NEXT AFTER GREEN: Can the assistant tell the user exactly what to do next for each work item using authoritative workflow guidance?

## Failure example: product-to-engineering collapse

Bad fresh-thread behavior:

> What architecture should Cursor build next?

when the control tower’s actual job is to decide:

> How does the user get value next?

Repair by including the lane’s user-language product questions and an instruction that product decisions precede engineering prompts.

## Failure example: blocker inflation

Bad:

> Production read access is blocked, so this lane is blocked.

Better:

> BLOCKED: bulk cross-user raw conversation extraction from this environment.
> UNBLOCKED: current-work ranking, recommended-next-action intelligence, release manifest review, historical goldens, domain-service-backed action guidance.

## Final self-test

Before shipping the handoff, answer:

- If the next agent only reads MASTER_HANDOFF, will it know what not to redo?
- Will it know what somebody else is currently doing?
- Will it know the exact current user-value question?
- Will it know what becomes next only after that question is green?
- Will it know which blocker is narrow vs lane-wide?
- Will it know whether it is being asked for product judgment or Cursor execution?
- Will it know the exact intended acceptance surface?
- Will it know the highest layer actually proven green and the first consumer layer still unproven?
- Could it mistakenly call the product done because a lower-level prototype/handler is green?

If not, revise.
