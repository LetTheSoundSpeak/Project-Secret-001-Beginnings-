# Build plan — Project Secret 001 (Beginnings)

Technical plan for a **standalone public web app**. Implementation starts only after you approve this doc (and flesh out [VISION.md](./VISION.md)).

## Recommended stack

| Layer | Choice | Why |
|-------|--------|-----|
| UI | **React 19 + TypeScript** | Familiar, strong ecosystem, easy to hire/automate. |
| Bundler | **Vite** | Fast dev, simple mental model, great static output. |
| Routing | **React Router** | Client routes for a multi-screen app without a heavy framework. |
| Styling | **CSS modules** or **Tailwind** (pick one at scaffold) | Modules = minimal deps; Tailwind = speed if you want utility-first. |
| Data (v1) | **Static JSON / in-repo content** + React state | Fits “public site” with no login; add API only when VISION requires it. |
| Quality | **TypeScript strict**, **Oxlint** or ESLint, `tsc --noEmit` in CI | Cheap safety net from day one. |

### Deliberately not in v1

- Next.js / SSR — only needed for heavy SEO or server secrets; we can migrate later.
- Postgres, PGlite, MY WEB patterns — unrelated product.
- Auth — add when VISION demands accounts.

### Alternatives (if you push back)

| If you need… | Instead consider… |
|--------------|-------------------|
| Strong SEO + OG per route | **Astro** or **Next.js** static export |
| Mostly marketing pages + one app island | **Astro** with React islands |
| Real-time or user-generated content early | **Vite + small API** (e.g. Hono on Cloudflare Workers) |

**Default recommendation:** stay on **Vite + React** until VISION forces otherwise.

## Hosting and deploy

| Item | Recommendation |
|------|------------------|
| Host | **Cloudflare Pages** or **Vercel** (both fit a Vite static build) |
| Repo | GitHub `LetTheSoundSpeak/Project-Secret-001-Beginnings-` |
| Branch | `main` → production on every merge |
| Preview | PR preview URLs (built-in on both hosts) |
| Domain | Custom domain when you have a public name |

Build command (expected after scaffold):

```bash
npm ci
npm run build
```

Publish directory: `dist/` (Vite default).

### Public-app checklist

- Environment variables only for **non-secret** public config (`VITE_*`); true secrets stay on the server or out of v1.
- `robots.txt` / meta tags aligned with “public on the open web”.
- Basic error page and 404 route.

## Repository layout (after scaffold)

```text
Project-Secret-001-Beginnings-/
  docs/           # VISION, BUILD (this file), ADRs later
  public/         # static assets
  src/
    app/          # routes, layout shell
    components/
    content/      # JSON/MD for copy and data (if static)
    styles/
  index.html
  package.json
  tsconfig.json
  vite.config.ts
```

## How we work (process)

```mermaid
flowchart LR
  A[VISION filled in] --> B[Approve BUILD.md]
  B --> C[Scaffold + CI]
  C --> D[Vertical slice 1]
  D --> E[Deploy preview]
  E --> F[You verify]
  F --> G[Merge → production]
```

1. **Docs** — You approve vision + build (this step).
2. **Scaffold** — Vite app, scripts (`dev`, `build`, `preview`), GitHub Action for typecheck + build.
3. **Slice 1** — Smallest shippable “Beginnings” per VISION must-haves.
4. **Deploy** — Connect host to GitHub; first production URL.
5. **Iterate** — Slice 2+ only after slice 1 is live.

Branches: `cursor/<topic>-703a` → PR → `main`.

## CI (minimal)

On pull request and `main`:

- `npm ci`
- `npm run lint` (if configured)
- `npm run build`

No deploy from CI until you connect Vercel/Cloudflare (one-time dashboard step).

## Phases

| Phase | Deliverable | Blocked by |
|-------|-------------|------------|
| **0** | VISION + BUILD approved | Your answers in VISION |
| **1** | Empty runnable app + CI + README run instructions | Phase 0 |
| **2** | Beginnings slice 1 (3 features) + preview deploy | Phase 1 |
| **3** | Production domain, polish, performance pass | Phase 2 |

## Open technical decisions (confirm at approval)

- [ ] **Tailwind vs CSS modules**
- [ ] **Cloudflare Pages vs Vercel**
- [ ] **English-only vs Swedish UI** (or both)
- [ ] **Analytics** — none / Plausible / other privacy-friendly default

Reply with: **approve BUILD as written**, or list changes. After that, we scaffold Phase 1 in the repo.