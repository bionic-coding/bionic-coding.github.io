---
layout: post
title: "Quantum Safe"
permalink: /quantum-safe/
description: "A guide to encryption, signatures, attestation and authorization during the transition from classical to post-quantum cryptography."
tags: [quantum-safe]
---

Cryptography is used for encryption and digital signing. It also supports authorization and attestation. The distinction matters during a migration. A backup can already use AES-256 to encrypt every file while a single RSA key still controls access to the entire archive.

## What cryptography does

**Encryption** keeps data confidential. Symmetric encryption uses the same secret key to encrypt and decrypt. It is efficient enough for files, disks and network traffic. Asymmetric encryption uses a public key and a matching private key. Encrypted email has traditionally combined the two: the sender encrypts the message with a symmetric key, then encrypts that key for each recipient. Modern protocols can use ML-KEM to establish a shared secret from which they derive an encryption key. Every recipient and recovery key matters. [NIST key establishment standard](https://csrc.nist.gov/pubs/fips/203/final)

**Digital signing** lets a verifier use a public key to check who signed a particular set of bytes, provided the verifier trusts the association between the key and its owner. Software publishers have traditionally signed updates with RSA or ECDSA. A public firmware image can be readable by everyone and installable only with a valid publisher signature.

**Attestation** provides evidence about a device or system. In measured boot, for example, a Trusted Platform Module signs a report containing boot measurements and a challenge supplied by the verifier. The verifier checks the signature, the freshness of the report and whether the measurements match an approved build. During migration, the device signing key, its trust chain and the verifier all need support for the new signature scheme. [IETF remote attestation architecture](https://www.rfc-editor.org/rfc/rfc9334.html)

**Authorization** determines which actions an account or device may take. An SSH key can authenticate a developer to GitHub. Repository permissions determine whether that developer may read code, push a branch or publish a release. A stronger login signature leaves those permissions intact.

## Why the transition is underway

Shor’s algorithm would allow a sufficiently capable quantum computer to factor an RSA modulus or solve the discrete logarithm behind an elliptic-curve key. A recorded session can therefore matter today if its contents must stay private for years. For signatures, a different deadline matters: a device may still trust the same firmware publisher key a decade after it ships.

NIST’s October 2026 guidance scheduled deprecation of quantum-vulnerable schemes after 2030. That date is a migration milestone. The arrival date of hardware capable of recovering real keys is uncertain. In December, NIST said advances in AI-assisted analysis warranted reassessing the timeline. As of December 4, public evidence has yet to establish practical AI recovery of properly generated RSA-2048, P-256, X25519 or Ed25519 private keys. [NIST transition guidance](https://csrc.nist.gov/pubs/ir/8547/final) · [NIST’s December assessment](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)

## Migration policy

NIST publishes algorithm standards and migration guidance. NSA defines the Commercial National Security Algorithm suites for US National Security Systems. This series adopts those suites as a conservative baseline for other systems. **CNSA 2.0 is the target. CNSA 1.0 is a temporary classical fallback** where a required device or peer cannot implement the target. [NSA CNSA guidance](https://www.nsa.gov/Resources/CNSA-Suite/)

| Job | CNSA 2.0 target | CNSA 1.0 interim |
| --- | --- | --- |
| Establish a shared key | ML-KEM-1024 | ECDH P-384, or permitted finite-field DH or RSA with at least 3072 bits |
| Sign and verify | ML-DSA-87. LMS and XMSS are also permitted for software and firmware signing under SP 800-208. | ECDSA P-384, or permitted RSA signatures with at least 3072-bit keys |
| Encrypt data | AES-256 in the mode specified for the application | AES-256 in the applicable profile |
| General-purpose hashing | SHA-384 or SHA-512 | SHA-384 |

Apply the profile to each job. A TLS listener can use ML-KEM-1024 for key establishment while a classical certificate still authenticates the server. A vault can use AES-256 while its sharing or recovery mechanism wraps keys with RSA. For signed email, check the signing subkey and the recipient encryption subkeys separately. A single algorithm name cannot establish compliance for the product or the whole connection. [NSA advisory and algorithm tables](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf)

**What to retire.** DES, 3DES, RC4, and MD5 or SHA-1 signatures have classical security or deprecation concerns. Other widely deployed choices, including AES-128, RSA-2048, standalone X25519 or P-256, Ed25519, and ML-KEM-768 hybrids, fall outside this series’ profiles. Record those separately so a policy mismatch is distinguishable from a known practical break.

**What to record.** Start with one transfer. List the endpoints, how long its contents must stay private, the negotiated group and cipher, and the keys used for authentication. Repeat for each proxy hop and for any stored copy. Where only CNSA 1.0 is available, record who owns the upgrade and when it will be tested. Where neither profile is available, use a verified alternative for covered data or defer the transfer. Restrict access to legacy systems pending replacement.

## Platform walkthroughs

{% assign parts = site.tags['quantum-safe'] | where_exp: 'item', 'item.series_part' | sort: 'series_part' %}
<ol>
{% for part in parts %}<li><a href="{{ part.url | relative_url }}">{{ part.title | remove_first: 'Quantum Safe · ' }}</a></li>
{% endfor %}</ol>
