---
layout: post
title: "Quantum Safe · TLS in a Go server"
description: "Go’s crypto/tls implementation, the deployed binary and its listener configuration determine the negotiated TLS parameters."
tags: [quantum-safe]
series_part: 5
permalink: /quantum-safe/go/
---

A Go server using `crypto/tls` gets its TLS implementation from the Go toolchain used to compile it. The server certificate authenticates the listener, the key exchange establishes a shared secret, and the selected cipher protects requests. Updating the host’s OpenSSL package leaves this binary’s implementation in place.

## Inspect the deployed binary

Run `go version -m /path/to/server` on the deployed executable. Find the `tls.Config` used by the listener and inspect its `CurvePreferences`. Compare the groups implemented by that Go version with the target, P-384 with ML-KEM-1024. Go’s `X25519MLKEM768` option uses ML-KEM-768. [Go TLS configuration](https://pkg.go.dev/crypto/tls#Config) · [Go 1.24 TLS changes](https://go.dev/doc/go1.24#crypto/tls)

If the target is unavailable, `tls.CurveP384` is the classical interim group. For staging, an explicit `CurvePreferences` list containing that group tests interim key agreement. Check the cipher on a real connection: Go’s `CipherSuites` field configures TLS 1.0–1.2 suites only. If the listener cannot enforce all required TLS 1.3 settings, use an endpoint that can enforce them for covered traffic. Preserve certificate and client-authentication checks.

Roll out to one instance first. Test using the service’s real SNI name, repeat with normal clients, and record the binary version for each replica. If an ingress handles the public handshake, verify it and any internal TLS hop independently.

{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
