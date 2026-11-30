# ThinkingCNX

**ThinkingCNX** is a ChatGPT skill for CogentNexus goal-driven reasoning, evidence-based problem solving, action, and verification.

## Method

**Goal → Understanding → Knowledge → Self → Capability → Confidence → Plan → Action → Reflection**

Apply the cycle adaptively. Simple tasks should remain simple; multi-step work should produce observable progress, verified outcomes, and honest handoffs. The skill does not expose hidden chain-of-thought or grant tools that a host does not provide.

## Use with ChatGPT

- **Private ChatGPT Plugin:** [ThinkingCNX](https://chatgpt.com/plugins/plugins_6b0d190d6d488191bb0bf59cafe0a7cd) (available to its owner; not publicly listed)
- **Standalone Skill:** Download the skill ZIP from the repository release or package the folder `skills/thinkingcnx/` as a single `thinkingcnx/` top-level directory. On eligible accounts, go to **Plugins → Skills → Add → Upload from your computer**.
- **Agent Skills-compatible clients:** Use the `skills/thinkingcnx/` folder as a standard skill.

Example: `Use ThinkingCNX to diagnose this problem, fix what you can, and verify the result.`

## Optional companion: ThinkingAR

[ThinkingAR](https://github.com/funggier/ThinkingAR) is an independent Adaptive Reasoning skill. ThinkingAR selects and revises investigation depth (L0 Quick, L1 Focused, L2 Deep, L3 Critical), while ThinkingCNX retains ownership of the goal, implementation, evidence, verification and completion.

To use both, activate both skills in a compatible host and ask: `Use ThinkingAR with ThinkingCNX to adapt the reasoning depth, solve this problem, and verify the outcome.`

The pairing is instructional, not an automatic tool/API bridge. Neither skill is required to run the other. See [ThinkingAR interoperability guidance](https://github.com/funggier/ThinkingAR/blob/main/skills/thinkingar/references/interop-thinkingcnx.md).

## Contents

| Path | Purpose |
| --- | --- |
| `plugin.json` | Skills-only ChatGPT plugin manifest |
| `skills/thinkingcnx/SKILL.md` | Main instruction workflow |
| `skills/thinkingcnx/agents/openai.yaml` | UI metadata |
| `skills/thinkingcnx/references/` | Investigation, continuity, reflection and examples |
| `skills/thinkingcnx/assets/` | Optional task/handoff record template |

**Limits:** An instructional skill does not independently add external credentials, a task scheduler, persistent ticket storage, or background processing. Do not claim verification without relevant evidence.

## License

MIT. See [LICENSE](LICENSE).
