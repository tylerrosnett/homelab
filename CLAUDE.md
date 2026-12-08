# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

GitOps configuration for a 3-node Talos Linux Kubernetes homelab. Flat layout — everything cluster-related lives under `clusters/homelab/` (single cluster, no need to split apps from infra across directories):

- `talos/` — Talos node configuration rendered by `genconfig.sh` with plain `talosctl` (no talhelper since 2026-11-16). Layout and workflow in `talos/README.md`.
- `clusters/homelab/flux-system/` — Flux bootstrap (flux-operator + FluxInstance) and root Kustomizations for the `homelab` cluster.
- `clusters/homelab/cloudflare/` — Cloudflare DNS records that are not derived from an HTTPRoute, as ExternalDNS `DNSEndpoint` CRs in the `external-dns` namespace (`dns/dnsendpoints.yaml`: Proton MX/DKIM/SPF/DMARC, Google site verification, the `*.tylerrosnett.com` tunnel CNAME, and the apex `AAAA 100::` placeholder for the `tylerrosnett-com` Worker route). Crossplane used to manage these (removed 2026-10-09); the whole zone is ExternalDNS-owned now. See the ExternalDNS section below before touching anything at the zone apex.
- `clusters/homelab/network/` — CNI (Cilium), Gateway API CRDs, LB IP pool / L2 announce, Gateways (internal `*.ik8s` + public `*.k8s` for Cloudflare Tunnel), ExternalDNS, cloudflared, Tailscale operator + subnet-router Connectors.
- `clusters/homelab/security/` — cert-manager + ClusterIssuers, Kyverno (operator + CEL ValidatingPolicies, split into two Flux Kustomizations per the CRD/CR ordering pattern below), Trivy Operator (`trivy-system`: CVE scans of running images into VulnerabilityReports, built-in `trivy-server` holding one copy of the vulnerability DB, 3 concurrent scan jobs; infra assessment and CIS compliance are off because the node-collector checks kubelet/etcd paths Talos does not have).
- `clusters/homelab/storage/` — Longhorn (+ HTTPRoute exposing the UI internally) and Garage (single-node S3 on Longhorn, Outline's attachment store; S3 API public at `files.tylerrosnett.com`, no console). The chart comes from a Flux GitRepository pinned to the Garage git tag, the repo's only git-sourced HelmRelease; Renovate bumps the tag. Replication factor 1 is set explicitly; the chart's `singleNode` option is deliberately not used. Layout, bucket, key and CORS were bootstrapped once by hand (`garage layout/bucket/key` via `kubectl exec`, CORS via a one-off aws-cli pod) and are not declared in git. Garage creates its `garagenodes.deuxfleurs.fr` CRD itself on first start while no layout exists; a node started with a layout already applied never does, so do not combine a pre-applied layout with a missing CRD. Its readiness probe (`/health`) is 503 until a layout is applied; the liveness probe uses the same path, so a Garage started on a wiped metadata volume must get `layout assign` + `apply` within ~100 s of container start or it crashloops. Also the CloudNativePG operator (`cnpg-system`). Outline's database is the CNPG Cluster `outline-db` (`apps/outline/cluster.yaml`): one instance, Postgres 17, 5Gi on Longhorn, scraped by its own `podmonitor.yaml` (CNPG deprecated `enablePodMonitor`). Outline reads the password from the CNPG-generated `outline-db-app` Secret and connects over TLS (`database.sslMode: require`; Outline hardcodes `rejectUnauthorized: false`, so the cert is not verified), and the Cluster's `pg_hba` rejects non-TLS connections. It replaced the Bitnami subchart on 2026-11-19 through a one-time `bootstrap.initdb.import`. `enablePDB: false` because a single instance's PDB blocks node drains. **No backups.** The Cluster carries `kustomize.toolkit.fluxcd.io/prune: disabled`, because CNPG owns the PVC: if `outline-db` is ever deleted and re-applied, it bootstraps an empty database and Outline comes up blank with no error. A future backup target is R2 through the Barman Cloud plugin, not Garage, which shares the Longhorn disks; its instance sidecar will need resource requests in git or Kyverno denies the pod.
- `clusters/homelab/observability/` — kube-prometheus-stack (Prometheus, Alertmanager, Grafana), Loki single-binary, Grafana Alloy DaemonSet, Flux PodMonitor + dashboards, blackbox-exporter (uptime probes + Discord alerts), extra-dashboards (cert-manager / Cilium / Longhorn / Node Exporter Full / Loki / Blackbox / Blocky / Energy / vLLM / Trivy JSONs as ConfigMaps). The CNPG chart ships its own dashboard into `monitoring`; its `sidecarLabel` default already sets `grafana_dashboard: "1"`, so setting `grafanaDashboard.labels` too renders the key twice and Flux fails the install with `mapping key "grafana_dashboard" already defined`.
- `clusters/homelab/gpu/` — NVIDIA GPU Operator plus the kubernetes-sigs NVIDIA DRA driver for `willow`, the part-time GPU worker (gaming desktop, RTX 3080, 10.10.10.8, tainted `nvidia.com/gpu=present:NoSchedule`). Driver and toolkit come from Talos extensions, so the operator runs with `driver.enabled`/`toolkit.enabled` false and `hostPaths.driverInstallDir: /usr/local`. The DRA driver allocates the GPU (`nvidiaDriverRoot: /usr/local`); the operator's device plugin is off, and the two must never both be on. Pods can still request `nvidia.com/gpu: 1`: the `gpu.nvidia.com` DeviceClass maps it (DRAExtendedResource, beta and on by default in 1.36). Do not use the operator's own `gpuCluster`/DRA mode; it crashes on Talos (gpu-operator#3139). Every wrapper with pods on willow (`gpu`, `dragonfly`, `model-csi`, `inference`) is `wait: false` because willow is often powered off or booted into CachyOS. Do not delete the Node while it is away: the NotReady Node keeps `GPUNodeAway` firing, which silences its alerts, and willow's pods reschedule on their own when it boots back into Talos. The NVIDIA driver is built per Talos release, so every Talos bump needs willow's own installer image too.
- `clusters/homelab/model-csi/` — ModelPack's model CSI driver (chart 0.1.2), willow only. Pods mount ModelPack artifacts from private GHCR as inline CSI volumes (`model.csi.modelpack.org/reference`). Artifacts are built by `.github/workflows/model-artifact.yaml` from `models/*.yaml` with modctl **v0.2.1**, the last release that writes the CNCF `vnd.cncf.*` names (later releases deliberately emit legacy `vnd.cnai.*`; read the tag message before bumping). GHCR credentials come from a SOPS Secret mounted over the chart's `docker-config` ConfigMap by a postRenderer, because the chart would render them into a plain ConfigMap. **FIXME (modctl-digest-pull):** reference models by tag (`:<hf revision>`), not digest: the driver's modctl pulls `ref.Tag()` and ignores digests. The workflow refuses to overwrite an existing tag to keep tags immutable. Switch to digests once upstream fixes it (see `models/README.md`). **TODO (containerd-artifact-mounts):** the CSI driver and Dragonfly are a stopgap. Once a Talos release ships a containerd that mounts OCI artifacts as image volumes (containerd#11381; today a ModelPack artifact mounts empty), replace the inline CSI volume in `inference/deployment-vllm.yaml` with `image: {reference: <artifact>@<digest>}` and remove `model-csi/` and `dragonfly/`.
- `clusters/homelab/system/` — cluster-level helpers (`kubelet-csr-approver`, `cluster-admin-oidc` for the SOPS-encrypted OIDC ClusterRoleBinding, Stakater `reloader`). Reloader restarts a workload when a ConfigMap or Secret it mounts changes, but only workloads annotated `reloader.stakater.com/auto: "true"` (today `ntfy` and `blocky`).
- `clusters/homelab/apps/` — workload manifests (deployments, services, HTTPRoutes, NetworkPolicies): `whoami`, `hello-public`, `game-2048`, `headlamp` (cluster-admin dashboard with CF Access OIDC, **LAN-only**), `home-assistant` (smart-home hub + smart-plug energy metrics source), `blocky`, `outline`, `minecraft`, `ntfy` (public push notifications at `ntfy.tylerrosnett.com`, deny-all auth with SOPS-provisioned users/tokens, `upstream-base-url` pointed at ntfy.sh for iOS delivery), `open-webui` (public ai chat at `llm.tylerrosnett.com`, OIDC via Cloudflare Access).
- `docs/` — gitignored local scratch, including the Aug 2026 remediation plans.
- `.github/workflows/` — PR validation (kustomize build, kubeconform, SOPS-encryption guard).
- `renovate.json` — config for the Mend-hosted Renovate GitHub App. Detects HelmRelease chart versions, OCI/HTTPS HelmRepositories, kustomize images, GHA digests, plus custom regex managers for `TALOS_VERSION=`/`KUBERNETES_VERSION=` in `talos/versions.env`, the FluxInstance minor, and the flux-operator chart tag. Gateway API and ExternalDNS CRD bumps come from the flux manager watching the `gateway-api` and `external-dns` GitRepository tags; the `external-dns` tag is grouped with the external-dns chart into one PR. Schedule is 6pm–5am weekdays plus weekends. **No automerge anywhere** — every PR is merged by hand on purpose. Renovate maintains a "Dependency Dashboard" issue tracking everything it finds.

Each subsystem follows the pattern: a directory with raw manifests + `kustomization.yaml`, and a sibling `<name>.yaml` Flux Kustomization wrapper that adds `dependsOn` and `decryption`. The root `clusters/homelab/kustomization.yaml` lists those wrappers.

**Do not add `healthChecks` to a wrapper.** Every wrapper sets `wait: true`, and Flux ignores `spec.healthChecks` entirely when `spec.wait` is true — `wait` already health-checks every resource the Kustomization applies. Declaring both reads like a cross-Kustomization ordering gate but silently is not one; use `dependsOn` for that.

## Cluster facts (don't re-derive)

- Controlplane nodes (bare metal, interface `eno1`): `oak` 10.10.10.5, `maple` 10.10.10.6, `pine` 10.10.10.7. Schedulable (the controlplane `KubeNodeConfig` patch sets no control-plane taint).
- Workers: `willow` (GPU, above) and two Dell PowerEdge R640s, `baobab` 10.10.10.9 and `redwood` 10.10.10.10 (interface `eno1np0`, label `homelab/node-class: big`, no taint). The R640s reach the rest of the cluster through a MikroTik CRS326 on UniFi Flex port 4, at 1 GbE; between themselves they run at 10 GbE. The Proxmox VM workers `birch` (`homelab/node-class: game`) and `cedar` (`bulk`) were removed on 2026-09-22. Minecraft keeps its `node-class: game` nodeSelector and is scaled to 0 until a game node is added.
- Kubernetes API VIP: `10.10.10.246` (Talos shared VIP on `eno1`).
- **Versions live in `talos/versions.env` and Renovate bumps them — read the file, don't trust a number written here.** Note that merging a Renovate Talos/k8s PR changes only git; the rollout (`talos/genconfig.sh` + `talosctl upgrade`) is manual and has historically lagged.
- CNI is `none` in Talos config — **Cilium is installed out-of-band**, so any networking work must account for Cilium being the actual CNI.
- `kube-proxy` is disabled (Cilium kube-proxy replacement expected). Cilium reaches the apiserver via **KubePrism** (`localhost:7445`), not the VIP: Talos moves the VIP on etcd health, not apiserver health, so a node with healthy etcd and a sick apiserver could otherwise stall every agent.
- Every control-plane node is a Lenovo ThinkCentre M700 Tiny (10HY001RUS) with two SATA disks; the M.2 slot has no PCIe lanes, so NVMe parts never show up. Since 2026-10-15: the 240 GB Intel D3-S4510 M.2 (`INTEL SSDSCKKB24`, power-loss protection) is the Talos system disk, selected by model in each node's `UnattendedInstallConfig` (`disk.model == "INTEL SSDSCKKB24"`) rather than size (both disks exceed 200 GB), so etcd fsyncs land on the PLP drive (p99 went from 6-10 ms to under 2 ms). The original 256 GB `SATA SSD` holds a single Talos `UserVolumeConfig` named `longhorn` (`talos/patches/controlplane/machine-longhorn-volume.yaml`, xfs, mounted at `/var/mnt/longhorn`) and nothing else; Longhorn's `defaultDataPath` points there. Longhorn node records were switched to that path by hand on each node (patch disks, delete stuck replica records, remove the default disk); they live outside git. System extensions (`talos/schematics/controlplane.yaml`): `iscsi-tools`, `util-linux-tools`.
- Each R640 installs Talos on its 480 GB Intel SATA SSD (`INTEL SSDSC2BB48`: the PERC passes it through and cuts the model to 16 characters) and gives Longhorn its 1.92 TB Samsung PM983 NVMe. The 512 GB WDC NVMe is unused. Longhorn adds the Samsung with the disk tag `big` when the node joins, from the label and annotation in the node's `KubeNodeConfig`. Only `longhorn-big` (2 copies, one per R640) and `longhorn-big-local` (1 copy, strict-local, on the pod's own node) place copies there; `allowEmptyDiskSelectorVolume: false` keeps the shared `longhorn` class on the Lenovo drives. With `createDefaultDiskLabeledNodes: true`, a new node gets no Longhorn drive unless it carries `node.longhorn.io/create-default-disk`.
- Kubelet uses `rotate-server-certificates: true`.
- The apiserver audit policy logs Secrets at **`Metadata`** level, deliberately. `RequestResponse` would write every SOPS-decrypted value Flux applies into the node audit log in plaintext — and Alloy tails that log into Loki. Don't raise it.

## Common commands

Talos config workflow (run from `talos/`):

```bash
./genconfig.sh                                              # render every node into clusterconfig/ (gitignored); ./genconfig.sh <node> for one
./dryrun.sh <node> <ip>                                     # masked diff of what apply would change; must read "No changes" after applying
talosctl apply-config -n <ip> -e <ip> -f clusterconfig/homelab-<node>.yaml
talosctl get disks --insecure -n <ip> -o yaml               # new machine in maintenance mode: confirm the install disk first
talosctl bootstrap -n 10.10.10.5 -e 10.10.10.5              # ONCE, new cluster only
talosctl kubeconfig -n 10.10.10.246 -e 10.10.10.246
```

**Never pipe a raw `talosctl apply-config --dry-run` to the chat or a log.** It prints the config diff on stderr, so `| mask` misses it and every CA key, the SA key and the bootstrap token come through in plaintext. Use `dryrun.sh`, or `2>&1 | ./mask.sh`.

Secrets:

```bash
talosctl gen secrets -o talsecret.sops.yaml && sops -e -i talsecret.sops.yaml   # new cluster only
sops <file>                                                                     # edit any SOPS-encrypted file
```

## SOPS / secrets

- Encryption is **age** with recipient `age1seegwzyg0ldnm2jerlpsyzkcrqctytqthwdpf0h9fs20w4nngqlqsvpaa0` (see `.sops.yaml`).
- Auto-encrypted paths: `talos/talsecret.sops.yaml`, `talos/patches/**/*.sops.yaml` (encrypted Talos patches — `genconfig.sh` decrypts them into a temp dir under the gitignored `clusterconfig/` and removes it on exit), and anything matching `clusters/.*/secrets/.*\.yaml`. When creating new secret files, place them under one of these paths so `.sops.yaml` rules apply automatically — otherwise they'll be committed in plaintext.
- Non-Secret resources can also be SOPS-encrypted (e.g. the ClusterRoleBinding at `system/cluster-admin-oidc/secrets/clusterrolebinding.sops.yaml` keeps the admin email out of plaintext git). Flux's KS-level `decryption: sops` patch (in `flux-system/flux-instance.yaml`) decrypts any kind, not just `Secret`.
- The private key lives outside the repo; `*.agekey` and `.secrets` are gitignored.
- Private key backups (2026-08-03): Apple Passwords and Bitwarden. To restore, place the `AGE-SECRET-KEY-1...` line in `~/.config/sops/age/keys.txt` and check it with `age-keygen -y` against the recipient above.
- `talos/clusterconfig/` is gitignored — never commit generated per-node configs.

## Conventions

- Single source of truth for node config is `talos/versions.env` + `talos/patches/{all,controlplane,worker}/` + `talos/nodes/<role>/<node>.yaml` + `talos/schematics/`. A node's folder under `nodes/` sets its role. Don't hand-edit rendered configs under `clusterconfig/`; change the source and regenerate. `clusterconfig/talhelper-baseline/` holds the last talhelper-rendered configs as a rollback point; it is not a source.
- Keep patches small and single-purpose. `genconfig.sh` applies them in file-name order (`all/`, then the role folder, then the node file), which is why the schedulable-control-plane change is split into `-1-drop-node-config` and `-2-node-config`. Write everything in the Talos 1.14 multi-document kinds (`KubeletConfig`, `KubeNodeConfig`, `UnattendedInstallConfig`, `HostnameConfig`, `LinkConfig`, `Layer2VIPConfig`, `KubeProxyConfig`, `KubeAPIServerConfig`, `KubeAuditPolicyConfig`, `KubeAuthenticationConfig`, …); setting the same field in a v1alpha1 `machine:`/`cluster:` block and a document fails with "already set in v1alpha1 config". CNI `none` is `controlplane/cluster-cni-none.yaml`, which deletes the `KubeFlannelCNIConfig` document. Sensitive patches use the `.sops.yaml` suffix (e.g. `controlplane/cluster-apiserver-oidc.sops.yaml`).
- Two patches pin Talos 1.14 defaults back to the pre-migration behaviour, and both matter to Longhorn: `all/security-profile.yaml` (`workloadIsolation: false`) and `all/ephemeral-volume.yaml` (EPHEMERAL `mount.secure: false`, so `/var` stays without `nosuid,nodev,noexec`; Longhorn executes engine binaries from `/var/lib/longhorn/engine-binaries`).
- The kubelet has no bind mount for `/var/mnt/longhorn`. Talos already mounts `/var/mnt` into the kubelet, and oak was proven on 2026-11-16 (fresh volume attach + write, reboot, full rebuild) without it.
- NTP is pinned to `time.cloudflare.com`.

## Gateway pattern (adding new apps)

Two Cilium Gateways are wired up:

- **Internal** — `cilium-gateway` in `kube-system`. Listens on `*.internal.tylerrosnett.com` (HTTP + HTTPS). LoadBalancer service with L2-announced LAN IP `10.10.10.200`. TLS terminated at the gateway using a Let's Encrypt wildcard cert (via cert-manager DNS01). LAN-only.
- **Public** — `cf-tunnel` in `kube-system`. Listens on `*.tylerrosnett.com` (HTTP). LoadBalancer service with LB IP `10.10.10.201` (not announced on LAN — see L2 scoping below). cloudflared connects to it via cluster DNS and exposes it through Cloudflare's edge with their cert. Public-internet-facing.

### Adding an internal-only app

App namespace doesn't need any special label. Create:
- `Namespace`
- `Deployment` + `Service`
- `HTTPRoute` with `parentRefs: [{ name: cilium-gateway, namespace: kube-system }]` and `hostnames: [<name>.internal.tylerrosnett.com]`

ExternalDNS auto-publishes `<name>.internal.tylerrosnett.com → 10.10.10.200` to Cloudflare DNS (the regex domain filter admits the apex, `*.internal.*`, the mail subdomains and the literal `*` wildcard, and deliberately not `.+\.tylerrosnett\.com`: public HTTPRoutes on `cf-tunnel` must resolve through the wildcard CNAME, not get A records for the unannounced `10.10.10.201`). TLS via the existing wildcard cert.

Optional polish: add a **Bookmark application** in Cloudflare Zero Trust (Access → Applications → Add → Bookmark) pointing at the new internal hostname so it shows up in the App Launcher (`https://tylerrosnett.cloudflareaccess.com/`). Bookmarks don't gate the destination (it's still LAN-only), just provide a directory.

### Adding a public-internet app

- `Namespace` **must carry label `expose-public: "true"`** (gates `cf-tunnel`'s `allowedRoutes` selector)
- `Deployment` + `Service`
- `HTTPRoute` with `parentRefs: [{ name: cf-tunnel, namespace: kube-system }]` and `hostnames: [<name>.tylerrosnett.com]`
- **`CiliumNetworkPolicy`** on the backend pods allowing ingress from `fromEntities: [ingress, host, remote-node]` (standard `NetworkPolicy` with `ipBlock` does NOT match Cilium's envoy-on-hostNetwork traffic — must use CNP). Reference template: `apps/hello-public/networkpolicy.yaml`.

DNS for public apps relies on the wildcard CNAME `*.tylerrosnett.com → <tunnel-id>.cfargotunnel.com` in Cloudflare. New apps need no DNS work. Cloudflare's Universal SSL covers `*.tylerrosnett.com` (one level), so don't use multi-level names like `<name>.something.tylerrosnett.com` for public apps — those won't have valid certs.

### L2 announcement scoping

`CiliumL2AnnouncementPolicy/default-l2-policy` has `serviceSelector: { lb-announce: "true" }`. Only services with that label get their LB IP announced on the LAN. The internal gateway sets it via `spec.infrastructure.labels` on the Gateway. Don't label services you don't want LAN-reachable.

**Never combine L2 announce with `externalTrafficPolicy: Local`.** Cilium's per-service lease election (`kubectl -n kube-system get lease | grep l2announce`) ignores pod placement, so a node with no local backend can win the lease, answer ARP, and blackhole all traffic. Symptom: pods Ready + endpoints populated but the LB IP times out from the LAN. Fix: delete the lease to force re-election; durable fix: use default `Cluster` policy. When retesting from a client, flush its ARP cache first (`sudo arp -d <ip>`) — a stale entry pointing at the old holder fakes continued failure after the lease moves.

## Observability conventions

- Everything lives in `monitoring` namespace.
- The namespace **must** carry `pod-security.kubernetes.io/enforce: privileged` — node-exporter needs `hostNetwork`/`hostPID` and PSA `restricted` will silently block its DaemonSet pods from scheduling (no pods created at all). Same pattern as `longhorn-system`.
- KPS HelmRelease has Talos-specific port overrides for kube-controller-manager (`10257`), kube-scheduler (`10259`), kube-etcd (`2381`), and `kubeProxy.enabled: false` (kube-proxy is disabled in this cluster). Don't forget these when bumping KPS or troubleshooting broken ServiceMonitor targets.
- Prometheus selector flips: `podMonitorSelectorNilUsesHelmValues: false` etc — so all PodMonitors/ServiceMonitors cluster-wide get picked up regardless of the `release` label. Required for Flux's PodMonitor in `flux-system` to be scraped.
- Grafana uses `deploymentStrategy: { type: Recreate, rollingUpdate: null }`. With a RWO Longhorn PVC, the default `RollingUpdate` deadlocks (new pod waits forever for PVC). Explicitly setting `rollingUpdate: null` is required because Helm's deep-merge otherwise keeps the chart's default `maxSurge`/`maxUnavailable`, which the K8s API rejects when `type: Recreate`.
- Dashboards are loaded via Grafana's sidecar by labeling ConfigMaps `grafana_dashboard: "1"` (KPS values set `sidecar.dashboards.searchNamespace: ALL` so the sidecar discovers from any namespace).
- **Sidecar-provisioned dashboard JSONs must define a `DS_PROMETHEUS` datasource template variable** in `templating.list` (`type: datasource, query: prometheus, hide: 2`). Provisioning does NOT substitute the `__inputs` block, so panels referencing `${DS_PROMETHEUS}` without the variable fail with "datasource not found" on every panel. See any existing JSON in `extra-dashboards/dashboards/` for the pattern.
- **Talos kube-controller-manager + kube-scheduler must bind on 0.0.0.0** for Prometheus to scrape them. Default Talos binds to 127.0.0.1 only. Fix lives at `talos/patches/cluster-scheduler-controller-bind.yaml`. Symptom of missing this: perpetual `KubeSchedulerInstanceUnreachable` / `KubeControllerManagerInstanceUnreachable` / `TargetDown` alerts even with KPS's port overrides set.
- **Prometheus + Alertmanager `externalUrl`** are set to `https://{prometheus,alertmanager}.internal.tylerrosnett.com`. Without these, "Source" links in Alertmanager UI and `generatorURL` in alert payloads default to in-cluster service DNS (`kube-prometheus-stack-prometheus.monitoring:9090`) which doesn't resolve outside the cluster.
- **Loki retention is compactor-based** (`loki.compactor.retention_enabled: true` + `delete_request_store: filesystem` + `limits_config.retention_period: 30d`). Loki refuses to start with retention enabled and no delete-request store. Without retention the 50Gi PVC grows until ingestion stops, silently.
- **ServiceMonitors default to OFF in the Loki, Longhorn and cert-manager charts** and are explicitly enabled in each HelmRelease. If a provisioned dashboard is permanently empty, check that first. cert-manager's values key is lowercase `prometheus.servicemonitor.enabled` — the camelCase spelling silently does nothing.
- **Prometheus sets both `retention: 14d` and `retentionSize: "45GiB"`** on a 50Gi PVC. The size backstop matters because time-based retention alone won't save you from a scrape-volume spike.
- **Longhorn manager restart-count cleanup is dangerous.** Deleting a `longhorn-manager` pod triggers an optimistic-concurrency race on Setting CR updates at startup (`Operation cannot be fulfilled on settings.longhorn.io "default-replica-count"`), which keeps fatal-exiting until contention settles. Symptom is a pod that keeps restarting after a clean delete. Resolution is to leave it alone or delete all longhorn-managers + driver-deployer together so they re-elect cleanly. Don't try to zero out their restart counts.

## OIDC auth (Cloudflare Access SaaS)

Interactive auth runs through Cloudflare Access SaaS applications, one per service: `Homelab` (Headlamp), `homelab-kubectl`, `Grafana`, `Outline`, `open-webui`, `AppFlowy` (SAML). The apiserver's audience (`cluster-apiserver-oidc.sops.yaml`) is the `Homelab` app's client ID, so kubelogin and Headlamp share that app. `homelab-kubectl` is an unused leftover with no policy attached; nothing in the cluster trusts its client ID. **Only GitHub OAuth is enabled as a CF Access login method** (email PIN and all other IdPs disabled in Zero Trust → Settings → Authentication). This means anyone reaching cluster auth must have a GitHub account permitted by the CF Access Rule Group.

- **kube-apiserver** validates id_tokens via a structured `AuthenticationConfiguration` (`KubeAuthenticationConfig` document in `talos/patches/cluster-apiserver-oidc.sops.yaml`, SOPS-encrypted): one `jwt` issuer with the CF Access URL and client ID as audience, username from the `email` claim, groups from `groups`, both with an empty prefix. Talos 1.14 passes `--authentication-config`, and kube-apiserver rejects `--oidc-*` flags alongside it, so don't move these back to `extraArgs`. The patch must keep Talos's default `anonymous` block (enabled only for `/livez`, `/readyz`, `/healthz`) because it replaces the whole `configuration` map.
- **ClusterRoleBinding** at `clusters/homelab/system/cluster-admin-oidc/secrets/clusterrolebinding.sops.yaml` (SOPS-encrypted) maps the user email → `cluster-admin`.
- **Headlamp** (`apps/headlamp/`) uses the `Homelab` SaaS app via browser flow. Helm values inject OIDC creds from the SOPS secret via Flux's `spec.valuesFrom` (not `secret.create: false`, which hits a chart bug that skips OIDC env injection).
- **kubectl** uses `kubelogin` against the `Homelab` app with `http://localhost:8000` as an additional redirect URL. The app has **Allow PKCE without Client Secret** enabled, so kubectl runs as a public client and needs no client secret (that toggle only *also* permits secret-less PKCE requests; confidential clients still pass their secret).
- **Grafana** (`observability/kube-prometheus-stack/`) is internal-only at `grafana.internal.tylerrosnett.com` and logs in through its own `Grafana` SaaS app with `auth.generic_oauth` (`use_pkce: true`, `auto_login`, `role_attribute_path: "'Admin'"`, the CF Access policy is the real gate). Client ID, secret and the `/authorization`, `/token`, `/userinfo` URLs come from the `grafana-oidc` SOPS Secret as `GF_AUTH_GENERIC_OAUTH_*` env vars via `envFromSecrets`. `oauth_allow_insecure_email_lookup: true` is there because users created by the old `auth.jwt` login (header `Cf-Access-Jwt-Assertion`, which only exists when traffic passes through Cloudflare) have no OAuth auth ID.

**CF Access SaaS OIDC gotchas** (don't re-derive these):
- **PKCE is required** by CF for SaaS apps. Headlamp values must set `config.oidc.usePKCE: true`; kubelogin must pass `--oidc-pkce-method=S256`. Without it CF rejects with `code_challenge is required for this client`.
- **Refresh tokens require explicit opt-in** on the CF Access SaaS app (toggle in the app's OIDC settings). Once enabled, request `offline_access` scope from clients (Headlamp `scopes: ... offline_access`, kubelogin `--oidc-extra-scope=offline_access`). With it on, sessions silently refresh; without it, you re-auth at every access-token expiry (~10 min default).
- **Custom claims on SaaS apps can only map IdP attributes**, not literal strings or Rule Group references. So you can't synthesize a `groups` claim with `homelab-admins` from CF alone — needs to come from a GitHub team or Google Workspace group. For single-user homelab, just bind by email and SOPS-encrypt the CRB.
- **Identity endpoint** for debugging claims: `https://tylerrosnett.cloudflareaccess.com/cdn-cgi/access/get-identity` (after logging in to any CF Access app). Returns session-level claims as JSON. Force re-auth via `https://tylerrosnett.cloudflareaccess.com/cdn-cgi/access/logout`.

When adding a new app that should be behind CF Access (rather than just LAN-only), create a SaaS app for it, choosing **OIDC on the first screen**: the protocol cannot be changed after creation, and picking the app from the catalog dropdown can preselect SAML. Attach a policy (`homelab-admins`), enable refresh tokens, and have the client request PKCE plus `openid email profile offline_access`.

## Kyverno admission policy

`security/kyverno/` (operator, CRDs, chart 3.10+) and `security/kyverno-policies/` (CEL `ValidatingPolicy` objects, `policies.kyverno.io/v1`) are two Flux Kustomizations per the CRD/CR ordering pattern. Kyverno 3.10 removed the legacy `ClusterPolicy` engine, and its chart refuses to upgrade while any `ClusterPolicy` exists, so never add one.

Each enforced policy is a pair: `<name>` (`validationActions: [Deny]`, `failurePolicy: Fail`) for every namespace except the infra list, and `<name>-audit` (`[Audit]`, `failurePolicy: Ignore`) for exactly that list. The list is `kube-system`, `flux-system`, `longhorn-system`, `monitoring`, `tailscale`, `cert-manager`, `kyverno`, `home-assistant`, `gpu-operator`, `model-csi`, `dragonfly`, `trivy-system` (operator-spawned scan pods whose specs come from the chart, not from git). It appears twice in each of the three files (`NotIn` and `In`), so keep both in sync. The audit twins fail open so a Kyverno outage can never block pods in `kube-system`. New namespaces are enforced by default. The admission controller runs 3 replicas because a failing-closed webhook with one replica blocks admission when its pod dies. Violations land in PolicyReports: `kubectl get polr -A`.

- Policies: `require-pinned-images` (tag must look version-pinned, with a leading digit and an optional `v` or `RELEASE.` prefix, or be digest-pinned; heuristic), `require-probes` (any one of liveness, readiness or startup), `require-requests` (CPU + memory requests on containers and initContainers), `require-cnp-in-public-namespaces` (Audit only, `resource.List` lookup of CiliumNetworkPolicies).
- The CNP policy's `resource.List` needs the `cilium.io` RBAC `extraResources` on **both** admissionController and reportsController in the operator HelmRelease. Without it, background scans silently error.
- Six namespaces carry `expose-public: "true"`: hello-public, game-2048, outline, storage, ntfy, open-webui.
- **`require-cnp-in-public-namespaces` must stay Audit.** Flux applies a Namespace before its CNP, so Deny would block every new public app.
- **`require-probes` skips Job-owned pods** (a `matchCondition` on ownerReferences), and its autogen covers only DaemonSets, Deployments and StatefulSets.
- **Ad-hoc pods in enforced namespaces are denied** unless they have requests, a pinned image and a probe. Run scratch pods in an audit namespace such as `monitoring`.
- A denial shows up as a ReplicaSet or Job that can't create pods. Check its events (`kubectl describe rs/<name>`), not the pod list. Helm upgrades report a timeout, not the denial.

## ExternalDNS owns the whole Cloudflare zone

`network/external-dns/` runs ExternalDNS v0.23 with two sources: `gateway-httproute` (internal app records) and `crd` (`DNSEndpoint` CRs in `cloudflare/dns/`). The `DNSEndpoint` CRD is not in the chart; `network/external-dns-crds.yaml` installs it from the external-dns GitRepository tag (same pattern as Gateway API, prune off because pruning the CRD would cascade-delete every DNSEndpoint and, with `policy: sync`, the mail records). Learned the hard way on 2026-10-09:

- **ExternalDNS never adopts a record it did not create.** The plan code checks every existing record at a name, of any managed type, and skips all creates at that name if any is unowned (logged only at debug level, so `logLevel: info` shows nothing but `All records are already up to date`). Hand-made records at a managed name must be deleted so ExternalDNS can recreate them. A Workers **custom domain** is such a record (a locked `AAAA 100::`); that is why the `tylerrosnett-com` Worker is bound with a **route** on `tylerrosnett.com/*` instead, and the apex `AAAA 100::` placeholder lives in `dnsendpoints.yaml`.
- **Ownership markers are `edns-<type>.<name>`** (`txtPrefix: "edns-%{record_type}."`, wildcard `*` replaced by `wildcard`). The record type must be in the prefix and the prefix must end in a dot, or the apex marker lands outside the zone. Changing the prefix orphans every marker; the old `edns-` markers were deleted by hand once.
- **TXT targets are quoted** in the DNSEndpoint because Cloudflare stores and returns them quoted; an unquoted target would be re-applied every minute. Symptom of a mismatch: `UPDATE` lines for the same record on every 1m cycle.
- **`managedRecordTypes` must list MX and TXT explicitly**; the default is A/AAAA/CNAME only.
- Cloudflare's TXT set at one name is one unit to ExternalDNS, so everything at the apex (SPF, Proton verification, Google verification) has to be declared together.

## Tailscale subnet router

`network/tailscale/` (operator + CRD install) and `network/tailscale-connectors/` (Connector CRs) are split into two Flux Kustomizations because the Connector CRD is installed by the operator's chart — CRs can't be reconciled before the CRD exists. `tailscale-connectors` has `dependsOn: tailscale`.

- OAuth client (Tailscale admin) provides the `operator-oauth` secret. The Helm chart's `oauth.clientId`/`oauth.clientSecret` are left empty in values; the secret is pre-created and the chart's deployment auto-references it via `envFrom`.
- ACL must include `tagOwners: { tag:homelab: ["autogroup:admin"] }` — operator tags managed devices with `tag:homelab` (`operatorConfig.defaultTags` + `proxyConfig.defaultTags`).
- **`tailscale` namespace needs `pod-security.kubernetes.io/enforce: privileged`** — subnet-router pods use privileged containers (sysctls + raw networking). Symptom of missing this: `FailedCreate` on the StatefulSet with `violates PodSecurity "baseline:latest": privileged`.
- HA via 2 separate `Connector` CRs (subnet-router-a/b) advertising the same route. Tailscale handles failover between subnet routers automatically.
- Routes must be approved in the Tailscale admin UI after pods register — this is one-time manual.
- Tailscale split DNS on the personal tailnet covers only `arboretumlab.com` → bonsai (`10.10.100.10`). There is no split DNS for `*.internal.tylerrosnett.com`: those names are public Cloudflare records (ExternalDNS) pointing at `10.10.10.200`, reached over the `10.10.10.0/24` subnet route.

**Pattern for any operator with CRDs + CRs in this repo:** split into two Flux Kustomizations (operator-installs-CRDs first, CRs second with `dependsOn`). Don't put both in one kustomize bundle — Flux dry-run validation fails on the CRs before the CRDs land.

## Blocky DNS ad-blocking

`apps/blocky/` runs [Blocky](https://github.com/0xERR0R/blocky) as the LAN's DNS resolver and ad/tracker blocker. UniFi DHCP on the Trusted network hands out `10.10.10.202` directly, with no secondary DNS (deliberate: everything gets filtered). Blocky filters against the denylists and forwards clean queries to Cloudflare DoT. Rollback = set Trusted's DHCP DNS back to Auto in UniFi.

- Raw manifests (no first-party Helm chart). Config is a ConfigMap (`config.yml`); `queryLog.type: none` (no per-request logging by choice — aggregate Prometheus metrics only). Upstreams are Cloudflare DoT (`tcp-tls:1.1.1.1:853` / `1.0.0.1:853`). Denylists: StevenBlack + hagezi pro, with an inline allowlist for false positives.
- **2 replicas** with `requiredDuringScheduling` pod anti-affinity (DNS shouldn't flap on a node reboot). Namespace PSA is **`restricted`** — Blocky runs non-root and only needs `NET_BIND_SERVICE` (the one cap `restricted` permits) to bind :53.
- **DNS Service** is `LoadBalancer` at `10.10.10.202` (`lb-announce: "true"` for L2 announce), ports 53/UDP+TCP, default `externalTrafficPolicy` (`Cluster` — do NOT set `Local`, see L2 announcement scoping). Separate ClusterIP `blocky-metrics:4000` backs the ServiceMonitor (`release: kube-prometheus-stack`). No gateway HTTPRoute — Blocky has no web UI.
- **Conditional forwarding**: `arboretumlab.com` and `100.10.10.in-addr.arpa` go to Technitium on bonsai (`10.10.100.10`), the only authoritative source for the lab zone (forward and reverse). Blocky's queries leave via the node IPs on Trusted, which the UniFi Trusted → Lab-mgmt allow policy permits. Lab records are deliberately not published in Cloudflare.
- **Blocky reads its config only at startup.** Reloader restarts the Deployment when the ConfigMap changes, so a merged config change rolls out with no manual step.

## Home Assistant + smart-plug energy monitoring

`apps/home-assistant/` runs HA as a plain container (no Supervisor → **no add-on store, no UI file editor**). `hostNetwork: true` + `ClusterFirstWithHostNet` so HA can do mDNS discovery of LAN devices (Shelly plugs, HomeKit). Exposed at `ha.internal.tylerrosnett.com` / `homeassistant.internal.tylerrosnett.com` via the internal gateway. Config lives on the Longhorn PVC, **not in git** — edit via `kubectl -n home-assistant exec -it deploy/home-assistant -- vi /config/configuration.yaml`.

Energy pipeline: Shelly Plug US Gen4 (LAN; currently unplugged — when reconnected they need Trusted DHCP reservations, since the old pfSense mappings and hostnames are gone) → HA Shelly integration → HA `prometheus:` integration → ServiceMonitor scrape → Grafana `Energy / Smart Plugs` dashboard (`extra-dashboards/dashboards/energy.json`).

Gotchas (don't re-derive):

- HA's `prometheus:` block in `configuration.yaml` uses `namespace: hass` → metrics are `hass_sensor_power_w`, `hass_sensor_energy_kwh`, `hass_binary_sensor_state` (community dashboards usually assume the default `homeassistant_` prefix).
- The `filter.include_entity_globs` must match **current entity IDs** (`sensor.homelab_plug_*`). Renaming entities in HA silently breaks the export — symptom is `up{job="home-assistant"} == 1` (endpoint healthy, `hass_area_info` present) but zero sensor metrics. The integration only reads config at startup: `kubectl -n home-assistant rollout restart deploy/home-assistant` after any change.
- ServiceMonitor lives in the `home-assistant` namespace because **the bearer-token Secret must be in the same namespace as the ServiceMonitor** (prometheus-operator constraint). Token is an HA long-lived access token, SOPS-encrypted at `apps/home-assistant/secrets/prometheus-token.sops.yaml`.
- The Service needs `labels: app: home-assistant` — ServiceMonitors select Services by label, and the original Service had none.
- Plugs are set to power-on default "On" and front-button lock (they feed cluster nodes/router); their `switch.*` entities are disabled in HA so nothing can toggle them. Factory reset: hold button 10s **within 60s of plug-in**.

## ntfy push notifications

`apps/ntfy/` runs [ntfy](https://ntfy.sh) publicly at `ntfy.tylerrosnett.com` (cf-tunnel). Nothing in-cluster publishes to it yet — Discord keeps the Alertmanager traffic.

- **Auth is deny-all** with users/tokens provisioned declaratively from the SOPS secret via `NTFY_AUTH_USERS` / `NTFY_AUTH_TOKENS` env vars (`user:bcrypt-hash:role` / `user:token[:label]`). Provisioned tokens must be `tk_` + 29 lowercase alphanumerics. Generate the hash with `podman run --rm -it docker.io/binwiederhier/ntfy:v2.27.0 user hash` (the `user` command exists only in the Linux server build — macOS brew ntfy is client-only).
- **Credential rotation:** ntfy reads `NTFY_AUTH_USERS` / `NTFY_AUTH_TOKENS` only at startup. Reloader restarts the Deployment when the SOPS-provisioned Secret changes, so editing the SOPS file is enough.
- `upstream-base-url: https://ntfy.sh` is required for iOS delivery: ntfy.sh relays a wake-up through APNS, then the phone fetches the message from this server.
- The CNP allows the gateway entities plus a `fromEndpoints` rule for Prometheus. Any future in-cluster publisher (e.g. Alertmanager) needs its own `fromEndpoints` rule — `fromEntities` alone drops pod-to-pod traffic (learned when a storage helper job could not reach its own server).
- Deployment uses `strategy: Recreate` (RWO Longhorn PVC) — same RollingUpdate deadlock avoidance as Grafana.

## Uptime monitoring and Discord alerts

`observability/blackbox-exporter/` owns the uptime side end-to-end:

- **`prometheus-blackbox-exporter`** HelmRelease (community chart; version lives in the HelmRelease, Renovate bumps it) with `http_2xx`, `http_2xx_insecure`, `tcp_connect` modules. ServiceMonitor enabled with `release: kube-prometheus-stack` label for KPS discovery. This repo's `http_2xx` accepts `[200, 301, 302, 401, 403]`, which is why probing an endpoint that 403s on `GET /` (e.g. Garage's S3 API at `files.tylerrosnett.com`, which answers `AccessDenied` to anonymous requests) is safe rather than a permanent false alarm.
- **`Probe` CRDs** in `probes.yaml` — split into `public-endpoints` and `internal-endpoints`, 60s interval. Add targets to the static list; don't add new Probe resources unless you need different modules/labels.
- **`PrometheusRule`** in `rules.yaml` with 4 alerts: `EndpointDown`, `EndpointSlow`, `CertExpiringSoon`, `CertExpired`. All use `severity: warning|critical`. `CertExpiringSoon` is bounded to `> 0 and < 14d` so it doesn't swallow `CertExpired`. Note `CertExpired` still can't fire under `http_2xx`: an expired cert fails the handshake, so `probe_ssl_earliest_cert_expiry` stops being reported instead of going negative, and `EndpointDown` fires. Switching those probes to `http_2xx_insecure` would be the real fix.
- **Platform alerts** live separately in `observability/kube-prometheus-stack/prometheusrule-platform.yaml` (Flux reconcile failures, Longhorn volume health, cert-manager renewal, Loki). **Flux exports no `gotk_resource_info` or `gotk_reconcile_condition`** — the controllers only emit `gotk_reconcile_duration_seconds` and `controller_runtime_*`, so alerts there are built on `controller_runtime_reconcile_total{result="error"}` and `up`. Resource-state metrics would need kube-state-metrics `customResourceState` config, which doesn't exist here (that's also why `flux-monitoring/dashboards/cluster.json` renders empty).
- **`AlertmanagerConfig`** in `alertmanagerconfig.yaml` — single route with `severity =~ warning|critical` matcher routes to a `discord_configs` receiver. Webhook URL pulled from `secrets/discord-webhook.sops.yaml` via `apiURL.name/key` Secret ref.
- KPS values set `alertmanagerConfigSelector: { matchLabels: { alertmanagerConfig: discord } }` so the operator picks up the CRD. Required — by default KPS's selector matches nothing.
- **willow absence:** `GPUNodeAway` (`gpu/prometheusrule.yaml`, `severity: none`, so never routed) fires while willow is not Ready, and five `inhibitRules` in the `discord` AlertmanagerConfig silence willow's node alerts, everything in `gpu-operator`, `inference`, `model-csi` and `dragonfly`, `TargetDown` for the `kubelet`/`node-exporter` jobs, and DaemonSet/pod alerts for `cilium`, `cilium-envoy` and node-exporter. Those last three are not node-scoped (the alerts carry no `node` label), so the same failures on another node are hidden while willow is away. Leave the Node object in place while willow is away: deleting it ends `GPUNodeAway`, and the Pending vLLM pod and willow's DaemonSets would then alert. If another DaemonSet or scrape job starts running on willow, add it here.
- **Watchdog is suppressed** by the severity matcher (it's `severity: none`). Don't broaden the matcher or Discord gets a heartbeat ping every 30s.
- **Live alert state is sticky** — Alertmanager keeps alerts in their original group until they resolve. After changing route matchers, restart the Alertmanager pod (`kubectl -n monitoring delete pod alertmanager-kube-prometheus-stack-alertmanager-0`) to force re-evaluation.
