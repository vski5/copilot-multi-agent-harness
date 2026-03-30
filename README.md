# 🤖 Multi-Agent Orchestrator Harness

> A production-ready **5-agent orchestrator skill** for [GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli) that extends Anthropic's [two-agent long-running harness](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) into a full multi-agent system with strict role separation, structured state handoff, and mandatory end-to-end verification.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 🏗️ What This Is

Anthropic's research on long-running agents identified a two-agent pattern (Initializer + Coding Agent) as the foundation for reliable multi-session AI coding. This skill extends that pattern into a **5-agent orchestrator** while keeping the same reliable backbone:

| Layer | Anthropic's Harness | This Skill |
|---|---|---|
| State files | `claude-progress.txt`, `feature_list.json`, `init.sh`, git | `progress.md`, `feature_list.json`, `init.sh`, `agent_handover.md`, git |
| Agents | Initializer + Coding Agent | **Orchestrator + Planner + Coder + Tester + Reviewer** |
| Feature tracking | JSON with `passes: true/false` | Same + `implemented_by`, `tested_by`, `reviewed_by` |
| Testing | Prompted via coding agent | **Dedicated Tester Agent** — only it can set `passes: true` |
| Git commits | Coding agent commits when done | **Dedicated Reviewer Agent** — final clean commits only |
| Cross-session handoff | `claude-progress.txt` + git log | `progress.md` + `agent_handover.md` + git log |

---

## 🎭 The 5 Agents

```
Orchestrator → Planner → Coder → Tester → Reviewer → Orchestrator
                ↑                   |
                └───────────────────┘ (if tests fail, back to Coder)
```

| Agent | Role | Key Rule |
|---|---|---|
| **Orchestrator** | Traffic controller — decides next agent | Never writes code or runs tests |
| **Planner** | Creates/refines `feature_list.json` | Never writes implementation code |
| **Coder** | Implements exactly ONE feature | Never marks a feature as passing |
| **Tester** | Runs full e2e test suite | **ONLY one who can set `"passes": true`** |
| **Reviewer** | Code review + clean git commit | Never changes feature logic |

---

## 📦 Installation

### Option A: Personal Skill (works across all projects)

```bash
# macOS / Linux
mkdir -p ~/.copilot/skills
git clone https://github.com/vski5/copilot-multi-agent-harness.git \
  ~/.copilot/skills/multi-agent-orchestrator-harness

# Windows (PowerShell)
New-Item -ItemType Directory -Force "$env:USERPROFILE\.copilot\skills"
git clone https://github.com/vski5/copilot-multi-agent-harness.git `
  "$env:USERPROFILE\.copilot\skills\multi-agent-orchestrator-harness"
```

### Option B: Project Skill (travels with the repo)

```bash
mkdir -p .github/skills
git clone https://github.com/vski5/copilot-multi-agent-harness.git \
  .github/skills/multi-agent-orchestrator-harness
```

### Reload Skills in Active Session

If Copilot CLI is already running:

```
/skills reload
```

---

## 🚀 Activation

### Auto-activation

Copilot CLI will automatically use this skill when you describe a long-running coding project. The skill's description triggers it for prompts involving multi-session work, feature tracking, or multi-agent orchestration.

### Manual activation

Reference the skill directly in your prompt:

```
Use the /multi-agent-orchestrator-harness skill to build a clone of claude.ai
```

### Role switching

Once active, switch agent roles with the `@role:` directive:

```
@role: Coder
@target: feat-005
@context: Implement the dark mode toggle
```

Available roles: `@role: Orchestrator`, `@role: Planner`, `@role: Coder`, `@role: Tester`, `@role: Reviewer`

---

## 📂 File Structure

```
multi-agent-orchestrator-harness/
├── SKILL.md                          ← Main skill (loaded by Copilot CLI)
├── README.md                         ← This file
├── templates/
│   ├── feature_list.json.template    ← Scaffold for new projects
│   ├── progress.md.template          ← Session log template
│   ├── init.sh.template              ← Dev environment setup script
│   └── agent_handover.md.template    ← Role transition log template
└── examples/
    └── claude-ai-clone/
        └── feature_list.json         ← 15-feature demo (claude.ai clone)
```

---

## 🔄 How a Session Works

```
Session Start (ALWAYS):
  1. Run pwd → git log --oneline -20 → read progress.md → read agent_handover.md
  2. Run init.sh (start dev server, install deps)
  3. Read feature_list.json → count passing/failing features
  4. Orchestrator decides next agent role
  5. Announce: "🎭 ROLE: [X] | SESSION: [N] | TARGET: feat-XXX | PROGRESS: X/Y"

Coder Phase:
  → Implements EXACTLY ONE feature
  → WIP git commit
  → Hands to Tester

Tester Phase:
  → Runs FULL test suite (unit + integration + e2e + browser automation)
  → ONLY sets "passes": true after all verification steps pass
  → Hands to Reviewer (if pass) or back to Coder (if fail)

Reviewer Phase:
  → Code review, cleanup, docs update
  → Final clean git commit
  → Updates progress.md and agent_handover.md
  → Verifies clean git state before session end
```

---

## 📋 State Files

| File | Purpose |
|---|---|
| `feature_list.json` | Ground truth — all features, their specs, and pass/fail status |
| `progress.md` | Chronological log — all sessions, all agents |
| `agent_handover.md` | Role transition log — context for next agent/session |
| `init.sh` | Environment setup — run at start of every session |

---

## 🛡️ Key Rules (The Non-Negotiables)

1. **One feature at a time.** Coder never works on two features simultaneously.
2. **Tester owns `"passes": true`.** No other agent may set this.
3. **Full test suite always.** Never just unit tests — full e2e required before passing.
4. **Clean git state at session end.** Reviewer verifies before declaring done.
5. **Never delete features.** `feature_list.json` only grows, never shrinks.
6. **Session Start Ritual is mandatory.** Every session reads all state files first.
7. **Project isn't done until all features pass.** No early victory declarations.

---

## 🗺️ Example: claude.ai Clone

The `examples/claude-ai-clone/feature_list.json` file contains 15 features spanning:

- Core chat functionality (feat-001 to feat-005)
- Visual features: dark mode, markdown rendering, code highlighting (feat-006 to feat-008)
- UX features: delete/rename conversations (feat-009 to feat-010)
- Quality: responsive layout, keyboard accessibility (feat-011 to feat-012)
- Performance: 100+ message handling (feat-013)
- Robustness: error handling, XSS prevention (feat-014 to feat-015)

---

## 🔭 Recommended Extensions

| Extension | Purpose |
|---|---|
| **Memory Agent** | Long-term project knowledge base (architectural decisions, patterns) |
| **Security Agent** | SAST/DAST scanning after Coder, before Tester |
| **DevOps Agent** | CI/CD, Docker, deployment configuration |
| **Cost-Control Agent** | Token usage monitoring and session throttling |
| **UX Agent** | Screenshot-based visual review + WCAG compliance |
| **Dependency Agent** | CVE scanning, license compliance, update management |

---

## 📖 Background Reading

- [Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Agent SDK Quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding)
- [GitHub Copilot CLI Skills Docs](https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-skills)

---

## License

MIT — see [LICENSE](LICENSE) for details.
