# kubepulse-gitops

## What's Inside

- k8s/pod.yaml — basic single-container nginx Pod manifest for local Kubernetes testing.

- k8s/deployment.yaml — 2-replica Deployment manifest managing kubepulse Pods with self-healing, label selectors, and a mounted ConfigMap volume.

- k8s/service.yaml — NodePort Service exposing kubepulse-deploy on nodePort 30080.

- k8s/configmap.yaml — ConfigMap storing a custom KubePulse HTML status page mounted into nginx.

- k8s/ingress.yaml — nginx Ingress rule routing kubepulse.local to kubepulse-svc on port 80.

- k8s/rbac.yaml — least-privilege ServiceAccount (kubepulse-reader), Role, and RoleBinding allowing only get/list/watch on Pods.

## Project Structure

- k8s/ — Kubernetes manifests for Pod, Deployment, Service, ConfigMap, Ingress, and RBAC.

- docs/ — kubectl command cheatsheet reference.

- practice/ — Hands-on Kubernetes pod labs.


## How to Run:

- minikube start --driver=docker

- kubectl apply -f k8s/configmap.yaml -f k8s/deployment.yaml -f k8s/service.yaml -f k8s/ingress.yaml -f k8s/rbac.yaml

- curl http://$(minikube ip):30080

- kubectl auth can-i get pods --as=system:serviceaccount:default:kubepulse-reader

- kubectl delete -f k8s/ && minikube stop

## Real Errors & Fixes:

- minikube: command not found — installed the official Linux amd64 binary to /usr/local/bin/minikube (v1.39.0) and started local cluster using --driver=docker.

- GitHub repo creation README toggle — kept README toggle OFF (and .gitignore/License None) when creating the remote repo so initial git push succeeded without merge conflicts.
