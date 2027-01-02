# AGENTS.md — Bealvio/flux-mgmt

Guide for AI agents (and humans) working in this repo. **Keep this file up to date:** whenever you make a significant change (new app, new upstream build script, change to the bootstrap/sync flow, new Sveltos ClusterProfile, change to update automation, new cross-repo dependency, or a gotcha you had to discover the hard way), update the relevant section here in the same PR/commit.

## What this repo is

GitOps source of truth for the **management cluster** (`bealv-mgmt`), reconciled by **FluxCD** (installed and managed by the **flux-operator**). The management cluster runs the platform that creates and feeds the child/workload clusters:

- **Cluster API** (operator + Proxmox infra provider + Kamaji control-plane provider + in-cluster IPAM) to create child clusters.
- **Sveltos** to push add-ons (Flux, cert-manager, Cilium, ingress, monitoring, CSI…) to child clusters selected by labels.
- Shared infra: Vault (+ unsealer), PowerDNS (+ operator), MinIO, Velero, external-secrets, trust-manager, cert-manager, monitoring, chihiro (self-service "Kubernetes as a service" portal).

The main workload cluster is **`bealv`**, whose own GitOps repo is **[Bealvio/bealv](https://github.com/Bealvio/bealv)**. Child cluster repos are resolved by name: `https://github.com/Bealvio/{{ .Cluster.metadata.name }}`.

## Layout

```
bootstrap/
  cilium/           # CNI bundle + L2 LB config (applied at cluster bootstrap)
  kubernetes/       # kubeadm config + secrets template for the mgmt cluster
  tf/vault/         # terraform for Vault
  fluxcd/
    kustomization.yaml, repo.yaml, sync.yaml, apps.yaml   # the Flux entrypoint
    setup/instance.yaml   # FluxInstance (flux-operator CR): components, patches (tmpfs, --concurrent=2)
    upstream/             # GENERATED flux-operator install.yaml (buildFlux)
gitops/
  kustomizations/   # one Flux Kustomization per app -> ./gitops/apps/<app>
  apps/<app>/       # the manifests; `upstream/` subdirs are GENERATED, don't hand-edit
nix/                # nix derivations that fetch & package upstream manifests
npins/sources.json  # pinned upstream versions (drives the generated upstream/ dirs)
scripts/renovate-post-upgrade.sh  # pin -> build* script mapping, run by Renovate after a pin bump
renovate.json5      # Renovate config (all dependency updates)
devenv.nix          # dev shell + build scripts
```

### Flux wiring

- `GitRepository/infra` → this repo, `main`, only `/bootstrap/fluxcd` and `/gitops` are included (see `ignore:` in `bootstrap/fluxcd/repo.yaml`).
- `Kustomization/flux-system` → `bootstrap/fluxcd/setup` (FluxInstance).
- `Kustomization/flux-operator` → `bootstrap/fluxcd/upstream`.
- `Kustomization/apps` → `gitops/kustomizations` (interval 10m, prune). Each file there is a Kustomization for one app (interval 10m, 30m for CRD/upstream bundles; usually `prune: true`, sometimes `healthChecks`/`dependsOn`). HelmReleases use 30m+. A new commit is still applied within ~1 min: the GitRepository polls every 1m and a new revision triggers the Kustomizations immediately; the interval only paces drift correction. Child clusters get the same (Sveltos `fluxcd` / `monitoring` templates).
- Everything is namespace `flux-system`, secret `github-fluxcd-chan` for GitHub access.

### What reaches the child clusters (important for blast radius)

Sveltos ClusterProfiles in `gitops/apps/sveltos/clusterprofiles/` deploy **paths of this repo** onto child clusters (e.g. `bealv`) through a `GitRepository/mgmt` created on each child. Changing these paths changes **every matching child cluster**, not just mgmt.

**Add-on labels** (argus-style, one file per add-on in `clusterprofiles/`). A child cluster gets an add-on when its CAPI `Cluster` carries the label. Every workload profile also requires `type: workload` (the mgmt SveltosCluster is `type: mgmt`):

| Label on the CAPI Cluster                            | Add-on (file)                                                                              | Paths deployed                                                        |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| `addons.bealv.io/flux: enabled`                      | flux-operator, FluxInstance, `GitRepository/mgmt` + `infra` (`fluxcd.yaml`)                | `bootstrap/fluxcd/upstream/`                                          |
| `addons.bealv.io/cilium: enabled`                    | Cilium chart + L2 policy; LB IP for the child API on mgmt (`cilium.yaml`)                  | -                                                                     |
| `addons.bealv.io/cert-manager: gatewayapi`/`generic` | cert-manager variant; Vault ClusterIssuer via the cert-vault trigger (`cert-manager.yaml`) | `gitops/apps/cert-manager/upstream`, `.../setup`                      |
| `addons.bealv.io/trust-manager: enabled`             | trust-manager (`trust-manager.yaml`)                                                       | `gitops/apps/trust-manager`                                           |
| `addons.bealv.io/external-dns: enabled`              | external-dns + PowerDNS zone (`external-dns.yaml`; also needs cert-manager)                | `clusterprofiles/templates/external-dns`                              |
| `addons.bealv.io/external-secrets: enabled`          | ESO + Vault backend (`external-secret.yaml`)                                               | -                                                                     |
| `addons.bealv.io/external-snapshotter: enabled`      | CSI snapshotter (`external-snapshotter.yaml`)                                              | `gitops/apps/external-snapshotter`                                    |
| `addons.bealv.io/ingress-controller: enabled`        | contour/envoy (`ingress-controller.yaml`)                                                  | `gitops/apps/ingress-controller`                                      |
| `addons.bealv.io/ingress-replication: enabled`       | Ingress → HTTPRoute mirroring (`ingress-replication.yaml`)                                 | -                                                                     |
| `addons.bealv.io/proxmox-csi: enabled`               | Proxmox CSI (`proxmox-csi.yaml`)                                                           | `gitops/apps/proxmox-csi`                                             |
| `addons.bealv.io/monitoring: enabled`                | kube-prometheus + remote_write to Mimir (`monitoring.yaml`)                                | `gitops/apps/monitoring` + `monitoring/upstream/kube-prometheus/crds` |
| `addons.bealv.io/velero: enabled`                    | Velero + bucket on minio-clusters (`velero.yaml`)                                          | `clusterprofiles/templates/velero`                                    |
| `addons.bealv.io/ballast: enabled`                   | Ballast right-sizing (`ballast.yaml`)                                                      | `gitops/apps/ballast` (+ `enrollment`)                                |
| `addons.bealv.io/descheduler: enabled`               | descheduler (`descheduler.yaml`)                                                           | `gitops/apps/descheduler`                                             |
| `addons.bealv.io/capsule: enabled`                   | Capsule tenants (`capsule.yaml`)                                                           | -                                                                     |

Any other value (chihiro writes `disabled`) means off. bealv's labels are set by hand (`kubectl -n capi-system label cluster bealv …`), including `chihiro.io/readonly=true` (shown in chihiro, never edited or deleted by it); clusters created by chihiro get them from `gitops/apps/chihiro/cm.yaml`, where each add-on is an admin toggle.

**Changing selectors or labels without withdrawing anything.** A ClusterProfile that stops matching a cluster (selector or label change, or the profile renamed/deleted) withdraws what it deployed, unless it is `LeavePolicies`. Many profiles changing at once also redeploys everything to the children (on 2026-10-02 that overloaded kamaji-etcd and took bealv's API down). So:

1. add new labels to the clusters first (additive, nothing changes);
2. change selectors a few profiles per PR. `scripts/sveltos-match-diff.sh [origin/main]` must print "match sets identical": it compares, for every ClusterProfile/EventTrigger (cluster, source and destination selectors), the live clusters matched at the base ref and in the working tree. `scripts/check-addon-labels.py` must pass: every selector, including those in ConfigMap templates rendered by EventTriggers (e.g. `cert-manager-configs-<cluster>`), uses only the catalog keys;
3. remove old labels last, and only after a live check shows nothing still using them: selectors of `clusterprofile,profile,eventtrigger` (including generated `sveltos-*` / `*-<cluster>` profiles) **and `eventsource` `labelFilters` on CAPI Clusters**. An EventSource that stops matching a cluster drops the event, and its EventTrigger deletes the profile generated for it (on 2026-10-03 removing `cni` from bealv did that to the `cilium-lb` profile; its resources survived only because the trigger is `LeavePolicies`);
4. never rename a profile.

The child's own repo (e.g. Bealvio/bealv) is wired as `GitRepository/infra` + `Kustomization/apps` → `./gitops/kustomizations` by `fluxcd.yaml`.

## Environment & tooling

Use devenv (see workspace rules): `devenv shell -- <cmd>` or `direnv` (`.envrc` runs `use devenv`). The shell provides `kustomize`, `npins`, `yq`, `treefmt` (via the nixbook devenv module) and these generators:

| Script                       | Regenerates                                                             |
| ---------------------------- | ----------------------------------------------------------------------- |
| `buildFlux <version>`        | `bootstrap/fluxcd/upstream/` (flux-operator)                            |
| `buildCertManager <version>` | `gitops/apps/cert-manager/upstream/`                                    |
| `buildCapi <version>`        | `gitops/apps/cluster-api/upstream/`                                     |
| `buildKubeProm`              | `gitops/apps/monitoring/upstream/` (kube-prometheus + grafana-operator) |
| `buildSnapshotter`           | `gitops/apps/external-snapshotter/upstream/`                            |
| `buildIngressContour`        | `gitops/apps/ingress-controller/upstream/`                              |
| `buildKamaji`                | `gitops/apps/kamaji/upstream/`                                          |

Always run `devenv shell treefmt` before committing generated output. Entering `devenv shell` also installs git pre-commit hooks (treefmt, shellcheck, mdsh) and may reformat files.

If `devenv shell` fails with ``The option `dotenv.resolved' was accessed but has no value defined``, the devenv CLI is newer than the modules in `devenv.lock`: run `devenv update` and commit the lock. npins ≥ 0.5 needs the v8 `sources.json` format (`npins upgrade`). Validate with `kustomize build gitops/apps/<app>` for anything you touch.

## Update automation (Renovate)

All dependency updates come from **self-hosted Renovate**:

- **Workflow:** `.github/workflows/renovate.yaml` runs every 4h, on manual dispatch, and on pushes that change the config.
- **Identity:** the `update-chan` GitHub App (secrets `APP_ID`/`PRIVATE_KEY`).
- **Config:** `renovate.json5`.
- **Overview:** the **Dependency Dashboard** issue lists every pending, rate-limited or approval-gated update. Tick a checkbox there to force or approve one.

What is covered:

| Source                                                                                                                                                                                                                                                                                           | Manager                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- |
| Container images in manifests under `gitops/`                                                                                                                                                                                                                                                    | `kubernetes`                                        |
| HelmRelease charts (HelmRepository / OCI). Images inside `spec.values` are **not** extracted: annotate them or add a narrow regex (e.g. the velero plugin initContainer)                                                                                                                         | `flux` / custom regex                               |
| `images:` in kustomizations                                                                                                                                                                                                                                                                      | `kustomize` (grafana-operator excluded, see npins)  |
| `bootstrap/tf/vault` providers                                                                                                                                                                                                                                                                   | `terraform`                                         |
| Workflow actions (grouped, weekly)                                                                                                                                                                                                                                                               | `github-actions`                                    |
| `npins/sources.json` release pins (`GitRelease`) and branch pins (`Git`, weekly)                                                                                                                                                                                                                 | custom regex → `postUpgradeTasks`                   |
| Anything annotated with a `# renovate: datasource=<ds> depName=<name> [registryUrl=…] [versioning=…]` comment on the line above: CAPI provider `version:` + `fetchConfig.url`, konnectivity, Sveltos helm charts (cilium, capsule), Grafana CR version, kamaji-etcd, the Renovate version itself | custom regex                                        |
| Operator images in hand-vendored bundles (dragonfly, powerdns-operator, kubipam)                                                                                                                                                                                                                 | custom regex, **dashboard approval only** + warning |

**npins flow:** Renovate bumps `version` (or `revision` for branch pins), then runs `devenv shell -- ./scripts/renovate-post-upgrade.sh <pin> <version>`. The script runs `npins update --partial <pin>`, the matching `build*` generator (plus the yq tag edits for kamaji/grafana-operator) and `treefmt`. The PR therefore contains the whole regenerated `upstream/` bundle (images, CRDs, RBAC). When adding a pin or generator, add its case to that script.

**Generated `upstream/` dirs are in `ignorePaths`,** so Renovate never bumps single images inside them. `crossplane/upstream` is hand-written and _is_ managed.

**To make Renovate track a new value it can't detect,** add a `# renovate:` comment above it (see existing examples) rather than a new custom manager.

Other details:

- Commits and PR titles look like `chore(deps): update <dep> to <version>`. Updates must be at least 2 days old (except `zot.bealv.io/*` and Renovate itself). No automerge except for the **safe apps** (last `packageRules` in `renovate.json5`): velero-ui (patch and minor), sveltos-dashboard and mimir-distributed (patches only) automerge on Renovate's next run (rebase, `ignoreTests` since there is no CI). Only leaf apps that nothing on mgmt or the children depends on belong there.
- PowerDNS workloads (`gitops/apps/powerdns/**`) are deliberately not updated.
- **Docker Hub 403 past page 10:** anonymous tag listing stops there, Renovate falls back to a list without dates, and `minimumReleaseAge` keeps undated releases pending forever. `RENOVATE_DOCKER_MAX_PAGES: "10"` in the workflow avoids it. GHCR never provides dates: `minimumReleaseAgeBehaviour: "timestamp-optional"` proposes those updates without the 2-day wait.
- devenv in the workflow comes from `nixos-26.11`, not `nixpkgs-unstable`: unstable's devenv stopped building on 2026-12-25 (libgit2 2.0) and every run failed before Renovate started.
- No CI checks run on PRs; review is manual.

## Reviewing / merging dependency PRs

1. Look at the **semantic** change (parse YAML; ignore description reflow). Look for CRD field removals, RBAC changes, flag/arg changes, renamed resources (e.g. contour `contour-certgen-vX-Y-Z` Job name changes each release — fine).
2. Read upstream release notes for minor/major bumps and 0.x minor bumps; check config/flags used in this repo against removals.
3. Remember the blast radius table above: cert-manager, flux-operator, contour/envoy, snapshotter and monitoring changes also roll to child clusters.
4. Renovate PRs touching the same file get rebased automatically after a merge; tick "rebase" in the PR if needed.
5. After merge Flux picks it up within ~1–2 min (GitRepository 1m; a new revision triggers the Kustomizations at once, their 10m/30m intervals are only for drift). To force: `flux reconcile source git infra -n flux-system` then `flux reconcile kustomization <name> -n flux-system` (`nix run nixpkgs#fluxcd -- …` if `flux` isn't on PATH). The API servers are on the private `10.250.0.0/24` network (mgmt `10.250.0.3`, bealv `10.250.0.13`), reachable only from inside the LAN/VPN.

### Lessons learned / pending upgrades

- **Image-only bumps of operators are dangerous**: a PR that only changes an operator image inside a vendored bundle leaves CRDs/RBAC at the old version (this is why vendored bundles are dashboard-approval only in Renovate). Operator upgrades need a full regen of the upstream bundle.
- cert-manager ≥ v1.21 renamed the controller metrics Service port to `http-metrics` → `gitops/apps/monitoring/servicemonitors/cert-manager.yaml` must match.
- external-dns ≥ v0.22 requires `--policy` and defaults to the `external-dns.kubernetes.io/` annotation prefix. We set `--policy=sync --enable-legacy-annotation-prefix` in `gitops/apps/external-dns/internal-deploy.yaml` **and** in the Sveltos template `gitops/apps/sveltos/clusterprofiles/templates/external-dns/deploy-patch.yaml`, whose args list fully replaces the base one. Keep both in sync.
- Pending (as of 2026-09-28), deliberately not merged:
  - dragonfly-operator v1.6.x and powerdns-operator v0.4.x (PR #172). dragonfly v1.6 adds NetworkPolicies that allow same-namespace clients only, plus new RBAC and a new env var. powerdns v0.4 has a breaking CRD change (Zone becomes namespaced, v1alpha2).
  - csi-provisioner v6.3.0 (PR #179) needs Kubernetes ≥ 1.34: no longer blocked, mgmt runs ≥ 1.36 since 2026-10-03.
- Pending (as of 2027-01-02), deliberately not merged:
  - kamaji-etcd v3.7.x (PR #312). etcd only upgrades to 3.7 from 3.6.11+, so it went to v3.6.18 first. Before 3.7: check that all members run 3.6.18 and are healthy (`etcdctl endpoint status/health`), take a snapshot from the leader, then merge. Once every member is on 3.7, rolling back means restoring that snapshot. The chart passes no `--experimental-*` flags (removed in 3.7).
  - external-secrets v3 (PR #293). v3 drops `v1beta1` from the CRDs, and mgmt was installed at v0.14 (before v0.16, when the storage version became `v1`), so `status.storedVersions` likely still lists `v1beta1`. The API server then refuses the v3 CRDs and the HelmRelease fails. On mgmt **and every child with `addons.bealv.io/external-secrets`**, on 2.x: `kubectl replace` every ExternalSecret/ClusterExternalSecret/SecretStore/ClusterSecretStore, then set the four CRDs' `status.storedVersions` to `["v1"]` (upstream `docs/guides/migration-3.0.md`). Never delete the CRDs. v3 also takes write access to stores/generators away from the `edit`/`admin` roles; Flux and Sveltos are unaffected.
  - velero-plugin-for-aws v1.15 (PR #292) is for Velero 1.19; chart 12.2.6 ships Velero 1.18.2 (plugin v1.14.x). Merge together with a chart bump to Velero 1.19.
- `bootstrap/kubernetes/kubeadm.yaml` is only read by `kubeadm init`; upgrades use the live `kube-system/kubeadm-config` and `kubelet-config` ConfigMaps. Keep it at the cluster's version and kubeadm API (`v1beta4`; kubeadm 1.37 removed `v1beta3`), validated with `kubeadm config validate --config`. Kubelet feature gates set there end up in `kubelet-config` and every node's `/var/lib/kubelet/config.yaml`: kubelet 1.37 refuses to start on a removed gate (`SidecarContainers`), so drop GA gates from the ConfigMap before a kubelet minor bump.

## Ballast (request right-sizing)

Adopted from RPCU/argus. `gitops/apps/ballast` (operator HelmRelease, webhook post-rendered to `failurePolicy: Ignore`) and `gitops/apps/ballast/enrollment` (a `MutatingAdmissionPolicy` that labels controller-owned pods with the Ballast mode and the identity `ballast.bealv.io/workload=<ns>--<workload>`; skips pods with a CPU limit, Jobs/bare pods, CNPG instances and system/storage/monitoring namespaces). Deployed to children by the Sveltos `ballast` profile (opt-in label `ballast: "true"` on the CAPI Cluster; chihiro defaults to `"false"`).

- Mode is `measure` (collect only). Flip it to `apply` in `enrollment-policy.yaml` once `kubectl get workloadprofiles` looks sane; pods are then sized at their next restart. In-place resize stays dry-run until clusters are ≥ 1.35.
- Metrics come from metrics.k8s.io (prometheus-adapter of the `monitoring` profile), so monitoring must be on for that cluster.
- The enrollment policy uses `MutatingAdmissionPolicy` `v1` (clusters ≥ 1.36). `--feature-gates=MutatingAdmissionPolicy=true` and `--runtime-config=admissionregistration.k8s.io/v1beta1=true` in the `KamajiControlPlaneTemplate` are leftovers from 1.34: drop them with the next change that restarts the control plane.
- Kill switch: `kubectl -n ballast-system create configmap ballast-kill-switch`.

## Metrics: Mimir

Adapted from RPCU/argus. `gitops/apps/mimir` (Kustomizations `mimir-bucket` then `mimir`) runs `mimir-distributed` on mgmt: 1 replica per component, no Kafka, no ruler or alertmanager. Blocks go to bucket `mimir` on minio-clusters and are kept 15 days.

- The bucket, policy and user are provider-minio MRs (`deletionPolicy: Orphan`). The user's keys are written to Secret `monitoring/mimir-s3`, so nothing is seeded by hand. The bucket and policy sit in a separate Kustomization because the provider's webhook rejects the user until the policy exists in MinIO.
- Senders: mgmt's Prometheus pushes to `http://mimir-gateway.monitoring.svc/api/v1/push` (patch in `gitops/kustomizations/monitoring.yaml`). Children push to `https://mimir.bealv-mgmt.lan/api/v1/push` (patch in the Sveltos `monitoring` profile). Both drop the raw API server/etcd histogram buckets (about half of mgmt's ~390k series); their recording rules are still sent. The `cluster` external label tells clusters apart.
- Alerting stays in each cluster's Prometheus/Alertmanager. `PrometheusRemoteStorageFailures` / `PrometheusRemoteWriteBehind` fire if Mimir stops accepting writes.
- Grafana: datasource `mimir` is the **default** in every Grafana (mgmt: `monitoring-mgmt/mimir-datasource.yaml`; bealv: in Bealvio/bealv), so dashboards open on all clusters and the `cluster` variable picks one. The local Prometheus stays in each dashboard's `datasource` dropdown (24h, that cluster only; there `cluster` is empty and `cluster=~""` matches everything).
- Multi-cluster dashboards: kube-prometheus' own `Kubernetes / …` dashboards already have `cluster`. The others are built by `devenv shell -- buildDashboards` (`nix/grafana-dashboards.nix` → `gitops/apps/monitoring/grafana-dashboards/generated`). `nix/dashboards/multicluster.py` adds the `datasource`/`cluster` variables and injects `cluster=~"$cluster"` into every query with `promtool promql label-matchers set`, and fails the build if a query can't be rewritten. Sources are pinned (grafana.com revision or git commit + sha256). To add a dashboard, add it to `external` there and rebuild; don't add `grafanaCom`/`url` GrafanaDashboards directly, they would not have the cluster picker. kube-prometheus dashboards without a visible `cluster` are rebuilt as `<configmap>-mc` and repointed by patches in `gitops/apps/monitoring/kustomization.yaml` (the upstream/ bundle is left as is: regenerating it currently drifts a lot).
- Storage must be S3, not filesystem: with separate ingester, compactor and store-gateway pods, the compactor never sees the blocks, so retention never applies.

## Priorities (mgmt)

`gitops/apps/priorities`: a MutatingAdmissionPolicy gives new pods in the platform namespaces (child control planes, Kamaji, CAPI, Vault, ESO, PowerDNS, Contour, cert-manager, Flux, Sveltos) the PriorityClass `bealv-platform`, unless they name one. kazuma runs near its memory limit, and a pod above its requests is evicted by priority first: monitoring goes before bealv's API. Pods that were already running get it at their next restart.

## Descheduler

`gitops/apps/descheduler` (kubernetes-sigs descheduler chart, Deployment mode, every 30m) runs on mgmt (Flux Kustomization `descheduler`) and on children labelled `descheduler: "true"` (Sveltos `descheduler` profile). It is there to rebalance after a node reboot/drain and to fix broken affinity/taint/spread placement. The policy is deliberately conservative:

- pods with a PVC are protected, and so are system-critical pods (`nodeFit` is on);
- `kube-system`, `capi-system` (Kamaji tenant control planes, i.e. the bealv API server), `kamaji-system`, `vault` and the unsealer are excluded;
- at most 2 evictions per node, 1 per namespace and 5 per run;
- `LowNodeUtilization` uses requests: a node under 20% CPU+memory is underutilized, and pods move off nodes above 60%.

Before changing the policy, dry-run it locally. Extract the binary with `crane export registry.k8s.io/descheduler/descheduler:<tag> - | tar -x bin/descheduler`, then run `bin/descheduler --kubeconfig <kc> --policy-config-file <rendered policy.yaml> --dry-run`.

## Upgrading CAPI / providers (bealv workers must not roll)

State (2026-10-02): CAPI core + kubeadm bootstrap v1.12.11, CAPMOX v0.9.1 (templates `v1alpha2`), IPAM in-cluster v1.1.0, Kamaji provider v0.19.0, Kamaji 26.9.5-edge; ClusterClass and KubeadmConfigTemplate are CAPI `v1beta2`.

- **Pause the cluster** for anything that can change how CAPI computes bealv's templates (provider API versions, CAPI core): `kubectl -n capi-system patch cluster bealv --type merge -p '{"spec":{"paused":true}}'`, wait for the `Paused` condition, unpause when verified.
- **The alt worker class is the GPU group.** `templateAltID` must point at a kaassopeia template tagged `gpu` (nixOS-server CI publishes it with `hostpci0: mapping=igpu,mdev=i915-GVTg_V5_4`; full clones copy it). The iGPU (Proxmox PCI mapping `igpu`, `0000:00:02.0`) has one GVT-g vGPU slot, so `default-worker-alt` rolls out delete-first (`maxSurge: 0`, `maxUnavailable: 1`): the GPU node is down for a few minutes per rollout, and no other VM may hold the vGPU (a hand-added `hostpci` elsewhere blocks the new alt VM from starting). Nodes get `node-role.kubernetes.io/gpu`; pods request `gpu.intel.com/i915` (intel-gpu-plugin). CAPMOX's token needs `PVEMappingUser` on `/mapping/pci/igpu`.
- **Kubelets pull images in parallel** (`KamajiControlPlaneTemplate` `kubelet.configurationJSONPatches`: `serializeImagePulls: false`, `maxParallelImagePulls: 5`, QPS 10/burst 20). It lands in the tenant's `kube-system/kubelet-config`, which kubeadm reads at join, so only nodes joining afterwards get it. With the default serialized pulls a fresh worker waited 5-10 min for its ~60 images.
- **Worker rollouts are delete-first with a 120 s drain timeout** (both classes): downtime is accepted on the 2-node workload clusters and a surge VM costs host RAM. bealv also carries the Cluster annotation `topology.cluster.x-k8s.io/upgrade-concurrency: "2"` so both worker classes upgrade at the same time (set live, the Cluster is not in git).
- **chihiro picks the worker template from the Kubernetes version**: `nodeTemplate` in `gitops/apps/chihiro/cm.yaml` maps each version to its current `k8s-v<version>` kaassopeia template (constrained `select`, as in RPCU/hestia). When nixOS-server CI publishes a new template (the old one becomes `superseded-…`) or a version is added to `CHIHIRO_AVAILABLE_VERSIONS` (`deploy.yaml`), update both. It is create-only: chihiro writes select edits as strings, and `templateID` is an integer. chihiro does not offer `default-worker-alt` (the GPU group, whose vGPU slot belongs to bealv).
- **Worker RAM is set by the Cluster variable `workerMemoryMiB`** (both classes; bealv: 16384). Unset, workers inherit reference template 997's 32 GB, and 4 x 32 GB workers during a rollout (2 replicas + surge + alt) made the Proxmox host OOM-kill VMs (2026-10-03). Size it so `(replicas + 1 surge) x workers + mgmt VMs` fits the host. Changing it rotates both worker classes. Likewise `workerNumCores` (one socket of N cores; unset = the template's 4 vCPU, as on bealv). chihiro clusters default to 2 vCPU / 8192 MiB (`workerCpus` / `workerMemoryMiB` in `gitops/apps/chihiro/cm.yaml`, editable, written to `spec.topology.variables[3]`/`[2]`: keep that order in the template).
- **Worker disk storage comes from the template unless `storage`/`storageAlt` is set.** Both worker classes share `kamaji-proxmox-v2` and differ only by `templateID`/`templateAltID`; without the optional Cluster variables `storage` (default-worker) and `storageAlt` (default-worker-alt), CAPMOX passes no target storage and Proxmox full-clones onto the template's own storage. Set them (Proxmox storage IDs, e.g. `disk_hdd`/`disk_hddb`) to pin each class; setting one rotates that class's workers.
- **CAPI matches ClusterClass patch selectors on the exact `apiVersion`.** When a provider changes its storage version, move the templates, ClusterClass refs _and_ selectors together. A stale selector silently drops the `templateID` patches (997/996) and rolls the workers onto the base template 102.
- **Migrate manifests by copying the stored object**, not by hand: read it back in the new version (`kubectl get <kind>.<version>.<group> ...`), then prove with a server-side dry-run (`--server-side --field-manager=kustomize-controller --dry-run=server`) that the result is identical to what is stored, and that base template + patch equals the cluster's current templates (`bealv-worker-*`).
- Save `{generation, spec}` of bealv's KamajiControlPlane, MachineDeployments and worker templates before, and diff after unpausing; no change means no rollout.
- Before a provider bump, compare the live webhook configurations with the _old_ release manifest: Helm can leave stale webhooks behind (Kamaji 26.x upgrade left `vdatastore.kb.io` → DataStore never Ready, tenant control planes unreconciled).
- CAPI picks up edits of ClusterClass templates only on its periodic resync (up to ~10 min).
- Renovate caps: konnectivity on the Kubernetes minor (`<0.37` for bealv on 1.36; raise it when the clusters move), Kamaji provider `<0.20` (v0.20+ = CAPI v1beta2 contract, no longer reconciles bealv without CLASTIX's paid conversion), CAPI core one minor at a time (`<1.13`).
- Kamaji provider v0.19 → v0.21 (v1beta2 contract) was done without CLASTIX's paid conversion: KamajiControlPlane(Template) `v1alpha2` spec is a strict superset of `v1alpha1`, so a storage-version migration is enough. With bealv paused: transitional CRDs serving both versions (`v1alpha2` storage, conversion `None`), `kubectl replace` each object as `v1alpha2` (same UID: the TenantControlPlane is owned by the KCP's UID, never delete/recreate it), set CRD `status.storedVersions` to `["v1alpha2"]`, then bump the provider and the git refs. Rehearsed on a local 1.34 apiserver first. Two gotchas after the old version stops being served: (1) objects still carrying `managedFields` entries for the removed version make Flux's server-side apply fail with "request to convert CR to an invalid group/version" — reset them with a JSON patch `replace /metadata/managedFields [{}]` (spec untouched); (2) kustomize-controller keeps its discovery cache, so its health check reports the object `NotFound` — `kubectl -n flux-system rollout restart deploy/kustomize-controller`. Owner references on the TenantControlPlane are moved to `v1alpha2` by the new controller on its first reconcile (a few one-off "no matches for kind ... v1alpha1" log lines before that are harmless).

## Conventions

- GitHub only allows **rebase merges** (`gh pr merge --rebase`); branches are auto-deleted. `main` is unprotected.
- Commit messages: conventional-ish (`fix:`, `chore(deps):`, `feat ✨:`, `refactor 🎨 (scope):`).
- Don't hand-edit `upstream/` directories; patch via kustomize patches next to them (e.g. `monitoring/*-patch.yaml`, `ingress-controller/cm-patch.yaml`).
- Secrets come from Vault through external-secrets (`ExternalSecret` → `ClusterSecretStore/vault-backend`); never commit plaintext credentials.
- Kamaji GitRepository tag / image tag and the CAPMOX `fetchConfig.url` drifted from their pins under updatecli (fixed 2026-10): when reviewing a Renovate PR for these, check that both values moved together.
- Tenant control planes (KamajiControlPlaneTemplate): apiserver/scheduler/controller-manager/konnectivity have resource requests (else BestEffort, first evicted under node memory pressure), a hostname topology spread (one replica per mgmt node, `matchLabelKeys` so surge rollouts schedule), and konnectivity `--keepalive-time=60s` on agent and server. Without the keepalive, a tenant LB IP moving between mgmt nodes (Cilium L2 lease failover, e.g. a node reboot) leaves the tunnel silently dead for up to 1h: `kubectl logs/exec/top`, aggregated APIs and webhooks time out. Quick fix: `kubectl -n kube-system rollout restart ds/konnectivity-agent` in the child. Keepalive must stay >= 30s (server EnforcementPolicy). mgmt nodes have 10 GB RAM: each bealv apiserver replica is ~1.6 GB.
- The Kamaji chart version never changes (`0.0.0+latest`), so its HelmRelease needs `reconcileStrategy: Revision`. Without it 26.12.3 ran with the old chart, had no RBAC for CronJobs and crash-looped (2026-12-27).
- Kamaji tags changed format in 2026-03 (`edge-YY.M.P` → `YY.M.P-edge`); the Renovate versioning regex accepts both. Upgrading Kamaji also upgrades the bundled kamaji-etcd chart (version from the tag's `Chart.lock`, not the `>=` range). Since 26.x the parent chart switches kamaji-etcd to cert-manager certs (new CA), a ServiceMonitor and a liveness probe: `kamaji/setup/helmrelease.yaml` pins the old behaviour (`selfSignedCertificates`, `datastore.headless`, `livenessProbe: null`, `securityContext: null`) so bealv's datastore keeps its CA and the etcd pods don't restart. Before a Kamaji bump, render old vs new with `helm template` using the locked subchart and diff the etcd StatefulSet/DataStore.
- Leader-election leases renew every 10s, not 2s (lease 60s / renew 40s / retry 10s): tenant kube-scheduler and kube-controller-manager (KamajiControlPlaneTemplate) and Cilium's operator and L2 announcements (Sveltos `cilium-bootstrap`). mgmt has the same: Cilium operator in `gitops/apps/cilium/helmrelease.yaml` (its L2 leases are 30s/20s/5s because they carry bealv's API IP), and kube-scheduler/kube-controller-manager flags set by hand in `/etc/kubernetes/manifests` on each mgmt node (2026-10-05, backups in `/etc/kubernetes/manifests-backup-20261005`) and recorded in `bootstrap/kubernetes/kubeadm.yaml`. The live `kube-system/kubeadm-config` must also carry them or the next `kubeadm upgrade` drops them. 2s renewals were most of etcd's writes, and kamaji-etcd plus the mgmt etcd sit on one worn NVMe mirror on proxmox-alv (slow fsyncs → bealv API timeouts, 2026-10-05). The cost is up to 60s before a dead leader or a dead node's LB IP fails over. Cilium agents only read the L2 settings at start (`rollOutCiliumPods` is off): `kubectl -n kube-system rollout restart ds/cilium` after changing them.
- Slower leader locks also for Flux (mgmt and children), snapshot-controller and the Proxmox CSI sidecars (60s lease / 50s / 10s), and no lock at all for the single-copy Crossplane, Dragonfly operator and vault-unseal-controller (`maxSurge: 0` instead: don't scale them past 1). After a crash a new copy can wait up to 60s for its lock. trust-manager, CNPG and the CAPI IPAM/Kamaji providers have no setting for the renewal interval. RPCU measured 82-86% of kamaji-etcd's writes as Lease renewals.
- `kamaji-etcd` has a PodDisruptionBudget (`gitops/apps/kamaji/setup/etcd-pdb.yaml`, one member at a time): a drain waits instead of breaking the tenant datastore's quorum.
- Tenant control planes roll with `maxSurge: 0, maxUnavailable: 1` (KamajiControlPlaneTemplate): a surge rollout doesn't fit in mgmt memory.
- Generators (`build*` in devenv.nix) go through `build_into`: build first, abort on empty output, copy from `"$out"/.`. The old `cp -r $(nix-build …)/* dir` copied the whole root filesystem into the repo when nix-build failed (`<nixpkgs>` unset); `<nixpkgs>` is now the npins pin.
- Known quirk: `nix/fluxcd.nix` fetch URL contains `flux-operator/flux-operator/releases` (duplicated path segment); `buildFlux` prefetches the hash from the correct URL — if `buildFlux` fails to fetch, fix the URL in `nix/fluxcd.nix`.

## Crossplane

Crossplane 2 with provider-vault v4 (SafeStart) and provider-minio. The chart's default `*` activation is off: only the kinds in `gitops/apps/crossplane/providers/activation.yaml` get a CRD (provider-vault ships ~250, 7 are used; the unused ones cost ~300 MB per API server).

- **Using a new provider kind: add it to `activation.yaml` first**, otherwise its CRD doesn't exist. This includes kinds used only by Sveltos templates (`clusterprofiles/`).
- Activation is one-way. To drop a kind: remove it from the list, check that no object of that kind exists, then delete its `mrd` and its `crd` (the MRD comes back `Inactive`).
- Before a provider major, pause its resources with `kubectl annotate ... crossplane.io/paused=true --field-manager=crossplane-upgrade`: Flux strips annotations set by the default kubectl field manager. Unpause one by one and check that `crossplane.io/external-name` and the `cert-manager-approle*` secrets don't change.
- After CRDs change, kube-state-metrics can hang while still Ready (targets down, `kubectl top nodes` empty): delete its pod. The same helps when an API server restart pushes it to its memory limit and it saturates the node's system disk (pods stuck in `ContainerCreating`); its limit is 400Mi for that reason.

## Vault

The chart version and the Vault version are separate: `server.image.tag` in `gitops/apps/vault/helmrelease.yaml` pins Vault (1.19.0). The StatefulSet is `OnDelete`, so a new tag only applies when `vault-0` is deleted or its node drained. To move to 2.x: read the upgrade guides, check that a recent `velero-mgmt` backup of `vault` is `Completed`, change the tag, delete `vault-0`, and check it is unsealed and `vault status` is healthy. File storage has no downgrade path other than the backup.

## Backups

`gitops/apps/pvc-backups`: daily Velero Schedules (12:00 UTC, kopia file-level, kept 160h) of `vault`, `kamaji-system` (kamaji-etcd, i.e. the child clusters' control-plane data) and `powerdns`, to bucket `velero-mgmt` on minio-mgmt (100Gi).

- `VeleroBackupMissing` (`gitops/apps/monitoring/prometheusrules/velero.yaml`, mgmt and children) warns when a schedule has had no successful backup for 36h; the other two alerts only see backups that ran.
- `minio-clusters` is deliberately not backed up: it holds bealv's own Velero backups and Mimir blocks, and copying it (~70Gi) filled minio-mgmt, so every mgmt backup failed from 2026-10-10 to 2026-12-23. bealv's backups therefore exist only on minio-clusters.
- A full bucket also blocks Velero's own expiry (deleting needs to write): backups stay `Deleting` and maintenance jobs fail with `XMinioStorageFull`. Check with `kubectl -n velero get backups.velero.io`.

## Keep this file current

If you change anything described above, or learn something a future agent would otherwise have to rediscover, update this AGENTS.md in the same change. Also keep the sibling doc in Bealvio/bealv consistent when cross-repo behaviour changes.
