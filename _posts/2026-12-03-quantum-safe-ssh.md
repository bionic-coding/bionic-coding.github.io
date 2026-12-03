---
layout: post
title: "Secure SSH and GitHub Access"
description: "Create a post-quantum SSH login key and a P-384 fallback for GitHub. Use ML-KEM-768 for the connection."
tags: [quantum-safe]
series_part: 1
permalink: /quantum-safe/ssh/
---

You may need two SSH keys during the move to post-quantum security. Some services already accept a post-quantum login key. Others, including GitHub, still need a classical key even though they can protect the connection with post-quantum key exchange. Follow the NSA’s CNSA 2.0 guidance wherever your tools and the service support it. The hybrid OpenSSH key below is an interim option. For services that still require a classical login key, use P-384 from CNSA 1.0. [NSA guidance](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

## Create your post-quantum SSH key

With OpenSSH 10.6 or newer, generate a hybrid ML-DSA-44/Ed25519 login key and give it a passphrase. Register the `.pub` file with a service that accepts this key type. Then connect with ML-KEM-768, substituting your username and host. [OpenSSH release notes](https://www.openssh.org/txt/release-10.6)

```sh
ssh-keygen -t mldsa44-ed25519 -C "you@example.com" -f ~/.ssh/id_mldsa44_ed25519
ssh -o KexAlgorithms=mlkem768x25519-sha256 -o IdentitiesOnly=yes \
  -i ~/.ssh/id_mldsa44_ed25519 user@host
```

## Use a P-384 fallback for GitHub

GitHub accepts ECDSA P-384, the classical signing curve in CNSA 1.0. It does not accept the hybrid login key above. On macOS, create the fallback key, save its passphrase in Keychain, and copy its public key. [GitHub SSH guidance](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh/)

```sh
/usr/bin/ssh-keygen -t ecdsa -b 384 -C "you@example.com" -f ~/.ssh/id_ecdsa_p384
/usr/bin/ssh-add --apple-use-keychain ~/.ssh/id_ecdsa_p384
pbcopy < ~/.ssh/id_ecdsa_p384.pub
```

Open [GitHub’s SSH and GPG keys page](https://github.com/settings/keys), click **New SSH key**, select **Authentication Key**, and paste your public key.

### Configure SSH to use the new key

Open `~/.ssh/config` in your editor, creating the file if needed. Update your existing `Host github.com` section with these settings, or add the block before any `Host *` defaults.

```sshconfig
Host github.com
    IgnoreUnknown UseKeychain
    AddKeysToAgent yes
    UseKeychain yes
    IdentityFile ~/.ssh/id_ecdsa_p384
    IdentitiesOnly yes
```

```sh
# Test the configured key on a fresh connection.
ssh -vT -o ControlPath=none -o KexAlgorithms=mlkem768x25519-sha256 git@github.com
# Look for “Server accepts key” with id_ecdsa_p384 and a greeting naming your GitHub account.
```

### GitHub and SHA-256

When you create a GitHub repository, you can now try SHA-256 in public preview. SSH protects the connection when you push or fetch. SHA-256 gives Git a stronger way to identify commits and file contents. Before choosing it, check that your team uses Git 2.30 or later, that your Git tools support SHA-256 repositories, and that scripts reading commit IDs from webhooks or the API accept both 40- and 64-character IDs. [GitHub’s compatibility notes](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/#compatibility-considerations)

**Where does ML-DSA-87 fit?** You can already sign and verify with ML-DSA-87 in OpenSSL 3.5+ and AWS KMS. As of December 3, 2026, OpenSSH 10.6 offers only `ssh-mldsa44-ed25519` for post-quantum logins, and GitHub accepts no ML-DSA login keys. The SSH key type to watch is `ssh-mldsa87-p384`. It’s an IETF draft that pairs ML-DSA-87, the CNSA 2.0 signing target, with ECDSA P-384, the classical algorithm your GitHub key uses today. [OpenSSL signatures](https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-ML-DSA/) · [AWS KMS signing](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html) · [IETF SSH draft](https://datatracker.ietf.org/doc/draft-ietf-sshm-composite-sigs/01/)

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
