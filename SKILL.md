---
name: project-log
description: Initialize and update a human-readable project log under docs/logs/<branch>/. Creates OPERATIONS.md, COMMITS.md, DIFFICULTIES.md, and DECISIONS.md for the current git branch. Use this skill when the user says /project-log, asks to log work, document a decision, record a difficulty, or summarize what was done. Invoke whenever the user signals that a meaningful unit of work is complete and worth documenting. NEVER modifies CLAUDE.md, AGENTS.md, or any file outside docs/logs/.
---

# Project Log

Human-readable operational memory, per branch, structured for mkdocs.

## Invocation

This skill is **always invoked manually** — never triggered automatically. When called:

1. Detect current git branch (`git branch --show-current`)
2. Resolve the log directory: `docs/logs/<branch>/`
3. Create missing files from templates (never overwrite existing content)
4. If context is available (recent work, commits, errors), populate an entry immediately
5. If not, show the entry template and ask the user what to log

---

## Directory structure

```
docs/logs/
└── <branch>/
    ├── OPERATIONS.md    # Task execution journal — what was done and how
    ├── COMMITS.md       # Commit-level summary and intent
    ├── DIFFICULTIES.md  # Blockers, failures, root causes, resolutions
    └── DECISIONS.md     # Lightweight ADRs — why a path was chosen
```

> One directory per branch. On merge, the branch log folder lands in git history naturally.

---

## HARD CONSTRAINTS

- **NEVER** create or modify `CLAUDE.md`, `AGENTS.md`, or any file in `.claude/`
- **NEVER** touch any AI memory system (claude-mem or similar)
- **ONLY** write to `docs/logs/<branch>/`
- **ALWAYS** append — never overwrite existing entries
- **ALWAYS** create `docs/logs/<branch>/` if it doesn't exist (`mkdir -p`)

---

## File templates (first-time creation only)

### OPERATIONS.md

```markdown
# Operations Log — <branch>

Purpose: Task execution journal. What was done, which files were touched, which commands ran.

## Format
- ISO datetime entry header
- Bullet list: action, files, commands/checks

---
```

### COMMITS.md

```markdown
# Commits Log — <branch>

Purpose: Human-readable summary of commits and why they matter.

## Entry template
- Date:
- Commit:
- Scope:
- Why:
- Impact: (metrics, thresholds, behavior changes — omit if none)
- Datasets/targets impacted: (omit if not applicable)
- Follow-up:

---
```

### DIFFICULTIES.md

```markdown
# Difficulties Log — <branch>

Purpose: Track blockers, root causes, and resolution paths.

## Entry template
- Date:
- Context:
- Symptom:
- Root cause (suspected/confirmed):
- Fix applied:
- Validation result:
- Open risk:

---
```

### DECISIONS.md

```markdown
# Decisions Log — <branch>

Purpose: Lightweight ADRs. Why a path was chosen, what was rejected.

## Entry template
- Date:
- Decision:
- Context:
- Alternatives considered:
- Rationale:
- Consequences:

---
```

---

## Entry rules

### OPERATIONS.md
- One entry per session or significant task block
- Header: ISO datetime (`2026-03-25T08:18:21Z`) or date if single-session
- Bullets: action verb first, then files, then commands/checks
- Example:

```markdown
## 2026-03-25T08:18:21Z
- Added real-time tri-plane GPU infrastructure (Metal + Swift).
  Files: TriplaneScatter.metal, TriplaneEncoder.swift, SpatialRenderer.swift.
  Commands: `get_errors` on modified files, `git diff > diff.log`.
- Fixed atomic texture incompatibility — replaced with linear atomic buffers.
  Files: TriplaneScatter.metal, TriplaneEncoder.swift.
  Commands: `get_errors` on shader/Swift integration files.
```

### COMMITS.md
- One entry per commit or logical commit group
- Fill only fields that are relevant — omit "Datasets impacted" for non-ML work, omit "Impact" if pure refactor
- Example:

```markdown
## 2026-03-24T12:48Z
- Date: 2026-03-24
- Commit: d851026
- Scope: FlowMatching/SPADEJvM — AdaLN and LabelConditioner support.
- Why: Add simpler global label-conditioning route via AdaLN while preserving spatial conditioning for fair ablations.
- Impact: No metric or threshold changes; validation kept existing metric stack.
- Datasets impacted: MMNIST, MMNIST_CIFAR.
- Follow-up: Compare AdaLN vs SPADE under matched x-pred/v-loss settings.
```

### DIFFICULTIES.md
- One entry per distinct blocker or failure
- Root cause: mark clearly as `suspected` or `confirmed`
- Open risk: if fully resolved, write `None` — don't leave blank
- Example:

```markdown
## 2026-03-25T08:18:21Z
- Context: Tri-plane scatter on iOS Metal (real-time debug overlays).
- Symptom: Shader build errors for `texture2d<atomic_uint>`, runtime abort at `setRenderPipelineState`.
- Root cause (confirmed):
  1. iOS toolchain forbids atomic texture channel usage as implemented.
  2. Debug overlay pipeline depth format mismatched with active MTKView render pass.
- Fix applied:
  1. Replaced atomic textures with linear `device atomic_uint*` buffers (row-major indexing).
  2. Created triplane debug pipeline with matching depth attachment format.
  3. Replaced CPU dispatch timing with async GPU timestamp logging.
- Validation result: `get_errors` reports no issues on all modified files.
- Open risk: Current timing covers full command-buffer interval; per-pass triplane timing may still be needed for profiling precision.
```

### DECISIONS.md
- One entry per architectural or significant technical choice
- "Alternatives considered" is mandatory — a decision without rejected options isn't a decision
- Example:

```markdown
## 2026-03-25
- Decision: Use D3.js for all chart visualizations.
- Context: New dashboard feature requires scatter plots; existing stack has no charting lib.
- Alternatives considered:
  - Chart.js → rejected: would duplicate dependency, inconsistent styling.
  - Recharts → rejected: React-only, not compatible with current rendering path.
- Rationale: D3.js is already a transitive dependency; covers all needed chart types.
- Consequences: All future chart work must use D3.js. Bundle size unchanged.
```

---

## Behavior on invocation

### Files don't exist yet
→ Create `docs/logs/<branch>/` and all four files from templates above.
→ If there's enough context from the current session, populate the first entry immediately.
→ Confirm to the user what was created.

### Files already exist
→ Do not recreate or overwrite.
→ If the user provides content to log, append the correct entry to the correct file(s).
→ If called with no context, show the entry templates and ask: "What do you want to log?"

### Minimum update rule
For any significant session, at minimum update:
1. `OPERATIONS.md`
2. At least one of `COMMITS.md` or `DIFFICULTIES.md`

---

## mkdocs integration note

These files are plain markdown and slot directly into mkdocs nav:

```yaml
nav:
  - Logs:
    - feat/my-branch:
      - Operations: logs/feat/my-branch/OPERATIONS.md
      - Commits: logs/feat/my-branch/COMMITS.md
      - Difficulties: logs/feat/my-branch/DIFFICULTIES.md
      - Decisions: logs/feat/my-branch/DECISIONS.md
```

No preprocessing needed. Entries render as readable chronological docs.
