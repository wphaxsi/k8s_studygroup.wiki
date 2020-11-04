# Commands
## DOCKER
### run app
`docker run python-app`
### run helper
`docker run helper`

## KUBERNETES
### hello
`kubectl run hello-minikube`
### cluster-info
`kubectl cluster-info`
### get nodes
`kubectl get nodes`

### kubectl
`kubectl run nginx --image nginx`
### get pods `kubectl get pods`
### Yaml in Kubernetes
```
Kind       Version
-------------------
POD         v1
Service     v1
ReplicaSet  apps/v1
Deployment  apps/v1
```
* Yaml
```
apiVersion:v1
kind:Pod
metadata:
 name: myapp-pod
 labels:
     app: myapp
     type: front-end
spec:
  containers:
    - name: nginx-controller
      image: nginx
```
* Kubectl create
`kubectl create -f pod-definition.yaml`
* kubectl to get list of pods
`kubectl get pods`
* Kubectl information about pod
`kubectl describe pod myapp-pod`
* Kubectl edit pod
`kubectl edit pod namepod`
# Configuration K8s


 `kubectl get deployments name_deploy -o yaml > the_new_yaml`


***

`kubectl get pod <pod name> -o yaml > pod-definition.yaml`

***
kubectl edit pod <pod_name>

***
** ReplicaSet | ReplicationController
They are the same Replicaset is a new way to control replications
### ReplicationController
``` 
apiVersion: v1
kind: ReplicationController
metadata:
 name: myapp-rc
 labels:
     app: myapp
     type: front-end
spec:
  template:
    metadata:
     name: myapp-pod
     labels:
        app: myapp
        type: front-end
    spec:
      containers:
      - name: nginx-container
        image: nginx
replicas: 3

``` 

### Replicaset
```
apiVersion: apps/v1
kind: ReplicaSet
metadata:
 name: myapp-replicaset
 labels:
     app: myapp
     type: front-end
spec:
  template:
    metadata:
     name: myapp-pod
     labels:
        app: myapp
        type: front-end
    spec:
      containers:
      - name: nginx-container
        image: nginx
replicas: 3
selector: 
```

## Service Account

