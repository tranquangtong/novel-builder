<!-- architecture: ea9e29904285344ccb0085ec89e648fe27804a7f -->
# Architecture — Novel Builder

A private writing studio for long serial novels. A static Next.js site is served by a Cloudflare
Worker, which also exposes the API. An older GitHub Pages target runs the same business logic in
the browser. This file maps where the code lives; the details are in:

- setup: `docs/CLOUDFLARE_SETUP.md`, `docs/FIREBASE_SETUP.md`
- data schema and save/merge flows: `docs/SCHEMA_AND_FLOWS.md`
- deployment and security: `docs/DEPLOYMENT.md`

The manuscripts are **not** in this repo. They live in R2/D1 and are reached through the API.

## 1. Big picture

```
 Browser: src/app + src/components
        │ api()  src/lib/client/api.ts
        ├── mode "cloud" ─────────► /api/novels/<id>/…            Agents: .claude/novel/nb.py
        │                                   │                        │ Bearer nbagent_…
        │                                   ▼                        ▼
        │                      Cloudflare Worker: worker/index.ts  (auth, roles)
        │                                   │
        └── mode "demo" / "github"          │
              src/lib/client/local-api.ts   │
                        │                   │
                        ▼                   ▼
              dispatch()  src/lib/core/api-routes.ts      one shared route table
                        │
              ManuscriptService  src/lib/core/service.ts  business rules
                        │
              RepoStore  src/lib/store/types.ts           storage interface
                 ├── GitHubStore ──► api.github.com (private manuscript repo)
                 └── DemoStore + MiniGit
                        ├── IdbStorage   ──► IndexedDB      (demo mode)
                        └── R2D1Storage  ──► R2 + D1        (cloud mode, worker/storage.ts)
```

Points that are easy to miss:

- **`DemoStore` is also the production store.** `storeFor()` in `worker/novels.ts` wraps it around
  `R2D1Storage`, so a change in `src/lib/store/demo/` affects real manuscripts.
- **The Worker handles some routes itself**: session, novels, reader, drafts and assets. Everything
  else goes to the shared `dispatch()`.
- **Every save is a commit.** Blobs and commits are immutable and keyed by sha. Branches and
  proposals are one JSON state per novel, written with compare-and-swap on a `version` column.
- **Agents never write to the main branch.** `src/lib/core/agent-proposal.ts` creates an
  `agent/…` branch with one commit and opens a proposal.
- **The build target is fixed at build time** by `NEXT_PUBLIC_TARGET`. A `cloudflare` build only
  accepts cloud connections (`src/lib/client/connection.ts`).

## 2. Where to start reading

| If you want to see… | Start at |
|---|---|
| Worker request flow and role checks | `worker/index.ts` |
| Login (Firebase, agent tokens, Cloudflare Access, local bypass) | `worker/auth.ts` |
| The shared API routes | `ROUTES` in `src/lib/core/api-routes.ts` |
| Save, conflict, restore and reorder rules | `src/lib/core/service.ts` |
| Commits, branches, three-way merge | `src/lib/store/demo/minigit.ts` |
| R2/D1 persistence | `worker/storage.ts` |
| Creating, renaming or importing a novel | `worker/novels.ts` |
| How the UI picks a backend | `src/lib/client/api.ts`, `src/lib/client/backend.ts` |
| The chapter editor | `src/components/ChapterEditor.tsx`, `src/components/MarkdownEditor.tsx` |
| Draft autosave | `src/lib/client/drafts.ts` (device), `worker/drafts.ts` (R2) |
| Proposal review | `src/components/ProposalReview.tsx` |
| Reader mode | `src/app/read/page.tsx`, `worker/reader.ts` |
| Chapter images | `src/components/ChapterImages.tsx`, `worker/assets.ts`, `worker/asset-storage.mts` |
| How agents read and propose | `.claude/novel/nb.py`, `templates/manuscript/AGENTS.md` |
| The chapter-writing workflow | `.claude/commands/drafting.md`, `CLAUDE.md` |
| CI and deployment | `.github/workflows/pages.yml` |

## 3. Repository layout

| Path | What it is |
|---|---|
| `src/app/(studio)/` | Editor pages: home, `chapter`, `context`, `gallery`, `history`, `import`, `library`, `novels`, `proposal`, `proposals`, `settings`. `layout.tsx` gates login and renders the shell |
| `src/app/read/` | Reader mode |
| `src/app/layout.tsx`, `src/app/globals.css` | Root layout (fonts, Content-Security-Policy) and global styles |
| `src/components/` | React components; `Shell.tsx` is the navigation frame |
| `src/lib/client/` | Browser-only code: API client, connection, Firebase, local drafts, React hooks |
| `src/lib/core/` | Business logic shared by browser and Worker: routes, service, import, context packs, agent proposals |
| `src/lib/domain/` | Domain helpers: chapter format, frontmatter, IDs, paths, git sha, word count, importer, types |
| `src/lib/store/` | `RepoStore` interface with its `demo/` and `github/` implementations |
| `worker/` | Cloudflare Worker, with its own `tsconfig.json`; bindings are typed in `env.ts` |
| `migrations/` | D1 schema: tables `novels` and `repo_state` |
| `scripts/` | Static server, Pages redirect generator, manuscript import, reindex, R2 image CLI |
| `tests/unit/` | Vitest tests |
| `tests/e2e/` | Playwright on the static export (demo mode and fake GitHub) |
| `tests/e2e-cloud/` | Playwright on a local Worker |
| `tests/support/` | Fake Cloudflare and GitHub backends |
| `templates/manuscript/AGENTS.md` | Rules for manuscript agents. `src/lib/domain/agents-md.ts` holds an identical copy, enforced by a unit test |
| `.claude/` | Novel agents (`agents/`), `/drafting` (`commands/`), API CLI, canon checklist and prose style guide (`novel/`) |
| `CLAUDE.md`, `AGENTS.md`, `collab.md` | Rules for agents working in this repo: main rules, pointer for other agents, multi-agent setup |
| `.drafts/` | Working drafts for novel content; tracked in git to sync between machines |
| `stories/` | Reference and generated art per novel; images use Git LFS (`.gitattributes`) |
| `docs/` | Setup, schema, deployment and verification docs (Vietnamese) |
| `out/`, `.next/`, `.wrangler/` | Generated and gitignored |

## 4. Processes and ports

| Process | Command | Port |
|---|---|---|
| Next.js dev server | `npm run dev` | Next.js default |
| Static export server | `npm start` (`scripts/serve-static.mjs`) | 4321 |
| Local Worker | `npx wrangler dev` (needs `.dev.vars` and a built `out/`) | Wrangler default |
| Static E2E | `npm run test:e2e` | 3200 |
| Cloud E2E | `npx playwright test -c playwright.cloud.config.ts` | 8788 |

In production there is one Worker, `novel-builder` (`wrangler.jsonc`). It runs first for `/api/*`;
other paths are served from `out/`.

## 5. Data locations

| Location | Contents | Code |
|---|---|---|
| R2 `novels/<id>/objects/<blob or commit>/<sha>` | Immutable file contents and commits | `worker/storage.ts` |
| R2 `novels/<id>/drafts/<chapterId>.json` | Latest autosaved draft, not a version | `worker/drafts.ts` |
| R2 `novels/<id>/assets/<chapterId or chung>/…` | Images | `worker/asset-storage.mts` |
| R2 `novels/<id>/trash/…` | Deleted images, restored by hand | `worker/asset-storage.mts` |
| D1 `novels` | Novel list | `worker/novels.ts` |
| D1 `repo_state` | Branches and proposals per novel | `worker/storage.ts` |
| IndexedDB `nb-studio` | Drafts on this device | `src/lib/client/drafts.ts` |
| IndexedDB `nb-demo-repo` | Demo repository | `src/lib/store/demo/idb-storage.ts` |
| `localStorage` / `sessionStorage` `nb-connection` | Current connection; includes the token in GitHub mode | `src/lib/client/connection.ts` |
| Cookie `nb_session` | Firebase ID token (HttpOnly, path `/api`) | `worker/index.ts`, `worker/auth.ts` |

Inside a manuscript, paths follow `src/lib/domain/paths.ts`: `content/project.json`,
`content/index.json` (generated), `content/acts/<id>.md` and `content/chapters/<id>.md`. Chapter
paths use stable IDs, so renaming a chapter or moving it to another act does not move its file.

## 6. External services

| Service | Used for | Code |
|---|---|---|
| Cloudflare Workers, R2, D1 | Hosting, API and storage | `wrangler.jsonc`, `worker/` |
| Firebase Authentication | Google sign-in; the Worker verifies the ID token | `src/lib/client/firebase.ts`, `worker/auth.ts` |
| Cloudflare Access | Older sign-in path, still supported | `worker/auth.ts` |
| GitHub API | Manuscript storage in GitHub mode | `src/lib/store/github/github-store.ts` |
| GitHub Pages | Static site, or only a redirect once Cloudflare is configured | `.github/workflows/pages.yml`, `scripts/pages-redirect.mjs` |
| Draw Things (local app, port 7860) | Image generation for story art | `stories/the-last-miracle/art/tools/dt_gen.py` |

**Roles:** emails in `EDITOR_EMAILS` are `editor`, other Google accounts are `viewer` (reader mode
and images only), and tokens in `AGENT_TOKENS` are `agent` (read, propose, comment).

## 7. Build, test and deploy

| Task | Command |
|---|---|
| Lint, typecheck, unit tests and build | `npm run check` |
| Unit tests | `npm test` |
| Static E2E | `NEXT_PUBLIC_BASE_PATH=/novel-builder npm run build`, then `npm run test:e2e` |
| Cloud E2E | `NEXT_PUBLIC_TARGET=cloudflare NEXT_PUBLIC_BASE_PATH= npm run build`, then `npx playwright test -c playwright.cloud.config.ts` |
| Production images in R2 | `npm run r2:assets -- <list, upload or trash>` (dry run without `--apply`) |

Every push runs lint, typecheck, unit tests, both builds and both E2E suites. Pushes to the default
branch also deploy: GitHub Pages always, and D1 migrations plus the Worker when the
`CF_D1_DATABASE_ID` variable is set.
