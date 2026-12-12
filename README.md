# Duckyard Apps

A Git Marketplace of independently installable [Duckyard](https://github.com/coachpo/duckyard) packages. The [marketplace index](marketplace.yaml) lists the available packages.

In Duckyard Web, open **Catalog → Marketplaces → Add Marketplace** and enter this repository's Git URL. For a local clone, use an absolute `file:///` URL visible to the Server. Commit changes to that clone before syncing: the Server reads a Git snapshot, not uncommitted files.

Check the [installation and recovery notes](docs/operations.md) before choosing a Host. In particular, some packages publish services beyond loopback.

## Packages

- [Bark](packages/bark/)
- [Cloudex](packages/cloudex/)
- [CPA](packages/cpa/)
- [CPA B](packages/cpa-b/)
- [Prism A](packages/prism-a/)
- [Prism B](packages/prism-b/)
- [Docker Registry](packages/registry/)
- [SignalDeck](packages/signaldeck/)

[Package boundaries](ARCHITECTURE.md) · [Contributing and validation](CONTRIBUTING.md) · [Package history](CHANGELOG.md)
