# TouchLine handoff

Checked 2026-12-16 UTC against `main` at `c2adad6` (PR #139). Check the latest commits and [detailed handover](docs/HANDOVER.md) before acting on this snapshot.

## Current baseline

- The latest merged change polishes appearance controls, logo motion and draft alignment. PR #137 added country trophy shelves and adjusted game flow. The deployment snapshot in section 0 of the long handover predates #139. Live status was not checked here.
- [The engine](src/engine/version.ts) remains on version 7. The later engine branches listed in the long handover are separate release work. Check the [online release procedure](docs/ONLINE.md) before changing seeded outcomes.
- This update adds startup instructions, a [code map](ARCHITECTURE.md), [technical decisions](DECISIONS.md) and this rolling snapshot. Gameplay, saves and hosting configuration are unchanged.

## Next checks

1. For iOS work, check open PR #140 and issue #68 first. Use [the phone checklist](docs/IOS.md) to check safe areas, resuming a draft, offline play and save sharing on a device.
2. For Home or accessibility work, compare open PR #122 and issue #13 against the latest UI and [accessibility notes](docs/ACCESSIBILITY.md). Reproduce any remaining gaps before revisiting earlier work.
3. Issue #17 tracks a checked-in Playwright smoke suite. Follow the existing [smoke instructions](CLAUDE.md) for UI changes. Confirm issue and PR status again before starting work.

## Verification

The open work above was checked against the issue and PR lists. TypeScript, production build, bundle key scan, verifier build and offline verifier passed locally. The full local simulation run stopped after timeouts in `quickWorker` and `qaEurope`. No assertion failures were observed before stopping. [The unchanged application and test inputs passed all three shards](https://github.com/Minhhh13/Touchline/actions/runs/42051164180). Check the latest PR run for this documentation change as well.

For local checks, install from the lockfile with `npm ci` and use `npm run typecheck && npm test && npm run build` in a clean checkout without service configuration. CI uses Node 22. See [AGENTS.md](AGENTS.md) for ongoing documentation and test expectations.
