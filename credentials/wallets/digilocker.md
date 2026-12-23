---
title: "DigiLocker"
description: "Legacy Registry add-on that serves Registry certificates to DigiLocker as a pull URI issuer. Not part of the current Credentials release."
---

# DigiLocker

Covers pulling Sunbird RC-issued certificates into the DigiLocker wallet.

::: warning Legacy: not part of the current Credentials release
This page describes the `digilocker-certificate-api` add-on: a separate service that answers DigiLocker's pull URI requests. As its configuration below shows (a Registry schema and an `osid` search filter), it looks up **Registry** entities and returns the certificate as a PDF; it is not one of the Credentials services (Identity, Credential Schema, Credential Issuance, OID4VC).

* **Image:** `ghcr.io/sunbird-rc/sunbird-rc-digilocker-certificate-api`, last listed at `v1.0.1` alongside Registry v2.1.0. It listens on port 8087.
* **Code:** not in `sunbird-rc-core` at v2.2.0. The full `sunbird-rc-core` Compose file still declares the service (with `DIGILOCKER_HMAC_AUTHKEY`, `DIGILOCKER_AUTH_KEYNAME: x-digilocker-hmac` and a Keycloak `admin-api` client secret) and mounts its mapping files from `services/digilocker-certificate-api/config/`, but that folder is no longer in the repository.
* **Not included** in this site's [Docker Compose](/registry/install/docker-compose#not-included) or Helm setups, and no gateway route for it ships: you route `/digilocker/` to it yourself.
* **Not tested** with Registry v2.1.0 or Credentials {{version:credentials}}.
:::

::: info
**Prerequisites**

* A [DigiLocker partner account](https://www.digilocker.gov.in/web/partners/)
* Familiarity with the [DigiLocker Issuer API spec](https://cf-media.api-setu.in/resources/DigiLocker-Issuer-APISpecification-v1-13.pdf)
:::

::: warning
DigiLocker has no sandbox: all testing happens against production. Be careful with changes in the partner portal.
:::

## Onboarding Sunbird RC in DigiLocker

:::: steps
::: step
### Add a Pull URI Request

Log in to the partner account → **Pull URI Request** section → **+ Add**.
:::

::: step
### Fill in the callback details

The VC pull URL, e.g. `https://<host>/digilocker/v1/digilocker/pullUriRequest`, and the HMAC key used to verify DigiLocker's request signatures. Then Next.
:::

::: step
### Define the user parameters

Which parameters get sent to your backend to fetch the VC: existing profile fields like Aadhaar, or custom parameters like a Certificate ID. Then Next.
:::

::: step
### Add the document type

Add the document type being fetched → Update.
:::

::: step
### Test and publish

Test via **Test Service**: a correct config returns the VC certificate. Then publish; only published configs are visible to users in the DigiLocker portal.
:::
::::

## Configure Sunbird RC to serve VCs to DigiLocker

Requires a JSON mapping file per document type:

```json
{
  "docType": {
    "schema": "Schema",
    "template": "html",
    "searchFilter": { "filters": { "osid": { "eq": "{{.certificate_id}}" } } }
  }
}
```

| Key            | Meaning                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------- |
| `docType`      | The document type configured in DigiLocker                                               |
| `schema`       | The schema the VC is fetched from                                                        |
| `template`     | The rendering template key                                                               |
| `searchFilter` | Search parameters (matching DigiLocker's Add New API step) used to locate the credential |

Sunbird RC fetches the credential as a PDF and returns an XML response to DigiLocker.

```json [Example: Pre-Matric Scholarship]
{
  "SACER": {
    "schema": "PreMatricScholarship",
    "template": "html",
    "searchFilter": { "filters": { "osid": { "eq": "{{.certificate_id}}" } } }
  }
}
```

