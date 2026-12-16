# AGENTS.md

TouchLine is a deterministic football game for the browser, also packaged for iOS.

## Start every session

1. Check the branch, local edits and latest commits with `git status -sb` and `git log -5 --oneline`. Preserve work already in the checkout.
2. Read [HANDOFF.md](HANDOFF.md) for the latest snapshot, [ARCHITECTURE.md](ARCHITECTURE.md) for the code paths and [DECISIONS.md](DECISIONS.md) for the reasons behind the constraints.
3. Read the full agent guide in [CLAUDE.md](CLAUDE.md), the in-progress table and newest entries in [docs/HANDOVER.md](docs/HANDOVER.md), [CONTRIBUTING.md](CONTRIBUTING.md) and the relevant design or operations guide. Check open issues and PRs for overlapping work.
4. Compare the notes with the branch, implementation, tests and workflows before relying on them. Record discrepancies and distinguish what shipped from what is only proposed. Flag anything you cannot verify.

## The six rules that matter most

1. **Seeded randomness only.** No `Math.random` or `Date` in `src/engine` or `src/game/logic` beyond the exceptions listed in CLAUDE.md (`randomSeed`, `dailySeed`, game ids and `createdAt`). Rehydrate with `Rng.fromState(game.rngState)` and write back `rng.getState()`. If a change alters how many random draws, or their order, a spin, match, season or event takes, bump `ENGINE_VERSION` in `src/engine/version.ts` and note it in `docs/GAME_DESIGN.md` section 15.
2. **Old saves must load.** New persisted fields are optional and read with `??`. Required defaults go in `normaliseGame` (`src/game/logic/save.ts`). Never change `SAVE_KEY` (`touchline-save-v1`) or the persist version without a migration.
3. **Immer recipes return nothing.** In a direct `produce` call, wrap value-returning calls in `void` or a block body (`mutate` in `store.ts` already does). Never mutate state read from the store.
4. **Green before push.** `npm run typecheck && npm test && npm run build` (strict TypeScript, no `any`, no unused symbols), a Vitest test for every behaviour, Playwright smokes for UI changes, and `docs/FEATURES.md` plus `docs/GAME_DESIGN.md` updated with the feature. Change the README summary only for a new mode or headline feature.
5. **Branch, PR, no secrets.** One feature branch per change, PR into `main`, CI green, never force-push `main`. No secrets in the repo. The Supabase `service_role` key never reaches the browser or a `VITE_` variable.
6. **Keep the handover current.** Follow the handover section in [CLAUDE.md](CLAUDE.md) in the same PR as the change. Update the in-progress table, shipped features, hosting notes and known issues as applicable. Append a dated line to the change log in [docs/HANDOVER.md](docs/HANDOVER.md). Keep earlier entries intact.

## Before handing work back

After meaningful changes, refresh [HANDOFF.md](HANDOFF.md) in the same PR with the current baseline, completed work, checks and their results, unresolved issues and concrete next steps. Keep the snapshot short. Link to the detailed handover for history. Update [ARCHITECTURE.md](ARCHITECTURE.md) when boundaries or data flows change and [DECISIONS.md](DECISIONS.md) when a technical choice changes. Record the reason and mark superseded decisions. Update [CLAUDE.md](CLAUDE.md) for command, path or convention changes and [CONTRIBUTING.md](CONTRIBUTING.md) when collaboration changes.

This repository is public. Never store credentials, tokens, private configuration, user data or unredacted logs in these notes. Confirm deployment separately before describing a release as live.
