---
title: "How it works"
description: "How users, issuers, holders and verifiers move through Sunbird RC, from onboarding to verification."
---

# How it works

How users, [issuers](/help/terminology#issuer), [holders](/help/terminology#holder) and [verifiers](/help/terminology#verifier) move through Sunbird RC, from onboarding to verification.

<WorkflowDiagram />

Sunbird RC handles the first two steps; the holder's wallet and the verifier are outside it. Registry and Credentials each work on their own, or together: with the Registry, records flow from it into issuance; with Credentials on its own, issuance starts from your own [system of record](/help/terminology#system-of-record).

:::: steps
::: step
### Registration and onboarding (Registry)

Users join by self-registration, by invitation, or through integration with an existing system such as an HRMS. A record can then be [attested](/help/terminology#attestation): an attester named in the schema approves or rejects a claim about it (see [Attestation policies](/registry/schemas/attestation-policies)).
:::

::: step
### Credential issuance (Credentials)

The [issuer](/help/terminology#issuer)'s key, held by the Identity service (in [Vault](/help/terminology#vault) by default), signs the credential. The record comes from:

* **The Registry:** a credential is issued when an entity is created, if its schema has a credential template ([Signature V2](/help/terminology#signature-v1-and-v2)). Always JSON-LD (`ldp_vc`).
* **Your own system:** it calls the Credentials APIs and picks the format: JSON-LD (`ldp_vc`), JWT (`jwt_vc_json`), SD-JWT (`dc+sd-jwt`), or mdoc (`mso_mdoc`, experimental). See [Issue from your own system](/credentials/guides/issue-from-your-system).

Verifiers find the issuer's public key in its [DID](/help/terminology#did) document. Only your deployment can resolve the default `did:rcw`; anyone can resolve `did:web`.
:::

::: step
### Credential storage (Holder)

The [holder](/help/terminology#holder) keeps the credential in a [wallet](/help/terminology#wallet) or eLocker. A standards-based wallet receives it over OpenID4VCI (below); otherwise the holder downloads it as JSON, or as a PDF or HTML document from the schema's template, which can carry a QR code.
:::

::: step
### Credential verification (Verifier)

The holder presents it as a QR code, a file, or from a wallet over OpenID4VP (below). The [verifier](/help/terminology#verifier) checks it with the Credentials verify API or the OID4VC service, or with any standards-compliant verifier when the issuer uses `did:web`.

* **Signature:** proves the credential hasn't been altered.
* **Status:** proves it hasn't been revoked or suspended. The verify API looks it up by id; [status lists](/help/terminology#status-list), off by default, let anyone check (see [Revocation](/credentials/architecture/technical-specification#revocation)).
:::
::::

## Wallet-based flows

The optional [OID4VC service](/help/terminology#oid4vc-service) lets standards-based wallets receive and present credentials without a Sunbird-specific SDK: [OpenID4VCI](/help/terminology#openid4vci) (pre-authorized code or authorization code flow) and [OpenID4VP](/help/terminology#openid4vp) with [DCQL](/help/terminology#dcql) or Presentation Exchange. They are implemented at mixed draft levels, and only some wallets have been tried (see [Standards and interoperability](/learn/standards-and-interoperability#wallet-protocols)).

:::: tabs
== Issuance (OpenID4VCI)

1. The issuer's system creates an offer, shown as a QR code or link. (The Registry's own offer hook, `oid4vc_enabled`, doesn't give holders a usable offer in {{version:registry}}, so create offers yourself.)
2. The wallet exchanges the offer's single-use code (and transaction code, if set) for an access token and a nonce. With [self-service issuance](/credentials/wallets/wallet-integration#self-service-issuance), the holder signs in at your OpenID Connect provider instead.
3. The wallet signs the nonce to prove it holds a key, and receives the signed credential in any format, mdoc included (experimental).

== Verification (OpenID4VP)

1. The verifier's system creates a request with a DCQL query (or a Presentation Exchange definition) for the claims it needs, shown as a QR code.
2. The wallet returns a presentation signed with the holder's key. SD-JWT and mdoc disclose only the requested claims; other formats are presented whole.
3. The OID4VC service checks the holder's signature and nonce, the issuer's signature, holder binding, and that the claims satisfy the query. The verifier's system reads the result.

A revoked or suspended credential is rejected only if it has a status list entry (see [What the checks cover](/credentials/wallets/wallet-integration#verifier-flow)).
::::

**Next:** the [Registry architecture](/registry/architecture/high-level-architecture) and [Credentials architecture](/credentials/architecture/high-level-architecture), then [Standards and interoperability](/learn/standards-and-interoperability). Other reading paths: [Where to start](/learn/where-to-start).
