---
title: "Requirements"
description: "Software versions and infrastructure needed to run the Sunbird RC Registry, the Credentials services, or both."
---

# Requirements

Software versions and infrastructure for Sunbird RC, checked against the release images. Use the common table, then the
[Registry](#registry) table, the [Credentials](#credentials) table, or both.

## Common to both

| Software | Recommended | Minimum |
| --- | --- | --- |
| Linux | 24.04 LTS | 22.04 LTS |
| Docker | 29.x | 25.0 |
| Docker Compose | 5.x | 2.0 |
| Kubernetes (with Helm) | 1.33 | 1.30 |
| Helm | 4.x | 3.14 |
| PostgreSQL | 16 (as in the setups) | 14 |
| HashiCorp Vault | 1.13.3 | 1.13.3 |
| nginx | `sunbird-rc-nginx` image | `sunbird-rc-nginx` image |

## Registry

| Software | Version | Needed for |
| --- | --- | --- |
| Keycloak | 14.0.0 (in the `sunbird-rc-keycloak` image) | Sign-in |
| Java | 11 (Registry, Claims); 8 (ID Gen, Encryption images) | Building from source |
| Go | 1.25.0 | Building the Notification and Metrics services from source |
| Elasticsearch | 6.8.23 | Discovery from a search index (optional) |
| Kafka (Confluent, with Zookeeper) | 7.6.1 (`sunbird-rc-core`'s main Compose file uses `latest`) | Asynchronous creation, metrics (optional) |
| ClickHouse | 23.4.2.11 | Metrics (optional) |
| Redis | Any current release | More than one Registry replica, metrics (optional) |
| MinIO or S3 | Any current release | File storage (optional) |

Vault is needed only with signed credentials (Signature V2), which also need the [Credentials](#credentials) services.

## Credentials

| Software | Version | Needed for |
| --- | --- | --- |
| Node.js | 20.11.0 (the images' base, `node:20.11.0-alpine3.18`) | Building from source |
| Azure Key Vault or Managed HSM | n/a | Keeping issuer keys in Azure instead of Vault (optional, [Signing keys](/credentials/configure/signing-keys)) |
| OpenID Connect provider | Any that issues JWT access tokens | [Self-service issuance](/credentials/wallets/wallet-integration#self-service-issuance) to wallets (optional) |
| Redis | Any current release | More than one OID4VC service replica (optional): `SESSION_STORE=redis` and `REDIS_URL`, or `oid4vc.redisUrl` in the chart; otherwise sessions stay in memory |

Node.js 20 reached end of life in April 2026; the {{version:credentials}} images still use it.

## Typical production requirements

For Docker Compose on one server ([Registry](/registry/install/docker-compose#production), [Credentials](/credentials/install/docker-compose#production)) or Kubernetes across several nodes ([Kubernetes (Helm)](/use/kubernetes)):

| Component | Nodes | Specification |
| --- | --- | --- |
| Your front end (behind a CDN) | 1 (small) | 2 core, 4 GB RAM minimum |
| Docker host (Registry, Keycloak, Credentials services) | 1 | 4 core, 8 GB RAM, 200 GB storage |
| PostgreSQL | 2 | 4 core, 8 GB RAM, 500 GB storage |
| Elasticsearch (if needed) | 1 | 4 core, 8 GB RAM, 200 GB storage |
| Load balancer | n/a | Based on cloud provider |
