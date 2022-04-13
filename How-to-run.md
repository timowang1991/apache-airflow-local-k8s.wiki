# Prerequisite
## Linux
* [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/#install-kubectl-binary-with-curl-on-linux)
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

* git clone this repository

## Running Airflow on a Remote Linux

* ssh into your linux terminal and execute
```
./development-scripts/1-minikube-mount.sh
```

* ssh into your linux on another terminal and execute
```
./development-scripts/2-deploy-helm-airflow.sh
```

* execute the following on your macbook terminal
```
export VM_HOST=<your-vm-host>
./development-scripts/3-ssh-tunneling.sh
```

* open browser at http://localhost:8080

<br/>

## Running Airflow on your Macbook

* open a macbook terminal and execute
```
./development-scripts/2-deploy-helm-airflow.sh
./development-scripts/3-port-forward.sh
```

* open browser at http://localhost:8080

<br/><br/>

# How to stop
```
development-scripts/4-delete-helm-airflow.sh
```