# `terraform-kubernetes-foundation` Architecture

One call manages selected Helm releases on an existing Kubernetes cluster. Each component has a named module
address in Terraform. Helm identifies the release by name and namespace. A separate configuration call
manages Kubernetes objects by caller-supplied map keys. Each object's name defaults to its key.

## Coverage

This section describes what Terraform owns, and the generated [root](SCHEMA.md) and
[configuration](../modules/configuration/docs/SCHEMA.md) reports list the provider fields that Formr can trace.

### Managed resources

| Resource                               | Where                            | Purpose                                                                |
| -------------------------------------- | -------------------------------- | ---------------------------------------------------------------------- |
| `helm_release`                         | Root via the Helm release module | Install Cilium, cert-manager, Smallstep, Istio and Argo CD components. |
| `kubernetes_namespace_v1`              | Configuration                    | Create explicitly requested namespaces.                                |
| `kubernetes_config_map_v1`             | Configuration                    | Publish trusted CA certificates for istio-csr.                         |
| `kubernetes_manifest.step_issuer`      | Configuration                    | Connect a StepIssuer or StepClusterIssuer to a Smallstep CA.           |
| `kubernetes_manifest.argo_application` | Configuration                    | Bootstrap Argo CD with selected Applications.                          |

### Left out

- Arbitrary releases belong in the standalone Helm release module. Foundation coordinates a fixed set of components.
- Argo CD owns downstream workloads. Having it reconcile the same foundation releases or bootstrap Applications would give them two owners.
- Cloud providers, IAM and workload identity associations belong in separate modules so other clusters need no cloud credentials.
  Integrations for Amazon EKS, Google Kubernetes Engine and Azure Kubernetes Service can pass these settings through Helm.
- The module does not generate CA keys. It reads public certificates and refers to existing Secrets for signing keys and
  provisioner passwords. Operators handle CA initialization, backups, rotation, recovery and availability.
- The configuration module omits generated names for namespaces and ConfigMaps because other components need predictable references.
- Arbitrary Kubernetes manifests belong to the application owner. The configuration module accepts only issuer and bootstrap Application definitions.
- Issuers use the standard `Ready=True` condition, so the module offers a readiness switch instead of arbitrary field checks.
- Applications can wait for caller-selected fields because their health checks vary. There is no separate condition selector.
- Neither resource has a workload rollout to track. The module uses the current `wait` block and omits the deprecated `wait_for` argument.

## Installation order

Kubernetes needs each custom resource definition (CRD) at plan time. A Terraform dependency cannot make
a new CRD available while planning its first instances. Keep controllers and CRDs, issuer configuration,
and mesh runtime in separate states as shown in the [staged example](../examples/staged/README.md).

Independent releases may install in parallel. Cilium precedes cert-manager, step-certificates, Istio base
and Argo CD. Cert-manager precedes step-issuer. The managed istio-csr release waits for cert-manager,
step-issuer, step-certificates and Istio base. Istiod follows istio-csr. Argo CD depends only on Cilium. If its endpoint requires an ingress
controller or mesh installed elsewhere, express that dependency in the calling configuration.

## Configuration ownership

Give each object one owner. Omit namespaces managed by Helm or another Terraform resource.
The configuration module creates its namespaces before its other objects. The `spec_yaml` input preserves
the full Argo Application spec. Forcing field-manager conflicts and adding Argo deletion finalizers are opt-in.

## Istio

Choose sidecar or ambient explicitly. Both use base CRDs and istiod. In sidecar mode the optional CNI
release precedes istiod. Ambient mode requires CNI after istiod and before ztunnel. Separate CNI addresses
allow both orders without a dependency cycle.

Changing mode on an existing cluster requires a migration. Plan workload enrollment changes and rehearse
the migration first. When retaining CNI, move its module state between `module.istio_cni_sidecar[0]` and
`module.istio_cni_ambient[0]` under the caller's foundation address before applying.

Cilium coexistence sets `socketLB.hostNamespaceOnly=true` and `cni.exclusive=false`. It does not select
IPAM, API server reachability, kube-proxy replacement, or routing for the caller. Follow the
[Cilium Istio guidance](https://docs.cilium.io/en/stable/network/servicemesh/istio/) for L7 ownership.
Decide which component handles L7 traffic before enabling interception.

Istio without a CSR endpoint uses its own default CA. With managed or external istio-csr, istiod uses
`global.caAddress`, `global.pilotCertProvider=custom`, and disables its internal CA. Ztunnel uses the same
CSR endpoint. In ambient mode the managed CSR server trusts ztunnel's namespace and service account.
Keep these identities aligned when overriding chart values or managing the CSR server externally.

## PKI

Smallstep's issuer controller, cert-manager, and istio-csr are separate components. Issuers and public
root bundles must exist before installing istio-csr. For istio-csr, put namespaced issuers in the istiod namespace.
Cluster issuers use an explicitly namespaced provisioner-password reference. The root bundle ConfigMap
lives in the istio-csr namespace. Mounting this explicit root avoids deriving trust from a returned leaf
certificate. The issuer endpoint must be reachable from the issuer controller.

When step-issuer is enabled, cert-manager's approver is configured for the StepIssuer and
StepClusterIssuer signer names in addition to its built-in issuers. If controllers are split across
invocations, set `step_issuer_auto_approval=true` on the cert-manager invocation. This permits automatic
approval for those signers. Override the chart values if you use a dedicated approver policy.

The cert-manager controller account name and namespace are derived from the component settings for
step-issuer approval RBAC. `pki.cert_manager_service_account` and `pki.cert_manager_namespace` override
that derivation when the controller is external or its identity is supplied through raw chart values.
Without an explicit account name, derivation follows the pinned cert-manager chart's fullname helper
(or `default` when account creation is disabled). Custom charts, `nameOverride`, and `fullnameOverride`
need an explicit PKI account override if they change that convention.

Smallstep can run in the cluster or externally. The in-cluster defaults disable chart bootstrap and
use existing Secrets and ConfigMaps. The example mounts existing intermediate signing material and
keeps the offline root private key out of the cluster.

## Service-account mappings

The role names below are module input keys. Chart field names can differ. A populated field
without a mapping fails validation. Unlisted roles need explicit `service_account_paths` mappings.

| Component           | Role                | Supported fields                                        |
| ------------------- | ------------------- | ------------------------------------------------------- |
| `cilium`            | `agent`             | `name`, `create`, `annotations`, `pod_labels`           |
| `cilium`            | `operator`          | `name`, `create`, `annotations`, `pod_labels`           |
| `cilium`            | `relay`             | `name`, `create`, `annotations`, `pod_labels`           |
| `cilium`            | `ui`                | `name`, `create`, `annotations`, `pod_labels`           |
| `cert_manager`      | `controller`        | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `cert_manager`      | `webhook`           | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `cert_manager`      | `cainjector`        | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `cert_manager`      | `startupapicheck`   | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `step_certificates` | `default`           | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `step_issuer`       | `default`           | `name`, `create`, `annotations`                         |
| `istio_base`        | None                | The chart has no mapped workload identity interface.    |
| `istiod`            | `default`           | `annotations`, `pod_labels`                             |
| `istio_cni`         | `default`           | `pod_labels`                                            |
| `ztunnel`           | `default`           | `name`, `annotations`, `labels`, `pod_labels`           |
| `istio_csr`         | `default`           | `pod_labels`                                            |
| `argocd`            | `controller`        | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `argocd`            | `server`            | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `argocd`            | `repo_server`       | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `argocd`            | `application_set`   | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `argocd`            | `notifications`     | `name`, `create`, `annotations`, `labels`, `pod_labels` |
| `argocd`            | `dex`               | `name`, `create`, `annotations`, `pod_labels`           |
| `argocd`            | `redis`             | `name`, `create`, `annotations`, `pod_labels`           |
| `argocd`            | `redis_secret_init` | `name`, `create`, `annotations`, `pod_labels`           |
| `argocd`            | `commit_server`     | `name`, `create`, `annotations`, `labels`, `pod_labels` |

A mapping is a list of literal keys, such as `["controller", "serviceAccount", "annotations"]`.
Overrides merge by component, role, and field. Other mappings remain intact. Changing the chart/version
can invalidate these paths, so CI renders fixtures containing unique markers and checks every marker
survives in the chart output. Providing a role does not enable an otherwise disabled chart component
such as Cilium Hubble UI or Argo commit-server. Enable it through chart values as well.

The pinned step-issuer chart only binds its named account when `serviceAccount.create=true`. Its
convenience input rejects a custom name with `create=false`. Other charts that support existing accounts
can use that combination, but Helm will not apply annotations to accounts it does not create.

Istio exposes fewer account controls than other charts. Istiod maps account annotations. CNI and
istio-csr expose only workload labels through this helper. Ztunnel's name maps to `resourceName`, which
also renames its other chart resources. Its labels and annotations apply across the chart.

The generic interfaces carry account names, annotations and workload labels. Some cloud identity
mechanisms need more than annotations. Keep cloud trust and its IAM dependencies in the provider-specific module.

## References

- [Istio sidecar Helm installation](https://istio.io/latest/docs/setup/install/helm/)
- [Istio ambient Helm installation](https://istio.io/latest/docs/ambient/install/helm/)
- [istio-csr installation](https://cert-manager.io/docs/usage/istio-csr/installation/)
- [Smallstep Helm charts](https://github.com/smallstep/helm-charts)
- [Kubernetes custom resources and Terraform planning](https://developer.hashicorp.com/terraform/tutorials/kubernetes/kubernetes-provider)
