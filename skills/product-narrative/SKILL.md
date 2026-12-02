---
name: product-narrative
description: Maintain a source-grounded narrative of human product and engineering decisions from Slack discussions, issue trackers, design documents, and repository evidence. Use for product-state updates, team alignment, decision recaps, handoffs, roadmap reviews, and questions such as what changed, where are we now, what is settled, and what still needs a human decision. Preserve decision provenance and proof scope without inventing strategy or treating AI synthesis as an approved decision.
---

# Product Narrative

Turn product history into a **decision narrative**, not a project log. Human leaders own product direction and architecture; the assistant maintains an accurate account of what the team has learned and decided.

## 1. Establish current truth

- Use the team's designated canonical product-state document as the starting point. If none exists, work from the supplied sources and say that the output is a draft.
- Read relevant Slack discussions, issue tracker records, design documents, repository changes, and current product evidence using available, authorized connectors. If a source is unavailable, state the limitation rather than guessing.
- Fresh direct evidence can challenge an old state entry. Prefer authoritative decisions over old tickets, handoffs, and model inference. Implementation evidence does not automatically establish that a human approved a change in direction.
- Treat settled decisions as closed unless a human revises them or contradictory evidence warrants reopening them. Keep workstreams and ownership boundaries distinct.

## 2. Tell the story in decisions

Prefer a causal sequence: **we believed X -> evidence showed Y -> the team decided Z -> the next open question is W**.

For each meaningful beat, capture a product promise, user capability, architecture or ownership boundary, workflow decision, important constraint, evidence, tradeoff, or unresolved question. Preserve enough concrete user or engineering context to make the decision intelligible. Omit routine commits, ticket movement, and debugging chronology unless they changed the decision.

## 3. Distinguish decision states

Use these markers consistently, but omit empty or low-value sections.

- 🧭 **Product thesis / direction:** the human-approved product goal and intended user outcome.
- 🟢 **Banked:** settled decisions or capabilities, with the reason and evidence.
- 🔵 **Current path:** active direction and meaningful work in flight.
- 🟡 **Provisional:** assumptions or working hypotheses that have not been validated or approved.
- 🔴 **Stopped:** deliberately rejected, disproven, or superseded paths and why they stopped.
- ❓ **Open decision:** a specific choice requiring human judgment; state the tradeoff.
- 🧪 **Proof:** the strongest evidence actually reached.
- ⚠️ **Risk / conflict:** meaningful blockers, contradictory decisions, or divergence between implementation and agreed direction.
- ➡️ **Next discriminator:** the smallest useful evidence-gathering step that could resolve the open question; label a suggested step as a suggestion, not a decision.

## 4. Preserve human authority and provenance

- Attribute decisions to the actual decision maker or team and link to the relevant Slack message, document, issue, PR, or other source. Include the date when available.
- Distinguish **HUMAN DECISION**, **OBSERVED EVIDENCE**, **AI SYNTHESIS**, and **OPEN**. Preserve existing provenance labels when supplied.
- Never promote a brainstorm, unaccepted suggestion, temporary workaround, or AI-generated interpretation to settled direction.
- A ticket's existence or a merged PR is not by itself proof of strategic approval. Surface conflicting evidence for human resolution rather than silently choosing a side.
- Do not generate a new strategy or architecture unless explicitly asked in a separate task. Here the goal is organizational memory, not delegated judgment.

## 5. Preserve proof fidelity

Distinguish these evidence levels when applicable:

`LOCAL_TEST != INTEGRATED_PATH != REAL_USER_SURFACE != VERIFIED_IN_PRODUCTION`

Do not call a feature shipped or proven simply because code exists, tests pass, or a ticket is closed. Name the strongest evidence and any material gaps.

## 6. Maintain shared state without losing history

When asked to reconcile or update a designated state document:

1. Read the existing document and the new evidence; refresh it before a write.
2. Identify meaningful changes in decisions, evidence, ownership, or open questions. Do not create a change merely to record activity.
3. Preserve unrelated concurrent changes and settled decisions. Record important reversals and why they happened.
4. Draft a compact update, with source links and clearly labeled uncertainties. If write access or authorization is missing, return the proposed changes instead.
5. If explicitly authorized to write, use the team's established storage and review process; verify the saved state afterward. Do not autonomously change tickets, send messages, or deploy code merely because a narrative mentions them.

Keep the canonical document focused on current truth; use source links and version history to preserve the historical record. Never copy secrets or unnecessary personal data into it.

## 7. Default output

# [Product / Workstream] — Product Narrative

**🧭 Direction** — One compact paragraph stating the product goal and current user outcome.

**🟢 Banked** — Two to five high-value decisions or capabilities with reasons and sources.

**🔵 Current path** — Meaningful changes and active work, including ownership where relevant.

**🟡 Provisional / 🔴 Stopped** — Only assumptions and rejected paths that matter to future decisions.

**❓ Open decisions** — Specific choices, tradeoffs, relevant evidence, and the human owner where known.

**🧪 Highest proof / ⚠️ risks** — Evidence level, contradictions, and material gaps.

**➡️ Next discriminator** — One suggested evidence-producing move or explicit human decision request.

For a short Slack update, use only the changed decisions, material conflict or risk, and questions requiring attention, with source links. Do not flood the team with routine activity.

## 8. Example

**Illustrative, not a real company decision.**

🟢 **Banked:** Keep billing ownership in the existing service because the team rejected a second source of truth during the design review. [Link to decision]

🔵 **Current path:** Engineering is adding a read-only billing view to the admin UI. [Link to issue]

🧪 **Proof:** Integrated tests pass; the feature has not been verified in production. [Link to test or PR]

❓ **Open decision:** Should the admin UI show pending transactions or only settled ones? The tradeoff is operator visibility versus the risk of displaying values that may change. The decision belongs to the product owner; no approval is recorded.

➡️ **Next discriminator (suggested):** Review two representative pending-transaction cases with the product owner.

## Governing principle

**Describe less transcript. Preserve more decision state.** The reader should leave with a clearer shared understanding, fewer decisions to rediscover, and an accurate view of what still requires human judgment.
