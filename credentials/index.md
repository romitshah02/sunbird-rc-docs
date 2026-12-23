---
title: "Credentials"
description: "The Credentials component of Sunbird RC: issue, verify and revoke verifiable credentials from any trusted data source."
---

# Credentials

Credentials issues, verifies and revokes [verifiable credentials](/help/terminology#verifiable-credential) (W3C JSON-LD and JWT, SD-JWT, and experimental mdoc) from a trusted data source. It is made up of the
Identity service ([DIDs](/help/terminology#did) and keys, held in HashiCorp [Vault](/help/terminology#vault)), the [Credential Schema](/help/terminology#credential-schema) service and the Credential Issuance
service, plus the optional [OID4VC service](/help/terminology#oid4vc-service) for standards-based [wallets](/help/terminology#wallet). The current release is
**{{version:credentials}}**.

## Alone or with the Registry

* **On its own**, it issues credentials from data you already hold, in any system: your system calls its APIs. See
  [Issue credentials from your own system](/credentials/guides/issue-from-your-system).
* **With the [Registry](/registry/)**, the Registry calls it to sign each record whose schema has a credential template ([Signature V2](/help/terminology#signature-v1-and-v2)).

The Credential Issuance service has no authentication, and the docs' setups turn it off on the others: keep them on a private network that only your systems reach (see
[Security and privacy](/learn/security-and-privacy#credentials)).

## Capabilities

{{capabilities:credentials}}

Capabilities that need both components are on [Core capabilities](/learn/core-capabilities#capability-matrix).

## Set up

* [Credentials with Docker Compose](/credentials/install/docker-compose), for one server, and
  [Kubernetes (Helm)](/use/kubernetes) (its Credentials-only mode) for several nodes. Both have production sections.
* [Requirements](/use/requirements#credentials).

## Integrate

* [Issue credentials from your own system](/credentials/guides/issue-from-your-system): issue, verify, suspend and revoke, step by step.
* [Wallet integration (OpenID4VC)](/credentials/wallets/wallet-integration), for wallets and [verifiers](/help/terminology#verifier).
* The API reference: [Identity](/credentials/api-reference/identity-service-apis),
  [Credential schema](/credentials/api-reference/credential-schema-apis),
  [Credential issuance](/credentials/api-reference/credential-issuance-apis) and
  [OID4VC](/credentials/api-reference/oid4vc-service-api).
* To change the services themselves: [Work with the source code](/credentials/develop/source-code).

## Operate

* [Service configuration](/credentials/install/docker-compose#service-configuration), [Upgrading](/use/upgrading) and
  [Troubleshooting](/use/troubleshooting).
* [Credentials architecture](/credentials/architecture/high-level-architecture) and
  [Credentials releases](/credentials/releases).
