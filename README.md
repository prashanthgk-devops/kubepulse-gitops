# kubepulse-gitops

## What's Inside

- k8s/pod.yaml — basic single-container nginx Pod manifest for local Kubernetes testing.

- k8s/deployment.yaml — 2-replica Deployment manifest managing kubepulse Pods with self-healing and label selectors.

- k8s/service.yaml — NodePort Service exposing kubepulse-deploy on nodePort 30080.

## How to Run:

- minikube start --driver=docker

- kubectl apply -f k8s/deployment.yaml && kubectl apply -f k8s/service.yaml

- kubectl get deploy,pods,svc

- curl http://$(minikube ip):30080

- kubectl delete -f k8s/service.yaml -f k8s/deployment.yaml && minikube stop

## Real Errors & Fixes:

- minikube: command not found — installed the official Linux amd64 binary to /usr/local/bin/minikube (v1.39.0) and started local cluster using --driver=docker.

- GitHub repo creation README toggle — kept README toggle OFF (and .gitignore/License None) when creating the remote repo so initial git push succeeded without merge conflicts.
