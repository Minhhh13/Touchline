# TouchLine architecture

TouchLine runs the simulation in the browser. The optional online layer adds shared challenges, leaderboards and account sync. The iOS shell packages the web game with Capacitor.

## Follow a game

1. **Boot and render.** [src/main.tsx](src/main.tsx) starts localization and mounts [App](src/ui/App.tsx). [Lazy screens](src/ui/lazyScreens.tsx) keep secondary views off the initial path. See the [design system](docs/DESIGN_SYSTEM.md) for shared presentation rules.
2. **Load squads.** [The pack loader](src/game/packs.ts) caches league data from [public/data](public/data) and adds classic seasons on demand. Change the import pipeline under [scripts/import](scripts/import) and follow the [data guide](docs/DATA.md) when regenerating data.
3. **Apply an action.** [The Zustand store](src/game/store.ts) orchestrates actions and Immer updates. [Game logic](src/game/logic) applies mode rules to [game state](src/game/types.ts). The [engine](src/engine) consumes seeded randomness for the simulation. [Quick season jobs](src/game/quickJob.ts) use the same logic in a worker on a copy of the game.
4. **Resume.** [Save storage](src/game/saveStorage.ts) coalesces writes and stores compressed JSON in local storage. [Save normalization](src/game/logic/save.ts) supplies defaults for older saves. Test both resuming an old game and starting a fresh one after changing persisted state.

## Follow a shared result

[Online configuration](src/online/config.ts) gates [online startup](src/online/boot.ts). The offline build needs no service credentials. For ranked play, trace a submission through [the client](src/online/api.ts), [the server handler](src/online/server/service.ts) and the relevant [verifier](src/online/server). The server replays the run against the pinned game data. The [online guide](docs/ONLINE.md) covers the contract, database and engine release sequence.

## Builds and tests

- [Vite](vite.config.ts) builds the web client in `dist/` and emits a content-hashed verifier under `dist/edge/`. [The service worker](public/sw.js) caches assets on production web builds. Native builds bundle the assets instead. See the [iOS guide](docs/IOS.md).
- Start with the tests closest to the changed module. [CI](.github/workflows/ci.yml) checks the build and verifier and splits PR tests across shards. See [AGENTS.md](AGENTS.md) for local checks and [the full handover](docs/HANDOVER.md) for deployment details.
