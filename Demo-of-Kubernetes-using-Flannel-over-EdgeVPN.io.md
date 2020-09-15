# Introduction

This document outlines steps needed to boot a demo Kubernetes cluster using Evio.

The instructions below assume installation starting from a fresh install of Ubuntu 18.04 LTS

## Installing the Evio virtual network in all nodes

Repeat the following steps on each node to install Evio and software dependences:

```
apt-get update
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
sudo apt-get update -y
wget https://github.com/EdgeVPNio/evio/releases/download/v20.7.2/edge-vpnio_20.7_amd64.deb
sudo apt install -y ./edge-vpnio_20.7_amd64.deb
```

Now you need to copy a configuration file for your node(s). You can do so by [requesting trial accounts](https://edgevpn.io/trial/).

The examples below assume you have received a trial account, and configuration files in Trialtest_config.zip. It also assumes your Kubernetes manager node has virtual address 10.10.100.1, and other nodes use addresses .2, .3, .4 and .5

Run the following commands in each node - making sure you copy the proper configuration file (e.g. config-001.json for node .1, etc):

```
sudo apt-get install unzip
unzip Trialtest_config.zip
sudo cp config-001.json /etc/opt/edge-vpnio/config.json
sudo systemctl start evio
```

Check that your nodes are up and running, and that they can ping each other

## Installing Kubernetes software on all nodes

Repeat the steps below in each node in your cluster:

```
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sudo sysctl --system

sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
cat <<EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl

sudo swapoff -a
```

Then, for each node, you need to edit the file below to configure with the node's Evio virtual IP address (e.g. 10.10.100.1 for the manager node):

```
sudo vi /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
```

You need to edit one single line in this file, to add --node-ip to KUBELET_CONFIG_ARGS, as below:

```
Environment="KUBELET_CONFIG_ARGS=--config=/var/lib/kubelet/config.yaml --node-ip=10.10.100.1"
```

## Start up the Kubernetes master

```
sudo systemctl daemon-reload
sudo systemctl restart kubelet
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=10.10.100.1
```

## Start Kubernetes cluster nodes

Now, copy the join command shown in the master, and run them (as root) in the other nodes to join. The command will look like this:

```
sudo kubeadm join 10.10.100.1:6443 --token yxigqc.vwmi19vbiedklgp7     --discovery-token-ca-cert-hash sha256:590b6698140222b480549e0c7f949ecb4db96c961f388a6377765efe8fde35f1
```

## Setup Flannel in Kubernetes master node

[Please refer to this document to setup Flannel in the master node](https://edgevpn.io/flannel/)

## Deploying test containers

In the master node, paste the contents below into a file named test1.yaml, changing nodeName in the configuration to the name of the node you want to deploy (in the example below, we use mynode1). This runs a simple dnsutils test container:

```
apiVersion: v1
kind: Pod
metadata:
  name: dnsutils1
  namespace: default
spec:
  nodeName: mynode1
  containers:
  - name: dnsutils
    image: gcr.io/kubernetes-e2e-test-images/dnsutils:1.3
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
  restartPolicy: Always
```

Then deploy with:

```
sudo kubectl apply -f test1.yaml
```

To check that the pod is running:

```
sudo kubectl get pods -o wide
```

You should see an output like this - the IP address is a Flannel IP address:

```
NAME        READY   STATUS    RESTARTS   AGE   IP           NODE              NOMINATED NODE   READINESS GATES
dnsutils1   1/1     Running   0          48s   10.244.2.3   mynode1           <none>           <none>
```

You can copy test1.yaml to test2.yaml, edit the name to dnsutil2 and change the node name to deploy on another node (in this example, mynode2):

```
apiVersion: v1
kind: Pod
metadata:
  name: dnsutils2
  namespace: default
spec:
  nodeName: mynode2
  containers:
  - name: dnsutils
    image: gcr.io/kubernetes-e2e-test-images/dnsutils:1.3
    command:
      - sleep
      - "3600"
    imagePullPolicy: IfNotPresent
  restartPolicy: Always
```

Then deploy with:

```
sudo kubectl apply -f test2.yaml
```

```
sudo kubectl get pods -o wide
```

You should see an output like this - the IP address is a Flannel IP address:

```
NAME        READY   STATUS    RESTARTS   AGE   IP           NODE              NOMINATED NODE   READINESS GATES
dnsutils1   1/1     Running   0          14m     10.244.2.3   mynode1         <none>           <none>
dnsutils2   1/1     Running   0          4m30s   10.244.1.2   mynode2         <none>           <none>```
```


Now you can log in to one of the pods, and ping the other:

```
sudo kubectl exec -it -n default dnsutils1 /bin/sh
/ # ping 10.244.1.2
```


## Miscellaneous

### To rejoin a node

If a node needs to rejoin. 

First, on the master node: 1) create a join token, and 2) delete the node (in this example, the node rejoining is named mynode2):

```
kubeadm token create --print-join-command
sudo kubectl delete node mynode2
```

Then, on the cluster node that is rejoining:

```
sudo swapoff -a
sudo rm /etc/kubernetes/kubelet.conf
sudo rm /etc/kubernetes/pki/ca.crt
sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

Then, paste the kubeadm join command generated at the master above (the join command looks like this):

```
sudo kubeadm join 10.10.100.1:6443 --token ...
```







