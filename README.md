# openproject-mcp-manifests

GitOps target for the `openproject-mcp` platform. ArgoCD watches this repo;
nothing here is meant to be `kubectl apply`-ed by humans.

## Layout

```
manifests/openproject-mcp/
  base/                  # minimal kustomize base - ns, deployment, service, SA
  overlays/
    dev/                 # 1 replica, low resource limits, latest image
    staging/             # 2 replicas, mid limits, semver-pinned tag
    prod/                # 3 replicas, prod limits + PDB, semver-pinned tag
```

## Why kustomize and not Helm?

The companion Helm chart lives in `openproject-mcp-charts` (published via
GitHub Pages) and is the "downstream consumer" path. The manifests repo
is the path **ArgoCD** uses to deploy our own envs.

Kustomize-only here for two reasons:
1. ArgoCD image-updater writes back to a kustomize-style image field
   cleanly. With Helm we'd be patching values.yaml which is messier.
2. No template logic in the deploy path - the manifests repo shows the
   exact YAML that goes to the cluster, no rendering step. Easier to
   review in a PR.

The two paths render the same workload type-by-type; chart consumers and
ArgoCD see the same Deployment, just produced differently.

## ArgoCD wiring

Lives in the main repo at `argocd/applications/openproject-mcp-{dev,staging,prod}.yaml`.
Each Application points at `manifests/openproject-mcp/overlays/<env>`.

## Local verify

```bash
kustomize build manifests/openproject-mcp/overlays/dev
kustomize build manifests/openproject-mcp/overlays/staging
kustomize build manifests/openproject-mcp/overlays/prod
```

All three should emit valid YAML.

## Image updates

Two paths can push to this repo:
1. Jenkins (main repo): after a successful build, bumps the image tag in
   the dev overlay's `kustomization.yaml` and commits.
2. argocd-image-updater: watches Docker Hub for new tags matching each
   env's allow_tags regex, writes via the deploy key in `argocd-image-updater`.

Both go through `main`. No PR gate today; if we add one, image-updater
gets a `git-write-back-target: pr` config.

## Manual image bump

If neither automation runs and you need to roll forward:

```bash
cd manifests/openproject-mcp/overlays/dev
kustomize edit set image gsst3ja/openproject-mcp:v0.4.2
git commit -am "bump dev to v0.4.2"
git push
```

ArgoCD picks up within 3m on default poll interval.

## Current image tags (state at last sync)

| Env     | Image tag | Source                     |
|---------|-----------|----------------------------|
| dev     | v0.4.2    | image-updater (semver-rc)  |
| staging | v0.4.0    | image-updater (semver)     |
| prod    | v0.1.0    | manual PR (still on init)  |

Prod has not been promoted yet - waiting on first end-to-end SLO bake.

## See also

- `github.com/gssteja/openproject-mcp` - source code, Dockerfile, Jenkinsfile,
  Helm chart, argocd Application definitions
- `github.com/gssteja/openproject-mcp-charts` - published Helm chart repo
  (for downstream consumers, not our own deploys)
- `github.com/gssteja/openproject-mcp-operator` - Go operator + CRD
