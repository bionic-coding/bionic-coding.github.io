---
layout: post
title: "Quantum Safe · Enable hybrid TLS in a Go server"
description: "Check the binary and the curve preferences on the deployed TLS listener."
tags: [quantum-safe]
series_part: 5
permalink: /quantum-safe/go/
---

A Go web service using the standard library gets its TLS implementation from the Go toolchain. Updating the host’s OpenSSL package leaves that binary’s key exchange behavior unchanged.

On a staging deployment, inspect the actual executable with `go version -m /path/to/server`. Go 1.24 introduced `X25519MLKEM768` in the default groups for `crypto/tls`. Rebuild on a currently supported patched Go toolchain. In the code that constructs the listener’s `tls.Config`, look for `CurvePreferences`. If your ordinary service has no policy requiring a custom list, omit that field to inherit the toolchain’s preferences. Preserve the rest of the configuration, especially certificates and any client-authentication settings. Check the deployed process environment for an old `GODEBUG=tlsmlkem=0` compatibility override. [Go 1.24 crypto/tls changes](https://go.dev/doc/go1.24#crypto/tls) · [Go TLS configuration](https://pkg.go.dev/crypto/tls#Config)

Roll the new binary out to one instance. Connect to its TLS port with the service’s real SNI name. If an ingress terminates public TLS, test that endpoint separately. A shared rollout can leave an old replica serving a classical exchange, so record the binary version alongside the result.


{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
