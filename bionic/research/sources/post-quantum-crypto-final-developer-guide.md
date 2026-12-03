---
title: "Post-Quantum Crypto: A Practical Guide for Developers (Final Developer Guide)"
slug: post-quantum-crypto-final-developer-guide
type: source
source_url: null
source_date: 2026-12-03
author: null
captured_at: 2026-12-03
last_source_check: 2026-12-03
raw_path: research/raw/2026-12-03/post-quantum-crypto-final-developer-guide/
previous_captures: []
static: false
tags: [post-quantum, cryptography, tls, ssh, pki, developer-guide, security]
---

Capture method: user-supplied Markdown file, `Post-Quantum Crypto - Final Developer Guide.md`. The file carries no byline and labels itself "Proposed engineering guide". Its reference 19 names [[research/sources/post-quantum-crypto-practical-guide-for-developers]] as the original draft, and its reference 1 is [[research/sources/nsa-immediate-actions-push-toward-post-quantum]]. The body below is the file verbatim.

# Post-Quantum Crypto: A Practical Guide for Developers

**Implementing the NSA's December 2026 recommendations in modern application and cloud infrastructure**  
December 3, 2026 · Proposed engineering guide

## Bottom line

Post-quantum cryptography (PQC) is no longer something developers need to wait for. Standardized algorithms and production implementations are available today. The immediate priority is to protect new communications against *harvest-now-decrypt-later* attacks, while preparing authentication, software signing and roots of trust for the next stage of migration.

For most commercial applications, use TLS 1.3 with `X25519MLKEM768` and SSH with `mlkem768x25519-sha256`. These hybrid mechanisms combine classical elliptic-curve key agreement with the post-quantum ML-KEM algorithm. Keep compatible classical public website certificates for now, but start evaluating PQ authentication on internal systems you control.

- **Do now:** Inventory cryptographic dependencies, upgrade runtimes and infrastructure, enable hybrid TLS and SSH, remove deprecated cryptography, and verify negotiated algorithms.
- **Prepare now:** Pilot post-quantum private PKI, modernize software signing and key wrapping, automate certificate management, and design for cryptographic agility.
- **Track and adopt:** Publicly trusted Merkle Tree Certificates (MTCs), PQ identity and SSH authentication, compatible signing tools, and hardware/vendor support.

**Hybrid key establishment is not the same as fully post-quantum security.** Authentication, signatures and trust anchors also need to migrate. An upgrade is not complete until the actual cryptographic behavior has been verified.

### Scope

This guide interprets the supplied NSA advisory, *Immediate Actions to Push Toward Post-Quantum* (PP-26-4956, December 2026), for developers operating ordinary commercial software and infrastructure. It also identifies the stricter CNSA 2.0 targets for US National Security Systems (NSS). The proposed commercial profiles are engineering recommendations, not a substitute for CNSA, FIPS, contractual or other applicable compliance requirements. NIST IR 8547, finalized October 27, 2026, provides additional transition guidance [1–2].

## 1. Translate the NSA's six immediate actions

The advisory prioritizes discovery, transport security, trust infrastructure, software updates and containment of unresolved risks. Its requirements are particularly directed at NSS; the implementation choices below adapt those priorities for commercial environments [1, pp. 1–4].

| NSA action | Practical developer and infrastructure response | Evidence of completion |
| --- | --- | --- |
| 1. Inventory cryptography | Identify cryptographic usage in applications, cloud services, TLS, SSH, VPNs, identity, PKI, software and firmware. Prioritize long-lived sensitive data and shared infrastructure. | Owned inventory with algorithms, versions, exposure, data lifetime and migration status. |
| 2. Move TLS services to TLS 1.3 | Upgrade endpoints and clients, enable hybrid groups and restrict legacy fallback. | Handshake tests and production negotiation telemetry. |
| 3. Establish PQ CAs and roots of trust | Pilot ML-DSA private PKI; coordinate with external CA and platform providers. | Tested issuance, validation, rotation and trust distribution. |
| 4. Replace or reconfigure certificates, PKI and signing | Migrate compatible certificates and verifiers; plan software, firmware, identity and artifact-signing changes. | Verified trust chains, signed releases and migration plans for unsupported systems. |
| 5. Update software and firmware | Upgrade libraries, base images, managed service policies and appliances; enable the intended profiles after upgrading. | Patched deployed versions, configuration records and regression tests. |
| 6. Triage legacy systems and detect weak crypto | Isolate unsupported systems, document exceptions, monitor live usage and prioritize replacement. | Time-limited mitigation plans, monitoring and declining legacy usage. |

For CNSA environments, the advisory specifically calls for approved profiles and removal of non-approved defaults after upgrade. Commercial compatibility fallbacks described here are not automatically acceptable in those environments.

## 2. Understand what needs to change

A sufficiently capable quantum computer could break widely used RSA, finite-field Diffie-Hellman and elliptic-curve public-key cryptography. This affects two distinct functions:

- **Confidentiality:** Recorded traffic using vulnerable key establishment could be decrypted in the future. Protect newly transmitted sensitive data now.
- **Authentication and integrity:** Future attackers could forge classical signatures, impersonate endpoints, compromise classical trust chains or sign malicious updates. Migrate signing and verification infrastructure before that capability emerges.

A hybrid TLS exchange combines an X25519 secret and an ML-KEM-768 secret through the standardized TLS key schedule. The resulting session keys protect application traffic using a symmetric cipher such as AES-GCM. The construction is intended to preserve key-establishment security if at least one component remains secure [3]. It does not make classical certificate signatures quantum-resistant and cannot retroactively protect previously recorded classical sessions.

```text
X25519 shared secret       ML-KEM-768 shared secret
          \                        /
           +-- TLS 1.3 key schedule --+
                         |
                  Symmetric traffic keys
                         |
                  Encrypted application data

Server authentication: separate certificate and signature mechanism
```

Symmetric encryption, MACs and hashes do not face the same public-key cryptanalytic threat. AES-256 is a conservative default; AES-128 is still NIST-approved. Existing well-designed symmetric encryption generally does not require wholesale replacement. Inspect how its keys are established, wrapped, stored and recovered.

## 3. Inventory cryptographic usage

Create a cryptographic inventory or Cryptographic Bill of Materials (CBOM), alongside the existing Software Bill of Materials (SBOM). A dependency scanner can identify libraries but cannot establish which algorithms are negotiated in production.

Cover public and internal TLS, outbound API calls, database/cache connections, service meshes, SSH/SFTP, VPN/IPsec, Wi-Fi/EAP, identity credentials, certificate authorities, key management, backups, document signatures, software/firmware signing, secure boot and hardware-backed trust. Include third-party managed services and embedded or unsupported systems.

Example records (illustrative, not an assessment of any specific deployment):

| System | Function | Current | Target | Owner |
| --- | --- | --- | --- | --- |
| Public API | TLS key establishment | X25519 | X25519MLKEM768 | Platform |
| Internal services | mTLS authentication | ECDSA | ML-DSA PKI | Platform/Security |
| Git access | SSH authentication | Ed25519 | PQ hybrid signature when supported | Engineering |
| Identity provider | JWT signature | RS256 | PQ-capable JOSE profile | Identity |
| Release pipeline | Artifact signing | ECDSA | ML-DSA or approved PQ signing profile | DevOps |
| Backups | Data encryption/key wrapping | AES-256 / RSA | Retain AES; migrate RSA wrapping | Platform |

For each record, capture product/runtime version and crypto provider, current algorithms and parameters, certificate/key identifiers and expiry (never private key material), actual negotiated algorithms, data sensitivity and confidentiality lifetime, criticality, exposure, owner, vendor dependencies, target profile, verification date and exception expiry.

Prioritize long-lived confidential data, internet-facing services, infrastructure that many other systems depend on, and long-lived signing keys or roots of trust. Use runtime inspection, source/configuration scanning, certificate enumeration, active handshakes and telemetry together.

## 4. Recommended algorithms by use case

The commercial column is a proposed practical baseline. The CNSA column reflects the algorithm targets in the supplied advisory's Appendix (pp. 6–7), not an assertion that every listed protocol, combination or product is approved. Follow applicable protocol profiles, key management requirements, approved modes, validated modules and transition schedules separately. The transitional column is for ordinary commercial compatibility, not an NSS authorization [1–4].

| Use case | Recommended commercial profile | CNSA 2.0 target / constraint | Commercial transition |
| --- | --- | --- | --- |
| TLS key establishment | `X25519MLKEM768` | ML-KEM-1024; use an applicable approved TLS profile | X25519 or P-256/P-384 when needed |
| Higher-assurance hybrid TLS | `SecP384r1MLKEM1024` where interoperable | ML-KEM-1024; hybrid only as permitted by transition guidance | ECDH P-384 |
| SSH key establishment | `mlkem768x25519-sha256` | ML-KEM-1024 in applicable protocol profile | `sntrup761x25519-sha512` is an alternative PQ hybrid; classical fallback by exception |
| SSH user/host authentication | `ssh-mldsa44-ed25519` where interoperable | ML-DSA-87 in approved implementation/profile | Ed25519 or hardware-backed classical keys |
| Public TLS certificates | Track MTC deployment and trusted PQ authentication | ML-DSA-87 in approved PKI/profile; no assumed MTC approval | ECDSA P-256/P-384 or appropriate RSA certificate |
| Internal PKI and mTLS | ML-DSA-65 or ML-DSA-87 | ML-DSA-87 | ECDSA P-384; controlled trust rollover |
| General digital signatures | ML-DSA-65 as a balanced default; ML-DSA-87 for higher margin | ML-DSA-87 | Ed25519 or ECDSA P-384 |
| Long-lived document signatures | ML-DSA-65/87; consider SLH-DSA where appropriate | ML-DSA-87 | Classical signatures with archival evidence and planned renewal |
| Software and container signing | ML-DSA-65/87 where signing and verification formats support it | ML-DSA-87 or LMS/XMSS | Existing supported signing system with upgrade plan |
| Firmware / secure boot | ML-DSA; LMS/XMSS for suitable controlled stateful signing | ML-DSA-87 or LMS/XMSS; advisory recommends LMS SHA-256/192 | Vendor-supported signature scheme |
| Public-key encryption / sealed secrets | ML-KEM-768 with standardized KEM/KDF/AEAD construction | ML-KEM-1024 and approved AES-256 construction | Established classical envelope format while migrating |
| Application / backup encryption | AES-256-GCM with managed keys and unique nonces | AES-256 in approved mode | Existing strong symmetric encryption |
| Disk encryption | AES-XTS with two 256-bit keys, through platform storage encryption | AES-256 in approved storage profile | Existing approved storage encryption |
| Symmetric key wrapping | Managed symmetric KMS or AES-256-KW/KWP | AES-256 in approved wrapping profile | Existing strong symmetric wrapping |
| Hashing | SHA-256/384/512 or SHA-3 as appropriate | SHA-384 or SHA-512; SHA3-384/512 only for specified internal hardware use | Retain strong existing hashes |
| Message authentication | HMAC-SHA-256/384 | Applicable approved SHA-384/512-based profile | Retain strong existing HMAC |
| Key derivation | HKDF-SHA-256/384 or protocol-defined KDF | Applicable approved SHA-384/512-based profile | Retain approved protocol-defined KDF |
| Password hashing | Argon2id, tuned to deployment | Applicable identity policy and approved implementation requirements | scrypt or appropriately configured PBKDF2 |
| JWT / OIDC signatures | ML-DSA where JOSE and identity systems interoperate | ML-DSA-87 in approved profile | Short-lived classical tokens; explicit algorithm allowlist |
| VPN / IPsec | Vendor-supported standardized PQ/hybrid IKEv2 profile | ML-KEM-1024 in applicable profile | Strong classical IKEv2 configuration and AES-256 |

### Algorithm primer

| Algorithm | Purpose | Standard |
| --- | --- | --- |
| ML-KEM (Kyber) | Key encapsulation, not general-purpose message encryption | FIPS 203 |
| ML-DSA (Dilithium) | General-purpose digital signatures | FIPS 204 |
| SLH-DSA (SPHINCS+) | Stateless hash-based signatures; larger signatures and different security assumptions | FIPS 205 |
| LMS / XMSS | Stateful hash-based signatures, particularly for controlled software and firmware signing | NIST SP 800-208 |
| FN-DSA (Falcon) | Compact PQ signatures; track standardization and implementation maturity | FIPS 206 standardization track |

Avoid DES, 3DES, RC4, MD5 and SHA-1 signatures, DSA, weak RSA keys, obsolete TLS versions and deprecated DH groups. Disable static RSA TLS key exchange and prefer AEAD rather than legacy CBC cipher suites. Strong classical RSA and ECC can still be useful transitional choices, but are not quantum-resistant. Do not apply a single universal expiry date to every classical algorithm; consult the final NIST transition guidance and any applicable CNSA deadlines.

FIPS algorithm standardization is not the same as a FIPS 140-validated implementation. Verify the precise module, version, operational environment, approved mode and certificate scope when validation is required. In particular, a hybrid group using X25519 is not automatically a FIPS-compliant deployment just because its ML-KEM component is standardized.

## 5. Upgrade runtimes, libraries and platforms

Select the newest supported security-patched release suitable for your deployment. These are capability milestones, not minimum safe versions for every environment. Vendor packaging, backports, crypto policy and configured providers can change availability. Test the actual deployed client and server.

| Component | Useful PQ capability milestone | Practical action |
| --- | --- | --- |
| OpenSSL | 3.5 (hybrid TLS defaults; ML-KEM, ML-DSA, SLH-DSA) | Upgrade to a maintained patched branch; verify groups and active providers [5]. |
| OpenSSH | 9.9 adds ML-KEM; 10.0 prefers it; 10.1 warns on classical KEX; 10.6 enables hybrid ML-DSA/Ed25519 signatures | Prefer a current maintained release; inspect client and server policy [6]. |
| Erlang/OTP | 28.x hybrid TLS support; 29 prefers `x25519mlkem768` | Prefer patched OTP 29 or later and verify linked crypto library [7]. |
| Python | Builds linked to OpenSSL 3.5+; Python 3.15 adds explicit group selection and inspection | Inspect `ssl.OPENSSL_VERSION`; verify runtime-level policy [8]. |
| Node.js | 22.20+/24.5+ are candidate OpenSSL 3.5-era milestones from the original draft | Use a supported patched release and check `process.versions.openssl` and actual negotiation; do not assume version alone [9]. |
| Java | JDK 27 SunJSSE hybrid TLS enabled by default | Verify provider and named-group configuration [10]. |
| Go | 1.24 enables `X25519MLKEM768` by default when curve preferences are unset | Check for explicit `CurvePreferences` or `GODEBUG` overrides [11]. |
| nginx / HAProxy | Builds linked against PQ-capable TLS library | Verify build, group configuration and actual handshakes. |
| Caddy and Go-based services | Go 1.24+ builds | Check actual build and configuration. |
| Browsers, native apps and SDKs | Modern implementations offer PQ key establishment, with platform-specific differences | Test each supported platform rather than relying on browser version claims. |

Useful checks:

```bash
openssl version -a
openssl list -kem-algorithms
ssh -V
ssh -Q kex | grep -E 'mlkem|sntrup'
python3 -c 'import ssl; print(ssl.OPENSSL_VERSION)'
node -p 'process.versions.openssl'
erl -noshell -eval 'io:format("~p~n",[crypto:info_lib()]), halt().'
nginx -V
```

Run checks inside deployed images as well as on build agents. Rebuild and redeploy containers when dependencies are patched. Apply equivalent checks to appliances, firmware, load balancers and managed services. A CLI binary may use a different crypto library from the application.

## 6. Secure TLS

Enable TLS 1.3 and prefer `X25519MLKEM768` for connections under your control. RFC 10024 defines this group and the P-256/ML-KEM-768 and P-384/ML-KEM-1024 alternatives [3].

| Setting | Proposed commercial configuration |
| --- | --- |
| Protocol | TLS 1.3 preferred; TLS 1.2 only where justified by interoperability |
| Key establishment | `X25519MLKEM768` preferred; require on controlled endpoints after testing |
| Compatibility fallback | X25519/P-256/P-384 as necessary; measure actual fallback usage |
| TLS 1.3 cipher suites | Prefer `TLS_AES_256_GCM_SHA384`; AES-128-GCM and ChaCha20-Poly1305 are acceptable commercial choices where policy permits |
| Certificate | Existing strong publicly trusted certificate; pilot ML-DSA for private trust |
| Legacy TLS | Remove obsolete versions and static RSA key transport; allow only approved ECDHE/AEAD suites if TLS 1.2 must remain |

TLS 1.3 cipher suites do not determine the key establishment group or certificate signature algorithm. Configure and verify these separately. A TLS 1.3-only endpoint may still negotiate classical key establishment.

### nginx / reverse proxy

Example for a compatible nginx build using OpenSSL 3.5+:

```nginx
ssl_protocols TLSv1.3 TLSv1.2;
ssl_ecdh_curve X25519MLKEM768:X25519:secp256r1:secp384r1;
ssl_ciphers ECDHE+AESGCM:ECDHE+CHACHA20;
```

The `ssl_ciphers` example applies to TLS 1.2 and earlier, not TLS 1.3. TLS 1.3 cipher controls depend on the nginx/OpenSSL build. Validate `nginx -t`, reload safely and test from actual client networks. On an internal service where all peers support the hybrid group, use TLS 1.3 and a hybrid-only group allowlist after testing.

### Elixir / Erlang (Phoenix, Cowboy, Bandit)

OTP 29 prefers the hybrid group by default, subject to crypto-library support. If explicitly configuring TLS, pass the supported group options through the actual HTTP adapter to Erlang `:ssl`:

```elixir
# Example :ssl options; adapter-specific placement may differ.
tls_options = [
  certfile: "/etc/ssl/fullchain.pem",
  keyfile: "/etc/ssl/privkey.pem",
  versions: [:"tlsv1.3", :"tlsv1.2"],
  supported_groups: [:x25519mlkem768, :x25519, :secp256r1, :secp384r1]
]
```

For Bandit, Cowboy, Mint and Finch, confirm how the adapter/client forwards SSL options in your installed version. If a load balancer terminates TLS, the relevant public-facing configuration lives there, not in Phoenix. Check outbound HTTPS and internal service connections independently.

### Python

When a reverse proxy terminates TLS, configure the proxy first. For Python 3.15+ linked to a PQ-capable OpenSSL:

```python
import ssl

ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
ctx.minimum_version = ssl.TLSVersion.TLSv1_3
ctx.set_groups("X25519MLKEM768:X25519:P-256:P-384")
ctx.load_cert_chain("fullchain.pem", "privkey.pem")
```

Use the context with the actual server's supported TLS configuration. For outbound clients, preserve hostname verification and trusted CA validation. Python 3.15 adds `SSLSocket.group()` for inspecting negotiated key establishment [8]. Older builds may inherit OpenSSL defaults but need verification.

### Verify negotiation and interoperability

Use a current OpenSSL client with an appropriate trust store. Test the normal handshake first, then constrain the client to the required group:

```bash
openssl s_client -connect example.com:443 -servername example.com \
  -tls1_3 -verify_hostname example.com -verify_return_error -brief </dev/null

openssl s_client -connect example.com:443 -servername example.com \
  -tls1_3 -groups X25519MLKEM768 \
  -verify_hostname example.com -verify_return_error -brief </dev/null
```

Look for TLS 1.3, successful certificate verification and `X25519MLKEM768` in the negotiated group output (the exact label varies by version). A restricted-group test establishes capability, not what clients normally negotiate. For CI, assert both successful verification and the expected group; add a negative test for disallowed classical-only groups on strict internal endpoints. Supply the private trust store when testing private PKI.

Larger ClientHello and authentication messages can reveal proxy, MTU, middlebox, QUIC and mobile network issues. Measure connection failures, latency and handshake CPU before and after rollout. Test resumption and PSK behavior too: ensure resumed sessions meet the intended security policy and rotate tickets when changing profiles. Avoid sending sensitive or replayable operations through TLS 0-RTT.

## 7. Secure SSH

SSH key exchange and SSH authentication are separate. OpenSSH 10.0 prefers `mlkem768x25519-sha256`; 10.1 adds a client warning when classical key establishment is selected. OpenSSH 10.6 enables the hybrid ML-DSA-44/Ed25519 signature algorithm and server-side weak-crypto logging [6].

```bash
ssh -Q kex | grep -E 'mlkem|sntrup'
ssh -Q key | grep mldsa
ssh -v user@example.com
```

Inspect `kex: algorithm:` and the selected host key/authentication algorithms separately. Confirm both user and host authentication; upgrading one does not upgrade the other.

On clients and servers you control, start with a PQ-preferred policy:

```sshconfig
Host *.internal.example.com
    KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,curve25519-sha256
```

The example permits classical fallback. For a tested controlled host set, remove the classical group to require PQ key establishment. Check effective settings with `ssh -G host` and `sshd -T`; use `sshd -t` and maintain a recovery path before changing server policies.

Keep Ed25519 or hardware-backed authentication keys where providers have not adopted PQ signatures. Pilot hybrid keys on compatible internal servers:

```bash
ssh-keygen -t mldsa44-ed25519 -f ~/.ssh/id_pq_pilot
```

Regenerate keys created with OpenSSH's earlier experimental variant if migrating to the 10.6 format. Distribute and verify new host keys through a trusted channel; do not disable host key checking. Upgrade Git hosting, bastions, SFTP and automation clients independently. Provider support and organization-specific policies change; use actual handshake tests instead of a static vendor support assumption.

## 8. Secure cloud infrastructure

Map each termination and re-encryption boundary. Hybrid TLS at the public edge does not automatically secure origin, service or database connections.

```text
Browser / API client
  |  1. Public TLS
CDN / WAF (e.g., Cloudflare)
  |  2. Origin TLS
AWS ALB / NLB
  |  3. Backend connection
Application / ECS containers
  |  4. Outbound TLS, internal services and data connections
Databases, caches, APIs and managed services
```

| Component | Practical action |
| --- | --- |
| CDN/WAF | Confirm public-edge hybrid TLS and actual client adoption. |
| CDN-to-origin | Enable hybrid origin TLS; evaluate PQ mutual authentication where supported. |
| ALB/NLB | Select compatible PQ TLS listener policies; inspect downstream transport separately. |
| ECS / Kubernetes | Upgrade base images, language runtimes, service mesh, ingress/egress proxies and workload identity libraries. |
| AWS APIs / SDKs | Check endpoint capability and the SDK's actual TLS transport. |
| Databases/cache | Check engine/client support, negotiated groups and server identity verification. |
| Backups / KMS | Inspect data encryption, key wrapping, recovery and historical wrapped keys. |
| Terraform / CI | Manage approved configurations as code, test handshakes and track exceptions. |

### AWS load balancers

AWS documents PQ policies for ALB HTTPS and NLB TLS listeners. The restricted compatibility policy permits hybrid and classical TLS 1.3 and TLS 1.2 with ECDHE/AEAD suites [12]. Example ALB listener:

```hcl
resource "aws_lb_listener" "https" {
  load_balancer_arn = aws_lb.main.arn
  port              = 443
  protocol          = "HTTPS"
  ssl_policy        = "ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09"
  certificate_arn   = aws_acm_certificate.main.arn

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.app.arn
  }
}
```

If legacy TLS 1.2 is unnecessary, evaluate `ELBSecurityPolicy-TLS13-1-3-PQ-2025-09`. Both examples still allow classical groups; neither establishes PQ-only enforcement or CNSA compliance. Verify listener availability, backend policy and actual negotiations. An ALB HTTPS target connection also has its own certificate-validation behavior; do not assume it provides authenticated mTLS to the workload. Use an appropriate architecture where authenticated backend TLS is required.

### Cloudflare

Cloudflare documents PQ key agreement to origin servers and ML-DSA support for Authenticated Origin Pulls (AOP) and Custom Origin Trust Stores (COTS) [13]. Where compatible with your service plan and origin implementation, enable PQ key agreement, use Full (strict) mode with appropriate trust, and test both directions of authentication. AOP authenticates Cloudflare to the origin; COTS supports origin authentication to Cloudflare. A PQ-capable direct origin or proxy is required; do not assume an AWS ALB or any other intermediate service supports the same certificate/profile.

## 9. Migrate private PKI, identity and software signing

Do not postpone internal authentication until public browser certificates are available. The NSA advises preparing PQ roots of trust and updating credentials, verifiers and signing processes [1, pp. 2–3]. For enterprise/private TLS, ML-DSA in X.509 is specified in RFC 9881; certificate support alone does not establish TLS signature interoperability [14].

### Internal CA migration

1. Inventory CAs, issuing intermediates, trust stores, certificate formats, renewal pipelines, HSMs and relying parties.
2. Establish a separate pilot ML-DSA CA using maintained software and appropriate protected keys. Use ML-DSA-65/87 for commercial testing; ML-DSA-87 is the CNSA target.
3. Distribute new trust anchors to test clients before issuing production credentials. Test full certificate chains, CertificateVerify, mTLS in both directions, revocation, expiry, renewal and rollback.
4. Use parallel trust during a controlled transition. Where a standardized hybrid signature format is necessary, choose one supported by all verifiers; do not invent a composite signature scheme.
5. Rotate production credentials in stages, verify which chains are in use and remove old anchors only after migration and recovery testing. A classical root with a PQ leaf is not a fully PQ trust chain.

### Software supply chain

Inventory every signing and verification step: CI release artifacts, container images, package repositories, build provenance, firmware, update manifests and secure boot. Start with long-lived keys and update mechanisms that cannot easily be replaced.

Upgrade verifiers before relying on new signatures. Use supported standardized signature containers and explicit verification policy. If dual signing is used, define whether both signatures are required during the transition and prevent downgrade to classical-only authentication when PQ protection is mandatory. For LMS/XMSS, protect the signing state across concurrency, backup and failover: reusing state can compromise security. Test end-to-end release and recovery workflows before removing classical trust.

For long-lived signed documents, retain trusted timestamps and validation evidence and plan renewal or archival re-signing before algorithms become unacceptable. A new signature does not automatically repair an already compromised historical signature.

### Identity and application signatures

Inventory JWT/OIDC, SAML, client credentials, workload identities, API signing and WebAuthn/security keys. Assess actual issuer and verifier support for PQ algorithms. Use short token lifetimes, explicit algorithm allowlists, verified issuer/audience, managed key rotation and interoperable formats. Use opaque tokens where appropriate for long-lived access. Symmetric token authentication does not have the same RSA/ECC vulnerability but changes trust and key-sharing assumptions. Do not substitute it blindly for asymmetric authentication.

## 10. Application encryption and cryptographic agility

Prefer established platform encryption and managed KMS rather than building new cryptographic protocols. ML-KEM encapsulates a shared secret; it is not an RSA-style arbitrary-message encryption algorithm. For public-key encryption use a standardized KEM/KDF/AEAD construction with the correct context binding, authentication requirements and nonce handling.

Keep strong symmetric encryption where appropriate. Identify RSA/ECDH-wrapped data keys, historical backups and encrypted archives; migrate key wrapping or re-encrypt where required by the threat model. Rewrapping a key cannot undo exposure of a previously captured vulnerable envelope.

| Design area | Engineering recommendation |
| --- | --- |
| Stored encrypted/signed objects | Include version, algorithm identifier and key identifier; authenticate relevant metadata. |
| Key management | Support rotation, overlapping keys and retirement with access controls and audit logs. |
| Database schema | Avoid fixed-length assumptions based on classical key/signature sizes. |
| Protocol negotiation | Use allowlists, minimum security levels and downgrade resistance; never trust an unvalidated algorithm identifier. |
| Library integration | Use maintained APIs and standard formats rather than custom primitives or hybrid combiners. |
| Infrastructure | Store crypto policy in reviewed infrastructure-as-code; automate certificate and trust distribution. |
| Performance | Test larger keys, signatures, certificates, tokens, TLS handshakes and appliance limits. |
| Archives | Preserve algorithm/key metadata and an upgrade path for long-lived verification evidence. |

The goal is to make future cryptographic changes managed migrations rather than application redesigns. Avoid assuming today's preferred algorithm is the final one.

## 11. Contain legacy systems and measure progress

For systems that cannot be upgraded, record the product, owner, affected algorithms, data exposure, business impact, proposed replacement, compensating controls, deadline and approving risk owner. Restrict access, segment networks, reduce exposure and use an authenticated PQ-capable gateway where appropriate. A gateway does not magically secure the legacy traffic beyond it; document residual exposure.

Build live detection into your observability platform. Inspect TLS protocol, negotiated key establishment, ciphers and verification status; SSH KEX and host/user authentication; certificate-chain algorithms and age; code-signature validation; and VPN security associations. TLS 1.3 encrypts certificate messages, so passive network monitoring alone cannot enumerate all authentication algorithms. Use endpoint telemetry and active tests. Avoid logging secrets, tokens or sensitive plaintext.

| Metric | Suggested target |
| --- | --- |
| Public TLS termination points supporting hybrid PQ key establishment | 100% of eligible endpoints |
| Controlled TLS/SSH sessions negotiating required PQ key establishment | 100% of in-scope sessions after compatibility rollout |
| Public traffic actually negotiating PQ groups | Track percentage and trend; do not confuse with endpoint capability |
| Critical services with current cryptographic inventory | 100% |
| Expired crypto exceptions or unowned high-risk systems | 0 |
| Deprecated cryptography in live traffic | 0, excluding documented temporary exceptions |
| Certificate renewal automation | 100% where supported |
| Critical signing systems with tested verifier migration plans | 100% |

Add CI checks that verify normal negotiation, expected hybrid capability and rejection of disallowed groups, plus signature and certificate validation tests. Collect policy snapshots and rollback plans. Review metrics and exceptions regularly with platform, application and security owners.

## 12. Things we're waiting for

**Status snapshot: December 3, 2026.** Distinguish production availability from announced plans and draft standards. Provider and platform support changes rapidly; reevaluate this table at each release or quarterly security review. None of these dependencies prevents starting hybrid key establishment or the internal migration work above.

| Dependency | Status / what is still needed | What to do meanwhile |
| --- | --- | --- |
| Chrome Merkle Tree Certificates | Chrome's draft Quantum-resistant Root Program is MTC-based; broad production default trust and interoperable deployment remain the milestones [15]. | Track the root program; keep current public certificates and enable hybrid TLS. |
| IETF PLANTS MTC specification | Internet-Draft revision `-09` was published December 2, 2026; final standard and related operational specifications remain to be tracked [16]. | Follow PLANTS; avoid hard-coding draft wire formats. |
| Let's Encrypt MTC issuance | Published targets: staging in late 2026, production-ready environment in 2027. These are roadmap targets, not verified launch dates [17]. | Automate ACME; test staging and client upgrades when offered. |
| Other public CAs, browsers and TLS clients | Broad cross-platform trust, issuance, certificate selection, revocation and tooling are ecosystem-dependent. | Test supported clients and maintain classical public certificate compatibility. |
| Conventional PQ X.509 public trust | Chrome's draft public root program excludes conventional PQ X.509 from its default trust path; other policies may differ [15]. | Do not assume standard ML-DSA X.509 is publicly trusted. |
| ACME, TLS libraries and reverse proxies | MTC support needs compatible issuance, renewal and handshake implementations. | Keep tooling current and automate renewal; budget for changes beyond a config switch. |
| Private PKI | Available in compatible stacks, including Chrome 150 private ML-DSA trust support per its draft policy; wider tooling/HSM interoperability remains [14–15]. | Pilot now; no dependency on public MTC deployment. |
| SSH authentication at hosting/cloud providers | OpenSSH implementation is available; acceptance and host-key deployment are provider-specific [6]. | Keep approved classical keys; enable hybrid KEX now. |
| JWT/OIDC, identity and hardware keys | PQ algorithm support in issuers, verifiers, token formats and hardware varies. | Short lifetimes, rotation and explicit algorithm policy. |
| Software signing / package managers | End-to-end interoperable signing formats and verifier adoption remain vendor-specific. | Upgrade verifiers and pilot PQ signing now. |
| HSMs, KMS, TPMs, secure boot and appliances | PQ support and applicable validation depend on model, firmware and service provider. | Inventory, obtain vendor roadmaps and include requirements in procurement. |
| VPN / IPsec and Wi-Fi | Standardized, interoperable profiles and compatible firmware across peers vary. | Pilot compatible deployments; isolate and plan upgrades for legacy peers. |
| FN-DSA / Falcon | Track FIPS 206 and implementation maturity; no final publication status asserted here. | Use standardized ML-DSA or suitable SLH-DSA now. |
| FIPS validation | Availability is module/version/operating-environment dependent. | Verify CMVP listings and security policy when validation is required. |

### Why Merkle Tree Certificates matter

Classical certificate chains contain several signatures and keys. Straightforward substitution of larger post-quantum keys and signatures can substantially increase TLS handshake sizes. MTCs address that overhead by integrating public certificate logging into issuance and allowing certificates to be authenticated through Merkle inclusion proofs and separately distributed trusted tree information. The common case can avoid repeatedly transmitting CA signatures; the server still needs to prove possession of its own authentication key. Standalone forms handle clients that do not have sufficiently current tree information [15–17].

Chrome's October 28, 2026 draft policy (v0.4.0) describes MTC CAs and mirroring cosigners for its default PQ trust program. It explicitly distinguishes that public program from private enterprise PKI, for which conventional ML-DSA X.509 is supported in Chrome 150. This is why private PKI pilots should proceed independently of the Web PKI transition.

The adoption gate is not merely Chrome shipping a browser update. Confirm finalized protocol and root policies, production CA issuance, ACME client support, deployed server/TLS library support, compatible relying parties, and operational renewal/revocation monitoring before switching public endpoints.

## 13. Implementation roadmap

The timeframes below are proposed internal engineering targets, not deadlines in the NSA advisory. Adapt them to exposure, risk and system ownership.

### Phase 1 — Do now (first 30 days)

- [ ] Assign owners and inventory public-key, symmetric and signing dependencies.
- [ ] Prioritize data requiring long-term confidentiality, public endpoints and shared infrastructure.
- [ ] Upgrade supported cryptographic libraries, runtimes, images and appliances.
- [ ] Enable hybrid TLS at each eligible public termination and origin boundary.
- [ ] Enable hybrid SSH key establishment across controlled systems.
- [ ] Verify normal and forced-group negotiation; remove deprecated options.
- [ ] Record unsupported products and approve time-limited mitigations.

### Phase 2 — Prepare and migrate (next 90 days)

- [ ] Extend PQ key establishment to internal and outbound connections.
- [ ] Pilot ML-DSA private PKI and test trust rollover and mTLS.
- [ ] Upgrade software signing verifiers; pilot compatible PQ signing.
- [ ] Review key wrapping, data-at-rest encryption and historical archives.
- [ ] Automate certificate renewal and trust updates.
- [ ] Implement application crypto agility and verify larger format limits.
- [ ] Add CI negotiation tests, production monitoring and exception tracking.
- [ ] Segment legacy systems and establish vendor/procurement requirements.

### Phase 3 — Adopt remaining ecosystem capabilities

- [ ] Deploy publicly trusted MTCs when issuance and client/server support are ready.
- [ ] Migrate SSH host and user authentication where supported.
- [ ] Adopt interoperable PQ identity, JWT and artifact-signature formats.
- [ ] Complete hardware, firmware, HSM and VPN migration.
- [ ] Remove classical-only fallbacks where compatibility and applicable policy permit.
- [ ] Retire classical roots and keys after verified migration and recovery testing.
- [ ] Reassess the inventory and residual risks on a recurring basis.

## 14. References and verification notes

Primary basis: the two supplied files. External primary references were spot-checked on December 3, 2026 to confirm important standards, implementation milestones and public certificate developments. The code/configuration examples are illustrative and have not been executed against live deployments. The original draft's provider-specific feature matrix is intentionally replaced by capability checks and a dependency tracker, because provider plans, regions, packages and versions change. This document is not a compliance attestation or a claim that a particular production environment is secure.

1. NSA, *Immediate Actions to Push Toward Post-Quantum*, PP-26-4956, December 2026, supplied `CSA_Immediate_Actions_Push_Toward_PQC.PDF`, pp. 1–7. Appendix includes CNSA 2.0 and 1.0 algorithm tables.
2. NIST, [IR 8547: Transition to Post-Quantum Cryptography Standards](https://csrc.nist.gov/pubs/ir/8547/final), final October 27, 2026; see also [NIST PQC project](https://csrc.nist.gov/projects/post-quantum-cryptography).
3. IETF, [RFC 10024: Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html), and [RFC 10042: ML-KEM Hybrid Key Exchange for SSH](https://www.rfc-editor.org/info/rfc10042/).
4. NIST, [FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final), [FIPS 205 (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final), and [SP 800-208 (stateful hash-based signatures)](https://csrc.nist.gov/pubs/sp/800/208/final).
5. OpenSSL, [3.5 series release notes](https://openssl-library.org/news/openssl-3.5-notes/) and [`s_client` documentation](https://docs.openssl.org/3.5/man1/openssl-s_client/).
6. OpenSSH, [Post-Quantum Cryptography](https://www.openssh.org/pq.html) and [10.6 release notes](https://www.openssh.org/txt/release-10.6).
7. Erlang/OTP, [OTP 29.0 release notes](https://www.erlang.org/patches/OTP-29.0) and [SSL standards compliance](https://www.erlang.org/doc/apps/ssl/standards_compliance.html).
8. Python, [What's new in Python 3.15 — SSL](https://docs.python.org/3.15/whatsnew/3.15.html#ssl).
9. Node.js, [v22.20.0 release notes](https://nodejs.org/en/blog/release/v22.20.0) and [v24.5.0 release notes](https://nodejs.org/en/blog/release/v24.5.0).
10. Oracle, [JDK 27 release notes](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html) (JEP 527).
11. Go, [Go 1.24 release notes](https://go.dev/doc/go1.24).
12. AWS, [ALB security policies](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html) and [NLB security policies](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/describe-ssl-policies.html).
13. Cloudflare, [Post-quantum between Cloudflare and origin servers](https://developers.cloudflare.com/ssl/post-quantum-cryptography/pqc-to-origin/).
14. IETF, [RFC 9881: ML-DSA in X.509 certificates](https://www.rfc-editor.org/info/rfc9881/).
15. Chrome, [Draft Quantum-resistant Root Program Policy, v0.4.0](https://googlechrome.github.io/chromerootprogram/cqrp/draft-policy/), October 28, 2026.
16. IETF PLANTS, [Merkle Tree Certificates, draft revision 09](https://datatracker.ietf.org/doc/html/draft-ietf-plants-merkle-tree-certs-09), December 2, 2026; [working group documents](https://datatracker.ietf.org/wg/plants/documents/).
17. Let's Encrypt, [A Post-Quantum Future for Let's Encrypt](https://letsencrypt.org/2026/06/03/pq-certs), June 3, 2026.
18. CISA, NSA and NIST, [Quantum readiness and cryptographic discovery](https://www.cisa.gov/resources-tools/resources/quantum-readiness-migration-post-quantum-cryptography).
19. Original supplied draft, `Post-Quantum Crypto A Practical Guide for Developers.md`, December 3, 2026; source for the initial runtime matrix and application examples.

---

**Engineering takeaway:** Protect new data in transit now, modernize trust and signing wherever you control the ecosystem, and make the remaining changes routine through crypto agility, automation and continuous verification.
