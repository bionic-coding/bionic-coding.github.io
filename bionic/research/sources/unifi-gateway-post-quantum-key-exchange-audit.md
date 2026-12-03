---
title: "UniFi Gateway Remote Access and Tunnels: Post-Quantum Key-Exchange Audit (as of 3 December 2026)"
slug: unifi-gateway-post-quantum-key-exchange-audit
type: source
source_url: null
source_date: 2026-12-03
author: null
captured_at: 2026-12-03
last_source_check: 2026-12-03
raw_path: research/raw/2026-12-03/unifi-gateway-post-quantum-key-exchange-audit/
previous_captures: []
static: false
tags: [post-quantum, unifi, vpn, wireguard, ipsec, ssh, security]
---

Capture method: a research report pasted by the user on 2026-12-03. A separate research session with web access produced it from an audit prompt that asked for primary sources and a verdict on each claim. It is a secondary source: this wiki has not fetched any URL it cites. The body below is the pasted text verbatim.

# UniFi Gateway Remote Access and Tunnels: Post-Quantum Key-Exchange Audit (as of 3 December 2026)

No remote-access, tunnel or management feature on a current UniFi gateway offers a verifiable post-quantum or hybrid key exchange today. The only quantum mitigation you can actually configure inside UniFi is the optional per-peer WireGuard pre-shared key, which is a symmetric add-on and not a post-quantum key exchange. Everything else (IPsec, L2TP, OpenVPN, SSH, HTTPS, Teleport, Site Magic, cloud access) uses a classical key exchange. Either Ubiquiti's own sources do not name the algorithm, or the shipped package versions predate post-quantum support.

## TL;DR

- **Inside UniFi, only one control exists.** The WireGuard server and WireGuard client both accept an optional per-peer pre-shared key (PSK). It is the only setting in the UniFi UI that adds protection against a future quantum attacker decrypting recorded traffic. It is not a post-quantum key exchange. Its protection depends on the PSK never leaking, and the controller stores the PSK in clear text.
- **Shipped packages appear to predate post-quantum support.** A user posted `dpkg -l` output from UniFi OS 5.1.31 (6 September 2026, community-reported, unverified) showing OpenSSH 8.4p1 and OpenSSL 1.1.1w. Upstream, post-quantum SSH by default arrived in OpenSSH 10.0 and ML-KEM TLS in OpenSSL 3.5. No current strongSwan or OpenVPN version could be verified. Ubiquiti has published no post-quantum statement or roadmap, and no staff reply was found.
- **Real post-quantum or hybrid key exchange means terminating the tunnel on a host you control behind the gateway.** Three options work today: strongSwan 6.x with `x25519-ke1_mlkem768`, OpenVPN 2.7 on OpenSSL 3.5 with `tls-groups X25519MLKEM768:X25519`, or an OpenSSH 10.x jump host. In each case the gateway only port-forwards the traffic.

## Key Findings

**Firmware checked.** Ubiquiti's UDM-SE download page lists UniFi OS 6.0.19, 6.0.17 and 5.1.35, with 5.1.35 dated 4 November 2026. The page does not say which of these is stable and which is Early Access, so treat that split as "cannot verify". UniFi Network Application 10.6.106 is the newest 10.x build seen in the sources; a Terraform provider release verified the WireGuard PSK toggle on it. Third-party blogs report UniFi Network 11 as an Early Access release on 2 October 2026 and Network 11.1 in December 2026; I could not open the official Network 11 release notes. Package versions below come from one community post on UniFi OS 5.1.31. I found nothing for 6.0.x.

**Summary table**

| # | Feature | Default key exchange | PQ / hybrid available? | Where configured | Verify a live session | Main source |
|---|---|---|---|---|---|---|
| 1 | WireGuard VPN server | Noise IK handshake, Curve25519 ECDH | No PQ key exchange. Optional per-peer PSK only (yes, in UI) | Settings > VPN > VPN Server > WireGuard > client > Pre-Shared Key toggle | `wg show` on gateway (community-reported available) | wireguard.com/protocol; Terraform provider docs; help.ui.com WireGuard Server |
| 2 | WireGuard VPN client | Curve25519 | No PQ key exchange. PSK accepted (yes, in config file or manual field) | Settings > VPN > VPN Client > WireGuard | `wg show` | help.ui.com WireGuard VPN Client |
| 3 | Teleport | WireGuard (Curve25519) | No. PSK use cannot verify | Settings > VPN > Teleport; WiFiman app | `wg show` (look for a `preshared key` line on the Teleport peer) | help.ui.com Teleport VPN |
| 4 | Identity One-Click VPN | WireGuard or OpenVPN (admin choice) | No. Cannot verify PSK or TLS groups | UID / Settings > Identity > One-Click VPN | `wg show`; endpoint logs | help.ui.com UID One-Click VPN articles |
| 5 | OpenVPN server and client | TLS control-channel ECDHE/DHE (group cannot verify) | Cannot verify; no ML-KEM expected with OpenSSL 1.1.1 | Settings > VPN; client accepts uploaded .ovpn | OpenVPN log "Control Channel:" line | community.openvpn.net PQCryptoOpenVPN; SNBForums (community) |
| 6 | L2TP/IPsec server | IKEv1 with PSK, classical DH (group cannot verify) | No. RFC 9370 and RFC 8784 are IKEv2-only | Settings > VPN > VPN Server > L2TP | `ipsec statusall` / `swanctl --list-sas` (availability cannot verify) | help.ui.com L2TP/WireGuard FAQ |
| 7 | IPsec site-to-site (IKEv1/IKEv2) | Classical DH/ECDH, user-selected DH group (Group 14 commonly recommended) | No in UI. strongSwan version cannot verify | Settings > VPN > Site-to-Site > IPsec > Advanced | `swanctl --list-sas` or `ipsec statusall` | help.ui.com IPsec articles; strongSwan 6.0.0 notes |
| 8 | Site Magic SD-WAN | WireGuard (Curve25519) | No. PSK cannot verify | unifi.ui.com Site Manager > SD-WAN | `wg show` on each gateway | ui.com Trust Center |
| 9 | Remote management (unifi.ui.com) | Cannot verify (WebRTC tunnel per old community writeup) | Cannot verify | Settings > Control Plane > Console > Remote Management | Browser devtools / `openssl s_client` against unifi.ui.com | community/third-party only |
| 10 | Local HTTPS and SSH | SSH: classical (not PQ, per user warnings). HTTPS: classical TLS | No (community-reported OpenSSH 8.4p1, OpenSSL 1.1.1w) | SSH toggle in console settings; HTTPS always on LAN | `ssh -v`; `openssl s_client -groups X25519MLKEM768` | community.ui.com dpkg post; openssh.org release-10.0; OpenSSL 3.5.0 notes |

## Details

### 1. WireGuard VPN server

- **A. Protocol and key exchange.** WireGuard's handshake mixes long-term and ephemeral Curve25519 Diffie-Hellman values in a Noise IK pattern. The WireGuard protocol page describes the PSK as an optional extra symmetric layer; when no PSK is set, the PSK value is all zeros. Ubiquiti's help article only says WireGuard uses private and public keys, and the default port is UDP 51820.
- **B. Underlying software.** Cannot verify. No Ubiquiti source says whether the gateway uses the WireGuard kernel module or wireguard-go, or which version. Community posts show `wg show` running on a UCG-Ultra. Run `wg --version`, `modinfo wireguard` and `lsmod | grep wireguard` over SSH.
- **C. PQ or hybrid support.** WireGuard has no PQ key exchange. The optional preshared key is supported by every WireGuard implementation, because it is part of the protocol.
- **D. Exposure in the product.** Yes, the PSK is exposed in the UI. The community Terraform provider documents the PSK as "the UI's Pre-Shared Key toggle" on each WireGuard client. It also says "the controller stores and returns it in clear text." The go-unifi issue #79 confirms the field end to end: with the key set through the API, a client with a matching PresharedKey completes the handshake, and without it there is no handshake. Because the PSK is a native setting, it survives firmware updates. One thing can erase it: a third-party API or Terraform write that omits the field, before the provider fix of October 2026.
- **E. Verification.** Run `wg show` on the gateway. A peer with a PSK shows `preshared key: (hidden)`. A community walkthrough on a UCG-Ultra shows exactly this output.
- **F. Vendor position.** No Ubiquiti statement found. The user thread "Post-Quantum Encryption Roadmap" (opened 29 March 2026) asks about WireGuard post-quantum support, and one user writes "Adding PSK to wireguard should be cheap". No staff reply was visible (community-reported, unverified).
- **G. Recommended setting.** Enable Pre-Shared Key on every client. Distribute each client config out of band, in person or by an end-to-end-encrypted channel, never by email. Rotate PSKs periodically. Residual risk: the handshake is still classical Curve25519, the PSK is stored in clear text on the controller and in the client config file and QR code, and there is no forward secrecy with respect to the PSK.

### 2. WireGuard VPN client

- **A.** Same as item 1: Curve25519.
- **B.** Same as item 1; cannot verify.
- **C.** PSK only.
- **D.** Yes. The help article "UniFi Gateway - WireGuard VPN Client" lists `PresharedKey` as "an optional base64 key" in the uploadable configuration file, alongside the manual fields. The PSK only helps if the VPN provider issues one. Some providers run the post-quantum PSK exchange inside their own app: Mullvad's blog (9 January 2025) puts it at Settings → VPN settings → WireGuard settings → Quantum-resistant tunnel. A static UniFi WireGuard client config cannot do this, so check whether your provider's config file carries a PSK at all.
- **E.** `wg show` (look for the `preshared key` line under the client interface).
- **F.** None found.
- **G.** Use a provider that issues a per-client PSK, or a provider that runs its own post-quantum layer. Pair this with the Kill Switch on the policy-based route (see Claims).

### 3. Teleport

- **A.** WireGuard. The help article states "Teleport uses the Wireguard VPN to encrypt your traffic." So the key exchange is Curve25519.
- **B.** Cannot verify (same as item 1). The client side is the WiFiman app.
- **C.** No PQ key exchange. Whether Teleport sets a PSK: cannot verify. No Ubiquiti source says either way.
- **D.** No PSK or crypto setting is exposed. Teleport is described as zero-configuration.
- **E.** `wg show` on the gateway during an active Teleport session. If the Teleport peer has no `preshared key` line, no PSK is in use.
- **F.** None found.
- **G.** For quantum-sensitive users, prefer the WireGuard server with a PSK (item 1) over Teleport. Teleport invitations expire after 24 hours and work on one device at a time; that limits who can join but does nothing for key-exchange strength.

### 4. Identity / One-Click VPN (UniFi Identity Endpoint)

- **A.** Ubiquiti's UID Enterprise article says "UniFi Identity currently supports OpenVPN and WireGuard VPN". The troubleshooting article lists WireGuard on port 51820 and OpenVPN on port 10118, and notes WireGuard does not support TCP. With WireGuard the key exchange is Curve25519; with OpenVPN it is TLS ECDHE or DHE, group not documented.
- **B.** Cannot verify.
- **C.** No PQ key exchange. PSK and TLS-group settings: cannot verify.
- **D.** None exposed in the UI sources found.
- **E.** `wg show` on the console for WireGuard sessions. Check the Identity Endpoint app's logs for OpenVPN.
- **F.** None found.
- **G.** If you need the PSK mitigation, use the manual WireGuard server instead. Residual risk: classical key exchange only.

### 5. OpenVPN server and OpenVPN client

- **A.** OpenVPN's control channel is TLS. The key agreement is whatever group the linked TLS library negotiates. The UniFi default `tls-groups` value is not documented, so this is cannot verify.
- **B.** Cannot verify. The only lead is an SNBForums thread (2026; community-reported, unverified) in which users say "I believe they use 2.5.x version currently" and describe "a custom (UI) build of OpenVPN 2.5." One user also says Ubiquiti moved to 2.6.x for DCO, which conflicts. The TLS library is plausibly the system OpenSSL 1.1.1w reported in item 10, but that is unverified.
- **C.** Upstream support for X25519MLKEM768: OpenVPN's PQCryptoOpenVPN wiki says the key agreement is set with `tls-groups X25519MLKEM768`. OpenVPN 2.7.0+ logs "key agreement: X25519MLKEM768". This requires OpenSSL 3.5+, whose default TLS key shares offer X25519MLKEM768 and X25519. A build linked against OpenSSL 1.1.1 cannot negotiate ML-KEM.
- **D.** Not in the UI. The OpenVPN client accepts an uploaded .ovpn file. Whether a `tls-groups` line in that file is honoured: cannot verify. Even if it were, the library (above) would likely reject ML-KEM groups.
- **E.** Read the OpenVPN log on the gateway (path cannot verify; try `ps aux | grep openvpn` to find the config and log). Look for the `Control Channel: TLSv1.3, cipher …` line. Only 2.7.0+ prints `key agreement:`. On the remote peer, if it runs OpenVPN 2.7+, its own log shows the negotiated group.
- **F.** None found.
- **G.** Prefer WireGuard with a PSK over OpenVPN on UniFi. If you need OpenVPN with PQ, run OpenVPN 2.7 on OpenSSL 3.5 on a host behind the gateway (see Alternatives).

### 6. L2TP/IPsec server

- **A.** L2TP over IPsec authenticated by a pre-shared key; the UniFi help center classes L2TP as a traditional VPN. Classic L2TP/IPsec uses IKEv1, and the DH group used by UniFi cannot be verified.
- **B.** Cannot verify (presumably the same IKE daemon as item 7). On UniFi OS 1.x, user logs showed strongSwan 5.7.1 (2021–2022, community-reported). There is no current data.
- **C.** No. RFC 9370 (multiple key exchanges) and RFC 8784 (post-quantum PPKs) are IKEv2 mechanisms, and L2TP/IPsec clients negotiate IKEv1. The IPsec PSK only authenticates IKE. It is not mixed into keys the way an RFC 8784 PPK is.
- **D.** Nothing exposed.
- **E.** `ipsec statusall` or `swanctl --list-sas` over SSH, if present (cannot verify).
- **F.** Ubiquiti's WireGuard help article says L2TP is "losing support on several different operating systems". It says nothing about quantum.
- **G.** Disable the L2TP server. Use WireGuard with a PSK.

### 7. IPsec site-to-site (IKEv1 and IKEv2)

- **A.** The UI exposes Key Exchange Version (IKEv1 or IKEv2), Encryption, Hash and DH Group. Ubiquiti's UMR IPsec article recommends "DH Group: 14" and "IKEv2 and PFS are recommended". The key exchange is classical finite-field or elliptic-curve Diffie-Hellman in the chosen group.
- **B.** Cannot verify for UniFi OS 5.x/6.x. The last observed version was strongSwan 5.7.1 on UniFi OS 1.x (community logs, 2021–2022). A 2026 community feature request asks Ubiquiti to move to strongSwan 6.1. That implies, but does not prove, that 6.x is not shipped.
- **C.** Upstream: strongSwan 6.0.0 (3 December 2024) added RFC 9370 multiple key exchanges and ML-KEM. Proposals such as `x25519-ke1_mlkem768` add ML-KEM-768 after X25519. ML-KEM for IKEv2 is draft-ietf-ipsecme-ikev2-mlkem-09 (5 July 2026). Secondary sources say the IESG approved it in July 2026 and it is in the RFC Editor queue; I found no RFC number. RFC 8784 PPK support in UniFi: none exposed. Which strongSwan version ships: cannot verify. Any strongSwan 5.x lacks RFC 9370.
- **D.** Not in the UI. The DH-group dropdown offers only classical groups in the sources seen. A hand-edited swanctl/ipsec config over SSH would be an unsupported edit and is likely to be overwritten on reprovision. Cannot verify whether it persists.
- **E.** Over SSH, run `swanctl --list-sas`, which shows the IKE and CHILD SA proposals including the DH or KE group, or `ipsec statusall`. Which tool exists on current firmware: cannot verify. Run `which swanctl ipsec` and `ipsec --version`.
- **F.** None from staff. User feature requests in 2026 ask for strongSwan 6.1, ML-KEM-1024 and CNSA 2.0; no staff reply was found (community-reported).
- **G.** Use IKEv2 with the strongest DH group both peers support, PFS on, and a long random PSK or certificates. Residual risk: fully classical key exchange. A recorded tunnel is exposed to a future quantum attacker, whatever AES key size you pick.

### 8. Site Magic SD-WAN and other Ubiquiti-managed site-to-site

- **A.** Ubiquiti's Trust Center says Site Magic "Uses WireGuard to establish direct, peer-to-peer tunnels between sites." So the key exchange is Curve25519. The Trust Center also says traffic does not pass through Ubiquiti's cloud; the cloud is used for setup and coordination.
- **B.** Cannot verify (as item 1).
- **C.** No PQ key exchange. PSK: cannot verify.
- **D.** No crypto settings exposed in the sources found. SD-WAN configurations are stored in Ubiquiti's cloud (Trust Center). Inference: Ubiquiti's cloud orchestrates key distribution. The mechanism is undocumented, so cannot verify.
- **E.** `wg show` on each gateway. Check for a `preshared key` line on the SD-WAN peers.
- **F.** None found.
- **G.** If quantum resistance between sites matters, run your own strongSwan 6.x hybrid IKEv2 tunnel between hosts behind each gateway, or a manual WireGuard server and client pair with a PSK. Residual risk if you keep Site Magic: classical key exchange, plus key orchestration you cannot audit.

### 9. Remote management through unifi.ui.com

- **A.** Cannot verify. Ubiquiti documents only the toggle: Settings > Control Plane > Console > Remote Management. Third-party guides say the console needs outbound TCP 443 and 8883. An older third-party writeup (community-reported, unverified) says a remote browser session "uses WebRTC to tunnel to the controller"; WebRTC normally uses DTLS. The negotiated groups are undocumented.
- **B.** Cannot verify.
- **C.** Cannot verify.
- **D.** You can only switch the feature on or off.
- **E.** Browser to the cloud: in Chrome, DevTools > Security shows the key exchange for the unifi.ui.com page. Or run `openssl s_client -connect unifi.ui.com:443 -groups X25519MLKEM768 -brief` from an OpenSSL 3.5 client and read "Negotiated TLS1.3 group". This only covers the browser-to-cloud leg. The console-to-cloud and WebRTC legs cannot be observed without packet capture.
- **F.** None found.
- **G.** If your threat model includes recorded management traffic, disable Remote Management. Manage over the WireGuard server with a PSK, then use local HTTPS. Residual risk: you lose cloud features such as Site Magic orchestration.

### 10. Local management: HTTPS and SSH

- **A.** SSH: classical. Users on UDM Pro SE running UniFi OS 5.x report the OpenSSH client warning "connection is not using a post-quantum key exchange algorithm" (community-reported). HTTPS: classical TLS ECDHE; the exact group cannot be verified.
- **B.** Community-reported, unverified: `dpkg -l` on a UDM Pro Max running UniFi OS 5.1.31 (posted 6 September 2026) shows Debian 11.11, `openssh-server 1:8.4p1-5+deb11u7` and `openssl 1.1.1w-0+deb11u8`. Nothing found for 6.0.x, UCG or UXG.
- **C.** SSH: mlkem768x25519-sha256 was added in OpenSSH 9.9 and became the default in 10.0, released 9 April 2025. The release notes say it "is now used by default for key agreement". OpenSSH 8.4p1 has no ML-KEM KEX. Whether it offers any sntrup variant: run `ssh -Q kex` on the gateway, or test from the client (see E). HTTPS: X25519MLKEM768 needs OpenSSL 3.5+, whose default key shares are X25519MLKEM768 and X25519; OpenSSL 1.1.1w has no ML-KEM. Whether the web server is linked to the system OpenSSL: cannot verify.
- **D.** Not in the UI. Replacing sshd or OpenSSL over SSH is unsupported and would not survive a firmware update.
- **E.** SSH: run `ssh -v root@<gateway>` and read the `kex: algorithm:` line. OpenSSH 10.1 (6 October 2025) added a client warning when a connection negotiates a non-post-quantum key agreement. It is controlled by the new WarnWeakCrypto option, which is on by default; this is quoted via secondary sites, as I did not fetch the primary release-10.1 notes. HTTPS: from an OpenSSL 3.5 machine, run `openssl s_client -connect <gateway-ip>:443 -groups X25519MLKEM768 -brief`. A handshake failure means no ML-KEM support. Without `-groups`, read "Negotiated TLS1.3 group".
- **F.** None from staff. User threads dated 29 March 2026 and 9 June 2026 request PQ SSH; no staff reply was found.
- **G.** Turn SSH off when you are not using it. Reach the HTTPS and SSH interfaces only through the WireGuard server with a PSK, never from the WAN. Residual risk: classical KEX inside the tunnel. The PSK-protected WireGuard layer is the only quantum-aware layer.

## Claims: verdicts

- **"Teleport uses WireGuard."** Confirmed. The help article "UniFi Gateway - Teleport VPN" says Teleport uses the WireGuard VPN to encrypt traffic.
- **"Standard WireGuard uses Curve25519 for key agreement and has no post-quantum key exchange of its own."** Confirmed. The WireGuard protocol page offers only an optional PSK for post-quantum resistance. Hülsing et al., "Post-quantum WireGuard" (2020), proposes a separate PQ variant precisely because standard WireGuard lacks one.
- **"The optional PSK adds protection against a later quantum attack on a recorded session."** Confirmed, with limits. The WireGuard protocol page says the PSK is mixed into the public-key cryptography as a symmetric layer "for, say, post-quantum resistance". Hülsing's ZITiS 2021 slides say the optional PSK provides confidentiality against quantum attacks.
  - What it protects: confidentiality of recorded sessions against an attacker who later breaks Curve25519 but never obtained the PSK.
  - What it does not protect: forward secrecy with respect to the PSK. The PSK is static, so if it later leaks, every recorded session that used it becomes decryptable by an attacker who can also break Curve25519. It also gives no protection against an attacker who obtains the PSK where it is stored: in clear text on the controller, according to the Terraform provider docs, and in the client config file or QR code.
- **"UniFi's WireGuard server and client let me set a PSK per peer."** Confirmed for both. On the server it is a per-client Pre-Shared Key toggle (Terraform provider docs; go-unifi issue #79). On the client it is the optional `PresharedKey` (help article "UniFi Gateway - WireGuard VPN Client"). First appearance: cannot verify exactly. The earliest release-note mention found is a Network 7.5.187 bugfix (11 October 2023), "Fixed WireGuard Pre-shared key and Public Key validation". That comes from a secondary mirror of the official notes, so the field existed by 7.5.x at the latest.
- **"Teleport does / does not use a WireGuard PSK."** Cannot verify. Check with `wg show` during a session.
- **"AES-256 on an IPsec tunnel names the traffic cipher only and says nothing about the key exchange."** Confirmed. UniFi's IPsec settings list Encryption (AES-256), Hash and DH Group as separate fields (UMR IPsec help article). The key exchange is set by the DH Group, or by additional KE methods in strongSwan 6 proposals.
- **"Disabling an outbound VPN client sends that traffic over the ISP directly unless a kill switch is configured."** Partly confirmed. The help article "UniFi Gateway - Policy-Based Routing" says that with Kill Switch disabled, if the interface goes down, traffic flows through the default interface; with it enabled, traffic stops. The feature is called **Kill Switch**, a toggle on each Policy-Based Route (formerly Traffic Routes). The article describes an interface going down. Whether administratively disabling the VPN client behaves the same way is cannot verify; test it (see below).

## Gateway models and model-family differences

- **USG, USG-Pro-4 and USG-XG-8 are end of support.** Ubiquiti's community post "UniFi Network 10.6: Final Release for Legacy USG Gateways and the Standalone Network Application" calls 10.6 the "final release compatible with the legacy UniFi Security Gateway lineup". It adds that later releases cannot adopt or manage these gateways; third-party sources date the announcement 18 September 2026. They also report no further USG firmware fixes. The USG runs an EdgeOS-derived stack, so none of the UniFi OS findings above apply to it, and it will never receive PQ updates.
- **UniFi OS gateways (UDM, UDM-Pro/SE/Max, UDR, UCG, UXG)** are the current line. UXG is described as the USG replacement. The UDM-SE download page lists UniFi OS 6.0.19, 6.0.17 and 5.1.35 (4 November 2026). Whether package versions differ between the UDM, UCG and UXG families cannot be verified: the only package data point is a UDM Pro Max on 5.1.31. The feature set is the same across UniFi OS gateways. One exception: older guides say Site Magic is limited to cloud gateways, plus a UXG Pro paired with a Cloud Key.
- **One conflict to flag.** A blog says Dream Machines are still on OS 5.x and cannot run Network 11. Yet a UniFi OS Dream Machines 6.0.17 release thread exists. Check your own console.

## Strongest mitigation inside UniFi

1. For every human remote-access path, use the **WireGuard VPN server with Pre-Shared Key enabled on every client**. Distribute configs out of band and rotate the PSKs.
2. **Disable** the L2TP server and the OpenVPN server, and keep Teleport and One-Click VPN off for sensitive users.
3. Use **IPsec site-to-site only with IKEv2, the strongest DH group and PFS**, and treat it as classical-only.
4. **Turn SSH off** except during maintenance. Reach HTTPS and SSH management only through the PSK-protected WireGuard tunnel. Consider disabling Remote Management.
5. For outbound VPN clients, enable **Kill Switch** on the policy-based route.

## Standard alternatives that do offer PQ or hybrid key exchange

- **strongSwan 6.x (IKEv2 + ML-KEM) on a host behind the gateway.** Needs strongSwan 6.0.0+ with an ML-KEM backend: the `ml` plugin, or the openssl plugin with OpenSSL 3.5+ from 6.0.2. Use proposals such as `aes256gcm16-prfsha384-x25519-ke1_mlkem768`. Both peers must support RFC 9370. On UniFi, add a port forward for UDP 500 and 4500. Verify with `swanctl --list-sas`.
- **OpenVPN 2.7 on OpenSSL 3.5+ behind the gateway.** Set `tls-groups X25519MLKEM768:X25519`. OpenVPN Access Server's docs recommend this to keep classical clients working. Verify with the log line "key agreement: X25519MLKEM768". Clients must also be built against OpenSSL 3.5+. Needs a port forward, by default UDP 1194.
- **OpenSSH 10.x jump or bastion host behind the gateway.** mlkem768x25519-sha256 is the default with no configuration. Verify with `ssh -v`. Reach it over the PSK-protected WireGuard tunnel or a port forward.
- **WireGuard plus an external PQ key exchange that refreshes the PSK.** Two working examples:
  - Mullvad (blog, 9 January 2025) uses post-quantum KEMs, Classic McEliece and ML-KEM, to exchange a WireGuard PSK; this is on by default on desktop.
  - The open-source Rosenpass project feeds its post-quantum shared secret to WireGuard as the PSK, with a new handshake every two minutes.

  On 2 December 2026, WireGuard's lead developer Jason A. Donenfeld wrote on the WireGuard mailing list: "WireGuard has a 256-bit pre-shared key option." He added: "I've already begun investigating updating the protocol for a WireGuard v2." These tools run on endpoints you control, not on the UniFi gateway.

## Cannot-verify list, with checks to run on your own gateway

1. **Exact firmware.** In the console UI, open Settings > Control Plane > Updates. Over SSH, run `cat /etc/os-release` and `ubnt-device-info firmware` (availability cannot verify).
2. **WireGuard implementation and version.** `wg --version`, `modinfo wireguard`, `lsmod | grep wireguard`.
3. **Teleport, Site Magic and One-Click PSK use.** Run `wg show all` during a live session and look for `preshared key: (hidden)` on each peer.
4. **strongSwan version and tooling.** `ipsec --version`, `swanctl --version`, `which swanctl ipsec`, `swanctl --list-algs | grep -i mlkem`.
5. **The DH group actually negotiated on IPsec and L2TP.** `swanctl --list-sas` or `ipsec statusall` during a live tunnel.
6. **OpenVPN version and TLS library.** `openvpn --version`, which prints both the OpenVPN and OpenSSL versions. Also `ldd $(which openvpn) | grep ssl`.
7. **OpenSSH and OpenSSL on 6.0.x, UCG and UXG.** `ssh -V`, `sshd -V` (or `dpkg -l | grep -E 'openssh|openssl'`), `openssl version`, `ssh -Q kex`.
8. **HTTPS group support.** From an OpenSSL 3.5 client, run `openssl s_client -connect <gw>:443 -groups X25519MLKEM768 -brief`.
9. **Remote management crypto.** Check the browser security panel for unifi.ui.com. Capturing the console's outbound traffic with `tcpdump -i <wan> port 443 or port 8883` shows the endpoints, but not the groups inside an established tunnel.
10. **Kill switch on administrative disable.** Enable Kill Switch on a test route, disable the VPN client in the UI, then run `curl ifconfig.me` from the routed client. It should fail rather than show your ISP address.
11. **Whether hand edits persist.** Check any SSH-edited config file before and after a reprovision (Devices > gateway > Settings > Manage > Force Provision, path may vary) and after a firmware update.
12. **Ubiquiti staff statements.** Open the community thread "Post-Quantum Encryption Roadmap" (https://community.ui.com/questions/a6ecf818-12c5-43b7-9939-bfddadfce7ef) in a browser. My fetcher could not render the replies.

## Caveats

- Package-version evidence for current UniFi OS rests on a single community post. Treat it as "community-reported, unverified" until you run the commands above.
- Several dates and facts come from third-party blogs rather than Ubiquiti: Network 11 EA on 2 October 2026, the 18 September 2026 date of Ubiquiti's USG cutoff post (the post itself is a Ubiquiti community post titled "UniFi Network 10.6: Final Release for Legacy USG Gateways and the Standalone Network Application"), and the ML-KEM IKEv2 RFC Editor status. Some sources describe X25519MLKEM768 as standardised as "RFC 10024 (August 2026)"; I could not confirm this against the RFC Editor.
- Ubiquiti help-center articles do not show publication or update dates in the retrieved text, so dates are omitted where none was visible. All sources were accessed on 3 December 2026.
- Key URLs used, all accessed 3 December 2026:
  - https://help.ui.com/hc/en-us/articles/115005445768-UniFi-Gateway-WireGuard-VPN-Server
  - https://help.ui.com/hc/en-us/articles/16357883221015-UniFi-Gateway-WireGuard-VPN-Client
  - https://help.ui.com/hc/en-us/articles/5246403561495-UniFi-Gateway-Teleport-VPN
  - https://help.ui.com/hc/en-us/articles/12566175125783-UniFi-Gateway-Policy-Based-Routing
  - https://help.ui.com/hc/en-us/articles/31176030265111-IPSec-Site-to-Site-VPN-for-UMR
  - https://help.ui.com/hc/en-us/articles/17167292342295-UniFi-Identity-Enterprise-Set-Up-One-Click-VPN-in-the-Legacy-User-Interface
  - https://help.ui.com/hc/en-us/articles/17198673056151-Troubleshooting-UID-Enterprise-One-Click-VPN
  - https://ui.com/trust-center
  - https://ui.com/download/software/udm-se
  - https://registry.terraform.io/providers/ubiquiti-community/unifi/latest/docs/resources/wireguard_peer
  - https://github.com/ubiquiti-community/go-unifi/issues/79
  - https://github.com/ubiquiti-community/terraform-provider-unifi/releases/tag/v0.58.0
  - https://community.ui.com/questions/UniFi-Dream-Machine-Pro-Max-Debian-11-11-EOL-8-31-26/d9a5d248-65cf-4c90-b2c5-f869ee040882
  - https://community.ui.com/questions/UDM-Pro-SE-UniFi-OS-SSH-Post-Quantum-KEX-Request-sntrup761x25519-sha512-Warning/d9ea179a-18d8-4e44-a4f1-5288c5758dfe
  - https://www.wireguard.com/protocol/
  - https://cryptojedi.org/peter/data/zitis-20211025.pdf
  - https://strongswan.org/blog/2024/12/03/strongswan-6.0.0-released.html
  - https://docs.strongswan.org/docs/latest/config/proposals.html
  - https://www.ietf.org/archive/id/draft-ietf-ipsecme-ikev2-mlkem-09.html
  - https://community.openvpn.net/PQCryptoOpenVPN
  - https://openvpn.net/as-docs/v3/tutorials/tutorial--post-quantum-cryptography/
  - https://www.openssh.org/txt/release-10.0
  - https://github.com/openssl/openssl/releases/tag/openssl-3.5.0
  - https://evanmccann.net/blog/ubiquiti/unifi-network-release-notes
  - https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html
