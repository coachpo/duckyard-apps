# Cloudex installation

Generate the master key once with `openssl rand -hex 32` and keep it with the instance data. It cannot change after installation. Set the console origin to the exact URL the browser opens. Managed Codex grants require an HTTPS console origin or a loopback console with a separate HTTPS gateway origin behind a reverse proxy. Without a grant gateway, SSH, Git and the web terminal remain available.

Register workspace hosts in **Hosts → Add host**. Even for the Duckyard Host itself, use an address reachable from the control plane container, not `127.0.0.1`. The [package](../app.yaml) binds the Agent port to loopback by default; a remote Agent needs a reachable control plane. See [Cloudex operations](https://github.com/coachpo/cloudex/blob/v0.0.4/docs/operations.md).

Before creating workspaces, pull the image selected in **Settings** on every workspace host. The 0.0.4 control plane defaults to `ghcr.io/coachpo/cloudex-workspace:sha-028bf0c47441223e0b643e5110e48b75f16f562c`. Installing the control plane does not load it onto those hosts.
