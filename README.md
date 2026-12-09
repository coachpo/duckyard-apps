# Duckyard Apps

Git Marketplace for Duckyard. The root `marketplace.yaml` lists the supported App Package directories.

In Duckyard Web, open **Catalog → Marketplaces → Add Marketplace** and enter this repository's Git URL. For a local repository visible to the Server, use an absolute `file:///` URL. Commit package changes to that local repository, then sync the source to load them. Return to **Catalog**, select a package, and choose a Host to install it.

## Bark

The package pins the upstream v2.3.9 multi-platform image digest. Bark listens on container port 8080, stores its database under `/data`, and responds to HTTP GET `/ping`. The published port defaults to 8080 and binds to the Host loopback interface. [Bark deployment documentation](https://github.com/Finb/Bark/blob/master/docs/en-us/deploy.md) · [Bark v2.3.9 release](https://github.com/Finb/bark-server/releases/tag/v2.3.9)

## Cloudex

The package pins the Cloudex 0.0.4 multi-platform image digests for the control plane, `cloudex-api` and `cloudex-web`, and runs no Host Agent, so it never mounts the Docker socket. Add workspace hosts in the Cloudex console under **Hosts → Add host → SSH direct**. This includes the Duckyard Host itself, reached through an address the container can connect to rather than `127.0.0.1`. A remote Host Agent can enroll through the published Agent port. Before creating workspaces, pull the control plane's default workspace image `ghcr.io/coachpo/cloudex-workspace:sha-028bf0c47441223e0b643e5110e48b75f16f562c` on every workspace host, or the image saved under **Settings** if you changed it. [Cloudex operations](https://github.com/coachpo/cloudex/blob/v0.0.4/docs/operations.md)

Generate the master key once with `openssl rand -hex 32` and keep it with the instance data. It cannot change after install. Set the console origin to the exact URL the browser opens. Managed Codex grants need an HTTPS console origin or a separate HTTPS gateway origin served by your own reverse proxy. Without either, SSH, Git, and the web terminal still work. The console, SSH Gateway, and Agent ports default to 3000, 2222, and 9443 on the Host loopback. The OAuth callback listens on loopback port 1455, or 1457 when configured.

## CPA and CPA B

Both packages pin CLIProxyAPI v8.0.54. CPA publishes port 8317 by default and CPA B publishes port 8318. Both forward to container port 8317. Set `BIND_ADDRESS` to `127.0.0.1` for loopback-only access. The default timezone is `Europe/Helsinki`.

Paste each instance's complete `config.yaml` in the **CLIProxyAPI config.yaml** secret field. Keep the container listen port at 8317 and use `/root/.cli-proxy-api` for the provider auth directory. The package stores the config and provider auth in separate managed directories per instance. Edits made through CLIProxyAPI persist across restarts. Submitting a different config secret replaces the stored config file on container start. [CLIProxyAPI configuration template](https://github.com/router-for-me/CLIProxyAPI/blob/v8.0.54/config.example.yaml)

## Docker Registry

The package pins Registry 3.1.2 and uses the Curse registry settings for storage, manifest deletion, and response headers. The published port defaults to 5000 and data persists in `/var/lib/registry`. Set `BIND_ADDRESS` to `127.0.0.1` to restrict access to the Host loopback.

## Prism A and Prism B

Both packages pin Prism 1.1.21 and PostgreSQL 16.15 Alpine. Set an independent PostgreSQL password for each instance. The database name, user, and password are fixed at install. An initialization task prepares the persistent config directory for UID/GID 1000. Prism generates its configuration and keys on first start and runs its database migrations after PostgreSQL is ready.

Prism A publishes HTTP on 8087. Prism B publishes HTTP on 8088 and PostgreSQL on 8432. The app and database ports are configurable where published. Set `BIND_ADDRESS` to `127.0.0.1` for Host loopback access.

## SignalDeck

The package pins SignalDeck 0.3.0 and the Finance, Notes, and Digital Oracle plugin images independently. The app publishes HTTP on Host loopback port 8089 by default. PostgreSQL, Temporal, and plugin endpoints are internal to the instance.

Supply six independent 32-byte hexadecimal values for the PostgreSQL bootstrap, Core, Finance, Notes and Temporal database passwords, and the platform encryption key. Keep those secrets with the instance's data. Duckyard waits for the database, schema and namespace tasks, and plugin initialization. To retry an interrupted or failed install, use **Start** on the same instance after addressing its operation diagnostic.
