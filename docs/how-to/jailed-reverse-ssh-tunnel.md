---
layout: default
title: Jailed reverse SSH tunnel
---

# Jailed reverse SSH tunnel user (B → A) with normal outbound access (A → B)

## Goal

- **Server A**: gets a locked-down, no-shell user whose only purpose is to hold a reverse-forwarded port open.
- **Server B**: connects *out* to that user to establish the reverse tunnel (useful when B sits behind NAT/a firewall with no inbound access).
- **Normal admin access from A to B** rides through the forwarded port, using your regular account/key on B — entirely separate from the jailed tunnel user.

Assumption: B is not directly reachable from A, which is the usual reason to reverse-tunnel in the first place. If B is actually reachable directly, you don't need step 5's tunnel hop.

## Overview

```mermaid
flowchart LR
    subgraph B["Server B (behind NAT / firewall)"]
        Bsshd["sshd :22"]
        autossh["autossh / revtun.service"]
    end
    subgraph A["Server A (public SSH reachable)"]
        Asshd["sshd :22"]
        revtun["jailed user 'revtun'<br/>nologin shell"]
        listener["127.0.0.1:2222<br/>(reverse-forwarded)"]
        admin["You, on A"]
    end

    autossh -- "1. ssh -N -R 127.0.0.1:2222:localhost:22<br/>(outbound only, key-restricted)" --> Asshd
    Asshd --- revtun
    revtun -. "opens & holds" .-> listener
    admin -- "2. ssh -p 2222 your_user@localhost<br/>(your normal account/key on B)" --> listener
    listener == "tunneled TCP" ==> Bsshd

    classDef jail fill:#fde8e8,stroke:#e02424;
    classDef tunnel fill:#e8f0fe,stroke:#0366d6;
    class revtun,autossh jail;
    class listener tunnel;
```

The red path is the locked-down tunnel user; the blue port is the loopback-only listener your real admin session rides through.

## 1. Create the jailed user on A

```bash
sudo useradd -m -d /home/revtun -s /usr/sbin/nologin revtun
sudo mkdir -p /home/revtun/.ssh
sudo touch /home/revtun/.ssh/authorized_keys
sudo chown -R revtun:revtun /home/revtun/.ssh
sudo chmod 700 /home/revtun/.ssh
sudo chmod 600 /home/revtun/.ssh/authorized_keys
```

`/usr/sbin/nologin` as the shell means `revtun` can never get an interactive session. Reverse forwarding (`ssh -N -R ...`) doesn't request a shell at all, so this doesn't break the tunnel.

## 2. Generate a dedicated key on B and install it, restricted

On B:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/revtun_to_A -N "" -C "B-reverse-tunnel"
```

On A, in `revtun`'s `authorized_keys`, prefix the pasted public key with restriction options:

```
restrict,no-pty,no-agent-forwarding,no-X11-forwarding,no-user-rc,permitlisten="localhost:2222",from="B_IP" ssh-ed25519 AAAA... B-reverse-tunnel
```

- `restrict` (OpenSSH ≥ 7.6) disables everything by default (pty, forwarding, agent, X11, user-rc, etc.).
- `permitlisten="localhost:2222"` re-opens exactly one capability: binding `localhost:2222` on A for a reverse forward. Nothing else is permitted.
- `from="B_IP"` pins the key to B's IP address if it's static. Drop this clause if B's IP isn't fixed.

## 3. Reinforce it in sshd_config on A (defense in depth)

Add to `/etc/ssh/sshd_config` (or a drop-in under `/etc/ssh/sshd_config.d/`):

```
Match User revtun
    PasswordAuthentication no
    AllowTcpForwarding remote
    X11Forwarding no
    PermitTTY no
    GatewayPorts no
    ForceCommand /usr/sbin/nologin
```

- `AllowTcpForwarding remote` (OpenSSH ≥ 6.9) permits only `-R` forwards, blocking `-L`/`-D` even if the authorized_keys restriction were ever loosened.
- `GatewayPorts no` keeps the forwarded port bound to `127.0.0.1` on A — reachable only from processes on A itself, not the internet.

Apply it:

```bash
sudo sshd -t && sudo systemctl reload sshd
```

## 4. On B, hold the tunnel open persistently

Install autossh:

```bash
sudo apt install autossh   # or dnf/yum install autossh
```

Create `/etc/systemd/system/revtun.service`:

```ini
[Unit]
Description=Reverse SSH tunnel to A
After=network-online.target
Wants=network-online.target

[Service]
User=youruser
Environment=AUTOSSH_GATETIME=0
ExecStart=/usr/bin/autossh -M 0 -N \
  -o "ServerAliveInterval 30" \
  -o "ServerAliveCountMax 3" \
  -o "ExitOnForwardFailure yes" \
  -o "StrictHostKeyChecking accept-new" \
  -i /home/youruser/.ssh/revtun_to_A \
  -R 127.0.0.1:2222:localhost:22 \
  revtun@A_HOST
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start it:

```bash
sudo systemctl enable --now revtun.service
```

## 5. From A, connect to B "normally"

This uses your own regular account/key on B — nothing to do with `revtun`:

```bash
ssh -p 2222 your_normal_user@localhost
```

Sanity-check the listener on A first:

```bash
ss -tlnp | grep 2222
```

It should show up bound to `127.0.0.1`, not `0.0.0.0`.

## Result

- B needs **zero inbound open ports** — it only dials out to A.
- A only needs its normal SSH port reachable from B.
- The `revtun` account can't log in interactively and can't forward anything except that one loopback port.
- A leaked `revtun_to_A` private key gets an attacker nothing more than the ability to hold that same single tunnel open.

## Optional hardening (not covered above)

- **fail2ban** watching auth failures against the `revtun` account and sshd in general.
- Rotating/monitoring A's host key so the tunnel doesn't silently break (or fail closed) if it changes.
- Restricting `revtun`'s `from=` clause and/or firewalling A's SSH port to known source IPs if B's address is stable.
