# CartPulse Systems — Sanitized Listening Sockets Baseline

- **Host:** `prod-auth-01` *(Internal IP: `10.10.1.24`)*
- **Command:** `sudo ss -tulnp`
- **Captured:** `2026-12-26T10:18:42Z` *(Simulated / Sanitized Portfolio Artifact)*
- **Maps to:** **R-01** (`prod-auth-01` SSH exposure)

| Netid | State | Recv-Q | Send-Q | Local Address:Port | Peer Address:Port | Process |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| `udp` | `UNCONN` | `0` | `0` | `127.0.0.53:53` | `0.0.0.0:*` | `systemd-resolve` *(pid=412, fd=13)* |
| `tcp` | `LISTEN` | `0` | `128` | `0.0.0.0:22` | `0.0.0.0:*` | `sshd` *(pid=789, fd=3)* |
| `tcp` | `LISTEN` | `0` | `4096` | `10.10.1.24:8443` | `0.0.0.0:*` | `auth-svc` *(pid=1104, fd=7)* |
| `tcp` | `LISTEN` | `0` | `4096` | `127.0.0.1:9100` | `0.0.0.0:*` | `node_exporter` *(pid=922, fd=3)* |
| `tcp` | `LISTEN` | `0` | `128` | `[::]:22` | `[::]:*` | `sshd` *(pid=789, fd=4)* |

## Analyst Notes

- **[R-01 / PENDING-FW-01]:** `sshd` *(pid=789)* is bound to `0.0.0.0:22` and `[::]:22`. Combined with `allow-prod-ssh-temp` (`0.0.0.0/0` -> `tcp:22`), SSH is directly reachable from the public internet. Restrict VPC firewall ingress to VPN CIDRs, disable password auth, and verify key-only login via bastion/IAP.
- **[Observability Check]:** `node_exporter` (`tcp:9100`) is safely bound to loopback (`127.0.0.1`) on this host.

---

> **Disclaimer:** *CartPulse Systems is a fictional organisation created solely for educational, practice, and portfolio review purposes. All details, IP addresses, hostnames, and supporting artifacts in this file are simulated and sanitized—they do not represent a real company, live audit, or active production environment.*
