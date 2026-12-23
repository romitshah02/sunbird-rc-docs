---
title: "Glossary"
description: "The terms used in the Sunbird RC docs: registries, verifiable credentials, identifiers, standards and the services that implement them."
---

# Glossary

The terms used across these docs, A to Z. Pages link the first mention of a term here; each entry links on to the page that covers it in depth.

## A

### Actor {#actor}
A person, organisation or thing that has been identified and takes part in transactions: a student, a teacher, a school. Also called the subject when a record or credential is about it.

### Assertion {#assertion}
The act of verifying a claim.

### Attestation {#attestation}
Checking and approving data in a record, signed digitally by an authorised person or organisation (whose own identity is typically held in another registry). In the Registry, attestation policies define who attests what, and the Claims service tracks each request. See [Attestation policies](/registry/schemas/attestation-policies).

### Audit {#audit}
A record of who read or changed what, and when. The Registry keeps one for each entity type that has an audit schema (see [Security and privacy](/learn/security-and-privacy#registry)).

## C

### Claim {#claim}
A statement made by or about an actor that can be verified. In the Registry, a claim is a request to have part of a record attested.

### Consent {#consent}
An actor's approval for another person or system to see their data for a purpose. In the Registry, a record's owner approves which of its private fields an application can read.

### Credential {#credential}
A digital record of a qualification, achievement, fact or right, issued to an actor so they can prove it. When it is signed so that anyone can check it, it is a [verifiable credential](#verifiable-credential).

### Credential format {#credential-format}
How a verifiable credential is encoded and signed. Sunbird RC issues `ldp_vc` (JSON-LD with an embedded proof), `jwt_vc_json` (a signed JWT) and `dc+sd-jwt` (an SD-JWT, for [selective disclosure](#selective-disclosure)); `mso_mdoc` is experimental. See [Standards and interoperability](/learn/standards-and-interoperability#formats-and-proofs).

### Credential schema {#credential-schema}
The definition of what a kind of credential contains: a JSON Schema for its subject, with a version and a status. Kept by the Credential Schema service.

## D

### Data model {#data-model}
The shape of a verifiable credential set by the W3C Verifiable Credentials Data Model. Sunbird RC accepts versions 1.1 and 2.0.

### DCQL {#dcql}
Digital Credentials Query Language: how a verifier says, in an [OpenID4VP](#openid4vp) request, which credentials and claims it needs.

### DID {#did}
Decentralized identifier: an identifier such as `did:web:example.org:...` that resolves to a DID document holding public keys. Sunbird RC creates DIDs for issuers (`did:rcw`, resolved by the deployment itself, and `did:web`, resolvable by anyone). See [DID and key generation](/credentials/architecture/technical-specification#did-and-key-generation).

### Discovery {#discovery}
Finding entries in a registry through search, subject to each field's visibility.

## E

### Entity {#entity}
A kind of record a registry holds, such as Student or School, defined by a [schema](#schema). Each entity record has an id (`osid`) and, if it has an owner, an `osOwner`.

## H

### Holder {#holder}
The person or organisation that holds a credential and presents it: a student, an employee, a citizen. Usually also its subject.

## I

### Issuer {#issuer}
The organisation that signs and issues a credential, vouching for what it says: a government issuing an ID, a university issuing a degree. Identified by its [DID](#did).

## K

### Keycloak {#keycloak}
The open-source identity and access manager that signs users in and issues access tokens for the Registry. Other OpenID Connect providers can be plugged in. See [Identity providers](/registry/identity/identity-providers).

## O

### OID4VC service {#oid4vc-service}
The optional Sunbird RC service that implements [OpenID4VCI](#openid4vci) and [OpenID4VP](#openid4vp), so standard wallets can receive and present credentials. See [Wallet integration](/credentials/wallets/wallet-integration).

### OpenID4VCI {#openid4vci}
OpenID for Verifiable Credential Issuance: the protocol a wallet uses to receive a credential from an issuer. Sunbird RC supports its pre-authorized code and authorization code flows.

### OpenID4VP {#openid4vp}
OpenID for Verifiable Presentations: the protocol a verifier uses to ask a wallet for credentials, and the wallet to present them.

### Owner {#owner}
The actor a registry record belongs to, who can sign in and read or update it. Set by the schema's ownership attributes.

## P

### Presentation {#presentation}
What a holder sends a verifier: one or more credentials, or parts of them, usually signed by the holder to prove they hold them.

### Proof {#proof}
The signature and its details (who signed, when, with which key) that make a credential verifiable.

## R

### Registration {#registration}
Enrolling an actor into a registry, by an administrator, by invitation, or by the actor themselves.

### Registry {#registry}
A system that acts as a single source of truth for a set of actors: it holds their attributes in an attested and audited way, lets owners see and update their own records, and shares data with their consent. Sunbird RC's Registry component builds one from a [schema](#schema). See [Registries explained](/learn/registries).

### Revocation {#revocation}
Permanently withdrawing a credential so that it no longer verifies; suspension withdraws it until it is reinstated. A revoked credential is reported as revoked when verified by id through the issuing deployment, or by any verifier that checks its [status list](#status-list). See [Revocation and status](/learn/standards-and-interoperability#revocation-and-status).

## S

### Schema {#schema}
A machine-readable definition of data. In the Registry, a JSON Schema per entity, with Sunbird RC's `_osConfig` settings for privacy, ownership and attestation. See [Create your own schemas](/registry/schemas/creating-your-own-schemas).

### Selective disclosure {#selective-disclosure}
Presenting only some of a credential's claims, for example a date of birth but not an address. The `dc+sd-jwt` format supports it, and `mso_mdoc` (experimental).

### Signature V1 and V2 {#signature-v1-and-v2}
The two ways the Registry signs credentials from its records. V2 uses the Credentials services and DIDs; V1, the older certificate signer, is legacy but still the Registry's default setting.

### Status list {#status-list}
A published list, one position per credential, that lets anyone check whether a credential was revoked or suspended. Sunbird RC publishes W3C Bitstring Status Lists and IETF Token Status Lists when [status lists are turned on](/credentials/architecture/technical-specification#status-lists).

### Subject {#subject}
The actor a record or credential is about: a student, a child, a citizen.

### System of record {#system-of-record}
The primary system for a set of transactions, with its workflows and user interfaces. The identities of the actors in it may be linked to a registry.

## V

### Vault {#vault}
HashiCorp Vault, which by default keeps issuers' private keys for the Credentials services. The Identity service reads a key from it to sign (or has Vault Transit sign, if so configured); no API ever returns a private key.

### Verifiable credential {#verifiable-credential}
A [credential](#credential) signed by its [issuer](#issuer), so a verifier can check who issued it and that it hasn't been changed. Anyone can, when the issuer has a `did:web` DID; with Sunbird RC's default `did:rcw`, the check goes through the issuer's deployment. See [Verifiable credentials explained](/learn/verifiable-credentials).

### Verifier {#verifier}
The person or organisation that checks a credential: an employer, an exam board, a service.

## W

### Wallet {#wallet}
An app that holds a person's credentials and presents them. Standards-based wallets receive credentials through [OpenID4VCI](#openid4vci) and present them through [OpenID4VP](#openid4vp).
