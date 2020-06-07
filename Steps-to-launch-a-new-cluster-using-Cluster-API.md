The goal of this project is to ultimately launch a new cluster k8s cluster on another instance using Cluster API. 
We decided on using an AWS instance with an existing k8s cluster(management cluster). 

### TL;DR  
Script for the initializing the newly created AWS instance is committed [here](https://github.com/shudaniel/RuntimeAutoDeploy/blob/master/setup/rad_management_cluster.sh) 
 
## Create an AWS ec2 instance
1. Create an AWS instance. For this, go to the AWS console
2. Go to EC2
3. Running instances > launch instances
4. In the search box, "Ubuntu Server 18.04 LTS (HVM), SS Volume Type"
5. Select t2.medium (the management cluster needs to be big enough, anything smaller than this didn't work at the time of doing this). Click on Next
6. Add Storage, and then go to Add tag button
7. Add "key name" as Name and "cluster_name" as Value
8. Click on configure security group
9. Select all default security groups by clicking on all the checkboxes
10. Click on launch
11. From the dropdown select "Create a new pair"
12. Select key pair name as "cluster_name"
13. Click download key pair(use this key to ssh into the instance)
14. Click on launch instance.
15. Finally, use the "IPv4 Public IP" to ssh into the instance.

## Install kubectl
1. Get the kubectl binary
```
curl -LO https://storage.googleapis.com/kubernetes-release/release/v1.18.0/bin/linux/amd64/kubectl
```
2. Convert it to an executable
```
chmod +x ./kubectl
```
3. move the binary to the right folder
```
sudo mv ./kubectl /usr/local/bin/kubectl
```
4. Test it
```
kubectl version
```

## Installing Kind
We plan on using Kind to create our management cluster which in turn will use cluster-api to create the workload cluster

The steps to do so are very similar to the steps above
```
curl -Lo ./kind "https://kind.sigs.k8s.io/dl/v0.8.0/kind-$(uname)-amd64"
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind version
```

## Installing Docker Engine
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt-get update
apt-cache policy docker-ce
sudo apt-get install -y docker-ce
sudo systemctl status docker
```

## Create the Kind management cluster
```
sudo su
kind create cluster

to test this: kubectl cluster-ino --context kind-kind
```

## Install clusterctl
```
sudo su ubuntu
curl -L https://github.com/kubernetes-sigs/cluster-api/releases/download/v0.3.5/clusterctl-linux-amd64 -o clusterctl
chmod +x ./clusterctl
sudo mv ./clusterctl /usr/local/bin/clusterctl

To test this: clusterctl version
```

## Initialize the management cluster
```
sudo su
clusterctl init
```

## Install clusterawsadm
```
sudo su ubuntu
curl -L https://github.com/kubernetes-sigs/cluster-api-provider-aws/releases/download/v0.5.3/clusterawsadm-linux-amd64 -o clusterawsadm
chmod +x clusterawsadm
sudo mv ./clusterawsadm /usr/local/bin/clusterawsadm

To test this: clusterawsadm version
```
To that end, the script which executes the above steps is committed [here](https://github.com/shudaniel/RuntimeAutoDeploy/blob/master/setup/rad_management_cluster.sh)

Now, since we are using AWS to spin off the new clusters, the AWS ec2 instance needs to be initialized so that cluster-api can act on it
To do this, follow these steps
```
export AWS_REGION=us-east-1
export AWS_ACCESS_KEY_ID=<access_key>
export AWS_SECRET_ACCESS_KEY=<aws_secret>

clusterawsadm alpha bootstrap create-stack
export AWS_B64ENCODED_CREDENTIALS=$(clusterawsadm alpha bootstrap encode-aws-credentials)
clusterctl init --infrastructure aws
```

## And you are done, we promise! Time to create workload cluster
```
export AWS_REGION=us-east-1
export AWS_CONTROL_PLANE_MACHINE_TYPE=t2.medium
export AWS_SSH_KEY_NAME=aarti (DO NOT put the .pem extension here)
export AWS_NODE_MACHINE_TYPE=t2.medium

clusterctl config cluster capi-quickstart --kubernetes-version v1.18.0 --control-plane-machine-count=2 --worker-machine-count=3 > capi-quickstart.yaml
kubectl apply -f capi-quickstart.yaml
```

## How do you access this new cluster you ask? 
```
kubectl get cluster --all-namespaces
kubectl get kubeadmcontrolplane --all-namespaces
```
Check the logs to see the status o the workload cluster which you just created. 
```
kubectl logs -f <cap-controller-manager-pod> -n capa-system -c manager
```

## Retrieve the workload cluster kubeconfig
```
kubectl --namespace=default get secret/capi-quickstart-kubeconfig -o jsonpath={.data.value} \
  | base64 --decode \
  > ./capi-quickstart.kubeconfig
```

## Last step, we promise... deploy the CNI solution(gotta make the networking work right?!)
```
kubectl --kubeconfig=./capi-quickstart.kubeconfig \
  apply -f https://docs.projectcalico.org/v3.12/manifests/calico.yaml

kubectl --kubeconfig=./capi-quickstart.kubeconfig get nodes
```
## Install the Go development environment
Please note that the working directory("work" in the example below) should be an empty directory.
```
sudo su
curl -O https://dl.google.com/go/go1.14.3.linux-amd64.tar.gz
tar xvf go1.14.3.linux-amd64.tar.gz
sudo chown -R root:root ./go
sudo mv go /usr/local
mkdir -p $HOME/work
export GOPATH=$HOME/work
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
mkdir -p $HOME/work/src
cd $HOME/work/src 

// Get all the dependencies
go get github.com/docker/docker/api/types
go get github.com/docker/docker/client
go get github.com/go-git/go-git
go get github.com/google/uuid
go get github.com/sirupsen/logrus
go get gopkg.in/redis.v5
go get k8s.io/api/apps/v1
go get k8s.io/api/core/v1
go get k8s.io/apimachinery/pkg/api/resource
go get k8s.io/apimachinery/pkg/apis/meta/v1
go get k8s.io/client-go/kubernetes
go get k8s.io/client-go/tools/clientcmd
go get k8s.io/client-go/util/homedir 
```

## Clone RuntimeAutoDeploy Repository
```
git clone https://github.com/shudaniel/RuntimeAutoDeploy.git
cd RuntimeAutoDeploy
go run trigger/main.go
```
At this stage, the API handlers are running. 

## Invoke the trigger API
You can use POSTMAN for this or a simple cURL request would do
```
POST call:
http://<aws_ip_address>:8080/trigger
POST Body:
{
	"gitrepo": "https://github.com/shudaniel/RuntimeAutoDeploy.git"
}

Response: A unique trace ID
```

## Invoke the status API
```
GET call:
http://<aws_ip_address>:8080/status?TRACE_ID=<trace_id_from_previous_response>
```