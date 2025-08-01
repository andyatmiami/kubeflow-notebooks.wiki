⚠️ As of Monday, June 25th, 2025 - the following PRs are not yet merged to `notebooks-v2` branch in `kubeflow/notebooks`
- https://github.com/kubeflow/notebooks/pull/220
- https://github.com/kubeflow/notebooks/pull/394
- https://github.com/kubeflow/notebooks/pull/455
- https://github.com/kubeflow/notebooks/pull/487

To reduce complexity of folks trying to follow this guide - I have created a branch for testing purposes here:
- https://github.com/andyatmiami/kubeflow-notebooks/tree/experimental/remote-deployment
    - This branch cherry picks commits from the following PRS:
        - https://github.com/kubeflow/notebooks/pull/455
        - https://github.com/kubeflow/notebooks/pull/487
    - minor edits overlayed on top to help achieve end-to-end functionality

This guide assumes the developer is working without the benefit of `Tilt` (which may eventually simplify the setup).

ℹ️ This guide is is representative of the steps I took to get up and running.  Important to note that I:
- run on MacOS
    - use the `gmake` (_GNU make_) utility installed via `homebrew`
        - ℹ️ `make` is available on MacOS and may be fine to use with _Kubeflow Notebooks 2.0_
- use `podman`


# Setup

As outlined in [Development.md](https://github.com/kubeflow/notebooks/blob/7879d29eb332bcfb715aa390da50517819b8b69b/workspaces/controller/DEVELOPMENT.md) - the following applications need installed on your workstation.

## Verify applications that should already be installed

- `go`

    ```
    ➜ ~/ $ go version
    go version go1.23.2 darwin/arm64
    ```

- `node`

    ```
    ➜ ~/ $ node --version
    v22.14.0
    ```

- `kubectl`

    ```
    ➜ ~/ $ kubectl version --client
    Client Version: v1.31.1
    Kustomize Version: v5.4.2
    ```

- `podman`

    ```
    ➜ ~/ $ podman version
    Client:        Podman Engine
    Version:       5.4.0
    API Version:   5.4.0
    Go Version:    go1.23.6
    Git Commit:    f9f7d48b24b1ca4403f189caaeab1cb8ff4a9aa2
    Built:         Tue Feb 11 13:05:58 2025
    Build Origin:  pkginstaller
    OS/Arch:       darwin/arm64
    
    Server:       Podman Engine
    Version:      5.4.0
    API Version:  5.4.0
    Go Version:   go1.23.5
    Built:        Mon Feb 10 19:00:00 2025
    OS/Arch:      linux/arm64
    ```

## Install applications

- `kind`

    ```
    ➜ ~/ $ go install sigs.k8s.io/kind@v0.27.0
    
    ➜ ~/ $ export PATH=$PATH:$(go env GOPATH)/bin

    ➜ ~/ $ kind version
    ```

## Prep `kind` cluster


### Start from scratch 

⚠️ Kubeflow Central Dashboard (depending on the components it includes) can require a non-trivial amount of system resources when running locally on a `kind` cluster.  As such - its probably worthwhile to ensure you don't have multiple kind clusters running to "free up resources"

1. `$ kind get clusters`

    ```
    kind
    kind-notebooks
    notebooks-e2e
    ```

1. In the event your `kind get clusters` command returns any existing clusters - they can be deleted via the following command:
    - `kind delete cluster --name <name from get command>`

    ```
    $ kind delete cluster --name kind
    Deleting cluster "kind" ...
    Deleted nodes: ["kind-control-plane"]
    
    $ kind delete cluster --name kind-notebooks
    Deleting cluster "kind-notebooks" ...
    Deleted nodes: ["kind-notebooks-control-plane" "kind-notebooks-worker"]
    
    $ kind delete cluster --name notebooks-e2e
    Deleting cluster "notebooks-e2e" ...
    Deleted nodes: ["notebooks-e2e-control-plane" "notebooks-e2e-worker"]
    ```

1. With all pre-existing clusters deleted - you can then create a new cluster we will use to set up Central Dashboard

    ```
    cat <<EOF | KIND_EXPERIMENTAL_PROVIDER=podman kind create cluster --name=kubeflow --config=-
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
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#create-kind-cluster

    ```
    using podman due to KIND_EXPERIMENTAL_PROVIDER
    enabling experimental podman provider
    Creating cluster "kubeflow" ...
     ✓ Ensuring node image (kindest/node:v1.32.0) 🖼 
     ✓ Preparing nodes 📦  
     ✓ Writing configuration 📜 
     ✓ Starting control-plane 🕹️ 
     ✓ Installing CNI 🔌 
     ✓ Installing StorageClass 💾 
    Set kubectl context to "kind-kubeflow"
    You can now use your cluster with:
    
    kubectl cluster-info --context kind-kubeflow
    
    Thanks for using kind! 😊
    ```

1. `$ kind get clusters`

    ```
    kubeflow
    ```

1. `$ docker login`

    ```
    
    USING WEB-BASED LOGIN
    To sign in with credentials on the command line, use 'docker login -u <username>'
    
    Your one-time device confirmation code is: XXXX-XXXX
    Press ENTER to open your browser or submit your device code here: https://login.docker.com/activate
    
    Waiting for authentication in the browser…
    
    WARNING! Your password will be stored unencrypted in /Users/astonebe/.docker/config.json.
    Configure a credential helper to remove this warning. See
    https://docs.docker.com/engine/reference/commandline/login/#credential-stores
    
    Login Succeeded
    ```

1. `$ kubectl create secret generic regcred --from-file=.dockerconfigjson=$HOME/.docker/config.json --type=kubernetes.io/dockerconfigjson`

    ```
    secret/regcred created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#create-a-secret-based-on-existing-credentials-to-pull-the-images

1. `$ kubectl get secrets -A`

    ```
    NAMESPACE     NAME                     TYPE                             DATA   AGE
    default       regcred                  kubernetes.io/dockerconfigjson   1      56s
    kube-system   bootstrap-token-abcdef   bootstrap.kubernetes.io/token    6      7m19s
    ```


### Install core Kubeflow dependencies

Manifests for core/common components can be found in https://github.com/kubeflow/manifests.  Clone this repo to work with the manifests from the command line easily.

1. `$ git clone https://github.com/kubeflow/manifests kubeflow-manifests`

    ```
    Cloning into 'kubeflow-manifests'...
    remote: Enumerating objects: 34117, done.
    remote: Counting objects: 100% (400/400), done.
    remote: Compressing objects: 100% (268/268), done.
    remote: Total 34117 (delta 241), reused 153 (delta 124), pack-reused 33717 (from 4)
    Receiving objects: 100% (34117/34117), 47.12 MiB | 50.90 MiB/s, done.
    Resolving deltas: 100% (20343/20343), done.
    ```
    - ⚠️ Make sure you run this in the directory where you normally stored your `git` repos
    - ℹ️ The above command creates a folder called `kubeflow-manifests` to simply make it more obvious
        - By default, a folder named `manifests` would be created - which is _unfortunately vague_

1. `$ cd kubeflow-manifests`
    - ℹ️ Need to make sure you `cd` into the directory after checkout!

1. `➜ kubeflow-manifests/ git:(master) $ git status`

    ```
    On branch master
    Your branch is up to date with 'origin/master'.
    
    nothing to commit, working tree clean
    ```

#### Install `cert-manager`

💡 Following instructions adopted from https://github.com/kubeflow/manifests?tab=readme-ov-file#cert-manager

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/cert-manager/base`

    ```
    namespace/cert-manager created
    customresourcedefinition.apiextensions.k8s.io/certificaterequests.cert-manager.io created
    customresourcedefinition.apiextensions.k8s.io/certificates.cert-manager.io created
    customresourcedefinition.apiextensions.k8s.io/challenges.acme.cert-manager.io created
    customresourcedefinition.apiextensions.k8s.io/clusterissuers.cert-manager.io created
    customresourcedefinition.apiextensions.k8s.io/issuers.cert-manager.io created
    customresourcedefinition.apiextensions.k8s.io/orders.acme.cert-manager.io created
    serviceaccount/cert-manager created
    serviceaccount/cert-manager-cainjector created
    serviceaccount/cert-manager-webhook created
    role.rbac.authorization.k8s.io/cert-manager-tokenrequest created
    role.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
    role.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
    role.rbac.authorization.k8s.io/cert-manager:leaderelection created
    clusterrole.rbac.authorization.k8s.io/cert-manager-cainjector created
    clusterrole.rbac.authorization.k8s.io/cert-manager-cluster-view created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificates created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-challenges created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-issuers created
    clusterrole.rbac.authorization.k8s.io/cert-manager-controller-orders created
    clusterrole.rbac.authorization.k8s.io/cert-manager-edit created
    clusterrole.rbac.authorization.k8s.io/cert-manager-view created
    clusterrole.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
    rolebinding.rbac.authorization.k8s.io/cert-manager-cert-manager-tokenrequest created
    rolebinding.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
    rolebinding.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
    rolebinding.rbac.authorization.k8s.io/cert-manager:leaderelection created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-cainjector created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificates created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-challenges created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-issuers created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-orders created
    clusterrolebinding.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
    service/cert-manager created
    service/cert-manager-cainjector created
    service/cert-manager-webhook created
    deployment.apps/cert-manager created
    deployment.apps/cert-manager-cainjector created
    deployment.apps/cert-manager-webhook created
    mutatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
    validatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
    ```

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/cert-manager/kubeflow-issuer/base`

    ```
    clusterissuer.cert-manager.io/kubeflow-self-signing-issuer created
    ```

💡 To make sure all manifests have been successfully applied and workloads running - the following 2 commands should then also execute and exit cleanly.

1. `➜ kubeflow-manifests/ git:(master) $ kubectl wait --for=condition=Ready pod -l 'app in (cert-manager,webhook)' --timeout=180s -n cert-manager`

    ```
    pod/cert-manager-5f864bbfd-b8rfx condition met
    pod/cert-manager-webhook-5987c7ff58-kqzmc condition met
    ```

1. `➜ kubeflow-manifests/ git:(master) $ kubectl wait --for=jsonpath='{.subsets[0].addresses[0].targetRef.kind}'=Pod endpoints -l 'app in (cert-manager,webhook)' --timeout=180s -n cert-manager`

    ```
    endpoints/cert-manager condition met
    endpoints/cert-manager-webhook condition met
    ```

#### Install `istio`

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/istio/istio-crds/base`

    ```
    customresourcedefinition.apiextensions.k8s.io/authorizationpolicies.security.istio.io created
    customresourcedefinition.apiextensions.k8s.io/destinationrules.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/envoyfilters.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/gateways.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/peerauthentications.security.istio.io created
    customresourcedefinition.apiextensions.k8s.io/proxyconfigs.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/requestauthentications.security.istio.io created
    customresourcedefinition.apiextensions.k8s.io/serviceentries.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/sidecars.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/telemetries.telemetry.istio.io created
    customresourcedefinition.apiextensions.k8s.io/virtualservices.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/wasmplugins.extensions.istio.io created
    customresourcedefinition.apiextensions.k8s.io/workloadentries.networking.istio.io created
    customresourcedefinition.apiextensions.k8s.io/workloadgroups.networking.istio.io created
    ```

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/istio/istio-namespace/base`

    ```
    namespace/istio-system created
    ```

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/istio/istio-install/overlays/oauth2-proxy`

    ```
    serviceaccount/istio-ingressgateway-service-account created
    serviceaccount/istio-reader-service-account created
    serviceaccount/istiod created
    serviceaccount/istio-cni created
    role.rbac.authorization.k8s.io/istio-ingressgateway-sds created
    role.rbac.authorization.k8s.io/istiod created
    clusterrole.rbac.authorization.k8s.io/istio-cni created
    clusterrole.rbac.authorization.k8s.io/istio-cni-repair-role created
    clusterrole.rbac.authorization.k8s.io/istio-reader-clusterrole-istio-system created
    clusterrole.rbac.authorization.k8s.io/istiod-clusterrole-istio-system created
    clusterrole.rbac.authorization.k8s.io/istiod-gateway-controller-istio-system created
    rolebinding.rbac.authorization.k8s.io/istio-ingressgateway-sds created
    rolebinding.rbac.authorization.k8s.io/istiod created
    clusterrolebinding.rbac.authorization.k8s.io/istio-cni created
    clusterrolebinding.rbac.authorization.k8s.io/istio-cni-repair-rolebinding created
    clusterrolebinding.rbac.authorization.k8s.io/istio-reader-clusterrole-istio-system created
    clusterrolebinding.rbac.authorization.k8s.io/istiod-clusterrole-istio-system created
    clusterrolebinding.rbac.authorization.k8s.io/istiod-gateway-controller-istio-system created
    configmap/istio created
    configmap/istio-sidecar-injector created
    configmap/values created
    configmap/istio-cni-config created
    service/istio-ingressgateway created
    service/istiod created
    deployment.apps/istio-ingressgateway created
    deployment.apps/istiod created
    Warning: spec.template.metadata.annotations[container.apparmor.security.beta.kubernetes.io/install-cni]: deprecated since v1.30; use the "appArmorProfile" field instead
    daemonset.apps/istio-cni-node created
    horizontalpodautoscaler.autoscaling/istio-ingressgateway created
    horizontalpodautoscaler.autoscaling/istiod created
    gateway.networking.istio.io/istio-ingressgateway created
    authorizationpolicy.security.istio.io/global-deny-all created
    authorizationpolicy.security.istio.io/istio-ingressgateway created
    mutatingwebhookconfiguration.admissionregistration.k8s.io/istio-sidecar-injector created
    validatingwebhookconfiguration.admissionregistration.k8s.io/istio-validator-istio-system created
    ```

💡 To make sure all manifests have been successfully applied and workloads running - the following command should then also execute and exit cleanly.

1. `➜ kubeflow-manifests/ git:(master) $ kubectl wait --for=condition=Ready pods --all -n istio-system --timeout 300s`

    ```
    pod/istio-ingressgateway-547db5c8dd-ls5ks condition met
    pod/istiod-5fbdbdb45-2dbs5 condition met
    ```

#### Install `oauth2-proxy`

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/oauth2-proxy/overlays/m2m-dex-only/`

    ```
    namespace/oauth2-proxy created
    serviceaccount/oauth2-proxy created
    configmap/oauth2-proxy-hk55gm96k4 created
    configmap/oauth2-proxy-parameters-74659b6648 created
    configmap/oauth2-proxy-theme-5t624ft8b8 created
    secret/oauth2-proxy-h675gf55ht created
    service/oauth2-proxy created
    deployment.apps/oauth2-proxy created
    virtualservice.networking.istio.io/oauth2-proxy created
    authorizationpolicy.security.istio.io/istio-ingressgateway-oauth2-proxy created
    authorizationpolicy.security.istio.io/istio-ingressgateway-require-jwt created
    requestauthentication.security.istio.io/dex-jwt created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#oauth2-proxy
        - 💡 Opting here for the simplest/minimal install of `oauth2-proxy`

#### Install `dex`

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/dex/overlays/oauth2-proxy`

    ```
    namespace/auth created
    customresourcedefinition.apiextensions.k8s.io/authcodes.dex.coreos.com created
    serviceaccount/dex created
    clusterrole.rbac.authorization.k8s.io/dex created
    clusterrolebinding.rbac.authorization.k8s.io/dex created
    configmap/dex created
    secret/dex-oidc-client created
    secret/dex-passwords created
    service/dex created
    deployment.apps/dex created
    virtualservice.networking.istio.io/dex created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#dex

💡 To make sure all manifests have been successfully applied and workloads running - the following command should then also execute and exit cleanly.

1. `➜ kubeflow-manifests/ git:(master) $ kubectl wait --for=condition=Ready pods --all --timeout=180s -n auth`

    ```
    pod/dex-774f884c4d-kvscw condition met
    ```

---

ℹ️ **FOR EASIER LOCAL TESTING/VERIFICATION** ℹ️ 

We are in a bit of a chicken/egg situation as we want to **verify** our Istio manifests in order to integrate with Kubeflow Central Dashboard - but naively the manner in which `dex` is deployed from `kubeflow/manifests` only supports the `authorization_code` `grant_type` - which means we would already need to be onboarded into Central Dashboard for that to "just work"!

`dex` does support a `grant_type` of `password`.  However, while the `kubeflow/manifest` `overlay` we are using does [define a `staticPasswords` section](https://github.com/kubeflow/manifests/blob/master/common/dex/overlays/oauth2-proxy/config-map.yaml#L20-L24) establishing a user credential - it does not by default support `grant_type` `password` generation.
- For any production setup - this is a _good thing_ as `password` `grant_type` carries increased security concerns.  

💡 So, specific to this verification needs, the following operations can be performed to enable `grant_type=password` such that a `Bearer` token can be retrieved via the `dex` `/token` API.

1. Modify `cm/dex` to add `passwordConnector: local` to `oauth` config section

    ```
    $ kubectl get cm dex -n auth -o yaml | \
      yq eval '(.data["config.yaml"] | from_yaml) as $cfg | 
               $cfg.oauth2.passwordConnector = "local" | 
               .data["config.yaml"] = ($cfg | to_yaml)' - | \
      kubectl apply -f -

    ```
    
    ```
    configmap/dex configured
    ```

1. `$ kubectl rollout restart deployment dex -n auth`

    ```
    deployment.apps/dex restarted
    ```

1. `$ kubectl wait --for=condition=Ready pods --all --timeout=180s -n auth`

    ```
    pod/dex-69d99dd89b-2m9bz condition met
    ```
---

#### Install `centraldashboard`

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/kubeflow-namespace/base`

    ```
    namespace/kubeflow created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#kubeflow-namespace

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/networkpolicies/base`

    ```
    networkpolicy.networking.k8s.io/cache-server created
    networkpolicy.networking.k8s.io/centraldashboard created
    networkpolicy.networking.k8s.io/default-allow-same-namespace created
    networkpolicy.networking.k8s.io/jupyter-web-app created
    networkpolicy.networking.k8s.io/katib-controller created
    networkpolicy.networking.k8s.io/katib-db-manager created
    networkpolicy.networking.k8s.io/katib-ui created
    networkpolicy.networking.k8s.io/kserve created
    networkpolicy.networking.k8s.io/kserve-models-web-app created
    networkpolicy.networking.k8s.io/metadata-grpc-server created
    networkpolicy.networking.k8s.io/metatada-envoy created
    networkpolicy.networking.k8s.io/minio created
    networkpolicy.networking.k8s.io/ml-pipeline created
    networkpolicy.networking.k8s.io/ml-pipeline-ui created
    networkpolicy.networking.k8s.io/model-registry created
    networkpolicy.networking.k8s.io/model-registry-ui created
    networkpolicy.networking.k8s.io/poddefaults created
    networkpolicy.networking.k8s.io/pvcviewer-webhook created
    networkpolicy.networking.k8s.io/spark-operator-webhook created
    networkpolicy.networking.k8s.io/tensorboards-web-app created
    networkpolicy.networking.k8s.io/training-operator-webhook created
    networkpolicy.networking.k8s.io/volumes-web-app created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#network-policies

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/kubeflow-roles/base`

    ```
    clusterrole.rbac.authorization.k8s.io/kubeflow-admin created
    clusterrole.rbac.authorization.k8s.io/kubeflow-edit created
    clusterrole.rbac.authorization.k8s.io/kubeflow-kubernetes-admin created
    clusterrole.rbac.authorization.k8s.io/kubeflow-kubernetes-edit created
    clusterrole.rbac.authorization.k8s.io/kubeflow-kubernetes-view created
    clusterrole.rbac.authorization.k8s.io/kubeflow-view created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#kubeflow-roles

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k common/istio/kubeflow-istio-resources/base`

    ```
    clusterrole.rbac.authorization.k8s.io/kubeflow-istio-admin created
    clusterrole.rbac.authorization.k8s.io/kubeflow-istio-edit created
    clusterrole.rbac.authorization.k8s.io/kubeflow-istio-view created
    gateway.networking.istio.io/kubeflow-gateway created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#kubeflow-istio-resources

1. `➜ kubeflow-manifests/ git:(master) $ kubectl apply -k applications/centraldashboard/overlays/oauth2-proxy`

    ```
    serviceaccount/centraldashboard created
    role.rbac.authorization.k8s.io/centraldashboard created
    clusterrole.rbac.authorization.k8s.io/centraldashboard created
    rolebinding.rbac.authorization.k8s.io/centraldashboard created
    clusterrolebinding.rbac.authorization.k8s.io/centraldashboard created
    configmap/centraldashboard-config created
    configmap/centraldashboard-parameters created
    service/centraldashboard created
    deployment.apps/centraldashboard created
    virtualservice.networking.istio.io/centraldashboard created
    authorizationpolicy.security.istio.io/central-dashboard created
    ```
    - see: https://github.com/kubeflow/manifests?tab=readme-ov-file#central-dashboard

---

ℹ️ **MENU LINKS CUSTOMIZATION** ℹ️ 

1. Add `Notebooks v2` _section_ with 2 menu items for `Workspaces` and `Workspace Kinds`

    ```
    $ kubectl get configmap centraldashboard-config -n kubeflow -o json | \
    jq '.data.links |= (
      fromjson |
      .menuLinks += [{
        "icon": "book",
        "items": [
          {
            "link": "/workspaces/workspaces",
            "text": "Workspaces",
            "type": "item"
          },
          {
            "link": "/workspaces/workspacekinds",
            "text": "Workspace Kinds",
            "type": "item"
          }
        ],
        "text": "Notebooks v2",
        "type": "section"
      }] |
      tojson
    )' | \
    kubectl apply -f -
    ```

    ```
    configmap/centraldashboard-config configured
    ```

1. `$ kubectl rollout restart -n kubeflow deployment.app/centraldashboard`

    ```
    deployment.apps/centraldashboard restarted
    ```


#### Install `profile-controller` + `kfam`

1. `kubectl apply -k applications/profiles/upstream/overlays/kubeflow`

    ```
    # Warning: 'commonLabels' is deprecated. Please use 'labels' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
    # Warning: 'patchesStrategicMerge' is deprecated. Please use 'patches' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
    # Warning: 'vars' is deprecated. Please use 'replacements' instead. [EXPERIMENTAL] Run 'kustomize edit fix' to update your Kustomization automatically.
    # Warning: 'patchesStrategicMerge' is deprecated. Please use 'patches' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
    # Warning: 'bases' is deprecated. Please use 'resources' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
    # Warning: 'commonLabels' is deprecated. Please use 'labels' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
    # Warning: 'patchesStrategicMerge' is deprecated. Please use 'patches' instead. Run 'kustomize edit fix' to update your Kustomization automatically.
    customresourcedefinition.apiextensions.k8s.io/profiles.kubeflow.org created
    serviceaccount/profiles-controller-service-account created
    role.rbac.authorization.k8s.io/profiles-leader-election-role created
    rolebinding.rbac.authorization.k8s.io/profiles-leader-election-rolebinding created
    clusterrolebinding.rbac.authorization.k8s.io/profiles-cluster-rolebinding created
    configmap/namespace-labels-data-4df5t8mdgf created
    configmap/profiles-config-5h9m86f79f created
    service/profiles-kfam created
    deployment.apps/profiles-deployment created
    virtualservice.networking.istio.io/profiles-kfam created
    authorizationpolicy.security.istio.io/profiles-kfam created
    ```

1. Set up a `Profile`
    ```
    kubectl apply -f - <<EOF
    apiVersion: kubeflow.org/v1
    kind: Profile
    metadata:
      name: kubeflow-default-profile
    spec:
      owner:
        kind: User
        name: admin@example.com
      plugins: []
      resourceQuotaSpec: {}
    EOF
    ```

    ```
    profile.kubeflow.org/kubeflow-default-profile created
    ```

1. `$ kubectl wait --for=condition=Ready pods -l kustomize.component=profiles --timeout=180s -n kubeflow`

    ```
    pod/profiles-deployment-78c84f7df9-lc68b condition met
    ```

#### Final Verification

1. `➜ kubeflow-manifests/ git:(master) $ kubectl -n istio-system port-forward svc/istio-ingressgateway 8080:80`

    ```
    Forwarding from 127.0.0.1:8080 -> 8080
    Forwarding from [::1]:8080 -> 8080
    ...
    ```
    - ℹ️ This command will not exit

1. Get a `Bearer` token to use later to test `backend` and `frontend` network availability

    ```
    OIDC_CLIENT_ID=$(kubectl get secret dex-oidc-client -n auth -o json | jq -r '.data.OIDC_CLIENT_ID' | base64 -d) && \
    OIDC_CLIENT_SECRET=$(kubectl get secret dex-oidc-client -n auth -o json | jq -r '.data.OIDC_CLIENT_SECRET' | base64 -d) && \
    curl -s -L -X POST 'http://localhost:8080/dex/token' \
      -u "$OIDC_CLIENT_ID:$OIDC_CLIENT_SECRET" \
      -H 'Content-Type: application/x-www-form-urlencoded' \
      --data-urlencode 'grant_type=password' \
      --data-urlencode 'scope=openid' \
      --data-urlencode 'username=user@example.com' \
      --data-urlencode 'password=12341234' \
      | jq -r '.access_token'
    ```
    - 💡 As the `username` and `password` values are [**publicly documented** in Kubeflow documentation](https://github.com/kubeflow/manifests/tree/master?tab=readme-ov-file#dex) - I see no problem hard-coding them here is this "helper command" as well.  Additionally, the `password` value is actually never stored in `dex` in plain text - so we wouldn't be able to look it up dynamically anyway!

    ```
    eyJhbGciOiJSxxxE4MDEyZmEifQ.eyJpc3MiOiJodHRwxxxzZTBTdyJ9.aA7MDxxxNZeQ
    ```
    - ⚠️ I have truncated/obfuscated the returned value in this example as its _technically a secret_.  The value returned is in fact a valid JWT.

- ℹ️ Make sure to store the returned `access_token` for use later on in this document!

1. With the `port-forward` active - you should be able to access the Central Dashboard from your web browser:
    - http://localhost:8080
        - ℹ️ You should first land on a Login page if you haven't previously authenticated
        <img width="410" height="399" alt="image" src="https://github.com/user-attachments/assets/14104bd4-28b0-4f9c-ac9c-c983a1a81214" />
            
        - `user@example.com` with password of `12341234` should let you log in


1. Upon successful authentication - you should be redirected to the main landing page for Central Dashboard.
    <img width="1322" height="655" alt="image" src="https://github.com/user-attachments/assets/d414772c-2949-4730-a58b-549060ccc3a9" />
    - ⚠️ As of July 21st, 2025 - this screencap accurately reflects the state of Central Dashboard following instructions above.  Subsequent edits will likely be required in the near term for a better/functional deployment!


***

💡 **Regarding resource requirements...**

My `podman` `machine` resource allocation:

`$ podman machine inspect podman-machine-default | jq '.[0]'`
```
{
  ...
  "Name": "podman-machine-default",
  "Resources": {
    "CPUs": 4,
    "DiskSize": 700,
    "Memory": 10240,
    "USBs": []
  },
  ...
  "State": "running",
  "UserModeNetworking": true,
  "Rootful": false,
  "Rosetta": true
}
```

And then a runtime view of resource utilization:

`$ podman stats`
```
ID            NAME                    CPU %       MEM USAGE / LIMIT  MEM %       NET IO             BLOCK IO           PIDS        CPU TIME       AVG CPU %
24f98c9fe3f9  kubeflow-control-plane  18.62%      1.023GB / 10.39GB  9.84%       326.3MB / 22.43MB  62.93MB / 2.419GB  525         17m54.153616s  19.38%
```

So an "empty" / vanilla Central Dashboard deployment seems to take (_approximately_):
- 1 CPU
- 1 GB memory

# `kubeflow/notebooks`

I will assume any developer reading this guide has **already** forked and cloned [`kubeflow/notebooks`](https://github.com/kubeflow/notebooks).  To follow along with the following section, as outlined in the onset of this document, you will need to use an _experimental_ branch I have created:"
- [`experimental/remote-deployment`](https://github.com/andyatmiami/kubeflow-notebooks/tree/experimental/remote-deployment)

You can add my `kubeflow/notebooks` fork to your local repo as follows:

`$ git remote add andy https://github.com/andyatmiami/kubeflow-notebooks.git`
- 💡 Make sure you run this command from within your locally checked out `kubeflow/notebooks` repo!

After adding the _remote_ - you can then `fetch` from it to "get the goods":

`$ git fetch andy`
```
remote: Enumerating objects: 382, done.
remote: Counting objects: 100% (189/189), done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 382 (delta 142), reused 145 (delta 126), pack-reused 193 (from 3)
Receiving objects: 100% (382/382), 124.86 KiB | 20.81 MiB/s, done.
Resolving deltas: 100% (192/192), completed with 41 local objects.
From https://github.com/andyatmiami/kubeflow-notebooks
...
 * [new branch]      experimental/remote-deployment            -> andy/experimental/remote-deployment
...
```

And then finally, you can `checkout` the branch of interest:

`$ git checkout andy/experimental/remote-deployment`
```
Note: switching to 'andy/experimental/remote-deployment'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -c with the switch command. Example:

  git switch -c <new-branch-name>

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

HEAD is now at cbca826 experiment(routing): end-to-end traffic flowing from a single branch
```

The rest of this section will assume you are on the `experimental/remote-deployment` from my fork.


## Controller

1. `➜ kubeflow-notebooks/ git:(experimental/remote-deployment) $ cd workspaces/controller`

1. `➜ controller/ git:(experimental/remote-deployment) $ gmake`

    ```
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/controller-gen rbac:roleName=manager-role crd webhook paths="./..." output:crd:artifacts:config=config/crd/bases
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/controller-gen object:headerFile="hack/boilerplate.go.txt" paths="./..."
    go fmt ./...
    go vet ./...
    go build -o bin/manager cmd/main.go
    ```

1. `➜ controller/ git:(experimental/remote-deployment) $ gmake docker-build IMG=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio`

    ```
    docker build -t quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio .
    DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
                Install the buildx component to build images with BuildKit:
                https://docs.docker.com/go/buildx/
    
    Sending build context to Docker daemon  972.3kB
    [1/2] STEP 1/11: FROM golang:1.22 AS builder
    [1/2] STEP 2/11: ARG TARGETOS
    --> Using cache a566902b394ef230db40d831da30831621a099f6df66590cc91968fb51befdca
    --> a566902b394e
    [1/2] STEP 3/11: ARG TARGETARCH
    --> Using cache 5f7c98162655b3b20ebb793798f0087aa5092f7c925e08f10f2d42460054134d
    --> 5f7c98162655
    [1/2] STEP 4/11: WORKDIR /workspace
    --> Using cache 8cb417a24166d6f381ab4b424483e8e2d5cd7350e5b66ad1cb5af9f151833309
    --> 8cb417a24166
    [1/2] STEP 5/11: COPY go.mod go.mod
    --> Using cache 5f9cffcb06a63d138ddb287fc5ddf7ccedd3a2d0948ad14dec3b3a73efc43705
    --> 5f9cffcb06a6
    [1/2] STEP 6/11: COPY go.sum go.sum
    --> Using cache b67d6b917d9f48e532f42ff74dde1bcb145ea0133b450c5eb0c548e4e4fa339a
    --> b67d6b917d9f
    [1/2] STEP 7/11: RUN go mod download
    --> Using cache 368be2a6e19dbc441ed3ad20d9eb2ba99f4601c2734272c97cb53cc5a605f8d9
    --> 368be2a6e19d
    [1/2] STEP 8/11: COPY cmd/main.go cmd/main.go
    --> Using cache 9a7353dbb43efe9cfb0eddb52c362ee386c9d7861be4427d26543a4d2a3d8744
    --> 9a7353dbb43e
    [1/2] STEP 9/11: COPY api/ api/
    --> 40f48533f61b
    [1/2] STEP 10/11: COPY internal/ internal/
    --> 401998958eb2
    [1/2] STEP 11/11: RUN CGO_ENABLED=0 GOOS=${TARGETOS:-linux} GOARCH=${TARGETARCH} go build -a -o manager cmd/main.go
    --> 42bc8f342f31
    [2/2] STEP 1/5: FROM gcr.io/distroless/static:nonroot
    [2/2] STEP 2/5: WORKDIR /
    --> Using cache 47303f9a006c7000f7546a05b7876da24eea3a88491a94fe111f5e6edd0cb4cc
    --> 47303f9a006c
    [2/2] STEP 3/5: COPY --from=builder /workspace/manager .
    --> 851ac53ab187
    [2/2] STEP 4/5: USER 65532:65532
    --> 4c939494b017
    [2/2] STEP 5/5: ENTRYPOINT ["/manager"]
    [2/2] COMMIT quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio
    --> f6a905b84b35
    Successfully tagged quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio
    f6a905b84b35bf6e8db3a5352cfd42c3840cd0614d648048765fe1a07dc3ebdd
    Successfully built f6a905b84b35
    Successfully tagged quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio
    ```
    - 💡 Note that the `docker-build` `Makefile` target does **NOT** actually `push` this built image to a remote registry.  That only occurs when invoking `docker-push`.  As such, you are fine to use this command _verbatim_ safely
        - You can also change the `IMG` parameter to a more suitable value if you prefer (_just make sure subsequent steps reflect that value_)


1. `➜ controller/ git:(experimental/remote-deployment) $ kind load docker-image quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio --name kubeflow`

    ```
    Image: "quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio" with ID "sha256:f6a905b84b35bf6e8db3a5352cfd42c3840cd0614d648048765fe1a07dc3ebdd" not yet present on node "kubeflow-control-plane", loading...
    ```
    - ℹ️ Note we are using the `kind` cluster name of `kubeflow` as that is what we configured in prior setup
    - 💡 This command will attempt to load the image from your local image registry.

1. `➜ controller/ git:(experimental/remote-deployment) $ gmake install`
    
    ```
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/controller-gen rbac:roleName=manager-role crd webhook paths="./..." output:crd:artifacts:config=config/crd/bases
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/kustomize build config/crd | kubectl apply -f -
    customresourcedefinition.apiextensions.k8s.io/workspacekinds.kubeflow.org created
    customresourcedefinition.apiextensions.k8s.io/workspaces.kubeflow.org created
    ```

1. `➜ controller/ git:(experimental/remote-deployment) $ gmake deploy IMG=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio`

    ```
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/controller-gen rbac:roleName=manager-role crd webhook paths="./..." output:crd:artifacts:config=config/crd/bases
    cd config/manager && /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/kustomize edit set image controller=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:controller-e2e-istio
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/kustomize build config/default | kubectl apply -f -
    namespace/workspace-controller-system created
    customresourcedefinition.apiextensions.k8s.io/workspacekinds.kubeflow.org configured
    customresourcedefinition.apiextensions.k8s.io/workspaces.kubeflow.org configured
    serviceaccount/workspace-controller-controller-manager created
    role.rbac.authorization.k8s.io/workspace-controller-leader-election-role created
    clusterrole.rbac.authorization.k8s.io/workspace-controller-manager-role created
    clusterrole.rbac.authorization.k8s.io/workspace-controller-workspace-editor-role created
    clusterrole.rbac.authorization.k8s.io/workspace-controller-workspace-viewer-role created
    clusterrole.rbac.authorization.k8s.io/workspace-controller-workspacekind-editor-role created
    clusterrole.rbac.authorization.k8s.io/workspace-controller-workspacekind-viewer-role created
    rolebinding.rbac.authorization.k8s.io/workspace-controller-leader-election-rolebinding created
    clusterrolebinding.rbac.authorization.k8s.io/workspace-controller-manager-rolebinding created
    service/workspace-controller-controller-manager-metrics-service created
    service/workspace-controller-webhook-service created
    deployment.apps/workspace-controller-controller-manager created
    certificate.cert-manager.io/workspace-controller-serving-cert created
    issuer.cert-manager.io/workspace-controller-selfsigned-issuer created
    validatingwebhookconfiguration.admissionregistration.k8s.io/workspace-controller-validating-webhook-configuration created
    ```
    - 💡 This command does not require access to any remote registry

1. `➜ controller/ git:(experimental/remote-deployment) $ kubectl get all -n workspace-controller-system`

    ```
    NAME                                                           READY   STATUS    RESTARTS   AGE
    pod/workspace-controller-controller-manager-69c7b8889c-kj984   1/1     Running   0          2m28s
    
    NAME                                                              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
    service/workspace-controller-controller-manager-metrics-service   ClusterIP   10.96.229.128   <none>        8080/TCP   2m28s
    service/workspace-controller-webhook-service                      ClusterIP   10.96.143.134   <none>        443/TCP    2m28s
    
    NAME                                                      READY   UP-TO-DATE   AVAILABLE   AGE
    deployment.apps/workspace-controller-controller-manager   1/1     1            1           2m28s
    
    NAME                                                                 DESIRED   CURRENT   READY   AGE
    replicaset.apps/workspace-controller-controller-manager-69c7b8889c   1         1         1       2m28s
    ```

💡 If the deployment is listed as `READY`... 🎉 **CONGRATULATIONS** 🎉 The `controller` setup is complete.

## Backend

1. `➜ kubeflow-notebooks/ git:(experimental/remote-deployment) $ cd workspaces/backend`

1. `➜ backend/ git:(experimental/remote-deployment) $ gmake`

    ```
    go fmt ./...
    go vet ./...
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/swag fmt -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/swag init --parseDependency -q -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi --output openapi --outputTypes go,json
    go build -o bin/backend cmd/main.go
    ```

1. `➜ backend/ git:(experimental/remote-deployment) $ gmake docker-build IMG=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio`

    ```
    docker build -f Dockerfile -t quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio ..
    DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
                Install the buildx component to build images with BuildKit:
                https://docs.docker.com/go/buildx/
    
    Sending build context to Docker daemon   1.46MB
    [1/2] STEP 1/12: FROM golang:1.22 AS builder
    [1/2] STEP 2/12: ARG TARGETOS
    --> Using cache a566902b394ef230db40d831da30831621a099f6df66590cc91968fb51befdca
    --> a566902b394e
    [1/2] STEP 3/12: ARG TARGETARCH
    --> Using cache 5f7c98162655b3b20ebb793798f0087aa5092f7c925e08f10f2d42460054134d
    --> 5f7c98162655
    [1/2] STEP 4/12: WORKDIR /workspace
    --> Using cache 8cb417a24166d6f381ab4b424483e8e2d5cd7350e5b66ad1cb5af9f151833309
    --> 8cb417a24166
    [1/2] STEP 5/12: COPY backend/go.mod backend/go.sum ./
    --> Using cache 88ca052e092819185135413fe3fbaab71c6b039e25ce4361a32e091c417cc8f0
    --> 88ca052e0928
    [1/2] STEP 6/12: COPY controller /workspace/controller
    --> 16314dba0a0a
    [1/2] STEP 7/12: RUN go mod edit -replace=github.com/kubeflow/notebooks/workspaces/controller=./controller &&     go mod download
    --> 74204fd56cb9
    [1/2] STEP 8/12: COPY backend/cmd/ cmd/
    --> e90fcc7815c5
    [1/2] STEP 9/12: COPY backend/api/ api/
    --> c7442086134e
    [1/2] STEP 10/12: COPY backend/internal/ internal/
    --> 23a5a8df6aa0
    [1/2] STEP 11/12: COPY backend/openapi/ openapi/
    --> 48b4521c0530
    [1/2] STEP 12/12: RUN CGO_ENABLED=0 GOOS=${TARGETOS:-linux} GOARCH=${TARGETARCH} go build -a -o backend ./cmd/main.go
    --> 948965993ab5
    [2/2] STEP 1/8: FROM gcr.io/distroless/static:nonroot
    [2/2] STEP 2/8: WORKDIR /
    --> Using cache 47303f9a006c7000f7546a05b7876da24eea3a88491a94fe111f5e6edd0cb4cc
    --> 47303f9a006c
    [2/2] STEP 3/8: COPY --from=builder /workspace/backend ./
    --> d1e3f82ab061
    [2/2] STEP 4/8: USER 65532:65532
    --> 9877ed816ef4
    [2/2] STEP 5/8: EXPOSE 4000
    --> 06939b5d6c11
    [2/2] STEP 6/8: ENV PORT=4000
    --> 542cc8f00ec5
    [2/2] STEP 7/8: ENV ENV=development
    --> 2b53db64bbbc
    [2/2] STEP 8/8: ENTRYPOINT ["/backend"]
    [2/2] COMMIT quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio
    --> 99ad0f4cbfb4
    Successfully tagged quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio
    99ad0f4cbfb46c328aaf8cdbc724c4a31633a61370d28fe14649c55e7a8e147e
    Successfully built 99ad0f4cbfb4
    Successfully tagged quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio
    ```

1. `➜ backend/ git:(experimental/remote-deployment) $ kind load docker-image quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio --name kubeflow`

    ```
    Image: "quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio" with ID "sha256:99ad0f4cbfb46c328aaf8cdbc724c4a31633a61370d28fe14649c55e7a8e147e" not yet present on node "kubeflow-control-plane", loading...
    ```
    - ℹ️ Note we are using the `kind` cluster name of `kubeflow` as that is what we configured in prior setup
    - 💡 This command will attempt to load the image from your local image registry.

1. `➜ backend/ git:(experimental/remote-deployment) $ gmake deploy IMG=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio OVERLAY_TARGET=istio`

    ```
    cd manifests/kustomize/options/istio && /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/kustomize edit 
    set image nb-backend=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/kustomize build manifests/kustomize/options/istio | kubectl apply -f -
    serviceaccount/nb-backend created
    clusterrole.rbac.authorization.k8s.io/nb-backend-clusterrole created
    clusterrolebinding.rbac.authorization.k8s.io/nb-backend-clusterrolebinding created
    service/nb-backend created
    deployment.apps/nb-backend created
    destinationrule.networking.istio.io/nb-backend created
    virtualservice.networking.istio.io/nb-backend created
    authorizationpolicy.security.istio.io/nb-backend created
    ```
    - ⚠️ This could be a "controversial" change I implemented - basically enforcing deployment to **always** work off an overlay
        - However, in an effort to re-use `labels` transformation - we want to keep `base/` resources "clean" - which means the `deployment.yaml` manifest in `base/` is invalid b/c the `matchSelectors` has not been properly transformed.
        - There is an `options/vanilla` `overlay` (which the `Makefile` uses as a default value for `OVERLAY_TARGET`)

#### backend Validation

1. Ensure you [still have a `port-forward` to `svc/istio-ingressgateway`](#central-dashboard-validation)

1. Have the [previously generated `Bearer` token](#central-dashboard-validation) 

1. Try to hit the `/healthcheck` API exposed by the `backend` through Istio

    ```
    DEX_BEARER_TOKEN='<dex token previously retrieved>'; curl -v -H "Host: example.com" -H "Authorization: Bearer $DEX_BEARER_TOKEN" http://localhost:8080/workspaces/api/v1/healthcheck
    ```

    ```
    * Host localhost:8080 was resolved.
    * IPv6: ::1
    * IPv4: 127.0.0.1
    *   Trying [::1]:8080...
    * Connected to localhost (::1) port 8080
    > GET /workspaces/api/v1/healthcheck HTTP/1.1
    > Host: example.com
    > User-Agent: curl/8.7.1
    > Accept: */*
    > Authorization: Bearer <redacted> 
    > 
    * Request completely sent off
    < HTTP/1.1 200 OK
    < access-control-allow-origin: *
    < content-type: application/json
    < date: Wed, 23 Jul 2025 16:44:51 GMT
    < content-length: 67
    < x-envoy-upstream-service-time: 0
    < server: istio-envoy
    < 
    {
    	"status": "Healthy",
    	"systemInfo": {
    		"version": "1.0.0"
    	}
    }
    * Connection #0 to host localhost left intact
    ```

## Frontend

ℹ️ The `frontend` module is presently a little _unique_ in that it does not have a `Makefile` that performs the standard _build_ + _push_ + _deploy_ lifecycle present in `controller` and `backend`.  While we certainly plan on added that - for now we will use more manual commands to perform the necessary tasks.

1. `➜ kubeflow-notebooks/ git:(experimental/remote-deployment) $ cd workspaces/frontend`

1. `➜ frontend/ git:(experimental/remote-deployment) $ npm ci`

    ```
    
    > kubeflow-workspaces-frontend@0.0.1 prepare
    > cd ../../ && husky workspaces/frontend/.husky
    
    
    added 1825 packages, and audited 1826 packages in 31s
    
    309 packages are looking for funding
      run `npm fund` for details
    
    4 vulnerabilities (3 low, 1 critical)
    
    To address issues that do not require attention, run:
      npm audit fix
    
    To address all issues (including breaking changes), run:
      npm audit fix --force
    
    Run `npm audit` for details.
    npm notice
    npm notice New major version of npm available! 10.9.2 -> 11.4.2
    npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.4.2
    npm notice To update run: npm install -g npm@11.4.2
    npm notice
    ```

1. `docker build -f Dockerfile -t quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:frontend-e2e-istio .`

    ```
    DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
                Install the buildx component to build images with BuildKit:
                https://docs.docker.com/go/buildx/
    
    Sending build context to Docker daemon  1.644MB
    [1/2] STEP 1/6: FROM node:20-slim AS builder
    [1/2] STEP 2/6: WORKDIR /usr/src/app
    --> Using cache df44afcc1a7badb4ab6af23fa2149454ee5915bd918c316fa24fc4e4a4cd2921
    --> df44afcc1a7b
    [1/2] STEP 3/6: COPY package*.json ./
    --> Using cache cbc7a20366be1ce7fff840052cf6284472ffd41d9734e6da8ad08e8a72232273
    --> cbc7a20366be
    [1/2] STEP 4/6: RUN npm cache clean --force   && npm ci
    --> Using cache a742a2179b788b26f2439fcdadec64ae0128a5f5c5274c043059898c964a5219
    --> a742a2179b78
    [1/2] STEP 5/6: COPY . .
    --> b999bbadb745
    [1/2] STEP 6/6: RUN npm run build:prod
    
    > kubeflow-workspaces-frontend@0.0.1 build:prod
    > webpack --config ./config/webpack.prod.js
    
    Browserslist: browsers data (caniuse-lite) is 9 months old. Please run:
      npx update-browserslist-db@latest
      Why you should do it regularly: https://github.com/browserslist/update-db#readme
    assets by chunk 246 KiB (auxiliary name: main)
      assets by info 10.8 KiB [immutable]
        asset 454169a89905b187b95d6f8145c7e223.svg 10.3 KiB [emitted] [immutable] [from: src/images/logo-dark-theme.svg] (auxiliary name: main)
        + 7 assets
      assets by path fonts/*.woff2 236 KiB
        asset fonts/RedHatDisplayVF-Italic.woff2 40.6 KiB [emitted] [from: node_modules/@patternfly/react-core/dist/styles/assets/fonts/RedHatDisplay/RedHatDisplayVF-Italic.woff2] (auxiliary name: main)
        + 6 assets
    assets by path images/ 21.7 KiB
      asset images/logo-dark-theme.svg 10.3 KiB [emitted] [from: src/images/logo-dark-theme.svg] [copied]
      asset images/logo.svg 10.3 KiB [emitted] [from: src/images/logo.svg] [copied]
      asset images/favicon.ico 1.12 KiB [emitted] [from: src/images/favicon.ico] [copied]
    assets by status 2.14 MiB [big]
      asset main.css 1.18 MiB [emitted] [minimized] [big] (name: main) 1 related asset
      asset main.bundle.js 984 KiB [emitted] [minimized] [big] (name: main) 2 related assets
    asset index.html 825 bytes [emitted]
    Entrypoint main [big] 2.14 MiB (5.42 MiB) = main.css 1.18 MiB main.bundle.js 984 KiB 17 auxiliary assets
    orphan modules 12.5 MiB (javascript) 294 KiB (css/mini-extract) 503 bytes (asset) 84.3 KiB (runtime) [orphan] 9301 modules
    runtime modules 2.84 KiB 10 modules
    cacheable modules 2.37 MiB (javascript) 1.34 MiB (css/mini-extract)
      modules by layer 2.37 MiB 129 modules
      css modules 1.34 MiB
        modules by path ./node_modules/@patternfly/react-styles/css/components/ 955 KiB 56 modules
        modules by path ./node_modules/@patternfly/react-styles/css/layouts/ 111 KiB
          css ./node_modules/css-loader/dist/cjs.js!./node_modules/@patternfly/react-styles/css/layouts/Flex/flex.css 78.1 KiB [built] [code generated]
          css ./node_modules/css-loader/dist/cjs.js!./node_modules/@patternfly/react-styles/css/layouts/Split/split.css 366 bytes [built] [code generated]
          css ./node_modules/css-loader/dist/cjs.js!./node_modules/@patternfly/react-styles/css/layouts/Bullseye/bullseye.css 219 bytes [built] [code generated]
          + 3 modules
        css ./node_modules/css-loader/dist/cjs.js!./node_modules/@patternfly/patternfly/patternfly-addons.css 179 KiB [built] [code generated]
        css ./node_modules/css-loader/dist/cjs.js!./node_modules/@patternfly/react-core/dist/styles/base.css 120 KiB [built] [code generated]
        css ./node_modules/css-loader/dist/cjs.js!./src/app/app.css 38 bytes [built] [code generated]
        css ./node_modules/css-loader/dist/cjs.js!./node_modules/@patternfly/react-styles/css/utilities/Accessibility/acc...(truncated) 2.91 KiB [built] [code generated]
    
    WARNING in asset size limit: The following asset(s) exceed the recommended size limit (244 KiB).
    This can impact web performance.
    Assets: 
      main.css (1.18 MiB)
      main.bundle.js (984 KiB)
    
    WARNING in entrypoint size limit: The following entrypoint(s) combined asset size exceeds the recommended limit (244 KiB). This can impact web performance.
    Entrypoints:
      main (2.14 MiB)
          main.css
          main.bundle.js
    
    WARNING in webpack performance recommendations: 
    You can limit the size of your bundles by using import() or require.ensure to lazy load some parts of your application.
    For more info visit https://webpack.js.org/guides/code-splitting/
    
    webpack 5.95.0 compiled with 3 warnings in 22385 ms
    npm notice
    npm notice New major version of npm available! 10.8.2 -> 11.4.2
    npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.4.2
    npm notice To update run: npm install -g npm@11.4.2
    npm notice
    --> 2ec6b408fbdd
    [2/2] STEP 1/10: FROM nginx:alpine
    [2/2] STEP 2/10: USER root
    --> Using cache be6e48181437cd7d6983c78e2fbbb30fab2ecf815e1726987fbbbd71b5a6d1f2
    --> be6e48181437
    [2/2] STEP 3/10: RUN apk add --no-cache gettext
    --> Using cache 00da0e129ec9d31decf2d36fec2422a31214f1f715941b17b40dc92d2020e5e2
    --> 00da0e129ec9
    [2/2] STEP 4/10: COPY --from=builder /usr/src/app/dist /usr/share/nginx/html
    --> 9eeb33aca6d6
    [2/2] STEP 5/10: COPY nginx.conf /etc/nginx/nginx.conf
    --> 8c74c4461579
    [2/2] STEP 6/10: RUN mkdir -p /var/cache/nginx/client_temp              /var/cache/nginx/proxy_temp              /var/cache/nginx/fastcgi_temp              /var/cache/nginx/uwsgi_temp              /var/cache/nginx/scgi_temp              /var/run/nginx              /tmp/nginx &&     chown -R 101:101 /var/cache/nginx                      /var/run/nginx                      /usr/share/nginx/html                      /tmp/nginx                      /etc/nginx
    --> bda90cd082a0
    [2/2] STEP 7/10: USER 101:101
    --> 64b4b7dfc654
    [2/2] STEP 8/10: EXPOSE 8080
    --> fc868102e97f
    [2/2] STEP 9/10: ENV PORT=8080
    --> 5e4f3c8f110f
    [2/2] STEP 10/10: CMD ["nginx", "-g", "daemon off;"]
    [2/2] COMMIT quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:frontend-e2e-istio
    --> 58f917250de5
    Successfully tagged quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:frontend-e2e-istio
    58f917250de5cc94325f48ef96b0bebd6c125ffb661e2ce44d85cb2ebf6b4607
    Successfully built 58f917250de5
    Successfully tagged quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:frontend-e2e-istio
    ```

1. `➜ frontend/ git:(experimental/remote-deployment) $ kind load docker-image quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:frontend-e2e-istio --name kubeflow`

    ```
    Image: "quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:frontend-e2e-istio" with ID "sha256:58f917250de5cc94325f48ef96b0bebd6c125ffb661e2ce44d85cb2ebf6b4607" not yet present on node "kubeflow-control-plane", loading...
    ```
    - ℹ️ Note we are using the `kind` cluster name of `kubeflow` as that is what we configured in prior setup
    - 💡 This command will attempt to load the image from your local image registry.

1. Simulate the `make deploy` command

    ```
    ➜ frontend/ git:(experimental/remote-deployment) $ cd manifests/kustomize/options/istio && ../../../../../backend/bin/kustomize edit set image nb-frontend=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:frontend-e2e-istio && cd ../../../../ && kubectl apply -k manifests/kustomize/options/istio
    ```
    - ⚠️ This is admittedly a bit hacky - as we are relying on the `bin/kustomize` binary from the `backend` component


    ```
    service/nb-frontend created
    deployment.apps/nb-frontend created
    destinationrule.networking.istio.io/nb-frontend created
    virtualservice.networking.istio.io/nb-frontend created
    authorizationpolicy.security.istio.io/nb-frontend created
    ```

#### frontend Validation

1. Ensure you [still have a `port-forward` to `svc/istio-ingressgateway`](#central-dashboard-validation)

1. Have the [previously generated `Bearer` token](#central-dashboard-validation) 

1. Try to hit the root URL exposed by the `frontend` through Istio

    ```
    DEX_BEARER_TOKEN='<dex token previously retrieved>'; curl -v -H "Host: example.com" -H "Authorization: Bearer $DEX_BEARER_TOKEN" http://localhost:8080/workspaces
    ```

    ```
    * Host localhost:8080 was resolved.
    * IPv6: ::1
    * IPv4: 127.0.0.1
    *   Trying [::1]:8080...
    * Connected to localhost (::1) port 8080
    > GET /workspaces HTTP/1.1
    > Host: example.com
    > User-Agent: curl/8.7.1
    > Accept: */*
    > Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IjVkNmQ4NjE0MjYyZjMwNjE5OTM1YTYxNWQwMWZiOTU2ZDE4MDEyZmEifQ.eyJpc3MiOiJodHRwOi8vZGV4LmF1dGguc3ZjLmNsdXN0ZXIubG9jYWw6NTU1Ni9kZXgiLCJzdWIiOiJDZzR4TlRnME1URTROVFkwTVRjNE5CSUZiRzlqWVd3IiwiYXVkIjoia3ViZWZsb3ctb2lkYy1hdXRoc2VydmljZSIsImV4cCI6MTc1MzM3NTMxMCwiaWF0IjoxNzUzMjg4OTEwLCJhdF9oYXNoIjoiWEdpMl9JYXo0eVAwTUJ4dTNacER0QSJ9.HZ2rBjMtWQZAo_0f5Z3z6E9YATpb5RlgKfPFkFc7dRTNZ_K4UM-iUqPz-GZz5NeQLNQrZ_j-GNecUxNfdvKHLn0bj-R3oGMza0lGd6HcyIP8txWfgROg4e4j8HrM7pnUfQmIR9n23s9cieMUv8iZT4NKXfOFUC-A0gHCGWB7nMfKEkU3ynTKWdwQU444-Kgs_6_etKeqKo5w__zrewBmHqgYt6LNstB5UneufpvQHIHf2Ub2AIZmoSXdRBqD5GkB_xLQknuQsCnmdXWE9upeCjp9F1jRS86yvs6dOIeiPKfEPWs_DUb8ruSuZDVyy4bYhLtuxbWQRHlPPC7_0ZTL6g
    > 
    * Request completely sent off
    < HTTP/1.1 200 OK
    < server: istio-envoy
    < date: Wed, 23 Jul 2025 18:39:44 GMT
    < content-type: text/html
    < content-length: 825
    < last-modified: Wed, 23 Jul 2025 18:18:33 GMT
    < etag: "68812779-339"
    < x-frame-options: SAMEORIGIN
    < x-xss-protection: 1; mode=block
    < x-content-type-options: nosniff
    < referrer-policy: no-referrer-when-downgrade
    < content-security-policy: default-src 'self' http: https: data: blob: 'unsafe-inline'
    < accept-ranges: bytes
    < x-envoy-upstream-service-time: 1
    < 
    * Connection #0 to host localhost left intact
    <!doctype html><html lang="en-US"><head><link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin><link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&display=swap" rel="stylesheet"><meta charset="utf-8"><title>Kubeflow Workspaces</title><meta content="Kubeflow Workspaces" id="appName" name="application-name"><meta content="width=device-width,initial-scale=1" name="viewport"><link href="/images/favicon.ico" rel="icon" type="image/x-icon"><base href="/"><script defer="defer" src="/main.bundle.js"></script><link href="/main.css" rel="stylesheet"></head><body><noscript>Enabling JavaScript is required to run this app.</noscript><div id="root"></div></body></html>
    ```
    - ℹ️ If you _squint really hard_ that the HTML returned, you will notice `<title>Kubeflow Workspaces</title>` - which confirms with certainty this is getting served up by the `frontend`

# Next Steps

At this point - your system has the following components all running within your `kind` cluster.
- `controller`
    - _within `kind` cluster_
- `backend`
    - _within `kind` cluster_
    - exposes `VirtualService` for routing
    - expects a `Bearer` token that can be authenticated by `dex`
- `frontend`
    - _within `kind` cluster_
    - exposes `VirtualService` for routing
    - expects a `Bearer` token that can be authenticated by `dex`

A more complete view of the cluster looks like this:

`$ kubectl get all -A`
```
NAMESPACE                     NAME                                                           READY   STATUS    RESTARTS      AGE
auth                          pod/dex-69d99dd89b-2m9bz                                       1/1     Running   0             5h21m
cert-manager                  pod/cert-manager-5f864bbfd-b8rfx                               1/1     Running   12 (8h ago)   2d2h
cert-manager                  pod/cert-manager-cainjector-589dc747b5-mfd4d                   1/1     Running   0             2d2h
cert-manager                  pod/cert-manager-webhook-5987c7ff58-kqzmc                      1/1     Running   0             2d2h
istio-system                  pod/istio-ingressgateway-547db5c8dd-ls5ks                      1/1     Running   0             2d1h
istio-system                  pod/istiod-5fbdbdb45-2dbs5                                     1/1     Running   0             2d1h
kube-system                   pod/coredns-668d6bf9bc-4xtvv                                   1/1     Running   0             2d2h
kube-system                   pod/coredns-668d6bf9bc-hzj8x                                   1/1     Running   0             2d2h
kube-system                   pod/etcd-kubeflow-control-plane                                1/1     Running   0             2d2h
kube-system                   pod/istio-cni-node-s77x2                                       1/1     Running   0             2d1h
kube-system                   pod/kindnet-bv4sh                                              1/1     Running   0             2d2h
kube-system                   pod/kube-apiserver-kubeflow-control-plane                      1/1     Running   0             2d2h
kube-system                   pod/kube-controller-manager-kubeflow-control-plane             1/1     Running   0             2d2h
kube-system                   pod/kube-proxy-7jvst                                           1/1     Running   0             2d2h
kube-system                   pod/kube-scheduler-kubeflow-control-plane                      1/1     Running   0             2d2h
kubeflow                      pod/centraldashboard-fbc56f468-lc9kk                           2/2     Running   0             2d1h
local-path-storage            pod/local-path-provisioner-58cc7856b6-5rt6w                    1/1     Running   0             2d2h
oauth2-proxy                  pod/oauth2-proxy-649b9846d8-rfjn2                              1/1     Running   0             2d1h
oauth2-proxy                  pod/oauth2-proxy-649b9846d8-s4rr6                              1/1     Running   0             2d1h
workspace-controller-system   pod/nb-backend-5c78bb969b-9c8b4                                1/1     Running   0             46h
workspace-controller-system   pod/nb-frontend-9dc6d4575-lsjdd                                1/1     Running   0             14m
workspace-controller-system   pod/workspace-controller-controller-manager-69c7b8889c-kj984   1/1     Running   0             46h

NAMESPACE                     NAME                                                              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)                                 AGE
auth                          service/dex                                                       ClusterIP   10.96.15.42     <none>        5556/TCP                                23h
cert-manager                  service/cert-manager                                              ClusterIP   10.96.236.191   <none>        9402/TCP                                2d2h
cert-manager                  service/cert-manager-cainjector                                   ClusterIP   10.96.56.77     <none>        9402/TCP                                2d2h
cert-manager                  service/cert-manager-webhook                                      ClusterIP   10.96.239.39    <none>        443/TCP,9402/TCP                        2d2h
default                       service/kubernetes                                                ClusterIP   10.96.0.1       <none>        443/TCP                                 2d2h
istio-system                  service/istio-ingressgateway                                      ClusterIP   10.96.85.191    <none>        15021/TCP,80/TCP,443/TCP                2d1h
istio-system                  service/istiod                                                    ClusterIP   10.96.222.150   <none>        15010/TCP,15012/TCP,443/TCP,15014/TCP   2d1h
kube-system                   service/kube-dns                                                  ClusterIP   10.96.0.10      <none>        53/UDP,53/TCP,9153/TCP                  2d2h
kubeflow                      service/centraldashboard                                          ClusterIP   10.96.113.115   <none>        80/TCP                                  2d1h
oauth2-proxy                  service/oauth2-proxy                                              ClusterIP   10.96.117.252   <none>        80/TCP                                  2d1h
workspace-controller-system   service/nb-backend                                                ClusterIP   10.96.227.54    <none>        4000/TCP                                46h
workspace-controller-system   service/nb-frontend                                               ClusterIP   10.96.176.100   <none>        8080/TCP                                14m
workspace-controller-system   service/workspace-controller-controller-manager-metrics-service   ClusterIP   10.96.229.128   <none>        8080/TCP                                46h
workspace-controller-system   service/workspace-controller-webhook-service                      ClusterIP   10.96.143.134   <none>        443/TCP                                 46h

NAMESPACE     NAME                            DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
kube-system   daemonset.apps/istio-cni-node   1         1         1       1            1           kubernetes.io/os=linux   2d1h
kube-system   daemonset.apps/kindnet          1         1         1       1            1           kubernetes.io/os=linux   2d2h
kube-system   daemonset.apps/kube-proxy       1         1         1       1            1           kubernetes.io/os=linux   2d2h

NAMESPACE                     NAME                                                      READY   UP-TO-DATE   AVAILABLE   AGE
auth                          deployment.apps/dex                                       1/1     1            1           23h
cert-manager                  deployment.apps/cert-manager                              1/1     1            1           2d2h
cert-manager                  deployment.apps/cert-manager-cainjector                   1/1     1            1           2d2h
cert-manager                  deployment.apps/cert-manager-webhook                      1/1     1            1           2d2h
istio-system                  deployment.apps/istio-ingressgateway                      1/1     1            1           2d1h
istio-system                  deployment.apps/istiod                                    1/1     1            1           2d1h
kube-system                   deployment.apps/coredns                                   2/2     2            2           2d2h
kubeflow                      deployment.apps/centraldashboard                          1/1     1            1           2d1h
local-path-storage            deployment.apps/local-path-provisioner                    1/1     1            1           2d2h
oauth2-proxy                  deployment.apps/oauth2-proxy                              2/2     2            2           2d1h
workspace-controller-system   deployment.apps/nb-backend                                1/1     1            1           46h
workspace-controller-system   deployment.apps/nb-frontend                               1/1     1            1           14m
workspace-controller-system   deployment.apps/workspace-controller-controller-manager   1/1     1            1           46h

NAMESPACE                     NAME                                                                 DESIRED   CURRENT   READY   AGE
auth                          replicaset.apps/dex-69d99dd89b                                       1         1         1       5h21m
cert-manager                  replicaset.apps/cert-manager-5f864bbfd                               1         1         1       2d2h
cert-manager                  replicaset.apps/cert-manager-cainjector-589dc747b5                   1         1         1       2d2h
cert-manager                  replicaset.apps/cert-manager-webhook-5987c7ff58                      1         1         1       2d2h
istio-system                  replicaset.apps/istio-ingressgateway-547db5c8dd                      1         1         1       2d1h
istio-system                  replicaset.apps/istiod-5fbdbdb45                                     1         1         1       2d1h
kube-system                   replicaset.apps/coredns-668d6bf9bc                                   2         2         2       2d2h
kubeflow                      replicaset.apps/centraldashboard-fbc56f468                           1         1         1       2d1h
local-path-storage            replicaset.apps/local-path-provisioner-58cc7856b6                    1         1         1       2d2h
oauth2-proxy                  replicaset.apps/oauth2-proxy-649b9846d8                              2         2         2       2d1h
workspace-controller-system   replicaset.apps/nb-backend-5c78bb969b                                1         1         1       46h
workspace-controller-system   replicaset.apps/nb-frontend-9dc6d4575                                1         1         1       14m
workspace-controller-system   replicaset.apps/workspace-controller-controller-manager-69c7b8889c   1         1         1       46h

NAMESPACE      NAME                                                       REFERENCE                         TARGETS              MINPODS   MAXPODS   REPLICAS   AGE
istio-system   horizontalpodautoscaler.autoscaling/istio-ingressgateway   Deployment/istio-ingressgateway   cpu: <unknown>/80%   1         5         1          2d1h
istio-system   horizontalpodautoscaler.autoscaling/istiod                 Deployment/istiod                 cpu: <unknown>/80%   1         5         1          2d1h
```

⚠️ It is important to note that we have **NOT** actually onboarded into the Kubeflow Central Dashboard UI.  I will leave that as an _exercise for others_ 😈 
- https://www.kubeflow.org/docs/components/central-dash/customize/