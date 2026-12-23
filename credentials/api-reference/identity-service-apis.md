---
title: "Identity service APIs"
---

# Identity service APIs

<ApiVersion spec="identity-api" />

The Identity service creates [DIDs](/help/terminology#did), and signs and verifies credentials for them. Where it keeps the private keys is set by [signing keys](/credentials/configure/signing-keys).

## Health

`/health` needs no token. It checks the database, and Vault when `KEY_PROVIDER` is `vault-kv` or `vault-transit`.

<ApiOperation spec="identity-api" path="/health" method="get" />

## DIDs

A new DID's document has one verification method, `#key-0`, listed under `authentication` and `assertionMethod`. Its type is `keyPairType`, or follows `SIGNING_ALGORITHM`. The first `sign-jwt` or `sign-sd-jwt` call for a DID without a P-256 key adds one, `#jwt-key-1`.

For an identifier that never signs (a credential or schema id), send `"withKey": false`. No key is created, the document has no verification method, and signing with it returns `400`.

<ApiOperation spec="identity-api" path="/did/generate" method="post" />

<ApiOperation spec="identity-api" path="/did/resolve/{id}" method="get" />

<ApiOperation spec="identity-api" path="/{id}/did.json" method="get" />

<ApiOperation spec="identity-api" path="/.well-known/jwks.json" method="get" />

## Sign and verify

A signing call returns `400` if the DID has no signing key, `403` if the key is revoked, retired or belongs to [another authority](/credentials/configure/signing-keys#key-authority), and `404` if the DID or its key isn't found. The proof `/utils/sign` adds depends on the [key type](/credentials/configure/signing-keys#proof-types).

<ApiOperation spec="identity-api" path="/utils/sign" method="post" />

<ApiOperation spec="identity-api" path="/utils/verify" method="post" />

<ApiOperation spec="identity-api" path="/utils/sign-jwt" method="post" />

<ApiOperation spec="identity-api" path="/utils/verify-jwt" method="post" />

<ApiOperation spec="identity-api" path="/utils/sign-sd-jwt" method="post" />

<ApiOperation spec="identity-api" path="/utils/verify-sd-jwt" method="post" />

<ApiOperation spec="identity-api" path="/utils/sign-mdoc" method="post" />

<ApiOperation spec="identity-api" path="/utils/verify-mdoc" method="post" />

<ApiOperation spec="identity-api" path="/utils/verify-mdoc-issuer" method="post" />
