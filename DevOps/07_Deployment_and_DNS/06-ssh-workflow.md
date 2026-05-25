# 7.6 — SSH Workflow

> SSH is how you talk to servers. The protocol is from 1995, the defaults are insecure for production, and the modern best practice is "you probably shouldn't be SSHing into prod at all." Still: understanding SSH is table stakes. This chapter covers practical SSH hygiene for the cases where it's still appropriate.

## SSH basics

```bash
ssh user@host                     # password or pubkey auth
ssh -i ~/.ssh/keypair user@host   # specify a key
ssh -p 2222 user@host             # non-default port
ssh -L 5432:db:5432 user@bastion  # local port forward (tunnel)
```

A successful SSH session gives you a remote shell. Files are transferred with `scp` or `rsync`, and `sftp` for interactive transfer.

## Key generation

The right algorithm in 2026 is **Ed25519** (small, fast, secure). Skip RSA unless interoperating with old systems.

```bash
ssh-keygen -t ed25519 -C "you@host" -f ~/.ssh/id_ed25519
```

Press Enter for default location; **set a passphrase** (encrypts the private key on disk). Then `ssh-agent` caches it so you only type the passphrase once per session.

```bash
eval "$(ssh-agent -s)"             # start the agent
ssh-add ~/.ssh/id_ed25519          # add key (prompts for passphrase)
```

macOS Keychain integration:
```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

## Public key authentication

The standard auth method for any non-trivial use:

1. Generate keypair (above).
2. Copy public key to server: `ssh-copy-id user@host` (or manually append to `~/.ssh/authorized_keys`).
3. Connect: `ssh user@host` — no password prompt.

### Disable password auth on the server

```
# /etc/ssh/sshd_config
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin no
```

Then `sudo systemctl reload ssh`. **Always** do this on production servers — brute-force attacks against SSH passwords are constant on any public IP.

## SSH config — make life bearable

`~/.ssh/config`:

```
Host prod-web
    HostName 1.2.3.4
    User deploy
    Port 2222
    IdentityFile ~/.ssh/prod_ed25519

Host bastion
    HostName bastion.example.com
    User myuser

Host prod-db
    HostName 10.0.5.20
    User deploy
    ProxyJump bastion
```

Now `ssh prod-web` works, and `ssh prod-db` automatically tunnels through the bastion.

### Wildcards

```
Host *.example.com
    User deploy
    IdentityFile ~/.ssh/example_ed25519

Host *
    ServerAliveInterval 60
    ServerAliveCountMax 10
```

## Bastion hosts / jump hosts

The standard production pattern: **no internal server is reachable directly from the internet**. Only a single hardened **bastion** (or "jump host") accepts public SSH. From there, you SSH to internal hosts.

```
Internet → Bastion (public IP) → Internal servers (private IPs only)
```

SSH supports this via `ProxyJump` (modern) or `ProxyCommand` (legacy):

```bash
ssh -J bastion user@internal
# or in ~/.ssh/config:
Host internal-*
    ProxyJump bastion
```

The bastion sees the connection but not your traffic (end-to-end encrypted to the final host).

## Modern alternatives — you may not need SSH at all

In 2026, several systems make raw SSH less necessary in production:

### AWS SSM Session Manager

Access EC2 instances **without** opening port 22 to the internet. Auth via IAM; sessions are logged to CloudWatch.

```bash
aws ssm start-session --target i-0abc123
```

- No SSH key management.
- No bastion to maintain.
- Audit log for compliance.
- Works with private instances (no public IP needed).

**Default for any new AWS infra**. SSH-only when SSM isn't available.

### Tailscale / WireGuard

Mesh VPN that creates a private network of your machines. Each device gets an internal IP; you SSH directly to it from anywhere.

- Replaces bastions for engineering access.
- Identity-based (SSO integration).
- End-to-end encrypted.

Great for engineering team access to dev/staging boxes.

### Cloudflare Access

Zero-trust gateway in front of your SSH. Users authenticate via SSO in the browser; their SSH connection is then authorized.

```
Engineer → Cloudflare (SSO check) → SSH proxy → Server
```

Pros: SSO-driven, no VPN, no bastion to maintain. Cons: dependency on Cloudflare.

### Containers / immutable infra

The **best** alternative is to make SSH unnecessary. In Kubernetes, you don't SSH into pods — you `kubectl exec`, but ideally you don't even do that:

- App logs go to a central system (Loki, CloudWatch, Datadog).
- App metrics go to Prometheus / equivalent.
- Debugging happens via logs and tracing, not interactive shells.
- Updates happen by rebuilding the image and rolling out.

The trend: production hosts are **disposable**, **immutable**, and **inaccessible**. If you're SSHing in routinely, your platform isn't mature enough.

## Production SSH hygiene

If you must SSH to production:

1. **Use a personal key, not a shared one.** Each engineer has their own keypair. When someone leaves, you remove just their key.

2. **Short-lived certificates over long-lived keys.** OpenSSH supports SSH CAs. You sign engineer keys with a CA; certificates expire after hours. Removes the "I have to revoke this key" problem.

3. **`PermitRootLogin no`**. Always.

4. **Audit logs.** All SSH access logged to a central system. SSM Session Manager does this automatically.

5. **MFA on the bastion** (Duo, Yubikey). PIV-style 2FA via Yubikey is the gold standard.

6. **Rate limit / fail2ban.** Block brute-force attempts at the network layer.

7. **Restrict source IPs** at the security group / firewall layer if engineers connect from known IPs only.

## SSH for git

```bash
ssh -T git@github.com               # test auth
git clone git@github.com:user/repo.git
```

GitHub / GitLab / Bitbucket use SSH for git ops. Generate a separate key for git if you want; add the public key to your account.

## Port forwarding (tunneling)

Useful when an internal service isn't directly reachable:

```bash
ssh -L 5432:database.internal:5432 user@bastion
# Now connect locally: psql -h localhost -p 5432
```

`-L local_port:remote_host:remote_port user@server`:
- Anyone on `localhost` can reach `remote_host:remote_port` via the SSH tunnel.

Reverse tunnel (`-R`) lets a remote service reach back to your machine — rarer.

For larger needs, **WireGuard / Tailscale** beats SSH tunnels.

## SSH-only filesystem mounts

```bash
sshfs user@host:/remote/path /local/mountpoint
```

Mount a remote directory as if local. Convenient; slow for large files.

## Common pitfalls

### 1. `~/.ssh/authorized_keys` permission

```bash
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

If permissions are too open, `sshd` refuses to use the file (silently in default config — frustrating).

### 2. Connecting from a new machine

When you first connect, SSH asks: "are you sure?" and adds the host fingerprint to `~/.ssh/known_hosts`. If the host's key changes (legitimate: server rebuilt) you get a scary "MAN IN THE MIDDLE" warning. Either remove the line from known_hosts or run `ssh-keygen -R host`.

### 3. Forgetting to add a fresh key to ssh-agent

```bash
ssh-add ~/.ssh/id_ed25519
```

If you don't, every connection prompts for the passphrase.

### 4. Editing the wrong sshd_config

Some distros have `/etc/ssh/sshd_config.d/` snippets that override the main file. Check both.

### 5. ChallengeResponseAuthentication confusion

There's `ChallengeResponseAuthentication`, `PasswordAuthentication`, `KbdInteractiveAuthentication` — three semi-overlapping settings. To truly disable password auth, set all three to `no`.

## Summary

| Modern guidance | Why |
|---|---|
| Use SSM / Tailscale / Cloudflare Access by default | Eliminate the public-internet SSH attack surface |
| Use SSH only when those don't apply | Legacy systems, on-prem, edge cases |
| Ed25519 keys, never password auth | Standard hygiene |
| ProxyJump via bastion for internal access | Don't expose every host |
| SSH CA for cert-based auth | Solves key rotation |
| Immutable infra reduces SSH needs to ~zero | Containers + logs + metrics > interactive shells |

If you're regularly SSHing into prod, treat that as a signal to improve your platform — not as a permanent workflow.

Next: cloud architecture patterns (chapter 8).
