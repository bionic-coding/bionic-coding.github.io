---
title: "Post-Quantum Crypto: A Practical Guide for Developers"
slug: post-quantum-crypto-practical-guide-for-developers
type: source
source_url: null
source_date: 2026-12-03
author: "Mark Madsen"
captured_at: 2026-12-03
last_source_check: 2026-12-03
raw_path: research/raw/2026-12-03/post-quantum-crypto-practical-guide-for-developers/
previous_captures: []
static: false
tags: [post-quantum, cryptography, tls, ssh, developer-guide, security]
---

Capture method: user-supplied Markdown file, `Post-Quantum Crypto A Practical Guide for Developers.md`. [[research/sources/post-quantum-crypto-final-developer-guide]] names this file as its original draft. The body below is the file verbatim.

# Post-Quantum Crypto: A Practical Guide for Developers

Dec 3, 2026 · @Mark Madsen

## Bottom line

**Do now:** make every connection you control use hybrid post-quantum key exchange (`X25519MLKEM768` in TLS, `mlkem768x25519-sha256` in SSH). For most stacks, that just means upgrading to OpenSSL 3.5+, OpenSSH 10+, OTP 29, Node 22.20+/24.5+ or JDK 27. **Wait for:** post-quantum certificates on the public web (Merkle Tree Certificates, expected from 2027). Keep your current certificates and Ed25519 SSH keys until then.

- [ ] Upgrade OpenSSL to 3.5+ on servers, containers and CI images
- [ ] Upgrade OpenSSH to 10.x on laptops and servers (9.9 minimum)
- [ ] Turn on TLS 1.3 with `X25519MLKEM768` first on every server and proxy you run
- [ ] Check that GitHub, AWS and internal SSH sessions negotiate ML-KEM (`ssh -v`)
- [ ] Inventory anything you **sign** that must stay valid for years (firmware, documents, long-lived tokens)
- [ ] Automate certificate renewal (ACME) so switching to post-quantum certificates is a config change

## 1. Minimum versions

The single most important upgrade is **OpenSSL 3.5 or later**. Most runtimes inherit post-quantum TLS from it automatically.

| Component | Minimum for PQ key exchange | What you get | Notes |
| --- | --- | --- | --- |
| **OpenSSL** | **3.5** (April 2025, LTS to April 2030) | X25519MLKEM768 offered by default; ML-KEM, ML-DSA, SLH-DSA in the library | Stay on the latest 3.5.x / 3.6.x / 4.x patch: CVE-2026-2673 broke group lists that use the `DEFAULT` keyword on some 3.5 and 3.6 builds |
| **OpenSSH** | **9.9** (ML-KEM); **10.0** makes it default; **10.6** adds PQ signature keys | `mlkem768x25519-sha256` key exchange; `ssh-mldsa44-ed25519` keys | 10.1+ warns when a connection isn't post-quantum |
| **Erlang/OTP** | **28.3** (TLS hybrid groups); **29.0** makes `x25519mlkem768` the default | Hybrid TLS 1.3; SSH `mlkem768x25519-sha256` from 28.4 (default in 29) | Algorithms depend on the OpenSSL that OTP is linked against |
| **Python** | Any version linked against **OpenSSL 3.5+**; **3.15** to choose or inspect the group | X25519MLKEM768 by default through OpenSSL | 3.15 adds `SSLContext.set_groups()` and `SSLSocket.group()`. Many distro Pythons still link OpenSSL 3.0, so check `ssl.OPENSSL_VERSION` |
| **pyca/cryptography** | **48.0** (ML-KEM / ML-DSA on OpenSSL 3.5+); **49.0** (ML-DSA certificates) | PQ primitives in Python code | 47.0 had them only on AWS-LC / BoringSSL builds |
| **Node.js** | **22.20+** or **24.5+** (bundle OpenSSL 3.5) | X25519MLKEM768 by default | — |
| **Java** | **JDK 27** (September 2026) | X25519MLKEM768 first in default groups (JEP 527) | ML-KEM / ML-DSA APIs since JDK 24 |
| **Go** | **1.24** | X25519MLKEM768 by default in `crypto/tls` | `x/crypto/ssh` supports `mlkem768x25519` when built with Go 1.24+ |
| **nginx / HAProxy** | Built against OpenSSL 3.5+ | Hybrid groups via `ssl_ecdh_curve` / `ssl-default-bind-curves` | — |
| **Browsers** | Current Chrome, Firefox, Safari | Offer X25519MLKEM768 in every TLS 1.3 handshake | Your server decides whether it's used |

**Check what you have:**

```bash
openssl version                                   # need 3.5+
ssh -V; ssh -Q kex | grep -E 'mlkem|sntrup'       # need mlkem768x25519-sha256
python3 -c "import ssl; print(ssl.OPENSSL_VERSION)"
erl -noshell -eval 'io:format("~p~n",[crypto:info_lib()]), halt().'
openssl s_client -connect example.com:443 -tls1_3 </dev/null 2>/dev/null | grep -i 'group'
```

## 2. SSH

SSH has two separate post-quantum problems. **Key exchange** (protects the session from harvest-now-decrypt-later) is solved and on by default in modern OpenSSH. **Your key pair** (authentication) is still Ed25519 for most hosts; the post-quantum key type is new and not yet widely accepted.

**What to do with your keys today**

- **Keep using `ed25519`** (or `ed25519-sk` on a hardware key) as your main key. GitHub says Ed25519 and ECDSA keys stay supported indefinitely.
- **RSA:** new RSA keys on GitHub must be ≥ 3072 bits (since 14 October 2026), and SHA-1 `ssh-rsa` signatures are being removed. Prefer Ed25519.
- **Try `mldsa44-ed25519`** (OpenSSH 10.6+) as a *second* key on hosts you control. Keys made with the experimental 10.4/10.5 version must be regenerated.

```bash
ssh-keygen -t ed25519 -C "you@laptop"                 # main key today
ssh-keygen -t mldsa44-ed25519 -C "you@laptop-pq"      # OpenSSH 10.6+, hosts you control
```

**Where post-quantum SSH works today**

| Service | PQ key exchange | PQ key type (`mldsa44-ed25519`) | What to do |
| --- | --- | --- | --- |
| **GitHub.com** | Yes: `mlkem768x25519-sha256` (since 14 Oct 2026) and `sntrup761x25519-sha512` | No | Use OpenSSH 9.9+ on your machine. Not in GitHub Enterprise Cloud's US region (FIPS-only) |
| **GitHub Enterprise Server** | ML-KEM from 3.24 | No | Upgrade to 3.24+ |
| **Bitbucket** | Not yet (feature request open) | No | OpenSSH 10.1+ will show a warning |
| **GitLab** | Go-based server; ML-KEM needs Go 1.24+ and manual enabling | No | Check your instance's `ssh -v` output |
| **AWS EC2, Amazon Linux 2023** | OpenSSH 9.9 since the August 2026 AMIs, but **off by default** | No | Enable the crypto-policies **PQ sub-policy** on the instance |
| **AWS EC2, other distros** | Depends on the distro's OpenSSH (9.9+ needed) and crypto policy | No | Check with `sshd -T \| grep -i kex` |
| **AWS Transfer Family (SFTP)** | Yes: ML-KEM hybrid security policies | No | Select a PQ security policy |
| **AWS Session Manager / KMS / ACM / S3 APIs** | ML-KEM hybrid TLS on AWS endpoints | n/a | Use clients built on OpenSSL 3.5+ or current AWS SDKs |
| **Your own servers** | OpenSSH 10.0+ is PQ by default | OpenSSH 10.6+ | Upgrade; generate host keys with `ssh-keygen -A` |

**Client config** (`~/.ssh/config`), prefer post-quantum key exchange and see when you don't get it:

```
Host *
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,curve25519-sha256
```

Running `ssh -v git@github.com` shows the negotiated `kex:` line. OpenSSH 10.1+ prints a warning whenever a connection isn't post-quantum.

## 3. Your own web server

**Set now:** TLS 1.3 with the hybrid group `X25519MLKEM768` offered first. **Keep:** your current ECDSA or RSA certificate. Post-quantum certificates don't work in browsers yet (section 5).

| Setting | Value now | Why |
| --- | --- | --- |
| Protocols | TLS 1.3, TLS 1.2 fallback only if clients need it | Hybrid ML-KEM groups only exist in TLS 1.3 |
| Key exchange groups | `X25519MLKEM768`, then `X25519`, `P-256` (add `SecP384r1MLKEM1024` / `P-384` for CNSA) | Hybrid first, classical fallback for old clients |
| Ciphers (TLS 1.3) | `TLS_AES_256_GCM_SHA384` first, then `TLS_CHACHA20_POLY1305_SHA256`, `TLS_AES_128_GCM_SHA256` | AES-256 is the CNSA choice; the others are fine under NIST |
| Certificate | ECDSA P-256 / P-384 or RSA ≥ 2048 (3072 for CNSA) | No PQ certificate path in browsers yet |
| Remove | TLS ≤ 1.1, finite-field DH groups, CBC ciphers | Weak or deprecated |

### Elixir / Erlang (Phoenix, Cowboy, Bandit)

On **OTP 29**, `x25519mlkem768` is already the preferred group, so upgrading OTP (linked to OpenSSL 3.5+) does most of the work. On **OTP 28.3–28.x**, set it explicitly:

```elixir
# config/runtime.exs — Phoenix endpoint (options pass through to :ssl)
config :my_app, MyAppWeb.Endpoint,
  https: [
    port: 443,
    certfile: "/etc/ssl/fullchain.pem",
    keyfile: "/etc/ssl/privkey.pem",
    versions: [:"tlsv1.3", :"tlsv1.2"],
    supported_groups: [:x25519mlkem768, :x25519, :secp256r1, :secp384r1]
  ]
```

With Bandit, these `:ssl` options go under `thousand_island_options: [transport_options: [...]]`. Check that your adapter passes them through. Erlang's own `:ssl` client (e.g., `:httpc`, Mint, Finch) uses the same `supported_groups` option.

### Python

Python usually sits behind **nginx, Caddy or a load balancer**, so set post-quantum TLS there:

```nginx
# nginx built against OpenSSL 3.5+
ssl_protocols TLSv1.3 TLSv1.2;
ssl_ecdh_curve X25519MLKEM768:X25519:secp256r1:secp384r1;
```

- **Caddy:** built with Go 1.24+, it offers X25519MLKEM768 by default.
- **Load balancer or CDN:** post-quantum support depends on the provider's TLS policy. Check it explicitly.

If Python terminates TLS itself (uvicorn, gunicorn, hypercorn):

- Make sure `ssl.OPENSSL_VERSION` reports 3.5+; then hybrid is on by default.
- On **Python 3.15+** you can set the groups explicitly:

```python
import ssl
ctx = ssl.create_default_context(ssl.Purpose.CLIENT_AUTH)
ctx.minimum_version = ssl.TLSVersion.TLSv1_2
ctx.set_groups("X25519MLKEM768:X25519:P-256:P-384")   # Python 3.15+
ctx.load_cert_chain("fullchain.pem", "privkey.pem")
```

- On older Python, set groups in OpenSSL's config file instead (`Groups = X25519MLKEM768:X25519:P-256` in the `system_default` section).

### Watch for

- **Larger handshakes.** The hybrid ClientHello adds about 1.1 KB and can span two packets. Some old firewalls and middleboxes mishandle it, so test from real client networks.
- **Pinned group lists.** Don't rely on the `DEFAULT` keyword in group lists on unpatched OpenSSL 3.5 / 3.6 (CVE-2026-2673).
- **Confirm it works:** `openssl s_client -connect yourhost:443 -tls1_3` should report `X25519MLKEM768` as the negotiated group.

### Wait for

- Post-quantum (ML-DSA) server certificates: browsers and public CAs don't support them yet.
- Pure ML-KEM without the classical half: keep hybrid. CNSA expects pure ML-KEM-1024 by 2033.

## 4. Approved algorithms

Only the **public-key** algorithms need replacing. Symmetric encryption and hashing are fine as long as you use 256-bit keys and SHA-2/SHA-3. "NIST" means FIPS-approved for general use; "CNSA 2.0" is the stricter list for US national security systems.

| Use | Post-quantum: NIST | Post-quantum: CNSA 2.0 | Classical: OK until 2030 (NIST) | Avoid now |
| --- | --- | --- | --- | --- |
| **Key exchange** | ML-KEM-768 (or 512/1024), deployed as hybrid **X25519MLKEM768** | ML-KEM-1024 (hybrid **SecP384r1MLKEM1024** for now) | X25519, ECDH P-256/P-384 | Finite-field DH < 3072, RSA key transport |
| **Signing** | ML-DSA-44/65/87; SLH-DSA; LMS/XMSS for firmware; FN-DSA once FIPS 206 is final | ML-DSA-87; LMS/XMSS for firmware | Ed25519, ECDSA P-256/P-384, RSA ≥ 2048 | DSA, RSA < 2048, SHA-1 signatures |
| **Symmetric encryption** | AES-256-GCM (AES-128 still approved); ChaCha20-Poly1305 is fine outside FIPS | AES-256 only | — | 3DES, DES, RC4, AES-CBC without a MAC |
| **Asymmetric encryption** | **ML-KEM + AES-GCM** (e.g., HPKE with ML-KEM). There is no PQ "RSA-style" encryption | ML-KEM-1024 + AES-256 | RSA-OAEP ≥ 2048, ECIES / HPKE with X25519 or P-256 | RSA PKCS#1 v1.5 encryption |
| **Hashing / MAC / KDF** | SHA-256, SHA-384, SHA-512, SHA-3; HMAC; HKDF | SHA-384 or SHA-512 | — | MD5, SHA-1 |
| **Passwords** | Argon2id, scrypt, PBKDF2 (not affected by quantum attacks) | — | — | Unsalted or fast hashes |

**In practice:**

- **New key exchange:** hybrid X25519MLKEM768. That's what OpenSSL, browsers, OpenSSH and AWS already do.
- **New signatures that must last years** (firmware, documents, long-lived tokens): ML-DSA-65 or ML-DSA-87, ideally as a hybrid with Ed25519 or ECDSA during the transition.
- **Encrypting to a public key** (envelope encryption, sealed secrets): use a KEM. Encapsulate with ML-KEM, then encrypt the data with AES-256-GCM using the derived key. Prefer HPKE or your library's KEM API over rolling your own.
- **Data at rest:** AES-256-GCM. If your keys are wrapped with RSA or ECDH, re-wrap them with ML-KEM (or a symmetric KMS key) over time.

## 5. What still has to land before we're safe

Encryption in transit can be post-quantum today. **Authentication on the public web can't yet.** No browser accepts a post-quantum certificate from a public CA, so a quantum attacker could still impersonate a server once a quantum computer exists.

| Gap | Status (Dec 2026) | Expected | Meanwhile |
| --- | --- | --- | --- |
| **PQ certificates for public websites** | Chrome chose **Merkle Tree Certificates (MTCs)** over PQ X.509 and is testing them with Cloudflare. Chrome has a draft MTC-only root store policy; the IETF PLANTS draft is at -08 | **Let's Encrypt:** MTC staging late 2026, production 2027. Browser rollout after that | Keep ECDSA/RSA certificates; automate renewal with ACME so switching is a config change |
| **ML-DSA in public X.509 TLS certs** | CA/Browser Forum hasn't approved it; ballot SC-106 closed in October 2026 without merging | Unclear; MTCs may replace this path for browsers | Don't plan public TLS around ML-DSA certificates |
| **PQ certificates for private PKI** (service-to-service, mTLS) | Possible now: ML-DSA in X.509 (RFC 9881); composite ML-DSA certificates reportedly published as RFC 10073; Chrome 150 accepts ML-DSA private trust anchors | Available | Pilot an ML-DSA (or composite) internal CA for mTLS where both ends run OpenSSL 3.5+ |
| **PQ SSH user keys at providers** | OpenSSH 10.6 supports `ssh-mldsa44-ed25519`; GitHub and AWS EC2 key pairs don't | Unannounced | Ed25519 keys; PQ key exchange protects sessions |
| **PQ tokens (JWT / OIDC)** | ML-DSA JWS algorithms registered (RFC 9964); identity providers not broadly issuing them | Provider-dependent | Short-lived tokens; prefer opaque tokens for long-lived access |
| **FN-DSA (Falcon) standard** | FIPS 206 not final | Late 2026 – 2027 | Use ML-DSA where you need a standardized PQ signature now |
| **Distro defaults** | Many servers and distro Pythons still link OpenSSL 3.0; Amazon Linux 2023 ships PQ SSH off by default | As distros move to OpenSSL 3.5 | Check versions (section 1) and enable PQ explicitly |
| **Pure post-quantum (no classical half)** | Hybrid is the norm | CNSA expects pure ML-KEM-1024 by 2033 | Stay hybrid |

**Priority order for a developer:** (1) hybrid key exchange everywhere you control, which you can do today; (2) an inventory of where you sign things that must stay valid for years; (3) crypto agility (versioned algorithm IDs, automated cert renewal) so the certificate switch is cheap when MTCs ship.

## Sources

- [OpenSSL 3.5 final release](https://openssl-library.org/post/2025-04-08-openssl-35-final-release) and [release notes](https://openssl-library.org/news/openssl-3.5-notes)
- [OpenSSH post-quantum cryptography](https://www.openssh.org/pq.html) and [OpenSSH 10.0 release notes](https://www.openssh.com/txt/release-10.0)
- [OpenSSH 10.6 and ssh-mldsa44-ed25519](https://yaamlabs.com/blog/openssh-10-6-post-quantum-keys)
- [Erlang/OTP 29.0 release](https://www.erlang.org/patches/OTP-29.0), [OTP SSL standards compliance](https://www.erlang.org/doc/apps/ssl/standards_compliance.html), [OTP 28.3](https://beta.erlang.org/patches/OTP-28.3)
- [CPython issue: ssl set\_groups / group](https://github.com/python/cpython/issues/136306)
- [JEP 527: hybrid key exchange in JDK 27](https://openjdk.org/jeps/527)
- [GitHub: Security improvements for SSH (Sept 2026)](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh)
- [Amazon Linux 2023 release notes: OpenSSH 9.9](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.12.20260803.html)
- [AWS post-quantum confidentiality readiness](https://aws.amazon.com/security/post-quantum-cryptography/aws-pq-readiness-confidentiality/)
- [AWS Transfer Family PQ SFTP](https://aws.amazon.com/blogs/security/post-quantum-hybrid-sftp-file-transfers-using-aws-transfer-family)
- [RFC 10042: ML-KEM hybrid key exchange in SSH](https://www.rfc-editor.org/rfc/rfc10042.html)
- [Let's Encrypt: A post-quantum future (MTCs)](https://letsencrypt.org/2026/06/03/pq-certs)
- [Post-quantum certificates for public TLS: MTC, ML-DSA, composite](https://hidekazu-konishi.com/entry/post_quantum_certificates_for_public_tls.html)
- [ML-DSA certificates and CA/Browser Forum status](https://duokey.com/en/resources/ml-dsa-certificates-post-quantum-pki-guide-2026)
- [Post-quantum readiness for application security (RFC 10024, CVE-2026-2673, Node versions)](https://dev.to/jamilxt/post-quantum-readiness-for-application-security-what-to-fix-first-and-what-can-wait-1bdc)
- NSA, *Immediate Actions to Push Toward Post-Quantum* (PP-26-4956, Dec 2026)
