<p align="center">
  <img src="https://ormus.solutions/mascot/pixellab_liquid_to_phoenix.gif" alt="Calcinate Skills" width="128" style="image-rendering: pixelated;" />
</p>

<h1 align="center">Calcinate Skills</h1>

<p align="center">
  <em>A CLAUDE.md for the Calcination operation — Stage 1 of the Magnum Opus. Burn project bloat to reveal essence: intent-anchored, multi-agent, reversible, surgical bloat removal.</em>
</p>

<p align="center">
  <a href="https://github.com/HermeticOrmus/calcinate-skills/stargazers"><img src="https://img.shields.io/github/stars/HermeticOrmus/calcinate-skills?style=flat-square&color=aa8142" alt="Stars" /></a>
  <a href="https://github.com/HermeticOrmus/calcinate-skills/blob/main/LICENSE"><img src="https://img.shields.io/github/license/HermeticOrmus/calcinate-skills?style=flat-square&color=aa8142" alt="License" /></a>
  <a href="https://github.com/HermeticOrmus/calcinate-skills/commits"><img src="https://img.shields.io/github/last-commit/HermeticOrmus/calcinate-skills?style=flat-square&color=aa8142" alt="Last Commit" /></a>
  <img src="https://img.shields.io/badge/Claude_Code-aa8142?style=flat-square&logo=anthropic&logoColor=white" alt="Claude Code" />
</p>

---

> **A single `CLAUDE.md` for the Calcination operation — Stage 1 of the seven-stage Magnum Opus. Burn project bloat to reveal essence.**

> *"That which does not serve the Work must burn."*

Install with one line: see [Install](#install).

## What is Calcination?

The destructive operation. It does not add features. It does not refactor for elegance. It identifies what doesn't belong and burns it — anchored to a declared intent.

Element: Fire 🜂 · Stage: Nigredo · Companion: [`coagulate`](https://github.com/HermeticOrmus/magnum-opus-skills) (the constructive counter)

## Position in the seven-stage cycle

```
1. Calcination 🜂 — Burn what doesn't serve         ← YOU ARE HERE
2. Dissolution 🜄 — Let understanding flow
3. Separation 🜁 — Gold from dross
4. Conjunction ☌ — Unite opposites
5. Fermentation 🜅 — Rebirth through trial
6. Distillation ⊚ — Refine to wisdom
7. Coagulation 🜍 — Crystallize into form
```

Calcination is the opening move. It works standalone (a project that has gotten fat) or as the gateway to the full Magnum Opus pipeline (see [`magnum-opus-skills`](https://github.com/HermeticOrmus/magnum-opus-skills)).

## Hard rules

- No deletion without three-layer intent (Business + Architectural + Stylistic)
- Reversible by construction (git per item)
- Verify after every step (tests + build pass)
- No batch removal (item by item)
- Agent surfaces, user approves

Full content: [`CLAUDE.md`](CLAUDE.md).

## What gets burned

Four parallel scans:

1. **Code rot** — unreferenced functions, dead branches, stale TODOs
2. **Structural bloat** — abstractions that didn't materialize, dumping grounds
3. **Dependency bloat** — single-use packages, overlapping libs, security debt
4. **Documentation + test bloat** — docs for features that don't exist, tests of the framework

## Install

One line, as a Claude Code plugin:

```bash
claude plugin install calcinate --marketplace HermeticOrmus/calcinate-skills
```

This adds the repo as a marketplace and installs its one plugin. The skill is then `/calcinate:calcinate`.

The same in two steps:

```bash
claude plugin marketplace add HermeticOrmus/calcinate-skills
claude plugin install calcinate@calcinate-skills
```

For other agents, with the [`skills` CLI](https://skills.sh/docs), run in your project:

```bash
npx skills add HermeticOrmus/calcinate-skills
```

It copies the skill to `.agents/skills/calcinate` in that project and links it for Claude Code.

### Manual install

Take only the `CLAUDE.md`:

```bash
curl -o CLAUDE.md https://raw.githubusercontent.com/HermeticOrmus/calcinate-skills/main/CLAUDE.md
```

Or copy the skill folder by hand:

```bash
git clone https://github.com/HermeticOrmus/calcinate-skills
mkdir -p ~/.claude/skills
cp -r calcinate-skills/skills/calcinate ~/.claude/skills/
```

Or use the [Cursor rule](.cursor/rules/calcinate.mdc).

## When to use

- A project that has gotten fat (6+ months of accretion)
- Before a major refactor (calcinate first; refactor on essence)
- Before handoff (next maintainer shouldn't inherit dead code)
- Onboarding (do it with new hires; they see what doesn't belong)
- Post-acquisition (align acquired codebase to new intent)

## When NOT to use

- During active feature work
- On code you don't understand
- On regulated code (audit trails beyond git)
- On someone else's project without their three-layer intent

## See also

- [`magnum-opus-skills`](https://github.com/HermeticOrmus/magnum-opus-skills) — the full 7-stage cycle
- [`hermetic-laws-skills`](https://github.com/HermeticOrmus/hermetic-laws-skills) — the principle framing
- [`vibe-engineer-skills`](https://github.com/HermeticOrmus/vibe-engineer-skills) — directing AI codegen well

## License

MIT.

---

## Part of the Libre Open-Source Stack for Claude Code

This repository is part of a growing family of open-source toolkits for Claude Code.

### Libre suite — comprehensive plugin bundles

- [LibreUIUX-Claude-Code](https://github.com/HermeticOrmus/LibreUIUX-Claude-Code) — UI/UX development (152 agents, 70 plugins, 76 commands, 74 skills)
- [LibreArch-Claude-Code](https://github.com/HermeticOrmus/LibreArch-Claude-Code) — Software architecture and system design
- [LibreCopy-Claude-Code](https://github.com/HermeticOrmus/LibreCopy-Claude-Code) — Technical writing and documentation engineering
- [LibreDevOps-Claude-Code](https://github.com/HermeticOrmus/LibreDevOps-Claude-Code) — DevOps engineering and infrastructure automation
- [LibreEmbed-Claude-Code](https://github.com/HermeticOrmus/LibreEmbed-Claude-Code) — Embedded systems, firmware, and IoT development
- [LibreFinTech-Claude-Code](https://github.com/HermeticOrmus/LibreFinTech-Claude-Code) — Financial technology development
- [LibreGEO-Claude-Code](https://github.com/HermeticOrmus/LibreGEO-Claude-Code) — AI-search optimization (ChatGPT, Perplexity, Gemini, Google AI Overviews)
- [LibreGameDev-Claude-Code](https://github.com/HermeticOrmus/LibreGameDev-Claude-Code) — Game development across Godot, Unity, Unreal
- [LibreMLOps-Claude-Code](https://github.com/HermeticOrmus/LibreMLOps-Claude-Code) — ML engineering and AI operations
- [LibreMobileDev-Claude-Code](https://github.com/HermeticOrmus/LibreMobileDev-Claude-Code) — Mobile app development (Flutter, React Native, native iOS, native Android)
- [LibreSecOps-Claude-Code](https://github.com/HermeticOrmus/LibreSecOps-Claude-Code) — Security operations
- [LibreSessionFlow-Claude-Code](https://github.com/HermeticOrmus/LibreSessionFlow-Claude-Code) — Session lifecycle: handoff, pickup, absorb, explore, close

### Skills mini-repos — single CLAUDE.md drop-ins

- [vibe-engineer-skills](https://github.com/HermeticOrmus/vibe-engineer-skills) — Direct AI codegen well: hypothesis before help, scoped prompts, validate before accepting
- [markdown-discipline-skills](https://github.com/HermeticOrmus/markdown-discipline-skills) — Strip AI-slop from markdown (no em dashes, no marketing fluff)
- [shell-safety-skills](https://github.com/HermeticOrmus/shell-safety-skills) — `set -euo pipefail` discipline plus 15 failure-mode examples
- [commit-standard-skills](https://github.com/HermeticOrmus/commit-standard-skills) — Ormus Commit Standard v1.0 plus commit-msg hook and commitlint
- [unwoke-skills](https://github.com/HermeticOrmus/unwoke-skills) — Strip AI theater (ten sins to eliminate, symmetric engagement)
- [python-conventions-skills](https://github.com/HermeticOrmus/python-conventions-skills) — Modern Python 3.11+ (types, pathlib, async, ruff, mypy, uv)
- [typescript-conventions-skills](https://github.com/HermeticOrmus/typescript-conventions-skills) — TypeScript strict mode, discriminated unions, Result types
- [hermetic-laws-skills](https://github.com/HermeticOrmus/hermetic-laws-skills) — Seven Hermetic Principles applied to engineering
- [riper-workflow-skills](https://github.com/HermeticOrmus/riper-workflow-skills) — Research / Innovate / Plan / Execute / Review systematic dev
- [six-day-cycle-skills](https://github.com/HermeticOrmus/six-day-cycle-skills) — Sustainable shipping cadence with mandatory rest
- [token-optimization-skills](https://github.com/HermeticOrmus/token-optimization-skills) — Claude Code token and context optimization
- [osint-skills](https://github.com/HermeticOrmus/osint-skills) — OSINT research methodology (multi-wave investigative spiral)
- [claude-md-overhaul-skills](https://github.com/HermeticOrmus/claude-md-overhaul-skills) — Audit CLAUDE.md and MEMORY.md against caps
- [session-handoff-skills](https://github.com/HermeticOrmus/session-handoff-skills) — Session handoff and pickup discipline
- [naming-skills](https://github.com/HermeticOrmus/naming-skills) — Product naming methodology (mine the brand's vocabulary)
- [magnum-opus-skills](https://github.com/HermeticOrmus/magnum-opus-skills) — Seven-stage alchemy applied to project transformation
- [mem-search-skills](https://github.com/HermeticOrmus/mem-search-skills) — Search claude-mem cross-session memory: search, filter, fetch
- [hypothesis-debugging-skills](https://github.com/HermeticOrmus/hypothesis-debugging-skills) — Hypothesis-driven debugging: reproduce, isolate, test, fix
- [vibe-proof-skills](https://github.com/HermeticOrmus/vibe-proof-skills) — Security hardening for vibe-coded full-stack apps
- [tdd-skills](https://github.com/HermeticOrmus/tdd-skills) — Test-driven development (Red-Green-Refactor) for JS/TS and Python
- [mars-skills](https://github.com/HermeticOrmus/mars-skills) — Production-readiness audit: the five mortal sins of vibe-coded MVPs
- [git-workflow-skills](https://github.com/HermeticOrmus/git-workflow-skills) — Clean git workflow: branch, atomic commits, reviewable PRs
- [code-review-skills](https://github.com/HermeticOrmus/code-review-skills) — Domain-aware code review: classify the code, then focus
- [code-comprehension-skills](https://github.com/HermeticOrmus/code-comprehension-skills) — Understand an unfamiliar codebase fast
- [dx-audit-skills](https://github.com/HermeticOrmus/dx-audit-skills) — Audit developer experience: docs, onboarding, tooling friction
- [setup-env-skills](https://github.com/HermeticOrmus/setup-env-skills) — Set up a project's development environment
- [automate-skills](https://github.com/HermeticOrmus/automate-skills) — Turn repetitive tasks into reliable automation scripts
- [quick-fix-skills](https://github.com/HermeticOrmus/quick-fix-skills) — Fast troubleshooting for common issues
- [prime-context-skills](https://github.com/HermeticOrmus/prime-context-skills) — Prime project context at the start of a session
- [auto-docs-skills](https://github.com/HermeticOrmus/auto-docs-skills) — Generate and maintain project documentation
- [learning-skills](https://github.com/HermeticOrmus/learning-skills) — Learn any technology: roadmaps, explanations, practice, cheatsheets, comparisons
- [linux-sysadmin-skills](https://github.com/HermeticOrmus/linux-sysadmin-skills) — Linux system administration: security, performance, diagnostics, monitoring, maintenance

### Template source

- [andrej-karpathy-skills](https://github.com/HermeticOrmus/andrej-karpathy-skills) — the canonical single-file CLAUDE.md pattern (fork of jiayuan_jy's original)

Star the family, not just one — that's how the suite stays coherent.
