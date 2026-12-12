# Package boundaries

The Server reads [marketplace.yaml](marketplace.yaml) and validates each listed [App Package](https://github.com/coachpo/duckyard/blob/main/docs/app-package.md). The selected package and configuration become an instance release. The Agent on the chosen Host applies that release. A Catalog sync does not reconfigure running instances.

Each package's `app.yaml` defines the installation form, storage and any health probe. Its `compose.yaml` defines the runtime. Use those files for field names, image identities, service dependencies and port mappings. The [package, release and instance](docs/glossary.md) have different lifetimes. See [installation and data reuse](docs/operations.md).

## Packages

- [Bark](packages/bark/) receives push requests for the Bark app; [Docker Registry](packages/registry/) serves a separate image store with manifest deletion enabled.
- [Cloudex](packages/cloudex/) installs the control plane. Workspace hosts are registered separately; the control plane does not take over the local Docker socket.
- [CPA](packages/cpa/) and [CPA B](packages/cpa-b/) run separate proxies. Each keeps its submitted configuration apart from provider authorization data.
- [Prism A](packages/prism-a/) and [Prism B](packages/prism-b/) each own a gateway and PostgreSQL database. A package selection also determines whether the database port is published.
- [SignalDeck](packages/signaldeck/) runs the app, Temporal and plugins together. The plugin images have their own identities; changing the app image alone does not select new plugin builds.
