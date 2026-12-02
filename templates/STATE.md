# Product State

Last verified: [date/time]
Owner: [human role]
Purpose: Current product truth, not a transcript or changelog.

## Operating contract

- Coordination branch: product-state (not a deployment branch).
- Product and architecture authority: [role].
- State write and conflict-reconciliation policy: [policy].
- System ownership and release authorization: [explicit policies per system].
- Source hierarchy: fresh authoritative evidence > canonical state > old handoffs/history.
- Proof: LOCAL_SEMANTICS != ASSEMBLED_PATH != REAL_USER_SURFACE != LIVE_AFTER_RELEASE.
- Unknowns stay unknown. Do not include secrets or unnecessary personal information.

## Product thesis

[What user outcome are we building toward?]

## Banked decisions

| Decision | Human owner / source | Rationale | Proof / evidence |
|---|---|---|---|
| [Decision] | [Link] | [Why] | [Actual proof] |

## Workstream index

| Lane | Owner | Status | Highest proof | Next discriminator |
|---|---|---|---|---|
| [Lane] | [Role] | [OPEN / IN_FLIGHT / BLOCKED / BANKED] | [Level] | [Test] |

## Lane: [name]

### CURRENT PATH
[Approved direction and current target.]

### NOT CURRENT PATH
[Rejected, superseded or out-of-scope approaches and reasons.]

### HIGHEST PROOF
[Level, date, exact evidence link and limits.]

### OPEN PRODUCT QUESTION
[Human decision, options, tradeoff, required evidence.]

### NEXT DISCRIMINATOR
[Smallest concrete test, expected result, where it runs.]

### BLOCKERS / REPAIR BUDGET
[Exact failure, distinct causal problem, repairs used out of two, next step.]

### IN_FLIGHT
NONE

When active, replace NONE with one record:

```text
RUN=
OWNER=
MODEL=
STARTED_AT=
LAST_CONFIRMED_AT=
CHECKPOINT=
NEXT_ACTION=
BLOCKED_ON=
```
