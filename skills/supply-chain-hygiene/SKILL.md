---
name: supply-chain-hygiene
description: 'Apply rigorous supply chain security hygiene to software projects — audit dependencies, detect risks, minimize attack surface. Use this skill when the user wants to audit project dependencies, is concerned about supply chain attacks, wants to set up secure dependency management, needs to review a requirements.txt or package.json, or says "dependency audit", "supply chain risk", "check packages", "secure dependencies", "pin versions", "check pypi". Based on Karpathy 28k-like litellm supply chain post.'
license: MIT
metadata:
  author: Albert Li
  source: https://github.com/borg0ai/karpathify
  related-skills: minimalism, agentic-engineering, vibe-to-agentic, understanding-first
---

# Skill 11: Supply Chain & Security Hygiene（供应链安全卫生）

> Source: https://x.com/karpathy/status/2036487306585268612
> "Software horror: litellm PyPI supply chain attack" — ~28k likes

## Core Principle

**Every dependency is a door you didn't build, maintained by someone you don't know.**

The litellm incident Karpathy flagged: a widely-used LLM library got compromised via its transitive dependencies. If your project pulled litellm, you were exposed — and you probably didn't even know litellm was in your stack until it was too late.

Karpathy's response: minimize deps, prefer simple implementations, audit everything.

## The Full Dependency Audit

Run this for any project before deployment or after any dependency update:

```
Perform a full supply chain security audit for this project.

Dependency file contents:
[PASTE requirements.txt / package.json / Gemfile / go.mod]

For each direct dependency, analyze:
1. Maintainer health: single maintainer? Last commit? GitHub stars?
2. Transitive depth: how many packages does it pull in?
3. Install-time code execution: does it run arbitrary code on install?
4. Network calls on import: does importing trigger outbound connections?
5. Version pinning: are we using exact versions or ranges?

Risk assessment per package:
- HIGH RISK: (list criteria)
- MEDIUM RISK: (list criteria)
- LOW RISK: (list criteria)

Priority actions: [what to fix first]
```

## The 5-Minute Pre-Install Check

Before adding any new package:

```
Security pre-check for: [PACKAGE NAME] v[VERSION]

1. PyPI/npm stats: weekly downloads? Known? Established?
2. GitHub: https://github.com/[owner/repo] — stars, last commit, open issues?
3. Transitive deps: run `pip show [package]` or `npm ls [package]` — how deep does it go?
4. setup.py / postinstall: does it run code on install?
5. Import-time behavior: what does `import [package]` actually do?

Risk verdict: SAFE / VERIFY_FURTHER / AVOID
Alternative: if risky, what can I use instead or implement myself?
```

## Requirements File Hardening

Review a loose requirements file and recommend pinning appropriate to the project's package manager and deployment needs:

```
Harden this requirements.txt / package.json for production security.

Current file:
[PASTE FILE]

Output a new version that:
1. Pins all packages to exact versions (== not ~=)
2. Adds a comment for each package: what it's used for, why we need it
3. Flags any packages that could be eliminated with minimal effort
4. Groups by category: core / dev / testing
5. Adds a header comment with: last audited date, total dep count, audit command to run

Also: suggest a read-only vulnerability check. Treat commands that modify manifests or lockfiles as changes requiring authorization.
```

## The Minimal Dependency Philosophy

For each feature you're about to add via a package:

```
I'm about to add [PACKAGE] to solve [PROBLEM].

Before I do: help me evaluate if I should implement this myself instead.

The function I need: [SPECIFIC FUNCTION/CAPABILITY]

Can the project's standard library meet this need at acceptable correctness and maintenance cost? YES / NO / UNKNOWN.
Would one focused function be simpler to maintain? YES / NO / UNKNOWN.

If yes to either: write the minimal implementation I need.
If no: confirm the package is the right choice and suggest the safest way to import it.
```

## Containerization + Isolation Template

For any project that pulls external dependencies:

```dockerfile
# Dockerfile template — minimal, audited, isolated
FROM python:3.11-slim  # pin exact base image

# Create non-root user
RUN useradd -m -u 1000 appuser

WORKDIR /app

# Copy ONLY requirements first (layer caching)
COPY requirements.txt .

# Install with hash verification
RUN pip install --no-cache-dir --require-hashes -r requirements.txt

# Copy application code
COPY --chown=appuser:appuser . .

USER appuser

CMD ["python", "app.py"]
```

## Hash Verification

Generate a complete requirements file with valid hashes from the resolved dependency set using lockfile tooling. The `--require-hashes` flag fails if any dependency or hash is missing.

## Incident Response Checklist

If a supply chain compromise is suspected:

1. Identify affected package versions and environments; verify against lockfiles and deployment records.
2. Have the incident lead assess evidence, severity, containment authority, and notification requirements.
3. Contain active exposure when justified; coordinate service isolation with service owners.
4. Rotate credentials when evidence indicates they may have been exposed, coordinating with owners.
5. Preserve relevant logs and artifacts; assess data access and scope.
6. Remove or update affected dependencies after verifying a safe version; scan related systems.
7. Record decisions and follow-up actions. Set response timing according to severity and incident policy.

## Scanning Commands Reference

```bash
# Python
pip-audit                           # check for known vulns
pip freeze | pip-audit --stdin      # audit installed packages
safety check                        # alternative scanner

# Node.js
npm audit                       # read-only; npm audit fix changes manifests/lockfiles and needs authorization

# Check transitive deps
pip show [package]                  # see direct deps
pip-tree [package]                  # see full tree

# Generate hashed requirements
pip-compile --generate-hashes requirements.in
```

## Workflow

**属于工作流：想法到上线（第4步）**

| 位置 | 上游 | 下游 |
|------|------|------|
| 第4步（安全检查） | minimalism（瘦身后） | vibe-to-agentic（最终收尾） |

完整链路：idea-files → agentic-engineering → minimalism → supply-chain-hygiene → vibe-to-agentic

## Prompt Contract

```text
Audit this dependency before I install it: <PACKAGE_NAME> v<VERSION>. Produce: 1) Transitive dependency count and tree, 2) Maintainer activity (last commit, bus factor), 3) Known CVEs or security advisories, 4) Any postinstall hooks or network calls on import, 5) Safer minimal alternative (or "implement yourself in N lines"), 6) Pinned install command if approved. Risk score: LOW/MEDIUM/HIGH. Recommendation: USE/AVOID/IMPLEMENT_YOURSELF.
```

## Verification Checklist

- [ ] 所有依赖都有 pinned version（==，不是 >=）
- [ ] 已检查 transitive dependency 数量
- [ ] 无 postinstall hook 或已审查其内容
- [ ] 单一维护者的包已标记风险
- [ ] 对高风险依赖提供了自实现替代方案
- [ ] lockfile（requirements.txt / package-lock.json）已提交到 repo
