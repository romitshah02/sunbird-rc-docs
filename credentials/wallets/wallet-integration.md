---
title: "Wallet integration (OpenID4VC)"
description: "How standards-based wallets receive and present Sunbird RC credentials through the OID4VC service: OpenID4VCI issuance and OpenID4VP presentation."
---

# Wallet integration (OpenID4VC) {{status:credentials-oid4vp}}

::: warning
**Pre-authorized issuance fails in `v2.2.0`.** `POST /oid4vc/credential` returns **401** `Invalid access token` for a
token from a pre-authorized offer: the service signs it with its public URL as `iss`, and the Identity service now
accepts only the signing DID there. Offers and tokens are still returned. To issue to wallets this way, stay on
`v2.1.0` for the OID4VC service and the Identity service.
:::

::: info
**Applies to** Sunbird RC v2.1.0 and later · **Service** `oid4vc-service` · **Protocols** [OpenID4VCI](/help/terminology#openid4vci) (pre-authorized code flow; from v2.2.0, authorization code flow), [OpenID4VP](/help/terminology#openid4vp) ([DCQL](/help/terminology#dcql); from v2.2.0, Presentation Exchange); see [Wallet compatibility flags](/credentials/wallets/wallet-integration#wallet-compatibility-flags) for draft levels
:::

From v2.1.0, Sunbird RC speaks [wallet](/help/terminology#wallet) protocols directly: a wallet that supports the profile below (OpenID4VCI pre-authorized code or authorization code flow, OpenID4VP with DCQL or Presentation Exchange) can receive a credential from a Sunbird RC [issuer](/help/terminology#issuer) and present it back to a Sunbird RC [verifier](/help/terminology#verifier) without a Sunbird-specific SDK or proprietary API. The protocols are implemented at mixed draft levels and only some wallets have been tried: see [Standards and interoperability](/learn/standards-and-interoperability#wallet-protocols).

::::: steps
:::: step
### Try it

No demo issuer or verifier app ships with the release. To try both halves of the flow, follow the [OID4VC Service API](/credentials/api-reference/oid4vc-service-api) walkthrough: its script, `try-oid4vc.py` in the Credentials setup, plays the wallet and the verifier.
::::

:::: step
### Issuer flow

A schema must be PUBLISHED and opt in with an `oid4vciConfig` block (`oid4vciEnabled: true`, plus `oid4vciFormats`) before it's visible to wallets. Discovery is a live lookup, so newly-opted-in schemas show up immediately: no cache to bust. Then call `POST /oid4vc/offer` and show the returned `qr_data` to the [holder](/help/terminology#holder) as a QR code.

::: warning
Updating a schema (`PUT /credential-schema/{id}/{ver}`) creates a new version without its `oid4vciConfig`, so it stops being offered. Create a new schema with the config instead.
:::
::::

:::: step
### Verifier flow

Create a presentation request (`POST /vp/request`) with a DCQL query or a Presentation Exchange definition, show the returned `qr_data` as a QR code, and the holder scans it with the same wallet and consents to disclosure. Poll `GET /vp/status/:id` for the result.

The status reports the checks `holderSignature`, `nonce`, `credentialSignatures`, `holderBinding`, `revocation` and `dcql` (`pex` for a Presentation Exchange request), plus `audience` and `expiry` for non-mdoc presentations. Passing means the presenter controls the holder key, each credential is signed by its issuer's key, it's bound to that holder, and the disclosed claims satisfy the query. Any failure shows which stage failed.

::: warning What the checks cover
* [Revocation](/help/terminology#revocation) and suspension are read from the credential's [status list](/help/terminology#status-list) entry, which credentials get only with `STATUS_LIST_ENABLED=true` on the Credential Issuance service (off in the docs' setups). `revocation` is `NOT_CHECKED` for a credential with no entry, and always for `mso_mdoc`; such a presentation can still be `verified`. A credential that is revoked, suspended, or whose declared status can't be checked is rejected (see [Revocation](/credentials/architecture/technical-specification#revocation)).
* With status lists on, `ldp_vc` issuance through this service also needs `STATUS_LIST_CREDENTIAL_VERSION=2.0` on the Credential Issuance service: the service sends VC 1.1, which is otherwise refused.
* An `ldp_vc` presentation is either a JWT VP, or a JSON-LD `VerifiablePresentation` whose `holder` signs it, with the request's `nonce` as the proof's `challenge` and its `client_id` as the `domain`.
* `ldp_vc` credentials carry `<PUBLIC_URL>/contexts/...` in their `@context`, so verifiers must be able to reach `PUBLIC_URL`. Credentials issued before v2.2.0 keep the internal address they were issued with: reissue them if other verifiers need to check them.
:::

#### Verification results

* **Presentation Exchange:** send `presentation_definition` instead of `dcql_query` (exactly one of the two). The wallet answers with `vp_token` and `presentation_submission`.
* **Declined requests:** a wallet may post `error` (for example `access_denied`) instead of a `vp_token`. The status becomes `failed`.
* **Error codes:** a failed result carries `errorCode` when the cause is classified. Act on it, not on the free-text `error`: `SIGNATURE_INVALID`, `ISSUER_KEY_UNRESOLVED`, `EXPIRED`, `NOT_YET_VALID`, `REVOKED` (or suspended), `STATUS_UNVERIFIED`, `HOLDER_BINDING_FAILED`, `NONCE_MISMATCH` (nonce or audience), `CLAIMS_NOT_SATISFIED`, `MALFORMED_CREDENTIAL`, `UNSUPPORTED_PROOF`, `UNSUPPORTED_FORMAT`, `PRESENTATION_DECLINED`. After a decline, `errorDetail` holds the wallet's own description: display it only.
* **Per credential:** `credentials[]` lists each credential's issuer, type, validity and `signature`, `validity` and `status` checks.
* **Single read:** `GET /vp/status/:id?consume=true` returns a final result once, then deletes it. Without it, the result stays readable until `VP_TXN_TTL`.
* **Extra disclosures:** claims an SD-JWT holder reveals beyond a DCQL query are dropped from the result. `REJECT_UNREQUESTED_DISCLOSURES=true` fails the presentation instead.
::::
:::::

For setup, see the [Docker Compose setup](/credentials/install/docker-compose); for a request-by-request walkthrough, the [OID4VC Service API](/credentials/api-reference/oid4vc-service-api).

## How the OID4VC service works {{status:credentials-oid4vci}}

`oid4vc-service` is a protocol façade: it speaks OpenID4VCI (issuance) and OpenID4VP (presentation) on the wallet-facing side, and delegates everything else internally.

```mermaid
flowchart LR
    Wallet -->|OpenID4VCI / OpenID4VP| OID4VC[oid4vc-service]
    OID4VC -->|issue / verify| Creds[credentials-service]
    OID4VC -->|oid4vci-configs| Schema[credential-schema]
    OID4VC -->|token signing, DID resolution| Identity[identity-service]
    Creds -->|signing| Identity
    Identity --> Vault[(Vault)]
```

| Service               | Endpoints used                              | Role                                                   |
| --------------------- | ------------------------------------------- | ------------------------------------------------------ |
| `credentials-service` | `/credentials/issue`, `/credentials/verify` | Builds and signs the VC, stores it; keys stay in [Vault](/help/terminology#vault) |
| `credential-schema`   | `/credential-schema/oid4vci-configs`        | Drives the published issuer metadata                   |
| `identity-service`    | `/utils/sign*`, `/did/resolve`, `/.well-known/jwks.json` | Every key operation: signing tokens and request objects, resolving DIDs |

::: info
`oid4vc-service` itself holds no credential keys or storage; only its own short-lived session state and (optionally) its own OAuth/protocol signing key, delegated to `identity-service`.
:::

### Supported credential formats

Chosen per credential type via `oid4vciConfig.oid4vciFormats`:

| Format        | [Selective disclosure](/help/terminology#selective-disclosure) | Notes                                                    |
| ------------- | -------------------- | -------------------------------------------------------- |
| `ldp_vc`      | No                   | Linked Data Proof (Ed25519Signature2020 with the default key type; it follows the issuer DID's key) |
| `jwt_vc_json` | No                   | ES256, signed by identity-service                        |
| `dc+sd-jwt`   | Yes                  | ES256, via `_sd` digests of top-level claims. `vc+sd-jwt` with `DRAFT13_COMPAT_MODE=true`; either name is accepted in requests |
| `mso_mdoc`    | Per-element          | Experimental: ES256 COSE\_Sign1, ISO/IEC 18013-5, issuer certificate bound to the issuer's DID |

`ldp_vc` and `jwt_vc_json` credentials can also carry a W3C VC Render Method entry (inline SVG or a hosted URL) for wallet-side visual rendering; this is experimental.

### Issuance flow

::::: steps
:::: step
#### Discovery

`GET /.well-known/openid-credential-issuer`: `oid4vc-service` looks up opted-in, PUBLISHED schemas live from `credential-schema` and returns one `credential_configurations_supported` entry per schema and format. The entry ID is the bare `<schemaId>` for a single-format schema, and `<schemaId>_<format>` when the schema enables several formats.
::::

:::: step
#### Offer creation (issuer-side)

`POST /oid4vc/offer` with `{credential_configuration_id, format, claims}`, returns `{offer_id, credential_offer_uri, credential_offer, qr_data}`, plus `tx_code` if you [asked for one](/credentials/api-reference/oid4vc-service-api#offer-options). Your issuer system calls it directly, not through the public gateway, which refuses it (as it does `POST /vp/request` and `GET /vp/status/:id`). With the Registry setups it needs a bearer token from the `sunbird-rc` realm (`ENABLE_AUTH=true`).
::::

:::: step
#### Wallet dereferences the offer

`GET /oid4vc/offer/:id` returns the `credential_offer`, including a `pre-authorized_code` (or `authorization_code`) grant.
::::

:::: step
#### Token exchange

`POST /oid4vc/token` with the single-use pre-authorized code (a replay returns `400 invalid_grant`), and the `tx_code` if the offer needs one, returns a short-lived access token plus a single-use `c_nonce`.
::::

:::: step
#### Credential issuance

The wallet presents a proof-of-possession (bound via `kid`, or an inline JWK/`did:jwk`); `oid4vc-service` verifies it, delegates to `credentials-service` (which delegates signing to `identity-service`), and returns the signed credential.
::::
:::::

### Presentation flow

::::: steps
:::: step
#### Request

Requests are signed (JAR, with a `did:` `client_id`) when `OID4VP_SIGN_REQUEST` is `true` (the service default) and there is a `VERIFIER_DID` (or, failing that, a `did:web` `ISSUER_DID`). The shipped Docker Compose files send them unsigned, with a `redirect_uri:` `client_id`. A legacy pre-draft-22 mode is also available (see [Wallet compatibility flags](#wallet-compatibility-flags)).
::::

:::: step
#### Response

The wallet posts to `/vp/response` (`direct_post`) with its `vp_token`: a JSON object keyed by the DCQL credential query id, each value an array of presentations.
::::

:::: step
#### Verification chain

`oid4vc-service` checks, in order: holder/device signature, nonce/session-transcript freshness, each embedded credential's signature, validity and status, holder binding, and finally the DCQL query or presentation definition against the disclosed claims. See What the checks cover under [Verifier flow](#verifier-flow).
::::

:::: step
#### Status

`GET /vp/status/:id` reports whether the presentation verified.
::::
:::::

For the configuration reference, see [Service configuration](/credentials/install/docker-compose#service-configuration). The `services/oid4vc-service/README.md` in `sunbird-rc-core` has background on the design; its setup steps differ from this site's.

### Self-service issuance

From v2.2.0, a holder can sign in from the wallet and get a credential built from your own records, using the authorization code flow with PKCE. The authorization server is any OpenID Connect provider that issues JWT access tokens (Keycloak, Entra ID, Okta and so on); `oid4vc-service` has no `/authorize` of its own.

1. An offer with `grant: "authorization_code"` points the wallet to the provider, which the issuer metadata lists in `authorization_servers`.
2. The holder signs in there. The wallet calls `POST /oid4vc/nonce`, then `POST /oid4vc/credential` with the provider's access token and a proof.
3. The service takes the holder's key from the token's `OIDC_SUBJECT_CLAIM`, finds their record, and fills the schema's properties from fields of the same name. Claims sent by the wallet are ignored. No record, more than one, or a missing required field is refused (`credential_request_denied`).

The shipped Compose files don't pass these variables: add them to the `environment` of `oid4vc-service`, for example in a `docker-compose.override.yml`. At the provider, register the wallet as a public client that requires PKCE `S256`, and add your `PUBLIC_URL` to the access token's `aud`.

**Provider**

| Variable | Default | Effect |
| --- | --- | --- |
| `OIDC_ISSUER` | unset | The provider's `iss`. Setting it (or `KEYCLOAK_PUBLIC_URL`) turns on the authorization code flow |
| `OIDC_JWKS_URI` | from discovery | The provider's signing keys |
| `KEYCLOAK_PUBLIC_URL` | unset | Instead of `OIDC_ISSUER` for Keycloak: the address wallets use, including `/auth` if it has one |
| `KEYCLOAK_INTERNAL_URL` | the public URL | Where this service fetches Keycloak's keys |
| `KEYCLOAK_REALM` | `sunbird-rc` | The Keycloak realm |
| `OIDC_SUBJECT_CLAIM` | unset (required) | Token claim holding the holder's record key. `KEYCLOAK_SUBJECT_CLAIM` also works |
| `OIDC_SUBJECT_VERIFIED_CLAIM` | unset | Claim that must be `true`, for example `email_verified` when records are keyed on email |
| `OIDC_AUDIENCE` | unset | Required `aud`. Unset accepts tokens the provider issued to any application. `KEYCLOAK_AUDIENCE` also works |
| `OIDC_ENFORCE_CREDENTIAL_SCOPE` | `false` | Require the token's scope to name the credential (the `scope` in the issuer metadata) |

**Records: the Registry, or your own endpoint**

| Variable | Default | Effect |
| --- | --- | --- |
| `REGISTRY_BASE_URL` | unset | Registry to read records from. The search sends no token, so it must be allowed without one |
| `REGISTRY_SUBJECT_ENTITY` | unset | Entity holding the holder's record |
| `REGISTRY_SUBJECT_KEY` | `OIDC_SUBJECT_CLAIM` | Field matched against the claim |
| `REGISTRY_SUBJECT_SCOPE_FIELD`, `_VALUE` | unset | Narrow the lookup, for example to one institute |
| `REGISTRY_RELATED_ENTITIES` | unset | Further entities to read, as `Entity[:orderField[:asc]]`, comma-separated; newest first |
| `REGISTRY_CLAIM_ALIASES` | unset | JSON map of claim name to field (`field` or `Entity.field`) |
| `REGISTRY_BIRTHDATE_FIELD` | unset | Date of birth field, to derive `age_over_NN` claims |
| `CLAIM_SOURCE_<NAME>_URL` | unset | Your own endpoint (HTTPS, except on localhost). `<NAME>` is letters and digits |
| `CLAIM_SOURCE_<NAME>_TOKEN` | unset | Bearer token sent to it |
| `CLAIM_SOURCE_<NAME>_TIMEOUT_MS` | `5000` | Its timeout |
| `CLAIM_SOURCE_MAP` | unset | JSON map of schema id or name to a source: `registry`, `none` or a `<name>` in lower case |
| `CLAIM_SOURCE_DEFAULT` | `registry` | Source for credentials not in the map. `none` allows offers only |

Your endpoint receives `POST` `{subjectId, subjectClaim, credentialConfigurationId, credentialName, attributes}` and answers with `{"claims": {...}}` or a bare object, or `404` for an unknown holder.

**Offers and metadata**

| Variable | Default | Effect |
| --- | --- | --- |
| `OFFER_REQUIRES_STAFF` | `false` | `POST /oid4vc/offer` needs a provider token with the staff role. Turn it on in production |
| `OFFER_STAFF_ROLE` | `issuer-staff` | That role |
| `OIDC_ROLES_CLAIM` | `realm_access.roles` | Token claim listing roles |
| `ISSUER_DISPLAY_NAME`, `_LOGO_URI`, `_LOCALE` | unset, unset, `en-US` | Issuer name and logo shown by wallets |
| `DEFAULT_DISPLAY_LOCALE` | `en-US` | Locale for credential display entries without one |
| `ADVERTISE_OWN_CREDENTIALS_ONLY` | `false` | With `ISSUER_DID` set, offer wallets only schemas that DID authored |

### Run the service

In the [Credentials setup](/credentials/install/docker-compose):

```bash
docker compose --profile oid4vc up -d --wait
```

In the [Registry setup](/registry/install/docker-compose#wallets-openid4vci-and-openid4vp), which needs the Credentials services too:

```bash
docker compose --profile credentials --profile oid4vc up -d --wait
```

Then check it:

```bash
curl -fsS http://localhost:3400/health
```

For a request-by-request walkthrough, see the [OID4VC Service API](/credentials/api-reference/oid4vc-service-api); for production, see [Production](/credentials/install/docker-compose#production).

## Wallet compatibility flags

Three flags exist purely to accommodate wallets at different points on the OpenID4VC standards timeline. None affect the credential itself, only the protocol envelope.

| Flag                             | Default | Effect                                                                                                                                                                                                                                            |
| -------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `DRAFT13_COMPAT_MODE`            | `false` | Emit OpenID4VCI draft-13 shapes instead of the newer ones (`credentials_supported` in metadata, `credentials` in the offer object, `user_pin_required` in the grant). It also uses the `vc+sd-jwt` format name and accepts a key proof without `typ`. Intended for draft-13 wallets such as MOSIP Inji; no test with Inji has been reported. |
| `OID4VP_SIGN_REQUEST`            | `true`  | Sign the OpenID4VP request object as a JAR with a `did:`-prefixed `client_id`. Set `false` for unsigned plain JSON; overridable per-request via `{"signed": false}`. The shipped Docker Compose files set it to `false` unless you override it, since signing needs a resolvable `did:web` in `VERIFIER_DID`. |
| `OID4VP_LEGACY_CLIENT_ID_SCHEME` | `false` | Emit the pre-draft-22 shape: `client_id` is the bare `response_uri`, with `client_id_scheme: "redirect_uri"` as a separate field, unsigned. Needed by walt.id.                                                                                   |

**OpenID4VP request modes**

| Mode               | `client_id`                                    | Signing                                | Selected by                           |
| ------------------ | ---------------------------------------------- | -------------------------------------- | ------------------------------------- |
| signed *(service default)* | `VERIFIER_DID` (a `did:web`), or `ISSUER_DID` if that is a `did:web` | JWS, `application/oauth-authz-req+jwt` | `OID4VP_SIGN_REQUEST` unset or `true` |
| unsigned *(Compose default)* | `redirect_uri:<response_uri>`        | none, plain JSON                       | `OID4VP_SIGN_REQUEST=false`, or `{"signed": false}` per request |
| legacy             | `<response_uri>` + separate `client_id_scheme` | none, plain JSON                       | `OID4VP_LEGACY_CLIENT_ID_SCHEME=true` |

::: info
Per spec, the `redirect_uri` client-id scheme must never be signed, which is why choosing signed mode forces the `did:` prefix.
:::

## What the wallet actually talks to

Issuer/verifier-side calls like `POST /oid4vc/offer` and `POST /vp/request` are never wallet-facing.

::: tabs
== Issuance (OpenID4VCI)

| Endpoint                                    | Purpose                                                     |
| ------------------------------------------- | ----------------------------------------------------------- |
| `GET /.well-known/openid-credential-issuer` | Discovery, live from `credential-schema`'s opted-in schemas |
| `GET /.well-known/oauth-authorization-server` | The service's own authorization server metadata |
| `GET /oid4vc/offer/:id`                     | Dereference the offer deep link                             |
| `POST /oid4vc/token`                        | `pre-authorized_code` grant → access token + `c_nonce`      |
| `POST /oid4vc/nonce`                        | A fresh `c_nonce`                                           |
| `POST /oid4vc/credential`                   | Proof-of-possession JWT → signed credential                 |

== Presentation (OpenID4VP)

| Endpoint                            | Purpose                                      |
| ----------------------------------- | -------------------------------------------- |
| `GET /vp/request-object/:id`        | Fetch the request object (JWS or plain JSON) |
| `POST /vp/response` (`direct_post`) | Submit the `vp_token`                        |
:::

Deep links: `openid-credential-offer://...` (offers), `openid4vp://...` (presentation requests), both delivered as `qr_data`. Holder binding accepts a `did:key`, `did:jwk` or inline JWK, or a [DID](/help/terminology#did) this deployment's Identity service resolves (its own DIDs, or `did:web`) as `kid` in the PoP JWT, so wallets that don't publish DIDs still work.

For the environment variables (TTL settings, auth, issuer DID), see [Service configuration](/credentials/install/docker-compose#service-configuration). Each credential is signed by its schema's `author` DID, falling back to `ISSUER_DID`.

::: tip
**Wallets tested so far:** walt.id and Paradym, for the formats in [Wallets tested](/learn/standards-and-interoperability#wallets-tested). The walkthrough's script, which stands in for a wallet, issues `jwt_vc_json`, `dc+sd-jwt` and `mso_mdoc` and presents `jwt_vc_json`.
:::

**Next:** the [OID4VC service API](/credentials/api-reference/oid4vc-service-api). Other reading paths: [Where to start](/learn/where-to-start).
