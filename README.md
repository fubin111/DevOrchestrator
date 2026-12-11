# dev-orchestrator — Self-Bootstrapping Development Orchestration Skill Pack

A ready-to-use development task orchestration skill pack. On any machine, it first tiers the task (T0-T3), resolves dependencies on demand (installs only what the task actually needs, degrades gracefully when installation fails), then delivers through a closed loop: "requirement confirmation → research & planning (by tier) → development → vulnerability detection → real-flow acceptance." Not for pure Q&A, queries, or tasks with no code changes.

## Quick Start

1. Copy the whole `dev-orchestrator/` directory into your skills root (pick one, matching your session product):
   - Trae CN: `<user home>/.trae-cn/skills/`
   - Claude Code: `~/.claude/skills/`
   - Project level: `<workspace>/.trae/skills/`
2. Tell the agent "develop feature X" (or type `/dev-orchestrator`) to trigger; the skill automatically enters Phase 0 bootstrap.
3. Confirm dependency installation (only when needed) and git commit authorization; T0/T1 tasks never trigger GitHub installs.

## Closed-Loop Pipeline Overview

```
Tiering             Classify T0-T3 first (file count / cross-stack / billing-auth-migration /
                    reverse-engineering risk); the tier decides the budget
Phase 0 Deps        Resolve only what this task uses (source/version/path registry)
                    → install only if missing (max 2) → degrade gracefully
                    → local equivalent skills first; unused deps are never probed or installed
Phase 1 Requirements T0: one-line restatement; T1: max 2 questions + compact confirmation;
                    T2/T3: grilling interviews → three-part confirmation sheet
                    → prior-question analysis → derived-need mining → baseline lock
Phase 2 Analysis    REA (binary/protocol/Web/JS) · craft-anything (multi-target evidence
                    research) · CLI-Anything (external software), on demand
Phase 3 Build       T0: main control implements directly; T1: one agent + one review;
                    T2/T3: preflight → branch isolation → per-task (implement → two-stage review
                    → fix-loop → commit) → whole-branch final review
Phase 4 Security    bughunter defensive review, hunt-* selected by attack surface, high-risk cleared
Phase 5 Acceptance  build/static gates → real-flow acceptance (browser interaction / real HTTP /
                    real driver) → FAIL bounce loop (max 3 rounds) → branch finish → report
Throughout          one-line progress briefing per phase + interruption recovery
                    (resume from artifacts, never redo PASSED phases)
```

## File Index

| File | Purpose |
|------|---------|
| `SKILL.md` | Orchestration main flow (Phases 0-5, retrospective audit mode, prohibitions) — authoritative at runtime |
| `references/dependencies.md` | Dependency registry, GitHub install manual, degradation strategy, dynamic acquisition admission criteria, evaluated-and-rejected list |
| `references/requirement-confirmation.md` | Three-part requirement confirmation sheet template (goals/risks/benefits + prior questions + derived needs + fused list) |
| `references/plan-template.md` | Mandatory plan document template (requirement baseline / research / analysis conclusions / design / task list / acceptance record) |
| `references/acceptance-checklist.md` | Acceptance checklist template (build gates + functional/regression/security items) |
| `references/preflight.md` | Pre-work preflight (working tree / baseline / task-conflict scan) |
| `references/implementer-prompt.md` / `task-reviewer-prompt.md` / `code-reviewer.md` | Prompt templates for implementer / per-task reviewer / branch final reviewer |
| `references/fix-loop.md` / `batching.md` | Review-failure fix loop / task parallel grouping |
| `references/retrospective-audit.md` | Retrospective audit mode: full-pipeline audit of completed tasks against this loop |
| `references/desktop-python-attack-surface.md` | pywebview desktop attack surface checklist (subprocess / path traversal / concurrency / secrets) |

## Dependency Skills (resolved on demand in Phase 0 — only what the task uses, see dependencies.md)

| Dependency | Source | Purpose |
|------------|--------|---------|
| superpowers-main | obra/superpowers | Methodology sub-skills: brainstorming/writing-plans/SDD/TDD etc. |
| orca-main | stablyai/orca | Orchestration model reference (kernel already ported) |
| claude-bughunter-main | elementalsouls/Claude-BugHunter | 85 hunt-* vulnerability detection skills |
| CLI-Anything-main | HKUDS/CLI-Anything | per-app CLI harnesses & generator for external software |
| aihero-skills-main | mattpocock/skills | grilling requirement interviews + GLOSSARY.md shared language |
| skill-creator | anthropics/skills | Executes the dependency installation flow |
| deep-research | dzhng/deep-research | Open-source deep research (fallback when the host plugin is absent) |
| anthropics/skills document skills | anthropics/skills | docx/pdf/xlsx deliverable export (on demand) |
| REA (rea-main) | morluto/rea | Reverse-engineering methodology manual layer, working with host MCP for binary/Web analysis; auto-degrades when absent |
| craft-anything | storytold/craft-anything | Pure-Rust reverse-research engine (CLI + MCP, 311 tools) for programs/mobile/games/websites/files; no SKILL.md, used via CLI |

## Maintenance

- Version drift: when a zip archive and an installed skill directory diverge, the installed directory wins; note the difference in the plan document registry.
- Capability gaps: for capabilities not covered by current dependencies, dynamically install from GitHub per the admission criteria in dependencies.md §5 and write back to the registry — the pack keeps composing and improving through use.
- Process improvements: friction found during retrospective audits is written back into SKILL.md.
