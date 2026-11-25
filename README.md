# Duckyard Apps

Git Marketplace for Duckyard. The root `marketplace.yaml` lists the supported App Package directories.

In Duckyard Web, open **Catalog → Marketplaces → Add Marketplace** and enter this repository's Git URL. For a local repository visible to the Server, use an absolute `file:///` URL. Return to **Catalog**, select Bark, and choose a Host to install it.

## Bark

The package pins the upstream v2.3.9 multi-platform image digest. Bark listens on container port 8080, stores its database under `/data`, and responds to HTTP GET `/ping`. The published port defaults to 8080 and binds to the Host loopback interface. [Bark deployment documentation](https://github.com/Finb/Bark/blob/master/docs/en-us/deploy.md) · [Bark v2.3.9 release](https://github.com/Finb/bark-server/releases/tag/v2.3.9)
