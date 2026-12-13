# Installing and recovering packages

## Before installation

After [adding the Marketplace](../README.md), select a package and a Host in **Catalog**. If the Catalog changed while the form was open, review the new package before submitting.

For CPA, CPA B, Docker Registry and both Prism packages, set `BIND_ADDRESS` to `127.0.0.1` for loopback-only access. Prism B also publishes PostgreSQL. Stopping an instance does not release its reserved ports.

- [CPA](../packages/cpa/app.yaml) and [CPA B](../packages/cpa-b/app.yaml): Paste the complete [CLIProxyAPI configuration](https://github.com/router-for-me/CLIProxyAPI/blob/v8.1.23/config.example.yaml) in the config secret field. Keep the container listener on 8317 and provider auth under `/root/.cli-proxy-api`, even when the Host port differs. If a running container fails the probe, check that `GET /healthz` returns 2xx from the Host over plain HTTP on the published port. This verifies the proxy listener, not provider authorization. Changes made through the proxy survive restarts until a different submitted configuration replaces the file at startup.
- [Prism A](../packages/prism-a/app.yaml) and [Prism B](../packages/prism-b/app.yaml): Choose independent database passwords. Database name, user and password are set at installation. Keep the matching configuration and database together: the instance keys are in the configuration, not the database backup.
- [Cloudex: master key, origins and workspace hosts](../packages/cloudex/docs/operations.md)
- [SignalDeck: initialization and recovery](../packages/signaldeck/docs/operations.md)

## Updates and recovery

Check the instance's operation result and health before another change. For an installation failure, correct the cause and use **Start** on the same instance. A failed configuration rollback requires checking which release is active before trying again. See [Duckyard troubleshooting](https://github.com/coachpo/duckyard/blob/main/docs/operations.md).

To install another package version with [retained data](https://github.com/coachpo/duckyard/blob/main/docs/api/retained-data.md), first verify data compatibility and the original secrets. Use the same Host and package ID, a new instance ID and the retained source after uninstall. Acceptance transfers ownership even if startup fails. Recover through the successor; choosing empty storage or switching between A and B is not a rollback.
