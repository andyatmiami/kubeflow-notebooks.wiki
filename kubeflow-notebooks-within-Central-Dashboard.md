⚠️ As of Monday, June 25th, 2025 - the following PRs are not yet merged to `notebooks-v2` branch in `kubeflow/notebooks`
- https://github.com/kubeflow/notebooks/pull/220
- https://github.com/kubeflow/notebooks/pull/394
- https://github.com/kubeflow/notebooks/pull/455
- https://github.com/kubeflow/notebooks/pull/487

To reduce complexity of folks trying to follow this guide - I have created a branch for testing purposes here:
- https://github.com/andyatmiami/kubeflow-notebooks/tree/experimental/remote-deployment
    - This branch cherry picks commits from the following PRS:
        - https://github.com/kubeflow/notebooks/pull/394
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

#### Validation

1. `➜ kubeflow-manifests/ git:(master) $ kubectl port-forward svc/centraldashboard -n kubeflow 8080:80`

    ```
    Forwarding from 127.0.0.1:8080 -> 8082
    Forwarding from [::1]:8080 -> 8082
    ...
    ```
    - ℹ️ This command will not exit

2. With the `port-forward` active - you should be able to access the Central Dashboard from your web browser:
    - http://localhost:8080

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

1. `➜ backend/ git:(experimental/remote-deployment) $ gmake deploy IMG=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio`

    ```
    cd manifests/kustomize/base && /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/kustomize edit set image nb-backend=quay.io/rh-ee-astonebe/kubeflow-notebooks-v2:backend-e2e-istio
    /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/kustomize build manifests/kustomize/base | kubectl apply -f -
    serviceaccount/nb-backend created
    clusterrole.rbac.authorization.k8s.io/nb-backend-clusterrole created
    clusterrolebinding.rbac.authorization.k8s.io/nb-backend-clusterrolebinding created
    service/nb-backend created
    deployment.apps/nb-backend created
    ```

1. `➜ backend/ git:(experimental/remote-deployment) $ kubectl apply -k manifests/kustomize/options/istio/`

    ```
    destinationrule.networking.istio.io/nb-backend created
    virtualservice.networking.istio.io/nb-backend created
    authorizationpolicy.security.istio.io/nb-backend created
    ```

⚠️ ⚠️ ⚠️  BELOW STILL WIP ⚠️ ⚠️ ⚠️
***



# Building and Running Kubeflow Notebooks 2.0 Components


## Backend

⚠️ This will result in a process that stays running in your terminal (unless/until it aborts and/or you explicitly kill it).  It is a good idea to have a dedicated terminal session open and "reserved".  In MacOS - I will typically add a custom "Title" to the terminal to stay organized.



1. `➜ backend/ git:((HEAD detached at asaad/#278)) $ gmake run`
    ```
    go fmt ./...
    go vet ./...
    /Users/astonebe/Development/Code/GitHub/Demo/backend-demo/workspaces/backend/bin/swag fmt -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi
    /Users/astonebe/Development/Code/GitHub/Demo/backend-demo/workspaces/backend/bin/swag init --parseDependency -q -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi --output openapi
    go run ./cmd/main.go --port=4000
    time=2025-06-25T15:36:36.531-04:00 level=INFO msg="starting manager"
    time=2025-06-25T15:36:36.532-04:00 level=INFO msg="starting server" addr=:4000
    ```
    - 💡 This command does not terminate

As a quick "sanity check" that things are working as expected - you can navigate to the following URL in your browser:
- http://localhost:4000/api/v1/swagger/index.html

You should expect to see a Swagger UI as below:

![image](https://github.com/user-attachments/assets/9ce33417-44f8-4901-85dc-132d0c9e3f8a)

💡 If the page loads... 🎉 **CONGRATULATIONS** 🎉 The `backend` setup is complete.

## Frontend

⚠️ This will result in a process that stays running in your terminal (unless/until it aborts and/or you explicitly kill it).  It is a good idea to have a dedicated terminal session open and "reserved".  In MacOS - I will typically add a custom "Title" to the terminal to stay organized.

1. `➜ ~/ $ cd ${HOME}/Development/Code/GitHub/Demo/frontend-demo`

1. `➜ frontend-demo/ git:((HEAD detached at charles/notebooks-v2-workspace-kind-creation-podconfig)) $ cd workspaces/frontend`

1. `➜ frontend/ git:((HEAD detached at charles/notebooks-v2-workspace-kind-creation-podconfig)) $ npm ci`

    ```
    npm warn deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported
    npm warn deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported
    npm warn deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported
    
    > kubeflow-workspaces-frontend@0.0.1 prepare
    > cd ../../ && husky workspaces/frontend/.husky
    
    
    added 1733 packages, and audited 1734 packages in 15s
    
    302 packages are looking for funding
      run `npm fund` for details
    
    found 0 vulnerabilities
    npm notice
    npm notice New major version of npm available! 10.9.2 -> 11.4.2
    npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.4.2
    npm notice To update run: npm install -g npm@11.4.2
    npm notice
    ```

1. `➜ frontend/ git:((HEAD detached at charles/notebooks-v2-workspace-kind-creation-podconfig)) $ npm run start:dev`

    ```
    > kubeflow-workspaces-frontend@0.0.1 start:dev
    > cross-env STYLE_THEME=$npm_config_theme webpack serve --hot --color --config ./config/webpack.dev.js
    
    <i> [webpack-dev-server] [HPM] Proxy created: /api  -> [object Object]
    <i> [webpack-dev-server] Project is running at:
    <i> [webpack-dev-server] Loopback: http://localhost:9000/, http://[::1]:9000/
    <i> [webpack-dev-server] Content not from webpack is served from '/Users/astonebe/Development/Code/GitHub/Demo/frontend-demo/workspaces/frontend/dist' directory
    <i> [webpack-dev-server] 404s will fallback to '/index.html'
    assets by chunk 246 KiB (auxiliary name: main)
      assets by info 10.8 KiB [immutable]
        asset 454169a89905b187b95d6f8145c7e223.svg 10.3 KiB [emitted] [immutable] [from: src/images/logo-dark-theme.svg] (auxiliary name: main)
        asset f34ddd94cdef8b7307bd.woff2 78 bytes [emitted] [immutable] [from: node_modules/@patternfly/react-core/dist/styles/assets/fonts/RedHatDisplay/RedHatDisplayVF-Italic.woff2] (auxiliary name: main)
        + 6 assets
      assets by path fonts/*.woff2 236 KiB
        asset fonts/RedHatDisplayVF-Italic.woff2 40.6 KiB [emitted] [from: node_modules/@patternfly/react-core/dist/styles/assets/fonts/RedHatDisplay/RedHatDisplayVF-Italic.woff2] (auxiliary name: main)
        asset fonts/RedHatTextVF-Italic.woff2 40.2 KiB [emitted] [from: node_modules/@patternfly/react-core/dist/styles/assets/fonts/RedHatText/RedHatTextVF-Italic.woff2] (auxiliary name: main)
        + 5 assets
    assets by path images/ 21.7 KiB
      asset images/logo-dark-theme.svg 10.3 KiB [emitted] [from: src/images/logo-dark-theme.svg] [copied]
      asset images/logo.svg 10.3 KiB [emitted] [from: src/images/logo.svg] [copied]
      asset images/favicon.ico 1.12 KiB [emitted] [from: src/images/favicon.ico] [copied]
    asset main.bundle.js 19 MiB [emitted] (name: main)
    asset index.html 819 bytes [emitted]
    orphan modules 7.48 MiB [orphan] 8040 modules
    runtime modules 27.8 KiB 15 modules
    cacheable modules 6.22 MiB (javascript) 503 bytes (asset)
      modules by path ./node_modules/ 5.84 MiB (javascript) 503 bytes (asset) 888 modules
      modules by path ./src/ 393 KiB
        modules by path ./src/app/ 260 KiB 91 modules
        modules by path ./src/shared/ 133 KiB
          modules by path ./src/shared/components/*.tsx 16.9 KiB 5 modules
          modules by path ./src/shared/api/*.ts 10.8 KiB 5 modules
          modules by path ./src/shared/utilities/*.ts 14.1 KiB 4 modules
          modules by path ./src/shared/mock/*.ts 21.4 KiB 3 modules
          modules by path ./src/shared/style/*.scss 69.4 KiB 2 modules
        ./src/index.tsx 545 bytes [built] [code generated]
        ./src/images/logo-dark-theme.svg 80 bytes [built] [code generated]
      data:image/svg+xml,%3Csvg xmlns=%27.. 324 bytes [built] [code generated]
    webpack 5.95.0 compiled successfully in 4627 ms
    Type-checking in progress...
    No errors found.
    ```
    - 💡 This command does not terminate

As a quick "sanity check" that things are working as expected - you can navigate to the following URL in your browser:
- http://localhost:9000/

You should expect to see a Kubeflow Notebooks 2.0 landing screen as below:

![image](https://github.com/user-attachments/assets/39a374fe-1a7c-4747-a87a-3bde57ad2908)

💡 If the page loads... 🎉 **CONGRATULATIONS** 🎉 The `frontend` setup is complete.

# Next Steps

At this point - your system has the following components all running on your machine.
- `controller`
    - _within `kind` cluster_
- `backend`
    - _in a terminal session_
- `frontend`
    - _in a terminal session_

⚠️ It is important to note that we have **NOT** created any actual Kubeflow Notebooks 2.0 custom resources.  I will leave that as an _exercise for the reader_ 😈 
- [Sample WorkspaceKind](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/controller/config/samples/jupyterlab_v1beta1_workspacekind.yaml)
- [Sample Workspace](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/controller/config/samples/jupyterlab_v1beta1_workspace.yaml)