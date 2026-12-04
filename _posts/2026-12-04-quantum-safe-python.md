---
layout: post
title: "Quantum Safe · TLS for Python services"
description: "The HTTPS listener and its linked TLS library determine which groups a Python service can negotiate."
tags: [quantum-safe]
series_part: 4
permalink: /quantum-safe/python/
---

Python application code often receives plain HTTP from nginx. In that arrangement nginx presents the certificate and establishes encryption keys with the client. If the Python process accepts HTTPS directly, its SSL context and linked OpenSSL library control those choices.

## nginx and Python listeners

For nginx, check `nginx -V` inside the deployed image. In a staging listener with a TLS library that supports both groups, the following group list offers the target first and permits the classical interim group. Restrict the list to the target once required peers have migrated.

```nginx
ssl_ecdh_curve SecP384r1MLKEM1024:secp384r1;
```

Check the TLS version, cipher policy, certificates and client verification separately. Validate with `nginx -t` before reloading. [nginx SSL module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_ecdh_curve)

For a Python listener, run `python -c "import ssl; print(ssl.OPENSSL_VERSION)"` in the deployed environment. On Python versions that expose `SSLContext.set_groups`, a supporting backend can use `ctx.set_groups("SecP384r1MLKEM1024:P-384")` on the context actually passed to the listener. If the target group is unavailable, document an interim P-384 configuration that meets the remaining requirements or move the listener to a verified TLS proxy. Preserve the existing authentication settings and check each onward connection. [Python SSLContext documentation](https://docs.python.org/3.15/library/ssl.html#ssl.SSLContext.set_groups)

{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
