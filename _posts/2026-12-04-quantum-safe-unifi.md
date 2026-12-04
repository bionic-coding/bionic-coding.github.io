---
layout: post
title: "Should you turn off your Dream Machine VPN?"
description: "Decide whether to keep remote access to your home network and what to look for before calling the tunnel quantum-safe."
tags: [quantum-safe]
series_part: 7
permalink: /quantum-safe/unifi/
---

## Harvest now, decrypt later

Suppose you send sensitive or personal data home over a VPN today. Someone could record the encrypted transfer and keep it for years. If its privacy depends entirely on classical key exchange, a future quantum computer powerful enough to break that exchange could expose the records. A later upgrade protects new transfers. [WireGuard’s explanation](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)

Ubiquiti says Teleport uses WireGuard. Standard WireGuard uses Curve25519 and can mix in a pre-shared key. As of December 3, 2026, I found no Ubiquiti documentation saying whether Teleport supplies that extra key or offers a hybrid key exchange on the original Dream Machine (UDM). [Teleport guide](https://help.ui.com/hc/en-us/articles/5246403561495-UniFi-Gateway-Teleport-VPN) · [WireGuard protocol](https://www.wireguard.com/protocol/)

## What to do now

**Turn off an unused inbound VPN.** From home Wi-Fi, open **UniFi Network → Settings → VPN** and disable the VPN server or Teleport connection you used to reach home. Disconnect your phone, turn off Wi-Fi, and confirm the old profile can no longer connect over cellular. Leave outbound VPN clients and site-to-site links alone for this check. [UniFi VPN roles](https://help.ui.com/hc/en-us/articles/7951513517079-UniFi-Gateway-Introduction-to-VPNs)

**Need to reach one home computer?** Install current stable Tailscale clients on that computer and your remote device, version 1.106.3 or later. Connect using the home computer’s Tailscale name. Compatible peers use a hybrid ML-KEM-768 handshake by default unless hybrid mode is disabled. An older peer falls back to standard WireGuard. Try your usual task over cellular before retiring Teleport. [Tailscale announcement](https://tailscale.com/blog/pqc-key-exchange) · [Release implementation](https://github.com/tailscale/tailscale/blob/v1.106.3/ipn/ipnlocal/node_backend.go#L299-L301)

**Keeping manual WireGuard?** If your version offers a per-peer pre-shared key, use a unique random 32-byte key for each peer and transfer it privately. It adds protection while the key stays secret. On a visible peer, `wg show` can confirm that a key is configured. How the peers obtained it is a separate question. [WireGuard protocol](https://www.wireguard.com/protocol/)

## What to do later

Watch the release notes for a hybrid VPN exchange supported by both your UDM and your client. When it arrives, reconnect and check the negotiated exchange in the session diagnostics before relying on it for long-lived secrets. [Dream Machine releases](https://www.ui.com/download/software/udm)

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
