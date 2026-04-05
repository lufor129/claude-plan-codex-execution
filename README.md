# claude-plan-codex-execution

A Claude Code skill that orchestrates multi-agent product development: **Claude Opus 4.6 plans**, **OpenAI Codex executes in parallel**, and **Opus reviews before you merge**.

## How it works

```
Your requirement
      │
      ▼
[Opus 4.6] Decomposes into parallelizable tasks (task manifest JSON)
      │
      ▼
[Wave 1] Codex agent × N  ──── isolated git worktrees ────▶ commit
[Wave 2] Codex agent × M  ──── (after Wave 1 merges)  ────▶ commit
      │
      ▼
[Opus 4.6] Cross-reviews all diffs (conflicts, consistency, completeness)
      │
      ▼
[You] Review gate — see diffs, open in editor, approve or abort
      │
      ▼
Auto-merge in recommended order + macOS notification
```

Each Codex agent runs in its own **git worktree**, so parallel agents never step on each other's files.

## Prerequisites

- [Claude Code](https://claude.ai/code) with the [Codex plugin](https://github.com/openai/codex-plugin-cc) installed
- OpenAI Codex authenticated (`codex login`)
- macOS (for notifications via `osascript`)

## Installation

```bash
# Clone into your Claude Code skills directory
git clone https://github.com/lufor129/claude-plan-codex-execution \
  ~/.claude/skills/opus-codex-orchestrator
```

Then restart Claude Code — the skill will appear automatically.

## Usage

Just describe what you want to build:

```
build me a restaurant recommendation website for Hsinchu
```

Or trigger explicitly:

```
orchestrate: build a REST API with auth, CRUD endpoints, and tests
```

Claude will ask for a target git repo, then Opus plans, Codex executes, and you review before anything merges.

## What Opus plans

Opus decomposes your requirement into a **task manifest** with:
- `goal` — one-sentence summary
- `shared_context` — types, conventions, file structure all agents must follow
- `tasks[]` — each with title, description, success criteria, file scope, and dependency ordering

Example manifest for a Next.js app:

```json
{
  "goal": "Build a Hsinchu restaurant recommendation website",
  "shared_context": "Next.js 14 App Router, TypeScript, Tailwind...",
  "tasks": [
    { "id": "task-1", "title": "Scaffold + data", "depends_on": [] },
    { "id": "task-2", "title": "Homepage", "depends_on": ["task-1"] },
    { "id": "task-3", "title": "Detail page", "depends_on": ["task-1"] },
    { "id": "task-4", "title": "Search page", "depends_on": ["task-1", "task-2"] }
  ]
}
```

Tasks 2 and 3 run **in parallel** (Wave 2). Task 4 waits for both.

## Lessons from testing

| Issue | Fix applied |
|-------|-------------|
| Codex stops to propose design | Prompt explicitly forbids it |
| Codex doesn't auto-commit | Skill commits after each wave |
| `next.config.ts` not supported | Scaffold task now validates `npm run dev`, not just `npm run build` |
| No visibility into progress | macOS notifications after each wave + user review gate before merge |

## Skill structure

```
opus-codex-orchestrator/
└── SKILL.md    — full orchestration instructions for Claude
```
