As you see, we currently have many types of chaos such as IoChaos, NetworkChaos, PodChaos .etc. This guide aims to introduce the way to add new chaos type for chaos-mesh, which includes setting up the development environment and adding a hello-world chaos type.

## Setting Up The Development Environment
### Requirements
You should have these components installed in your system:
- golang (>= v1.13), if your golang version < v1.13, you can use golang version manager such as [gvm](https://github.com/moovweb/gvm) to switch to a newer one.
- [yarn](https://yarnpkg.com/lang/en/) and [nodejs](https://nodejs.org/en/): for chaos-dashboard
- docker
- [kind](https://github.com/kubernetes-sigs/kind)

### Step By Step
Firstly, clone the repo
```
git clone https://github.com/pingcap/chaos-mesh.git
cd chaos-mesh
```
Then, install [kubebuilder](https://github.com/kubernetes-sigs/kubebuilder) and [kustomize](https://github.com/kubernetes-sigs/kustomize)
```
make install-kubebuilder
make install-kustomize
```
After this, you should add kubebuilder and kustomize to your PATH environment:
```
export PATH=${PATH}:/usr/local/kubebuilder/bin
```
Then we can test the toolchain
```
make
```
It should work. But it's not enough yet, we need to set up a local Kubernetes cluster, which needs [kind](https://github.com/kubernetes-sigs/kind)
```
curl -Lo ./kind "https://github.com/kubernetes-sigs/kind/releases/download/v0.7.0/kind-$(uname)-amd64"
chmod +x ./kind
mv kind /usr/local/bin/
```
In addition to kind, you also need helm
```
curl -Lo helm.tar.gz https://get.helm.sh/helm-v2.15.1-linux-amd64.tar.gz
tar xvf helm.tar.gz
mv linux-amd64/helm /usr/local/bin/
```
Then we can set up the k8s cluster with the script
```
hack/kind-cluster-build.sh
```
Now we have our environment done!

## Develop A HelloWorldChaos
After preparing the development environment, let's develop a new type of chaos, HelloWorldChaos, which only print a "hello world" message to log.