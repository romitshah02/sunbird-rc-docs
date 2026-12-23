---
title: "Upgrading"
description: "What changed, what stays compatible, and how to upgrade an existing Sunbird RC deployment."
---

# Upgrading

What changed, what stays compatible, and how to upgrade an existing Sunbird RC deployment.

## Before you upgrade

One change in the current release affects an upgrade ([What's new](/use/releases) has the rest):
**v2.2.0** changes how Credentials wallets and verifiers behave, and what you need before turning status lists on:
see [Upgrading from v2.1.0](/credentials/releases/v2.2.0#upgrading-from-v2-1-0).

## What changed from v1 to v2

How the Registry signs credentials: from v2, either the legacy signer (Signature V1) or the Credentials services (Signature V2), chosen with `signature_provider`.

|                      | Signature V1 (legacy; registry default)                                         | Signature V2                                                                                                                    |
| -------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **Signing keys**     | Created manually and placed in a config file before deploying                   | Created by the identity service when an issuer is created; the private key is held in HashiCorp Vault                           |
| **Adding a key**     | Add it to the file manually and redeploy                                        | Keys are created as needed                                                                                                      |
| **Signature suites** | `RsaSignature2018` | `Ed25519Signature2020`, `Ed25519Signature2018` and `RsaSignature2018` for JSON-LD proofs; from v2.1.0, ES256 with EC P-256 keys (`JsonWebKey2020`) for `jwt_vc_json`, SD-JWT and `mso_mdoc`; from v2.2.0, Data Integrity `eddsa-rdfc-2022` and `ecdsa-rdfc-2019` |
| **Services needed**  | certificate-signer, certificate-api                                             | identity, credential-schema, credentials, Vault                                                                                 |
| **Setting**          | `signature_provider=dev.sunbirdrc.registry.service.impl.SignatureV1ServiceImpl` | `signature_provider=dev.sunbirdrc.registry.service.impl.SignatureV2ServiceImpl`, plus the `did_*` and `signature_v2_*` settings |

For more on each option, see [Signature V1 or V2](/registry/develop/source-code#signature-v1-or-v2).

## Compatibility

| Area                           | What changes                                                                                                                                            | Status          |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| **Registry APIs**              | From v2, the list-entity and search APIs are paginated and return a different response structure from v1. Update any client that reads these responses. | Documented      |
| **Registry schemas**           | Schema versioning isn't supported. Adding or removing fields has to be managed outside Sunbird RC.                                                      | Documented      |
| **Keys and DIDs**              | After switching from Signature V1 to V2, new credentials are signed with keys held in Vault and use V2 DIDs.                                            | Documented      |
| **Credentials already issued** | After switching to V2, the Registry's Verify API no longer verifies V1 credentials: the Registry loads only the configured provider, and the Credentials services can't resolve V1 key ids (such as `did:india`), which live only in the certificate signer's config. To keep verifying them, keep a certificate signer with those keys running and verify against it directly. From the code; not tested. | Documented      |
| **Data**                       | v2.0.3 to v2.1.0: no registry data migration. The credential-schema and credentials services add database columns through additive migrations, which run automatically when their containers start. Existing credentials keep working and are treated as `ldp_vc`. | Documented      |
| **Credential schemas**         | v2.0.3 to v2.1.0: existing credential schemas need no changes. A schema only needs the new, optional OID4VCI settings if you want to issue it to wallets. | Documented      |
| **Deployment configuration**   | v2.0.3 to v2.1.0: `docker-compose.yml` adds the optional `oid4vc-service` (with its `OID4VC_*` and `OID4VP_*` settings), a `STATUS_LIST_ENABLED` setting for the credentials service (default `false`) and a mount for `nginx/nginx.conf`. `nginx/nginx.conf` adds routes for the OID4VC service. The Registry adds `oid4vc_enabled` (default `false`) and `oid4vc_offer_url`, which are not set in `docker-compose.yml`. | Documented      |
| **Data**                       | v2.1.0 to v2.2.0: no registry data migration. The Credentials services apply their database changes when they start. Signing keys stay where they are. Credentials issued by v2.1.0 have no status list entry: they can be revoked, not suspended. | From the code; not tested |
| **Credential schemas**         | v2.1.0 to v2.2.0: no changes needed. `vc+sd-jwt` is still accepted as a format name. | From the code; not tested |
| **Wallets and verifiers**      | v2.1.0 to v2.2.0: SD-JWT VCs are issued as `dc+sd-jwt`, key proofs need `typ: openid4vci-proof+jwt` (except in draft-13 mode), and verification is stricter. See [Upgrading from v2.1.0](/credentials/releases/v2.2.0#upgrading-from-v2-1-0). | From the code; not tested |
| **Deployment configuration**   | v2.1.0 to v2.2.0: the Compose files and Helm chart move to the new images, pass `CREDENTIAL_SERVICE_PUBLIC_URL` and `STATUS_LIST_CREDENTIAL_VERSION`, and route `GET /credentials/status-list/`. They pass none of the [key provider](/credentials/configure/signing-keys) or [self-service issuance](/credentials/wallets/wallet-integration#self-service-issuance) settings. To go back to v2.1.0, read the release notes first. | From the code; not tested |

## Upgrade steps (Docker Compose)

::::: steps
:::: step
### Read the release notes

Check the release notes for every version between yours and the one you're moving to. See [Previous versions](#previous-versions) below.
::::

:::: step
### Back up your data

Back up your databases before upgrading. See [Backup and Restore](/registry/configure/backup-and-restore).
::::

:::: step
### Get the new release's compose file

The [Docker Compose setup](/registry/install/docker-compose)'s `docker-compose.yml` pins every image to the versions for Registry {{version:registry}} and Credentials {{version:credentials}}. In the folder you cloned, pull the new files and see what changed:

```bash
git pull
git diff 'HEAD@{1}' -- docker-compose.yml .env.example
```

Git keeps your `.env` and certificates. If you changed `docker-compose.yml` yourself, commit your change before pulling (or, better, keep it in a `docker-compose.override.yml`, which Compose reads on top). Add any new settings from [`.env.example`]({{repo-url}}/deploy/compose/registry/.env.example) to your `.env`. If you run the full `sunbird-rc-core` file instead, see [what this setup leaves out](/registry/install/docker-compose#not-included).

Then pull the new images and restart:

```bash
docker compose pull
docker compose up -d --wait
```
::::

:::: step
### Optional: enable the OID4VC service

```bash
docker compose --profile credentials --profile oid4vc up -d --wait
```

See [Wallet integration](/credentials/wallets/wallet-integration) for the settings it needs. The Registry's own wallet-offer hook (`OID4VC_ENABLED=true`) doesn't give holders a usable offer in {{version:registry}}: see [Wallets](/registry/install/docker-compose#wallets-openid4vci-and-openid4vp).
::::

:::: step
### Optional: switch from Signature V1 to V2

Set `DID_ENABLED=true` and `SIGNATURE_ENABLED=true` in `.env`, then start the Credentials services:

```bash
docker compose --profile credentials up -d --wait
```

This brings up Vault and the Credentials services, and restarts the Registry with signing and DIDs on. See [Signed credentials](/registry/install/docker-compose#signed-credentials-signature-v2).

::: warning
After switching, the Registry no longer verifies credentials issued under V1 (see [Compatibility](#compatibility)).
:::
::::
:::::


## Previous versions

**Registry**

* [v2.2.0](/registry/releases/v2.2.0)
* [v2.1.0](/registry/releases/v2.1.0)
* [v2.0.3](/registry/releases/v2.0.3)
* [v1.0.0](/registry/releases/v1.0.0)

**Credentials**

* [v2.2.0](/credentials/releases/v2.2.0)
* [v2.1.0](/credentials/releases/v2.1.0)
* [v2.0.3](/credentials/releases/v2.0.3)
* [v2.0.0](/credentials/releases/v2.0.0)

Notes for older releases not listed here are on [GitHub](https://github.com/Sunbird-RC/sunbird-rc-core/releases).
