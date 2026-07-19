# claude-config

Personal Claude Code configuration: cross-project working preferences and the
`project-context` skill (project onboarding / context refresh / lesson harvesting).

**The skill is deliberately NOT installed into `~/.claude/skills/`.** It lives
only in this repo and is used on demand by pointing Claude at it. Do not
"helpfully" install it globally.

## Contents

| File | Purpose |
|---|---|
| `skills/project-context/SKILL.md` | Three-mode onboarding skill: **Bootstrap** (orient on a new/unfamiliar repo, generate its CLAUDE.md, deliver a 10-point briefing), **Refresh** (re-verify stale context against git and live surfaces), **Harvest** (classify lessons into project / tech / transferable / personal layers). |
| `CLAUDE.md` | Copy of the always-loaded personal preferences (`~/.claude/CLAUDE.md`): definition of done, verification standards, autonomy/questions, design quality bar, security, session continuity. Kept here for backup/versioning. |

## Using the skill (on demand)

Point any Claude Code session at it, e.g.:

- "Read `skills/project-context/SKILL.md` from my `claude-config` repo and run
  **Bootstrap mode** on this repository."
- Paste the raw file URL:
  `https://raw.githubusercontent.com/lucadominguez/claude-config/main/skills/project-context/SKILL.md`
- Or, with the repo cloned locally: "Follow
  `<path>/claude-config/skills/project-context/SKILL.md`, Refresh mode."

Claude then follows the mode's procedure for that session only.

## Optional: install for auto-discovery

Only if you later decide you want it always available:

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\project-context" | Out-Null
Copy-Item skills\project-context\SKILL.md "$HOME\.claude\skills\project-context\SKILL.md"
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
