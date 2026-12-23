---
title: "OID4VC service API"
---

# OID4VC service API

::: warning
**Pre-authorized issuance fails in `v2.2.0`.** `POST /oid4vc/credential` returns **401** `Invalid access token` for a
token from a pre-authorized offer: the service signs it with its public URL as `iss`, and the Identity service now
accepts only the signing DID there. Offers and tokens are still returned. To issue to wallets this way, stay on
`v2.1.0` for the OID4VC service and the Identity service.
:::

<ApiVersion spec="oid4vc-api" />

The **oid4vc-service** implements OpenID for Verifiable Credential Issuance (**OID4VCI**) and OpenID for Verifiable Presentations (**OID4VP**) for the Sunbird RC stack. It issues and verifies credentials in multiple formats (`jwt_vc_json`, `ldp_vc`, `dc+sd-jwt`, and `mso_mdoc`, which is experimental) and supports the [W3C VC Render Method](https://www.w3.org/TR/vc-render-method/) for rendering credentials visually.

> **Prerequisite:** the Credentials services running: Postgres, Vault, Identity, Credential Schema, Credential Issuance and the OID4VC service (`identity`, `credential-schema`, `credential` and `oid4vc-service` in the Docker Compose and Helm setups), plus Redis when `SESSION_STORE=redis`.

> **Authentication:** with `ENABLE_AUTH=true`, the issuer and verifier calls (`POST /oid4vc/offer`, `POST /vp/request` and `GET /vp/status/:id`) need an `Authorization: Bearer <token>` header, checked against the realm in `JWKS_URI` (any valid token from that realm). `OFFER_REQUIRES_STAFF=true` adds a [role check on offers](/credentials/wallets/wallet-integration#self-service-issuance). The wallet-facing calls stay open. With the Registry (Docker Compose or Helm), authentication is on, using the setup's Keycloak; with Credentials only, it's off unless you point it at your own provider. In production, the gateway refuses those three calls from outside: make them to the service directly.

## Run the walkthrough

The walkthrough below plays both sides, with a Python script standing in for the wallet and the verifier. Every step is in [`try-oid4vc.py`]({{repo-url}}/deploy/compose/credentials/try-oid4vc.py), in the [Credentials setup](/credentials/install/docker-compose)'s folder, which runs them all and checks each response. It needs Python 3.9 or later, and nothing to install:

```bash
docker compose --profile oid4vc up -d --wait
python3 try-oid4vc.py
```

With the Registry's setup, creating offers needs a token. Run the script from the Credentials folder of the same clone, with the `admin-api` token in `ISSUER_TOKEN`; from the Registry's folder, with its `.env`:

```bash
source .env
export ISSUER_TOKEN=$(curl -s --resolve keycloak:8080:127.0.0.1 http://keycloak:8080/auth/realms/sunbird-rc/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=admin-api -d client_secret="$KEYCLOAK_SECRET" | jq -r .access_token)
cd ../credentials
python3 try-oid4vc.py
```

The script starts with a few helpers, used by every step: `get` and `post` send a request (a JSON body, or a form with `form=`, and a bearer token with `token=`) and return the response, stopping the script if it fails; `status_of` returns only a response's status code, and `check` compares it with the one the docs give. Then the services' addresses, and the token for the issuer and verifier calls, if any:

<<< @/deploy/compose/credentials/try-oid4vc.py#setup{python}

On Kubernetes, port-forward the services at these same ports, as [Kubernetes (Helm)](/use/kubernetes#try-it) does, and the defaults work; otherwise set `OID4VC`, `IDENTITY`, `SCHEMA` and `CREDENTIAL` to their addresses.

## 0. Discovery

A wallet starts from the issuer's metadata (the authorization server's is at `/.well-known/oauth-authorization-server`, or `/.well-known/openid-configuration`). `credential_issuer` is the service's public address (`OID4VC_PUBLIC_URL`): proofs must be addressed to it. Addresses the service returns carry it too; `local` turns them into ones this machine can reach, which matters on Kubernetes, where the public address is in-cluster.

<<< @/deploy/compose/credentials/try-oid4vc.py#discovery{python}

## 1. Issuer, holder and an OID4VCI-enabled schema

DIDs for the issuer and for the holder (in a real flow, the wallet holds the holder's key). `new_did` takes a name, and optionally a key type:

<<< @/deploy/compose/credentials/try-oid4vc.py#did{python}

Pass `"keyPairType": "JsonWebKey2020"` for an EC P-256 key, which `mso_mdoc` issuers need (see [Other formats](#_6-other-formats)).

A schema is offered to wallets once it's `PUBLISHED` and opted in with an `oid4vciConfig` block. Its `author` is the DID that signs its credentials. `new_schema` takes the author and the `oid4vciConfig`, which the other formats below change:

<<< @/deploy/compose/credentials/try-oid4vc.py#schema{python}

The issuer metadata then lists one configuration per format, `<schemaId>_<format>`.

| `oid4vciConfig` field | What it is |
| --- | --- |
| `oid4vciEnabled` | Must be `true`, and the schema PUBLISHED, for wallets to be offered it |
| `oid4vciFormats` | One or more of `jwt_vc_json`, `ldp_vc`, `dc+sd-jwt` (`vc+sd-jwt` means the same), `mso_mdoc` (experimental). Defaults to `ldp_vc` |
| `disclosable` | (SD-JWT only) the claims the holder can reveal one by one. Defaults to all of them; applies to offers from `POST /oid4vc/offer`, not to [self-service issuance](/credentials/wallets/wallet-integration#self-service-issuance) |
| `display` | Display metadata shown in the issuer metadata and wallets |
| `vct` | (SD-JWT only) the credential type. Defaults to the schema name; a value that isn't a URI is published as `<PUBLIC_URL>/vct/<slug>` |
| `mdoc` | (mso_mdoc only) `{ docType, namespace, elementMapping? }` per ISO/IEC 18013-5 |
| `renderMethod` | (optional, experimental) a W3C VC Render Method template for `ldp_vc` and `jwt_vc_json` credentials: `{ type, name, url }` or `{ type, name, svg }` |

::: warning
Updating a schema (`PUT /credential-schema/{id}/{ver}`) creates a new version without its `oid4vciConfig`, so it stops being offered. Create a new schema instead.
:::

## 2. Issue a credential to the wallet

The issuer creates an offer for the holder's data. `qr_data` is what a wallet scans; it carries the offer's address, and the wallet fetches the offer from it:

<<< @/deploy/compose/credentials/try-oid4vc.py#offer{python}

`credential_configuration_id` can be the schema id with a `format`, as here, or a configuration from the metadata (`<schemaId>_<format>`) on its own.

The wallet exchanges the offer's pre-authorized code for an access token and a `c_nonce` (each code works once):

<<< @/deploy/compose/credentials/try-oid4vc.py#token{python}

It proves it holds the holder's key, signing the `c_nonce` for the issuer's address, in a JWT whose header `typ` is `openid4vci-proof+jwt` (optional only with `DRAFT13_COMPAT_MODE=true`). Here the Identity service signs for it, as the holder's DID is there:

<<< @/deploy/compose/credentials/try-oid4vc.py#proof{python}

Each `c_nonce` works once, and a rejected proof uses it up too: take the fresh `c_nonce` from the error response before trying again.

With the access token and the proof, it gets the credential, which anyone can then verify with the Credential Issuance service (`verify`):

<<< @/deploy/compose/credentials/try-oid4vc.py#credential{python}

The credential is a JWT here (`jwt_vc_json`), signed by the schema's `author`. Verifying it gives `[{"statusPolicy":"OK","expired":"OK","validFrom":"OK","proof":"OK"}]`.

The response carries the credential twice, as `credentials[0].credential` (OpenID4VCI 1.0) and `credential` (draft wallets). The request may send the proof as `proof.jwt` or `proofs.jwt[0]`. An offer yields one credential.

### Offer options

`POST /oid4vc/offer` also takes:

* `tx_code_required: true`: the response adds a 6-digit `tx_code`, returned only to you. Send it to the holder over a different channel from the QR code. The wallet sends it to the token endpoint as `tx_code` (`user_pin` in draft-13 mode); the third wrong code ends the offer.
* `expiration_date`: an ISO 8601 date or date-time in the future, after which the credential is invalid.
* `grant: "authorization_code"`: the holder signs in instead of using a code, and the claims come from your records. See [Self-service issuance](/credentials/wallets/wallet-integration#self-service-issuance).

## 3. Issuance failures

Each of these prints `ok:` with its status code: a code used twice (400), an unknown schema (404), a format the schema doesn't offer (400), an unknown offer (404), and asking for a credential without an access token (401):

<<< @/deploy/compose/credentials/try-oid4vc.py#issue-failures{python}

## 4. Present it to a verifier

The verifier asks for credentials with a [DCQL](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) query, here for any `jwt_vc_json` credential with a `name`. The wallet fetches the request object from `request_uri`:

<<< @/deploy/compose/credentials/try-oid4vc.py#vp-request{python}

The docs' setups return the request object unsigned, with a `redirect_uri:` `client_id` (`OID4VP_SIGN_REQUEST=false`). By default the service signs it (a JWT with a `did:` `client_id`), using `VERIFIER_DID` or else a `did:web` issuer DID; decode its payload to read `nonce`, `state` and `client_id`. 

The holder signs a presentation of the credential for the verifier (`aud` is the request's `client_id`, with its `nonce`), and posts it with the request's `state`. `vp_token` is keyed by the DCQL query's `id`. `present` does this for a given signer, so the failure checks below can reuse it. The verifier then reads the result:

<<< @/deploy/compose/credentials/try-oid4vc.py#vp-response{python}

The response is `{"redirect_uri":null,"status":"ok"}`, and the status is `verified`, with eight checks: `holderSignature`, `nonce`, `audience`, `credentialSignatures`, `holderBinding`, `expiry`, `revocation` and `dcql`. All are `OK` except `revocation`, which is `NOT_CHECKED` here because the docs' setups leave status lists off. See [what they cover](/credentials/wallets/wallet-integration#verifier-flow), and for PEX queries and error codes, [Verification results](/credentials/wallets/wallet-integration#verification-results).

## 5. Presentation failures

The same presentation again (400, the transaction isn't pending), an unknown `state` (400), an unknown transaction (404), and an impostor presenting someone else's credential (403, `holder binding failed`):

<<< @/deploy/compose/credentials/try-oid4vc.py#vp-failures{python}

## 6. Other formats

The issuance steps of section 2, as one function, `issue`, which takes a schema id, a format and the claims, and returns the credential:

<<< @/deploy/compose/credentials/try-oid4vc.py#issue-function{python}

**`dc+sd-jwt`**, with selective disclosure (the script asks for it by its earlier name, `vc+sd-jwt`, which is still accepted): the credential is the signed JWT followed by one `~`-separated disclosure per claim, so a holder can reveal only some of them. The same schema offers it:

<<< @/deploy/compose/credentials/try-oid4vc.py#sd-jwt{python}

**`mso_mdoc`** (experimental), the ISO/IEC 18013-5 mobile document: its issuer needs an EC P-256 DID (`JsonWebKey2020`), and its schema an `mdoc` block. The credential is base64url-encoded CBOR. Verifying it returns its `docType`, and a tampered copy fails (`proof: NOK`, or an error). Presenting an mdoc needs a wallet that builds a COSE-signed `DeviceResponse`, so it isn't shown here.

<<< @/deploy/compose/credentials/try-oid4vc.py#mdoc{python}

**A rendered credential** ([W3C VC Render Method](https://www.w3.org/TR/vc-render-method/), experimental): the schema's `renderMethod` holds an SVG template, and the credential links to it by URL with a `digestMultibase` (a SHA-256 multihash of the template), so a verifier can fetch it and confirm it wasn't changed. The service serves it as `image/svg+xml`:

<<< @/deploy/compose/credentials/try-oid4vc.py#render{python}

***

## Endpoint reference

Every endpoint the service serves.

<ApiOperation spec="oid4vc-api" path="/.well-known/openid-credential-issuer" method="get" />

<ApiOperation spec="oid4vc-api" path="/.well-known/openid-configuration" method="get" />

<ApiOperation spec="oid4vc-api" path="/.well-known/oauth-authorization-server" method="get" />

<ApiOperation spec="oid4vc-api" path="/.well-known/jwks.json" method="get" />

<ApiOperation spec="oid4vc-api" path="/oid4vc/offer" method="post" />

<ApiOperation spec="oid4vc-api" path="/oid4vc/offer/{id}" method="get" />

<ApiOperation spec="oid4vc-api" path="/oid4vc/token" method="post" />

<ApiOperation spec="oid4vc-api" path="/oid4vc/nonce" method="post" />

<ApiOperation spec="oid4vc-api" path="/oid4vc/credential" method="post" />

<ApiOperation spec="oid4vc-api" path="/oid4vc/deferred" method="post" />

<ApiOperation spec="oid4vc-api" path="/oid4vc/notification" method="post" />

<ApiOperation spec="oid4vc-api" path="/vp/request" method="post" />

<ApiOperation spec="oid4vc-api" path="/vp/request-object/{id}" method="get" />

<ApiOperation spec="oid4vc-api" path="/vp/response" method="post" />

<ApiOperation spec="oid4vc-api" path="/vp/status/{id}" method="get" />

<ApiOperation spec="oid4vc-api" path="/render-templates/{schemaId}" method="get" />

<ApiOperation spec="oid4vc-api" path="/contexts/{typeName}" method="get" />

<ApiOperation spec="oid4vc-api" path="/vct/{slug}" method="get" />

<ApiOperation spec="oid4vc-api" path="/.well-known/vct/vct/{slug}" method="get" />

<ApiOperation spec="oid4vc-api" path="/qr" method="get" />

<ApiOperation spec="oid4vc-api" path="/health" method="get" />
