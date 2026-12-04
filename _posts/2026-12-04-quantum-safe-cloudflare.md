---
layout: post
title: "Quantum Safe · TLS at the Cloudflare edge and origin"
description: "A proxied HTTPS request can use different key exchanges, ciphers and certificates on the visitor and origin connections."
tags: [quantum-safe]
series_part: 2
permalink: /quantum-safe/cloudflare/
---

Cloudflare terminates TLS at the edge. When it needs content from your origin, it opens or reuses a second connection. Each side establishes its own encryption keys and verifies a different server certificate. The visitor’s browser can report only the first handshake.

## Visitor and origin connections

Start with a proxied staging hostname and **Full (strict)** origin verification. Test the public hostname with the handshake check below. For a conventional HTTPS origin, inspect **SSL/TLS → Overview → Origin connection & post-quantum encryption** and the origin listener’s TLS policy. Cloudflare Tunnel uses a different transport. [Origin key exchange settings](https://developers.cloudflare.com/ssl/origin-configuration/automatic-key-exchange/)

Cloudflare documents `X25519MLKEM768` among its deployed groups. A dashboard setting that requires hybrid exchange can still select parameters outside this series’ policy. Confirm support for the target group on each hop. If the target is unavailable, verify the full CNSA 1.0 interim configuration for that hop or move covered requests to another route. Enforcing hybrid exchange can affect Workers’ outbound fetches and produce HTTP 525 for an incompatible destination. Test in staging first. [Cloudflare PQ support](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-support/) · [Origin policy](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/)

To test origin capability directly, change the probe’s connection address and keep the origin’s configured SNI and certificate name. Use a network already authorized to reach the origin. To check what Cloudflare actually selected, request uncached content and correlate the request with a fresh Cloudflare-origin handshake in the origin logs. With supported nginx/OpenSSL builds, log `$ssl_curve` alongside the request ID.

{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
