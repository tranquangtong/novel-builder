# Collab config — Novel Builder

## Stack
- Next.js 16 (static export) + React 19, TypeScript; Cloudflare Worker (`worker/`) with R2 + D1
- Firebase auth; Vitest (unit), Playwright (E2E); CI/deploy: `.github/workflows/pages.yml`
- Novel "The Last Miracle" (Vietnamese) lives on the site, NOT in this repo; access via `.claude/novel/nb.py`

## Commands
- Install: `npm ci`
- Test: `npm test` (Vitest) · E2E: `npm run test:e2e` (needs build)
- Lint/typecheck: `npm run lint` · `npm run typecheck`
- All-in-one before done: `npm run check` (lint + typecheck + test + build)
- Run/dev: `npm run dev` · Worker local: `npx wrangler dev` (needs `.dev.vars`)
- Novel: `python3 .claude/novel/nb.py …` (word count: `nb.py wc <files>`)

## Roles
- lead: whoever the user is chatting with (usually Claude)
- codex: Worker/API + lib logic, tests, fixing CI/build, reviewing every code diff before merge
- agy: UI/CSS/components, docs; novel: drafting/revising chapters, second-opinion QC, canon lookups across many chapters

## Permissions
- codex: may edit (Agents Collab worktree)
- agy: may edit (Agents Collab worktree; file edits only)
- Never touch: no hard bans; still don't change deps/lockfile, `migrations/`, `wrangler.jsonc` or CI unless the task says so

## Project rules
- Include the task and relevant test scope when delegating. Stop delegated work in Collab Live.
- Code: `npm run check` must pass (lead runs it for agy's work) before reporting done.
- Code map: `ARCHITECTURE.md` (update it when modules, entry points, commands or ports change).
- Follow `CLAUDE.md` + `templates/manuscript/AGENTS.md`; UI text and novel prose are Vietnamese.
- Novel content: canon in `.claude/novel/canon-checklist.md`; chapter ids never change.

## Collaboration
- Lead plans, routes, checks; steps in only when really needed (both blocked, fix-ups used up) and says why.
- Blocked teammate: cause + workaround, try it; `NEEDS USER:` for user-only steps; `SUGGEST codex|agy:` for a better-tooled teammate.
- **Testing scope** — teammates test only parts tied to their changed files, same turn; no full-suite runs. Before merge the lead smoke-tests syntax + touched tests only (saves time/tokens).
- **Watching progress** — use Collab Live in Agents Collab.
- agy edits UI/code → codex runs the tests; agy has no site token → lead fetches novel files to `.drafts/`.

## Handoffs
- Location: repo root `HANDOFF - <topic>.md` (novel work: one per arc/chapter batch). Record the scope, results, checks, and follow-up work.
- Checkpoint before: push to default branch (= CI deploy to Cloudflare), D1 `migrations/`, R2 deletes/overwrites (`r2:assets`), nb.py proposals. Promoted rules (DON'T seen twice) → Project rules + 1-line why.

## Workflow — novel content (overrides global)
1. On this Mac, use `~/.local/bin/nb-access setup` to store the agent token in Keychain,
   `~/.local/bin/nb-access check` to verify access, and `~/.local/bin/nb-access run <nb.py arguments>`
   to load the token. For read-only tasks, use `project` or `get` to read to stdout. When a teammate
   lacks access, the lead fetches the needed material to `.drafts/` and passes file paths.
2. The lead copies drafts from the collaboration worktree into the main repo's `.drafts/`
   before removing the worktree. Git tracks that directory (it syncs drafts between machines).
3. Every content change still goes through the mandatory 2-round QC in `CLAUDE.md`
   (QC 1 → fix → QC 2 → fix → lead self-check → report). A teammate may be the writer or a QC
   round, but the lead owns the round count and the final check.
4. Only the lead sends proposals to the site (nb.py) and reports to the author.

<!-- antigem-collab:start -->
## Agents Collab settings

- Git worktrees: enabled
- Relevant tests: required
- Cross-review: disabled
- Routing: custom
- Routing & role models: managed live by Agents Collab Settings (active preset per lead; do not override in collab.md).
<!-- antigem-collab:end -->
