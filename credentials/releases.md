---
title: "Credentials releases"
---

# Credentials releases

Release history for the Credentials services: Identity, Credential Schema, Credential Issuance and (from v2.1.0) OID4VC.

Registry and Credentials are both released from the `sunbird-rc-core` repository, with the same version. Use a Credentials
release with the Registry release it is listed with:

{{version-compatibility}}

## v2.2.0: Status lists, key providers and OpenID4VCI 1.0

Status lists work, with suspension. Signing keys can be kept in other key stores. Wallets can request credentials
themselves.

*2026-12-22 · Registry and Credentials*

::: card
[v2.2.0: latest release](/credentials/releases/v2.2.0)
:::

---

## v2.1.0: Standards-based wallet interoperability

*2026-08-10 · new release, improvements*

::: card
[v2.1.0](/credentials/releases/v2.1.0)
:::

The first feature-bearing release in roughly two years. A new `oid4vc-service` makes the platform speak **OpenID4VCI** for issuance (pre-authorized code flow) and **OpenID4VP** for presentation (DCQL queries), so a wallet that supports that profile can receive a credential from a Sunbird RC deployment and present it back to a Sunbird RC verifier without a Sunbird-specific SDK. Four credential formats are supported end-to-end (`mso_mdoc` is experimental), and W3C VC Data Model 2.0 lands alongside the existing 1.1 support.

---

## v2.0.3: Security and stability

*2026-07-07 · fixes*

::: card
[v2.0.3](/credentials/releases/v2.0.3)
:::

The platform-wide maintenance release, as it applied to the Credentials stack: Node dependency remediation across the Credential, Credential Schema and Identity services, the same hardened image baseline, and the repository-wide secrets cleanup.

---

## v2.0.0: Initial Credentials services release

*2024-05-17 · improvements*

::: card
[v2.0.0](/credentials/releases/v2.0.0)
:::

The first release of the three-service Credentials stack (Identity, Credential Schema and Credential Issuance), which the Registry can sign through (Signature V2) instead of its older signer (Signature V1).

---

## Other releases

`v2.0.2` and `v2.0.1` aren't covered here: see their notes on [GitHub](https://github.com/Sunbird-RC/sunbird-rc-core/releases).

## Artifacts

All images are on GHCR. Pin an explicit tag rather than `latest`.

| Artifact                  | Image                                               |
| ------------------------- | --------------------------------------------------- |
| Identity Service          | `ghcr.io/sunbird-rc/sunbird-rc-identity-service`    |
| Credential Schema Service | `ghcr.io/sunbird-rc/sunbird-rc-credential-schema`   |
| Credential Service        | `ghcr.io/sunbird-rc/sunbird-rc-credentials-service` |
| OID4VC Service (v2.1.0+)  | `ghcr.io/sunbird-rc/sunbird-rc-oid4vc-service`      |
