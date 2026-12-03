---
layout: post
title: "Quantum Safe"
permalink: /quantum-safe/
description: "Pick one connection you use, find out what protects it, and move it to post-quantum key exchange."
tags: [quantum-safe]
---

If someone records an encrypted backup crossing the network today, how long do you need its contents to stay private? A future quantum computer powerful enough to recover the session key could let them read their copy. Upgrading next year protects the transfers you make next year. That gap is a good reason to start with data that has to stay private for years.

On December 2, the NSA asked US National Security Systems owners, operators, and vendors to accelerate their transition. Its advisory starts with an inventory, then covers TLS, roots of trust, certificates and software signing, updates, and containment for systems that cannot migrate yet. The same inventory is useful on a laptop or a small service. The NSA’s CNSA 2.0 algorithm requirements apply specifically to national security systems. [NSA announcement and advisory](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

**Start with one connection you own.** Write down its two endpoints, what travels between them, how long it needs to stay private, and which key exchange a fresh connection actually uses. If there’s a proxy in the middle, give each hop its own line.

## Pick your next step

{% assign parts = site.tags['quantum-safe'] | where_exp: 'item', 'item.series_part' | sort: 'series_part' %}
{% if parts.size > 0 %}
<ol>
{% for part in parts %}<li><a href="{{ part.url | relative_url }}">{{ part.title | remove_first: 'Quantum Safe · ' }}</a></li>
{% endfor %}</ol>
{% else %}
The first walkthrough will cover SSH for your own servers and GitHub, followed by Cloudflare, Elixir, Python, Go, Rust, and UniFi home networks.
{% endif %}

## What to use

A secure connection does several jobs. Two computers agree on a secret, a signature tells you who you reached, and a symmetric cipher protects the bytes. Each can migrate on its own schedule.

| Job | Practical choice today | Target |
| --- | --- | --- |
| Key exchange | Prefer hybrid TLS 1.3 with `X25519MLKEM768` or SSH with `mlkem768x25519-sha256`. Hybrid combines classical agreement with ML-KEM. Record clients that still need classical fallback. | All connections carrying long-lived secrets negotiate an agreed PQ-resistant group. A supported hybrid can meet that goal today. |
| Signing and authentication | Keep supported certificates and SSH credentials while clients need them. Start with the keys that authorize firmware and software updates, since their verifiers can be difficult to replace. | Use a supported ML-DSA profile across the signer, trust chain and verifiers. SLH-DSA is a standardized hash-based alternative. Public websites depend on browser and CA support. |
| Symmetric encryption | Keep sound authenticated encryption. AES-128-GCM remains a valid classical choice. Prefer AES-256-GCM for new application data needing a longer margin, using a library that handles nonce uniqueness. | AES-256 in a mode suited to the job. Check how the encryption key is stored and wrapped, including in backups. |
| Asymmetric encryption (files or secrets sent to a recipient) | Find which recipient keys can unlock the file. Keep a tested recovery path while upgrading senders and readers. | Use a maintained envelope format that supports ML-KEM, derives a key, and encrypts the payload with authenticated symmetric encryption. ML-KEM establishes the secret. The file format handles the rest. |

For US national security systems, the advisory’s targets include ML-KEM-1024, ML-DSA-87 and AES-256 in approved profiles. For ordinary applications, start with what your protocol and every peer actually support. [NIST key establishment standard](https://csrc.nist.gov/pubs/fips/203/final) · [ML-DSA](https://csrc.nist.gov/pubs/fips/204/final) · [SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)

## Names to look for in your setup

- **Plan to migrate for quantum resistance.** RSA, including RSA-OAEP file-key wrapping and RSA-PSS signatures, finite-field DH, and standalone ECDH (including X25519 and P-256) rely on mathematics vulnerable to a sufficiently powerful quantum computer. So do ECDSA and Ed25519 signatures. A larger RSA key buys classical strength only. X25519 appearing *inside* a hybrid group is expected.
- **Retire these on classical security grounds today.** Look for DES, 3DES or RC4 encryption, MD5 or SHA-1 signatures, and old SSH configurations requiring the SHA-1 signature type `ssh-rsa`. A stored RSA public key can also be used with SHA-2 signatures, so check what was negotiated before replacing credentials. [OpenSSH legacy guidance](https://www.openssh.org/legacy.html)

A TLS connection can negotiate hybrid key exchange and still authenticate the server with an ordinary ECDSA certificate. Record both facts. They tell you which job you’ve finished and which dependency you still have.
