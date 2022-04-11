# Prerequisite
## Linux
* [minikube](https://minikube.sigs.k8s.io/docs/start/)
* [helm](https://helm.sh/docs/intro/install/#from-script)

<br/>

## Macbook
* [docker](https://docs.docker.com/desktop/mac/install/)
  * need to enable kubernetes
* [helm](https://helm.sh/docs/intro/install)
  * `brew install helm`

<br/><br/>

# How to run
### 1. switch to your local k8s context
```shell
# mac
kubectl config use-context docker-desktop

# linux minikube
kubectl config use-context minikube
```

<br/><br/>

### 2. [apache airflow helm start](https://airflow.apache.org/docs/helm-chart/stable/index.html#installing-the-chart)

* start
```
helm repo add apache-airflow https://airflow.apache.org
helm upgrade --install airflow apache-airflow/airflow --namespace airflow --create-namespace
```

* verify
```
kubectl get deployments -n airflow
kubectl get services -n airflow
```

<br/><br/>

### 3. Connect to airflow web server

#### On linux

* add a NodePort service on your linux
```
kubectl apply -f k8s/development/airflow-webserver-node-port-service.yaml
```

* execute ssh tunnel on your macbook
```shell
export VM_HOST=<your-vm-host>
ssh -N -p 22 ${VM_HOST} -L 127.0.0.1:8080:$(ssh ${VM_HOST} "minikube ip"):30080
```

* open browser at http://localhost:8080

<br/><br/>

#### On Macbook

* kubectl port forward
```
kubectl port-forward deployment/airflow-webserver 8080:8080 -n airflow
```

* open browser at http://localhost:8080