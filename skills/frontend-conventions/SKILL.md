---
name: frontend-conventions
description: Use when changing UI code, components, styling, build config or tests in a Next 16 / React 19 or Vue 3 project, in the personal web repos or the client Vue repositories, and when a frontend build or test is failing.
---

# Frontend conventions

Two stacks, one set of rules. Identify the stack from `package.json` before anything else.

## Which stack is this

| Signal in `package.json` | Stack | Repos |
|---|---|---|
| `"next": "^16"`, `"react": "^19"` | Next 16 / React 19 (App Router) | `Personal/code/web/10ax.github.io`, `web/skv-web` |
| `"vue": "^3.3"`, `"vite": "^3"`, `"quasar"` | Vue 3 + Vite 3 + Quasar | `source/gitlab/piattaforma-farmacie/farmacie-web` (`vue/`), `source/gitlab/regcef/regcef-web` |

## Rules that hold for both

- **Package manager is a property of the repo, not the task.** Personal repos use pnpm;
  the client Vue repos use npm (`package-lock.json`). Never migrate one in a feature change.
- **Strict TypeScript.** No `any` without a reason written next to it. Run the typecheck
  before claiming done.
- **Verify with the real commands, not a guess.** Next: `pnpm build` + `pnpm test` (Vitest).
  Vue: `npm run build` (or the repo's build script) — read `scripts` first.
- Coverage thresholds are per-repo (skv-web enforces 90% lines/statements/functions/branches);
  do not lower them.

## Next 16 / React 19

- App Router: code lives under `src/app/`, shared pieces in `src/components/` and `src/lib/`.
- Server components by default; `'use client'` only where state or effects require it.
- Styling, MDX (`next-mdx-remote`), and the sprite build (`scripts/build-sprite.ts`) are
  already wired — extend, do not replace.

## Vue 3 + Vite 3 + Quasar

- Composition API with `<script setup>`. State via Pinia, routing via vue-router.
- Client repositories are **read-only by default**: propose a diff, never push, never
  reformat a file you were not asked to touch.
