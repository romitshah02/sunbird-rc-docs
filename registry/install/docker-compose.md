---
title: "Registry with Docker Compose"
description: "Run the Sunbird RC Registry with Docker Compose: Keycloak, the Registry and the Claims service, with optional signed credentials and wallet support."
---

# Registry with Docker Compose

Runs the Registry with Postgres, Keycloak (sign-in) and the Claims service (attestation), with authentication on. Two optional profiles add signed credentials from records (the Credentials services) and wallet support (OpenID4VCI / OpenID4VP).

The Compose file sets the image of every service to the version that goes with **Registry {{version:registry}}** and **Credentials {{version:credentials}}**, so there is nothing to pin. The files are in [`deploy/compose/registry`]({{repo-tree}}/deploy/compose/registry) in this documentation's repository, with a `try.py` that runs the first flow below.

::: info
**System requirements**: 4 cores · 8 GB RAM · 20 GB disk for a local setup. The images are built for `linux/amd64`; on Apple silicon they run under emulation, so the first start takes several minutes.
:::

::::: steps
:::: step
### Get the files

Clone the `deploy` folder of this documentation's repository (only that folder is downloaded), and go to the Registry's setup:

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/mysticmind/sunbird-rc-docs.git
cd sunbird-rc-docs && git sparse-checkout set deploy
cd deploy/compose/registry
cp .env.example .env
```

To update to a later release's files, run `git pull`: git ignores your `.env` and certificates in this folder.

| File | What it is |
| --- | --- |
| [`docker-compose.yml`]({{repo-url}}/deploy/compose/registry/docker-compose.yml) | The services, with their images and settings |
| [`.env.example`]({{repo-url}}/deploy/compose/registry/.env.example) | Passwords, secrets and switches; copy it to `.env` |
| [`realm-export.json`]({{repo-url}}/deploy/compose/registry/realm-export.json) | The `sunbird-rc` Keycloak realm, imported on first start |
| [`schemas/Learner.json`]({{repo-url}}/deploy/compose/registry/schemas/Learner.json) | A sample schema; replace it with your own |
| [`try.py`]({{repo-url}}/deploy/compose/registry/try.py) | Runs the first flow on this page |
::::

:::: step
### Set the passwords and secrets

`.env` works as it is on your own machine. Anywhere else, change these first:

| Variable | What it is |
| --- | --- |
| `POSTGRES_PASSWORD` | The database password |
| `KEYCLOAK_ADMIN_USER`, `KEYCLOAK_ADMIN_PASSWORD` | Keycloak's own administrator, for its console at `http://localhost:8080/auth/` |
| `KEYCLOAK_SECRET` | The secret of the `admin-api` client, which the Registry and your back-end systems use. The `keycloak-init` service sets it in Keycloak, so there is nothing to copy from the Keycloak console |
| `KEYCLOAK_DEFAULT_USER_PASSWORD` | The password the Registry gives the record owners it creates in Keycloak |
::::

:::: step
### Add your schemas

Put your schema files in `schemas/`; the sample `Learner.json` shows the shape. See [Creating your own schemas](/registry/schemas/creating-your-own-schemas) and [Schema configuration](/registry/schemas/schema-configuration).

The Registry reads schema files when it starts, so restart it after changing one:

```bash
docker compose restart registry && docker compose up -d --wait registry
```

That restarts it and waits until it's healthy, about half a minute; requests before then get an empty reply. To check the new schema loaded once the Registry is running, get an administrator token (from Keycloak at `keycloak:8080`, the address the Registry trusts, pointed at your machine) and create a record of it, for example for the `Student` schema in [Create your own schemas](/registry/schemas/creating-your-own-schemas#write-the-schemas):

```bash
source .env
ADMIN_TOKEN=$(curl -s --resolve keycloak:8080:127.0.0.1 http://keycloak:8080/auth/realms/sunbird-rc/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=admin-api -d client_secret=$KEYCLOAK_SECRET | jq -r .access_token)
curl -sS -X POST http://localhost:8081/api/v1/Student -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H 'Content-Type: application/json' -d '{"name": "Ravi", "phoneNumber": "9000000002", "email": "ravi@example.org", "school": "Example School"}'
```

A new schema's records are created by an administrator unless its `roles` say otherwise; the response has the record's `osid`.
::::

:::: step
### Start the Registry

```bash
docker compose up -d --wait
```

`--wait` returns once every service reports healthy.

| Service | Port | What it does |
| --- | --- | --- |
| `registry` | 8081 | The Registry APIs; Swagger at `http://localhost:8081/swagger-ui.html` |
| `keycloak` | 8080 | Sign-in for administrators and record owners |
| `claim-ms` | 8082 | Attestation claims |
| `db` | 5432 | Postgres, for all of them |
| `keycloak-init` | | Sets the `admin-api` secret from `.env`, then exits |

If one of these ports is already in use on your machine (often 5432, by a local Postgres), change the host side of that service's `ports:` line in `docker-compose.yml`, for example `'5433:5432'`. The services reach each other inside Compose, so nothing else changes.
::::

:::: step
### Try it

Run the whole flow with `python3 try.py`, from the folder with `.env` (Python 3.9 or later; nothing to install). The steps below are from it. It reads `KEYCLOAK_SECRET` and the other settings from `.env`, and asks Keycloak for tokens as `keycloak:8080`, the address the Registry knows it by (a token's issuer must match), connecting to your machine (`RESOLVE`, like curl's `--resolve`). Its helpers, `get` and `post`, send a request (with a JSON body, a form, or a token), return the response, and stop the script if it fails:

<<< @/deploy/compose/registry/try.py#setup{python}

Your own applications must do the same: request tokens from the realm the Registry is configured with (`OAUTH2_RESOURCES_0_URI`), at that URL followed by `/protocol/openid-connect/token`.

**An administrator token**, from the `admin-api` client's service account, which has the `admin` role:

<<< @/deploy/compose/registry/try.py#admin-token{python}

**Invite a learner.** The Registry creates the record and, from the schema's `ownershipAttributes`, a Keycloak account for its owner:

<<< @/deploy/compose/registry/try.py#invite{python}

**The learner signs in** with their email and the default password, and reads their own record:

<<< @/deploy/compose/registry/try.py#owner{python}

**The administrator reads and searches.** Search leaves out the fields the schema marks private (`email` and `phone`):

<<< @/deploy/compose/registry/try.py#admin-read{python}

::::
:::::

## Signed credentials (Signature V2)

To have the Registry issue a signed verifiable credential for each record, set `DID_ENABLED=true` and `SIGNATURE_ENABLED=true` in `.env`, and start the `credentials` profile, which adds Vault and the Credentials services:

```bash
docker compose --profile credentials up -d --wait
```

The Registry restarts with signing on. A schema needs a `credentialTemplate` for its records to be signed; in the sample, it maps the learner's fields into a W3C credential. The template's `credentialSubject` must have an `id`, or issuing fails.

Records you create are signed; records created by invitation are not. Despite its name, `invite_signature_enabled=true` (the default) makes invitations skip signing; set it to `false` to sign them too. With signing on, `try.py` also creates a record and fetches its credential:

<<< @/deploy/compose/registry/try.py#signed{python}

The credential is an `ldp_vc` with an `Ed25519Signature2020` proof, issued by a DID the Registry creates (or reuses) for the template's `issuer` value, which replaces it. The template must have an `issuer`, or issuing fails.

To check a credential, send its id to the [Verify API](/registry/api-reference/other-apis#verify); to withdraw it, [revoke](/registry/api-reference/registry#revoke-a-credential) it. `try.py` does both:

<<< @/deploy/compose/registry/try.py#verify-revoke{python}

It prints `true`, then `SUCCESSFUL`, then `false`. Verify by id after revoking: verifying the whole credential document doesn't check revocation unless status lists are on. (To verify the whole document after revoking anyway, save it first: once it's revoked, the Registry returns 500 for it.) Records created by invitation have no credential, so asking for one (`Accept: application/vc+ld+json`) returns 500. See [Signature V1 or V2](/registry/develop/source-code#signature-v1-or-v2).

Status lists are off by default. `STATUS_LIST_ENABLED=true` in `.env` adds them to new credentials; also set `CREDENTIAL_SERVICE_PUBLIC_URL` to the address verifiers reach, and `STATUS_LIST_CREDENTIAL_VERSION=2.0` if your template uses the VC 1.1 context. See [Status lists](/credentials/architecture/technical-specification#status-lists). These docs haven't tested this.

::: info
Vault runs in dev mode in this setup: in memory, so the issuer's keys are lost when it stops. [Production](#production) runs it as a server.
:::

## Wallets: OpenID4VCI and OpenID4VP

To issue credentials to wallets and verify presentations from them, also start the `oid4vc` profile, and set `OID4VC_PUBLIC_URL` in `.env` to a URL a wallet can reach, port included:

```bash
docker compose --profile credentials --profile oid4vc up -d --wait
curl -fsS http://localhost:3400/health
```

Creating offers and presentation requests, and reading their status, need a bearer token from the `sunbird-rc` realm: the OID4VC service checks it against Keycloak (`ENABLE_AUTH=true`). Use the `admin-api` token, `$ADMIN_TOKEN` from [Add your schemas](#add-your-schemas): `-H "Authorization: Bearer $ADMIN_TOKEN"`. The wallet-facing endpoints stay open.

`OID4VC_ENABLED=true` in `.env` turns on the Registry's wallet-offer hook, but in {{version:registry}} it doesn't give a holder a usable offer: it asks the OID4VC service for an offer by the schema's name, which only works if that credential schema has been opted into OpenID4VCI, and the offer it gets back is only logged, not returned or stored. It also sends no token, so with the OID4VC service's authentication on, the request is refused. To put a record's credential in a wallet, create the offer yourself with the [OID4VC Service API](/credentials/api-reference/oid4vc-service-api), from a schema opted in as [Wallet integration](/credentials/wallets/wallet-integration) describes.

## Not included

These services are in the full `sunbird-rc-core` Compose file but not in this setup: Elasticsearch search, notifications, ID generation, field encryption, metrics (Kafka, ClickHouse), file storage (MinIO), nginx, the public key and context proxy services, DigiLocker and bulk issuance. Their settings are in the [Environment Variable Reference](/registry/configure/environment-variables).

## Production

Production runs from the same files, with [`docker-compose.prod.yml`]({{repo-url}}/deploy/compose/registry/docker-compose.prod.yml) and an [`nginx/`]({{repo-tree}}/deploy/compose/registry/nginx) folder on top. If you tried the setup on this machine first, remove it (`down -v`, see [Stop and clean up](#stop-and-clean-up)): production starts with new secrets and Vault as a server. The production files change these things:

* **One way in.** nginx, with `sunbird-rc-core`'s image and routes (plus the OID4VC keys and credential documents, and refusals for the issuer calls), serves everything at one address over HTTPS (ports 80 and 443, with your certificate): `/registry/`, `/auth/` (Keycloak), `/claim-ms/`, `GET /credentials/status-list/`, and `/oid4vc/`, `/vp/` and `/.well-known/` for wallets (not `/.well-known/oauth-authorization-server`). The other services publish no port, apart from the private ones below.
* **Tokens for the public address.** Keycloak issues tokens with its public address as issuer, and the Registry (and the OID4VC service) check them against it.
* **Issuer calls stay private.** nginx refuses creating OID4VC offers and presentation requests, and reading their status, from outside. Your systems reach the Credentials services on `BIND_ADDRESS` (`127.0.0.1` unless you set it in `.env`, never a public address): Identity on 3332 and Credential Schema on 3333 (for issuer DIDs and schemas), Credential Issuance on 3000, and OID4VC on 3400 (with a token).
* **Vault as a server.** Its data is kept on a volume; you initialise it once and unseal it after every restart.
* **Restarts.** Every service restarts unless you stop it.

::::: steps
:::: step
### Use the production files

On the server, in the folder from [Get the files](#get-the-files): the production files are already there (`docker-compose.prod.yml` and `nginx/`). Make a folder for the certificate, and use both Compose files:

```bash
mkdir -p certs
echo "COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml" >> .env
```

With `COMPOSE_FILE` in `.env`, every `docker compose` command uses both files.
::::

:::: step
### Set the host name and secrets

Point DNS for a host name at the server, open ports 80 and 443, and set `PUBLIC_HOST` in `.env` (for example `rc.example.org`), with new values for every password and secret ([Set the passwords and secrets](#set-the-passwords-and-secrets)).

| Path | Service |
| --- | --- |
| `/registry/` | The Registry APIs, e.g. `/registry/api/v1/Learner` |
| `/auth/` | Keycloak |
| `/claim-ms/` | Claims |
| `/oid4vc/`, `/vp/`, `/.well-known/openid-credential-issuer`, `/.well-known/openid-configuration`, `/.well-known/jwks.json`, `/oid4vc-jwks.json` | OID4VC, with the `oid4vc` profile (`/oid4vc-jwks.json` is the same key set as `/.well-known/jwks.json`) |

::: warning
The Claims service has no authentication of its own. Remove its route from `nginx/routes.conf` unless clients outside the server need it.
:::
::::

:::: step
### Add the certificate

Put the certificate for `PUBLIC_HOST` in `certs/`: the certificate with its chain as `fullchain.pem`, and its private key as `privkey.pem`. Use your organisation's certificate authority, or a free one such as Let's Encrypt (with [certbot](https://certbot.eff.org/)); renew it before it expires, then run `docker compose exec proxy nginx -s reload`.

**Certificate not from a public certificate authority?** (Your organisation's CA, a national one, or a self-signed certificate for a test.) The Registry fetches Keycloak's keys from `https://<PUBLIC_HOST>`, so it must trust the certificate, or every token is rejected with 401. Put the CA certificate (or the self-signed certificate) in `certs/ca.pem`, and add the folder's [`docker-compose.ca.yml`]({{repo-url}}/deploy/compose/registry/docker-compose.ca.yml) to `COMPOSE_FILE` in `.env`: it adds your CA to a copy of the Registry's Java truststore.

```bash
sed -i.bak 's/^COMPOSE_FILE=.*/COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml:docker-compose.ca.yml/' .env && rm .env.bak
```

For a test without a certificate authority, make a self-signed certificate for `PUBLIC_HOST`, which is then its own CA:

```bash
source .env
openssl req -x509 -newkey rsa:2048 -nodes -days 365 -subj "/CN=$PUBLIC_HOST" -addext "subjectAltName=DNS:$PUBLIC_HOST" \
  -keyout certs/privkey.pem -out certs/fullchain.pem
cp certs/fullchain.pem certs/ca.pem
```

It takes effect at the next `up` (in the next steps). Clients outside the server must trust the certificate too, including `try.py` on your machine: point them at the CA, for example `export SSL_CERT_FILE=$PWD/certs/ca.pem` for `try.py`, or `export CURL_CA_BUNDLE=$PWD/certs/ca.pem` for curl.

**Behind a load balancer that terminates TLS?** Set `PROXY_TEMPLATE=http` in `.env`: nginx then serves plain HTTP on port 80 for the load balancer, with no certificate. Keep `PUBLIC_SCHEME=https`, and make sure services inside the server reach `https://<PUBLIC_HOST>` through the load balancer.
::::

:::: step
### Start, and set up Vault the first time

Skip this step if you don't use signed credentials. Otherwise start Vault on its own first: the Credentials services can't start until it is unsealed.

```bash
docker compose --profile credentials up -d vault
alias vault='docker compose exec -e VAULT_ADDR=http://127.0.0.1:8200 vault vault'
for i in $(seq 60); do vault status >/dev/null 2>&1; [ $? -eq 2 ] && break; sleep 1; done
vault operator init
vault operator unseal
```

The loop waits until Vault answers (sealed, its state before `init`). `vault operator init` prints 5 unseal keys and a root token: keep them safe, and apart. Run `vault operator unseal` three times, with three different unseal keys.

Then, as root, enable the key store and create a token for the Identity service that can only use it:

```bash
export VAULT_TOKEN=<root token>
alias vault='docker compose exec -e VAULT_ADDR=http://127.0.0.1:8200 -e VAULT_TOKEN vault vault'
vault secrets enable -path=kv kv-v2
echo 'path "kv/*" { capabilities = ["create", "read", "update", "delete", "list"] }' | vault policy write sunbird-rc -
vault auth tune -max-lease-ttl=87600h token/
vault token create -policy=sunbird-rc -orphan -ttl=87600h -field=token
```

Set `VAULT_TOKEN` in `.env` to the token it prints (not the root token). Then clear the root token from your shell before starting, because Compose prefers a shell variable to `.env`, and the services would get the root token:

```bash
unset VAULT_TOKEN
docker compose --profile credentials up -d --wait
```

After every restart of Vault, unseal it again with `vault operator unseal` (three keys); until then the Credentials services wait.
::::

:::: step
### Start and check

Add `--profile credentials` (and `--profile oid4vc`) to the first command if you use them:

```bash
docker compose up -d --wait
REGISTRY=https://rc.example.org/registry AUTH=https://rc.example.org python3 try.py
```

Your applications get tokens from `https://<PUBLIC_HOST>/auth/realms/sunbird-rc/protocol/openid-connect/token`.
::::
:::::

Also plan for:

* **Backups**: the `db-data` and `vault-data` volumes, and Vault's unseal keys kept apart from them. See [Backup and restore](/registry/configure/backup-and-restore).
* **Upgrades**: see [Upgrading](/use/upgrading).
* **Size**: see [Requirements](/use/requirements#typical-production-requirements).
* **Problems**: see [Troubleshooting](/use/troubleshooting).

## Stop and clean up

Run one of these:

To stop and keep the data:

```bash
docker compose --profile credentials --profile oid4vc down
```

Or to stop and delete the data:

```bash
docker compose --profile credentials --profile oid4vc down -v
```

To delete the data later, run `down -v` while the stack is up: after a plain `down`, Vault's unnamed volumes are left behind.
