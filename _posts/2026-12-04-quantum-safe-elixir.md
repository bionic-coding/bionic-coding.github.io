---
layout: post
title: "Quantum Safe · TLS in Elixir and Phoenix"
description: "Phoenix uses the deployed Erlang/OTP TLS stack when the application terminates HTTPS."
tags: [quantum-safe]
series_part: 3
permalink: /quantum-safe/elixir/
---

In a Phoenix release, the component that accepts HTTPS negotiates the encryption keys and presents the certificate. When Bandit or Cowboy accepts TLS directly, Erlang/OTP’s `:ssl` handles the handshake. When a load balancer forwards plain HTTP, the public TLS settings live on the load balancer.

## Groups available in the release

Run these expressions in an IEx console attached to staging. They show the OTP release, linked crypto library, and the supported and default TLS groups.

```elixir
System.otp_release()
:crypto.info_lib()
:ssl.groups()
:ssl.groups(:default)
```

Look for the runtime’s documented identifier for P-384 with ML-KEM-1024. OTP’s `:x25519mlkem768` uses a different parameter set. If the target is missing, verify whether the listener can use `:secp384r1` for interim key agreement and meet the other profile requirements. An Elixir upgrade can leave the OTP release and crypto backend unchanged. [Erlang SSL reference](https://www.erlang.org/doc/apps/ssl/ssl.html) · [OTP 29 release notes](https://www.erlang.org/patches/OTP-29.0)

For Bandit using Thousand Island, check `supported_groups` in the TLS transport options configured for the HTTPS listener. For Cowboy, check the options passed to `:ssl`. Preserve certificates and client-authentication settings. Restart the staging release and test its actual HTTPS port. If the runtime cannot serve either profile, terminate TLS on a verified endpoint and assess the onward hop separately. [Bandit HTTPS options](https://hexdocs.pm/bandit/Bandit.html)

{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
