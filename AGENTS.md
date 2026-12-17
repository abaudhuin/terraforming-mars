# Terraforming Mars

The Node server in `src/server/` owns game rules and persistence. The Vue client in `src/client/` renders choices. Keep shared models in `src/common/` independent of either runtime. The `@/` alias points to `src/`.

A card spans its server class, `CardName`, module manifest, rendering metadata and tests. Existing declarative behaviors cover many effects. Deferred actions and server inputs carry multi-step choices across turns. Check expansion compatibility and exact-text translations when changing a card or its UI.

## Evidence

[Build and test workflows](docs/build-test-workflow.md) cover development and verification. Use the relevant Vitest projects (`npm run test:server`, `npm run test:client`), `npm run lint` and `npm run build` as appropriate. Card tests use `testGame()` and `TestPlayer`. Client tests use Vue Test Utils.

For player-facing work, the [UX contract](docs/ux-contract.md) defines the behavior to preserve. Keep styling with its [owning component](docs/css-architecture.md) and check affected consumers of shared styles. Consider what should remain visible, stable and reachable as the game updates.

Choose [visual cases](docs/visual-test-cases.md) for affected states. Inspect the actual pixels for visual claims and exercise real game transitions for interaction and multiplayer claims. Report any gaps. Major visual changes and release acceptance require an independent reviewer of the diff and relevant evidence.
