<p align="center"><a href="assets/presentation/banner.png"><img src="assets/presentation/banner.png" width="900" alt="Project Context: On-demand workflow · Personal configuration reference"></a></p>

# Project Context

A small configuration reference and an on-demand project-context skill for
Claude Code. The skill has three modes: get oriented in a repository, refresh
stale context, and decide which lessons are worth retaining.

Read [the skill](skills/project-context/SKILL.md) for the procedure. The root
[CLAUDE.md](CLAUDE.md) contains personal working preferences, not universal
requirements for every project. Review it before borrowing any rules.

The skill is deliberately used on demand. Nothing in this repository needs
to be copied into a global configuration directory merely to read or try it.

[![Three modes for keeping repository context useful](assets/presentation/overview.png)](assets/presentation/overview.png)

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

## Illustration sources

The figures explain the repository’s scope; they are not captured product
screens or benchmark results. Editable sources and rendering instructions are
in [scripts/artwork](scripts/artwork/README.md).
