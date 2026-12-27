# Kubectl Command Reference (Prashanth G K)

- `minikube start --driver=docker` — start local Kubernetes cluster
- `kubectl apply -f k8s/` — apply manifests to cluster
- `kubectl get pods,svc,ingress` — check running workloads and routing
- `kubectl auth can-i list pods --as=system:serviceaccount:default:kubepulse-reader` — test RBAC
- `minikube stop` — stop local cluster cleanly
