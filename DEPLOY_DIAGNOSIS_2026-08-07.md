# AITrinitySymphony.com — deploy diagnosis (2026-08-07)

Read-only diagnosis. **No DNS or production changes were made** — the gated steps
below are for Sean. Prepared by CC during the overnight run (surface F).

## TL;DR

`aitrinitysymphony.com` (the apex) is served by **no Vercel project**, and the
project meant to be its landing (`ai-trinity-symphony-landing`) has a **failing,
stale production build** that no longer matches this repo. Two things are crossed:
a framework mismatch and an unattached apex domain. Neither is fixed by code in this
repo as it stands today.

## The two projects (they overlap — pick one as canonical)

| Vercel project | Framework | Prod deploy | Custom domains | Notes |
|---|---|---|---|---|
| **`aitc`** (`prj_qPgbq2Mf…`) | Vite | **READY** (healthy) | `app.aitrinitysymphony.com`, `controller.aitrinitysymphony.com` | The live app + controller. Not the apex landing. |
| **`ai-trinity-symphony-landing`** (`prj_EtbAAh78…`) | **Next.js** | **ERROR** (2026-08-05) | none (only `*.vercel.app`) | Intended apex landing. Build broken + stale. |

The apex `aitrinitysymphony.com` and `www.` are attached to **neither**.

## Why the landing build errored

The last production deploy of `ai-trinity-symphony-landing` failed with:

```
Error: supabaseKey is required.
  Failed to collect page data for /api/trust/bft
  Command "npm run build" exited with 1
```

Root cause: a Next.js route `app/api/trust/bft/route.ts` constructed a Supabase
client **at module top-level** with an empty build-time key, so `next build` threw
while collecting page data.

**But that route exists on no current branch** (`main`, `feat/ga-2026-06-02-ecosystem-landing`,
`fix/cc-2026-08-06-landing-honest` — all absent), and **`main` today is a static
site** (`index.html` + `LICENSE`, no `app/`, zero `createClient`). So the errored
deploy is a **stale build of a since-deleted Next app**. The current repo and the
Vercel project's framework setting no longer agree.

## Exact steps for Sean (gated — do these; I did not)

1. **Decide the canonical apex project.** Recommendation: since `main` is now a
   static `index.html`, either
   - (a) set `ai-trinity-symphony-landing`'s **Framework Preset → "Other"** (static)
     so it serves `index.html`, then redeploy `main`; **or**
   - (b) if the Next.js hub is the real intent, restore that app on `main` (it is on
     no current branch) before redeploying.
   Do not leave the project on the **Next.js** preset while `main` is static — that
   is the mismatch that keeps producing broken/stale builds.
2. **Trigger a fresh production deploy from `main`** once (1) is set. *(prod deploy — gated.)*
3. **Attach the apex domain.** Add `aitrinitysymphony.com` (+ `www`) to the chosen
   project once its build is green. *(domain ownership — gated; do not flip DNS blindly.)*
4. **Reuse the existing Supabase key** if any route needs it at runtime — it is
   already present (the `aitc` project env / `.env.master`). Do **not** create a new
   one, and set it as a **runtime** env var, never relied on at build time.

## What I did NOT do (and why)
- No code fix: the failing route is on no branch here; `main` is static, so there is
  nothing in this repo to fix. The action is a Vercel config + domain decision, which is yours.
- No DNS change, no production deploy, no env-secret change — all gated.
