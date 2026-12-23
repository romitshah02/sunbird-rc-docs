---
title: "Registry releases"
---

# Registry releases

Release history of the Registry.

Registry and Credentials are both released from the `sunbird-rc-core` repository, with the same version. Run a
Registry release with the Credentials release it is listed with:

{{version-compatibility}}

## v2.2.0: rebuilt images

Released with Credentials `v2.2.0`. The Registry's code is the same as in `v2.1.0`; the repository's gateway and
Compose files change for the new Credentials features.


*2026-12-22 · Registry and Credentials*

::: card
[v2.2.0: latest release](/registry/releases/v2.2.0)
:::

---

## v2.1.0: OID4VCI wallet offers, security fixes

*2026-08-10 · features, fixes*

Adds an optional, off-by-default hook that asks for an OpenID4VCI wallet offer after the registry issues a credential (`oid4vc_enabled`, `oid4vc_offer_url`; the offer is only logged, so holders can't use it), nginx routes for the optional `oid4vc-service`, and a second round of CVE fixes. For the Credentials side of this tag, see the [Credentials v2.1.0 release notes](/credentials/releases/v2.1.0).

::: card
[v2.1.0](/registry/releases/v2.1.0)
:::

---

## v2.0.3: Security and stability

*2026-07-07 · fixes, improvements*

A maintenance release: CVE remediation and platform hardening across all core services, with no new capability. Java and Spring dependencies moved onto patched versions, service images were rebuilt on Eclipse Temurin 11 as non-root with pinned tags and healthchecks, committed secrets were purged from the repository, and three concurrency fixes landed in the registry itself.

::: card
[v2.0.3](/registry/releases/v2.0.3)
:::

---

## v1.0.0: OAuth2 everywhere, field-level encryption, functional identifiers

*2023-11-15 · improvements*

The release that loosened the tie to Keycloak: any OAuth2/OIDC provider can issue the tokens the registry checks (creating owners' accounts still needs Keycloak; other providers are experimental). Also introduced field-level encryption and masking for private fields, functional identifier generation via DIGIT Id-Gen, and the migration of platform images from Docker Hub to GHCR.

::: card
[v1.0.0](/registry/releases/v1.0.0)
:::

---

## Other releases

`v2.0.2`, `v2.0.1`, `v2.0.0` (and its release candidates), `v1.0.1` and `v0.0.14` aren't covered here: see their notes
on [GitHub](https://github.com/Sunbird-RC/sunbird-rc-core/releases).

---

## Artifacts

All images are on GHCR. Pin an explicit tag rather than `latest`.

| Artifact                    | Image                                                      |
| --------------------------- | ---------------------------------------------------------- |
| Sunbird-RC Core             | `ghcr.io/sunbird-rc/sunbird-rc-core`                       |
| Claims services             | `ghcr.io/sunbird-rc/sunbird-rc-claim-ms`                   |
| Certificate Signer services | `ghcr.io/sunbird-rc/sunbird-rc-certificate-signer`         |
| Certificate services        | `ghcr.io/sunbird-rc/sunbird-rc-certificate-api`            |
| Notification services       | `ghcr.io/sunbird-rc/sunbird-rc-notification-service`       |
| Digilocker services         | `ghcr.io/sunbird-rc/sunbird-rc-digilocker-certificate-api` |
| Metrics services            | `ghcr.io/sunbird-rc/sunbird-rc-metrics`                    |
| Bulk issuance services      | `ghcr.io/sunbird-rc/sunbird-rc-bulk-issuance`              |
| Public Key services         | `ghcr.io/sunbird-rc/sunbird-rc-public-key-service`         |
| Context Proxy services      | `ghcr.io/sunbird-rc/sunbird-rc-context-proxy-service`      |
| Keycloak                    | `ghcr.io/sunbird-rc/sunbird-rc-keycloak`                   |
| ID Generation services      | `ghcr.io/sunbird-rc/id-gen-service`                        |
| Encryption services         | `ghcr.io/sunbird-rc/encryption-service`                    |
| Nginx gateway               | `ghcr.io/sunbird-rc/sunbird-rc-nginx`                      |
| Identity services           | `ghcr.io/sunbird-rc/sunbird-rc-identity-service`           |
| Credential Schema services  | `ghcr.io/sunbird-rc/sunbird-rc-credential-schema`          |
| Credentials services        | `ghcr.io/sunbird-rc/sunbird-rc-credentials-service`        |
| OID4VC services             | `ghcr.io/sunbird-rc/sunbird-rc-oid4vc-service`             |

::: info
The identity, credential schema, credentials and OID4VC images belong to Credentials. The registry uses the first three when Signature V2 is enabled, and calls `oid4vc-service` only when `oid4vc_enabled=true`. `certificate-signer` and `certificate-api` are only used by the Signature V1 stack (`docker-compose-v1.yml`). Not every image gets a tag for every release: the notification, ID Gen, encryption and metrics images were not published with a `{{version:registry}}` tag, so `{{version:registry}}` uses notification `{{version:registry:sunbird-rc-notification-service}}`, ID Gen `{{version:registry:id-gen-service}}`, encryption `{{version:registry:encryption-service}}` and metrics `{{version:registry:sunbird-rc-metrics}}`. Keycloak, nginx and the other auxiliary images stay at `{{version:registry:sunbird-rc-keycloak}}`. Check the [Sunbird-RC package registry](https://github.com/orgs/Sunbird-RC/packages?repo_name=sunbird-rc-core) before pinning a tag.
:::

