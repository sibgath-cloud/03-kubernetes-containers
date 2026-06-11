# ☸️ Kubernetes & Containers

> **Production Kubernetes Patterns** — Helm, Docker, RBAC, HPA/VPA, Security  
> Battle-tested K8s configurations for running reliable, secure workloads at scale.

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## Key Principles
1. **Immutable containers** — never exec into prod, fix in code
2. **Requests & Limits on everything** — prevent noisy-neighbor issues
3. **RBAC least-privilege** — pods should not have cluster-admin
4. **Network Policies** — default deny, explicit allow
5. **PodDisruptionBudgets** — always defined for stateful workloads
6. **Health probes** — liveness, readiness, and startup for every container

## Cluster Architecture (EKS Production)
```
EKS Control Plane (AWS Managed)
├── System Node Group  (t3.medium × 3)  — kube-system, monitoring
├── App Node Group     (m5.xlarge × 5)  — application workloads
├── Spot Node Group    (m5.2xlarge × N) — batch/CI runners (Spot)
└── GPU Node Group     (g4dn.xlarge × 2)— ML inference (optional)
```

## Essential kubectl Commands
```bash
# Resource usage
kubectl top nodes
kubectl top pods -A --sort-by=cpu

# Debug a failing pod
kubectl describe pod <name> -n <ns>
kubectl logs <pod> -n <ns> --previous --tail=100

# Check events
kubectl get events -n <ns> --sort-by=.metadata.creationTimestamp

# Port-forward for local debugging
kubectl port-forward svc/my-service 8080:80 -n production

# Scale deployment
kubectl scale deployment my-app --replicas=5 -n production

# Rolling restart
kubectl rollout restart deployment/my-app -n production
kubectl rollout status deployment/my-app -n production

# Get all resources in namespace
kubectl get all -n production

# Check RBAC permissions
kubectl auth can-i create pods --as=system:serviceaccount:default:my-sa -n production
```
