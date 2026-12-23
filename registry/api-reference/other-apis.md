---
title: "Utility APIs"
description: "The Registry's sign, verify, Swagger JSON and health APIs."
---

# Utility APIs

<ApiVersion spec="registry-api" />

Registry APIs for signing (legacy), verifying a credential, the generated Swagger document, and the health check.

## Sign

::: warning Legacy: Signature V1 only
This API signs through the Signature V1 certificate signer. With Signature V2 (the Credentials services), it does not produce a credential: it answers 200 with `params.status` set to `UNSUCCESSFUL`. With Signature V2, the Registry signs records when they are created or updated: get a record's credential with [Get an entity by ID](/registry/api-reference/registry#get-the-signed-credential) and `Accept: application/vc+ld+json`. With signing off (`signature_enabled=false`), this API returns 503.
:::

<ApiOperation spec="registry-api" path="/utils/sign" method="post" />

## Verify

Checks a signed credential. The endpoint is public: it needs no token. It needs signing to be on (`signature_enabled=true`).

<ApiOperation spec="registry-api" path="/api/v1/verify" method="post" />

Send either the credential's id or the whole credential. The response is **200** with the signature service's result: `true` if the credential verifies, `false` if it does not. If verification cannot run, the response is 400 with an empty body.

With Signature V2, **only the id shows a revocation**: verifying by id asks the Credentials service, which returns `false` for a revoked credential. Unless [status lists](/help/terminology#status-list) are on, verifying the whole credential doesn't see revocation, so a revoked credential still returns `true`. (The Registry also checks its own `RevokedCredential` list first, and returns **400** with `{"verified": false, "results": "Credential is revoked"}` on a match, but with Signature V2 that check doesn't match.)

## Swagger JSON

Returns a Swagger 2.0 document of the entity APIs, generated from the loaded schemas. `host` and `schemes` are taken from the request. `/swagger-ui.html` displays it. The document needs `swagger_enabled` (default `true`); with it off, the page still loads but shows no API.

<ApiOperation spec="registry-api" path="/api/docs/swagger.json" method="get" />

## Health

<ApiOperation spec="registry-api" path="/health" method="get" />
