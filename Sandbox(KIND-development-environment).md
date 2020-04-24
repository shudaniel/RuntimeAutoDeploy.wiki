The main aim of the project is to automate the deployment of a Kubernetes(k8s) cluster. We plan on using Cluster API for this purpose. In order to extensively test the pipeline which will be developed using Cluster API, we will use a local k8s cluster as our sandbox. 

KinD(Kubernetes in Docker) is a tool for running local Kubernetes clusters using Docker "nodes". 

* Install kind  

using brew
```
brew install kind
```
using go get
```
GO11MODULE="on" go get sigs.k8s.io/kind@0.7.0
```
* Create new cluster 
```
kind create cluster --name=RAD_node
```
Output: 
```
Creating cluster "RAD_node" ...
 ✓ Ensuring node image (kindest/node:v1.17.0) 🖼
 ✓ Preparing nodes 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
Set kubectl context to "kind-RAD_node"
You can now use your cluster with:

kubectl cluster-info --context kind-RAD_node
```

For more information, please visit the official [kind documentation](https://kind.sigs.k8s.io/docs/user/quick-start/)

TIPS:
* All ```kubectl``` commands will work just fine with kind. 
* To get the newly created node, ```kubectl get nodes```