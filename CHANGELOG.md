# Package history

## Catalog changes

- [d57a786](https://github.com/coachpo/duckyard-apps/commit/d57a7863925bdfce9f16699ef798f1c3b9dd2dcc): CPA and CPA B now require a successful HTTP health check. Sync the catalog to pick up the probe for new installs; existing releases keep their original checks.
- [f86bd11](https://github.com/coachpo/duckyard-apps/commit/f86bd1192207fbf8eb711db6d61b5fe8b411b1f6): both CPA packages now use CLIProxyAPI 8.1.23.

- [4b34615](https://github.com/coachpo/duckyard-apps/commit/4b34615aa6f16c17f915b81133c0a7d6d769de2c): CPA and CPA B switched from CLIProxyAPI 8.1.4 to 8.0.54. Both Prism packages switched from PostgreSQL 16.16 to 16.15 without changing the Prism package version.
- [bb46abe](https://github.com/coachpo/duckyard-apps/commit/bb46abefb02d417a110cc820f25dc1dc51bcdf34): Cloudex 0.0.4 replaced the 0.0.1 package whose pinned images failed to pull.
- [17c0858](https://github.com/coachpo/duckyard-apps/commit/17c0858f7ba26b769b594ecf95e53d5bf0a7d417): added the Cloudex control plane.
- [c699c52](https://github.com/coachpo/duckyard-apps/commit/c699c52314d2ef4fd11ed79419ac6710c23feb82): added CPA, CPA B, Docker Registry, Prism A, Prism B and SignalDeck.
- [06554f9](https://github.com/coachpo/duckyard-apps/commit/06554f9b667cdb093f190e6d862f48e6ac847ed9): added Bark.
