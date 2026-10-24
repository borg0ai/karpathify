# Karpathify: Karpathy-Inspired Agent Skills

A collection of installable Agent Skills and project guidelines derived from [Andrej Karpathy's public work](https://x.com/karpathy). Includes coding behavior guidelines plus focused skills for research, learning, and agent workflows.

**Karpathify** is a coined blend of **Karpathy** and **-ify**: turning ideas into reusable, installable skills. This independent project is not affiliated with or endorsed by Andrej Karpathy.

This rebuild uses `/specify` for spec-first evolution: define and review skill-scope changes through RFCs before implementation. `$skillify` handles the separate Agent Skills packaging and validation workflow.

English | [简体中文](./README.zh.md)

## The Problems

From Andrej's post:

> "The models make wrong assumptions on your behalf and just run along with them without checking. They don't manage their confusion, don't seek clarifications, don't surface inconsistencies, don't present tradeoffs, don't push back when they should."

> "They really like to overcomplicate code and APIs, bloat abstractions, don't clean up dead code... implement a bloated construction over 1000 lines when 100 would do."

> "They still sometimes change/remove comments and code they don't sufficiently understand as side effects, even if orthogonal to the task."

## The Solution

The original coding guidelines address these issues through four principles:

| Principle | Addresses |
|-----------|-----------|
| **Think Before Coding** | Wrong assumptions, hidden confusion, missing tradeoffs |
| **Simplicity First** | Overcomplication, bloated abstractions |
| **Surgical Changes** | Orthogonal edits, touching code you shouldn't |
| **Goal-Driven Execution** | Verifiable success criteria and checks suited to the task |

## The Four Principles in Detail

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

LLMs often pick an interpretation silently and run with it. This principle forces explicit reasoning:

- **State assumptions explicitly** — If uncertain, ask rather than guess
- **Present multiple interpretations** — Don't pick silently when ambiguity exists
- **Push back when warranted** — If a simpler approach exists, say so
- **Stop when confused** — Name what's unclear and ask for clarification

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

Combat the tendency toward overengineering:

- No features beyond what was asked
- No abstractions for single-use code
- No "flexibility" or "configurability" that wasn't requested
- No error handling for impossible scenarios
- Prefer the smallest clear implementation that meets actual requirements

**The test:** Would a senior engineer say this is overcomplicated? If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting
- Don't refactor things that aren't broken
- Match existing style, even if you'd do it differently
- If you notice unrelated dead code, mention it — don't delete it

When your changes create orphans:

- Remove imports/variables/functions that YOUR changes made unused
- Don't remove pre-existing dead code unless asked

**The test:** Every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform imperative tasks into verifiable goals:

| Instead of... | Transform to... |
|--------------|-----------------|
| "Add validation" | "Check representative valid and invalid inputs" |
| "Fix the bug" | "Verify the reported failure no longer occurs" |
| "Refactor X" | "Check behavior before and after with available project checks" |

For multi-step tasks, state a brief plan:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let the LLM loop independently. Weak criteria ("make it work") require constant clarification.

## Install

**Option A: Claude Code Plugin (recommended)**

From within Claude Code, first add the marketplace:
```
/plugin marketplace add borg0ai/karpathify
```

Then install the plugin:
```
/plugin install karpathify@karpathify
```

This installs the full skill collection as a Claude Code plugin.

**Agent Skills CLI**

Discover or install skills from this repository with:

```bash
npx skills add borg0ai/karpathify --list
npx skills add borg0ai/karpathify --skill methodology --agent codex --copy --yes
```

The repository includes 15 adapted skills plus the original `guidelines` skill. Repository-level files are MIT licensed under [LICENSE](LICENSE). Each skill directory carries its own MIT license; existing copyright notices remain with the adapted material. This independent collection is not affiliated with or endorsed by Andrej Karpathy; `guidelines` remains a separate concise coding guide.

**Option B: CLAUDE.md (per-project)**

New project:
```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/borg0ai/karpathify/main/CLAUDE.md
```

Existing project (append):
```bash
echo "" >> CLAUDE.md
curl https://raw.githubusercontent.com/borg0ai/karpathify/main/CLAUDE.md >> CLAUDE.md
```

## Using with Cursor

This repository includes a committed Cursor project rule ([`.cursor/rules/karpathy-guidelines.mdc`](.cursor/rules/karpathy-guidelines.mdc)) so the same guidelines apply when you open the project in Cursor. See **[CURSOR.md](CURSOR.md)** for setup, using the rule in other projects, and how this relates to Claude Code.

## Key Insight

From Andrej:

> "LLMs are exceptionally good at looping until they meet specific goals... Don't tell it what to do, give it success criteria and watch it go."

The "Goal-Driven Execution" principle captures this: transform imperative instructions into declarative goals with verification loops.

## How to Know It's Working

These guidelines are working if you see:

- **Fewer unnecessary changes in diffs** — Only requested changes appear
- **Fewer rewrites due to overcomplication** — Code is simple the first time
- **Clarifying questions come before implementation** — Not after mistakes
- **Clean, minimal PRs** — No drive-by refactoring or "improvements"

## Customization

These guidelines are designed to be merged with project-specific instructions. Add them to your existing `CLAUDE.md` or create a new one.

For project-specific rules, add sections like:

```markdown
## Project-Specific Guidelines

- Use TypeScript strict mode
- All API endpoints must have tests
- Follow the existing error handling patterns in `src/utils/errors.ts`
```

## Included Skills

| Skill | Use |
|---|---|
| `methodology` | Route task to focused Karpathy methods |
| `agentic-engineering` | Work in small, verifiable coding increments |
| `autoresearch` | Run iterative research and experiment loops |
| `education-first` | Turn complex topics into teachable projects |
| `idea-files` | Capture ideas as implementation-ready briefs |
| `llm-simulator` | Stress-test decisions with opposing viewpoints |
| `llm-wiki` | Build and maintain an LLM-assisted knowledge base |
| `meta-reflection` | Review AI's effect on skills and work habits |
| `minimalism` | Reduce unnecessary code and dependencies |
| `output-evolution` | Choose structured, rendered formats for outputs |
| `practice-environments` | Build safe agent practice and evaluation loops |
| `supply-chain-hygiene` | Review dependency and package risks |
| `system-prompt-learning` | Encode proven strategies in system prompts |
| `understanding-first` | Verify and understand agent-produced work |
| `vibe-to-agentic` | Harden a prototype through focused iterations |
| `guidelines` | Apply concise coding behavior guidelines |

## Tradeoff Note

These guidelines bias toward **caution over speed**. For trivial tasks (simple typo fixes, obvious one-liners), use judgment — not every change needs the full rigor.

The goal is reducing costly mistakes on non-trivial work, not slowing down simple tasks.

## License

MIT. See [LICENSE](LICENSE); each skill's own `LICENSE` file governs that skill's included material.
