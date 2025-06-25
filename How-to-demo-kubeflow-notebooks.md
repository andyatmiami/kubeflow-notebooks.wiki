⚠️ As of Monday, June 25th, 2025 - the following PR is not yet merged to `notebooks-v2` branch in `kubeflow/notebooks`
- https://github.com/kubeflow/notebooks/pull/220

This guide assumes the developer is working without the benefit of `Tilt` (which can/will greatly simplify the setup).

ℹ️ This guide is is representative of the steps I took to get up and running.  Important to note that I run on MacOS.

# Setup

As outlined in [Development.md](https://github.com/kubeflow/notebooks/blob/7879d29eb332bcfb715aa390da50517819b8b69b/workspaces/controller/DEVELOPMENT.md) - the following applications need installed on your workstation.

## Verify applications that should already be installed

- `go`

    ```
    ➜ ~/ $ go version
    go version go1.23.2 darwin/arm64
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
    go install sigs.k8s.io/kind@v0.27.0
    
    export PATH=$PATH:$(go env GOPATH)/bin

    kind version
    ```

## Prep various code branches

⚠️ Given the slow rate at which pull requests are getting merged, demo'ing a feature generally involves running various "components" of _Kubeflow Notebooks 2.0_ on different branches.  This guide will assume each "component" below will be ran from a distinct branch:
- `controller`
    - will use `notebooks-v2` branch for the sake of this guide
- `backend`
    - will use `[#278](https://github.com/asaadbalum/notebooks/tree/%23278)` branch for the sake of this guide
        - ℹ️ Note this branch is from a developer's fork of an unmerged PR
- `frontend`
    - will use `[notebooks-v2-workspace-kind-creation-podconfig](https://github.com/thaorell/kubeflow-notebooks/tree/notebooks-v2-workspace-kind-creation-podconfig)` branch for the sake of this guide
        - ℹ️ Note this branch is from a developer's fork of an unmerged PR

# `kind` Cluster Configuration

## Create cluster

`➜ ~/ $ KIND_EXPERIMENTAL_PROVIDER=podman kind create cluster`

```
using podman due to KIND_EXPERIMENTAL_PROVIDER
enabling experimental podman provider
Creating cluster "kind" ...
 ✓ Ensuring node image (kindest/node:v1.32.2) 🖼 
 ✓ Preparing nodes 📦  
 ✓ Writing configuration 📜 
 ✓ Starting control-plane 🕹️ 
 ✓ Installing CNI 🔌 
 ✓ Installing StorageClass 💾 
Set kubectl context to "kind-kind"
You can now use your cluster with:

kubectl cluster-info --context kind-kind

Not sure what to do next? 😅  Check out https://kind.sigs.k8s.io/docs/user/quick-start/
```

`➜ ~/ $ kubectl cluster-info`
```
Kubernetes control plane is running at https://127.0.0.1:61205
CoreDNS is running at https://127.0.0.1:61205/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

To further debug and diagnose cluster problems, use 'kubectl cluster-info dump'.
```

`➜ ~/ $ kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.17.0/cert-manager.yaml`
```
namespace/cert-manager created
customresourcedefinition.apiextensions.k8s.io/certificaterequests.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/certificates.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/challenges.acme.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/clusterissuers.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/issuers.cert-manager.io created
customresourcedefinition.apiextensions.k8s.io/orders.acme.cert-manager.io created
serviceaccount/cert-manager-cainjector created
serviceaccount/cert-manager created
serviceaccount/cert-manager-webhook created
clusterrole.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrole.rbac.authorization.k8s.io/cert-manager-cluster-view created
clusterrole.rbac.authorization.k8s.io/cert-manager-view created
clusterrole.rbac.authorization.k8s.io/cert-manager-edit created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrole.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrole.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-cainjector created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-issuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-clusterissuers created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificates created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-orders created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-challenges created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-ingress-shim created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-approve:cert-manager-io created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-controller-certificatesigningrequests created
clusterrolebinding.rbac.authorization.k8s.io/cert-manager-webhook:subjectaccessreviews created
role.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
role.rbac.authorization.k8s.io/cert-manager:leaderelection created
role.rbac.authorization.k8s.io/cert-manager-tokenrequest created
role.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
rolebinding.rbac.authorization.k8s.io/cert-manager-cainjector:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager:leaderelection created
rolebinding.rbac.authorization.k8s.io/cert-manager-cert-manager-tokenrequest created
rolebinding.rbac.authorization.k8s.io/cert-manager-webhook:dynamic-serving created
service/cert-manager-cainjector created
service/cert-manager created
service/cert-manager-webhook created
deployment.apps/cert-manager-cainjector created
deployment.apps/cert-manager created
deployment.apps/cert-manager-webhook created
mutatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
validatingwebhookconfiguration.admissionregistration.k8s.io/cert-manager-webhook created
```

`➜ ~/ $ kubectl get all -A`
```
NAMESPACE            NAME                                             READY   STATUS    RESTARTS   AGE
cert-manager         pod/cert-manager-7979fbf6b6-ntn9v                1/1     Running   0          35s
cert-manager         pod/cert-manager-cainjector-68b64d44c7-q9w9m     1/1     Running   0          35s
cert-manager         pod/cert-manager-webhook-ff897cd5d-9wlqb         1/1     Running   0          35s
kube-system          pod/coredns-668d6bf9bc-cxgxz                     1/1     Running   0          2m56s
kube-system          pod/coredns-668d6bf9bc-xk85m                     1/1     Running   0          2m56s
kube-system          pod/etcd-kind-control-plane                      1/1     Running   0          3m3s
kube-system          pod/kindnet-2pjhj                                1/1     Running   0          2m56s
kube-system          pod/kube-apiserver-kind-control-plane            1/1     Running   0          3m3s
kube-system          pod/kube-controller-manager-kind-control-plane   1/1     Running   0          3m2s
kube-system          pod/kube-proxy-7vt45                             1/1     Running   0          2m56s
kube-system          pod/kube-scheduler-kind-control-plane            1/1     Running   0          3m2s
local-path-storage   pod/local-path-provisioner-7dc846544d-hfskp      1/1     Running   0          2m56s

NAMESPACE      NAME                              TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)                  AGE
cert-manager   service/cert-manager              ClusterIP   10.96.92.122   <none>        9402/TCP                 35s
cert-manager   service/cert-manager-cainjector   ClusterIP   10.96.229.95   <none>        9402/TCP                 35s
cert-manager   service/cert-manager-webhook      ClusterIP   10.96.50.232   <none>        443/TCP,9402/TCP         35s
default        service/kubernetes                ClusterIP   10.96.0.1      <none>        443/TCP                  3m4s
kube-system    service/kube-dns                  ClusterIP   10.96.0.10     <none>        53/UDP,53/TCP,9153/TCP   3m3s

NAMESPACE     NAME                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR            AGE
kube-system   daemonset.apps/kindnet      1         1         1       1            1           kubernetes.io/os=linux   3m1s
kube-system   daemonset.apps/kube-proxy   1         1         1       1            1           kubernetes.io/os=linux   3m3s

NAMESPACE            NAME                                      READY   UP-TO-DATE   AVAILABLE   AGE
cert-manager         deployment.apps/cert-manager              1/1     1            1           35s
cert-manager         deployment.apps/cert-manager-cainjector   1/1     1            1           35s
cert-manager         deployment.apps/cert-manager-webhook      1/1     1            1           35s
kube-system          deployment.apps/coredns                   2/2     2            2           3m3s
local-path-storage   deployment.apps/local-path-provisioner    1/1     1            1           3m

NAMESPACE            NAME                                                 DESIRED   CURRENT   READY   AGE
cert-manager         replicaset.apps/cert-manager-7979fbf6b6              1         1         1       35s
cert-manager         replicaset.apps/cert-manager-cainjector-68b64d44c7   1         1         1       35s
cert-manager         replicaset.apps/cert-manager-webhook-ff897cd5d       1         1         1       35s
kube-system          replicaset.apps/coredns-668d6bf9bc                   2         2         2       2m56s
local-path-storage   replicaset.apps/local-path-provisioner-7dc846544d    1         1         1       2m56s
```

# `notebooks-v2` Development

## Controller

ℹ️ [Source of Truth](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/controller/README.md)
- ⚠️ The following content contains workarounds to error(s) present by following aforementioned `README.md`

`➜ kubeflow-notebooks/ git:(al-pragliola-tilt-integration) $ git status`
```
On branch al-pragliola-tilt-integration
Your branch is up to date with 'al-pragliola/al-pragliola-tilt-integration'.

nothing to commit, working tree clean
```

`➜ kubeflow-notebooks/ git:(al-pragliola-tilt-integration) $ cd workspaces/controller/; ls`
```
api		cmd		DEVELOPMENT.md	Dockerfile	go.sum		internal	PROJECT		test
bin		config		devenv		go.mod		hack		Makefile	README.md	tilt.dockerfile
```

### Applying manifests

`➜ controller/ git:(al-pragliola-tilt-integration) $ gmake`
```
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/controller-gen rbac:roleName=manager-role crd webhook paths="./..." output:crd:artifacts:config=config/crd/bases
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/controller-gen object:headerFile="hack/boilerplate.go.txt" paths="./..."
go fmt ./...
go vet ./...
go build -o bin/manager cmd/main.go
```

`➜ controller/ git:(al-pragliola-tilt-integration) $ gmake install`
```
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/controller-gen rbac:roleName=manager-role crd webhook paths="./..." output:crd:artifacts:config=config/crd/bases
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/bin/kustomize build config/crd | kubectl apply -f -
customresourcedefinition.apiextensions.k8s.io/workspacekinds.kubeflow.org created
customresourcedefinition.apiextensions.k8s.io/workspaces.kubeflow.org created
```

`➜ controller/ git:(al-pragliola-tilt-integration) $ DOCKER_BUILDKIT=0 gmake -C devenv tilt-up`
```
gmake: Entering directory '/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/devenv'
test -s /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/devenv/bin/tilt || curl -fsSL https://github.com/tilt-dev/tilt/releases/download/v0.33.22/tilt.0.33.22.mac.arm64.tar.gz | tar -xz -C /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/devenv/bin tilt
test -s /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/devenv/bin/cmctl || curl -fsSL https://github.com/cert-manager/cmctl/releases/download/v2.1.1/cmctl_darwin_arm64.tar.gz | tar -xz -C /Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/devenv/bin cmctl
Verifying cert-manager installation...
cert-manager is installed and ready.
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/controller/devenv/bin/tilt up
Tilt started on http://localhost:10350/
v0.33.22, built 2025-01-03

(space) to open the browser
(s) to stream logs (--stream=true)
(t) to open legacy terminal mode (--legacy=true)
(ctrl-c) to exit
```

![image](https://github.com/user-attachments/assets/3343c28f-7c6b-47f2-92fc-e99fa94a9e71)

⚠️ Applying (and/or deleting) the `config/samples` custom resources has some issues
- See: https://cloud-native.slack.com/archives/C073W562HFY/p1745865743510319

For now - most reliable to simply apply the `workspacekind` + `workspace` manifests individually (as no `kustomize` transformations are leveraged)

`➜ controller/ git:(al-pragliola-tilt-integration) $ bin/kustomize build config/samples/common | kubectl apply -f -`
```
serviceaccount/default-editor created
persistentvolumeclaim/workspace-data-pvc created
persistentvolumeclaim/workspace-home-pvc created
```

`➜ controller/ git:(al-pragliola-tilt-integration) $ kubectl apply -f config/samples/jupyterlab_v1beta1_workspacekind.yaml`
```
workspacekind.kubeflow.org/jupyterlab created
```

`➜ controller/ git:(al-pragliola-tilt-integration) $ kubectl apply -f config/samples/jupyterlab_v1beta1_workspace.yaml`
```
workspace.kubeflow.org/jupyterlab-workspace created
```



### Deleting manifests

⚠️ Applying (and/or deleting) the `config/samples` custom resources has some issues
- See: https://cloud-native.slack.com/archives/C073W562HFY/p1745865743510319

For now - most reliable to simply delete the `workspace` + `workspacekind` manifests individually (as no `kustomize` transformations are leveraged) - in the opposite order in which they were created.

`➜ controller/ git:(al-pragliola-tilt-integration) $ kubectl delete -f config/samples/jupyterlab_v1beta1_workspace.yaml`
```
workspace.kubeflow.org "jupyterlab-workspace" deleted
```

`➜ controller/ git:(al-pragliola-tilt-integration) $ kubectl delete -f config/samples/jupyterlab_v1beta1_workspacekind.yaml`
```
workspacekind.kubeflow.org "jupyterlab" deleted
```

`➜ controller/ git:(al-pragliola-tilt-integration) $ bin/kustomize build config/samples/common | kubectl delete -f -`
```
serviceaccount "default-editor" deleted
persistentvolumeclaim "workspace-data-pvc" deleted
persistentvolumeclaim "workspace-home-pvc" deleted
```

## Backend
ℹ️ [Source of Truth](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/backend/README.md)


`➜ kubeflow-notebooks/ git:(al-pragliola-tilt-integration) $ cd workspaces/backend; ls`
```
api		cmd		Dockerfile	go.mod		go.sum		internal	Makefile	openapi		README.md
```

`➜ backend/ git:(al-pragliola-tilt-integration) $ gmake build`
```
go fmt ./...
go vet ./...
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/swag fmt -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/swag init --parseDependency -q -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi --output openapi
go build -o bin/backend cmd/main.go
```

`➜ backend/ git:(al-pragliola-tilt-integration) $ gmake run`
```
go fmt ./...
go vet ./...
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/swag fmt -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi
/Users/astonebe/Development/Code/GitHub/kubeflow-notebooks/workspaces/backend/bin/swag init --parseDependency -q -g main.go -d cmd,api,internal/auth,internal/config,internal/helper,internal/models/health_check,internal/models/namespaces,internal/models/workspacekinds,internal/models/workspaces,internal/repositories,internal/repositories/health_check,internal/repositories/namespaces,internal/repositories/workspacekinds,internal/repositories/workspaces,internal/server,openapi --output openapi
go run ./cmd/main.go --port=4000
time=2025-04-28T15:43:18.474-04:00 level=INFO msg="starting manager"
time=2025-04-28T15:43:18.474-04:00 level=INFO msg="starting server" addr=:4000
```

`➜ ~/ $ curl -i localhost:4000/api/v1/workspaces`
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Content-Type: application/json
Date: Mon, 28 Apr 2025 19:49:22 GMT
Content-Length: 1803

{
	"data": [
		{
			"name": "jupyterlab-workspace",
			"namespace": "default",
			"workspaceKind": {
				"name": "jupyterlab",
				"missing": false,
				"icon": {
					"url": "/workspaces/backend/api/v1/workspacekinds/jupyterlab/assets/icon"
				},
				"logo": {
					"url": "/workspaces/backend/api/v1/workspacekinds/jupyterlab/assets/logo"
				}
			},
			"deferUpdates": false,
			"paused": false,
			"pausedTime": 0,
			"pendingRestart": false,
			"state": "Running",
			"stateMessage": "Workspace is running",
			"podTemplate": {
				"podMetadata": {
					"labels": {},
					"annotations": {}
				},
				"volumes": {
					"home": {
						"pvcName": "workspace-home-pvc",
						"mountPath": "/home/jovyan",
						"readOnly": false
					},
					"data": [
						{
							"pvcName": "workspace-data-pvc",
							"mountPath": "/data/my-data",
							"readOnly": false
						}
					]
				},
				"options": {
					"imageConfig": {
						"current": {
							"id": "jupyterlab_scipy_190",
							"displayName": "jupyter-scipy:v1.9.0",
							"description": "JupyterLab, with SciPy Packages",
							"labels": [
								{
									"key": "python_version",
									"value": "3.11"
								}
							]
						}
					},
					"podConfig": {
						"current": {
							"id": "tiny_cpu",
							"displayName": "Tiny CPU",
							"description": "Pod with 0.1 CPU, 128 Mb RAM",
							"labels": [
								{
									"key": "cpu",
									"value": "100m"
								},
								{
									"key": "memory",
									"value": "128Mi"
								}
							]
						}
					}
				}
			},
			"activity": {
				"lastActivity": 0,
				"lastUpdate": 0
			},
			"services": [
				{
					"httpService": {
						"displayName": "JupyterLab",
						"httpPath": "/workspace/default/jupyterlab-workspace/jupyterlab/"
					}
				}
			]
		}
	]
}
```

ℹ️ For anyone familiar with [Bruno](https://www.usebruno.com) - here is a very simply Bruno Collection that exposes all currently supported APIs:
- [Kubeflow Notebooks 2.0.json](https://github.com/user-attachments/files/19948572/Kubeflow.Notebooks.2.0.json)


## Frontend

ℹ️ [Source of Truth](https://github.com/kubeflow/notebooks/blob/notebooks-v2/workspaces/frontend/README.md)

`➜ kubeflow-notebooks/ git:(al-pragliola-tilt-integration) $ cd workspaces/frontend; ls`
```
__mocks__		jest.config.js		package-lock.json	README.md		tsconfig.json
config			OWNERS			package.json		src
```

`➜ frontend/ git:(al-pragliola-tilt-integration) $ node -v`
```
v22.14.0
```
- make sure to abide by [version specified in package.json](https://github.com/kubeflow/notebooks/blob/6123650b86df1ab8fe1fa5ba55b2e7b103d083fd/workspaces/frontend/package.json#L10)

`➜ frontend/ git:(al-pragliola-tilt-integration) $ npm install`
```
npm warn deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported
npm warn deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported
npm warn deprecated rimraf@3.0.2: Rimraf versions prior to v4 are no longer supported

added 1715 packages, and audited 1716 packages in 15s

286 packages are looking for funding
  run `npm fund` for details

1 moderate severity vulnerability

To address all issues, run:
  npm audit fix

Run `npm audit` for details.
```

`➜ frontend/ git:(al-pragliola-tilt-integration) $ npm run start:dev`
```

> kubeflow-workspaces-frontend@0.0.1 start:dev
> webpack serve --hot --color --config ./config/webpack.dev.js
...
<i> [webpack-dev-server] Loopback: http://localhost:9000/, http://[::1]:9000/
...
Type-checking in progress...
No errors found.
```

![image](https://github.com/user-attachments/assets/4ace732c-5717-4d5c-ba40-f163ab34fea4)
