---
name: karpathify
description: "Route tasks to the relevant skill in this Karpathify collection. Use when a user asks for Karpathy-inspired methods or asks which Karpathify skill applies; load only matching skills."
license: MIT
metadata:
  author: Albert Li
  source: https://github.com/borg0ai/karpathify
---

# karpathify

Route a task to one or more skills in this collection. Read only the selected skill files, then follow their instructions alongside the user's request and repository guidance. Do not load the whole collection by default.

## Routing rules

1. Match the user's goal to the table below using the skill's stated trigger, not a shared keyword alone.
2. Select the smallest set that covers the task. Combine skills only when the task has distinct needs; related-skill links are suggestions, not automatic requirements.
3. Read each selected `SKILL.md` before applying it. Resolve paths relative to this collection's parent `skills/` directory.
4. Follow higher-priority user and repository instructions if they conflict with a skill. A skill does not authorize actions the user did not request.
5. For ordinary tasks with no matching trigger, do not impose a Karpathify workflow. `guidelines` is opt-in for requested principles, focused reviews, or project-specific agent guidance.

## Skill index

| Skill | Choose when the task asks to… |
|---|---|
| `agentic-engineering` | Establish or improve agent loops, task contracts, measurable success criteria, or project agent instructions; skip routine coding tasks. |
| `autoresearch` | Run bounded, agent-driven experiments with hypotheses and measurable results. Branches, commits, and costly runs need explicit authorization. |
| `education-first` | Explain a project to beginners, create a tutorial, or make documentation teach concepts. |
| `guidelines` | Apply concise coding behavior principles, conduct a focused code review, or write project-specific agent guidelines. |
| `idea-files` | Capture an idea as a concise, implementation-ready brief before building it. |
| `llm-simulator` | Stress-test an important decision with opposing expert views or counterarguments. |
| `llm-wiki` | Build or maintain an LLM-assisted personal knowledge base, research ingestion workflow, or wiki. |
| `meta-reflection` | Review how AI affects skills, career, learning priorities, or work habits. |
| `methodology` | Apply or choose among Karpathy-inspired methods from this collection. Use as a high-level index when the user asks for Karpathy-style thinking without naming a narrower skill. |
| `minimalism` | Reduce project bloat or dependencies, compare a small implementation with a dependency, or design agent-native tools. |
| `output-evolution` | Turn content into a more structured or rendered output such as HTML, slides, or a dashboard. |
| `practice-environments` | Design agent practice curricula, sandboxes, or measurable evaluations; model training requires explicit scope. |
| `supply-chain-hygiene` | Audit dependency and package risks or improve software supply-chain hygiene. |
| `system-prompt-learning` | Encode a strategy or workflow in a system prompt for predictable agent behavior. |
| `understanding-first` | Verify AI-produced work, assess the user's understanding, or map where an LLM is reliable. |
| `vibe-to-agentic` | Move a rough prototype toward reliable, production-quality implementation. |

## Combining skills

Pick combinations by separate goals, not by every cross-reference. Examples:

- Prototype hardening: `vibe-to-agentic`; add `understanding-first` when the user also needs to verify and understand the result.
- Dependency reduction with risk review: `minimalism` and `supply-chain-hygiene`.
- Teaching project content: `education-first`; add `output-evolution` only when a rendered format is requested or useful.
- Knowledge workflow from source material: `llm-wiki`; add `idea-files` only when the immediate deliverable is an implementation brief.
- Agent workflow design: `agentic-engineering`; add `system-prompt-learning` when durable prompt strategy is part of the request.
- Agent evaluation: `practice-environments`; add `autoresearch` only when the user asks for an experiment loop.

## Skill locations

All skill files live one level above this skill directory:

```text
../agentic-engineering/SKILL.md
../autoresearch/SKILL.md
../education-first/SKILL.md
../guidelines/SKILL.md
../idea-files/SKILL.md
../llm-simulator/SKILL.md
../llm-wiki/SKILL.md
../meta-reflection/SKILL.md
../methodology/SKILL.md
../minimalism/SKILL.md
../output-evolution/SKILL.md
../practice-environments/SKILL.md
../supply-chain-hygiene/SKILL.md
../system-prompt-learning/SKILL.md
../understanding-first/SKILL.md
../vibe-to-agentic/SKILL.md
```
