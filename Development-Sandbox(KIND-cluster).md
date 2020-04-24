[WORK IN PROGRESS]



``` 
 ✘ ~/go/src >> GO111MODULE="on" go get sigs.k8s.io/kind@v0.7.0 && kind create cluster --name=RAD_node
```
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