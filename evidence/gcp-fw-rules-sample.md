# CartPulse Systems — Sanitized VPC Firewall Rules Snapshot

- **Command:** `gcloud compute firewall-rules list --project=cartpulse-prod-01 --format="table(name,network,direction,priority,sourceRanges.list():label=SRC_RANGES,allowed[].map().firewall_rule().list():label=ALLOW,targetTags.list():label=TARGET_TAGS,disabled)"`
- **Captured:** `2026-12-26T10:15:00Z` *(Simulated / Sanitized Portfolio Artifact)*
- **Maps to:** **R-01** (`prod-auth-01` SSH exposure), **R-02** (`dev-metrics-01` exporter scope)

| NAME | NETWORK | DIRECTION | PRIORITY | SRC_RANGES | ALLOW | TARGET_TAGS | DISABLED |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :---: |
| `allow-prod-https` | `cartpulse-vpc-01` | `INGRESS` | `1000` | `0.0.0.0/0` | `tcp:443` | `prod-api` | `False` |
| `allow-prod-http-redirect` | `cartpulse-vpc-01` | `INGRESS` | `1000` | `0.0.0.0/0` | `tcp:80` | `prod-api` | `False` |
| `allow-prod-ssh-temp` | `cartpulse-vpc-01` | `INGRESS` | `1000` | `0.0.0.0/0` | `tcp:22` | `prod-auth` | `False` |
| `allow-internal-metrics` | `cartpulse-vpc-01` | `INGRESS` | `1000` | `10.10.0.0/16` | `tcp:9100` | `dev-metrics` | `False` |
| `deny-all-ingress-fallback` | `cartpulse-vpc-01` | `INGRESS` | `65534` | `0.0.0.0/0` | `all` | `-` | `False` |

## Analyst Notes

- **[R-01 / PENDING-FW-01]:** `allow-prod-ssh-temp` permits `tcp:22` from `0.0.0.0/0` to `prod-auth`. Replace `SRC_RANGES` with a corporate VPN CIDR (e.g., `203.0.113.0/28`) or remove the rule in favor of IAP/bastion.
- **[R-02 / PENDING-NET-02]:** `allow-internal-metrics` is scoped to `10.10.0.0/16`; confirm exporter binding on `dev-metrics-01` and verify no secondary external rule permits `tcp:9100`.

---

> **Disclaimer:** *CartPulse Systems is a fictional organisation created solely for educational, practice, and portfolio review purposes. All details, IP addresses, hostnames, and supporting artifacts in this file are simulated and sanitized—they do not represent a real company, live audit, or active production environment.*
