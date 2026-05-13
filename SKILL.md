---
name: env-contract
description: Standardize environment variable contracts for web apps, monorepos, provider dashboards, local setup, and cleanup. Use when creating, auditing, or repairing env files; aligning `.env.example` with `.env.local`; separating local/preview/production values; configuring Vercel, Convex, Clerk, Stripe, Resend, or similar providers; or removing root env clutter and hardcoded URL/key fallbacks.
metadata:
  author: Leeor Nahum
  version: "1.0.0"
---

# Env Contract

Make env setup boring, explicit, and hard for agents to drift.

An env example is a contract, not a secret store and not a deployment database. Each runtime owns its own contract. Deployed environments supply values through their host or provider.

## Core Standard

- Put one committed `.env.example` beside each runtime that reads env.
- Put real local values in that runtime's `.env.local`; never commit it.
- Keep `.env.example` in the same key order and grouping as `.env.local`.
- Use the same key names across local, preview, and production. The environment supplies different values.
- Do not create `LOCAL_*`, `DEV_*`, and `PROD_*` triples unless the app truly connects to multiple environments at the same time.
- In monorepos, do not add root `.env*` unless root code genuinely reads env at runtime or a documented root tool requires it.
- Do not create host-specific examples such as `.env.vercel.example` by default.
- Add mode-specific example files only when the required key set differs or a real build artifact consumes a different file.

## Gitignore Contract

Use a repo-level ignore shape that blocks real env files while allowing committed examples:

```gitignore
.env
.env.*
!.env.example
!.env.*.example
```

Add project-specific secret file patterns when relevant:

```gitignore
*credentials*.json
*service-account*.json
*.pem
```

Do not unignore real env files to make a deploy easier.

## Runtime Ownership

Treat these as separate runtime contracts:

- Next app: `apps/web/.env.example` -> `apps/web/.env.local`
- Vite app or extension: `apps/extension/.env.example` -> `apps/extension/.env.local`
- Convex package/CLI surface: `packages/backend/.env.example` -> `packages/backend/.env.local`
- API request workspace: `api/.env.example` -> `api/.env.local`

Root package scripts, Turbo, and workspace manifests do not justify root env files by themselves.

## Environment Separation

Use these conceptual stages:

- `local`: values in `.env.local`, used from the developer machine.
- `preview`: deployed non-production values, usually in Vercel Preview, Convex dev, Clerk test/dev, Stripe test, Resend test-safe sender.
- `production`: live values in the production host/provider environment.

The key names stay the same across stages. Example: `NEXT_PUBLIC_CONVEX_URL` is one key. Local, preview, and production each set a different value in their own environment store.

When provider resources can mix, make the agent identify the intended source before wiring values. Examples: Convex dev vs prod deployment, Clerk test vs live app, Stripe test vs live mode, Resend sender/domain.

## Provider Stores

- `.env.example`: committed contract and setup hints.
- `.env.local`: developer-local real values, ignored.
- Vercel Preview/Production: deployed app values.
- Convex dashboard: deployment env values for Convex functions.
- Clerk, Stripe, Resend, Google, Tebex, Discord, and similar dashboards: provider-owned secrets and callback settings.
- CI secrets: automation-only values.

Inspect local/example files without printing secrets. Use provider CLIs or dashboards when available and safe. Ask the user only for values that cannot be found or accessed.

## Public And Server-Only Keys

- `NEXT_PUBLIC_*`, `VITE_*`, and similar framework prefixes are browser-exposed.
- Never put secrets behind public prefixes.
- Shared packages used by client bundles may read only public env values.
- Framework-magic keys can be real even if grep does not find them. Do not delete keys such as Clerk or Next provider keys just because they are consumed by framework internals.

## URLs And Origins

Prefer reliable runtime origin inference for the app's own current origin.

Use env or provider settings for:

- cross-app URLs
- external service URLs
- OAuth callback URLs
- webhook URLs
- browser extension site origins
- provider dashboard allowed origins
- device/API endpoints

Do not hardcode production URL fallbacks in app code. If a production domain is a true public product constant, document it as a constant rather than hiding it as a fallback.

## Setup And Cleanup Workflow

When invoked on a repo:

1. Inventory `.env*`, `.gitignore`, package manifests, app directories, and env reads.
2. Identify runtimes and their env owners.
3. Align each `.env.example` with the corresponding real local file if present, without copying secret values.
4. Remove root env files unless justified.
5. Remove unused or future-only example keys unless they are clearly marked.
6. Replace hardcoded secret or production URL fallbacks with required env, safe origin inference, or documented constants.
7. Verify deployed stage separation for provider-backed services.
8. Report missing values as key names and provider locations, never secret values.

## Turbo And Build Caches

If build or test outputs depend on env values, update Turbo task `env`, `globalEnv`, or `inputs` intentionally. Do not add root env files as a workaround for Turbo.

## Stop And Ask

Ask before:

- choosing whether preview should use dev or production resources
- moving a secret between provider stores
- rotating credentials
- changing DNS, OAuth callback domains, Stripe/Resend live settings, or production deployment values
- deleting an env key whose usage may be framework-magic or provider-magic
