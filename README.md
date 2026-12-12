# Duckyard Apps

In Duckyard Web, open **Catalog → Marketplaces → Add Marketplace** and enter this repository's Git URL. For a local repository visible to the Server, use an absolute `file:///` URL. Commit package changes to that local repository, then sync the source to load them.

For CPA, CPA B, Docker Registry and both Prism packages, set `BIND_ADDRESS` to `127.0.0.1` for loopback-only access. Prism B also publishes PostgreSQL.

## Cloudex

Add workspace hosts in the Cloudex console under **Hosts → Add host**. This includes the Duckyard Host itself, reached through an address the container can connect to rather than `127.0.0.1`. Before creating workspaces, pull the control plane's default workspace image `ghcr.io/coachpo/cloudex-workspace:sha-028bf0c47441223e0b643e5110e48b75f16f562c` on every workspace host, or the image saved under **Settings** if you changed it. [Cloudex operations](https://github.com/coachpo/cloudex/blob/v0.0.4/docs/operations.md)

Generate the master key once with `openssl rand -hex 32` and keep it with the instance data. It cannot change after install. Set the console origin to the exact URL the browser opens. Managed Codex grants need an HTTPS console origin or a separate HTTPS gateway origin served by your own reverse proxy.

## CPA and CPA B

Paste each instance's complete `config.yaml` in the **CLIProxyAPI config.yaml** secret field. Keep the container listen port at 8317 and use `/root/.cli-proxy-api` for the provider auth directory. Edits made through CLIProxyAPI persist across restarts. Submitting a different config secret replaces the stored config file on container start. [CLIProxyAPI configuration template](https://github.com/router-for-me/CLIProxyAPI/blob/v8.0.54/config.example.yaml)

## Prism A and Prism B

Set an independent PostgreSQL password for each instance. The database name, user, and password are fixed at install.

## SignalDeck

Supply six independent 32-byte hexadecimal values for the PostgreSQL bootstrap, Core, Finance, Notes and Temporal database passwords, and the platform encryption key. Keep those secrets with the instance's data. To retry an interrupted or failed install, use **Start** on the same instance after addressing its operation diagnostic.
