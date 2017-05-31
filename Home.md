# Prerequisites
1. A working Kubernetes cluster. If you don't have one, the easiest way to get a local Kubernetes cluster is to use [Minikube](https://kubernetes.io/docs/getting-started-guides/minikube/).

2. [Kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) installed.

# Deploy the applications
We deploy the applications with a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/).

	apiVersion: extensions/v1beta1
	kind: Deployment
	metadata:
	  name: stock
	spec:
	  replicas: 1
	  template:
		metadata:
		  labels:
			app: stock
			version: v1
		spec:
		  containers:
		  - name: stock
			image: abdennebi/stock-service:1.0.0-SNAPSHOT
			imagePullPolicy: Always #IfNotPresent
			ports:
			- containerPort: 80
			env:
			- name: PORT
			  value: "80"
			livenessProbe:
			  httpGet:
				path: /health
				port: 80
			  initialDelaySeconds: 60
			  periodSeconds: 10 # default is 10s
			readinessProbe:
			  httpGet:
				path: /health
				port: 80
			  initialDelaySeconds: 5

`kubectl apply -f https://raw.githubusercontent.com/Abdennebi/kubernetes-playground/master/kubernetes/product-deployment.yaml`

`kubectl apply -f https://raw.githubusercontent.com/Abdennebi/kubernetes-playground/master/kubernetes/stock-deployment.yaml`

`kubectl apply -f https://raw.githubusercontent.com/Abdennebi/kubernetes-playground/master/kubernetes/frontend-deployment.yaml`

It doesn't matter if you apply a deployment file, Kubernetes will just update the deployment.

You verify your deployments by running : `kubectl get deployment`
Output :

	NAME       DESIRED   CURRENT   UP-TO-DATE   AVAILABLE   AGE
	frontend   1         1         1            1           2d
	product    1         1         1            1           2d
	stock      1         1         1            1           2d


# Expose the frontend
