---
title: "Technical specification"
description: "Data models, schemas, issuance, verification, revocation, DIDs and wallet protocols for Sunbird RC Credentials."
---

# Technical specification

Data models, schemas, issuance, verification, [revocation](/help/terminology#revocation), [DIDs](/help/terminology#did) and [wallet](/help/terminology#wallet) protocols for Sunbird RC Credentials.

Terms are in the [Glossary](/help/terminology). Feedback is welcome in the [Technical Specification Feedback](https://github.com/Sunbird-RC/community/discussions/categories/sunbird-rc-technical-specification-feedback) category of GitHub Discussions.

Sunbird RC Credentials builds, signs, stores and verifies [verifiable credentials](/help/terminology#verifiable-credential) from any trusted source (a Sunbird RC Registry or your own system), and offers them to wallets over [OpenID4VCI](/help/terminology#openid4vci) and [OpenID4VP](/help/terminology#openid4vp). Every credential is signed by its [issuer](/help/terminology#issuer), so any change breaks the signature. Who can verify one depends on the issuer's DID: anyone with `did:web`; only through your deployment with the default `did:rcw`. Verifiers outside your deployment see revocation only with status lists turned on (see [Revocation](#revocation)).

## Data model versions

Sunbird RC issues and verifies credentials against both the **W3C VC Data Model 1.1** and **2.0** contexts:

| Version | Validity fields |
| --- | --- |
| **1.1** | `issuanceDate` / `expirationDate` |
| **2.0** | `validFrom` / `validUntil` |

Both field sets are optional on the internal credential type, so either context validates.

Both contexts are bundled in the Credential Issuance and Identity services, so signing and verifying fetch no context document at runtime.

A `credentialSubject` needs no `id`. For `ldp_vc` it can also be an array of subjects, each validated against the schema; the other formats take one object. With status lists on, `ldp_vc` credentials must be 2.0 (see [Revocation](#revocation)).

## Credential Schema

Schemas are stored as JSON documents combining metadata (the W3C Credentials Community Group's VC JSON Schema envelope, an earlier draft of [W3C VC JSON Schema](https://www.w3.org/TR/vc-json-schema/)) with an embedded JSON Schema (2019-09) for the credential subject. A create request (`POST /credential-schema`):

```json
{
  "schema": {
    "type": "https://w3c-ccg.github.io/vc-json-schemas/",
    "version": "1.0.0",
    "name": "Proof of Marks",
    "author": "did:rcw:<issuer-uuid>",
    "authored": "2026-01-01T00:00:00Z",
    "schema": {
      "$id": "Proof-of-Marks-1.0",
      "$schema": "https://json-schema.org/draft/2019-09/schema",
      "description": "The holder scored these marks",
      "type": "object",
      "properties": {
        "id": { "type": "string" },
        "studentName": { "type": "string" },
        "marks": { "type": "number" }
      },
      "required": ["studentName", "marks"],
      "additionalProperties": false
    }
  },
  "tags": ["marks"],
  "status": "PUBLISHED"
}
```

The inner schema needs all of `$id`, `$schema`, `description`, `type`, `properties`, `required` and `additionalProperties`. With `"additionalProperties": false`, list `id` among the properties if credentials have a subject id. The service gives the schema a `did:schema:<uuid>` id; the version defaults to `0.0.0`. The id has no DID document, so it doesn't resolve, unless the Credential Schema service has `RESOLVABLE_SCHEMA_IDS=true` (then the Identity service stores a document without keys). A schema's status (draft, published, deprecated, revoked) is not checked when issuing directly.

### Wallet-interoperability config (`oid4vciConfig`)

A schema can opt into OpenID4VCI issuance by setting an `oid4vciConfig` block:

```json
{
  "oid4vciConfig": {
    "oid4vciEnabled": true,
    "oid4vciFormats": ["ldp_vc", "jwt_vc_json", "vc+sd-jwt", "mso_mdoc"],
    "display": [{ "name": "Proof of Marks", "locale": "en" }],
    "vct": "ProofOfMarks",
    "mdoc": { "docType": "org.example.marks.1", "namespace": "org.example.marks.1" },
    "renderMethod": { "type": "SvgRenderingTemplate", "name": "default", "svg": "..." }
  }
}
```

::: info
Only PUBLISHED schemas with `oid4vciEnabled: true` are surfaced by the [OID4VC service](/help/terminology#oid4vc-service)'s credential-offer flow. `mso_mdoc` is experimental, and `renderMethod` applies only to `ldp_vc` and `jwt_vc_json`.

Updating a schema (`PUT /credential-schema/{id}/{ver}`) creates a new version without its `oid4vciConfig` in {{version:credentials}}, so the new version is no longer offered. Create a new schema with the config instead.
:::

## Credential Issuance API

```http
POST /credentials/issue
{
  "credential": {
    "@context": ["https://www.w3.org/2018/credentials/v1", { "@vocab": "https://example.org/terms#" }],
    "type": ["VerifiableCredential", "ProofOfMarks"],
    "issuer": "did:rcw:<issuer-uuid>",
    "issuanceDate": "2026-01-01T00:00:00Z",
    "credentialSubject": { "id": "did:example:student-1", "studentName": "Asha Rao", "marks": 87 }
  },
  "credentialSchemaId": "did:schema:<uuid>",
  "credentialSchemaVersion": "1.0.0",
  "tags": ["marks-2024"],
  "format": "ldp_vc"
}
```

The service:

1. Validates the subject against the schema
2. Gives the credential a `did:rcw:<uuid>` id (or `did:web` with `method: "web"`). A `did:web` id gets a DID document without keys in the Identity service; other ids get none, so they don't resolve, unless `RESOLVABLE_CREDENTIAL_IDS=true`
3. With `STATUS_LIST_ENABLED=true`, reserves random positions in the issuer's status lists (see [Revocation](#revocation)); if it can't, issuing fails
4. Has the Identity service sign the credential in the requested format: `ldp_vc` with the proof that matches the issuer's key (Ed25519Signature2020/2018, RsaSignature2018, or a Data Integrity proof, `eddsa-rdfc-2022` or `ecdsa-rdfc-2019`); `jwt_vc_json` and `vc+sd-jwt` with ES256; `mso_mdoc` (experimental) with ES256 COSE

## Credential Verification API

```http
POST /credentials/verify
{
  "verifiableCredential": { "...signed VC..." },
  "options": { "challenge": "...", "domain": "..." }
}
```

```http
GET /credentials/{id}/verify
```

Response (verifying by id):

```json
{
  "verified": true,
  "status": "ISSUED",
  "checks": [{ "revoked": "OK", "statusPolicy": "OK", "expired": "OK", "validFrom": "OK", "proof": "OK" }],
  "statusCheck": {
    "result": "OK",
    "accepted": true,
    "details": [{ "purpose": "revocation", "result": "OK", "reason": "DB_STATE" }]
  },
  "validity": { "notBefore": "2026-01-01T00:00:00.000Z", "notAfter": null }
}
```

| Field | Meaning |
| --- | --- |
| `verified` | The verdict: the signature is valid, the dates are current and the status is accepted |
| `status` | The stored state, `ISSUED`, `SUSPENDED` or `REVOKED` (verify by id only) |
| `checks` | `OK` or `NOK` for `proof`, `expired`, `validFrom` and `statusPolicy` (is the status accepted); `revoked` and `suspended` when known; `replay` when `options.challenge` or `options.domain` is passed (`ldp_vc`, `vc+sd-jwt`) |
| `statusCheck.result` | `OK`, `FAILED` (revoked or suspended) or `NOT_CHECKED`, with a `reason` for each purpose in `details` |
| `warnings` | What wasn't checked, such as `status not checked: NO_STATUS_ENTRY` |
| `errors` | `{ "message", "code" }` objects. `code`, when the cause is known, is `MALFORMED_CREDENTIAL`, `SIGNATURE_INVALID`, `ISSUER_KEY_UNRESOLVED` or `UNSUPPORTED_PROOF` |

A `NOT_CHECKED` status is accepted when the credential promises none (no status entry, or `mso_mdoc`). When it has an entry that can't be checked (list not found, bad signature, hosted on another server), it is rejected, unless `ALLOW_UNCHECKED_STATUS=true`. Dates allow a clock difference of `VERIFY_CLOCK_SKEW_SECONDS` (300) for a start in the future, none for an end in the past.

`POST /credentials/verify` doesn't look up the stored state: it knows a revocation only from the credential's status list entry. It also accepts a verifiable presentation, and then returns only `checks.proof` (and `replay`); verify the credentials inside it separately.

## Revocation

```http
POST /credentials/{id}/revoke
POST /credentials/{id}/suspend
POST /credentials/{id}/reinstate

{ "reasonCode": "ISSUED_IN_ERROR", "note": "optional" }
```

| Action | From | To |
| --- | --- | --- |
| Revoke | any state | `REVOKED`, permanent |
| Suspend | `ISSUED` | `SUSPENDED` |
| Reinstate | `SUSPENDED` | `ISSUED` |

`GET /credentials/status-reasons` lists the reason codes for each action. They are rows in the `StatusReasons` table: insert a row to add one, set `active` to false to retire one. `GET /credentials/{id}/status-history` returns every change with its reason, note and time, but not who made it. `DELETE /credentials/{id}` still revokes, with the reason `UNSPECIFIED`.

These changes are recorded in the database, and verifying by id reports them at once. Suspension needs status lists: a credential issued without a suspension entry can't be suspended (409).

### Status lists

Status lists let a verifier who holds only the credential check it. They are off by default; turn them on with `STATUS_LIST_ENABLED=true` on the Credential Issuance service. Then:

* Each new credential gets a W3C [Bitstring Status List](https://www.w3.org/TR/vc-bitstring-status-list/) entry for revocation and, unless `STATUS_SUSPENSION_ENABLED=false`, a second for suspension. Positions are random. Each issuer has its own lists, signed with its key; a list holds 131,072 positions and a new one starts when half are used.
* `ldp_vc` credentials must use the VC 2.0 context: a 1.1 request is refused (400), or converted to 2.0 if `STATUS_LIST_CREDENTIAL_VERSION=2.0`. The OID4VC service still sends 1.1 for `ldp_vc`, so it needs that setting. `jwt_vc_json` keeps the version you send.
* `vc+sd-jwt` credentials also carry an IETF Token Status List reference (`status.status_list`). `mso_mdoc` has no status.
* Set `CREDENTIAL_SERVICE_PUBLIC_URL` to the HTTPS address verifiers reach. It is signed into each credential; if you change it, keep the old address working. Without it, a W3C entry holds only the list id, which this deployment alone can resolve.
* Outside verifiers also need the issuer to use `did:web`, to check the list's signature.

The lists are public, and are the only part of this service to expose:

```http
GET /credentials/status-list/{id}
GET /credentials/status-list/{id}/token
```

Verifiers may cache them for `STATUS_LIST_TTL` seconds (300). A background job retries updates that failed and compares the lists with the database; alert on log lines that start `STATUS_SYNC_ALERT` or `STATUS_RECONCILE_ALERT`. This service checks only its own lists: a credential with a list hosted elsewhere reports `NOT_CHECKED`.

Settings (all optional):

| Variable | Default | Effect |
| --- | --- | --- |
| `STATUS_LIST_ENABLED` | `false` | Add status entries when issuing, and check them when verifying |
| `STATUS_SUSPENSION_ENABLED` | `true` | Add the suspension entry |
| `STATUS_LIST_CREDENTIAL_VERSION` | unset | `2.0` converts VC 1.1 `ldp_vc` requests to 2.0 |
| `CREDENTIAL_SERVICE_PUBLIC_URL` | unset | Public address of this service, used in status entries. SD-JWT token addresses fall back to `CREDENTIAL_SERVICE_BASE_URL` |
| `STATUS_LIST_BASE_URL` | `<public URL>/credentials/status-list` | Where the W3C lists are published |
| `STATUS_LIST_TTL` | `300` | Seconds a list may be cached |
| `STATUS_LIST_LENGTH` | `131072` | Positions in a new list |
| `STATUS_LIST_MIN_LENGTH` | `131072` | Shortest list accepted when verifying |
| `STATUS_LIST_FILL_LIMIT` | `0.5` | Share of a list used before a new one starts |
| `STATUS_TRUSTED_ISSUERS` | unset | DIDs, comma-separated, whose lists are accepted for other issuers' credentials |
| `STATUS_SYNC_INTERVAL_MS` | `60000` | How often pending changes are applied to lists; `0` turns it off |
| `STATUS_SYNC_ALERT_AFTER_MS` | `900000` | A change pending longer logs `STATUS_SYNC_ALERT` |
| `STATUS_RECONCILE_INTERVAL_MS` | `21600000` | How often lists are compared with the database; `0` turns it off |
| `ALLOW_UNCHECKED_STATUS` | `false` | Accept credentials whose status entry can't be checked |
| `VERIFY_CLOCK_SKEW_SECONDS` | `300` | Allowed clock difference for start dates and list dates |

A separate endpoint lists an issuer's revoked credentials from the database (the Registry uses it):

```http
GET /credentials/revocation-list?issuerId={issuerId}
```

Upgrading from v2.1.0: the Credential Issuance service applies its database migrations when it starts. Credentials issued by v2.1.0 have no status entry, so they can be revoked but not suspended, and their revocation is seen only by verifying by id.

## DID and key generation

```http
POST /did/generate
{
  "content": [
    { "method": "web", "keyPairType": "Ed25519VerificationKey2020" }
  ]
}
```

By default, DIDs are minted as `did:rcw:<uuid>`. Passing `method: "web"` produces `did:web:<host>:<uuid>` instead (host derived from `WEB_DID_BASE_URL`, which should be an `https://` URL).

Any other `method` value is accepted but only names the DID: `method: "key"` gives `did:key:<uuid>`, which is not a real `did:key` (whose identifier encodes the public key), and other parties can't resolve it. Use `rcw` for DIDs that only this deployment resolves, and `web` for DIDs others must resolve.

**Supported key types:** Ed25519VerificationKey2020/2018, Multikey (Ed25519), RsaVerificationKey2018 and JsonWebKey2020 (EC P-256). A Multikey or JsonWebKey2020 DID signs `ldp_vc` with a Data Integrity proof (`eddsa-rdfc-2022` or `ecdsa-rdfc-2019`). For `jwt_vc_json` and `vc+sd-jwt`, the Identity service adds a P-256 key (`#jwt-key-1`) to the issuer DID the first time it signs. A DID that already has a P-256 key (a JsonWebKey2020 DID) signs with that key, `#key-0`, instead, and it isn't listed in the OID4VC service's key set.

::: tip
Keys are generated on request and held by the Identity service's key provider ([Vault](/help/terminology#vault) by default), never returned in plaintext.
:::

Resolution:

```http
GET /did/resolve/{id}
GET /{id}/did.json
```

The Identity service resolves DIDs from its own database, and `did:web` DIDs hosted elsewhere over HTTPS. Resolving another host's `did:web` only works when `WEB_DID_BASE_URL` is set. It doesn't use a universal resolver, so other DID methods from outside the deployment don't resolve.

## Wallet interoperability (OpenID4VCI / OpenID4VP)

Beyond the direct issue/verify APIs above, the OID4VC service exposes the same issuance and verification capability over open wallet protocols. It ships with every release from v2.1.0 (`ghcr.io/sunbird-rc/sunbird-rc-oid4vc-service`), alongside Identity, Credential Schema and Credential Issuance, and is started separately (the `oid4vc` Docker Compose profile).

:::: tabs
== Issuance (OpenID4VCI)

1. `POST /oid4vc/offer`
2. `GET /oid4vc/offer/:id`
3. `POST /oid4vc/token`
4. `POST /oid4vc/nonce`
5. `POST /oid4vc/credential`

`/oid4vc/deferred` and `/oid4vc/notification` exist but are placeholders in {{version:credentials}}: credentials are always issued immediately, and notifications are only logged.

Discovery via `/.well-known/openid-credential-issuer`.

== Verification (OpenID4VP)

1. `POST /vp/request` (DCQL)
2. `GET /vp/request-object/:id`
3. `POST /vp/response`
4. `GET /vp/status/:id`
::::

Wallets that support this profile (OpenID4VCI pre-authorized code flow, OpenID4VP with DCQL) can fetch and present credentials issued through this service, without a Sunbird-specific SDK. See [Standards and interoperability](/learn/standards-and-interoperability#wallet-protocols) for the draft levels and the wallets tested.
