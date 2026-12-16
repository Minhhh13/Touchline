# TouchLine technical decisions

These are existing constraints verified against the code. When one changes, date the replacement and explain the migration or compatibility impact.

## Seeded results must replay

Challenges can cross devices. A different sequence of random draws can change the outcome even when the input seed stays the same. Restore the RNG from game state, save the updated state and use deterministic tie ordering. If a change moves draws, bump [ENGINE_VERSION](src/engine/version.ts), document it in section 15 of [Game design](docs/GAME_DESIGN.md) and follow [the online release procedure](docs/ONLINE.md). Check reproducibility in both local and verifier tests.

## Existing saves survive updates

A player's local game can outlive many builds. Read new optional fields with defaults and normalize required fields at [the save boundary](src/game/logic/save.ts). [Storage](src/game/saveStorage.ts) accepts older plain JSON as well as compressed saves. Keep the storage key and persistence version stable unless a tested migration carries existing games across.

## Keep heavy work away from the main thread

Quick seasons can block input on a phone. [The worker](src/game/quickWorker.ts) runs the shared [game jobs](src/game/quickJob.ts) so a faster path preserves the same seeded outcome. [Save encoding](src/game/saveEncoder.ts) also uses a worker, with a synchronous flush when the page is hidden. Preserve parity with the foreground path when changing either.

## Keep offline play independent

[Startup](src/main.tsx) conditionally loads online code. This keeps an unconfigured build playable without an account or network service. Keep privileged work in [the backend](supabase/functions) and check the browser bundle with `npm run check:dist-keys` after building. Ranked results use [server replay](src/online/server/service.ts) so the submitted score alone cannot decide a leaderboard result.
