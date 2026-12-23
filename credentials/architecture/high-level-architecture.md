---
title: "Credentials architecture"
description: "The microservices behind Sunbird RC Credentials, and how identity, schema, issuance and verification flows work."
---

# Credentials architecture

The microservices behind Sunbird RC Credentials, and how identity, schema, issuance and verification flows work.

## Services

| Service | What it does |
| --- | --- |
| **Identity** | Creates and resolves [DIDs](/help/terminology#did), keeps private keys in HashiCorp [Vault](/help/terminology#vault) (or another key provider), and signs for [issuers](/help/terminology#issuer); it never returns them. Issuer DIDs are `did:rcw` (default, resolved only by this deployment) or `did:web` (resolvable by anyone). Credential, status list and schema ids look like DIDs but have no keys and, by default, no DID document |
| **Credential Schema** | Stores each [verifiable credential](/help/terminology#verifiable-credential)'s schema and its view templates |
| **Credential Issuance** | Validates a payload against its [credential schema](/help/terminology#credential-schema), builds the credential, and has Identity sign it: JSON-LD (`ldp_vc`, default), `jwt_vc_json`, `vc+sd-jwt` or `mso_mdoc` (experimental) |
| **OID4VC** (optional, v2.1.0+) | Exposes issuance and verification to standards-based [wallets](/help/terminology#wallet) over [OpenID4VCI](/help/terminology#openid4vci) and [OpenID4VP](/help/terminology#openid4vp); holds no keys or credentials, and delegates to the three services above. Keeps sessions in memory, or in Redis to run more than one replica. See [How the OID4VC service works](/credentials/wallets/wallet-integration#how-the-oid4vc-service-works) |

## Component diagram

```mermaid
flowchart TB
    Wallets["Wallets"]
    Systems["Your systems<br/>(private network)"]
    Gateway["Gateway<br/>(wallet routes only)"]
    subgraph Core["Credentials services"]
        OID4VC["OID4VC (optional)"]
        Issuance[Credential Issuance]
        Schema[Credential Schema]
        Identity[Identity]
    end
    subgraph Infra["Infrastructure"]
        Vault[HashiCorp Vault]
        Redis["Redis<br/>(optional)"]
        Database[(PostgreSQL)]
    end

    Wallets --> Gateway --> OID4VC
    Systems --> Issuance
    Systems --> Schema
    Systems --> Identity
    Systems -->|offers, presentation requests| OID4VC
    OID4VC --> Issuance
    OID4VC --> Schema
    OID4VC --> Identity
    OID4VC -.->|sessions, with more than one replica| Redis
    Issuance --> Identity
    Issuance --> Schema
    Schema -.->|schema DID documents, if resolvable ids are on| Identity
    Identity --> Vault
    Issuance --> Database
    Schema --> Database
    Identity --> Database

    classDef ingress fill:#fcd9d9,stroke:#c0504d,color:#1d1d1f
    classDef core fill:#dbe8f6,stroke:#4a7bab,color:#1d1d1f
    classDef aux fill:#ebe0f5,stroke:#8a63b0,color:#1d1d1f
    classDef db fill:#fbeaa5,stroke:#b8962e,color:#1d1d1f
    class Wallets,Systems,Gateway ingress
    class OID4VC,Issuance,Schema,Identity core
    class Vault,Redis aux
    class Database db
```

<DiagramKey keys="ingress: Callers and gateway, core: Credentials services, aux: Infrastructure, db: Database" />

Only the OID4VC service's wallet-facing routes are public, through the gateway. Your systems call the other APIs,
and OID4VC's offer and presentation-request endpoints, on a private network: the Credentials services have no
authentication of their own (see [Security and privacy](/learn/security-and-privacy#credentials)). The three
services keep their data in one PostgreSQL database, in their own tables or schemas.

## How it works

:::: tabs
== Direct API flow

Creating an issuer identity and a schema, then issuing and verifying a credential through the APIs.

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Calling System
    participant Identity as Identity Service
    participant Schema as Credential Schema
    participant Issuance as Credential Issuance Service
    participant Vault as HashiCorp Vault
    participant DB as Database

    loop Creating an Issuer Identity
        Caller->>+Identity: Create an Identity<br/>for the Issuer
        Identity->>Identity: Generate Public and Private Key<br/>for an identity
        Identity-->>Vault: Persist the Key Pair<br/>into the vault
        Identity-->>DB: Persist into the database
        Identity-->>-Caller: Returns a DID compliant<br/>Identity
        Note over Caller,Identity: The DID document contains<br/>Identity metadata with<br/>the associated public key
    end

    loop Creating a credential Schema and template for presentation
        Caller->>+Schema: Create Schema
        Schema->>Schema: Mint a did:schema id<br/>(no keys)
        Schema-->>DB: Persist Schema into Database
        Schema-->>-Caller: Return schema Identifier
        Caller->>+Schema: Add template to schema
        Schema-->>DB: Add Template to Schema
        Schema-->>-Caller: Return status
        Note over Caller,Schema: Credential Schema creation is mandatory for Credential Issuance.<br/>The payload for the credential is validated against the credential schema.<br/>The payload is transformed into the View Template.
    end

    loop Generating a Verifiable Credential
        Caller->>+Issuance: Request to Issue a credential
        Issuance-->>+Schema: Request to Retrieve associated credential schema
        Schema-->>-Issuance: Retrieve associated schema
        Issuance->>Issuance: Validate payload against Schema<br/>and convert to JSON-LD W3C-VC data model
        Issuance->>+Identity: Sign payload as the issuer DID
        Identity->>+Vault: Read issuer private key
        Vault->>-Identity: Private key
        Identity-->>-Issuance: Signed credential (proof added)
        Issuance-->>-Caller: Issue W3C compliant Verifiable Credentials
    end

    loop Verify a Sunbird-RC issued Verifiable Credential
        Caller->>+Issuance: Request to verify a Verifiable Credential
        Issuance->>+Identity: Request to retrieve the DID document for the issuer
        Identity-->>-Issuance: DID Document of the issuer including the public key
        Issuance->>Issuance: Validate the proof section of the VC<br/>using Issuer's public key
        Issuance->>Issuance: Check revocation and suspension: status list entry<br/>(if STATUS_LIST_ENABLED) and database state (verify by id)
        Issuance-->>-Caller: Respond with the Verification status
    end
```

== OID4VC / VP wallet flow

Creating an issuer identity and a schema, then wallet discovery, issuance (OpenID4VCI, pre-authorized code flow) and presentation (OpenID4VP, with DCQL).

```mermaid
sequenceDiagram
    autonumber
    actor Caller as Calling System<br/>(Issuer/Verifier)
    participant Wallet
    participant Identity as Identity Service
    participant Schema as Credential Schema
    participant Creds as Credentials Service
    participant OID4VC as OID4VC Service
    participant Vault as HashiCorp Vault
    participant Database@{ "type" : "database" }

    loop Creating an Issuer Identity
        Caller->>+Identity: Create an Identity<br/>for the Issuer
        Identity->>Identity: Generate Public and Private Key<br/>for an identity
        Identity-->>Vault: Persist the Key Pair<br/>into the vault
        Identity-->>Database: Persist into the database
        Identity-->>-Caller: Returns a DID compliant<br/>Identity
    end

    loop Creating a credential Schema with OID4VCI config
        Caller->>+Schema: Create Schema<br/>(formats, vct, display, mdoc config)
        Schema->>Schema: Mint a did:schema id<br/>(no keys)
        Schema-->>Database: Persist Schema + oid4vciConfig into Database
        Schema-->>-Caller: Return schema Identifier
    end
    Note over Caller,Schema: oid4vciConfig (formats, vct, mdoc docType/namespace,<br/>renderMethod) drives what OID4VC Service later<br/>publishes in its issuer metadata.

    Note over Caller,Database: OID4VCI: Credential Issuance
    Wallet->>+OID4VC: GET /.well-known/openid-credential-issuer
    OID4VC->>+Schema: Request OID4VCI-enabled<br/>schema configs
    Schema-->>-OID4VC: Return schema configs<br/>(formats, vct, display)
    OID4VC-->>-Wallet: credential_configurations_supported

    loop Generating a Verifiable Credential
        Caller->>+OID4VC: POST /oid4vc/offer<br/>(credential_configuration_id, claims)
        OID4VC->>+Schema: Resolve credential config<br/>by schemaId
        Schema-->>-OID4VC: Return config + issuer DID
        OID4VC->>OID4VC: Create offer session<br/>(pre-authorized_code)
        OID4VC-->>-Caller: credential_offer_uri / qr_data
        Caller-->>Wallet: Present offer QR / deep link
        Wallet->>+OID4VC: GET /oid4vc/offer/:id
        OID4VC-->>-Wallet: credential_offer<br/>(grants: pre-authorized_code)
        Wallet->>+OID4VC: POST /oid4vc/token<br/>(pre-authorized_code)
        OID4VC->>OID4VC: Validate + consume code,<br/>mint access_token + c_nonce
        OID4VC-->>-Wallet: access_token, c_nonce
        Wallet->>Wallet: Generate key pair,<br/>build proof-of-possession JWT (c_nonce)
        Wallet->>+OID4VC: POST /oid4vc/credential<br/>(access_token, proof.jwt)
        OID4VC->>OID4VC: Verify PoP proof + nonce
        OID4VC->>+Creds: Request to issue credential<br/>(claims, schemaId, format, holder key)
        Creds->>Creds: Validate payload against Schema
        Creds->>+Identity: Sign as the issuer DID<br/>(JSON-LD / JWT / SD-JWT / mdoc)
        Identity->>+Vault: Read issuer private key
        Vault->>-Identity: Private key
        Identity-->>-Creds: Signed credential<br/>(SD-JWT binds holder key via cnf)
        Creds-->>-OID4VC: Signed Verifiable Credential
        OID4VC-->>-Wallet: Issue W3C / SD-JWT / mdoc (experimental)<br/>Verifiable Credential + new c_nonce
    end
    Note over Wallet,OID4VC: POST /oid4vc/deferred exists, but in {{version:credentials}} credentials<br/>are always issued immediately, so wallets never need it.

    Note over Caller,Database: OID4VP: Credential Presentation
    loop Verify a Sunbird-RC issued Verifiable Credential
        Caller->>+OID4VC: POST /vp/request<br/>(dcql_query)
        opt OID4VP_SIGN_REQUEST=true and a VERIFIER_DID or did:web ISSUER_DID (off in the shipped setups)
            OID4VC->>Identity: Sign request object (JAR)<br/>with verifier DID
        end
        OID4VC->>OID4VC: Create VP transaction<br/>(nonce, state)
        OID4VC-->>-Caller: transaction_id, request_uri, qr_data
        Caller-->>Wallet: Present verification QR / deep link
        Wallet->>+OID4VC: GET /vp/request-object/:id
        OID4VC-->>-Wallet: Signed/unsigned request object<br/>(dcql_query)
        Wallet->>Wallet: Select matching credential(s),<br/>build vp_token + holder binding proof
        Wallet->>+OID4VC: POST /vp/response<br/>(vp_token, state)
        OID4VC->>OID4VC: Validate client_id/response_uri,<br/>holder signature, nonce, audience
        OID4VC->>+Creds: Verify each embedded credential
        Creds->>+Identity: Resolve Issuer DID Document<br/>/ public key
        Identity-->>-Creds: DID Document with public key
        Creds->>Creds: Validate proof against<br/>Issuer's public key
        Creds->>Creds: Check status list entry, if any
        Creds-->>-OID4VC: Verification checks result
        OID4VC->>OID4VC: Check holder binding
        OID4VC->>OID4VC: Evaluate DCQL match,<br/>store verified result
        OID4VC-->>-Wallet: status: ok
        Caller->>+OID4VC: GET /vp/status/:id
        OID4VC-->>-Caller: Verification status + disclosed claims
    end
```
::::

