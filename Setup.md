# 1 Setup envrionment

1 - Install the latest version of Virtualbox from https://www.virtualbox.org/wiki/Downloads

2 - Install the latest version of Vagrant from http://www.vagrantup.com/downloads.html

3 - run the following commands :

**`sudo mv /opt/vagrant/embedded/bin/openssl /opt/vagrant/embedded/bin/openssl.orig`**

**`sudo ln -sf /usr/bin/openssl /opt/vagrant/embedded/bin/openssl `**


# 2 Create a Kubernetes Cluster

1- **`git clone https://github.com/coreos/coreos-kubernetes.git`**

2- **`cd coreos-kubernetes/multi-node/vagrant`**

3- **`vagrant up`**

# 3 Install kubectl 

1- Download and install kubectl : https://kubernetes.io/docs/tasks/tools/install-kubectl/

2- Enable autocompletion (very handy!) : https://kubernetes.io/docs/tasks/tools/install-kubectl/#enabling-shell-autocompletion

# 4 Configure kubectl to connect to the Kubernetes cluster

Run the commands bellow :

**`kubectl config set-cluster showcase --server=https://172.17.4.101:443 --certificate-authority=${PWD}/ssl/ca.pem`**

**`kubectl config set-credentials admin --certificate-authority=${PWD}/ssl/ca.pem --client-key=${PWD}/ssl/admin-key.pem --client-certificate=${PWD}/ssl/admin.pem`**

**`kubectl config set-context showcase --cluster=showcase --user=admin`**

**`kubectl config use-context showcase`**

Make sure that kubectl is in your path and verify that the cluster is correctly installed by running these 	commands :

`kubctl version`

The output should look like :

	Client Version: version.Info{Major:"1", Minor:"6", GitVersion:"v1.6.0", GitCommit:"fff5156092b56e6bd60fff75aad4dc9de6b6ef37", GitTreeState:"clean", BuildDate:"2017-03-28T16:36:33Z", GoVersion:"go1.7.5", Compiler:"gc", Platform:"linux/amd64"}
	Server Version: version.Info{Major:"1", Minor:"5", GitVersion:"v1.5.4+coreos.0", GitCommit:"97c11b097b1a2b194f1eddca8ce5468fcc83331c", GitTreeState:"clean", BuildDate:"2017-03-08T23:54:21Z", GoVersion:"go1.7.4", Compiler:"gc", Platform:"linux/amd64"}
---
Verify that nodes are running:

`kubectl get node`

Output :

	NAME           STATUS                     AGE       VERSION
	172.17.4.101   Ready,SchedulingDisabled   33d       v1.5.4+coreos.0
	172.17.4.201   Ready                      33d       v1.5.4+coreos.0
	172.17.4.202   Ready                      26d       v1.5.4+coreos.0
	172.17.4.203   Ready                      26d       v1.5.4+coreos.0

# 5 Prepare the demo

**`kubectl apply -f https://raw.githubusercontent.com/Abdennebi/kubernetes-playground/master/kubernetes/product-deployment.yaml`**

**`kubectl apply -f https://raw.githubusercontent.com/Abdennebi/kubernetes-playground/master/kubernetes/stock-deployment.yaml`**

**`kubectl apply -f https://raw.githubusercontent.com/Abdennebi/kubernetes-playground/master/kubernetes/frontend-deployment.yaml`**

Run : `$ kubectl get pod`
	
	NAME                        READY     STATUS    RESTARTS   AGE
	frontend-2549302067-j95l7   1/1       Running   1          3d
	product-3844998790-nbg7p    1/1       Running   1          4d
	stock-2665612271-tx9nd      1/1       Running   1          4d
