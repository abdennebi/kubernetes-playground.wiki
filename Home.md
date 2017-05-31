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

You can also verify running pods by running `kubectl get pod`

Output

	NAME                       READY     STATUS    RESTARTS   AGE
	frontend-279349576-j6xc2   1/1       Running   1          2d
	product-1522879937-rtfbg   1/1       Running   1          2d
	stock-3861662506-g6zbv     1/1       Running   1          2d

An view logs of any pod. For example, to print to console the logs of `stock-3861662506-g6zbv`, just run `kubectl logs  stock-3861662506-g6zbv`

Output :

	  .   ____          _            __ _ _
	 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
	( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
	 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
	  '  |____| .__|_| |_|_| |_\__, | / / / /
	 =========|_|==============|___/=/_/_/_/
	 :: Spring Boot ::        (v1.5.3.RELEASE)

	2017-05-31 22:58:37.499  INFO 1 --- [           main] c.g.abdennebi.StockServiceApplication    : Starting StockServiceApplication v1.0.0-SNAPSHOT on stock-3861662506-g6zbv with PID 1 (/stock-service.jar started by root in /)
	....



# Expose the frontend
