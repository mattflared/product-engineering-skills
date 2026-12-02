---
name: prompt-brainstorm
description: Generate a divergent option set for what a future engineering, Cursor, agent, or implementation prompt could include, with a rationale and weaknesses for every idea. Use when the user says "prompt brainstorm," asks to "get divergent," wants ideas for the next prompt in a lane, wants alternative hypotheses for reaching an end goal, or wants to consider what belongs now versus later. This skill explores possibilities only and never writes the first draft or a paste-ready prompt; drafting requires a separate later request.
---

# Prompt Brainstorm

Expand the decision space before anyone writes the prompt. Generate materially different possibilities, explain why each might help, expose its weaknesses, and preserve ideas that may belong later.

## Hard boundary

Brainstorming and drafting are separate steps.

- Do not write a first draft, revised draft, paste-ready prompt, ticket, handoff, or instruction block in the brainstorm turn.
- Do not turn the preferred ideas into an implied prompt at the end.
- Stop after the option set, tradeoffs, timing, and unresolved choices.
- Wait for a later explicit request such as `write the prompt` before drafting. That later drafting turn should use the brainstorm rather than repeat it.

## Ground the space

Establish the lane's end goal, current path, highest proof, next discriminator, constraints, and already-banked behavior from the available context or current source of truth. Keep these concise; they are the launch point, not the brainstorm itself.

Separate:

- what is known;
- what is merely hypothesized;
- what the next prompt must accomplish;
- what could be bundled now;
- what may be useful later or in another lane.

Do not let the current implementation hypothesis define the whole search space.

## Diverge deliberately

Generate a wide set of materially distinct ideas, typically 8–15 when the problem supports it. Include a useful mix of:

- direct additions that strengthen the current next step;
- alternative causal hypotheses or different paths to the same end goal;
- targeted evidence, canaries, or discriminators that could change the decision;
- compatible work that might be bundled into the next prompt;
- durable seams or product capabilities that may be worth earning;
- ideas that are better deferred until a later prompt or another lane;
- reasons to omit or narrow something that initially appears attractive.

Avoid fake divergence: do not produce several phrasings of the same idea. Do not pad the list with generic repo hygiene, safety boilerplate, exhaustive archaeology, or release ceremony unless it materially changes the product outcome.

## Evaluate every idea

For each idea, include:

1. **Idea** — the distinct move or prompt ingredient.
2. **Rationale** — why it could improve progress toward the end goal.
3. **Weaknesses** — costs, risks, assumptions, failure modes, or opportunity cost.
4. **Timing fit** — `next prompt`, `conditional`, `later`, or `separate lane`.
5. **Discriminator** — what evidence would make the idea more or less compelling, when applicable.

Treat weaknesses seriously. Do not make every idea sound equally good, and do not bury the strongest contrarian hypothesis.

## Preserve divergence without avoiding judgment

Organize the ideas into meaningful clusters. Identify:

- the ideas with the strongest case for the next prompt;
- the most important alternative hypothesis;
- promising ideas that should remain available but not be bundled now;
- tensions or choices that cannot be resolved without user judgment or new evidence.

Do not collapse the brainstorm into a single recommended prompt unless the user separately asks to converge. A light provisional grouping is useful; premature drafting is not.

## Default output

### Frame

A short statement of the end goal, current constraint, and uncertainty being explored.

### Divergent ideas

Use a compact table with:

`Idea | Rationale | Weaknesses | Timing fit | Discriminator`

### Alternative hypotheses

Call out the genuinely different theories of how to reach the goal, including any that challenge the current path.

### Provisional buckets

Group ideas as:

- strongest candidates for the next prompt;
- conditional or evidence-dependent;
- later or separate-lane possibilities.

### Decisions still open

List only the choices that materially affect the later prompt.

End there. Do not draft the prompt.
