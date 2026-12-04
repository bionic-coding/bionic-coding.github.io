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

## Dream Machine remote access — primary-source check, 2026-12-03

The [[research/sources/unifi-gateway-post-quantum-key-exchange-audit]] is a preserved secondary report. Its blanket negative and its port-forwarding requirement exceed the evidence. This check concerns the original UDM. No live gateway, private configuration or firmware image was inspected.

- **Native VPN and management.** Ubiquiti identifies WireGuard as the basis for Teleport and Site Magic. Neither source documents an extra hybrid exchange, or says whether either feature sets a PSK. The reviewed UDM material yielded no documented native ML-KEM VPN setting. Local SSH, HTTPS and the console-to-cloud connection each have their own handshake. Their negotiated algorithms remain unverified. Ubiquiti lists firmware 6.0.19 for the original UDM. The cited package report concerns a Pro Max on 5.1.31. It cannot establish the original model’s package versions or runtime behavior. [Teleport](https://help.ui.com/hc/en-us/articles/5246403561495-UniFi-Gateway-Teleport-VPN) · [Site Magic](https://ui.com/trust-center) · [Original UDM downloads](https://www.ui.com/download/software/udm)
- **WireGuard PSK availability.** Ubiquiti documents the optional field for imported VPN client profiles. The original server-side test in go-unifi issue 79 was on a **UCG-Fiber, UniFi Network 10.6.101, UniFi OS 5.1.132**. The reporter observed a per-client checkbox, API readback, and a successful handshake with matching keys. The provider describes the value as cleartext. Readback establishes that the controller can recover the secret. The evidence presented does not establish its on-disk encoding on a UDM. [UniFi client profile](https://help.ui.com/hc/en-us/articles/16357883221015-UniFi-Gateway-WireGuard-VPN-Client) · [Original test](https://github.com/ubiquiti-community/go-unifi/issues/79) · [Provider schema](https://github.com/ubiquiti-community/terraform-provider-unifi/blob/main/docs/resources/wireguard_peer.md)
- **Consequences of disclosure.** Standard WireGuard mixes its optional 256-bit secret with Curve25519 handshake secrets. A static PSK leak removes that extra protection for past sessions using it. Recovering their traffic keys still requires breaking or obtaining the relevant classical secrets. The December 2 mailing-list post is genuine. Donenfeld discusses investigating a future protocol and using an external key exchange today. [Protocol](https://www.wireguard.com/protocol/) · [Original mailing-list message](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)
- **Tailscale changes the practical answer.** Its December 2 stable v1.106.3 changelog and December 3 announcement document ephemeral ML-KEM-768 alongside WireGuard between compatible updated Tailscale peers, with classical fallback for an older peer. For a home server, install Tailscale on both endpoints and use the server’s tailnet address. Manual inbound port forwarding is generally unnecessary. A subnet router ends the encrypted tunnel at the router. Stock Teleport and SSH authentication do not gain these properties. This is vendor-documented behavior, not a measured session here. [Tailscale announcement](https://tailscale.com/blog/pqc-key-exchange) · [Changelog](https://tailscale.com/changelog) · [Firewall behavior](https://tailscale.com/docs/reference/faq/firewall-ports) · [Subnet routers](https://tailscale.com/docs/features/subnet-routers)
- **Other implementations.** strongSwan 6.0 documents hybrid IKEv2 proposals. OpenVPN’s cited instructions concern Access Server and verify the negotiated control-channel group in the log. OpenSSH documents hybrid transport to an SSH endpoint. These establish alternatives with capable peers, not the versions or capabilities of the UDM’s own services. [strongSwan release](https://strongswan.org/blog/2024/12/03/strongswan-6.0.0-released.html) · [OpenVPN Access Server](https://openvpn.net/as-docs/v3/tutorials/tutorial--post-quantum-cryptography/) · [OpenSSH](https://www.openssh.org/pq.html)
- **Routing and checks.** UniFi documents kill-switch behavior for matched traffic when the selected interface goes down. With it off, traffic falls through to the next route or default interface. That interface need not be the ISP. Administrative disable remains unverified. UniFi lists traffic encryption and DH group separately for IPsec. Plain human-readable `wg show` can indicate a configured PSK for a visible peer and report the last handshake. It cannot show how that secret was established. No raw output or secrets are needed. [Policy routing](https://help.ui.com/hc/en-us/articles/12566175125783-UniFi-Gateway-Policy-Based-Routing) · [UniFi IPsec](https://help.ui.com/hc/en-us/articles/7983431932439-UniFi-Gateway-Site-to-Site-IPsec-VPN-with-Third-Party-Gateways-Advanced) · [WireGuard display implementation](https://git.zx2c4.com/wireguard-tools/tree/src/show.c)

## Where the sources differ

- **Parameter level.** The advisory's CNSA 2.0 table requires ML-KEM-1024 and ML-DSA-87. Both guides recommend ML-KEM-768 hybrids for commercial systems and present CNSA 2.0 as the stricter target for US National Security Systems. This is a scope difference that the guides state themselves, not a contradiction.
- **Merkle Tree Certificates draft revision.** The draft says "the IETF PLANTS draft is at -08". The revision cites "draft revision 09, December 2, 2026". The revision is the later text.

## Open questions

- The UniFi audit says it "could not confirm" RFC 10024 against the RFC Editor. The NSA advisory cites RFC 10024 by number for hybrid TLS key agreement, which supports the number but not the audit's "August 2026" date.
- The UniFi audit lists twelve checks that only a gateway owner can run; none has been run and recorded here.
- Neither guide's version, date, and RFC claims are checked against primary sources in this wiki. The revision lists 19 references that could be ingested.
- The advisory arrived as a PDF with no publisher URL.
