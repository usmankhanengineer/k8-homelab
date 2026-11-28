# infra - cluster plumbing for homelabs-k8

Install order matters. Versions are pinned on purpose.

| # | Component | Version | How |
|---|-----------|---------|-----|
| 1 | MetalLB (L2) | chart 0.16.2 | `metallb/values.yaml`, `metallb/config.yaml` |
| 2 | Gateway API CRDs (standard channel) | v1.6.3 | not in this repo - applied by URL (see below) |
| 3 | Traefik (Gateway API provider) | chart 42.3.0 (Traefik v3.7.x) | `traefik/values.yaml` |

## 1. MetalLB

```powershell
kubectl create namespace metallb-system
kubectl label namespace metallb-system pod-security.kubernetes.io/enforce=privileged pod-security.kubernetes.io/audit=privileged pod-security.kubernetes.io/warn=privileged
helm repo add metallb https://metallb.github.io/metallb
helm install metallb metallb/metallb --version 0.16.2 -n metallb-system -f infra/metallb/values.yaml
kubectl apply -f infra/metallb/config.yaml
```

- Talos enforces Pod Security `baseline` by default; the speaker needs host networking, hence the privileged label.
- Speakers run on workers only; FRR-K8s (BGP) disabled.
- Pool: 192.168.1.20-39 (router DHCP pool is .50-.254).

## 2. Gateway API CRDs

```powershell
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.3/standard-install.yaml
```

- Traefik's chart no longer ships these. v1.6.3 is the version the Traefik 3.7 docs list as supported.
  (The chart's install note still mentions v1.5.1 - outdated.)

## 3. Traefik

```powershell
helm repo add traefik https://traefik.github.io/charts
helm install traefik traefik/traefik --version 42.3.0 -n traefik --create-namespace -f infra/traefik/values.yaml
```

- Gateway `traefik-gateway` (namespace `traefik`) on 192.168.1.20, HTTP listener `web`, routes allowed from all namespaces.
- 2 replicas spread across workers + PDB (minAvailable 1).

## DNS

- Cloudflare: `*.lab.usmankhan.engineer` A 192.168.1.20 (DNS only / grey cloud).
- Home router/mesh DNS filters private-IP answers (DNS rebind protection), so the laptop uses 1.1.1.1 / 1.0.0.1 on the home Wi-Fi network. Long term: local DNS (Pi-hole/AdGuard) on Nexus.
