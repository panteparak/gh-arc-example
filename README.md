# Setup Instructions

## 1. Create GitHub Application
1. Follow Setup Instructions in https://docs.github.com/en/actions/tutorials/use-actions-runner-controller/authenticate-to-the-api

2. Once completed step 1, we will get 3 values (github_app_id, github_app_installation_id, github_app_private_key). (Github PAT token can be used too but token rotation will need to be maintain as well as risks of token leakage.)

3. Populate secrets with or edit `secrets` folder (kustomize)

PATH: `installer/replicaset-runner-example/secrets/`

## 2. Runner Installation
### Kustomize
1. `cd installer`
2. `kustomize build . --enable-helm`

### Helm
1. `helm upgrade --install runner-scale-set-controller --namespace "arc-systems" -f installer/controller/values-controller.yaml oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set-controller --version=0.13.0`

2. `helm upgrade --install arc-runner-set-ubuntu-general  -n arc-runners -f installer/replicaset-runner-example/values-ubuntu-x64-general.yaml oci://ghcr.io/actions/actions-runner-controller-charts/gha-runner-scale-set --version=0.13.0`
---

## Optimizations
To Improve performance and pre-load custom toolings, we can fork `ghcr.io/actions/actions-runner:latest` and install pre-baked tools so we can skip setup steps (like setup-node, setup-python)

Base Image: https://github.com/actions/runner-images