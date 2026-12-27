# Security, SSO & Ingress Architecture

Operational reference for how authentication, TLS, public ingress, and secret management work in this cluster.

---

## 1. Public vs. Internal Access Model

- **Zero open router ports:** Ports 80 and 443 are closed on the router. Public access goes exclusively through `cloudflared` (`services/cloudflared/`, 2 replicas with pod anti-affinity).
- **Direct-to-Service tunnel routing:** Cloudflare Tunnel Public Hostnames target internal Kubernetes Services over HTTP (`authentik-server:9000`, `ha-external:8123`, `ns-external:1337`, `nextcloud-external:8080`, `immich-external:2283`). Tunnel traffic never hits Traefik, so internal-only hostnames cannot be reached via `Host` header spoofing.
- **Split-horizon DNS:** On LAN (and over Tailscale), AdGuard Home resolves `*.labzand.com` directly to Traefik. Local traffic never leaves the LAN, avoiding Cloudflare's 100 MB request size limit for large media uploads.
- **Tailscale HA subnet routing:** Both `k3s-node-01` and `k3s-node-02` advertise `192.168.2.0/24` with `--accept-dns=false` (avoiding CoreDNS loops on the nodes) while mobile clients use AdGuard DNS via Tailscale without an Exit Node.

---

## 2. Authentik SSO Patterns

### Native OIDC
Used for Argo CD, Gitea, Proxmox VE, Home Assistant, Nextcloud, Immich, and Beszel.
- **Signing Key:** Always set to `authentik Self-signed Certificate` (RS256).
- **Group bindings:** Sensitive admin apps are bound to `homelab-admins`; everyday apps to `homelab-users`.
- **Argo CD GitOps OIDC:** Configured in `services/argocd/install.yaml` (`argocd-cm` + `argocd-rbac-cm`) referencing a separate `SealedSecret` (`services/argocd/sealed-secret-oidc.yaml`) labeled `app.kubernetes.io/part-of: argocd`. `apps/argocd.yaml` uses `ServerSideApply=true` so large CRDs (`applicationsets.argoproj.io`) sync without exceeding the 256 KB annotation limit.
- **Beszel / PocketBase:** Uses a custom Authentik `email` scope mapping returning `"email_verified": True` so PocketBase links to existing verified users without enabling public `USER_CREATION`.

### Per-App Traefik ForwardAuth (Single Application Mode)
Used for AdGuard Home (primary & fallback), Uptime Kuma, Firefly III, Autotune, and Glucose Dashboard.
- **Per-namespace Middlewares:** Default k3s Traefik runs with `allowCrossNamespace: false`, so each protected namespace (`external`, `adguard`, `autotune`, `glucose-dashboard`) defines its own `authentik-forwardauth` `Middleware` targeting `http://authentik-server.authentik.svc.cluster.local:9000/outpost.goauthentik.io/auth/traefik` with `Set-Cookie` and `X-authentik-*` in `authResponseHeaders`.
- **Outpost callback route:** `services/authentik/outpost-ingressroute.yaml` routes `/outpost.goauthentik.io/*` (`priority: 150`) for all ForwardAuth hosts directly to `authentik-server:9000` without triggering ForwardAuth.
- **Backend isolation:** In-cluster apps (`adguard`, `autotune`, `glucose-dashboard`) are `ClusterIP`-only; external Proxmox LXCs (`firefly`, `kuma`, `adguard1`) are locked down via Proxmox Firewall so their HTTP ports only accept traffic from the `k3s-nodes` IPSet.

### Hardening Checklist
- Mandatory MFA (`Force the user to configure an authenticator`) on `default-authentication-mfa-validation`.
- Username-based Reputation Policy (`threshold: -5`) + Deny Stage bound at order `15` in `default-authentication-flow` (evaluated when stage runs), plus Cloudflare WAF rate limiting on `auth.labzand.com/api/v3/flows/executor/`.
- Self-registration disabled (`Enrollment flow` empty on `default-authentication-identification`).
- Outbound email (recovery, alerts) relayed through the internal Postfix LXC (`192.168.2.58:25`) → Purelymail.

---

## 3. Secrets & Registry Pulls

- **Sealed Secrets:** Encrypt secrets locally with `pub-sealed-secrets.pem` before committing:
  ```bash
  kubectl create secret generic <name> \
    --namespace <ns> \
    --from-literal=KEY='VALUE' \
    --dry-run=client -o yaml \
  | kubeseal --cert pub-sealed-secrets.pem --format yaml \
  > services/<app>/sealed-secret.yaml
  ```
  Always use `--from-literal` (never trailing newlines — especially critical for `AUTHENTIK_SECRET_KEY`, which Authentik's Embedded Outpost uses directly in an HTTP `Authorization` header).
- **Private Gitea Registry:** Workloads pulling internal images (`autotune`, `glucose-dashboard`) use a read-only (`package:read`) `gitea-registry-secret` `imagePullSecrets` SealedSecret.

---

## 4. Automated Maintenance

- **AdGuard Home Sync:** `services/adguard/sync-cronjob.yaml` runs `adguardhome-sync` every 30 minutes from in-cluster `adguard-service:80` (origin) to the Proxmox fallback replica (`192.168.2.53:80`).
- **Renovate:** `services/renovate/cronjob.yaml` runs every 6 hours, scanning `cluster`, `stacks`, `glucose-dashboard`, and `glucose-profile-tuning` via internal Gitea.
- **YAML Validation:** `.gitea/workflows/validate.yaml` validates YAML syntax across all manifests on push and pull requests.
