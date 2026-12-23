---
title: "Signing keys"
description: "Choose where the Identity service keeps issuer keys: Vault KV, Vault Transit, Azure Key Vault or your own module."
---

# Signing keys

The Identity service signs with issuer keys held by a key provider, chosen with `KEY_PROVIDER`. The default, `vault-kv`, works as v2.1.0 did: you don't need to set anything.

| `KEY_PROVIDER`          | Where keys are kept                                               | Key types                         |
| ----------------------- | ----------------------------------------------------------------- | --------------------------------- |
| `vault-kv` (default)    | Vault KV; the Identity service reads the private key to sign      | Ed25519, P-256, RSA               |
| `vault-transit`         | Vault Transit; keys never leave Vault                             | Ed25519, P-256                    |
| `azure-keyvault`        | Azure Key Vault (Standard, Premium) or Managed HSM; keys never leave Azure | P-256 only               |
| `custom`                | Your own module, for another KMS                                  | What your module offers           |

::: warning
Choose a provider before you create issuer DIDs. After a switch, DIDs created under the old provider can't sign, and this release has no tool to migrate their keys. Credentials they already signed still verify.
:::

Set the variables below on the Identity service. With Docker Compose, add them to the `identity` service's `environment`. The [Helm chart](/use/kubernetes) has no setting for them: add them to `rc.identityEnv` in `templates/_helpers.tpl`.

## Vault KV

Uses the `VAULT_*` settings of the [setup](/credentials/install/docker-compose). Nothing to add.

## Vault Transit

```ini
KEY_PROVIDER=vault-transit
VAULT_TRANSIT_MOUNT=transit   # the default
```

With the root token, enable the engine and let the Identity service's token use it (for a [token limited by policy](/registry/install/docker-compose), as in production):

```bash
vault secrets enable transit
vault policy write sunbird-rc - <<'EOF'
path "transit/keys/rc-*" { capabilities = ["create", "update", "read"] }
path "transit/sign/rc-*" { capabilities = ["update"] }
EOF
```

This replaces the policy's `kv/*` rule, which Transit doesn't need. `VAULT_BASE_URL` and `VAULT_TOKEN` are still required.

## Azure Key Vault or Managed HSM

```ini
KEY_PROVIDER=azure-keyvault
KEY_PROVIDER_URL=https://<name>.vault.azure.net   # Managed HSM: https://<name>.managedhsm.azure.net
KEY_PROTECTION=hsm                                # hsm (Premium, Managed HSM) or software (Standard)
KEY_PROVIDER_AUTH_METHOD=client-secret            # or managed-identity
AZURE_TENANT_ID=<tenant-id>                       # client-secret only
AZURE_CLIENT_ID=<app-id>                          # client-secret; managed-identity only if user-assigned
AZURE_CLIENT_SECRET=<secret>                      # client-secret only; keep it in a secret store
REQUIRED_KEY_ALGORITHMS=P-256                     # Azure has no Ed25519
SIGNING_ALGORITHM=JsonWebSignature2020            # new DIDs get P-256 keys
```

| Login method       | Use on                          | Steps                                                                                                   |
| ------------------ | ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `client-secret`    | Outside Azure, and AKS          | `az ad sp create-for-rbac --name rc-identity-service`; use `appId`, `tenant` and `password` as client ID, tenant ID and secret |
| `managed-identity` | Azure VM, App Service, Functions | Enable an identity on the host                                                                         |

Give that login identity read, create and sign on keys:

| Vault setup                 | Grant                                                                                                                                  |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Key Vault, Azure RBAC       | A custom role with data actions `Microsoft.KeyVault/vaults/keys/read`, `keys/create/action` and `keys/sign/action` (the built-in `Key Vault Crypto Officer` also allows delete and purge) |
| Key Vault, access policies  | Key permissions Get, Create and Sign                                                                                                   |
| Managed HSM                 | Built-in `Managed HSM Crypto User`, scope `/keys`                                                                                      |

## Custom provider

```ini
KEY_PROVIDER=custom
KEY_PROVIDER_MODULE=/absolute/path/provider.js   # inside the container; mount the file
```

The module exports `createProvider(env)`, which returns the [`KeyProvider` interface](https://github.com/Sunbird-RC/sunbird-rc-core/blob/{{version:credentials}}/services/identity-service/src/keys/key-provider.ts). Test it with the [contract test](https://github.com/Sunbird-RC/sunbird-rc-core/blob/{{version:credentials}}/services/identity-service/src/keys/testing/key-provider.contract.ts). It must offer every type in `REQUIRED_KEY_ALGORITHMS`.

## Other settings

| Variable                  | Default                 | Effect |
| ------------------------- | ----------------------- | ------ |
| `REQUIRED_KEY_ALGORITHMS` | `Ed25519,P-256`         | Key types the provider must support, or the service doesn't start |
| `SIGNING_ALGORITHM`       | `Ed25519Signature2020`  | Key type of new DIDs when the request has no `keyPairType`: `Ed25519Signature2020`, `Ed25519Signature2018`, `JsonWebSignature2020` (P-256), `RsaSignature2018` or `eddsa-rdfc-2022` |
| `ENFORCE_KEY_AUTHORITY`   | `false`                 | `true`: a key created by a caller whose token carries an authority signs only for callers with the same authority |
| `AUTHORITY_CLAIM`         | `authority`             | The token claim read as the caller's authority |

### Proof types

A JSON-LD credential's proof follows the issuer's key:

| Key (verification method type)                         | Proof                                   |
| ------------------------------------------------------ | --------------------------------------- |
| `Ed25519VerificationKey2020`, `Ed25519VerificationKey2018`, `RsaVerificationKey2018` | The matching signature suite, as in v2.1.0 |
| `JsonWebKey2020` (P-256)                               | `DataIntegrityProof`, `ecdsa-rdfc-2019` |
| `Multikey` (`SIGNING_ALGORITHM=eddsa-rdfc-2022`)       | `DataIntegrityProof`, `eddsa-rdfc-2022` |

Before you use `JsonWebKey2020` or `Multikey`, check that your verifiers support Data Integrity proofs.

### Key authority

Authority comes from the verified token, so it needs `ENABLE_AUTH=true` and `JWKS_URI` on the Identity service. Keys created without one, including every key from v2.1.0, sign for any caller. The Credential Issuance service sends no token to the Identity service, so this applies only to clients that call the Identity service themselves.

## Check it works

1. Start the Identity service. Its log shows `Signing keys held by KEY_PROVIDER '<provider>'`.
2. `POST /did/generate` returns a DID document with a `#key-0` verification method.
3. Issue a credential and verify it.

| Error                                                        | Fix |
| ------------------------------------------------------------ | --- |
| `... is required` at startup                                 | Set the named variable |
| `does not support: Ed25519` at startup                       | Azure: `REQUIRED_KEY_ALGORITHMS=P-256` |
| `Default key type ... is not supported` at startup           | Azure: `SIGNING_ALGORITHM=JsonWebSignature2020` |
| `Key creation failed`; the log shows status `403`            | Vault: check the token and its policy. Azure: grant access |
| `Key creation failed`; the log shows status `404`            | Vault: enable the `kv` engine, or `transit` for `vault-transit` |
| `No signing key registered`, `must be migrated` or `is held by provider` | The DID was created under another provider. Switch back to sign with it |

## Signing audit log

Every signing attempt adds a row to the `SigningAuditLog` table in the Identity service's database: key, DID, caller, purpose, SHA-256 of the signed bytes and outcome. The data itself isn't stored. If the row can't be written, the signature isn't returned. The table only grows, so prune it to your retention policy:

```sql
DELETE FROM "SigningAuditLog" WHERE "createdAt" < now() - interval '1 year';
```

## Upgrade from v2.1.0 and roll back

With the default provider there's nothing to change: the Vault engine and settings stay the same, and existing DIDs keep signing. The Identity service adds its two new tables when it starts. Back up Postgres and Vault first.

v2.1.0 still runs on the upgraded database and signs with keys created before the upgrade. It can't sign with keys created after it (new DIDs, and an existing DID's first JWT key), though it verifies their Ed25519 2018/2020 and RSA signatures and their JWTs. To return fully to the earlier state, restore both backups.
