---
layout: post
title: "Quantum Safe · Enable hybrid TLS in a Rust server"
description: "Select a rustls provider that can negotiate ML-KEM."
tags: [quantum-safe]
series_part: 6
permalink: /quantum-safe/rust/
---

Two Rust binaries can depend on the same rustls version and offer different key exchanges. The difference can be the cryptographic provider selected when the server builds its TLS configuration.

For a service using rustls 0.23, run `cargo tree -e features -i rustls` with the same workspace, target and feature flags used for the release. If Cargo reports multiple versions, qualify the crate name with the version used by your listener. Find where the server creates its `ServerConfig` and which provider it selects. [rustls provider and group defaults](https://docs.rs/rustls/0.23.47/rustls/manual/_05_defaults/index.html)

For the aws-lc-rs path, enable rustls’s `aws_lc_rs` and `prefer-post-quantum` features on the existing 0.23 dependency. The first supplies the hybrid group and the second puts it first in that provider’s default list. If the server builds a config with an explicit provider, use `rustls::crypto::aws_lc_rs::default_provider()` there. An explicit ring provider or hand-written group list can defeat the change even when Cargo shows the expected features.

Rebuild and deploy the release binary to staging, then connect directly to the Rust TLS listener. For a Rust app behind a TLS proxy, the public handshake belongs to the proxy. For an app using a different TLS library, check that library’s group support instead.


{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
