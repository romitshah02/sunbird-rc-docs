---
title: "FAQs"
---

# FAQs

## General

### Who is responsible for developing and maintaining Sunbird RC?

Sunbird RC is available under the MIT open-source license. All components included in Sunbird RC are developed as open-source and are freely accessible to anyone across the globe. The copyright is held by the International Institute of Information Technology, Bangalore (IIITB), on behalf of COSS, and the current maintainer is listed in the [sunbird-rc-core README](https://github.com/Sunbird-RC/sunbird-rc-core#maintainer).

### Can an entity self-host it? What support is available to facilitate the process?

Yes. Entities can host Sunbird RC themselves and keep full control of their data. Consulting and system integrator organizations can be engaged to help with installation, configuration, operation, monitoring and management. See [Get started](/use/getting-started).

### How can countries and organisations benefit from this?

It's MIT-licensed: use, change and redistribute it freely, and run it yourself at any scale. See [Overview](/learn/overview) for what it solves.

### Can we use only Verifiable Credentials component of Sunbird RC?

Yes. The Credentials services (identity, credential schema, credential issuance and the optional OID4VC service) run without the Registry. See [Issue credentials from your own system](/credentials/guides/issue-from-your-system).

### What makes Sunbird RC verifiable credentials secure and tamper-evident?

Each credential carries a digital signature made with the issuer's private key (Ed25519, RSA, or ES256 on P-256), which is held in HashiCorp Vault (or another key provider you configure) and is never returned by an API. Any change to the credential breaks the signature, and verifiers check it with the issuer's public key from its DID document. The QR code on a rendered credential links to its verify endpoint by default, or with `QR_TYPE=W3C_VC` contains the whole signed credential, encoded with MOSIP PixelPass. See [Standards and interoperability](/learn/standards-and-interoperability).

### Can the credentials issued by Sunbird RC be in multiple languages?

Yes. A credential is rendered (as HTML or PDF) from a template attached to its schema, and the template can be in any language. Organizations and countries can provide templates in the languages their citizens use.

### Are the credentials issued by Sunbird RC usable offline?

Partly. A credential can be held and presented offline. Verifying it needs the issuer's public key (from its DID document), and checking revocation needs the network: the issuer's [status list](/help/terminology#status-list) if it is turned on, otherwise verifying by id. A verifier that has cached the issuer's DID document and a status list can check offline, as of when the list was fetched.

### Does Sunbird RC support bulk issuance of credentials via file upload?

Not in the Registry or Credentials services themselves: they take one record or credential per request. A separate bulk issuance service (`sunbird-rc-bulk-issuance`) takes file uploads, but its code isn't in `sunbird-rc-core` and it isn't in the docs' setups. To load data you already hold, see [Use existing data stores](/registry/schemas/existing-data-stores).

### How long does it take to get a test instance of RC running?

If you already have the necessary schemas prepared, configuring RC should be a relatively quick process, possibly taking only a few hours. The docker compose file is readily accessible for this purpose.

The process of defining the schemas is similar to designing a database or entity-relationship model. It involves starting with identifying the entities and their relationships, determining the actions or flows that need to be supported, and ultimately specifying the fields for each entity.

### Do the private fields get stored as encrypted format?

Yes, if you turn encryption on. Encryption is off by default, and the encryption service is not in the [Docker Compose setup](/registry/install/docker-compose#not-included): run `encryption-service` (from the full `sunbird-rc-core` Compose file) and set `ENCRYPTION_ENABLED=true` for the registry to encrypt private fields through it. See [Security and privacy](/learn/security-and-privacy#registry).

### Is there a sandbox environment available for testing the Sunbird RC registry engine and API handshakes?

Yes, Sunbird RC provides sandboxes and demos for testing and getting familiar with the platform's capabilities.

One of them is the [education walkthrough](/learn/use-cases#education), which shows how Sunbird RC can be used in an education context. For complete examples you can run locally, see the [reference implementations](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations).

### How do we deploy Sunbird RC?

With Docker Compose, for development and production alike: see [Registry with Docker Compose](/registry/install/docker-compose) for the Registry (with the Credentials services as an option) and [Credentials with Docker Compose](/credentials/install/docker-compose) for the Credentials services on their own. Each has a production section. For production across several nodes, or at national scale, use [Kubernetes (Helm)](/use/kubernetes).

### How are the security and privacy concerns handled when working with verifiable identity?

Credentials are signed with the issuer's private key, which is held in HashiCorp Vault (by default) and never returned; holders prove control of a credential with their own wallet key when presenting it. Registry data is protected by authentication, roles and ownership, field-level privacy, consent and, optionally, encryption of private fields. See [Security and privacy](/learn/security-and-privacy), which also lists what stays your responsibility.

### How can I follow updates?

* **Releases:** watch the [sunbird-rc-core repository](https://github.com/Sunbird-RC/sunbird-rc-core) on GitHub, and see [What's new](/use/releases).
* **Community:** [GitHub Discussions](https://github.com/orgs/Sunbird-RC/discussions).
* **News:** Sunbird on [X (Twitter)](https://twitter.com/Sunbird_EkStep) and [LinkedIn](https://www.linkedin.com/company/sunbirdbuildingblocks/).

### How can I contribute?

Report bugs, suggest features, improve the docs or send code: see [Contributing](/community/contributing).

### How do I get started? Which services should I start, and which repository should I use?

1. Start with [Where to start](/learn/where-to-start), which gives a reading path for your role.
2. Read the [Registry architecture](/registry/architecture/high-level-architecture) and [Credentials architecture](/credentials/architecture/high-level-architecture).
3. Write down your requirements and the features you will use.
4. Run a setup from [Get started](/use/getting-started):
   * Credentials only: [Issue credentials from your own system](/credentials/guides/issue-from-your-system), which runs the Credentials services on their own with Docker Compose.
   * Registry and credentials: [Registry with Docker Compose](/registry/install/docker-compose), which starts both.
5. [Create your own schemas](/registry/schemas/creating-your-own-schemas) and [configure them](/registry/schemas/schema-configuration).
6. For complete examples on the current release, see the [reference implementations](https://github.com/Sunbird-RC/sunbird-rc-reference-implementations).
7. If you are still stuck, use the site search, or ask on [GitHub Discussions](https://github.com/orgs/Sunbird-RC/discussions).

### What is the difference between a credential schema and a registry schema?

**Credential schema**: a JSON Schema (draft 2019-09) wrapped in the W3C Credentials Community Group VC JSON Schema 2.0 envelope. It is created and managed with the Credential Schema service, and the Credential Issuance service uses it to validate the credential subject when issuing a verifiable credential.

**Registry schema**: a JSON Schema (draft-07), used by the registry service. It is responsible for:

1. Creating the APIs for an entity managed in the registry.
2. The registry's schema configuration, under the `_osConfig` key. See [Schema configuration](/registry/schemas/schema-configuration).

### What are the differences between registry release v1 and release v2?

The main change is how the Registry signs credentials: from v2 it can use the legacy signer (Signature V1) or the Credentials services (Signature V2), chosen with `signature_provider`. v2 also paginates the list-entity and search APIs, with a different response structure. See [What changed from v1 to v2](/use/upgrading#what-changed-from-v1-to-v2) for the full comparison, and the release notes for details.

## Registry

### Can an existing database, updated by a department's own processes, be the source for a live Sunbird RC registry?

Yes. The registry can be a master layer above the source databases, kept current by pushing approved changes to it through its APIs. What counts as an update, and when a change in a source becomes one, is for your programme's rules to decide. See [Use existing data stores](/registry/schemas/existing-data-stores).

### Can a spreadsheet or another database be a one-time source for a registry?

Yes, with a script that creates the records through the Registry APIs. See [Use existing data stores](/registry/schemas/existing-data-stores).

### Can we configure rules-based validation on data which comes into the registry either through API or data being input through a form?

Yes, since Sunbird RC supports defining a registry schema using a JSON Schema format, the properties can be defined with validations like mentioned here: [JSON Schema draft-07 validation](https://json-schema.org/draft-07/json-schema-validation).

### Is there a facility to easily create a form for inputting data into registry followed by approval process?

The current releases provide the APIs, including attestation (“approval”) workflows, and you build forms against them.

### Can schema be re-defined (i.e., adding some extra data fields or removing certain fields)? If Yes, how versioning is managed and what happens to existing requests with old schema.

No, it doesn't support versioning now. This needs to be handled manually outside Sunbird RC 2.

### Can validations be defined at field level, at the database level and also at the user interface level?

At field level, in the schema (JSON Schema types, patterns and enums), and unique fields with `uniqueIndexFields`. User-interface validation is in your own front end.

### Does bulk upload of facilities create schema automatically, if yes all that one can do while creating schema be achieved through bulk upload also?

No. Create the schema first, then load the data.

### What databases can be used for Registry?

The registry requires a main DB that is used as the main store for storing all data. The following DB providers can be used:

* **PostgreSQL** (`database_provider=SQLG`, the default) is the supported database. The Docker Compose setups run it, and the end-to-end tests use it.
* The other providers in the code are **experimental**: no release tests them, and some don't work as shipped.

| Provider | `database_provider` | State in Registry v2.1.0 |
| --- | --- | --- |
| Microsoft SQL Server, through Sqlg | `SQLG` with a `jdbc:sqlserver:` URL | Driver included, untested |
| Neo4j | `NEO4J` | Connects without authentication: the code passes no credentials |
| OrientDB (embedded) | `ORIENTDB` | Needs `orientdb.directory`, which `application.yml` doesn't set |
| Cassandra, through JanusGraph | `CASSANDRA` | Unlikely to start: it's configured for the `cql` backend, whose driver isn't in the build |
| TinkerGraph (in memory) | `TINKERGRAPH` | For unit tests only; data is lost on restart |

Sqlg itself supports other relational databases (such as MySQL, MariaDB, H2 and HSQLDB), but the registry build only includes the PostgreSQL and SQL Server drivers.

### The registry returns 401 on reading an entity, or `getaddrinfo ENOTFOUND keycloak`

A token's issuer must match the address the Registry knows Keycloak by (`OAUTH2_RESOURCES_0_URI`). See [401 Unauthorized with a valid token](/use/troubleshooting#_401-unauthorized-with-a-valid-token) and [`getaddrinfo ENOTFOUND keycloak`](/use/troubleshooting#getaddrinfo-enotfound-keycloak) in Troubleshooting.

### How can I create QR codes for credentials?

Attach a Handlebars template to the credential schema (the Credential Schema service's `/template` API), then fetch the credential with `Accept: text/html` or `Accept: application/pdf` and the template id. The rendered credential includes a QR code, encoded with MOSIP PixelPass: by default a link to the credential's verify endpoint, or the whole credential with `QR_TYPE=W3C_VC`. See [QR codes and rendering](/learn/standards-and-interoperability#qr-codes-and-rendering).

With the legacy signer (Signature V1), certificates are rendered by the separate certificate API service instead, from templates that use the `qrCode` Handlebars parameter.

## Ownership

### Can citizens sign in to view and update their own registry entry?

Yes. A schema's `ownershipAttributes` give each record an owner who can sign in, read and update it (see [Schema configuration](/registry/schemas/schema-configuration)). For registries that aren't about individuals, the owners can be institutional staff instead.

### Can we use single sign-on, or another authentication system?

Keycloak is the supported identity provider, and it can broker single sign-on with other identity providers (see [SSO with existing systems](/registry/identity/identity-providers#sso-with-existing-systems)). Other providers can be plugged in through the identity provider interface; the bundled generic and Auth0 providers are experimental. See [Identity providers](/registry/identity/identity-providers).

## Consent

### Is consent given individually or can be given to a group of individuals or entities?

Individually: a record's owner approves, through the identity provider, which of its private fields an application can read (see [Consent API](/registry/architecture/technical-specification#consent-api)). There's no group consent.

### Can consent be revoked or made time bound or limited to some number of times?

Only revoked by hand. Time- or count-limited consent would need a custom service.

## Attestation

### Can we have automatic verification and attestation through existing databases?

Yes, partly: an `AUTOMATED` policy has the Registry raise the claim itself when a record is created or changed, and an attestor plugin can check it against another system. You write that plugin, or the exchange with the other system. See [Attestation policies](/registry/schemas/schema-configuration#attestation-policies).

## Postgres

### What is Postgres used for?

These services use Postgres:

1. Keycloak: users, clients, realms and their settings.
2. Registry core: all data created under the schemas.
3. Claims: all data related to attestation flows (claims).
4. The Credentials services (identity, credential schema, credential issuance): DIDs, credential schemas and templates, and issued credentials.

The registry itself supports only PostgreSQL; other databases are experimental. See [What databases can be used for Registry?](#what-databases-can-be-used-for-registry)

## Keycloak

### How to setup keycloak with sunbird RC and what are the prerequisites needed?

Follow [Registry with Docker Compose](/registry/install/docker-compose), which starts Keycloak and sets it up. The Registry's Keycloak settings are the `sunbird_sso_*` settings of its `registry` service in [docker-compose.yml]({{repo-url}}/deploy/compose/registry/docker-compose.yml) (see [Environment variables](/registry/configure/environment-variables)).

### How to enable password based login in keycloak instead of otp based login?

The Sunbird RC Keycloak image adds a custom SPI and the `sunbird-rc` login theme for OTP-based login, and the `registry-frontend` client uses that theme. For password-based login, change the theme:

1. Log in to the Keycloak admin console.
2. Go to `Clients` > `registry-frontend`.
3. Select `keycloak` in the `Login Theme` option.
4. Save the changes.

The realm's browser flow is already `browser` in the Docker Compose setup. If yours was changed, set it back under `Authentication` > `Bindings` > `Browser Flow`.

### How to fix the `Role creation exception` error in registry logs?

The `admin-api` client needs the `manage-realm` role. See [`Role creation exception` in the Registry's logs](/use/troubleshooting#role-creation-exception-in-the-registry-s-logs).

## Identity service

### How to fix 'The database schema is not empty. Read more about how to baseline an existing production database' error?

This is Prisma error P3005. See [Prisma P3005: the database schema is not empty](/use/troubleshooting#prisma-p3005-the-database-schema-is-not-empty).
