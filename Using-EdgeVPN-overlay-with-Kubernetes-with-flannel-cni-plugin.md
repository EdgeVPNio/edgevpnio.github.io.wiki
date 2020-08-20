# Introduction  
This article details the steps required to use EdgeVPN overlay as the underlying network for Flannel plugin. While EdgeVPN creates an overlay network connecting hosts (including those behind NATs) Flannel sets up the connectivity between pods on different hosts.  
# Prerequisites  
* Hosts participating in the cluster are connected on the EdgeVPN overlay.   
```
osboxes@osboxes:~$ sudo ovs-vsctl show
[sudo] password for osboxes: 
f269da11-336f-43cc-ae9d-692fb4098c0f
    Bridge "brlA1A111A"
        Port "brlA1A111A"
            Interface "brlA1A111A"
                type: internal
        Port "brl-pp0"
            Interface "brl-pp0"
                type: patch
                options: {peer="evi-pp0"}
    Bridge "evioA1A111A"
        Controller "tcp:127.0.0.1:6633"
            is_connected: true
        Port "evi-pp0"
            Interface "evi-pp0"
                type: patch
                options: {peer="brl-pp0"}
        Port "evioA1A111A"
            Interface "evioA1A111A"
                type: internal
        Port "tnl-a100001"
            Interface "tnl-a100001"
    ovs_version: "2.9.2"
osboxes@osboxes:~$ 
osboxes@osboxes:~$ ifconfig
brlA1A111A: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1410
        inet 10.10.100.2  netmask 255.255.0.0  broadcast 0.0.0.0
        inet6 fe80::1407:73ff:fe7e:5945  prefixlen 64  scopeid 0x20<link>
        ether 16:07:73:7e:59:45  txqueuelen 1000  (Ethernet)
        RX packets 2424  bytes 227433 (227.4 KB)
        RX errors 0  dropped 1  overruns 0  frame 0
        TX packets 2093  bytes 1565945 (1.5 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```    
Here "brlA1A111A" is the app-bridge set up by EdgeVPN, note it is configure with private IP address "10.10.100.2".  
  
configure kubelet to user the EdgeVPN private IP address by adding the --node-ip flag to the configuration file as shown below.  
```
osboxes@osboxes:~$ sudo cat /etc/systemd/system/kubelet.service.d/10-kubeadm.conf
# Note: This dropin only works with kubeadm and kubelet v1.11+
[Service]
Environment="KUBELET_KUBECONFIG_ARGS=--bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf --node-ip=10.10.100.2"
Environment="KUBELET_CONFIG_ARGS=--config=/var/lib/kubelet/config.yaml"
# This is a file that "kubeadm init" and "kubeadm join" generates at runtime, populating the KUBELET_KUBEADM_ARGS variable dynamically
EnvironmentFile=-/var/lib/kubelet/kubeadm-flags.env
# This is a file that the user can use for overrides of the kubelet args as a last resort. Preferably, the user should use
# the .NodeRegistration.KubeletExtraArgs object in the configuration files instead. KUBELET_EXTRA_ARGS should be sourced from this file.
EnvironmentFile=-/etc/default/kubelet
ExecStart=
ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS
osboxes@osboxes:~$ 
```
* Kubernetes cluster has been bootstrapped, with kubelet configured to use EdgeVPN private addresses.    

# Deploying flannel plugin  
* Retrive kube-flannel.yml file using wget or your preferred method (see website below).  
[coreos/flannel website](https://github.com/coreos/flannel)  
* Add argument  - --iface=<EdgeVPN_interface_name> corresponding to container command "/opt/bin/flanneld" in the kube-flannel.yml deployment file as shown in the below example where the interface name for EdgeVPN is "brlA1A111A"  
```
 containers:
      - name: kube-flannel
        image: quay.io/coreos/flannel:v0.12.0-amd64
        command:
        - /opt/bin/flanneld
        args:
        - --ip-masq
        - --kube-subnet-mgr
        - --iface=brlA1A111A
        resources:
          requests:
```  
* Now you can deploy the plugin  
```
osboxes@osboxes:~$ kubectl apply -f kube-flannel.yml 
podsecuritypolicy.policy/psp.flannel.unprivileged created
clusterrole.rbac.authorization.k8s.io/flannel created
clusterrolebinding.rbac.authorization.k8s.io/flannel created
serviceaccount/flannel created
configmap/kube-flannel-cfg created
daemonset.apps/kube-flannel-ds-amd64 created
daemonset.apps/kube-flannel-ds-arm64 created
daemonset.apps/kube-flannel-ds-arm created
daemonset.apps/kube-flannel-ds-ppc64le created
daemonset.apps/kube-flannel-ds-s390x created
```
