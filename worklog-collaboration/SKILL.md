---
name: worklog-collaboration
description: Set up and maintain a shared worklog (`docs/WORKLOG.md`) for multi-agent collaboration. Use when the user works with multiple AI agents (e.g., Claude Code + a Research Agent), when the user asks about coordinating between agents, when starting a new project that involves multiple AI collaborators, or when you need to hand off context to another agent. Provides the worklog template, section conventions, tagging rules, and maintenance workflow.
---

# Worklog Collaboration

A living collaboration surface between AI agents, checked into git. Organized by state, not chronology.

## When to Set Up

- User works with multiple AI agents on the same project
- User asks for a way to coordinate or hand off between agents
- No `docs/WORKLOG.md` exists yet

## Create the Worklog

Create `docs/WORKLOG.md` using the template in [references/template.md](references/template.md). Customize the sections to fit the project — remove empty sections, add project-specific ones.

## Key Conventions

**Tagging** — Every entry gets a provenance tag:
- `[CC]` — Claude Code (implementation agent)
- `[RA]` — Research Agent (exploration agent)
- Add new tags for additional agents as needed

**Organization** — By state, not chronology. Entries move between sections as their status changes. Newest entries first within each section.

**Pruning** — Aggressively. Git is the permanent record. The worklog is a living document, not an append-only log. Remove entries once absorbed into code or docs.

## Section Guide

| Section | Purpose | Who writes |
|---------|---------|------------|
| Current Focus | What's actively being worked on | Both |
| Open Questions | Unresolved questions needing exploration | Both |
| Research Notes | Findings from deep-dives | Primarily RA |
| Decisions Made | Resolved questions with rationale | Both |
| Next Actions | Concrete tasks ready for implementation | Both |
| Architecture Snapshot | High-level system diagram | CC |

## Maintenance Workflow

1. **Before starting work**: Read the worklog to pick up context from the other agent
2. **After completing work**: Update relevant sections (move items, add new findings)
3. **Before ending session**: Ensure the worklog reflects current state for the next agent
4. **Periodically**: Prune completed items, outdated questions, absorbed decisions

## Difference from `.claude/memory/`

| | `docs/WORKLOG.md` | `.claude/memory/` |
|---|---|---|
| Audience | All agents + humans | Claude Code only |
| In git | Yes | No |
| Tone | Prose, readable | Terse, indexed |
| Lifecycle | Living, pruned | Auto-loaded, persistent |
| Purpose | Coordination | Session continuity |

Both are useful. Use the worklog for cross-agent handoff. Use memory for Claude Code's private working notes.
