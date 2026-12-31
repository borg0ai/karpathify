---
name: minimalism
description: 'Apply Karpathy-style minimalism and anti-dependency principles to code and system design. Use this skill when the user wants to reduce dependencies, avoid supply chain risks, rewrite something in pure Python or minimal code, audit a project for bloat, design agent-native CLI tools, or says "too many dependencies", "minimize deps", "pure python", "yoink this", "vibe code this", "no frameworks", "agent-native design". Based on 28k-like litellm attack post and 25k-like 243-line GPT post.'
license: MIT
metadata:
  author: Albert Li
  source: https://github.com/borg0ai/karpathify
  related-skills: agentic-engineering, supply-chain-hygiene, vibe-to-agentic, education-first
---

# Skill 4: Minimalism & Agent-Native Design（极简主义 + 代理原生设计）

> Source: https://x.com/karpathy/status/2036487306585268612 | https://x.com/karpathy/status/2021694437152157847
> litellm supply chain attack (~28k likes) | 243-line pure Python GPT (~25k likes)

## Core Principle

**Every dependency is a liability. Every abstraction you don't understand is a risk.**

Use a focused implementation when it is easier to understand and maintain than adding a dependency. Compare real security, maintenance, compatibility, and implementation costs for the project at hand.

And: design everything so an LLM agent can use it without friction — CLI-first, markdown-structured, zero magic.

## The Minimalism Decision Tree

Before `pip install` or `npm install` anything:

```
Q1: Can I implement the needed behavior simply with acceptable correctness and maintenance cost?
    → YES: Compare a focused implementation with the dependency's cost.
    → NO: Continue to Q2

Q2: What dependency, maintenance, security, and compatibility costs does this package add?
    → Evaluate costs against project constraints; dependency count alone is not a cutoff.

Q3: Is there credible security and maintenance evidence for this package?
    → YES: Use it, but still pin version
    → NO: Investigate alternatives and report unresolved risk before recommending adoption.
```

## Dependency Audit Prompt

Run this before adding anything to a project:

```
Audit this dependency for supply chain risk:

Package: [PACKAGE_NAME] v[VERSION]

1. List ALL transitive dependencies (not just direct)
2. Check for recent security advisories
3. Identify single-maintainer dependencies; use repository activity and project needs as context rather than treating popularity as a security measure
4. Check if the package does any network calls on import
5. Check if install scripts run arbitrary code (setup.py, postinstall hooks)

Risk score: LOW / MEDIUM / HIGH
Recommendation: USE / AVOID / IMPLEMENT_YOURSELF
```

## The "Yoink" Pattern (Karpathy's term)

Instead of installing a package, copy the specific function you need:

```
Given this package: [PACKAGE_URL or PASTE CODE]

Extract ONLY the function(s) I need for: [SPECIFIC_USE_CASE]

Requirements:
- Use the project's language and dependencies unless a standard-library-only implementation fits.
- Keep implementation proportionate; treat size targets as preferences, not hard limits.
- Add a comment: "# yoinked from [source] on [date]"
- Include a docstring explaining what it does

I need: [SPECIFIC_FUNCTION_NAME or DESCRIPTION]
```

## Agent-Native Design Principles

Make everything legible to LLM agents:

| ❌ Agent-Hostile | ✅ Agent-Native |
|----------------|----------------|
| GUI-only tools | CLI with clear flags |
| JSON config with magic keys | Commented YAML or Markdown config |
| Monolithic functions | Small, named, single-purpose functions |
| Error: "something went wrong" | Error: "Step 3 failed: expected X, got Y. Try: [suggestion]" |
| Relative paths everywhere | Explicit absolute paths |
| Stateful side effects | Pure functions with explicit IO |

## Minimal Implementation Template

When "yoinking" or implementing from scratch:

```python
#!/usr/bin/env python3
"""
[FUNCTION_NAME] — minimal implementation
yoinked/inspired from: [SOURCE]
date: [DATE]
dependencies: none (stdlib only)

Usage:
    python3 [filename].py [args]

Or import:
    from [filename] import [function]
"""

# ---- core implementation ---- (~100 lines max for core logic)

def function(input_value):
    """
    [One sentence description]

    Args:
        input_value: [type and description]
    Returns:
        [type and description]
    """
    # implementation
    pass


# ---- CLI entry point ----
if __name__ == "__main__":
    import sys
    if len(sys.argv) < 2:
        print("Usage: python3 [filename].py [input]")
        sys.exit(1)
    result = function(sys.argv[1])
    print(result)
```

## The 243-Line GPT Lesson

Karpathy implemented a full GPT training + inference in 243 lines of pure Python to prove a point: understanding the core matters more than using the abstracted version.

**Apply this to any tool you regularly use:**

```
Implement a minimal version of [TOOL/CONCEPT] from scratch.

Requirements:
- Pure Python, stdlib only
- Keep the example focused; no fixed line count
- Must demonstrate the core algorithm (not just wrap an API)
- Include inline comments explaining WHY each step works

This is for learning, not production.
Start with the simplest possible working version.
```

## Security Hygiene Checklist

```markdown
Before adding any dependency:
- [ ] Checked PyPI/npm for recent security advisories
- [ ] Reviewed available maintenance evidence and noted uncertainty
- [ ] Reviewed install scripts (setup.py, package.json scripts)
- [ ] Pinned exact version: package==1.2.3 (not ~=1.2)
- [ ] Checked transitive dep count (pip show --files or npm ls --all)
- [ ] Compared implementation effort and maintenance cost with adding the dependency

For existing projects:
- [ ] Run: pip-audit or npm audit
- [ ] Check for packages not in requirements.txt (pip freeze vs requirements diff)
- [ ] Verify no packages make network calls on import
```

## Workflow

**属于工作流：想法到上线（第3步）**

| 位置 | 上游 | 下游 |
|------|------|------|
| 第3步（瘦身） | agentic-engineering（实现后） | supply-chain-hygiene（安全审查） |

完整链路：idea-files → agentic-engineering → minimalism → supply-chain-hygiene → vibe-to-agentic

## Prompt Contract

```text
Audit this project/code for dependency minimalism: <PASTE_CODE_OR_DESCRIBE>. For each dependency: 1) What feature does it provide, and is that feature needed? 2) Could a focused implementation replace it at acceptable correctness and maintenance cost? 3) What transitive dependencies does it add? 4) What security or maintenance evidence exists, and what remains unknown? Recommend what to keep, replace, or investigate. Set dependency budgets only when the project has a real constraint.
```

## Verification Checklist

- [ ] 每个依赖都有存在理由（不是「方便」）
- [ ] 能用 < 200 行实现的已标记为「可 yoink」
- [ ] transitive dependency 总数在预算内
- [ ] 核心逻辑不依赖任何可能被删的包
- [ ] Agent 可以在只有 stdlib 的环境里跑核心功能
- [ ] CLI 入口简单明了（不需要额外工具就能用）
