---
layout: post
title: "Quantum Safe: a field reference"
permalink: /quantum-safe/field-reference/
description: "Understand attestation, authorization, signing and encryption, then check which CNSA profile each part of your system can use."
tags: [quantum-safe]
---

Cryptography is used for encryption and digital signing. It also supports authorization and attestation. Each serves a different purpose. Recent advances in AI are changing how researchers assess the strength of modern cryptography, and quantum computers are expected to become more capable by 2030.

Shor’s algorithm explains why we need post-quantum cryptography. A sufficiently powerful quantum computer could factor the numbers that protect RSA keys and solve the discrete logarithms that protect elliptic-curve keys. NIST’s October 2026 guidance scheduled deprecation of these schemes after 2030 to give operators time to migrate. When quantum hardware will be able to recover real keys remains uncertain. AI-assisted research has since prompted NIST to reassess that timeline. Review RSA-2048, P-256, X25519 key exchange and Ed25519 signatures now. As of December 4, public evidence has yet to show a practical AI attack that recovers properly generated keys for any of them.

[NIST transition guidance](https://csrc.nist.gov/pubs/ir/8547/final) [NIST’s December assessment](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)

## Encryption

Encryption turns readable data into ciphertext. Decryption recovers the original data using a key. There are two types of encryption.

**Symmetric encryption** uses the same secret key to encrypt and decrypt. It is fast enough to protect an entire disk, backup, or network session. AES has long been used for this work. If someone obtains the key, they can decrypt the data, so the key and its recovery copies need protection.

**Asymmetric encryption** uses a public key and a corresponding private key. Anyone can encrypt for a recipient using their public key. The recipient uses their private key to decrypt. Traditionally, encrypted email used RSA to encrypt a small symmetric key for each recipient. The symmetric key encrypted the message itself. Modern protocols can use ML-KEM to establish a shared secret from which they derive a symmetric key.

## Attestation

Attestation provides evidence about a device or software system that another party can verify. A traditional example is measured boot. A Trusted Platform Module (TPM) signs a report of boot measurements along with a fresh challenge from the verifier. The verifier checks the signature and the challenge, then compares the measurements with known values for an approved system.

## Digital signing

A digital signature lets a reader verify that the holder of a particular private key signed a particular set of bytes. The reader uses the corresponding public key to check the signature and needs a trusted way to associate that key with the signer. Software publishers have traditionally used RSA or ECDSA to sign releases so devices can check their origin and detect changes before installation. A signed release can be publicly readable.

**Certificates.** A digital certificate binds a public key to an identity, such as a website’s domain name. When you connect over HTTPS, your browser checks that the certificate covers the hostname, is within its validity period, and chains to a trusted certificate authority. The server proves it holds the matching private key during the TLS handshake. The certificate authenticates the server; the negotiated session keys encrypt the traffic.

## Authorization

Authorization determines which actions an account or device may take. Systems have traditionally used access control lists and roles for this purpose. For example, an SSH key can authenticate a developer to a Git server. The repository’s permissions determine whether that developer may fetch code, push a branch, or publish a release.

[IETF remote attestation architecture](https://www.rfc-editor.org/rfc/rfc9334.html) · [NIST key encapsulation standard](https://csrc.nist.gov/pubs/fips/203/final)

NIST publishes post-quantum standards and migration guidance. NSA defines two Commercial National Security Algorithm (CNSA) suites for US National Security Systems.

CNSA 1.0 is the classical suite: it pairs AES-256 encryption with public-key algorithms such as P-384 or RSA with keys of at least 3072 bits.

CNSA 2.0 retains AES-256 and specifies ML-KEM-1024 for post-quantum key establishment and ML-DSA-87 for general-purpose digital signatures.
[NSA suite definitions](https://www.nsa.gov/Resources/CNSA-Suite/)

## Migration policy

Choose CNSA 2.0 first. When a required peer cannot support it, use a documented CNSA 1.0 profile temporarily. This guide adopts those suites as a conservative baseline for other systems. If neither profile is available, move covered data to a verified alternative or defer the transfer. Prioritize records that must stay private for years: CNSA 1.0 key establishment remains vulnerable to future quantum attack.

## Choosing and checking a profile

| **Job** | **CNSA 2.0 target** | **CNSA 1.0 interim** |
| --- | --- | --- |
| Establish keys | ML-KEM-1024 | ECDH P-384, or permitted DH or RSA with at least 3072 bits |
| Sign and verify | ML-DSA-87 | ECDSA P-384, or RSA with at least 3072 bits |
| Encrypt data | AES-256 | AES-256 |
| General hashing | SHA-384 or SHA-512 | SHA-384 |

Use the mode, key handling and signature scheme specified for the protocol. For software and firmware signing, CNSA 2.0 also permits LMS and XMSS under NIST SP 800-208. Those are specialized stateful signatures.

[NSA advisory, appendix tables I and II](https://www.aha.org/system/files/media/file/2026/12/national-security-agency-cybersecurity-advisory-immediate-actions-to-push-toward-post-quantum-december-2026.pdf) · [NSA suite and transition information](https://www.nsa.gov/Resources/CNSA-Suite/)

### What a connection tells you

“AES-256” identifies the traffic cipher. Check the negotiated key exchange and the peer’s identity and signature separately.

### SSH and GitHub

Open a fresh session to a host you administer. Keep normal host-key checking on. Disabling connection sharing for this test forces a new handshake.

```sh
ssh -v -o ControlPath=none my-server true
```

Record the exchange, host key, login key and cipher. OpenSSH’s `mlkem768x25519-sha256` falls outside both profiles. For an interim route, verify P-384 exchange, AES-256 and permitted authentication and integrity parameters. Keep an admin session open while testing changes.

For GitHub, inspect `git remote get-url origin`. HTTPS uses TLS. For an SSH remote using command-line OpenSSH, preserve your identity options and test a real fetch path:

```sh
GIT_SSH_COMMAND='ssh -v -o ControlPath=none' git ls-remote origin HEAD
```

Repeat on the CI runner. Repository roles, token scopes and branch rules determine who may push. Test that a read-only account can fetch and is denied write access. If a hosted route cannot meet either profile, move covered traffic to a verified route.

[OpenSSH algorithm identifiers](https://www.openssh.org/pq.html) · [GitHub SSH rollout and scope](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh/)

### Web servers, APIs and Cloudflare

Find the TLS listener: often nginx for Python, Erlang/OTP for Phoenix, the deployed binary for Go, or the selected rustls provider for Rust. Prefer TLS 1.3. Where hybrid exchange is required, check for `SecP384r1MLKEM1024`; the interim ECDH curve is P-384. Check `TLS_AES_256_GCM_SHA384`, hostname, certificate chain and signatures separately. Test the default negotiation on a fresh connection.

For Cloudflare, test browser-to-edge first. Request uncached content and inspect a fresh edge-to-origin handshake in the origin logs. A direct origin probe shows only what the origin accepts.

[RFC 10024 hybrid groups](https://www.rfc-editor.org/rfc/rfc10024.html) · [CNSA 1.0 TLS profile](https://www.rfc-editor.org/rfc/rfc9151.html)

## Tunnels, mail and signatures

### VPNs and UniFi remote access

If the inbound VPN is unused, disable it while you have local admin access. Test the old profile from cellular. If you need it, inventory both gateways and record the handshake, peer authentication, traffic cipher and integrity settings. For IPsec, check both the IKE negotiation and the child security association that carries the traffic.

UniFi Teleport uses WireGuard. Standard WireGuard uses Curve25519 and ChaCha20-Poly1305. An extra pre-shared key or a Tailscale ML-KEM-768 exchange leaves other algorithms outside this policy. For a required route, select gateways that document the applicable CNSA profile, verify what both ends negotiate, then retire the old route. A subnet router ends the tunnel at the router: check the last hop separately.

[WireGuard protocol](https://www.wireguard.com/protocol/) · [Tailscale exchange](https://tailscale.com/blog/pqc-key-exchange) · [CNSA 1.0 IPsec profile](https://www.rfc-editor.org/rfc/rfc9206.html)

### Email and files sent with PGP or GPG

**Sending private mail.** In OpenPGP, each recipient usually gets a copy of the message key encrypted for them. Anyone who can recover one copy can read the message. In GnuPG, list keys and subkeys with `gpg --list-keys`. Look for the encryption subkey marked [E] for every recipient, including your own archive or recovery key. A classical recipient can expose the same message even when everyone else uses a hybrid key.

GnuPG’s `--require-pqc-encryption` option can accept ML-KEM-768. It does not enforce this guide’s parameter choices. Check each recipient’s complete encryption scheme, the AES key size and the recovery path. If any recipient falls outside both profiles, deliver the data through a verified alternative and use email for notification. Mail-server TLS protects individual hops; mailboxes may retain plaintext.

**Signing mail.** The [S] subkey signs. Check the signature on a test message, including its hash. Target ML-DSA-87 where sender and reader document support. An interim signing profile may use ECDSA P-384 with SHA-384. Authenticate replacement fingerprints and test the actual verifier. Apply the same checks to S/MIME certificates. A signed message can still be readable to anyone who obtains it.

[GnuPG encryption policy](https://www.gnupg.org/documentation/manuals/gnupg/Compliance-Options.html) · [OpenPGP message and signature formats](https://www.rfc-editor.org/rfc/rfc9580.html)

### Firmware, releases and roots of trust

For signed attestation evidence, check the device key, its certificate chain and any signed verifier result against the signing profile in the profile table. Check freshness and compare measurements to an approved build. Test that stale evidence and an unapproved build both fail release policy. Inventory every verifier from CI to the bootloader. A deployed device that trusts one immutable classical root may need replacement. For updatable devices, install support for the new root and signature profile while the old update path works. Test that a valid update installs and an invalid signature fails. Record when the old signing path can be retired.

## What can wait, and what to do next

### 1Password and everyday credentials

**The vault cipher is a lower priority.** 1Password documents AES-256 for vault contents and post-quantum TLS deployment. Its published design also describes RSA-based key sharing. The AES key size answers one question. To assess a particular account, ask which RSA key sizes, transport groups, and sharing and recovery mechanisms can unlock its data.

Keep devices patched and protect the Emergency Kit and existing secrets during review. Avoid plaintext exports. If a required path falls outside both profiles or the vendor cannot substantiate it, record that gap and select a verified system for new secrets covered by the policy. Test migration and recovery before moving existing records.

[1Password security design](https://1password.com/files/1Password-White-Paper.pdf) · [Post-quantum TLS coverage](https://1password.com/blog/post-quantum-tls-without-code-changes)

### Disks, backups and short-lived credentials

An encrypted disk or backup using AES-256 with a genuinely random key is a lower quantum priority when all ways to recover that key are equally well protected. Check escrow, cloud key management and every recovery recipient. An AES-encrypted archive whose key is wrapped with RSA still has a quantum-vulnerable opening. Migrate that envelope in a supported format and restore a test file before retiring old keys. Copies already held by someone else keep their original protection.

A short-lived token usually expires well before a future decryption attempt. The records it retrieved may stay sensitive for decades. Keep strong random passwords, phishing-resistant MFA, device patches and access revocation in place. For public content, confidentiality may matter little while authenticity still matters greatly. A public software update is the clearest example.

### What’s out, and why act now?

Retire DES, 3DES, RC4 and MD5 or SHA-1 signatures. This guide also excludes AES-128, standalone X25519 or P-256, Ed25519, RSA-2048 and ML-KEM-768 hybrids under its CNSA policy. An algorithm’s absence from these suites is distinct from a demonstrated break.

As of December 4, 2026, there is no public demonstration of a quantum computer recovering a well-generated production-strength RSA or elliptic-curve private key. Advanced AI has assisted cryptographic research and documented intrusions. A specific incident still needs evidence for attribution.

[NIST assessment](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) · [AI research](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) · [Documented campaign](https://www.anthropic.com/news/disrupting-AI-espionage)

### Write down one migration decision

**1. Name the asset.** “Payroll backup from the office to object storage; private for ten years.” List every network hop and every key that can open the stored copy.

**2. Record evidence.** Save the negotiated group from a fresh connection, the authentication method, the archive format and the recovery test result. Keep secrets out of the record.

**3. Give the exception an end date.** Record which client still needs classical fallback, who owns its upgrade, and when it will be tested again. Until then, limit access and retention or route sensitive transfers through a verified protected path.

**4. Close the loop.** Test the normal route and a restore with real clients. Remove the fallback once every required peer works. Document the profile achieved for each job. Matching algorithm names alone cannot establish product certification or authorization for national security use.

[NIST transition guidance](https://csrc.nist.gov/pubs/ir/8547/final) · [Series guide and NSA advisory link](https://bionic-coding.com/quantum-safe/)
