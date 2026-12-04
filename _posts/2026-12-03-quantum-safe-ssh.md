---
layout: post
title: "SSH and GitHub authentication"
description: "SSH key exchange, server identity, GitHub login keys and repository permissions are separate parts of a Git connection."
tags: [quantum-safe]
series_part: 1
permalink: /quantum-safe/ssh/
---

SSH establishes a session key, authenticates the server with a host key, and can authenticate your account with a login key. The session cipher encrypts repository traffic. GitHub then applies repository permissions to decide whether that account may fetch or push. A signature on a commit or release tag is another use of a key and has its own verification settings.

## Inspect the connection

Run `git remote get-url origin` inside the checkout. An HTTPS remote uses TLS. For an SSH remote that uses command-line OpenSSH, make a read-only request on a fresh connection. Preserve any identity or wrapper options your checkout normally requires.

```sh
GIT_SSH_COMMAND='ssh -v -o ControlPath=none' git ls-remote origin HEAD
```

Read the key exchange, host key, cipher and accepted login key separately. Verify a new host fingerprint against GitHub’s published list. A CI runner may use a different SSH client. [GitHub host fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints)

The series target is ML-KEM-1024 for key establishment and ML-DSA-87 for signing. OpenSSH’s `mlkem768x25519-sha256` exchange and its ML-DSA-44/Ed25519 login key are outside this policy. For a classical interim route, verify P-384 key agreement, an allowed host and user signature, AES-256 and the integrity settings required by the applicable profile. A P-384 login key addresses only the user signature. If neither profile is supported for the route, use a verified alternative for covered repositories. [OpenSSH PQ guide](https://www.openssh.org/pq.html) · [OpenSSH 10.6 release notes](https://www.openssh.org/txt/release-10.6)

## P-384 login keys for GitHub

GitHub accepts ECDSA P-384 for account authentication. Keep a working login until the replacement is tested. Choose a new filename if the example path is already in use. [GitHub SSH changes](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh/)

On macOS, create the fallback key, save its passphrase in Keychain, and copy its public key. [GitHub SSH guidance](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh/)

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
ssh -vT -o ControlPath=none git@github.com
# Look for “Server accepts key” with id_ecdsa_p384 and a greeting naming your GitHub account.
```


### Git object IDs and signatures

Git’s SHA-256 repository format changes how Git identifies objects. Object IDs do not identify an authorized signer. Check commit or tag signatures against the project’s trusted keys and test that a read-only account cannot push. Before adopting the repository format, check CI tools and integrations for assumptions about 40-character object IDs. [GitHub compatibility notes](https://blog.github.com/changelog/2026-12-03-sha-256-git-repositories-are-now-in-public-preview/#compatibility-considerations)

{% assign guide = site.posts | where: 'url', '/quantum-safe/' | first %}{% if guide %}[Quantum Safe series guide]({{ guide.url | relative_url }}){% endif %}
