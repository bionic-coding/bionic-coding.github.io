---
layout: post
title: "Quantum Safe · Enable hybrid TLS for a Python service"
description: "Change the process that accepts HTTPS for your Python app."
tags: [quantum-safe]
series_part: 4
permalink: /quantum-safe/python/
---

Trace one request to your Python service. In a common deployment nginx holds the certificate and forwards HTTP to Gunicorn or Uvicorn. In that setup you can upgrade Python and leave every public handshake exactly as it was.

If nginx owns HTTPS, use a maintained build with an ML-KEM-capable TLS library, such as patched OpenSSL 3.5 or newer. Check `nginx -V` in the deployed image. In the staging TLS server block, replace an old curve allowlist with one that offers the hybrid first:

```nginx
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
```

Enable TLS 1.3 in the listener’s protocol policy. Validate with `nginx -t` before reloading. The classical entries support older clients. Record which real clients still use them. [nginx SSL module](https://nginx.org/en/docs/http/ngx_http_ssl_module.html#ssl_ecdh_curve)

If Python itself accepts HTTPS, run `python -c "import ssl; print(ssl.OPENSSL_VERSION)"` inside the deployed environment. With Python 3.15 and a capable OpenSSL backend, the server’s existing SSLContext can use `ctx.set_groups("X25519MLKEM768:X25519:P-256")`. Apply it to the context the server actually passes to its listener. Keep the existing certificate, client authentication and verification settings. On earlier Python versions, a maintained TLS proxy with verified group support is also an option. [Python SSLContext documentation](https://docs.python.org/3.15/library/ssl.html#ssl.SSLContext.set_groups)


{% include quantum-safe-tls-check.md %}

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
