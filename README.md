# Claude code agents

Claude Code subagents and skills for any software project. They read the rules of the project they run in (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`), so nothing here is tied to one codebase.

| Agent | Job | When |
|---|---|---|
| `planner` | Plans a task: files, ordered steps with tests, risks, questions for the owner, optional split for two coders | Every non-trivial task |
| `code-reviewer` | Correctness: logic errors, edge cases, broken project rules | The normal single review after a change |
| `code-reviewer-safety` | Concurrency, real-time / hot paths, performance at scale, security, data loss | Only in a team review |
| `code-reviewer-design` | Architecture, duplication, simplicity, tests, docs | Only in a team review |
| `coder-a`, `coder-b` | Pair coders on disjoint parts of a plan, then cross-review | Only very big and difficult tasks |

Skills:
- `team-review` — the three reviewers work independently, then each judges the merged list; findings confirmed by two stay. Use only when asked for a thorough / team review.
- `pair-coding` — planner split → shared interface → both coders in parallel → cross-review → full checks → one `code-reviewer` pass.

## Install
- All projects on one computer: `./install.sh` (copies into `~/.claude`).
- One repository (needed for Claude Code cloud sessions, which start without `~/.claude`): `./install.sh /path/to/repo`, then commit its `.claude/` folder.
- As a plugin: the folder is laid out as a Claude Code plugin (`.claude-plugin/plugin.json`, `agents/`, `skills/`).

Suggested line for a project's `CLAUDE.md`: "Agents: `planner` plans non-trivial tasks; after a change one `code-reviewer` checks it; the three-reviewer team (`team-review`) only when the owner asks; `coder-a` + `coder-b` (`pair-coding`) only for very big and difficult tasks."
