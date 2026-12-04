# Vision — Project Secret 001 (Beginnings)

## One-line intent

**A public, interactive web application** — its own product, not an extension of MY WEB 2.0.

The codename *Secret 001* is the working title until we lock a public name and domain.

## Audience

| | |
|---|---|
| **Who** | Anyone on the open web |
| **Privacy** | Public by default (discoverable, shareable URL) |
| **Trust** | Visitors should understand what the site is within seconds |

## Product principles (proposed)

1. **Clear purpose** — First screen answers: what is this, what can I do here?
2. **Fast and boring infra** — Static or edge-hosted; no custom servers until we need them.
3. **Small surface area** — Ship one complete “beginnings” slice before feature sprawl.
4. **Own identity** — Visual and naming separate from MY WEB; no shared login or database.
5. **Secrets stay secret** — If the experience includes hidden content, spoilers and drafts stay out of the public repo until release time.

## What we still need from you

These choices shape copy, structure, and whether we need a backend in v1.

| # | Question | Your answer (fill in) |
|---|----------|------------------------|
| 1 | **What does the app do?** (one paragraph) | |
| 2 | **Core loop** — What does a visitor do in the first 2 minutes? | |
| 3 | **Tone** — e.g. playful, serious, mysterious, utilitarian | |
| 4 | **“Secret”** — marketing mystery, hidden layers, or just a codename? | |
| 5 | **Must-have for “Beginnings”** — 3 features max for first public release | |
| 6 | **Nice-to-have** — explicitly not in v1 | |
| 7 | **Public name + domain** — if known | |

## Success for “Beginnings” (release 0)

We call **Beginnings** done when:

- [ ] Deployed at a stable public URL (HTTPS, acceptable Lighthouse scores).
- [ ] The three must-have features work end-to-end on desktop and mobile.
- [ ] No secrets (API keys, unreleased story beats, private data) in the client bundle or git history.
- [ ] A short `README` explains how to run and deploy for future you.

## Non-goals (for now)

- Accounts, payments, or admin panels (unless you add them to must-haves above).
- Coupling to MY WEB 2.0 data, auth, or Postgres.
- Perfect design system on day one — coherent beats comprehensive.

## Approval gate

When **BUILD.md** stack and phases look right **and** the table above is filled in (or we agree on placeholders), we scaffold the repo and implement **Beginnings** slice 1.