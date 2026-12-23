---
title: "Core capabilities"
description: "What Sunbird RC can do out of the box, with Registry and Credentials, used on their own or together."
---

# Core capabilities

What Sunbird RC can do out of the box, with Registry and Credentials, used on their own or together.

<CoreCapabilities />

Use Registry or Credentials on its own, or both together. The matrix gives each capability's status; the sections after it say what each component does.

## Status labels

{{capability-statuses}}

## Capability matrix

For the standards behind these capabilities, and what Sunbird RC doesn't implement, see [Standards and interoperability](/learn/standards-and-interoperability).

{{capabilities}}

## Registry

A single source of truth, run by the authority that owns the data. Its seven core verbs:

<CoreVerbs />

| Capability | What you get |
| --- | --- |
| **Schemas** | Fields and types (for example, age accepts only numbers), with field-level privacy: public, or private and internal (left out of search and others' reads) |
| **Entities** | Created by invitation, by self-registration, or through links to external systems. Bulk CSV onboarding needs the separate bulk issuance service, which isn't in the docs' setups |
| **Ownership and login** | Which entities can sign in, and what each may read and change |
| **Discovery** | Search over public fields; private and internal fields are left out |
| **[Attestation](/help/terminology#attestation)** | Policies name who attests which fields, manually or automatically, through the Claims service or a plugin; one attestation can trigger the next (multi-level) |
| **[Consent](/help/terminology#consent)** | An owner approves, through the identity provider, which private fields an application can read; the consent is carried in their token |
| **Analytics** | Counts and weekly aggregates of registry events (Metrics service) |

## Credentials

| Capability | What you get |
| --- | --- |
| **Issuance** | W3C [verifiable credentials](/help/terminology#verifiable-credential) (VC Data Model 1.1 or 2.0), as `ldp_vc` (JSON-LD, the default), `jwt_vc_json` or `dc+sd-jwt`, chosen per credential; `mso_mdoc` is experimental. Credential ids are `did:rcw:<uuid>` by default |
| **Revocation** | Revoke with a reason code; suspend and reinstate when status lists are on; status history. No update |
| **Verification** | The verify API checks the signature, validity dates and status. Verifiers outside your deployment can check the signature only with a `did:web` issuer, and see revocation only with [status lists](/help/terminology#status-list) turned on (see [Revocation and status](/learn/standards-and-interoperability#revocation-and-status)) |
| **Signing keys** | Vault by default; Vault Transit, Azure Key Vault or your own [key provider](/credentials/configure/signing-keys) |
| **Wallets** (opt-in) | The [OID4VC service](/help/terminology#oid4vc-service) issues to wallets over [OpenID4VCI](/help/terminology#openid4vci) (pre-authorized code and authorization code flows) and verifies presentations over [OpenID4VP](/help/terminology#openid4vp) (DCQL or Presentation Exchange); the holder chooses what to disclose. Limits: [Wallet protocols](/learn/standards-and-interoperability#wallet-protocols) |

## Using Registry and Credentials together

A registry issues verifiable credentials from its own records: its signing and DIDs ([Signature V2](/help/terminology#signature-v1-and-v2)) come from the Credentials services. To put those credentials in wallets, create offers with the OID4VC service: the Registry's own offer hook (`oid4vc_enabled`) only logs the offer in {{version:registry}}.

## In development

### Authority Service {{status:authority-service}}

::: warning In development
Not part of any Sunbird RC release. Its design and APIs may change; don't use it in production.
:::

A domain-neutral administrative layer in front of Sunbird RC that adds **multi-tenancy**: each organisation's administrators manage only their own registries and records, with a basic review step before a record is trusted. Its model is `Authority → Registry → Credential Profile → Credential`. The target release and scope are being confirmed; see the [Roadmap](/learn/roadmap) and [GitHub Discussions](https://github.com/orgs/Sunbird-RC/discussions).
