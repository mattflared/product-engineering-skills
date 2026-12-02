# AI Product & Engineering Skills

Six reusable, instruction-based agent skills and an optional team operating contract. Designed for teams that want AI to preserve context and improve execution without delegating human-owned product or architectural decisions.

## Choose a skill

| Skill | What it does | Source | Download |
|---|---|---|---|
| Product Narrative | Reconstructs decision state from team conversations, tickets and engineering evidence; distinguishes settled decisions, hypotheses, proof and open questions. | [SKILL.md](skills/product-narrative/SKILL.md) | [ZIP](downloads/product-narrative.zip) |
| Engineering Prompt Audit | Reviews coding-agent instructions for vertical speed, durable scope, real-path validation, bounded repair and failure modes before rewriting. | [SKILL.md](skills/engineering-prompt-audit/SKILL.md) | [ZIP](downloads/engineering-prompt-audit.zip) |
| Independent Judgment | Tests factual and causal assumptions against evidence rather than mirroring the user. | [SKILL.md](skills/independent-judgment/SKILL.md) | [ZIP](downloads/independent-judgment.zip) |
| Prompt Brainstorm | Explores divergent approaches, tradeoffs and timing before drafting an implementation prompt. | [SKILL.md](skills/prompt-brainstorm/SKILL.md) | [ZIP](downloads/prompt-brainstorm.zip) |
| Thread Health | Decides when continuing or rotating an AI conversation will improve execution. | [SKILL.md](skills/thread-health/SKILL.md) | [ZIP](downloads/thread-health.zip) |
| Handoff | Preserves banked decisions, proof scope, active ownership and the next unresolved discriminator when transferring work. | [SKILL.md](skills/handoff/SKILL.md) | [ZIP](downloads/handoff.zip) |

**Start with one or two.** For coding-agent workflows, try Engineering Prompt Audit and Independent Judgment; for team decision memory, try Product Narrative; for longer parallel agent runs, add Prompt Brainstorm, Thread Health and Handoff as needed.

Each skill works independently. None requires you to adopt the full shared-state workflow. The skills contain instructions and reference material, not executable installers. They do not grant connector permissions, send messages, create schedules or authorize releases.

## Ask your AI to review and help install

Paste the URL of this repository into your preferred agent with the following request:

> Review this repository, starting with README.md. Read the complete skill directories relevant to my workflow and the optional operating instructions. Explain what the skills do, which fit my existing workflow, what they would change, and any assumptions or permission risks. Recommend the smallest useful adoption. Do not install or modify anything before I approve the proposed changes. After approval, use my platform's supported skill installation method, preserving every referenced file. Keep existing project rules and release requirements intact. Show me the exact paths or manual steps, and verify the skills are recognized where possible. If you cannot install skills directly, tell me precisely what I need to do.

## Install manually

- **ChatGPT:** If Skills are available in your account/workspace, open Plugins > Skills > Add > Upload from your computer. Download and upload the chosen ZIP individually. Review any scan findings. [Official guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).
- **Codex:** Copy the complete chosen directory (not just the manifest) into the project's `.agents/skills/` directory. Check the currently supported scope and discovery rules in the [Codex documentation](https://developers.openai.com/codex/skills/).
- **Cursor:** Copy the complete chosen directory into a supported local skill directory such as the project's `.agents/skills/` or `.cursor/skills/`, according to the installed version. Check [Cursor skills documentation](https://cursor.com/docs/skills).
- **Claude Code:** Copy the complete chosen skill folder into a supported `.claude/skills/` scope, subject to the version and configuration. Review the [Claude Code skills documentation](https://code.claude.com/docs/en/skills).
- **Other agents:** Use their supported Agent Skills mechanism if available. Otherwise, supply the skill manifest and referenced materials as reusable instructions. A URL alone is not an installation.

Start in a single project rather than applying new policies globally. Do not overwrite existing instructions or enable external actions automatically.

## Optional: shared product state

For teams using multiple engineering agents, consider adding the [full control-tower operating instructions](OPERATING_INSTRUCTIONS.md) to a dedicated ChatGPT project or equivalent control tower and adapting the [starter state file](templates/STATE.md) to a version-controlled coordination branch. Configure real repository paths, human ownership, permissions and release policy first. If using the starter state file, put it at the configured path in your own private project-state repository/branch, not in this public distribution repository. Review all instructions before enabling state writes. These project instructions are separate from the installable skills and do not grant new authority. This is optional, not a prerequisite for any skill.

## Try it

Once installed, invoke the skills naturally in your AI conversation.
No special syntax or elaborate prompts are required.

| Say this | What it does |
|---|---|
| `product narrative` | Summarize product decisions, direction, evidence, and open questions. |
| `prompt brainstorm` | Explore divergent approaches before drafting a prompt. |
| `audit` | Stress-test an engineering prompt without rewriting it. |
| `write revised prompt` | Incorporate audit findings into a revised prompt. |
| `thread health` | Determine whether to continue or start a fresh thread. |
| `make a handoff` | Transfer current state, proof, blockers, and next steps. |
| `check my reasoning` | Challenge assumptions and independently evaluate evidence. |

Independent Judgment can also activate naturally when you propose a
hypothesis or ask for advice.

These commands work best when the conversation already contains the
relevant product or engineering context.

Review and adapt the skills to your own workflow, architecture, and
authorization policies before adopting them.
