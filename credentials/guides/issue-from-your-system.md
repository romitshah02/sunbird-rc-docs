---
title: "Issue credentials from your own system"
description: "Use Sunbird RC Credentials on its own, without the Registry, to issue, verify and revoke verifiable credentials from records held in an existing system."
---

# Issue credentials from your own system

Sunbird RC Credentials doesn't need the Sunbird RC Registry. If your records already live in a [system of record](/help/terminology#system-of-record) (a student information system, an HR system, a health or land registry), that system can call the Credentials APIs to turn a record into a signed [verifiable credential](/help/terminology#verifiable-credential), and revoke it when the record changes.

This guide runs the Credentials services on your machine and walks through the whole flow. The files are in this documentation's repository on GitHub: a Compose file, its settings, and `try.py`, which runs every request on this page end to end. They are tested against **Credentials {{version:credentials}}**.

## How it fits

```mermaid
flowchart LR
  sys["Your system<br/>(system of record)"]
  subgraph creds["Sunbird RC Credentials"]
    id["Identity service<br/>DIDs and keys"]
    sch["Credential Schema service"]
    vc["Credential Issuance service"]
  end
  sys -- "1 create an issuer DID (once)" --> id
  sys -- "2 define a credential schema (once)" --> sch
  sys -- "3 issue, 4 verify, 6 find, 7 revoke" --> vc
  vc -- signs with --> id
  vc -- validates against --> sch
  vc -- credential --> holder["Holder<br/>(wallet, email, download)"]
```

| Service | Does | Port in the example |
| --- | --- | --- |
| Identity | Creates [DIDs](/help/terminology#did) for [issuers](/help/terminology#issuer), holds their private keys in HashiCorp [Vault](/help/terminology#vault), signs | 3332 |
| [Credential Schema](/help/terminology#credential-schema) | Stores credential schemas (and templates for rendering) | 3333 |
| Credential Issuance | Issues, verifies, revokes and finds credentials | 3000 |

You create the issuer DID and the schema once; after that, issuing is one call per credential.

## Before you start

* Docker with Compose, plus `curl` and `jq`, and Python 3.9 or later for the example script.
* About 2 GB of free memory. The images are built for `linux/amd64`; on Apple silicon they run under emulation, so the first start takes a few minutes.

## Start the services

The example runs Postgres, Vault and the three Credentials services:

::: details docker-compose.yml
<<< @/deploy/compose/credentials/docker-compose.yml

:::

Clone the `deploy` folder of this documentation's repository (only that folder is downloaded), go to the Credentials setup, and start it:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/mysticmind/sunbird-rc-docs.git
cd sunbird-rc-docs && git sparse-checkout set deploy
cd deploy/compose/credentials
cp .env.example .env
docker compose up -d --wait
```

`--wait` returns once all the services report healthy. To run the whole flow below in one go, run `python3 try.py` (Python 3.9 or later; nothing to install). To stop and remove everything, data included, run `docker compose --profile oid4vc down -v` (the profile also stops the OID4VC service, if you added it for wallets).

The files: [docker-compose.yml]({{repo-url}}/deploy/compose/credentials/docker-compose.yml), [.env.example]({{repo-url}}/deploy/compose/credentials/.env.example), [try.py]({{repo-url}}/deploy/compose/credentials/try.py) and a [README]({{repo-url}}/deploy/compose/credentials/README.md).

The steps below are from `try.py`. Its helpers, `get`, `post` and `delete`, send a request (with a JSON body for `post`) and return the response, and stop the script if it fails. The steps use three base URLs:

<<< @/deploy/compose/credentials/try.py#setup{python}

::::: steps

::: step
### 1. Create the issuer DID

The issuer is the organisation that signs the credentials, identified by a DID. The Identity service creates the DID and a signing key, which it keeps in Vault.

<<< @/deploy/compose/credentials/try.py#issuer{python}

Create it once and keep the DID: every credential you issue names it. `rcw` DIDs are resolved by this deployment only; if [verifiers](/help/terminology#verifier) outside it must resolve your DID, use `"method": "web"` and serve the DID document at `WEB_DID_BASE_URL` (see [DID and key generation](/credentials/architecture/technical-specification#did-and-key-generation)).
:::

::: step
### 2. Create a credential schema

The schema says what a credential of this kind contains: a JSON Schema for `credentialSubject`, wrapped in a VC JSON Schema envelope (the W3C Credentials Community Group's draft; see [Specification compliance](/learn/standards-and-interoperability#specification-compliance)).

<<< @/deploy/compose/credentials/try.py#schema{python}

The service rejects a schema without these (400, naming each problem):

* the inner schema needs `$id`, `$schema`, `description`, `type`, `properties`, `required` and `additionalProperties`;
* with `"additionalProperties": false`, list `id` among the properties if your credentials will have a subject id, or issuing fails with "must NOT have additional properties".

Keep the returned schema id (`did:schema:...`) and version. A schema's status isn't checked when issuing, so publish it for your own bookkeeping.
:::

::: step
### 3. Issue a credential

When a record in your system is ready to be certified, issue a credential from it:

<<< @/deploy/compose/credentials/try.py#issue{python}

The response holds the signed credential, an `ldp_vc` with an `Ed25519Signature2020` proof. Store its `id` with your record, so you can revoke it later. The id is only a reference: it doesn't resolve as a DID. Give the [holder](/help/terminology#holder) the credential however suits you: a download, an email, or a [wallet](/help/terminology#wallet) (see [Deliver to wallets](#deliver-to-wallets)).

The `@vocab` entry in `@context` maps your own claim names (`name`, `course`, `grade`) to IRIs; for production, publish a proper JSON-LD context for your credential type.
:::

::: step
### 4. Verify it

Verify it by id, or by sending the credential itself; both go through your deployment, which resolves the issuer's `did:rcw` DID:

<<< @/deploy/compose/credentials/try.py#verify{python}

```json
{"verified":true,"status":"ISSUED","checks":[{"revoked":"OK","statusPolicy":"OK","expired":"OK","validFrom":"OK","proof":"OK"}], ...}
{"verified":true,"checks":[{"statusPolicy":"OK","expired":"OK","validFrom":"OK","proof":"OK"}], ..., "warnings":["status not checked: NO_STATUS_ENTRY"]}
```

`verified` is the verdict. Verifying the credential itself has no `revoked` check, because this setup issues without a [status list](#status-lists). For all the fields, see [Credential Verification API](/credentials/architecture/technical-specification#credential-verification-api).
:::

::: step
### 5. Choose a format

The same call issues other formats with a `format` field: `jwt_vc_json`, or `vc+sd-jwt` for [selective disclosure](/help/terminology#selective-disclosure). The issuer needs nothing extra; the Identity service adds an ES256 key for these formats the first time (unless the DID already has a P-256 key).

<<< @/deploy/compose/credentials/try.py#sd-jwt{python}

The step copies the request from step 3 (`issue_request`), adds `format`, and drops `expirationDate`.

`mso_mdoc` is also accepted but is experimental. See [Formats and proofs](/learn/standards-and-interoperability#formats-and-proofs).
:::

::: step
### 6. Find credentials

Look up a holder's credentials by subject (or by tags with `GET /credentials?tags=`):

<<< @/deploy/compose/credentials/try.py#search{python}

:::

::: step
### 7. Revoke it

When the record behind a credential changes or is withdrawn, revoke the credential:

<<< @/deploy/compose/credentials/try.py#revoke{python}

```
REVOKED
{"verified":false,"status":"REVOKED","checks":[{"revoked":"NOK","statusPolicy":"NOK","expired":"OK","validFrom":"OK","proof":"OK"}], ...}
```

Verifying by id now reports it revoked. Verifying the credential document doesn't, unless the credential has a [status list](#status-lists) entry.

To record why, revoke with a reason code instead of `DELETE`:

```bash
curl -X POST "http://localhost:3000/credentials/$CREDENTIAL_ID/revoke" \
  -H 'Content-Type: application/json' -d '{"reasonCode": "ISSUED_IN_ERROR"}'
```

`GET /credentials/status-reasons` lists the codes. Revocation is permanent; to pause a credential instead, use `/suspend` and `/reinstate` (which need status lists). `GET /credentials/{id}/status-history` shows what changed and when.
:::

:::::

## Status lists

With status lists, a verifier who holds only the credential can see that it is revoked or suspended. To turn them on, set `STATUS_LIST_ENABLED=true` in `.env`, add this to the `environment:` of the `credential` service in the Compose file, and restart it:

```yaml
CREDENTIAL_SERVICE_PUBLIC_URL: https://credentials.example.org   # where verifiers reach the status lists
```

Then `ldp_vc` requests must use the VC 2.0 context (`https://www.w3.org/ns/credentials/v2`, with `validFrom` and `validUntil`). The request in step 3, and so `try.py`, uses 1.1 and is refused with a 400 unless you also add `STATUS_LIST_CREDENTIAL_VERSION: '2.0'` there, which converts it.

Make only `GET /credentials/status-list/` public, and use a `did:web` issuer so outside verifiers can check the signatures. See [Status lists](/credentials/architecture/technical-specification#status-lists).

## Deliver to wallets

To let holders receive credentials straight into a wallet, add the optional [OID4VC service](/help/terminology#oid4vc-service) and enable [OpenID4VCI](/help/terminology#openid4vci) on the schema. See [Wallet integration](/credentials/wallets/wallet-integration).

## Before production

The example is for local use. Before issuing real credentials:

* **Authentication.** The Credential Issuance service has no authentication of its own, and the example turns it off on the others. Keep all three reachable only from your system: the [production setup](/credentials/install/docker-compose#production) binds them to a private address.
* **Vault.** The example runs Vault in dev mode: in memory, so the issuer's keys are lost when it stops. The [production setup](/credentials/install/docker-compose#production) runs it as a server, with storage and unsealing.
* **Secrets.** Change `POSTGRES_PASSWORD` and `VAULT_TOKEN`, and keep them out of version control.
* **DIDs.** Use `did:web` for issuers whose credentials are verified outside your deployment.
* **Revocation.** Decide whether verifiers need to see revocations without calling you. If so, turn on [status lists](#status-lists) before you issue: an entry can't be added to a credential later.

## Reference

* API reference: [Identity](/credentials/api-reference/identity-service-apis), [Credential Schema](/credentials/api-reference/credential-schema-apis), [Credential Issuance](/credentials/api-reference/credential-issuance-apis)
* [Credentials technical specification](/credentials/architecture/technical-specification)
* [Standards and interoperability](/learn/standards-and-interoperability)
