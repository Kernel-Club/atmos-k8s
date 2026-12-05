# atmos-k8s

Everything that runs inside the on-premise Kubernetes cluster of **Atmos** (nodes `k8s-cp` and `k8s-w1`), delivered by Flux (GitOps).

```text
Nexus 1.0.N-sha ─► Flux ─► commit Deploy ─► Helm upgrade of dev  ─► http://dev.atmos.lan ─► Dev-Verify
Nexus 1.0.N     ─► Flux ─► commit Deploy ─► Helm upgrade of prod ─► http://atmos.lan     ─► Prod-Verify
```

> k3s itself is installed by [atmos-ansible](https://github.com/Kernel-Club/atmos-ansible) (`roles/k3s/`). This repository holds only the workloads.
>
> The cluster pulls images only from Nexus on the `nexus-traefik` VM, so it keeps running while the `jenkins` VM is stopped.

## Contents

| Path | What it does |
|---|---|
| `clusters/atmos/flux-system/` | Flux itself (written by `flux bootstrap`); Git access with the token of the bot account `atmos-bot13` (patch in `kustomization.yaml`) |
| `clusters/atmos/apps/` | The application (chart `charts/atmos/`) in two namespaces: `dev/` and `prod/` (Namespace, ResourceQuota, HelmRelease each); image automation (`images.yaml`, `image-update.yaml`); webhooks to Jenkins after an upgrade (`verify.yaml`) |
| `clusters/atmos/monitoring/` | What the monitoring on the Mac needs inside the cluster (namespace `monitoring`): kube-state-metrics, read-only access of the Prometheus on the Mac, NetworkPolicy for the Flux metrics |
| `charts/atmos/` | Helm chart: frontend, backend, MongoDB, Redis, Ingress, NetworkPolicy, memory limits |

Flux applies everything under `clusters/atmos/`; the chart and the values are not applied directly.

| Address | Service |
|---|---|
| `http://dev.atmos.lan` | Application in dev: every new image of develop |
| `http://atmos.lan` | Application in prod: releases only (`/` → frontend, `/api` → backend) |

## Delivery

Flux scans the backend image in Nexus every minute (Jenkins pushes the frontend first, so the backend tag means both images exist). Two policies pick the newest version by semver:

| Policy | Tags | Environment |
|---|---|---|
| `atmos-backend` | `1.0.N-<short sha>`: every build of `develop` | dev |
| `atmos-backend-release` | `1.0.N`: releases, the same images under a second tag | prod |

The image automation writes the tag of both images to the marked lines in `spec.values` of the HelmRelease and commits it to `main` (`Deploy <tag>`, as `atmos-bot13`). Flux then upgrades that environment; Helm waits until the new pods are ready, retries a failed upgrade twice and rolls back to the last good release. After a successful upgrade, Flux calls Jenkins (`Dev-Verify` or `Prod-Verify`).

Both HelmReleases use `reconcileStrategy: ChartVersion`: an environment is upgraded only by its own values or a new version in `charts/atmos/Chart.yaml`. Raise that version with every change of the chart templates.

From a merge in `develop` to new pods in dev: about 5 minutes.

```bash
flux get helmreleases -A      # deployed version and failures (READY False with the reason)
flux get images all -A        # scanned tags, selected image, last automation run
helm history atmos -n dev     # upgrades and rollbacks (-n prod for prod)
```

**Rollback:**

```bash
flux suspend image update --all -n flux-system   # stop Flux from selecting the newest image again
git revert <Deploy commit>, Pull Request, merge  # restore the previous version of dev or prod
flux resume image update --all -n flux-system    # after the fix is built
```

**Logs:** `kubectl logs -n dev deploy/backend` (or `-n prod`; `--previous` after a restart). There is no central log storage.

## Monitoring and alerts

Prometheus, Alertmanager and Grafana run on the Mac, outside the cluster they watch (Ansible role `monitoring` in [atmos-ansible](https://github.com/Kernel-Club/atmos-ansible)). The cluster keeps only what they need from inside:

| File | What it does |
|---|---|
| `kube-state-metrics.yaml` | kube-state-metrics (chart `prometheus-community/kube-state-metrics` 9.1.0): metrics of the Kubernetes objects for the alerts `NodeNotReady` and `PodRestartingLoop` |
| `external-prometheus.yaml` | ServiceAccount `external-prometheus` with a read-only ClusterRole: find the targets and read their metrics through the proxy of the API server (no Secrets, no changes) |
| `flux-metrics-from-api-server.yaml` | NetworkPolicy in `flux-system`: port 8080 of the Flux controllers from the flannel address of `k8s-cp`, where the API server runs (the policy `allow-scraping` of Flux allows only pods) |

Pod addresses (`10.42.x.x`) are not reachable from the Mac, so the Prometheus on the Mac scrapes everything in the cluster through `https://192.168.0.51:6443` with the token of `external-prometheus`. The token is in the Secret `external-prometheus-token` (filled in by Kubernetes) and copied by hand into Ansible Vault (`vault_external_prometheus_token`):

```bash
kubectl get secret external-prometheus-token -n monitoring -o jsonpath='{.data.token}' | base64 -d | pbcopy
```

Paste it with `ansible-vault edit group_vars/all/vault.yml` in atmos-ansible, then `pbcopy < /dev/null`. If the Secret is recreated, the token changes and the vault must be updated.

## Secrets

Not stored in Git. Created by hand with `kubectl create secret`, before Flux installs what needs them; the platform ones come from Ansible Vault in `atmos-ansible` (run these commands in that folder).

The application reads the Secret `atmos-secrets` (keys `openweather-api-key`, `mongodb-password`) in each namespace. The MongoDB password is different in dev and prod, so a leaked dev password does not open prod. Create them before the first install (fish):

```bash
for env in dev prod
  kubectl create namespace $env
  kubectl create secret generic atmos-secrets -n $env \
    --from-literal=openweather-api-key=(ansible localhost -m debug -a 'msg={{ vault_openweather_api_key }}' | grep msg | cut -d'"' -f4) \
    --from-literal=mongodb-password=(ansible localhost -m debug -a "msg={{ vault_mongodb_password_$env }}" | grep msg | cut -d'"' -f4)
end
```

The MongoDB password is set only when the volume is created: changing it in the Secret later does not change it in MongoDB.

Secrets of Flux (namespace `flux-system`):

```bash
# Git access: bot account atmos-bot13, fine-grained token (atmos-k8s only, Contents read and write, expires; see the vault)
kubectl create secret generic flux-git-bot -n flux-system --from-literal=username=atmos-bot13 --from-literal=password=(ansible localhost -m debug -a 'msg={{ vault_flux_git_token }}' | grep msg | cut -d'"' -f4)
# Nexus scan: read-only user and the platform CA
kubectl create secret docker-registry nexus-pull -n flux-system --docker-server=nexus.atmos.lan:5000 --docker-username=cluster-pull --docker-password=(ansible localhost -m debug -a 'msg={{ vault_nexus_pull_password }}' | grep msg | cut -d'"' -f4)
kubectl create secret generic nexus-ca -n flux-system --from-file=ca.crt=$HOME/.atmos/pki/ca.crt
# Webhook of Jenkins that starts Dev-Verify after a deploy to dev (clusters/atmos/apps/verify.yaml)
kubectl create secret generic verify-webhook -n flux-system --from-literal=address="https://jenkins.atmos.lan/generic-webhook-trigger/invoke?token="(ansible localhost -m debug -a 'msg={{ vault_verify_webhook_token }}' | grep msg | cut -d'"' -f4)
# Webhook of Jenkins that starts Prod-Verify after a release to prod (the same file)
kubectl create secret generic prod-verify-webhook -n flux-system --from-literal=address="https://jenkins.atmos.lan/generic-webhook-trigger/invoke?token="(ansible localhost -m debug -a 'msg={{ vault_prod_verify_webhook_token }}' | grep msg | cut -d'"' -f4)
```

## Install Flux on a new cluster

The patch in `clusters/atmos/flux-system/kustomization.yaml` already points Git access to the Secret `flux-git-bot`, so it must exist before the bootstrap.

1. `kubectl create namespace flux-system`, then create the Secrets of Flux above (and the Secrets of `dev` and `prod`).
2. Create a fine-grained token for Kernel-Club, only `atmos-k8s`, Administration and Contents read and write, 7 days; copy it.
3. Bootstrap (the image automation controllers are extra components):

```bash
set -x GITHUB_TOKEN (pbpaste)
flux bootstrap github --token-auth --owner=Kernel-Club --repository=atmos-k8s --branch=main --path=clusters/atmos --components-extra=image-reflector-controller,image-automation-controller
set -e GITHUB_TOKEN
```

4. Delete the token on GitHub and the Secret with it: `kubectl delete secret flux-system -n flux-system`.

## Related

| Repository | Role |
|---|---|
| [atmos-dev](https://github.com/Kernel-Club/atmos-dev) | Application source and on-premise docs (`docs/on-premise/`) |
| [atmos-ansible](https://github.com/Kernel-Club/atmos-ansible) | Servers and k3s installation |
| [atmos-jenkins](https://github.com/Kernel-Club/atmos-jenkins) | Jenkins: builds and releases the images; full release path |

Branching: `main` is the state of the cluster; changes via `feature/*` / `fix/*` and a Pull Request. Flux commits image tags directly to `main` ([branching model](https://github.com/Kernel-Club/atmos-dev/blob/develop/docs/on-premise/branching-model.md)).
