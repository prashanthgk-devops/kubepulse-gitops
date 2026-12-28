# Kubernetes Test Pod Lab

Standalone Kubernetes Pod test manifest built and verified locally on Ubuntu 26.04 using native Docker Engine, Minikube, and `kubectl`.

## What's Inside

- `pod.yml` — Declarative Kubernetes Pod manifest running Nginx (`gk-nginx-pod`) on port `80`.

## How to Run

1. Start the local cluster:
   `minikube start --driver=docker`
2. Deploy the pod:
   `kubectl create -f pod.yml`
3. Verify pod status and IP:
   `kubectl get pods -o wide`
4. Inspect pod events and container details:
   `kubectl describe pod gk-nginx-pod`

## Real Errors & Fixes

- `connect: connection refused` on `localhost:8080` and `current-context is not set` — Docker Desktop had overridden the local Docker context while native `docker.service` was stopped. Uninstalled Docker Desktop, reset the CLI with `hash -r` and `docker context use default`, and started Minikube cleanly with `--driver=docker`.
