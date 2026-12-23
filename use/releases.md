---
title: "What's new"
---

# What's new

Registry and Credentials are both released from `sunbird-rc-core`, with the same version. The latest release is
`v2.2.0`. See the [Roadmap](/learn/roadmap#next) for what comes next.

| Product | Latest release | Released |
| --- | --- | --- |
| Registry | [`{{version:registry}}`](/registry/releases/{{version:registry}}) | 22 December 2026 |
| Credentials | [`{{version:credentials}}`](/credentials/releases/{{version:credentials}}) | 22 December 2026 |

Use a Registry release with a Credentials release it is listed with:

{{version-compatibility}}

## v2.2.0: Status lists, key providers and OpenID4VCI 1.0

* **Status lists** work, with suspension and reason codes.
* **Signing keys** can be kept in Vault Transit, Azure Key Vault or your own provider.
* **Wallets** can request credentials themselves (OpenID4VCI 1.0), and verifiers can use Presentation Exchange.
* **Registry:** no code changes.

Read [Upgrading from v2.1.0](/credentials/releases/v2.2.0#upgrading-from-v2-1-0) first.


**Released 22 December 2026** · Tagged `v2.2.0` · Registry and Credentials

::: card
[Registry v2.2.0](/registry/releases/v2.2.0)
:::

::: card
[Credentials v2.2.0](/credentials/releases/v2.2.0)
:::

## v2.1.0: Standards-based wallet interoperability

**Released 10 August 2026** · Tagged `v2.1.0` · Registry and Credentials

The first feature release since v2.0.2 (August 2024); every service was updated.

* **Wallets:** the new `oid4vc-service` speaks OpenID4VCI (pre-authorized code flow) and OpenID4VP (DCQL), so standards-based wallets work with no Sunbird-specific integration.
* **Formats and keys:** W3C VC Data Model 2.0; EC P-256 keys for ES256 on `jwt_vc_json`, `vc+sd-jwt` and `mso_mdoc` (experimental).
* **Status lists:** off by default, and they don't work in v2.1.0.
* **Security:** fixes for known CVEs.

::: card
[Credentials v2.1.0](/credentials/releases/v2.1.0)
:::

::: card
[Registry v2.1.0: latest Registry release](/registry/releases/v2.1.0)
:::

::: info
Older releases these pages don't cover (`v1.0.1`, the `v2.0.0` release candidates, `v2.0.1` and `v2.0.2`) have their notes on [GitHub](https://github.com/Sunbird-RC/sunbird-rc-core/releases).
:::

