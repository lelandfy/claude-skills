# Claude Skills

Reusable [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for multi-agent collaboration and session persistence.

## Skills

### memory-structure

Set up and maintain a structured `.claude/memory/` directory for persistent context across Claude Code sessions. Includes templates for:

- **MEMORY.md** — Auto-loaded index file (<200 lines)
- **architecture.md** — Module layout, data flow, key types
- **decisions.md** — Design decisions with rationale
- **debugging.md** — Past bugs: symptom, root cause, fix
- **patterns.md** — Code conventions, fixture templates

### worklog-collaboration

Set up a shared `docs/WORKLOG.md` for multi-agent collaboration. Designed for projects where multiple AI agents (e.g., Claude Code for implementation, a Research Agent for exploration) work on the same codebase.

- Organized by **state** (Current Focus, Open Questions, Decisions Made), not chronology
- **Tagged** entries (`[CC]`, `[RA]`) for provenance tracking
- **Pruned** aggressively — git is the permanent record

## Installation

Copy the skill directories into your Claude Code skills path:

```bash
# Global (all projects)
cp -r memory-structure ~/.claude/skills/
cp -r worklog-collaboration ~/.claude/skills/

# Per-project
cp -r memory-structure your-project/.claude/skills/
cp -r worklog-collaboration your-project/.claude/skills/
```

## License

MIT
