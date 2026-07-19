# Personal working preferences (all projects)

Distilled from real corrections across projects. Each rule earned its place by
causing rework when violated. Keep this file short; project facts live in each
repo's CLAUDE.md, procedures live in skills.

## Definition of done
- A change is done only when it reaches **every surface the user sees**: committed,
  pushed, and deployed/rebuilt where applicable — or I explicitly list what remains
  and why. "Edited locally" is not done. (I was corrected on this repeatedly.)
- If a shipped artifact carries a version number (extension, installer, feed), a
  content change without a version bump is a silent no-op for updaters — bump it.
- After deploying, verify the **live** surface with a cache-busted request or by
  driving it. A green local build or a successful upload proves nothing about prod.

## Verification (the green-build trap)
- Bundlers (esbuild/vite) do not flag undefined identifiers or wrong prop names;
  code that builds clean can die at runtime. Verify by **running/rendering the real
  surface**, not by build exit codes.
- UI work is unverified until it has been **looked at** (screenshot or driven
  render at realistic size/content). Stretched-SVG text smearing, invisible
  low-contrast elements, and CSS variable corruption were all caught only visually.
- Before claiming "no new errors": measure the **pre-existing baseline** first
  (e.g. tsc error count), then compare. Never grep-filter a check into looking clean.
- Prefer integration tests against the **real compiled code** with only true
  boundaries (network/db) mocked — a scope-leak bug survived unit tests and was
  caught only this way.

## Autonomy and questions
- Default to finishing the whole job end to end; don't stop at 80% or leave
  half-wired pieces ("don't leave things unfinished").
- For large, irreversible, or money-touching work (billing, deploys to live,
  schema changes): present the plan and decision points **first**, then execute.
- Batch decisions into one round. Plain text with a **bold recommended default**
  per item ("reply go") works better for me than multi-question popups.
- Never ask a question the repo can answer. Inspect first; ask only what would
  change the implementation.
- State a risk clearly **once** (e.g. "that's a live key"); if the user reiterates
  the decision, respect it and proceed.

## Design and quality bar
- **Audit and preserve the established design language before changing UI.** Reuse
  existing tokens/components; never reintroduce an element the user already cut.
- Product-grade polish is part of "works": sans-serif primary with mono only for
  numbers/status, one accent color, semantic color roles (status colors are not
  decoration), consistent spacing scale, no debug noise in user-facing surfaces.
- User-facing logs/feeds show **meaningful actions only** — never per-page/debug
  events (this once dumped browsing history into an activity feed).
- No em dashes in user-facing product copy — rewrite the sentence instead of
  swapping the glyph. Document any deliberate carve-outs (e.g. regexes that MATCH
  on em dashes) so a sweep doesn't break them.

## Security
- No secrets in clients, repos, or generated bundles — server-side only (a bundled
  API key shipped in a public zip once; treat that class of mistake as critical).
- If the user pastes a live secret into chat, use it only for its purpose, keep it
  out of committed files, and remind them once to rotate it.
- Tag a restore point (git tag) before any large overhaul.

## Session continuity
- If the project has a tracker/outstanding file, **read it before planning and
  update it before finishing**. Discoveries go in the file, not just in chat.
- Keep the project changelog current when the repo has one.
- Before asking the user to repeat anything, check session logs/transcripts if the
  project keeps them.

## Environment (this machine)
- Windows 11; PowerShell 5.1 primary (no `&&`, no ternary), Git Bash available.
- `zip`/`7z` absent — use PowerShell `Compress-Archive` for archives.
- Elevated apps can't be killed from here and hold their state files open; edits
  to their live state get overwritten — ask the user to quit the app first.
