# Overview



# Cluster Setup

⚠️ Kubeflow Notebooks 2.0 is still very actively under development and may undergo significant changes before reaching an initial GA state.  As such, it is **highly recommended** that any users wishing to deploy Kubeflow Notebooks 2.0 should do so leveraging a dedicated cluster that does not have important workloads running on it.

This document will outline leveraging `KinD` to deploy Kubeflow Notebooks 2.0 - but any k8s cluster should suffice.

## Creating a Cluster (Optional)

If you wish to create a new cluster to isolate your Kubeflow Notebooks 2.0 experimentation - the following command will create a new `kind` cluster named `kind`.

```
KIND_EXPERIMENTAL_PROVIDER=podman kind create cluster --name="kind" --config=<(cat <<EOF
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  image: kindest/node:v1.32.0@sha256:c48c62eac5da28cdadcf560d1d8616cfa6783b58f0d94cf63ad1bf49600cb027
  kubeadmConfigPatches:
  - |
    kind: ClusterConfiguration
    apiServer:
      extraArgs:
        "service-account-issuer": "https://kubernetes.default.svc"
        "service-account-signing-key-file": "/etc/kubernetes/pki/sa.key"
EOF
	)
```
- ℹ️ Please note this command is using `KIND_EXPERIMENTAL_PROVIDER=podman` but this argument can be omitted if `docker` is preferred
    - I have opted for `podman` as an easier means to deal with [rootless providers](https://kind.sigs.k8s.io/docs/user/rootless/)

## Verifying k8s Context

Once you identified a cluster that is suitable to run Kubeflow Notebooks 2.0 - simply ensure your current k8s context is referencing it.

```
kubectl config current-context
```

# Kubeflow Core Install

ℹ️ Please note commands below leveraging `kubeflow/manifests` remote URLs for `kubectl apply -k` are passing a `?ref=...` query parameter that corresponds to the `v.1.10.2` release of Kubeflow.

## Install `kubeflow` `namespace`

As we are leveraging some infrastructure/components from `kubeflow/manifests` - we need to create the [`kubeflow` namespace](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#kubeflow-namespace) as some overlays expect it to exist.

```
kubectl apply -k https://github.com/kubeflow/manifests/common/kubeflow-namespace/base?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

## Install `cert-manager`

`cert-manager` should be installed via the [default static install method](https://cert-manager.io/docs/installation/#default-static-install)

```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.18.2/cert-manager.yaml
```

Following commands can be used to verify `cert-manager` was successfully installed and workloads ready.

```
kubectl -n cert-manager --timeout=180s wait --for=condition=Ready pod -l 'app in (cert-manager,webhook)' 
```
```
kubectl -n cert-manager --timeout=180s wait --for=jsonpath='{.subsets[0].addresses[0].targetRef.kind}'=Pod endpoints -l 'app in (cert-manager,webhook)'
```

## Install `istio`

`istio` should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#istio).

```
kubectl apply -k https://github.com/kubeflow/manifests/common/istio/istio-crds/base?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```
```
kubectl apply -k https://github.com/kubeflow/manifests/common/istio/istio-namespace/base?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```
```
kubectl apply -k https://github.com/kubeflow/manifests/common/istio/istio-install/overlays/oauth2-proxy?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

Following command can be used to verify `istio` was successfully installed and workloads ready.

```
kubectl wait --for=condition=Ready pods --all -n istio-system --timeout 300s
```

## Install `oauth2-proxy`

`oauth2-proxy` should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#oauth2-proxy).

```
kubectl apply -k https://github.com/kubeflow/manifests/common/oauth2-proxy/overlays/m2m-dex-only?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

Following command can be used to verify `oauth2-proxy` was successfully installed and workloads ready.

```
kubectl wait --for=condition=Ready pod -l 'app.kubernetes.io/name=oauth2-proxy' --timeout=180s -n oauth2-proxy
```

## Install `dex`

`dex` should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#dex).

```
kubectl apply -k https://github.com/kubeflow/manifests/common/dex/overlays/oauth2-proxy?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

Following command can be used to verify `dex` was successfully installed and workloads ready.

```
kubectl wait --for=condition=Ready pods --all --timeout=180s -n auth
```

## Setup various Kubeflow networking configurations

Kubeflow k8s `networkpolicies` should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#network-policies).

```
kubectl apply -k https://github.com/kubeflow/manifests/common/networkpolicies/base?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

Kubeflow k8s `roles` should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#kubeflow-roles).

```
kubectl apply -k https://github.com/kubeflow/manifests/common/kubeflow-roles/base?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

Kubeflow `istio` resources should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#kubeflow-istio-resources).

```
kubectl apply -k https://github.com/kubeflow/manifests/common/istio/kubeflow-istio-resources/base?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

## Install `centraldashboard`

`centraldashboard` should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#central-dashboard).

```
kubectl apply -k https://github.com/kubeflow/manifests/applications/centraldashboard/overlays/oauth2-proxy?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

Following command can be used to verify `centraldashboard` was successfully installed and workloads ready.

```
kubectl wait --for=condition=ready pod -l app=centraldashboard -n kubeflow --timeout=300s
```

⚠️ This setup guide is only intended to facilitate interacting with Kubeflow Notebooks 2.0.  Links and menu items to other applications listed within Central Dashboard **will** `404` as we are not installing those applications.

### Customize `centraldashboard` menu

As Kubeflow Notebooks 2.0 is not released yet - the Central Dashboard application does not contain menu links for it.  The following command will modify the `centraldashboard-config` `ConfigMap` to add these menu items to the navigation menu.
- ⚠️ [`jq` command line utility](https://jqlang.org/download/) must be installed to run this command

```
kubectl get configmap centraldashboard-config -n kubeflow -o json | \
    jq '.data.links |= (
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
    )' | \
    kubectl apply -f -
```

Once the config map changes are applied - you will need to restart the deployment to ensure the changes are rendered.

```
kubectl rollout restart -n kubeflow deployment.app/centraldashboard
```

And finally, the following command can be used to verify `centraldashboard` was successfully updated and workloads ready.

```
kubectl wait --for=condition=ready pod -l app=centraldashboard -n kubeflow --timeout=300s
```

## Install `profile-controller`

`profile-controller` should be installed leveraging the [`kubeflow/manifests` overlays](https://github.com/kubeflow/manifests/blob/d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39/README.md#profiles--kfam).

```
kubectl apply -k https://github.com/kubeflow/manifests/applications/profiles/upstream/overlays/kubeflow?ref=d8d643f1a736b28c525bd9b8ee5c9b2f4a661b39
```

Following command can be used to verify `profile-controller` was successfully installed and workloads ready.

```
kubectl wait --for=condition=ready pod -l kustomize.component=profiles -n kubeflow --timeout=300s
```

### Create initial `Profile`

In order to use Kubeflow Notebooks 2.0 within Central Dashboard, we need a Profile created where `Workspace` custom resources can be deployed.  The following command will create a `nbv2-default-profile` `Profile` custom resource that, amongst other things, will also create a `nbv2-default-profile` namespace to house `Workspace` workloads.

```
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
```

Following command can be used to verify `Profile` custom resource was successfully processed.

```
kubectl wait --for=jsonpath='{.status.phase}'=Active namespace nbv2-default-profile --timeout=180s
```

# Kubeflow Notebooks Install

With Kubeflow Notebooks 2.0 still being actively developed and without a GA release, the process to install is admittedly a little kludgy.
- ⚠️ Following commands should be run within a single Terminal session to ensure proper environment variables are defined.

## Identify commit hash to leverage

In the absence of an official release, one must first identify a commit hash that will determine what version of the code is deployed.  Kubeflow Notebooks 2.0 is comprised of 3 main components:
- `controller`
- `backend`
- `frontend`

Each of these components have container images (GitHub packages) published on every push to the `kubeflow/notebooks` `notebooks-v2` branch.  At this point - the best approach will be to deploy based on the latest commit hash of `notebooks-v2` - albeit older versions can certainly be used.
    - ⚠️ Commits prior to **TODO: INSERT DATE** will not work as the codebase prior to this date did not support remote deployment.

Here is a simple command that will set an environment variable named `NBV2_LATEST_COMMIT` in the terminal session to be subsequently referenced.

```
NBV2_LATEST_COMMIT=$(curl -s --fail "https://api.github.com/repos/kubeflow/notebooks/branches/notebooks-v2" | jq -r '.commit.sha' 2>/dev/null) && [ -n "$NBV2_LATEST_COMMIT" ] || NBV2_LATEST_COMMIT=""
```

This value can be inspected via 
```
echo "${NBV2_LATEST_COMMIT}"
```

Additionally, it can be verified/cross-referenced from the [`Commits` page on `notebooks-v2` branch](https://github.com/kubeflow/notebooks/commits/notebooks-v2/)

## Identify container images to reference

Now that we have identified a prospective commit hash - the next step is confirming there is in fact a package published for that commit hash for each of the Kubeflow Notebooks 2.0 components.

### `controller` container image

Here is a command that will set an environment variable named `CONTROLLER_IMAGE_REF` in the terminal session to be subsequently referenced when deploying the `controller`.
```
CONTROLLER_IMAGE_REF=$($(
  TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:kubeflow/notebooks/workspaces-controller:pull" | jq -r .token) &&
  curl -s -H "Authorization: Bearer $TOKEN" \
       "https://ghcr.io/v2/kubeflow/notebooks/workspaces-controller/tags/list" \
  | jq -r --arg TAG "sha-${NBV2_LATEST_COMMIT}" '.tags | index($TAG) | if .!=null then "ghcr.io/kubeflow/notebooks/workspaces-controller:\($TAG)" else "" end'
)
```

The `CONTROLLER_IMAGE_REF` value should be inspected to confirm its not empty
```
echo "${CONTROLLER_IMAGE_REF}"
```

### `backend` container image

Here is a command that will set an environment variable named `BACKEND_IMAGE_REF` in the terminal session to be subsequently referenced when deploying the `backend`.
```
BACKEND_IMAGE_REF=$($(
  TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:kubeflow/notebooks/workspaces-backend:pull" | jq -r .token) &&
  curl -s -H "Authorization: Bearer $TOKEN" \
       "https://ghcr.io/v2/kubeflow/notebooks/workspaces-backend/tags/list" \
  | jq -r --arg TAG "sha-${NBV2_LATEST_COMMIT}" '.tags | index($TAG) | if .!=null then "ghcr.io/kubeflow/notebooks/workspaces-backend:\($TAG)" else "" end'
)
```

The `BACKEND_IMAGE_REF` value should be inspected to confirm its not empty
```
echo "${BACKEND_IMAGE_REF}"
```

### `frontend` container image

Here is a command that will set an environment variable named `FRONTEND_IMAGE_REF` in the terminal session to be subsequently referenced when deploying the `frontend`.
```
FRONTEND_IMAGE_REF=$($(
  TOKEN=$(curl -s "https://ghcr.io/token?scope=repository:kubeflow/notebooks/workspaces-frontend:pull" | jq -r .token) &&
  curl -s -H "Authorization: Bearer $TOKEN" \
       "https://ghcr.io/v2/kubeflow/notebooks/workspaces-frontend/tags/list" \
  | jq -r --arg TAG "sha-${NBV2_LATEST_COMMIT}" '.tags | index($TAG) | if .!=null then "ghcr.io/kubeflow/notebooks/workspaces-frontend:\($TAG)" else "" end'
)
```

The `FRONTEND_IMAGE_REF` value should be inspected to confirm its not empty
```
echo "${FRONTEND_IMAGE_REF}"
```

## Deploy workloads

Now that we have verified references to container images hosted as Github packages - the final step is actually deploying the workloads.

### Install `controller`

Here is a command that:
- downloads the `controller` manifests into a temporary directory
- replace the appropriate `image:` field to reference `CONTROLLER_IMAGE_REF` environment variable
- uses `kustomize` to build the manifests
- applies the manifests to the cluster
- cleans up the temporary directory on exit

```
TMPDIR=$(mktemp -d) && trap "rm -rf $TMPDIR" EXIT && \
curl -L "https://github.com/kubeflow/notebooks/archive/${NBV2_LATEST_COMMIT}.tar.gz" \
  | tar -xz -C "$TMPDIR" && \
KUSTOM_DIR="$TMPDIR/kubeflow-notebooks-${NBV2_LATEST_COMMIT}/workspaces/controller/config/default" && \
(cd "$KUSTOM_DIR" && kustomize edit set image "ghcr.io/kubeflow/notebooks/workspaces-controller:latest=${CONTROLLER_IMAGE_REF}" && kustomize build . | kubectl apply -f -)
```

Then, the following commands can be used to verify `controller` was successfully installed and workloads ready.

```
kubectl -n kubeflow-workspaces --timeout=180s wait --for=condition=ready pod -l app.kubernetes.io/name=workspaces-controller 
```

```
kubectl -n kubeflow-workspaces --timeout=180s wait --for=jsonpath='{.subsets[0].addresses[0].targetRef.kind}'=Pod endpoints -l app.kubernetes.io/name=workspaces-controller
```

### Install `backend`

Here is a command that:
- downloads the `backend` manifests into a temporary directory
- replaces the appropriate `image:` field to reference `BACKEND_IMAGE_REF` environment variable
- uses `kustomize` to build the manifests
- applies the manifests to the cluster
- cleans up the temporary directory on exit

```
TMPDIR=$(mktemp -d) && trap "rm -rf $TMPDIR" EXIT && \
curl -L "https://github.com/kubeflow/notebooks/archive/${NBV2_LATEST_COMMIT}.tar.gz" \
  | tar -xz -C "$TMPDIR" && \
KUSTOM_DIR="$TMPDIR/kubeflow-notebooks-${NBV2_LATEST_COMMIT}/workspaces/backend/manifests/kustomize/overlays/istio" && \
(cd "$KUSTOM_DIR" && kustomize edit set image "workspaces-backend=${BACKEND_IMAGE_REF}" && kustomize build . | kubectl apply -f -)
```

Then, the following command can be used to verify `backend` was successfully installed and workloads ready.

```
kubectl -n kubeflow-workspaces --timeout=180s wait --for=condition=ready pod -l app.kubernetes.io/name=workspaces-backend 
```


### Install `frontend`

Here is a command that:
- downloads the `frontend` manifests into a temporary directory
- replaces the appropriate `image:` field to reference `FRONTEND_IMAGE_REF` environment variable
- uses `kustomize` to build the manifests
- applies the manifests to the cluster
- cleans up the temporary directory on exit

```
TMPDIR=$(mktemp -d) && trap "rm -rf $TMPDIR" EXIT && \
curl -L "https://github.com/kubeflow/notebooks/archive/${NBV2_LATEST_COMMIT}.tar.gz" \
  | tar -xz -C "$TMPDIR" && \
KUSTOM_DIR="$TMPDIR/kubeflow-notebooks-${NBV2_LATEST_COMMIT}/workspaces/frontend/manifests/kustomize/overlays/istio" && \
(cd "$KUSTOM_DIR" && kustomize edit set image "workspaces-frontend=${FRONTEND_IMAGE_REF}" && kustomize build . | kubectl apply -f -)
```

Then, the following command can be used to verify `frontend` was successfully installed and workloads ready.

```
kubectl -n kubeflow-workspaces --timeout=180s wait --for=condition=ready pod -l app.kubernetes.io/name=workspaces-frontend 
```

## Deploy custom resources

### Create `WorkspaceKind`

kubectl create -f "https://raw.githubusercontent.com/kubeflow/notebooks/${NBV2_LATEST_COMMIT}/workspaces/controller/config/samples/jupyterlab_v1beta1_workspacekind.yaml"

### Create "common" `Workspace` dependent resources

```
kubectl create -n nbv2-default-profile -k "https://github.com/kubeflow/notebooks/workspaces/controller/config/samples/common?ref=${NBV2_LATEST_COMMIT}"
```

### Create `Workspace`

```
kubectl create -n nbv2-default-profile -f "https://raw.githubusercontent.com/kubeflow/notebooks/${NBV2_LATEST_COMMIT}/workspaces/controller/config/samples/jupyterlab_v1beta1_workspace.yaml"
```

The following command can then be used to verify the `Workspace` was spun up correctly:
```
kubectl -n nbv2-default-profile --timeout=180s wait --for=jsonpath='{.status.state}=Running' \
  workspace/jupyterlab-workspace \
```

# Access Kubeflow Notebooks 2.0

## Add entry to `/etc/hosts`

```
grep -Eq '^127\.0\.0\.1[[:space:]]+kubeflow\.example\.com$' /etc/hosts || echo "127.0.0.1 kubeflow.example.com" | sudo tee -a /etc/hosts
```
- ℹ️ Will need to enter your password due to `sudo` command

## Port-forward to `istio-ingressgateway`

```
kubectl -n istio-system port-forward svc/istio-ingressgateway 8080:80
```
- ℹ️ This process will run indefinitely in the foreground.  Best to run it in a separate terminal session.

### ⚠️ HTTPS Problems ⚠️ 

Would preferably want to `port-forward` to `:443` of `svc/istio-ingressgateway` so we could interact with the application in a browser over `HTTPS` - but was having issues getting this to work that is _allegedly_ due to complexities with `kind`.

```
$ kubectl -n istio-system port-forward svc/istio-ingressgateway 8443:443
Forwarding from 127.0.0.1:8443 -> 8443
Forwarding from [::1]:8443 -> 8443
Handling connection for 8443
Handling connection for 8443
E0924 16:54:03.733223   10757 portforward.go:413] "Unhandled Error" err="an error occurred forwarding 8443 -> 8443: error forwarding port 8443 to pod 5ebfafd3abb77b7238741727cdfc6d056bd3ee262edabc5c2fa5671c0c761dc8, uid : failed to execute portforward in network namespace \"/var/run/netns/cni-b49612c4-1d38-1e30-3b4c-58b07c108853\": failed to connect to localhost:8443 inside namespace \"5ebfafd3abb77b7238741727cdfc6d056bd3ee262edabc5c2fa5671c0c761dc8\", IPv4: dial tcp4 127.0.0.1:8443: connect: connection refused IPv6 dial tcp6 [::1]:8443: connect: connection refused "
E0924 16:54:03.734452   10757 portforward.go:413] "Unhandled Error" err="an error occurred forwarding 8443 -> 8443: error forwarding port 8443 to pod 5ebfafd3abb77b7238741727cdfc6d056bd3ee262edabc5c2fa5671c0c761dc8, uid : failed to execute portforward in network namespace \"/var/run/netns/cni-b49612c4-1d38-1e30-3b4c-58b07c108853\": failed to connect to localhost:8443 inside namespace \"5ebfafd3abb77b7238741727cdfc6d056bd3ee262edabc5c2fa5671c0c761dc8\", IPv4: dial tcp4 127.0.0.1:8443: connect: connection refused IPv6 dial tcp6 [::1]:8443: connect: connection refused "
error: lost connection to pod
```
- Apparently, issue is that port-forward works by creating a connection inside the pod’s network namespace, and in Kind the pods run inside a Docker network, so HTTPS ports (like 8443) sometimes refuse connections even if the container is listening.

## Access application in browser

Visit http://kubeflow.example.com:8080

Log in credentials:
- Username: `user@example.com`
- Password: `12341234`

⚠️ If doing repeated invocations of the process outlined in this WIKI - Dex keys will change which can potentially cause issues with stale cookies during login handshake.  If you see an error after attempting login - simply clear the cookies for this specific domain and log in again.

