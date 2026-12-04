---
layout: post
title: "Quantum Safe · VPN access on the UniFi Dream Machine"
description: "UniFi remote access depends on the tunnel protocol, the gateway and client, and the routes available to each peer."
tags: [quantum-safe]
series_part: 7
permalink: /quantum-safe/unifi/
---

A remote-access VPN authenticates a peer and encrypts traffic between the client and the tunnel endpoint. UniFi firewall and routing rules determine which home systems the peer can reach. If the tunnel ends at the gateway, connections from there to a home server have their own protection.

## Teleport and WireGuard

Ubiquiti documents Teleport as a WireGuard service. Standard WireGuard uses Curve25519 for key agreement and ChaCha20-Poly1305 for traffic. An optional pre-shared key changes the secrets used in the handshake but leaves those algorithms in place. The reviewed documentation for the original Dream Machine does not establish a CNSA profile for Teleport. Tailscale’s ML-KEM-768 exchange between compatible peers also falls outside this series’ target. [UniFi Teleport](https://help.ui.com/hc/en-us/articles/5246403561495-UniFi-Gateway-Teleport-VPN) · [WireGuard protocol](https://www.wireguard.com/protocol/) · [Tailscale key exchange](https://tailscale.com/blog/pqc-key-exchange)

## Remote access and interim configurations

For an unused inbound service, open **UniFi Network → Settings → VPN** from home Wi-Fi. Disable the specific server or Teleport service and test the old profile over cellular while you still have local administrative access. Identify outbound clients and site-to-site links separately. [UniFi VPN roles](https://help.ui.com/hc/en-us/articles/7951513517079-UniFi-Gateway-Introduction-to-VPNs)

If access is required for covered data, choose endpoints that document the applicable CNSA configuration. For an interim IPsec route, check the IKE key agreement and peer authentication, then inspect the child security association that actually encrypts the traffic. The CNSA 1.0 IPsec profile specifies interoperable combinations, including P-384 and AES-256-GCM. A gateway screen showing only “AES-256” leaves the other parameters unknown. [CNSA IPsec profile](https://www.rfc-editor.org/rfc/rfc9206.html)

Test the replacement from an external network and confirm which devices it can reach before retiring the old profile. If neither endpoint pair can meet the policy, defer the covered transfer or use a verified alternative. Record the gateway model, firmware, client version and negotiated settings so the next upgrade can be checked against them.

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
