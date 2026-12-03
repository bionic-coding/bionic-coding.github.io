---
title: "Post-quantum cryptography migration — what the NSA advisory asks for and what developers can do now"
slug: post-quantum-cryptography-migration
type: concepts
tags: [post-quantum, cryptography, tls, ssh, pki, cnsa-2-0, security]
sources: [nsa-immediate-actions-push-toward-post-quantum, post-quantum-crypto-final-developer-guide, post-quantum-crypto-practical-guide-for-developers, unifi-gateway-post-quantum-key-exchange-audit]
last_reviewed: 2026-12-03
---

# Post-quantum cryptography migration

Stub opened on 2026-12-03 from three inbox items; a fourth source, the UniFi audit, was added the same day. It records what each source says. It holds no independent verification of the two guides' version numbers, dates, or RFC numbers.

## What the NSA advisory says

Source: [[research/sources/nsa-immediate-actions-push-toward-post-quantum]] (PP-26-4956, December 2026, Ver 1.0).

The advisory lists six actions, "ordered to emphasize quick wins with the broadest reach first":

1. Inventory where cryptography is currently used.
2. Move TLS services to TLS 1.3 with approved crypto profiles.
3. Stand up PQC Certificate Authorities and roots of trust.
4. Replace or reconfigure certificates, PKI, and code signing.
5. Update and upgrade software and firmware to enable PQC.
6. Triage non-upgradable systems and add live detection for residual weak cryptography.

- Scope: "When noting PQC throughout, CNSA 2.0 is the guidance specific for NSS." The advisory ties the work to Executive Order 14412.
- Hybrid key exchange: "If needing a hybrid key exchange, configure according to IETF RFC 10024 specifications."
- After an upgrade: "configure the product to exclusively use the approved cryptography profile. Do not leave non-PQC defaults in place."
- CNSA 2.0 parameters (Table I): AES with 256-bit keys, ML-KEM-1024, ML-DSA-87, SHA-384 or SHA-512; LMS and XMSS for signing firmware and software.
- CNSA 1.0 (Table II) is the stated interim for systems that cannot move yet: ECDH and ECDSA on P-384, SHA-384, and a 3072-bit minimum for DH and RSA.

## What the two developer guides say

Sources: [[research/sources/post-quantum-crypto-practical-guide-for-developers]] (the original draft, bylined Mark Madsen) and [[research/sources/post-quantum-crypto-final-developer-guide]] (the longer revision, which cites the draft as its reference 19). Both are dated 2026-12-03 and both interpret the advisory for commercial software.

- Both recommend hybrid key exchange now: `X25519MLKEM768` in TLS 1.3 and `mlkem768x25519-sha256` in SSH.
- Both say to keep classical public website certificates and to track Merkle Tree Certificates for public post-quantum authentication.
- The draft names minimum versions: OpenSSL 3.5, OpenSSH 9.9 (10.0 makes ML-KEM the default), and others in its section 1.
- The revision adds the limit the draft states less directly: "Hybrid key establishment is not the same as fully post-quantum security."
- The revision states its own verification limit: "The code/configuration examples are illustrative and have not been executed against live deployments."

## What the UniFi audit says

Source: [[research/sources/unifi-gateway-post-quantum-key-exchange-audit]] (a research report dated 2026-12-03; secondary, with its own "cannot verify" list).

- Headline: "No remote-access, tunnel or management feature on a current UniFi gateway offers a verifiable post-quantum or hybrid key exchange today."
- The one control inside UniFi is the optional per-peer WireGuard pre-shared key, on both the WireGuard server and the WireGuard client. The report calls it "a symmetric add-on and not a post-quantum key exchange".
- Limits of that key, per the report: it gives no forward secrecy if the key later leaks, and "the controller stores and returns it in clear text".
- Teleport and Site Magic use WireGuard. Whether either sets a pre-shared key is "cannot verify"; the report's check is `wg show` during a live session.
- Shipped package versions rest on one community post (UniFi OS 5.1.31: OpenSSH 8.4p1, OpenSSL 1.1.1w), which the report marks "community-reported, unverified".
- Ubiquiti has published no post-quantum statement or roadmap that the report could find.
- A hybrid key exchange today needs a host behind the gateway: strongSwan 6.x, OpenVPN 2.7 on OpenSSL 3.5, or an OpenSSH 10.x jump host.
- Kill Switch is a toggle on each Policy-Based Route. Whether it holds when an administrator disables the VPN client is "cannot verify".

## Where the sources differ

- **Parameter level.** The advisory's CNSA 2.0 table requires ML-KEM-1024 and ML-DSA-87. Both guides recommend ML-KEM-768 hybrids for commercial systems and present CNSA 2.0 as the stricter target for US National Security Systems. This is a scope difference that the guides state themselves, not a contradiction.
- **Merkle Tree Certificates draft revision.** The draft says "the IETF PLANTS draft is at -08". The revision cites "draft revision 09, December 2, 2026". The revision is the later text.

## Open questions

- The UniFi audit says it "could not confirm" RFC 10024 against the RFC Editor. The NSA advisory cites RFC 10024 by number for hybrid TLS key agreement, which supports the number but not the audit's "August 2026" date.
- The UniFi audit lists twelve checks that only a gateway owner can run; none has been run and recorded here.
- Neither guide's version, date, and RFC claims are checked against primary sources in this wiki. The revision lists 19 references that could be ingested.
- The advisory arrived as a PDF with no publisher URL.
