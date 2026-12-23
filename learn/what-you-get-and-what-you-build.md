---
title: "What you get and what you build"
description: "Where Sunbird RC fits, and what you'll still need to build or bring yourself."
---

# What you get and what you build

Where Sunbird RC fits, and what you'll still need to build or bring yourself.

## What you get

Two components, each made up of independently deployable microservices, used on their own or together, each with its own release line:

| Component | Services |
| --- | --- |
| **Registry** | Registry (core), Claims ([attestation](/help/terminology#attestation)), Notification, Metrics, Encryption, ID Gen |
| **Credentials** | Identity, [Credential Schema](/help/terminology#credential-schema), Credential Issuance, and the optional OID4VC service for [wallets](/help/terminology#wallet) ([OpenID4VCI](/help/terminology#openid4vci) and [OpenID4VP](/help/terminology#openid4vp); see the [wallets tested](/learn/standards-and-interoperability#wallets-tested)) |

Used together, the Registry signs credentials and creates [DIDs](/help/terminology#did) through the Credentials services ([Signature V2](/help/terminology#signature-v1-and-v2)). What each can do: [Core capabilities](/learn/core-capabilities).

## What you build or bring

| Sunbird RC is not… | What that means for you |
| --- | --- |
| **A wallet app** | No holder wallet ships with it; earlier wallet and verifier-app prototypes were removed. [Holders](/help/terminology#holder) use a third-party wallet that supports the OpenID4VCI and OpenID4VP profile Sunbird RC implements. |
| **A front end** | Everything is APIs. You build the portal or app your users see. |
| **An identity provider** | Sign-in runs through [Keycloak](/help/terminology#keycloak) by default; other OpenID Connect providers plug in through an interface (the bundled generic and Auth0 providers are experimental). |
| **A [consent](/help/terminology#consent) management platform** | The Registry's consent covers its own records: an owner approves which private fields an application can read. For credentials, the holder's wallet decides what to disclose. It doesn't manage consent for other systems. |
| **A blockchain or DID network** | No ledger and no DIDComm: a centrally operated service whose DIDs are `did:rcw` (resolved by your deployment) or `did:web` (resolvable by anyone over HTTPS). |
| **A hosted service** | You run it: Docker Compose on one server, or the Helm chart on Kubernetes, with your own databases, Vault (or another key store), backups and monitoring. See [Get started](/use/getting-started). |
| **A turnkey vertical solution** | No built-in student, national ID or health registry; each deployment defines its own schemas, workflows and attestation policies. |
