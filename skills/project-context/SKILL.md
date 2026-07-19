---
name: project-context
description: >
  Get Claude fully oriented on a coding project with minimal user prompting.
  Use when: starting a NEW project, taking over an UNFAMILIAR repository,
  RESUMING a project after time away, bringing a fresh session/agent up to date,
  refreshing STALE project docs (CLAUDE.md), or HARVESTING lessons after a long
  project. Triggers on requests like "get up to speed", "onboard", "orient
  yourself", "refresh the project context", "update CLAUDE.md", "what did we
  learn". Do NOT use for ordinary feature/bug work inside an already-understood
  project.
---

# project-context — onboard, refresh, harvest

Pick the mode from the situation (or the user's words). All modes share one
principle: **the repository is the primary source; the user is the tiebreaker.**

| Situation | Mode |
|---|---|
| New/unfamiliar repo, no usable CLAUDE.md, fresh session on unknown code | **Bootstrap** |
| Returning after time away; context exists but may be stale | **Refresh** |
| Substantial work just finished; extract lessons | **Harvest** |

---

## Mode 1: Bootstrap

Goal: become productive and aligned in one pass, with at most one short
question round.

### 1. Inspect before asking (always first)
Read, in rough order of information density:
1. `CLAUDE.md`, `AGENTS.md`, `README*`, `docs/`, any `OUTSTANDING`/`TODO`/tracker
   file, `.claude/` (rules, skills, settings), session logs if the project keeps
   them (e.g. a `*-logs/` dir).
2. Package manifests + lockfiles (real commands live in `scripts`), build config,
   CI/deploy files (wrangler/docker/workflows), env examples (`.dev.vars.example`,
   `.env.example` — names of required secrets, never values).
3. Schemas and migrations (the data model is the product skeleton), test dirs
   (what is actually protected), entry points and the largest source dirs.
4. `git log --oneline -30`, current branch/status, tags (restore points), remotes.

### 2. Build the model, separating fact from inference
For each of: product purpose, primary user, architecture, run/test/deploy
workflow, current status, quality bar — label it **[verified]** (seen in code/
docs/history) or **[inferred]** (my guess). Also actively hunt for:
- **Conflicts**: docs that disagree with code, duplicated instructions, dead
  commands, "planned" written as "existing". List them; don't silently pick one.
- **Carve-outs and invariants**: deliberate exceptions (a regex that must keep a
  "forbidden" character, a file that must never be edited, version-bump
  requirements) — these are the highest-value facts because violating them looks
  like an improvement.
- **The real verification path**: how does anyone *see* this working? (Not "does
  it build" — what surface is driven, what baseline of pre-existing errors
  exists, what can only be checked visually or live.)

### 3. Ask (budget: ≤5, one round)
Only questions that materially change implementation and that the repo cannot
answer — typically: intended user/direction when code is ambiguous, quality bar,
which of two conflicting docs wins, what's deliberately unfinished. Present each
with a recommended default so one "go" can answer everything. Never open with
"what does this project do?".

### 4. Write/repair the project `CLAUDE.md`
Target **<200 lines**, only what helps in most sessions:
- Product purpose + core principles (2–5 lines)
- Architecture summary + important directories/ownership boundaries
- **Canonical commands** (run, test, build, deploy — each verified by existence
  in manifests/config, marked if actually executed)
- Key constraints, invariants, and carve-outs (the "don't break this" list)
- Coding conventions observed in the code (match, don't impose)
- Current priorities + definition of done for this project
- Critical regression risks
- Known verification gotchas (e.g. "bundler doesn't flag undefined identifiers —
  render-test", "pre-existing tsc baseline: N errors")
- Pointers to deeper references (tracker file, docs, logs)
- Footer: `Context verified against commit <sha> on <date>.`

Push detail down: path-specific rules → `.claude/rules/`, multi-step procedures
→ project skills, prose → existing docs. Never duplicate the same fact in two
files. If a tracker/outstanding file doesn't exist and the project has real
multi-session scope, create one and reference it from CLAUDE.md.

### 5. Deliver the briefing (see template at bottom) — proof of comprehension,
in chat only, not saved as documentation.

---

## Mode 2: Refresh

Goal: make existing context true again without losing valid knowledge.

1. Read the existing `CLAUDE.md` (+ rules/tracker) and note its
   `verified against commit` footer; if absent, treat everything as suspect.
2. `git log --oneline <verified-sha>..HEAD` (or `-30` if unknown) + diff stats;
   read the commits that touch architecture, commands, schemas, deps, deploy.
3. Compare every **checkable claim** in the context against reality: commands
   still exist in manifests, paths still exist, versions/ports/URLs current,
   schema matches migrations, "current priorities" not already done.
4. Fix by **rewriting, not appending**: correct stale facts in place, delete
   obsolete details (or mark an obsolete workaround's status explicitly), add
   new decisions/constraints/regression risks discovered in the log.
5. If the project has live deployed surfaces, spot-check one with a cache-busted
   request — deployed reality drifts from repo reality (a "deployed" worker was
   once found stale, 404ing on routes the repo had for weeks).
6. Update the footer sha/date. Report the meaningful changes as a short list:
   corrected / added / removed / still-uncertain.

---

## Mode 3: Harvest

Goal: after substantial work, convert experience into durable guidance at the
**right layer** — and nothing more.

1. Gather evidence: conversation/task history, tracker diffs, `git log` for the
   period, session logs if kept. Look specifically for: repeated user
   corrections, rework loops, features forgotten then restored, rejected
   implementations, multi-run fixes, bugs from wrong assumptions, and things
   that *worked* unusually well.
2. For each significant lesson, record: what happened → root cause → earliest
   warning sign → the behavior that prevents it.
3. Classify into exactly one destination:

| Class | Test | Destination |
|---|---|---|
| Project-specific | Only true for this codebase/product | Project `CLAUDE.md` / tracker / project memory |
| Technology-specific | True wherever this tech is used | Project `CLAUDE.md` note, or a tech-specific skill if it recurs |
| Transferable procedure | Would prevent the same class of mistake on other projects | This skill (as a check/step) |
| Stable personal preference | User stated it, or corrected me ≥2 times | `~/.claude/CLAUDE.md` |

4. Guardrails:
- A single occurrence is a note, not a rule. Promote to global only with
  repeated or explicit evidence.
- Convert mistakes into **short preventative checks**, not narrative history
  ("feature forgotten 3×" → add a final requirements-vs-diff comparison step;
  "worked but looked unfinished" → visual verification before done).
- Never copy project facts, names, paths, or transcripts into the global layers.
- Prune while adding: if a new rule supersedes an old one, replace it.
5. Report what was updated at each layer, and what was deliberately NOT
   promoted (with the reason).

---

## Context quality bar (all modes)

Generated context must be: evidence-based (each fact traceable to repo/history),
concise, current, actionable, organized around decisions/behavior, explicit
about uncertainty (`[inferred]`), free of secrets and transcript dumps. Verify
every path and command against the working tree before writing it. Don't record
what any session can rediscover in seconds — unless rediscovery is error-prone
(baselines, carve-outs, invisible invariants).

## Briefing template (after Bootstrap/Refresh)

1. **Product** — what it does, in two sentences
2. **User & use case** — who it's for
3. **Architecture** — plain language, main moving parts
4. **Run & test** — exact commands
5. **Works today** — verified capabilities
6. **Incomplete** — known gaps/in-flight work
7. **Highest-risk areas** — where changes bite
8. **Quality bar & preferences** — what "good" means here
9. **Open assumptions** — `[inferred]` items awaiting confirmation
10. **Next sensible action** — one concrete suggestion
