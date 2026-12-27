# Homelab k3s Cluster

GitOps-managed **k3s** Kubernetes homelab running across two control-plane nodes (`k3s-node-01` and `k3s-node-02`). This repository declaratively defines the cluster's core infrastructure, in-cluster workloads, identity & SSO layer, zero-open-port public ingress via Cloudflare Tunnel, and unified reverse-proxy routing for companion services hosted on Proxmox VE.

> Companion repository for Proxmox Docker/LXC stacks: [`stacks`](../stacks)

---

## Architecture

```mermaid
flowchart LR
    Internet["Public Internet"] --> CF["Cloudflare Edge + WAF"]
    CF -->|"Outbound QUIC Tunnel\n(zero open router ports)"| CFD["cloudflared\n(2 replicas)"]

    LAN["LAN & Tailscale\n(HA Subnet Router)"] --> AGH["AdGuard Home\n(Split-Horizon DNS)"]
    LAN --> Traefik["Traefik Ingress\n(Let's Encrypt DNS-01 TLS)"]

    Git["Gitea (Internal)"] -->|GitOps sync| ArgoCD["Argo CD\n(App-of-Apps)"]
    ArgoCD --> Workloads

    subgraph Cluster["k3s Cluster (k3s-node-01, k3s-node-02)"]
        ArgoCD
        CertMgr["cert-manager\n(Cloudflare DNS-01)"] -.->|TLS certs| Traefik
        Sealed["Sealed Secrets"] -.->|decrypts| Workloads
        NFS["NFS Provisioner\n(ZFS StorageClass)"] -.->|PVCs| Workloads
        CFD -->|"Public subset only\n(auth, ha, ns, nextcloud, immich)"| PublicSvcs["Public Services"]
        Traefik -->|"OIDC & ForwardAuth"| Authentik["Authentik\n(IdP + Embedded Outpost)"]
        Traefik --> Workloads["In-Cluster Apps\n(Argo CD, Authentik, AdGuard,\nAutotune, Glucose Dashboard,\nRenovate CronJob)"]
    end

    Traefik -->|"Selectorless Service\n+ Endpoints"| Proxmox["Proxmox VE Host\n(Firewall-isolated LXCs & VMs)"]
    Proxmox -.->|ZFS NFS Export| NFS
```

### Key Design Choices

- **Zero Open Router Ports (Cloudflare Tunnel):** `cloudflared` runs with 2 replicas spread across both k3s nodes via pod anti-affinity. Only explicitly selected public services (`auth`, `ha`, `ns`, `nextcloud`, `immich`) are published through the tunnel — directly to their internal Kubernetes Services, bypassing Traefik so internal-only apps can never be reached via `Host` header spoofing.
- **Centralized Identity & MFA (Authentik):** Single sign-on across the entire homelab with enforced MFA (TOTP/WebAuthn) and brute-force reputation protection:
  - **Native OIDC:** Argo CD, Gitea, Proxmox VE, Home Assistant, Nextcloud, Immich, and Beszel.
  - **Per-App Traefik ForwardAuth:** AdGuard Home (primary & fallback), Uptime Kuma, Firefly III (with `X-authentik-email` auto-login), Autotune, and Glucose Dashboard (displaying forwarded Authentik identity via `X-authentik-*` headers).
- **Split-Horizon TLS & DNS:** `cert-manager` issues Let's Encrypt certificates via Cloudflare DNS-01 challenges. AdGuard Home resolves all internal and public hostnames directly to Traefik on LAN (keeping local traffic fast and avoiding Cloudflare's 100 MB upload cap on home Wi-Fi), and stays synchronized with a Proxmox fallback AdGuard instance via an in-cluster `adguardhome-sync` `CronJob`.
- **Private Remote Access (Tailscale HA):** Both k3s nodes act as HA Tailscale subnet routers (`192.168.2.0/24`) with AdGuard DNS, providing low-overhead access to internal-only admin services without using an always-on Exit Node.
- **GitOps & Automated Maintenance:** `bootstrap/root-app.yaml` bootstraps Argo CD App-of-Apps with `prune` and `selfHeal`. Secrets are encrypted client-side with Bitnami **Sealed Secrets** (`kubeseal`), manifests are validated via Gitea Actions on every push/PR, and a k3s **Renovate** `CronJob` keeps container images and app dependencies up to date.

---

## Services

### In-Cluster Workloads

| Service | Namespace | Auth | Exposure | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Argo CD** | `argocd` | Authentik OIDC | LAN / Tailscale | Self-managed GitOps controller (`ServerSideApply`) |
| **Authentik** | `authentik` | Native + MFA | Public (Tunnel) & LAN | Identity provider, OIDC, and Embedded Outpost |
| **Cloudflared** | `cloudflared` | Tunnel token | Outbound only | HA Cloudflare Tunnel connector (2 replicas) |
| **AdGuard Home** | `adguard` | ForwardAuth | LAN / Tailscale | Primary network DNS/ad-blocker + `adguardhome-sync` CronJob |
| **Renovate** | `renovate` | Gitea PAT | Internal only | Scheduled `CronJob` scanning `cluster`, `stacks`, and app repos |
| **Glucose Dashboard** | `glucose-dashboard` | ForwardAuth | LAN / Tailscale | Streamlit CGM reporting & PDF export dashboard |
| **Autotune** | `autotune` | ForwardAuth | LAN / Tailscale | Guided `oref0-autotune` web app + isolated backend service |

### Proxied External Services (Proxmox VE)

| Service | Auth | Exposure | Notes |
| :--- | :--- | :--- | :--- |
| **Home Assistant** | Authentik OIDC | Public (Tunnel) & LAN | Smart home platform |
| **Nextcloud** | Authentik OIDC + 2FA | Public (Tunnel) & LAN | File sync + SMB external storage; HSTS enforced |
| **Immich** | Authentik OIDC | Public (Tunnel) & LAN | Photo library (split-horizon LAN for large video uploads) |
| **Nightscout** | Role-scoped API tokens | Public (Tunnel) & LAN | CGM backend (`AUTH_DEFAULT_ROLES: denied`) |
| **Proxmox VE** | Authentik OIDC | LAN / Tailscale | Hypervisor UI (`IngressRoute` + `ServersTransport`) |
| **Gitea** | Authentik OIDC | LAN / Tailscale | Internal Git + container registry + GitHub push mirrors |
| **Beszel** | Authentik OIDC | LAN / Tailscale | Host & container metrics hub |
| **Firefly III** | ForwardAuth (`remote_user_guard`) | LAN / Tailscale | Personal finance; LXC firewalled to `k3s-nodes` |
| **Uptime Kuma** | ForwardAuth | LAN / Tailscale | Availability monitoring; LXC firewalled to `k3s-nodes` |
| **AdGuard Fallback** | ForwardAuth | LAN / Tailscale | Secondary DNS replica synced from in-cluster AdGuard |
| **Omada Controller** | Local 2FA | LAN / Tailscale | Network controller (`IngressRoute` + `ServersTransport`) |
| **Jenkins / SonarQube** | Local / Tokens | LAN / Tailscale | CI/CD & static code analysis |

---

## Repository Structure

```text
.
├── .gitea/workflows/   # YAML syntax validation workflow on push & PR
├── bootstrap/          # Single App-of-Apps entry point (root-app.yaml)
├── apps/               # Argo CD Application manifests (one per service)
├── infrastructure/     # Cluster-wide components (cert-manager, Sealed Secrets, NFS)
├── services/           # Workload manifests (in-cluster apps & external proxy routes)
├── docs/               # Operational runbooks & architecture notes
└── renovate.json       # Renovate config for Kubernetes manifests
```

---

## Workflow

1. **Bootstrap:** Apply `bootstrap/root-app.yaml` on a k3s cluster with Argo CD, `cert-manager`, Sealed Secrets, and the NFS provisioner installed.
2. **Add or update a service:**
   - Add manifests (`Deployment`, `Service`, `Ingress`/`IngressRoute`, `Certificate`, `SealedSecret`) under `services/<name>/`.
   - Register an Argo CD `Application` under `apps/<name>.yaml`.
   - Encrypt any sensitive values with `kubeseal --cert pub-sealed-secrets.pem`.
3. **Validate & Reconcile:** Push to `main` — Gitea Actions validates YAML syntax and Argo CD reconciles cluster state automatically.

---

## Documentation

- [Security, SSO & Ingress Architecture](docs/security-and-auth.md) — Authentik OIDC/ForwardAuth design, Embedded Outpost routing, Cloudflare Tunnel, Sealed Secrets, and Tailscale HA setup.
- [k3s Cluster Migration Plan](docs/migration-plan.md) — Original step-by-step migration notes from standalone Proxmox stacks to k3s + Argo CD *(Dutch)*.
