## Overview

> [!CAUTION]
>
> Kubeflow Notebooks 2.0 is not yet released!
> <br>
> This guide is __ONLY__ intended for contributors to the project.

For more information about Kubeflow Notebook 2.0, please see [`kubeflow/notebooks#85`](https://github.com/kubeflow/notebooks/issues/85).

## Requirements

- Kubernetes Cluster:
   - Kubernetes: `1.32+`
   - Examples: [`k3d (k3s)`](https://k3d.io/stable/), [`kind`](https://kind.sigs.k8s.io/)
   - ___WARNING:__  we strongly recommend using an __ephemeral local test cluster__ when following these steps for now._
- Shell dependencies:
   - `curl`, `tar`
   - `kubectl` ([install guide](https://kubernetes.io/docs/tasks/tools/install-kubectl/))
   - `kustomize >= 5.5` ([install guide](https://kubectl.docs.kubernetes.io/installation/kustomize/))
   - `jq` ([install guide](https://stedolan.github.io/jq/download/))
   - `yq` ([install guide](https://github.com/mikefarah/yq?tab=readme-ov-file#install))

## 1 - Cluster Dependencies & Kubeflow Auth

> [!NOTE]
> 
> While we wait for some common (but environment specific) manifests to be moved from `kubeflow/manifests` to `kubeflow/dashboard`, we are installing the cluster dependencies and Kubeflow dashboard from the `kubeflow/manifests` repo.

### 1.1 - Create kubeflow Namespace

The `kubeflow` namespace is used by many Kubeflow components as a system namespace.
For Istio and other apps to work correctly, the `kubeflow` namespace needs to have labels like `istio-injection: enabled` (to enable istio [automatic sidecar injection](https://istio.io/v1.26/docs/setup/additional-setup/sidecar-injection/#automatic-sidecar-injection) in the namespace).

Use the following commands to create the Kubeflow namespace:

```shell
MANIFESTS_REF="v1.10.2"
MANIFESTS_PATH="common/kubeflow-namespace/base"
kubectl apply -k "https://github.com/kubeflow/manifests/${MANIFESTS_PATH}?ref=${MANIFESTS_REF}"
```

### 1.2 - Deploy cert-manager

> [!TIP]
>
> If you already have [cert-manager](https://github.com/cert-manager/cert-manager) installed on the cluster, skip this step.

Use the following commands to deploy cert-manager:

```shell
CM_VERSION="1.18.2"
kubectl apply -f "https://github.com/cert-manager/cert-manager/releases/download/v${CM_VERSION}/cert-manager.yaml"

# wait for pods to be ready
kubectl wait pods \
  --namespace cert-manager \
  --for=condition=Ready \
  --selector 'app in (cert-manager,webhook)' \
  --timeout=180s

# wait for webhook to be ready
kubectl wait endpoints \
  --namespace cert-manager \
  --for=jsonpath='{.subsets[0].addresses[0].targetRef.kind}'=Pod \
  --selector 'app in (cert-manager,webhook)' \
  --timeout=180s
```

### 1.3 - Deploy Istio

> [!IMPORTANT]
>
> At this time, you can __NOT__ use the upstream method to Deploy Istio because we need a custom [`envoyExtAuthzHttp` extension in `ConfigMap/istio`](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/common/oauth2-proxy/components/istio-external-auth-patches/patches/cm.enable-oauth2-proxy.yaml#L21-L36) for intergation with `oauth2-proxy`.
> The following steps install [istio](https://github.com/istio/istio) from the `kubeflow/manfiests` repo.

Use the following commands to deploy Istio from `kubeflow/manifests`:

```shell
MANIFESTS_REF="v1.10.2"
kubectl apply -k "https://github.com/kubeflow/manifests/common/istio/istio-crds/base?ref=${MANIFESTS_REF}"
kubectl apply -k "https://github.com/kubeflow/manifests/common/istio/istio-namespace/base?ref=${MANIFESTS_REF}"
kubectl apply -k "https://github.com/kubeflow/manifests/common/istio/istio-install/overlays/oauth2-proxy?ref=${MANIFESTS_REF}"

# wait for pods in istio-system
kubectl wait pods \
  --namespace istio-system \
  --for=condition=Ready \
  --all \
  --timeout 300s
```

### 1.4 - Kubeflow Gateway

To expose services in the mesh to external traffic (e.g. from the internet), Istio provides the concept of a [Gateway](https://istio.io/v1.26/docs/reference/config/networking/gateway/), which sits at the edge of the mesh and can route external traffic to [Virtual Services](https://istio.io/v1.26/docs/reference/config/networking/virtual-service/). By default, Istio creates a Deployment called `istio-ingressgateway` which can be configured by [`Gateway`](https://istio.io/v1.26/docs/reference/config/networking/gateway/) CRDs that select the Pods of this deployment, which all have the label `istio=ingressgateway`.

Kubeflow needs a `Gateway` called `kubeflow-gateway` to exist in the `kubeflow` namespace.

Use the following commands to create the Kubeflow Gateway:

```shell
MANIFESTS_REF="v1.10.2"
kubectl apply -k "https://github.com/kubeflow/manifests/common/istio/kubeflow-istio-resources/base?ref=${MANIFESTS_REF}"
```

### 1.5 - Create Kubeflow RBAC

Most components of Kubeflow use [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) to manage what permissions users have. Specifically, when a user attempts an action (e.g. creating a workspace), the backend checks if the calling user (identified by email or groups) would have permission to take the action directly with the Kubernetes API (via kubernetes role bindings).

Kubeflow expects [three special ClusterRoles](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/common/kubeflow-roles/base/cluster-roles.yaml) to exist for each common level of access. These `kubeflow-admin`, `kubeflow-edit`, and `kubeflow-view` ClusterRoles use [rule aggregation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#aggregated-clusterroles) to accumulate permissons from each component.

Use the following commands to set up Kubeflow RBAC: 

```shell
MANIFESTS_REF="v1.10.2"
kubectl apply -k "https://github.com/kubeflow/manifests/common/kubeflow-roles/base?ref=${MANIFESTS_REF}"
```

### 1.6 - Setup Kubeflow Auth

The Kubeflow project provides a reference implementation for auth that uses [oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy) (authZ) and [dex](https://github.com/dexidp/dex) (authN) connected to Istio.

Use the following commands to deploy the reference Kubeflow auth stack:

```shell
# oauth2-proxy - install
MANIFESTS_REF="v1.10.2"
kubectl apply -k "https://github.com/kubeflow/manifests/common/oauth2-proxy/overlays/m2m-dex-only?ref=${MANIFESTS_REF}"

# oauth2-proxy - wait for pods
kubectl wait pods \
  --namespace oauth2-proxy \
  --for=condition=Ready \
  --selector 'app.kubernetes.io/name=oauth2-proxy' \
  --timeout=180s 

# dex - install
MANIFESTS_REF="v1.10.2"
kubectl apply -k "https://github.com/kubeflow/manifests/common/dex/overlays/oauth2-proxy?ref=${MANIFESTS_REF}"

# dex - wait for pods
kubectl wait pods \
  --namespace auth \
  --for=condition=Ready \
  --all \
  --timeout=180s
```

### 1.7 - Deploy Kubeflow Profile Controller

Kubeflow uses a component called the "Profile Controller" to manage user and team [Profiles](https://www.kubeflow.org/docs/components/central-dash/profiles/), which are effectively managed [Kubernetes Namespaces](https://kubernetes.io/docs/tutorials/cluster-management/namespaces-walkthrough/).

Use the following commands to deploy Kubeflow Profile Controller:

```shell
MANIFESTS_REF="v1.10.2"
kubectl apply -k "https://github.com/kubeflow/manifests/applications/profiles/upstream/overlays/kubeflow?ref=${MANIFESTS_REF}"

# wait for pods to be ready
kubectl wait pods \
  --namespace kubeflow \
  --for=condition=ready \
  --selector kustomize.component=profiles \
  --timeout=300s
```

## 2 - Kubeflow Dashboard

[Kubeflow Dashboard](https://www.kubeflow.org/docs/components/central-dash/overview/) is the web interface for Kubeflow.

### 2.1 - Deploy Kubeflow Dashboard

Use the following commands to deploy Kubeflow Dashboard:

```shell
MANIFESTS_REF="v1.10.2"
kubectl apply -k "https://github.com/kubeflow/manifests/applications/centraldashboard/overlays/oauth2-proxy?ref=${MANIFESTS_REF}"

# wait for pods to be ready
kubectl wait pods \
  --namespace kubeflow \
  --for=condition=ready \
  --selector app=centraldashboard \
  --timeout=300s
```

### 2.2 - Configure Kubeflow Dashboard

> [!IMPORTANT]
>
> This guide _only_ deploys Kubeflow Notebooks 2.0.
> Links in the dashboard to other Kubeflow Projects will 404 error, as they have not been installed.

Kubeflow Dashboard can be [configured and customized](https://www.kubeflow.org/docs/components/central-dash/customize/) to include only the applications and links you want to show your users. Because Kubeflow Notebooks 2.0 is not yet GA, the default dashboard configuation does not include menu links for it.

Use the following commands to modify `ConfigMap/centraldashboard-config`:

```shell
kubectl get configmap "centraldashboard-config" \
  --namespace kubeflow \
  --output json \
  | jq '.data.links |= (
    fromjson |
    .menuLinks += [{
      "icon": "book",
      "items": [
        {
          "text": "Workspaces",
          "link": "/workspaces/workspaces"
        },
        {
          "text": "Workspace Kinds",
          "link": "/workspaces/workspacekinds"
        }
      ],
      "text": "Notebooks v2",
      "type": "section"
    }] |
    tojson
  )' \
 | kubectl apply -f -
```

## 3 - Kubeflow Notebooks 2.0

Kubeflow Notebooks 2.0 is developed in the `kubeflow/notebooks` GitHub repository under the [`notebooks-v2`](https://github.com/kubeflow/notebooks/tree/notebooks-v2) branch.

### 3.1 - Prepare Manifests

Explain that there are 3 components...

Link to github location of refs/shas that are available. 

```shell
REPO_URL="https://github.com/kubeflow/notebooks"
REGISTRY_URL="ghcr.io/kubeflow/notebooks"
MANIFESTS_REF="notebooks-v2"
TMP_MANIFEST_YAML=$(mktemp)

read -r COMMIT_SHA _ < <(
  git ls-remote "${REPO_URL}.git" "refs/heads/${MANIFESTS_REF}" "refs/tags/${MANIFESTS_REF}"
)

YQ_FILTER='
  (
    . 
    | select(.kind == "Deployment") 
    | .spec.template.spec.containers[]
    | select(
        .image 
        | contains(env(IMAGE))
      ).image
  ) = env(REGISTRY) + "/" + env(IMAGE) + ":sha-" + env(TAG)
'


IMAGE_NAME="workspaces-controller"
kustomize build "${REPO_URL}/workspaces/controller/config/default?ref=${MANIFESTS_REF}" > "${TMP_MANIFEST_YAML}"

REGISTRY="${REGISTRY_URL}" IMAGE="${IMAGE_NAME}" TAG="${COMMIT_SHA}" yq eval "${YQ_FILTER}" "${TMP_MANIFEST_YAML}" \
| kubectl apply -f -
  
# wait for controller pods to be ready
kubectl wait pods \
  --namespace kubeflow-workspaces \
  --for=condition=ready \
  --selector app.kubernetes.io/name=workspaces-controller \
  --timeout=180s

# wait for controller webhook to be ready
kubectl wait endpoints \
  --namespace kubeflow-workspaces \
  --for=jsonpath='{.subsets[0].addresses[0].targetRef.kind}'=Pod \
  --selector app.kubernetes.io/name=workspaces-controller \
  --timeout=180s  

IMAGE_NAME="workspaces-backend"
kustomize build "${REPO_URL}/workspaces/backend/manifests/kustomize/overlays/istio?ref=${MANIFESTS_REF}" > "$TMP_MANIFEST_YAML"

REGISTRY="${REGISTRY_URL}" IMAGE="${IMAGE_NAME}" TAG="${COMMIT_SHA}" yq eval '
  (. | select(.kind == "Deployment") | .spec.template.spec.containers[]
    | select(.image | contains(env(IMAGE))).image)
    = env(REGISTRY) + "/" + env(IMAGE) + ":sha-" + env(TAG)
  ' "${TMP_MANIFEST_YAML}" \
| kubectl apply -f -
  
# wait for backend pods to be ready
kubectl wait pods \
  --namespace kubeflow-workspaces \
  --for=condition=ready \
  --selector app.kubernetes.io/name=workspaces-backend \
  --timeout=180s

IMAGE_NAME="workspaces-frontend"
kustomize build "${REPO_URL}/workspaces/frontend/manifests/kustomize/overlays/istio?ref=${MANIFESTS_REF}" > "$TMP_MANIFEST_YAML"

REGISTRY="${REGISTRY_URL}" IMAGE="${IMAGE_NAME}" TAG="${COMMIT_SHA}" yq eval '
  (. | select(.kind == "Deployment") | .spec.template.spec.containers[]
    | select(.image | contains(env(IMAGE))).image)
    = env(REGISTRY) + "/" + env(IMAGE) + ":sha-" + env(TAG)
  ' "${TMP_MANIFEST_YAML}" \
| kubectl apply -f -

# wait for frontend pods to be ready
kubectl wait pods \
  --namespace kubeflow-workspaces \
  --for=condition=ready \
  --selector app.kubernetes.io/name=workspaces-frontend \
  --timeout=180s
```

---
---
---

## 3 - Kubeflow Notebooks

> [!IMPORTANT]
>
> With Kubeflow Notebooks 2.0 still being actively developed and without a GA release, the process to install is admittedly a little kludgy.
> Commands included in this section should be run within a single Terminal session to ensure environment variables are shared.


### 3.1 - Identify commit hash to leverage

In the absence of an official release, one must first identify a commit hash that will determine what version of the code is deployed.  Kubeflow Notebooks 2.0 is comprised of 3 main components:
- `controller`
- `backend`
- `frontend`

Each of these components have container images (GitHub packages) published on every push to the `kubeflow/notebooks` `notebooks-v2` branch.  At this point - the best approach will be to deploy based on the latest commit hash of `notebooks-v2` - albeit older versions can certainly be used.

> [!NOTE]
> 
> Commits prior to Oct 2, 2025 will not work as the codebase prior to this date did not support remote deployment.

Use the following commands to set the most recent commit hash of the `notebooks-v2` branch in an environment variable named `NBV2_TARGET_COMMIT` in the terminal session.

```
NBV2_TARGET_COMMIT=$(
   curl -s --fail "https://api.github.com/repos/kubeflow/notebooks/branches/notebooks-v2" \
   | jq -r '.commit.sha' 2>/dev/null \
) \
&& [ -n "$NBV2_TARGET_COMMIT" ] | NBV2_TARGET_COMMIT=""

# print value
echo "${NBV2_TARGET_COMMIT}"
```

Additionally, this commit hash can be verified/cross-referenced from the [`Commits` page on `notebooks-v2` branch](https://github.com/kubeflow/notebooks/commits/notebooks-v2/)

### 3.2 - Deploy `controller`

Here is a command that:
- computes the `controller` GHCR.IO package reference from `NBV2_TARGET_COMMIT` and ensures it exists
- downloads the `controller` manifests into a temporary directory
- replace the appropriate `image:` field to reference `CONTROLLER_IMAGE_REF` environment variable
- uses `kustomize` to build the manifests
- applies the manifests to the cluster
- cleans up the temporary directory on exit

```shell
CONTROLLER_IMAGE_REF=$(
  TOKEN=$(
    curl -s "https://ghcr.io/token?scope=repository:kubeflow/notebooks/workspaces-controller:pull" \
    | jq -r .token
  ) && \
  curl -s -H "Authorization: Bearer $TOKEN" \
       "https://ghcr.io/v2/kubeflow/notebooks/workspaces-controller/tags/list" \
  | jq -r --arg TAG "sha-${NBV2_TARGET_COMMIT}" '
    .tags 
    | index($TAG) 
    | if .!=null then "ghcr.io/kubeflow/notebooks/workspaces-controller:\($TAG)" else "" end
  '
)

TMPDIR=$(mktemp -d) \
&& trap "rm -rf $TMPDIR" EXIT \
&& curl -L "https://github.com/kubeflow/notebooks/archive/${NBV2_TARGET_COMMIT}.tar.gz" \
  | tar -xz -C "$TMPDIR" \
&& KUSTOM_DIR="$TMPDIR/notebooks-${NBV2_TARGET_COMMIT}/workspaces/controller/config/default" \
&& ( \
  cd "$KUSTOM_DIR" \
  && kustomize edit set image \
    "workspaces-controller=${CONTROLLER_IMAGE_REF}" \
    "ghcr.io/kubeflow/notebooks/workspaces-controller:latest=${CONTROLLER_IMAGE_REF}" \
  && kustomize build . \
  | kubectl apply -f - \
)

# wait for pods to be ready
kubectl wait pods \
  --namespace kubeflow-workspaces \
  --for=condition=ready \
  --selector app.kubernetes.io/name=workspaces-controller \
  --timeout=180s

# wait for webhook to be ready
kubectl wait endpoints \
  --namespace kubeflow-workspaces \
  --for=jsonpath='{.subsets[0].addresses[0].targetRef.kind}'=Pod \
  --selector app.kubernetes.io/name=workspaces-controller \
  --timeout=180s
```

### 3.3 - Deploy `backend`

Here is a command that:
- computes the `backend` GHCR.IO package reference from `NBV2_TARGET_COMMIT` and ensures it exists
- downloads the `backend` manifests into a temporary directory
- replaces the appropriate `image:` field to reference `BACKEND_IMAGE_REF` environment variable
- uses `kustomize` to build the manifests
- applies the manifests to the cluster
- cleans up the temporary directory on exit

```shell
BACKEND_IMAGE_REF=$(
  TOKEN=$(
    curl -s "https://ghcr.io/token?scope=repository:kubeflow/notebooks/workspaces-backend:pull" \
    | jq -r .token
  ) && \
  curl -s -H "Authorization: Bearer $TOKEN" \
       "https://ghcr.io/v2/kubeflow/notebooks/workspaces-backend/tags/list" \
  | jq -r --arg TAG "sha-${NBV2_TARGET_COMMIT}" '
    .tags 
    | index($TAG) 
    | if .!=null then "ghcr.io/kubeflow/notebooks/workspaces-backend:\($TAG)" else "" end
  '
)

TMPDIR=$(mktemp -d) \
&& trap "rm -rf $TMPDIR" EXIT \
&& curl -L "https://github.com/kubeflow/notebooks/archive/${NBV2_TARGET_COMMIT}.tar.gz" \
  | tar -xz -C "$TMPDIR" \
&& KUSTOM_DIR="$TMPDIR/notebooks-${NBV2_TARGET_COMMIT}/workspaces/backend/manifests/kustomize/overlays/istio" \
&& ( \
  cd "$KUSTOM_DIR" \
  && kustomize edit set image "workspaces-backend=${BACKEND_IMAGE_REF}" \
  && kustomize build . \
  | kubectl apply -f - \
)

# wait for pods to be ready
kubectl wait pods \
  --namespace kubeflow-workspaces \
  --for=condition=ready \
  --selector app.kubernetes.io/name=workspaces-backend \
  --timeout=180s
```

### 3.3 - Deploy `frontend`

Here is a command that:
- computes the `frontend` GHCR.IO package reference from `NBV2_TARGET_COMMIT` and ensures it exists
- downloads the `frontend` manifests into a temporary directory
- replaces the appropriate `image:` field to reference `FRONTEND_IMAGE_REF` environment variable
- uses `kustomize` to build the manifests
- applies the manifests to the cluster
- cleans up the temporary directory on exit

```shell
FRONTEND_IMAGE_REF=$(
  TOKEN=$(
    curl -s "https://ghcr.io/token?scope=repository:kubeflow/notebooks/workspaces-frontend:pull" \
    | jq -r .token
  ) && \
  curl -s -H "Authorization: Bearer $TOKEN" \
       "https://ghcr.io/v2/kubeflow/notebooks/workspaces-frontend/tags/list" \
  | jq -r --arg TAG "sha-${NBV2_TARGET_COMMIT}" '
    .tags 
    | index($TAG) 
    | if .!=null then "ghcr.io/kubeflow/notebooks/workspaces-frontend:\($TAG)" else "" end
  '
)

TMPDIR=$(mktemp -d) \
&& trap "rm -rf $TMPDIR" EXIT \
&& curl -L "https://github.com/kubeflow/notebooks/archive/${NBV2_TARGET_COMMIT}.tar.gz" \
  | tar -xz -C "$TMPDIR" \
&& KUSTOM_DIR="$TMPDIR/notebooks-${NBV2_TARGET_COMMIT}/workspaces/frontend/manifests/kustomize/overlays/istio" \
&& ( \
  cd "$KUSTOM_DIR" \
  && kustomize edit set image "workspaces-frontend=${FRONTEND_IMAGE_REF}" \
  && kustomize build . \
  | kubectl apply -f - \
)

# wait for pods to be ready
kubectl wait pods \
  --namespace kubeflow-workspaces \
  --for=condition=ready \
  --selector app.kubernetes.io/name=workspaces-frontend \
  --timeout=180s
```

## 4 - Resources and Access

### 4.1 - Create `WorkspaceKind`

```shell
kubectl create -f "https://raw.githubusercontent.com/kubeflow/notebooks/${NBV2_TARGET_COMMIT}/workspaces/controller/config/samples/jupyterlab_v1beta1_workspacekind.yaml"
```

### 4.2 - Create initial `Profile`

In order to use Kubeflow Notebooks 2.0 within Central Dashboard, we need a Profile created where `Workspace` custom resources can be deployed.

Use the following commands to create a `nbv2-default-profile` `Profile` custom resource that, amongst other things, will also create a `nbv2-default-profile` namespace to house `Workspace` workloads.

```shell
cat <<EOF | kubectl apply -f -
apiVersion: kubeflow.org/v1beta1
kind: Profile
metadata:
  name: nbv2-default-profile
spec:
  owner:
    kind: User
    name: user@example.com
  plugins: []
  resourceQuotaSpec: {}
EOF

# wait for namespace to be active
kubectl wait namespaces/nbv2-default-profile \
  --for=jsonpath='{.status.phase}'=Active \
  --timeout=180s
```

### 4.3 - Create "common" `Workspace` dependent resources

```shell
kubectl create \
  --namespace nbv2-default-profile \
  --kustomize "https://github.com/kubeflow/notebooks/workspaces/controller/config/samples/common?ref=${NBV2_TARGET_COMMIT}"
```

### 4.4 - Create `Workspace`

```shell
kubectl create \
  --namespace nbv2-default-profile \
  -f  "https://raw.githubusercontent.com/kubeflow/notebooks/${NBV2_TARGET_COMMIT}/workspaces/controller/config/samples/jupyterlab_v1beta1_workspace.yaml"

# wait for workspace to be running
kubectl wait workspaces/jupyterlab-workspace \
  --namespace nbv2-default-profile \
  --for=jsonpath='{.status.state}=Running' \
  --timeout=180s 
```

### 4.5 - Add entry to `/etc/hosts`
> [!IMPORTANT]
>
> Will need to enter your password due to `sudo` command

```shell
grep -Eq '^127\.0\.0\.1[[:space:]]+kubeflow\.example\.com$' /etc/hosts || echo "127.0.0.1 kubeflow.example.com" \
| sudo tee -a /etc/hosts
```

### 4.6 - Create TLS secret for kubeflow-gateway for HTTPS traffic

Here is a command that:
- generates a self-signed 2048-bit RSA certificate and private key for kubeflow.example.com (valid 1 year) and saves them to a temporary directory.
- creates a k8s TLS Secret in the `istio-system` `namespace` that contains the generated key/cert pair
- cleans up the temporary directory on exit

```shell
kubectl apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-cluster-issuer
spec:
  selfSigned: {}
EOF

# wait for issuer ready
kubectl wait clusterissuers/selfsigned-cluster-issuer \
  --for=condition=Ready \
  --timeout=60s

kubectl apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: kubeflow-cert
  namespace: istio-system
spec:
  secretName: kubeflow-tls
  duration: 8760h # 365 days
  renewBefore: 720h # 30 days before expiry
  commonName: kubeflow.example.com
  dnsNames:
    - kubeflow.example.com
  issuerRef:
    name: selfsigned-cluster-issuer
    kind: ClusterIssuer
EOF

# wait for certificate ready
kubectl  wait certificate/kubeflow-cert \
  --namespace=istio-system \
  --for=condition=Ready \
  --timeout=60s
```

### 4.7 - Update `kubeflow-gateway` resource to enable HTTPS protocol

```shell
kubectl get gateway/kubeflow-gateway \
  --namespace kubeflow \
  --output json \
| jq '
  if any(.spec.servers[]; .port.number == 443) 
  then . 
  else 
    .spec.servers += [
      {
        "port":{
          "name":"https",
          "number":443,
          "protocol":"HTTPS"
        },
        "tls":{
          "mode":"SIMPLE",
          "credentialName":"kubeflow-tls"
        },
        "hosts":["*"]
      }
    ] end' \
| kubectl apply -f -
```

### 4.8 - Port-forward to `istio-ingressgateway`

> [!TIP]
>
> This process will run indefinitely in the foreground.  Best to run it in a separate terminal session.

```shell
kubectl -n istio-system port-forward svc/istio-ingressgateway 8443:443
```

### 4.9 - Access application in browser

> [!IMPORTANT]
>
> Due to the self-signed key/cert pair we created above, accessing the application through the browser will typically raise a warning about the connection being not trusted and/or not private.

Visit https://kubeflow.example.com:8443

> [!IMPORTANT]
>
> If doing repeated invocations of the process outlined in this WIKI - Dex keys will change which can potentially cause issues with stale cookies during login handshake.  
> If you see an error after attempting login - simply clear the cookies for this specific domain and log in again.

Log in credentials:
- Username: `user@example.com`
- Password: `12341234`


