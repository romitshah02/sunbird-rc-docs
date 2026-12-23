---
title: "Standards and interoperability"
description: "The open standards Sunbird RC implements, how far, and what it doesn't implement: credential formats, proofs, DIDs, revocation, wallet protocols and identity."
---

# Standards and interoperability

The open standards Sunbird RC implements, how far, and what it doesn't. Checked against the source of **Registry {{version:registry}}** and **Credentials {{version:credentials}}**. Status labels: [Core capabilities](/learn/core-capabilities#status-labels), which also has the full [capability matrix](/learn/core-capabilities#capability-matrix).

## At a glance

| Area | Supported | Not supported |
| --- | --- | --- |
| Credential data model | W3C VC Data Model 1.1 and 2.0 | |
| Credential formats | `ldp_vc`, `jwt_vc_json`, `dc+sd-jwt` (`vc+sd-jwt` is still accepted); `mso_mdoc` (experimental) | |
| Proofs and signatures | Ed25519Signature2020, Ed25519Signature2018, RsaSignature2018, Data Integrity `eddsa-rdfc-2022` and `ecdsa-rdfc-2019` (JSON-LD); ES256 (JWT, SD-JWT, mdoc) | JsonWebSignature2020, BBS+ |
| Identifiers | `did:web`, `did:rcw` (Sunbird RC's own method); [holders](/help/terminology#holder) may use `did:key`, `did:jwk` or a plain JWK | Universal [DID](/help/terminology#did) resolution; issuing real `did:key` DIDs |
| Key storage | HashiCorp [Vault](/help/terminology#vault) (KV or Transit), Azure Key Vault or Managed HSM, or your own [key provider](/credentials/configure/signing-keys) | |
| [Revocation](/help/terminology#revocation) | Database status, seen by verifying by id; with [status lists](/help/terminology#status-list) on, W3C Bitstring Status List and IETF Token Status List, with suspension | StatusList2021; status for `mso_mdoc` |
| [Wallet](/help/terminology#wallet) issuance | [OpenID4VCI](/help/terminology#openid4vci), pre-authorized code (with optional transaction code) and authorization code flows (opt-in) | Working deferred issuance |
| Wallet presentation | [OpenID4VP](/help/terminology#openid4vp) with [DCQL](/help/terminology#dcql) or DIF Presentation Exchange (opt-in) | |
| Schemas | JSON Schema draft-07 (Registry); W3C CCG VC JSON Schema 2.0 with JSON Schema 2019-09 (Credentials) | |
| Identity and access | OAuth 2.0 and OpenID Connect bearer tokens; [Keycloak](/help/terminology#keycloak) by default, other providers through a plug-in (experimental) | |
| Other | | Blockchain anchoring, DIDComm, a holder wallet (see [What you get and what you build](/learn/what-you-get-and-what-you-build)) |

## Specification compliance

Each specification, its standing, and how far Sunbird RC follows it. Where Sunbird RC uses an earlier draft, verifiers and wallets built only for the current standard won't accept that part.

| Specification | Standing | Sunbird RC |
| --- | --- | --- |
| [W3C VC Data Model v2.0](https://www.w3.org/TR/vc-data-model-2.0/) | W3C Recommendation, May 2025 | Supported: the v2 context, `validFrom` and `validUntil`, and `EnvelopedVerifiableCredential` around the JWT formats |
| [W3C VC Data Model v1.1](https://www.w3.org/TR/vc-data-model-1.1/) | W3C Recommendation, March 2022 | Supported. The Registry's sample templates use it, and `jwt_vc_json` follows its JWT encoding (a `vc` claim) |
| [W3C VC Data Integrity 1.0](https://www.w3.org/TR/vc-data-integrity/), [EdDSA](https://www.w3.org/TR/vc-di-eddsa/) and [ECDSA Cryptosuites v1.0](https://www.w3.org/TR/vc-di-ecdsa/) | W3C Recommendations, May 2025 | `eddsa-rdfc-2022` (Ed25519 Multikey issuers) and `ecdsa-rdfc-2019` (P-256 issuers). Other `ldp_vc` issuers sign with Ed25519Signature2020, Ed25519Signature2018 or RsaSignature2018, earlier Credentials Community Group (CCG) suites |
| [W3C Bitstring Status List v1.0](https://www.w3.org/TR/vc-bitstring-status-list/) | W3C Recommendation, May 2025 | Supported for revocation and suspension when status lists are on; off by default |
| [W3C VC JOSE COSE](https://www.w3.org/TR/vc-jose-cose/) | W3C Recommendation, October 2026 | Not supported. `jwt_vc_json` wraps the credential in a `vc` claim; this standard signs the credential itself |
| [W3C VC JSON Schema](https://www.w3.org/TR/vc-json-schema/) | W3C Candidate Recommendation Draft, February 2025 | Not this specification. Credential schemas use its earlier CCG draft (`type: https://w3c-ccg.github.io/vc-json-schemas/`), not its `JsonSchema` or `JsonSchemaCredential` |
| [W3C DID v1.0](https://www.w3.org/TR/did-core/) | W3C Recommendation, July 2022 | Supported for DID documents. `did:rcw` is not a registered method and resolves only in the deployment that made it |
| [W3C Controlled Identifiers v1.0](https://www.w3.org/TR/cid-1.0/) | W3C Recommendation, May 2025 | Partly: Multikey for Ed25519. Other keys are Ed25519VerificationKey2020 and 2018, RsaVerificationKey2018 and JsonWebKey2020 |
| [OpenID4VCI 1.0](https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html) | OpenID Final Specification | Supported, except working deferred issuance and notifications (see [Issuance](#issuance-openid4vci)) |
| [OpenID4VP 1.0](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) | OpenID Final Specification | Partly: DCQL and `direct_post`; also DIF Presentation Exchange (see [Presentation](#presentation-openid4vp)) |
| [IETF SD-JWT VC](https://datatracker.ietf.org/doc/draft-ietf-oauth-sd-jwt-vc/) | IETF Internet-Draft | Issued as `dc+sd-jwt` (see [Formats and proofs](#formats-and-proofs)) |

## Verifiable credentials

### Data model

**W3C [Verifiable Credentials](/help/terminology#verifiable-credential) Data Model**, either version, chosen by the credential's `@context`:

* **1.1**: `https://www.w3.org/2018/credentials/v1`, with `issuanceDate` and `expirationDate`
* **2.0**: `https://www.w3.org/ns/credentials/v2`, with `validFrom` and `validUntil` (from Credentials v2.1.0)

Both contexts are bundled, so signing and verifying fetch no context document. See [Data model versions](/credentials/architecture/technical-specification#data-model-versions).

### Formats and proofs

Chosen per credential at issuance, on the Credential Issuance API or through OpenID4VCI.

| Format | What it is | Signature | Status |
| --- | --- | --- | --- |
| `ldp_vc` | JSON-LD credential with an embedded proof (the default) | Ed25519Signature2020, Ed25519Signature2018, RsaSignature2018, `eddsa-rdfc-2022` or `ecdsa-rdfc-2019`, by the issuer's key | {{status:credentials-ldp-vc}} |
| `jwt_vc_json` | Credential as a signed JWT (VC-JWT, Data Model 1.1 style `vc` claim) | ES256 | {{status:credentials-jwt-formats}} |
| `dc+sd-jwt` | SD-JWT VC, with [selective disclosure](/help/terminology#selective-disclosure) of chosen top-level claims and holder key binding | ES256, SHA-256 disclosures | {{status:credentials-jwt-formats}} |
| `mso_mdoc` | ISO/IEC 18013-5 mobile document (MSO) | ES256, with a self-signed [issuer](/help/terminology#issuer) certificate: verifiers outside the deployment can't chain it to a trusted authority | {{status:credentials-mdoc}} |

`vc+sd-jwt` is the earlier SD-JWT VC drafts' name for `dc+sd-jwt`. Both names are accepted in requests; with `DRAFT13_COMPAT_MODE=true` the OID4VC service uses `vc+sd-jwt`.

## Identifiers and keys

| | Supported |
| --- | --- |
| **Issuer DIDs** | `did:rcw:<uuid>` (default; resolved only by the deployment that made it) and `did:web` (resolvable by anyone over HTTPS) |
| **Key types** | Ed25519VerificationKey2020, Ed25519VerificationKey2018, Multikey (Ed25519), RsaVerificationKey2018, JsonWebKey2020 (EC P-256). What you can create depends on the [key provider](/credentials/configure/signing-keys) |
| **Key storage** | Private keys are held by the Identity service's [key provider](/credentials/configure/signing-keys) (Vault KV by default); they are never returned |
| **Resolution** | The deployment's own DIDs, and `did:web` DIDs hosted elsewhere (needs `WEB_DID_BASE_URL`) |
| **Holder binding** (OpenID4VCI) | `did:web`, `did:key`, `did:jwk` or a JWK in the proof |

Only `rcw` and `web` produce working DIDs: the Identity service accepts any method name, but `method: "key"` gives `did:key:<uuid>`, not a real `did:key`. With no universal resolver, other methods' DIDs from outside the deployment don't resolve. See [DID and key generation](/credentials/architecture/technical-specification#did-and-key-generation).

## Schemas

* **Registry** schemas are JSON Schema (validated as draft-07), with Sunbird RC's `_osConfig` extensions for privacy, ownership, [attestation](/help/terminology#attestation) and more. See [Schemas](/registry/schemas/creating-your-own-schemas).
* **[Credential schemas](/help/terminology#credential-schema)** wrap a JSON Schema (2019-09) in the W3C Credentials Community Group's VC JSON Schema 2.0 envelope (an earlier draft, not the [W3C VC JSON Schema](https://www.w3.org/TR/vc-json-schema/) specification), with versions and a status (draft, published, deprecated, revoked). The status is not checked when issuing, so a draft or revoked schema can still be used. See [Credential Schema](/credentials/architecture/technical-specification#credential-schema).

## Revocation and status

| | How it works | Status |
| --- | --- | --- |
| **Database status** | Revoking, suspending or reinstating changes the stored status. Verifying by id (`GET /credentials/{id}/verify`) reports it. | {{status:credentials-issuance}} |
| **Status list** | With `STATUS_LIST_ENABLED=true`, each new credential gets a W3C Bitstring Status List entry for revocation and suspension, and SD-JWT also an IETF Token Status List reference. `mso_mdoc` has none. See [Status lists](/credentials/architecture/technical-specification#status-lists). | {{status:credentials-status-list}} |

Status lists are off by default, including in the docs' setups. Without them only the issuing deployment can tell a credential was revoked. Outside verifiers also need the issuer to use `did:web`. Credentials issued before status lists were on have no entry: they can be revoked, not suspended. See [Revocation](/credentials/architecture/technical-specification#revocation).

## Wallet protocols

Provided by the optional [OID4VC service](/help/terminology#oid4vc-service). See [Wallet integration](/credentials/wallets/wallet-integration).

### Issuance: OpenID4VCI {{status:credentials-oid4vci}}

* **Flows**: pre-authorized code (an offer by `openid-credential-offer://` link or QR code, a code exchanged for an access token, then a JWT proof of key possession (ES256) with a nonce), and authorization code with PKCE through your OpenID Connect provider ([self-service issuance](/credentials/wallets/wallet-integration#self-service-issuance)).
* **Transaction codes** (`tx_code`): optional, on pre-authorized code offers.
* **Draft level**: OpenID4VCI 1.0; the draft shapes of the proof and response are also accepted and returned. `DRAFT13_COMPAT_MODE=true` switches metadata and offers to draft 13 shapes for wallets that need them.
* **Deferred issuance and notifications** {{status:credentials-oid4vci-deferred}}: the endpoints exist, but credentials are always issued immediately and notifications are only logged.

### Presentation: OpenID4VP {{status:credentials-oid4vp}}

* **Query language**: DCQL, or DIF Presentation Exchange (`presentation_definition`).
* **Request**: by reference (`request_uri`), answered with `direct_post`. Signed (JAR) by default with the verifier's DID as `client_id` (`VERIFIER_DID`, or a `did:web` issuer DID; with neither, creating the request fails). The docs' setups send it unsigned (`OID4VP_SIGN_REQUEST=false`), with a `redirect_uri:` client id. A legacy `client_id_scheme` mode serves older wallets.
* **Formats verified**: `dc+sd-jwt` and `vc+sd-jwt` (with key binding), `jwt_vc_json`, `ldp_vc`, and `mso_mdoc` (not the full ISO/IEC 18013-7 profile).
* **Limits**: revocation and suspension are checked only through a status list, so a revoked credential with no entry passes.

## Identity and access

* **OAuth 2.0 bearer tokens** (JWTs checked against the provider's JWKS) from an **OpenID Connect** provider: Keycloak by default; others through an identity provider interface (the bundled generic IAM and Auth0 providers are experimental). See [Identity providers](/registry/identity/identity-providers).
* The Credential Issuance and Claims services have no authentication of their own: keep them off the public network in production.

## QR codes and rendering

* HTML or PDF, from Handlebars templates attached to the schema.
* The QR code (MOSIP PixelPass) holds a link to the credential's verify endpoint, or the whole credential with `QR_TYPE=W3C_VC`.
* Through OpenID4VCI, a credential can carry a W3C VC Render Method (`SvgRenderingTemplate`) for wallets to display it (experimental).

## Wallets tested

Reported working in the OID4VC service's README (`vc+sd-jwt` is the name SD-JWT VC had before v2.2.0):

| Wallet | Issuance | Presentation |
| --- | --- | --- |
| walt.id | `jwt_vc_json`, `vc+sd-jwt` | `vc+sd-jwt` |
| Paradym | | `jwt_vc_json`, `vc+sd-jwt` |

`DRAFT13_COMPAT_MODE` targets draft-13 wallets such as MOSIP Inji, but no Inji test has been reported. Other wallets may work; test yours against the profile above.
