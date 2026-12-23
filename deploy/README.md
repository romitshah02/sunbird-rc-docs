# Deploying Sunbird RC

The supported ways to run Sunbird RC (Registry v2.2.0, Credentials v2.2.0; last tested with v2.1.0). The docs' setup pages take
their commands and files from here, and setups are tested by following those pages (see
[`testing/`](../testing/README.md)).

| Folder | What it runs | For | Docs page |
| --- | --- | --- | --- |
| [`compose/registry/`](compose/registry/README.md) | The Registry with Postgres, Keycloak and the Claims service; optional profiles add the Credentials services (signed credentials) and the OID4VC service (wallets) | One machine: development, or production with `docker-compose.prod.yml` | [Registry with Docker Compose](../registry/install/docker-compose.md) |
| [`compose/credentials/`](compose/credentials/README.md) | The Credentials services on their own, with Postgres and Vault; optional OID4VC service | One machine: issuing from your own system | [Credentials with Docker Compose](../credentials/install/docker-compose.md) |
| [`helm/sunbird-rc/`](helm/sunbird-rc/README.md) | A Helm chart for Registry only, Credentials only, or both | Kubernetes: a local trial, or production across several nodes | [Kubernetes (Helm)](../use/kubernetes.md) |

Every Sunbird RC image is written with its release version, so there's nothing to pin. The docs build checks them
against `.vitepress/versions.json`, and `npm run new-release` moves them to a new release.

The images are published for `linux/amd64` only. They run on Apple silicon under emulation, which is fine for a trial
and slower; run production on amd64.
