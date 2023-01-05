
<p class="p1"><b>kubernetes</b></p>
<ul class="ul1">
<li class="li2">Master</li>
<li class="li2">Worker nodes(deploying our application)</li>
<li class="li2">Kubelet (is an agent that runs on each node in cluster) make sure all configuration can be handled</li>
</ul>

***

<p class="p2">Master</p>


Component | Description
-- | --
API server(front end for Kubernetes control plane) | - UI		 - API		 - CLI interact with
control manager | -keep track of everything 		 		1) Node controller  - all nodes 		2) Replication controller - all replication set  		3) Endpoints controller  		4) Service Account and Token controller
Scheduler | - Pod placement which pod to which node
Etcd server | - Key-value store for backing store for all cluster data


***


<p class="p2">Worker</p>



Components | Description
-- | --
POD | 1) Single unit of deployable component (eg: application contianer,DB container)<br> 2) Pod is the abstraction over containers<br> 3) each pod will be own IP address<br> 4)whenever a pod is down new pod will be created with new IP address<br> 5)1 pod per application<br> 6) all pods will have attached to service layer which will be load balanced New IP address<br> All pods are connected with service<br> Multiple pods will be connected to a service (static IP)<br>
Service | 1) All pods are connected to service which is load balanced<br> 2)If pods within Kubernetes cluster are connected to each other - Internal Service<br> 3)Outside the cluster -External Service<br>
Ingress component | Outside the cluster which will be see in public network to connect to the outside cluster
Config map | Allow us to add all configuration
Secrets | Storing sensitive password <br> Encoded in base 64 <br> Only allowed by pod in Kubernetes cluster<br>
volume | Storage layer 1)Local inside cluster - once pod crash all data will be lost <br> 2)Remote outside cluster<br>
Replica | Duplicate copies of application
Deployment | Define min number of replica,service,pod (stateless components)<br>  Stateful component -use Stateful sets
Stateful set | Stateful components such as service registry and config server

## Kubectl command

Command | Description
-- | --
minikube status | Status of minikube
minikube start | Start minikube
kubectl get namespaces | List all namespaces
kubectl get pods | List all pods
kubectl get deployment | List all deployments
kubectl get services | List all servcies
Kubectl delete all —all | Delete everything inside cluster
Kubectl get all | List all components
Kubectl create deployment <name of the deployment> —image <docker image name> |  create deployment from docker image
Kubectl get all -o wide | List all components with detailed info
Kubectl describe deployment name | Describe all the deployments
Kubectl logs podname | Get logs for the pods
Kubectl exec -it podname — bin/sh | To go inside pod
Kubectl edit deployment deploymentname | Edit some config in deployment.yaml
Kubectl delete deployment deploymentname | Delete deployment (it deletes all servcies ,pods,replicasets)







