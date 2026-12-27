# Upgrading `terraform-kubernetes-foundation`

This module requires Terraform or OpenTofu `>= 1.11` and `hashicorp/helm ~> 3.3`, with `hashicorp/kubernetes ~> 3.3` for the optional configuration submodule.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Review each chart's upgrade notes and supported Kubernetes versions. Helm provider compatibility alone does
not establish chart compatibility. Back up PKI material and storage. Follow upstream procedures for custom
resource definitions (CRDs). Uninstalling a release can leave CRDs and persistent volumes behind.

Keep earlier stages enabled in their own states. Check service account replacements and IAM associations
when renaming identities. Rehearse upgrades on a disposable cluster before production use.
These steps have not been tested on a live cluster.

## From v1.0.0 to v1.0.1

Istio retired its old chart host. Applying this patch upgrades Istio if you use the module defaults.

| Setting                         | v1.0.0                                                | v1.0.1                                       |
| ------------------------------- | ----------------------------------------------------- | -------------------------------------------- |
| Istio chart repository          | `https://istio-release.storage.googleapis.com/charts` | `https://blob.istio.io/istio-release/charts` |
| `istio.chart_version`           | `1.30.5`                                              | `1.30.10`                                    |
| Default image hub in the charts | `registry.istio.io/release`                           | `docker.io/istio`                            |

Check `repository` and `chart_version` overrides for `istio_base`, `istiod`, `istio_cni` and `ztunnel`.
Update any pins or image hub overrides that still use the old locations. Check each state separately
if the controller stage owns the base release.

Expect updates to the enabled Istio releases that use these defaults. Stop if the plan removes a release
or changes the mesh mode. A [mode migration](ARCHITECTURE.md#istio) is a separate operation.
