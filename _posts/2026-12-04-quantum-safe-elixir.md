---
layout: post
title: "Quantum Safe · Enable hybrid TLS on a Phoenix endpoint"
description: "Check the Erlang runtime inside the release that serves HTTPS."
tags: [quantum-safe]
series_part: 3
permalink: /quantum-safe/elixir/
---

Find the service that holds the certificate and private key. If Phoenix receives plain HTTP from a load balancer, configure public TLS there. If Phoenix accepts HTTPS directly through Bandit or Cowboy, the relevant implementation is Erlang/OTP’s `:ssl`.

In an IEx console attached to the staging release, check the running image:

```elixir
System.otp_release()
:crypto.info_lib()
:ssl.groups(:default)
```

OTP 29 prefers `:x25519mlkem768` by default when the crypto backend supports it. Upgrade the release image to a supported patched OTP with ML-KEM support in its linked crypto library. Rebuild and deploy it. An upgrade to Elixir alone can leave you on the same OTP. [OTP 29 release notes](https://www.erlang.org/patches/OTP-29.0)

If your Phoenix endpoint already pins TLS groups, check the HTTPS configuration in `runtime.exs`. For a Bandit endpoint, merge the following into its existing HTTPS options, preserving its certificates, port and other transport options. For Cowboy or a direct Erlang listener, apply the same `supported_groups` value in the options passed to `:ssl`.

```elixir
thousand_island_options: [
  transport_options: [
    supported_groups: [:x25519mlkem768, :x25519, :secp256r1]
  ]
]
```

Restart staging and probe the Phoenix HTTPS port directly. If a proxy runs in front of Phoenix, a test of the public hostname measures the proxy. [Bandit HTTPS options](https://hexdocs.pm/bandit/Bandit.html) · [Erlang SSL reference](https://www.erlang.org/doc/apps/ssl/ssl.html)


{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
