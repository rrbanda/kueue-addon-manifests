# Kueue Addon - Kustomize Manifests

Production-grade Kustomize deployment for the [OCM Kueue Addon](https://github.com/open-cluster-management-io/addon-contrib/tree/main/kueue-addon), providing a non-Helm path to deploy the Multicluster Kueue Manager.

## Prerequisites

- An OCM hub cluster with `ClusterManager` installed
- Kueue v0.16.0+ installed on spoke clusters (unless using the operator overlay)
- `kubectl` and `kustomize` (v3.8+) available locally

## Repository Structure

```
.
├── base/                        # Core manifests (default values)
│   ├── kustomization.yaml
│   ├── namespace.yaml           # open-cluster-management-addon namespace
│   ├── deployment.yaml          # Controller Deployment + ServiceAccount
│   ├── cluster-role.yaml        # ClusterRole + ClusterRoleBinding
│   ├── cluster-management-addon.yaml  # OCM addon registration
│   ├── addon-template.yaml      # Spoke-side resources (ResourceFlavor, ClusterQueue, LocalQueue)
│   └── placement.yaml           # ManagedClusterSetBinding + Placement
└── overlays/
    ├── legacy/                  # Default mode - no modifications to base
    ├── clusterprofile/          # ClusterProfile API mode (Kueue v0.16.0+)
    ├── cluster-proxy/           # Route traffic through cluster proxy
    └── operator/                # Install Kueue via OLM operator (OpenShift)
```

## Quick Start

### Legacy Mode (Default)

Uses ManagedServiceAccount and secret-based authentication for MultiKueue.

```bash
# Preview what will be applied
kustomize build overlays/legacy

# Apply to your hub cluster
kustomize build overlays/legacy | kubectl apply -f -
```

### ClusterProfile Mode

Uses the ClusterProfile API (requires Kueue v0.16.0+ with `MultiKueueClusterProfile` feature gate enabled).

```bash
kustomize build overlays/clusterprofile | kubectl apply -f -
```

### Cluster Proxy Mode

Routes managed cluster traffic through a cluster proxy service. Before applying, edit the proxy URL:

```bash
# Edit the proxy URL in the patch file
vi overlays/cluster-proxy/cluster-proxy-patch.yaml
# Set CLUSTER_PROXY_URL to your proxy endpoint

kustomize build overlays/cluster-proxy | kubectl apply -f -
```

### Operator Mode (OpenShift)

Installs Kueue via the OLM operator on spoke clusters. Before applying, you must fill in all `CHANGEME` values in the AddOnTemplate:

```bash
# Edit operator configuration
vi overlays/operator/addon-template-operator.yaml
# Replace all CHANGEME values with your environment-specific settings

kustomize build overlays/operator | kubectl apply -f -
```

## Customization

Kustomize makes it straightforward to override defaults without forking the base manifests.

### Change the Controller Image

Create a `kustomization.yaml` in a new overlay:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base  # or another overlay as your starting point

images:
  - name: quay.io/open-cluster-management/kueue-addon
    newTag: v0.2.0
```

### Change the Target Namespace

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

namespace: my-addon-namespace
```

### Customize Kueue Resource Quotas

Create a patch file to override the ClusterQueue resource groups in the AddOnTemplate:

```yaml
# custom-quotas-patch.yaml
apiVersion: addon.open-cluster-management.io/v1alpha1
kind: AddOnTemplate
metadata:
  name: kueue-addon-0.1.4
spec:
  addonName: multicluster-kueue-manager
  agentSpec:
    workload:
      manifests:
        - apiVersion: kueue.x-k8s.io/v1beta2
          kind: ClusterQueue
          metadata:
            name: cluster-queue
          spec:
            namespaceSelector: {}
            resourceGroups:
              - coveredResources: ["cpu", "memory"]
                flavors:
                  - name: "default-flavor"
                    resources:
                      - name: "cpu"
                        nominalQuota: 16
                      - name: "memory"
                        nominalQuota: 64Gi
```

### Skip ManagedClusterSetBinding

If the binding already exists, remove it with a patch:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - ../../base

patches:
  - target:
      kind: ManagedClusterSetBinding
      name: global
    patch: |
      $patch: delete
      apiVersion: cluster.open-cluster-management.io/v1beta2
      kind: ManagedClusterSetBinding
      metadata:
        name: global
```

### Combine Overlays

You can layer overlays by referencing one overlay from another:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

# ClusterProfile mode + cluster proxy
resources:
  - ../clusterprofile

patches:
  - path: cluster-proxy-patch.yaml
    target:
      kind: Deployment
      name: kueue-addon-controller
```

## Uninstall

```bash
kustomize build overlays/<your-overlay> | kubectl delete -f -
```

## Source

These manifests are derived from the Helm chart at
[open-cluster-management-io/addon-contrib/kueue-addon/charts/kueue-addon](https://github.com/open-cluster-management-io/addon-contrib/tree/main/kueue-addon/charts/kueue-addon)
(chart version 0.1.4, appVersion 0.16.0).
