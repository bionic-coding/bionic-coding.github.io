---
layout: post
title: "Quantum Safe · TLS in a Rust server"
description: "A rustls server negotiates key exchange and traffic encryption through the provider selected by its server configuration."
tags: [quantum-safe]
series_part: 6
permalink: /quantum-safe/rust/
---

In rustls, the cryptographic provider supplies the key exchange groups and cipher suites available to the listener. Two binaries built from the same rustls version can negotiate different connections if their features or selected providers differ. The server configuration also identifies the certificate and how clients are authenticated.

## Identify the provider

Run `cargo tree -e features -i rustls` using the workspace, target and feature flags for the deployed binary. If several versions appear, qualify the package name with the version your listener uses. Trace its `ServerConfig` to the selected provider and inspect the enabled key exchange groups and cipher suites. [rustls provider defaults](https://docs.rs/rustls/0.23.47/rustls/manual/_05_defaults/index.html)

A preference for post-quantum groups can put `X25519MLKEM768` first. Check whether the provider actually exposes the P-384/ML-KEM-1024 group through rustls. Support in an underlying library alone is insufficient. If only classical P-384 is available for this policy, check the remaining interim parameters and restrict the provider configuration used by that listener. If neither profile can be enforced, use a verified TLS endpoint for covered requests.

Rebuild and test the deployed binary on staging with a normal client as well as the restricted probe below. If a proxy holds the public certificate, test its listener and any TLS connection to the Rust process separately.

{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
