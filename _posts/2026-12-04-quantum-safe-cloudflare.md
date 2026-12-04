---
layout: post
title: "Quantum Safe · Check both sides of Cloudflare"
description: "Verify the visitor connection and the separate connection Cloudflare opens to your origin."
tags: [quantum-safe]
series_part: 2
permalink: /quantum-safe/cloudflare/
---

When a visitor opens a proxied site, Cloudflare accepts the browser’s connection. On a cache miss it opens or reuses another connection to the origin. A browser can show a hybrid exchange even when the second hop uses classical TLS.

Start with a proxied staging hostname whose origin certificate validates under **Full (strict)**. For a conventional HTTPS origin, enable TLS 1.3 and the hybrid group on the origin listener. In the zone’s **SSL/TLS → Overview → Origin connection & post-quantum encryption**, confirm **Automatic key exchange** is on. Cloudflare prefers hybrid when the origin supports it. The older Origin Post-Quantum Encryption API now accepts requests without changing the setting. Cloudflare Tunnel uses a separate transport and has different controls. [Cloudflare origin settings](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/)

Use the handshake check below against the public hostname for the visitor hop. For an origin capability test, replace only the address after `-connect` with the origin address and keep the origin’s configured SNI and certificate name. Run it from an authorized network if the origin restricts access; preserve those restrictions.

To verify what Cloudflare actually chose, request an uncached staging path and inspect the negotiated group on a **fresh Cloudflare-origin connection** in the origin’s TLS logs. On recent nginx/OpenSSL builds you can log `$ssl_curve` with the request ID. Record the visitor and origin results separately. A direct origin probe alone only establishes capability.

The **Post-quantum hybrid** requirement can enforce the group on TLS 1.3 connections after all destinations are ready. It also covers zone Workers’ outbound fetches and can produce HTTP 525 for incompatible destinations. If you require hybrid on every origin connection, also require TLS 1.3 at those listeners. [Cloudflare origin PQ guide](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/)


{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
