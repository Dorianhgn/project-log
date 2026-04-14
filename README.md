# Project Log Skill

[![Agent Skill Standard](https://img.shields.io/badge/Agent%20Skill-Standard-blue)](https://agentskills.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-5A67D8)](https://claude.ai/code)

A Claude Code skill that establishes a structured institutional knowledge system for your projects. Track task execution, commit summaries, blockers/difficulties, and architectural decisions (ADRs) in a consistent, maintainable format per branch.

## Quick Start

```bash
# Install via skilz (recommended)
skilz install -g https://github.com/Dorianhgn/project-log

# Then use in any project
cd your-project
# In Claude Code, type: /project-log
```

## What This Skill Does

When invoked in a project, this skill:

1. **Creates a memory infrastructure** in `docs/logs/<branch>/` with four files:
   - `OPERATIONS.md` - Task execution journal — what was done and how
   - `COMMITS.md` - Commit-level summary and intent
   - `DIFFICULTIES.md` - Blockers, failures, root causes, resolutions
   - `DECISIONS.md` - Lightweight ADRs — why a path was chosen

2. **Always specific to the current branch**, ensuring that work history is nicely isolated and lands in git history naturally on merge.

3. **Never touches any AI memory system** like `CLAUDE.md`, `AGENTS.md`, or other automated files. It only writes to `docs/logs/<branch>/` and operates purely as a manual invocation.

4. **Provides templates and examples** for maintaining institutional knowledge in a way that looks like standard engineering documentation (not AI artifacts).

## Installation

There are four installation options depending on your needs.

### Option 1: Skilz Universal Installer (Recommended)

The recommended way to install this skill across different AI coding agents is using the **skilz** universal installer. This skill supports the [Agent Skill Standard](https://agentskills.io/), which means it works with 14+ coding agents including Claude Code, OpenAI Codex, Cursor, and Gemini.

#### Install Skilz

```bash
pip install skilz
```

#### Git URL Options

You can use either `-g` or `--git` with HTTPS or SSH URLs:

```bash
# HTTPS URL
skilz install -g https://github.com/Dorianhgn/project-log

# SSH URL
skilz install --git git@github.com:Dorianhgn/project-log.git
```

#### Claude Code

Install to user home (available in all projects):
```bash
skilz install -g https://github.com/Dorianhgn/project-log
```

Install to current project only:
```bash
skilz install -g https://github.com/Dorianhgn/project-log --project
```

#### OpenCode

Install for [OpenCode](https://opencode.ai):
```bash
skilz install -g https://github.com/Dorianhgn/project-log --agent opencode
```

Project-level install:
```bash
skilz install -g https://github.com/Dorianhgn/project-log --project --agent opencode
```

#### Gemini

Project-level install for Gemini:
```bash
skilz install -g https://github.com/Dorianhgn/project-log --agent gemini
```

#### OpenAI Codex

Install for OpenAI Codex:
```bash
skilz install -g https://github.com/Dorianhgn/project-log --agent codex
```

Project-level install:
```bash
skilz install -g https://github.com/Dorianhgn/project-log --project --agent codex
```

#### Install from SkillzWave Marketplace

```bash
# Claude to user home dir ~/.claude/skills
skilz install -g https://github.com/Dorianhgn/project-log

# Claude skill in project folder ./claude/skills
skilz install -g https://github.com/Dorianhgn/project-log --project

# OpenCode install to user home dir ~/.config/opencode/skills
skilz install -g https://github.com/Dorianhgn/project-log --agent opencode

# OpenCode project level
skilz install -g https://github.com/Dorianhgn/project-log --agent opencode --project

# OpenAI Codex install to user home dir ~/.codex/skills
skilz install -g https://github.com/Dorianhgn/project-log --agent codex

# OpenAI Codex project level ./.codex/skills
skilz install -g https://github.com/Dorianhgn/project-log --agent codex --project

# Gemini CLI (project level) -- only works with project level
skilz install -g https://github.com/Dorianhgn/project-log --agent gemini
```


### Option 2: Global Installation (Manual)

Install once in your Claude Code home directory to make the skill available across **all projects**:

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills

# Clone or copy the skill to your skills directory
cp -r project-log ~/.claude/skills/

# Verify installation
ls ~/.claude/skills/project-log
```

**When to use:** You want this skill available for all your projects without reinstalling.

### Option 3: Project-Specific Installation (Manual)

Install in a specific project's `.claude/skills/` directory:

```bash
# Navigate to your project
cd /path/to/your/project

# Create local skills directory
mkdir -p .claude/skills

# Clone or copy the skill
cp -r /path/to/project-log .claude/skills/

# Verify installation
ls .claude/skills/project-log
```

**When to use:** You only want this skill available for a specific project.

### Option 4: Multi-Project Installation (Workspace)

Install above a workspace directory to share across multiple related projects:

```bash
# Navigate to your workspace directory (parent of multiple projects)
cd ~/workspace

# Create shared skills directory
mkdir -p .claude/skills

# Clone or copy the skill
cp -r /path/to/project-log .claude/skills/

# Verify installation
ls .claude/skills/project-log
```

**When to use:** You have multiple projects in a workspace and want to share the skill without global installation.

**Example structure:**
```
~/workspace/
├── .claude/
│   └── skills/
│       └── project-log/    # Shared across all projects below
├── project-a/
├── project-b/
└── project-c/
```

## How to Use

### First-Time Setup on a Branch

1. Navigate to your project directory
2. Ensure you are on the working branch
3. Invoke the skill in Claude Code:
   ```
   /project-log
   ```
4. The skill will:
   - Create `docs/logs/<branch>/` directory
   - Create the four `.md` templates: `OPERATIONS.md`, `COMMITS.md`, `DIFFICULTIES.md`, `DECISIONS.md`.

### Daily Usage

This skill is manually invoked. When you complete a meaningful unit of work, type:

```
/project-log log that I fixed the triplane scalar output error
```

```
/project-log update DECISIONS.md with our choice to use D3.js instead of Chart.js
```

Or just `/project-log` and the system will show the entry templates and ask you what to log.

## File Structure After Setup

```
your-project/
├── docs/
│   └── logs/
│       └── <branch>/
│           ├── OPERATIONS.md    # Task execution journal
│           ├── COMMITS.md       # Commit-level summary and intent
│           ├── DIFFICULTIES.md  # Blockers, failures, root causes, resolutions
│           └── DECISIONS.md     # Lightweight ADRs
```

## Memory File Formats

### OPERATIONS.md
```markdown
## 2026-03-25T08:18:21Z
- Added real-time tri-plane GPU infrastructure (Metal + Swift).
  Files: TriplaneScatter.metal, TriplaneEncoder.swift, SpatialRenderer.swift.
  Commands: `get_errors` on modified files, `git diff > diff.log`.
```

### COMMITS.md
```markdown
## 2026-03-24T12:48Z
- Date: 2026-03-24
- Commit: d851026
- Scope: FlowMatching/SPADEJvM
- Why: Add simpler global label-conditioning route via AdaLN
- Impact: No metric or threshold changes
- Datasets impacted: MMNIST, MMNIST_CIFAR
- Follow-up: Compare AdaLN vs SPADE
```

### DIFFICULTIES.md
```markdown
## 2026-03-25T08:18:21Z
- Context: Tri-plane scatter on iOS Metal.
- Symptom: Shader build errors for `texture2d<atomic_uint>`.
- Root cause (confirmed): iOS toolchain forbids atomic texture channel usage as implemented.
- Fix applied: Replaced atomic textures with linear `device atomic_uint*` buffers.
- Validation result: `get_errors` reports no issues.
- Open risk: None
```

### DECISIONS.md
```markdown
## 2026-03-25
- Decision: Use D3.js for all chart visualizations.
- Context: New dashboard feature requires scatter plots.
- Alternatives considered:
  - Chart.js → rejected: inconsistent styling.
- Rationale: D3.js is already a transitive dependency.
- Consequences: All future chart work must use D3.js.
```

## Verification

After installation, verify the skill is available:

1. Open Claude Code in any project
2. Type `/` to see available skills
3. You should see `project-log` in the list

Or check manually:

```bash
# For global installation
ls ~/.claude/skills/project-log/SKILL.md

# For project-specific installation
ls .claude/skills/project-log/SKILL.md

# For workspace installation
ls ../.claude/skills/project-log/SKILL.md  # From inside a project
```
