---
name: opus-codex-orchestrator
description: >
  Multi-agent product orchestrator: Claude Opus 4.6 designs and decomposes requirements into parallel tasks,
  then spawns multiple Codex agents to execute them concurrently in isolated git worktrees, followed by
  an Opus-led review and a user-gated integration step. Use this skill whenever the user wants to build a
  product, feature, or codebase from a high-level requirement, or says things like "build me", "orchestrate",
  "multi-agent build", "parallel agents", or "opus + codex". Trigger proactively for any non-trivial coding
  task that benefits from parallel agent execution.
---

# Opus + Codex Multi-Agent Orchestrator

Four-phase pipeline:

1. **Plan** — Opus analyzes requirements and outputs a structured task manifest
2. **Execute** — Codex agents run in parallel, each isolated in a git worktree
3. **Review** — Opus reviews all outputs; user approves before merge
4. **Integrate** — Merge approved branches in recommended order

---

## Prerequisites

Before starting:
- Confirm current directory is a git repository
- Run: `node $(ls ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs | head -1) setup`
- Save the companion path: `CODEX=$(ls ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs | head -1)`

If Codex is not authenticated, tell user to run `! codex login` first.

---

## Phase 1 — Opus Planning

Collect repo context first:
```bash
git log --oneline -10
find src -name "*.ts" -o -name "*.tsx" 2>/dev/null | head -30
```

Use the `Agent` tool with `model: "opus"` and this prompt:

```
You are a senior software architect. Analyze the following requirement and decompose it into
independent, parallelizable tasks suitable for autonomous Codex agents.

Requirement:
$REQUIREMENT

Repository context:
$REPO_CONTEXT

Output ONLY a valid JSON block (no markdown fences, no explanation) with this exact structure:
{
  "goal": "<one-sentence summary>",
  "shared_context": "<architectural decisions, type definitions, naming conventions ALL tasks must follow>",
  "tasks": [
    {
      "id": "task-1",
      "title": "<short title>",
      "description": "<specific files, functions, interfaces Codex must implement>",
      "success_criteria": "<verifiable: tests pass, file exists, function signature matches>",
      "files_scope": ["<files this task will touch>"],
      "depends_on": []
    }
  ]
}

Rules:
- Each task must be completable independently
- Tasks touching same files MUST be sequential (use depends_on)
- Maximum 6 tasks total
- Each description must have enough context for Codex to work without asking questions
- shared_context must define all shared types, file structure, and naming conventions
```

Parse JSON from response. If malformed, ask Opus to retry outputting only the JSON block.

---

## Phase 2 — Parallel Codex Execution

### 2a. Compute wave order

Group tasks by `depends_on`:
- Wave 1: tasks with empty `depends_on`
- Wave 2: tasks whose all dependencies are in Wave 1
- etc.

Execute each wave fully before starting the next.

### 2b. Create worktrees for current wave

Each task gets its own isolated git worktree. The base branch must be the **already-committed** branch of its dependencies (or main/HEAD for Wave 1).

```bash
# Wave 1 — base off main
git worktree add /tmp/orchestrator-TASK_ID -b orchestrator/TASK_ID HEAD

# Wave 2+ — base off the dependency's committed branch
git worktree add /tmp/orchestrator-TASK_ID -b orchestrator/TASK_ID orchestrator/DEP_TASK_ID
```

If `git worktree add` fails because branch already exists:
```bash
git worktree add /tmp/orchestrator-TASK_ID orchestrator/TASK_ID
```

### 2c. Build Codex prompt

Template for each task:
```
IMPORTANT: Do NOT propose a design, ask for approval, or output "Proposed Design".
Implement everything directly and immediately without any confirmation step.

SHARED CONTEXT:
{shared_context}

YOUR TASK ({task.title}):
{task.description}

SUCCESS CRITERIA (your output must satisfy all of these):
{task.success_criteria}

Implementation rules:
- Write real, working code — no placeholders or TODOs
- Follow the conventions in SHARED CONTEXT exactly
- Only modify files in: {task.files_scope}
- If this is a scaffold/setup task: verify with BOTH `npm run build` AND `npm run dev` (start dev server, confirm it starts without errors, then stop it). Fix any config or runtime errors before finishing. 

### 2d. Dispatch all tasks in wave as background jobs

```bash
/usr/local/bin/node $CODEX task --background --write --cwd /tmp/orchestrator-TASK_ID "PROMPT" 2>&1
```

Collect the returned job ID (e.g. `task-abc123`) for each task.
Store mapping: `task_id → job_id → worktree_path`.

### 2e. Wait for wave completion + notify

Poll all jobs in the wave in parallel (run each in background, then wait):
```bash
/usr/local/bin/node $CODEX status JOB_ID --wait --cwd /tmp/orchestrator-TASK_ID 2>&1 &
# ... repeat for each job in wave
wait
```

After all jobs complete, **send macOS notification**:
```bash
osascript -e 'display notification "Wave N complete — N tasks finished" with title "Opus-Codex Orchestrator" sound name "Glass"'
```

### 2f. Commit each completed task

Codex does not auto-commit. After each wave finishes, commit in each worktree:
```bash
cd /tmp/orchestrator-TASK_ID
git add -A
git commit -m "feat(TASK_ID): TASK_TITLE"
```

If `git status` shows nothing to commit, Codex may have already committed — check `git log --oneline -3`.

### 2g. Handle Codex approval prompts

If `result JOB_ID` shows "Proposed Design" and status is `completed` but no files changed, Codex stopped to ask for approval. Resume with:
```bash
/usr/local/bin/node $CODEX task --background --write --cwd /tmp/orchestrator-TASK_ID --resume-last "approve" 2>&1
```
Then wait and commit as in 2e–2f.

### 2h. Handle failures

If a task's status is not `"completed"` after waiting:
1. Show user the rawOutput from `result JOB_ID`
2. Use `AskUserQuestion` to ask: retry / skip / abort
3. Retry: dispatch fresh task with failure context appended to prompt

---

## Phase 3 — Opus Review + User Approval Gate

### 3a. Collect diffs

```bash
# For each task, relative to its base branch:
git -C /tmp/orchestrator-TASK_ID diff BASE_BRANCH..orchestrator/TASK_ID --stat
git -C /tmp/orchestrator-TASK_ID diff BASE_BRANCH..orchestrator/TASK_ID
```

### 3b. Opus cross-review

Use `Agent` tool with `model: "opus"`:

```
You are a senior code reviewer. Review these parallel agent outputs.

Goal: {manifest.goal}
Shared context: {manifest.shared_context}

Tasks and their diffs:
{per_task_diff_summary}

Assess:
1. CONFLICTS: Same files modified incompatibly?
2. CONSISTENCY: All tasks follow shared_context conventions?
3. COMPLETENESS: Each task meets its success_criteria?
4. INTEGRATION: Correct merge order?

Output:
- Overall: PASS or NEEDS_FIXES
- Per-task: pass/fail + one-line reason
- Recommended merge order
- Any specific fixes needed
```

### 3c. User review gate

**Always ask the user before merging**, regardless of Opus's verdict.

Present a summary table:
```
## Review Complete — Pending Your Approval

Goal: {manifest.goal}
Opus verdict: PASS / NEEDS_FIXES

| Task | Files changed | Opus verdict |
|------|---------------|--------------|
| task-1: {title} | +N/-M lines | ✓ pass |
| task-2: {title} | +N/-M lines | ✓ pass |

Options:
1. Merge all — proceed with integration
2. Show diff for a specific task — display full diff
3. Open worktree in editor — path: /tmp/orchestrator-TASK_ID
4. Abort — leave branches as-is for manual review
```

Use `AskUserQuestion` to ask the user which option they want.

**If user wants to see diff:**
```bash
git -C /tmp/orchestrator-TASK_ID diff BASE_BRANCH..orchestrator/TASK_ID
```
Show the output, then ask again.

**If user wants to open in editor**, just tell them the worktree path.

**If user approves merge**, proceed to Phase 4.

---

## Phase 4 — Integration

### 4a. Merge in recommended order

```bash
cd REPO_ROOT
git merge orchestrator/task-1 --no-ff -m "merge: task-1 - {title}"
git merge orchestrator/task-2 --no-ff -m "merge: task-2 - {title}"
# ... in Opus-recommended order
```

If merge conflict occurs: stop, show the conflict to the user, ask how to resolve before continuing.

### 4b. Cleanup

```bash
git worktree remove /tmp/orchestrator-TASK_ID --force
git branch -d orchestrator/TASK_ID
```

### 4c. macOS notification

```bash
osascript -e 'display notification "Orchestration complete — all branches merged" with title "Opus-Codex Orchestrator" sound name "Hero"'
```

---

## Final Output to User

```
## Orchestration Complete

**Goal**: {manifest.goal}

**Tasks**: N tasks across W waves
| Task | Status | Lines changed |
|------|--------|--------------|
| task-1: {title} | ✓ merged | +N/-M |
| task-2: {title} | ✓ merged | +N/-M |

**Opus review**: PASS
**Merged**: orchestrator/task-1, orchestrator/task-2 → main

{Opus next-steps suggestions}
```

---

## Error Recovery Reference

| Situation | Action |
|-----------|--------|
| Opus returns malformed JSON | Ask Opus to output only the JSON block, retry |
| Codex stops at "Proposed Design" | Resume with `--resume-last "approve"` |
| Codex makes no file changes | Check `git status`; if empty, prompt was too vague — retry with more specific description |
| Worktree base is wrong (missing task-N files) | Ensure dependency branch is committed before creating dependent worktree |
| `git worktree add` fails (branch exists) | `git worktree add /tmp/... existing-branch` |
| Codex job times out (4 min) | Re-poll `status JOB_ID`; if still running, wait; if stuck, cancel and retry |
| Merge conflict after review passes | Stop, show conflict to user, dispatch Codex fix task or resolve manually |
| >6 tasks in manifest | Ask Opus to consolidate — more tasks = more merge risk |
