This page describes the steps which were followed in order to deploy k8s on a bare-metal VM deployed on AWS(the steps would change slightly with the cloud providers, but the principle steps remain the same). 

### Install Kubeadm/Kubelet/Docker/Kubectl
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add
sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y hibernate
sudo apt-get install -y --allow-change-held-packages language-pack-en apt-transport-https ca-certificates software-properties-common wget curl apt-transport-https vim libxml2-utils jq inetutils-ping dnsutils
sudo apt-get install -y --allow-change-held-packages net-tools ipset ethtool socat conntrack ebtables bridge-utils docker-ce=5:19.03.2~3-0~ubuntu-bionic kubeadm=1.18.0-00 kubelet=1.18.0-00 kubectl=1.18.0-00
sudo apt-mark hold docker-ce kubeadm kubelet kubectl
echo '* soft core unlimited' | sudo tee --append /etc/security/limits.d/99-coredump.conf
sudo systemctl stop apport
sudo systemctl mask --now apport
sudo apt-get install -y systemd-coredump
sudo apt -y autoremove
echo 'ubuntu  ALL=NOPASSWD: ALL' | sudo tee --append /etc/sudoers.d/ubuntu
sudo usermod -aG docker ubuntu
sudo kubeadm config images pull
sudo curl -L -o /usr/local/bin/stern https://github.com/wercker/stern/releases/download/1.10.0/stern_linux_amd64 && sudo chmod +x /usr/local/bin/stern
sudo chown -R ubuntu:ubuntu /home/ubuntu/
sudo mkdir -p /etc/systemd/system/docker.service.d
echo '{"exec-opts": ["native.cgroupdriver=systemd"], "log-driver": "json-file", "log-opts": { "max-size": "100m" }, "storage-driver": "overlay2"}' | sudo tee --append /etc/docker/daemon.json
```

### Install ETCD

```
sudo DEBIAN_FRONTEND=noninteractive apt install -y hibernate
sudo apt-get install -y --allow-change-held-packages language-pack-en apt-transport-https ca-certificates software-properties-common wget curl apt-transport-https vim libxml2-utils jq inetutils-ping dnsutils
export ETCD_VERSION=3.3.13
sudo curl -L https://github.com/etcd-io/etcd/releases/download/v${ETCD_VERSION}/etcd-v${ETCD_VERSION}-linux-amd64.tar.gz | sudo tar xzv --strip-components=1 -C /usr/local/bin/ etcd-v${ETCD_VERSION}-linux-amd64/etcd etcd-v${ETCD_VERSION}-linux-amd64/etcdctl
sudo chmod +x /usr/local/bin/etcd
```
### Creating directory for ETCD (kubeadm.yaml reference)
```
sudo su 
groupadd etcd ;useradd -g etcd etcd
mkdir /var/lib/etcd
chown -R etcd.etcd /var/lib/etcd
```

