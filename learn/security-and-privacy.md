---
title: "Security and privacy"
description: "How Sunbird RC protects registry data and signing keys, what it leaves to you, and the limits to know about in the current releases."
---

# Security and privacy

How Sunbird RC protects registry data and signing keys, and what stays your responsibility. This page describes
**Registry {{version:registry}}** and **Credentials {{version:credentials}}**.

## At a glance

| Area | Registry | Credentials |
| --- | --- | --- |
| Authentication | OpenID Connect tokens from [Keycloak](/help/terminology#keycloak) (or another provider) | None in the docs' setups (Credential Issuance has none; the setups turn it off on Identity and Credential Schema): keep the services on a private network |
| Authorization | Roles and record ownership, set per schema | None: whoever can reach a service can call it |
| Data protection | Private and internal fields; optional encryption of private fields | Credentials are signed; private keys stay in [Vault](/help/terminology#vault) or your [key provider](/credentials/configure/signing-keys) |
| [Consent](/help/terminology#consent) | Field-level consent carried in the token | The [holder](/help/terminology#holder) chooses what to disclose from their [wallet](/help/terminology#wallet) ([OpenID4VP](/help/terminology#openid4vp)) |
| Audit | Audit records, on by default (`audit_enabled`), for entity types with an `<Entity>_Audit` schema | A signing audit log in the Identity service |
| [Revocation](/help/terminology#revocation) | The Registry keeps a list of revoked credentials | Recorded in the database; public status lists are opt-in; see [Revocation](#revocation) |

## Registry

**Authentication.** OpenID Connect bearer tokens, checked against the configured [issuer](/help/terminology#issuer) (`OAUTH2_RESOURCES_0_URI`).
Keycloak is the supported provider, ships in both setups, and can broker sign-in from other identity providers. See
[Identity providers and SSO](/registry/identity/identity-providers).

**Authorization.** Each schema names who may manage records (`roles`) and invite (`inviteRoles`), by Keycloak realm
role or `anonymous`. Owners (`osOwner`) can read and change their own record. All of this needs
`authentication_enabled=true`, as both setups have it; with it off, anyone who can reach the Registry can read and
change any record. See [Schema configuration](/registry/schemas/schema-configuration#osconfig-extensions).

**Field visibility.** Private fields (`privateFields`) are visible to the owner and to third parties with consent.
Internal fields (`internalFields`) are meant never to be returned, but in v2.1.0 the Registry treats them like private
fields: a direct read of the record returns them to its owner. Search leaves both out, and events (for example to the
Metrics service) drop, mask or hash them (`privateFieldConfig`, `internalFieldConfig`). Don't rely on `internalFields`
to hide data from owners.

**Encryption of private fields.** Off by default. With `encryption_enabled=true`, private fields go through the
encryption service (AES-GCM or RSA-OAEP) on write and read. That service isn't in the docs' setups: run it from the full
`sunbird-rc-core` Compose file. Everything else is stored as written: use your database's and disk's encryption at
rest.

**Consent.** Carried in the owner's token (the `consent` claim); the consent endpoint returns only those fields.
It's revoked by hand: no time- or count-limited consent. See [Consent API](/registry/architecture/technical-specification#consent-api).

**Audit.** With `audit_enabled`, every add, update, delete, read and search gets an audit record, for entity types
with an `<Entity>_Audit` schema, in the database or in files; `audit_vc_enabled` signs them. See
[Configuration files](/registry/configure/configuration-files).

## Credentials

**No authentication of their own.** In the docs' setups, Identity, [Credential Schema](/help/terminology#credential-schema)
and Credential Issuance accept every request (Credential Issuance has no authentication; the others have it turned off),
so anyone who can reach them can issue, revoke and sign. The same goes for the Registry's Claims service. Keep them on a
private network: in production their ports listen only on `BIND_ADDRESS`, and only the OID4VC service's wallet-facing
routes are public. See [Credentials with Docker Compose](/credentials/install/docker-compose#production).

**Signing keys.** The Identity service creates each issuer's key (Ed25519, RSA or P-256) through its
[key provider](/credentials/configure/signing-keys), by default HashiCorp Vault (KV v2); no API returns it. With Vault Transit or Azure Key Vault the key never leaves the key store. [Verifiers](/help/terminology#verifier) use the public key in the issuer's
[DID](/help/terminology#did) document. The setups reach Vault over plain HTTP (`VAULT_BASE_URL` can be HTTPS): keep it on
the private network. In production, give the Identity service a token limited to the key store, not the root token, and
plan for unsealing after restarts, by hand or with auto-unseal (see [Kubernetes (Helm)](/use/kubernetes#vault-credentials)). Every signing attempt is recorded in a [signing audit log](/credentials/configure/signing-keys#signing-audit-log).

**Holder binding.** Through OpenID4VP, the holder proves control with their wallet key and discloses only what the
query asks for. See [Wallet integration](/credentials/wallets/wallet-integration).

## Revocation

* **Credentials:** revoking or suspending is recorded in the database, and verifying by id
  (`GET /credentials/{id}/verify`) reports it. A verifier checking a credential it was handed, OpenID4VP included, sees
  it only with [status lists](/help/terminology#status-list) {{status:credentials-status-list}} on when the credential
  was issued. See [Revocation](/credentials/architecture/technical-specification#revocation).
* **Registry:** revoking, updating or deleting a record revokes its credential. Its Verify API returns `false` only
  when you verify by id; verifying the whole credential still returns `true`, unless status lists are on. See [Entity APIs](/registry/api-reference/registry#revoke-a-credential).

## What you are responsible for

Sunbird RC is software you run. You are responsible for:

* **Hosting and the network:** the servers, keeping internal services private, and HTTPS (with renewed certificates)
  on everything public; the setup pages' production sections show how.
* **Data protection compliance:** what personal data you hold, on what legal basis, for how long, under the law that
  applies to you.
* **Key custody:** Vault (or your key store), its unseal or recovery keys (kept apart from its data), and its backups:
  losing it loses the issuers' keys. See [Backup and restore](/registry/configure/backup-and-restore).
* **Secrets and accounts:** every default password and secret changed, and the Keycloak admin console restricted.
* **Operations:** backups, upgrades, monitoring and incident response. See [Troubleshooting](/use/troubleshooting).

One instance serves one organisation's administrators: no multi-tenancy yet (see the
[Authority Service](/learn/core-capabilities#authority-service), in development).

Report security vulnerabilities privately, through **Security → Report a vulnerability** on the
[sunbird-rc-core repository](https://github.com/Sunbird-RC/sunbird-rc-core/security), never in a public issue.
