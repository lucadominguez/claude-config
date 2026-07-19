# claude-config

Personal Claude Code configuration: cross-project working preferences and the
`project-context` skill (project onboarding / context refresh / lesson harvesting).

## Contents

| File | Installs to | Purpose |
|---|---|---|
| `CLAUDE.md` | `~/.claude/CLAUDE.md` | Always-loaded personal preferences: definition of done, verification standards, autonomy/questions, design quality bar, security, session continuity. |
| `skills/project-context/SKILL.md` | `~/.claude/skills/project-context/SKILL.md` | Three-mode skill: **Bootstrap** (orient on a new/unfamiliar repo, generate its CLAUDE.md, deliver a 10-point briefing), **Refresh** (re-verify stale context against git and live surfaces), **Harvest** (classify lessons into project / tech / transferable / personal layers). |

## Install

```powershell
Copy-Item CLAUDE.md "$HOME\.claude\CLAUDE.md"
New-Item -ItemType Directory -Force "$HOME\.claude\skills\project-context" | Out-Null
Copy-Item skills\project-context\SKILL.md "$HOME\.claude\skills\project-context\SKILL.md"
```

```bash
# macOS/Linux
mkdir -p ~/.claude/skills/project-context
cp CLAUDE.md ~/.claude/CLAUDE.md
cp skills/project-context/SKILL.md ~/.claude/skills/project-context/SKILL.md
```

## Design principles

- The repository is the primary source; the user is the tiebreaker.
- Question budget: inspect first, then at most one round of ≤5 questions with
  recommended defaults.
- Generated project context is <200 lines, evidence-based, with every path and
  command verified, and carries a `verified against commit <sha>` footer.
- Lessons are promoted upward (project → global) only with repeated or explicit
  evidence; a single occurrence is a note, not a rule.
- No project facts or secrets ever land in the global layers.
