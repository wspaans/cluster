# Homelab k3s Cluster

GitOps-managed Kubernetes (**k3s**) homelab cluster running across two nodes (`k3s-node-01` and `k3s-node-02`). This repository declaratively defines the cluster's core infrastructure, in-cluster workloads, and unified ingress routing for companion services hosted on a Proxmox server.

---

## Architecture

```mermaid
flowchart LR
    Git["Git Repository"] -->|sync| ArgoCD["Argo CD\n(App-of-Apps)"]

    subgraph Cluster["k3s Cluster (k3s-node-01, k3s-node-02)"]
        ArgoCD --> Traefik["Traefik Ingress\n(TLS & Routing)"]
        CertMgr["cert-manager\n(Cloudflare DNS-01)"] -.->|TLS certs| Traefik
        Sealed["Sealed Secrets"] -.->|decrypts| Workloads
        NFS["NFS Provisioner\n(StorageClass)"] -.->|PVCs| Workloads
        Traefik --> Workloads["In-Cluster Services\n(Argo CD, Authentik,\nAdGuard Home, DDNS)"]
    end

    Traefik -->|"External Services\n(Service + Endpoints)"| Proxmox["Proxmox Host\n(LXCs & VMs)"]
    Proxmox -.->|ZFS NFS Export| NFS
```

### Key Design Choices

- **GitOps (App-of-Apps):** `bootstrap/root-app.yaml` is the single bootstrap manifest. It tracks `apps/` recursively and reconciles every workload automatically with `prune` and `selfHeal` enabled—including Argo CD itself.
- **Automated Split-Horizon TLS:** `cert-manager` issues Let's Encrypt wildcard and per-service certificates via Cloudflare DNS-01 challenges. Internal-only services resolve privately over LAN DNS while still using valid HTTPS, without exposing them publicly.
- **Secrets Safe for Public Git:** Sensitive credentials are encrypted client-side with Bitnami **Sealed Secrets** (`kubeseal`) and can only be decrypted by the in-cluster controller.
- **Portable Persistent Storage:** An external NFS provisioner backed by a Proxmox ZFS dataset provides the default `nfs-client` `StorageClass`, allowing stateful pods to reschedule across nodes without local disk pinning.
- **Unified Reverse Proxy:** Traefik terminates TLS and enforces HTTP-to-HTTPS redirects for both k3s workloads and external Proxmox services (using selectorless `Service` + `Endpoints` objects, plus Traefik `IngressRoute` and `ServersTransport` for self-signed HTTPS backends).

---

## Cluster Topology

| Component | Role |
| --- | --- |
| `k3s-node-01` | k3s cluster node |
| `k3s-node-02` | k3s cluster node |
| Proxmox Host *(external)* | ZFS-backed NFS storage backend & host for companion VM/LXC stacks |

---

## Tech Stack

| Layer | Technology | Purpose |
| --- | --- | --- |
| Orchestration | **k3s** | Lightweight Kubernetes distribution |
| GitOps | **Argo CD** | Declarative continuous delivery (App-of-Apps) |
| Ingress | **Traefik** | L7 routing, HTTPS redirects, TLS termination |
| Certificates | **cert-manager** | Automated Let's Encrypt TLS via Cloudflare DNS-01 |
| Secrets | **Bitnami Sealed Secrets** | Asymmetric encryption for Git-committed secrets |
| Storage | **NFS Subdir External Provisioner** | Dynamic PVC provisioning backed by ZFS |
| DNS & DDNS | **AdGuard Home** + **CronJob** | Local DNS/ad-blocking & hourly Cloudflare A-record sync |
| Identity | **Authentik** | Self-hosted SSO & identity provider |

---

## Services

### In-Cluster Workloads

| Service | Description |
| --- | --- |
| **Argo CD** | Self-managed GitOps controller reconciling this repository |
| **Authentik** | Identity provider & SSO stack (server, worker, PostgreSQL, Redis) |
| **AdGuard Home** | Network-wide DNS & ad-blocking (Ingress UI + LoadBalancer on port 53) |
| **Cloudflare DDNS** | Hourly Kubernetes `CronJob` keeping public DNS records in sync with the WAN IP |

### Proxied External Services (Proxmox)

Services running outside the cluster are exposed through Traefik in the `external` namespace for consistent TLS and routing:

- **Dev & Infrastructure:** Gitea, Jenkins, SonarQube, Proxmox VE, Omada Controller
- **Monitoring:** Beszel, Uptime Kuma
- **Home & Personal:** Home Assistant, Immich, Nextcloud, Firefly III, Nightscout, Autotune, AdGuard *(fallback)*

---

## Repository Structure

```text
.
├── bootstrap/          # Single App-of-Apps entry point (root-app.yaml)
├── apps/               # Argo CD Application manifests (one per service)
├── infrastructure/     # Cluster-wide components (cert-manager, Sealed Secrets, NFS storage)
└── services/           # Workload manifests (in-cluster apps & external proxy routes)
```

---

## Workflow

1. **Bootstrap once:** Apply `bootstrap/root-app.yaml` to a cluster with Argo CD, `cert-manager`, Sealed Secrets, and the NFS provisioner installed.
2. **Add or update a service:**
   - Place manifests (Deployment, Service, Ingress/IngressRoute, Certificate, SealedSecrets) under `services/<name>/`.
   - Register an Argo CD `Application` under `apps/<name>.yaml`.
3. **Reconcile:** Push to `main`—Argo CD detects the commit and syncs the cluster state automatically.

---

## Planned Improvements

- Expand to a 3rd k3s node for full embedded `etcd` HA quorum
- Add CI manifest validation workflows and automated dependency updates (Renovate)
- Continue migrating eligible workloads from the companion Proxmox stacks repository into k3s
