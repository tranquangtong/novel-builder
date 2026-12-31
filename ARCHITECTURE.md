<!-- architecture: 74428358342143fdb84995296e02e6d9ccddfea1 -->
# Novel Builder: architecture

A private writing studio for long serial novels (UI text is Vietnamese). It is a Next.js static export plus a Cloudflare Worker that stores manuscripts in R2 and D1. The same frontend can also run without the Worker, against a private GitHub repo or a demo store in the browser.

The manuscript of "The Last Miracle" is **not** in this repo. It lives on the site and is accessed with `.claude/novel/nb.py`.

## 1. Big picture

```
 Browser: src/app, src/components
        |
        |  api("/api/...")                 src/lib/client/api.ts
        |
        +-- mode "cloud" ----- HTTP -----> Worker: worker/index.ts <--- agent CLI
        |                                    |  auth.ts (role)         .claude/novel/nb.py
        |                                    |  drafts, assets, reader  (Bearer nbagent_...)
        |                                    |
        +-- mode "github" / "demo"           |
        |   src/lib/client/local-api.ts      |
        |                                    |
        +----------------+-------------------+
                         v
          dispatch() + ROUTES     src/lib/core/api-routes.ts
                         v
          ManuscriptService       src/lib/core/service.ts
                         v
          RepoStore (interface)   src/lib/store/types.ts
             |                          |
        GitHubStore                 DemoStore -> MiniGit -> MgStorage
        api.github.com                              |-- IdbStorage   (demo: IndexedDB)
        (mode "github")                             |-- R2D1Storage  (cloud: worker/storage.ts)
                                                    `-- MemoryStorage (in-memory)
```

Things that are easy to miss:

- **Business logic is shared.** `src/lib/core/` runs both in the browser (GitHub/demo) and in the Worker (cloud). A change there affects all three modes.
- **`store/demo/` is also production code.** Cloud mode uses `DemoStore` and `MiniGit` on top of R2/D1 (`storeFor()` in `worker/novels.ts`), despite comments calling them demo-only.
- **The connection mode** (`demo`, `cloud`, `github`) is defined in `src/lib/client/connection.ts`. A build with `NEXT_PUBLIC_TARGET=cloudflare` accepts only `cloud`.
- **No dynamic routes.** The site is a static export, so IDs travel in the query string (`/chapter?id=`, `/proposal?n=`); build links with `src/lib/client/links.ts`.

## 2. Where to start reading

| If you want to see… | Start at |
|---|---|
| Every shared API operation | `ROUTES` in `src/lib/core/api-routes.ts` |
| Cloud-only endpoints (session, novels, reader, drafts, images) | `handleApi()` in `worker/index.ts` |
| Saving, conflicts, index, restore | `src/lib/core/service.ts` |
| Login and roles | `authenticate()` in `worker/auth.ts`; `canAccess()` in `src/lib/core/api-routes.ts` |
| Commits, branches, merging outside GitHub | `src/lib/store/demo/minigit.ts` |
| How cloud data is stored | `worker/storage.ts`, `migrations/0001_init.sql` |
| Which backend the browser uses | `src/lib/client/api.ts`, then `src/lib/client/backend.ts` |
| Menu and app frame | `CLOUD_NAV` and `NAV` in `src/components/Shell.tsx` |
| Page gating and redirects | `Gate` in `src/app/(studio)/layout.tsx` |
| Chapter editing, autosave, drafts | `src/components/ChapterEditor.tsx` |
| Reviewing and accepting a proposal | `src/components/ProposalReview.tsx` |
| Image gallery | `src/app/(studio)/gallery/page.tsx`, `src/lib/domain/gallery.ts` |
| Reader mode | `src/app/read/page.tsx`, `worker/reader.ts` |
| How agents write chapters | `.claude/commands/drafting.md`, `CLAUDE.md` |
| Data schema and flows in prose | `docs/SCHEMA_AND_FLOWS.md` |

## 3. Repository layout

### Top level

| Path | What it is |
|---|---|
| `src/` | Frontend and shared logic |
| `worker/` | Cloudflare Worker; has its own `tsconfig.json` |
| `migrations/` | D1 schema |
| `tests/` | Unit and E2E tests, with fakes in `tests/support/` |
| `scripts/` | Static server, Pages redirect, manuscript maintenance |
| `templates/manuscript/AGENTS.md` | Rules for agents working on a manuscript |
| `.claude/` | Agents, `/drafting` command, `nb.py`, canon checklist, prose style guide (`novel/van-phong.md`) |
| `stories/the-last-miracle/art/` | Character, scene and poster art, LoRA dataset, prompts and logs; not part of the web build |
| `docs/` | Setup (Cloudflare, Firebase), deployment, schema, verification |
| `.github/workflows/pages.yml` | CI and deploy |
| `wrangler.jsonc`, `next.config.ts` | Worker bindings; static export settings |
| `CLAUDE.md`, `AGENTS.md` | Rules for agents working in this repo; `AGENTS.md` points other agents to `CLAUDE.md` |

### `src/app/` — pages

| Path | What it is |
|---|---|
| `layout.tsx`, `globals.css` | Root layout, Content-Security-Policy, all styles |
| `read/page.tsx` | Reader mode, outside the studio shell |
| `(studio)/page.tsx` | Overview |
| `(studio)/novels/` | Novel list (cloud); wraps `CloudNovels.tsx`, including migration from GitHub |
| `(studio)/library/` | Acts and chapters |
| `(studio)/chapter/` | Chapter editor |
| `(studio)/gallery/` | Image gallery (cloud only) |
| `(studio)/proposals/`, `(studio)/proposal/` | Proposal list and review |
| `(studio)/history/` | History and restore |
| `(studio)/context/` | Context pack for agents |
| `(studio)/import/` | Import and export |
| `(studio)/settings/` | GitHub/demo connection; cloud mode redirects to `/novels` |

### `src/lib/`

| Path | What it is |
|---|---|
| `client/` | Browser only: API calls, connection, local drafts, Firebase login, hooks, links |
| `core/service.ts` | `ManuscriptService`: all manuscript operations |
| `core/api-routes.ts` | Shared route table, role checks, error mapping |
| `core/context-pack.ts`, `import-service.ts`, `init-structure.ts`, `agent-proposal.ts` | Individual operations called by the routes |
| `domain/` | Mostly pure helpers: types, paths, IDs, frontmatter, chapter format, word count, diff, import parser, gallery |
| `store/types.ts` | `RepoStore` interface and store errors |
| `store/github/github-store.ts` | Store backed by the GitHub REST API |
| `store/demo/` | `DemoStore`, `MiniGit`, IndexedDB storage, seed data, simulated agent |

### `worker/`

| Path | What it is |
|---|---|
| `index.ts` | Entry point: static assets, `/api/*` routing, same-origin check |
| `auth.ts` | Identity from agent token, Firebase, Cloudflare Access, or local dev email |
| `env.ts` | Bindings and variables |
| `novels.ts` | Create, list, rename novels; builds the store for each novel |
| `storage.ts` | `R2D1Storage`: objects in R2, state in D1 with compare-and-swap |
| `drafts.ts` | Autosaved drafts, separate from version history |
| `assets.ts` | Image upload, listing, serving, trash |
| `reader.ts` | Reader API; excludes Act 0 notes |

## 4. Roles (cloud)

| Role | Who | Can do |
|---|---|---|
| `editor` | Email in `EDITOR_EMAILS` | Everything |
| `agent` | Token in the `AGENT_TOKENS` secret, or an Access service token in `AGENT_CLIENT_IDS` | Read, open proposals, comment |
| `viewer` | Any other signed-in user | Novel titles, reader API, image files |

## 5. Data and storage

**Manuscript files** (paths inside a novel's store, defined in `src/lib/domain/paths.ts`): `content/project.json`, `content/index.json` (generated), `content/acts/<id>.md`, `content/chapters/<id>.md`, `content/summaries/`, `content/reviews/`, and `AGENTS.md`. Act 0 holds outlines and notes; `content/outlines/` and `content/canon/` are the older location. Chapter paths use stable IDs, so renaming a chapter does not move its file.

| Where | Key or name | Contents |
|---|---|---|
| R2 `novel-builder` | `novels/<id>/objects/<kind>/<sha>` | File contents and commits, immutable |
| R2 | `novels/<id>/assets/<chapter or chung>/…` | Images |
| R2 | `novels/<id>/trash/…` | Deleted images |
| R2 | `novels/<id>/drafts/<chapterId>.json` | Latest autosaved draft |
| D1 `novel-builder` | `novels`, `repo_state` | Novel list; branches and proposals with a version number |
| Browser IndexedDB | `src/lib/client/drafts.ts` | Drafts on the device |
| Browser IndexedDB | `nb-demo-repo` | Demo manuscript |
| Browser local/sessionStorage | `nb-connection` | Connection, including the GitHub token in `github` mode |
| Local, gitignored | `out/`, `.wrangler/`, `.dev.vars`, `.drafts/` | Build output, local Worker state, local variables, `/drafting` drafts |

## 6. External services

| Service | Used by |
|---|---|
| Cloudflare Workers, R2, D1 | `worker/`, `wrangler.jsonc` |
| Firebase Authentication (Google login) | `src/lib/client/firebase.ts`, `worker/auth.ts` |
| Cloudflare Access (older login, still supported) | `worker/auth.ts` |
| GitHub REST API | `src/lib/store/github/github-store.ts`, also migration in `src/components/CloudNovels.tsx` |
| Draw Things local API, port 7860 | `stories/the-last-miracle/art/tools/dt_gen.py` |

The CSP in `src/app/layout.tsx` limits where the browser can connect. Update it when adding a service.

## 7. Commands and ports

| Command | What it does |
|---|---|
| `npm ci` | Install dependencies (Node ≥ 20.9; CI uses 22) |
| `npm run dev` | Next.js dev server, no Worker |
| `npm run build` | Static export to `out/` |
| `npm start` | Serve `out/` on port 4321 |
| `npx wrangler dev` | Run the Worker locally; needs `out/` and `.dev.vars` |
| `npm run lint`, `npm run typecheck`, `npm test` | ESLint; TypeScript for app and Worker; Vitest |
| `npm run check` | Lint, typecheck, unit tests and build |
| `npm run test:e2e` | Playwright, demo and fake-GitHub modes, port 3200 |
| `npx playwright test -c playwright.cloud.config.ts` | Playwright against the local Worker, port 8788 |
| `npm run reindex -- <manuscript repo>` | Rebuild `content/index.json` in a manuscript clone |
| `npx tsx scripts/import-manuscript.ts <repo> <chapters.md>` | Convert a Google Docs export |
| `python3 .claude/novel/nb.py --help` | Agent CLI for the live manuscript |

The two E2E suites need different builds, and both use `out/`, so do not run them at the same time:

- `test:e2e`: build with `NEXT_PUBLIC_BASE_PATH=/novel-builder`.
- Cloud suite: build with `NEXT_PUBLIC_BASE_PATH=` (empty).

## 8. Tests

| Path | Covers |
|---|---|
| `tests/unit/` | Domain helpers, service, GitHub store, merge base, image insertion, gallery, Worker |
| `tests/e2e/` | Static site in demo mode (`flows.spec.ts`) and GitHub mode (`github-mode.spec.ts`) |
| `tests/e2e-cloud/cloud.spec.ts` | Worker on workerd with local R2/D1 |
| `tests/support/` | Fake GitHub API; fake R2 and D1 (in-memory SQLite running the real migrations) |

`src/lib/domain/agents-md.ts` must match `templates/manuscript/AGENTS.md` exactly; a unit test enforces this. When adding a route to `ROUTES`, also add it to `ROUTE_KEYS` in the same position, because role checks look it up by index.

## 9. CI and deploy

`.github/workflows/pages.yml` runs on every push: lint, typecheck, unit tests, then a build and E2E run for each target. Only the default branch deploys:

- **GitHub Pages:** the full static site, or just a redirect page (`scripts/pages-redirect.mjs`) once `CF_D1_DATABASE_ID` is set.
- **Cloudflare:** only when `CF_D1_DATABASE_ID` is set. It fills the D1 ID into `wrangler.jsonc`, applies migrations, deploys the Worker, and updates the agent tokens if `NB_AGENT_TOKENS` is set.
