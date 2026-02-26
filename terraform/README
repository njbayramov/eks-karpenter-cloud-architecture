# Opsfleet - EKS + Karpenter (Spot + Graviton)

This Terraform creates:
- VPC (public + private subnets, NAT)
- EKS cluster (Kubernetes 1.35)
- Small managed node group for core add-ons + Karpenter controller
- Karpenter (Helm) + EC2NodeClass + NodePools for:
  - Spot amd64 (x86_64)
  - Spot arm64 (Graviton)

## Prereqs
- Terraform >= 1.6
- AWS CLI configured (credentials with permissions to create VPC/EKS/IAM/EC2)
- kubectl
- helm (optional; Terraform uses Helm provider)
- Region supports EKS and Karpenter (most do)

---

## Quick start

```bash
cd terraform
terraform init
terraform apply
```

After apply, configure kubectl:

```bash
aws eks update-kubeconfig --region $(terraform output -raw region) --name $(terraform output -raw cluster_name)
kubectl get nodes
kubectl -n karpenter get pods
```

---

## Workload Scheduling (amd64 vs Graviton arm64)

Karpenter provisions two Spot NodePools:

- spot-amd64 → label: `opsfleet.com/arch=amd64`
- spot-arm64 → label: `opsfleet.com/arch=arm64`

Developers should use nodeSelector or nodeAffinity depending on workload requirements.

---

## Repository Structure

```
terraform/
  examples/
    deploy-amd64.yaml
    deploy-arm64.yaml
    deploy-multiarch.yaml
```

---

## Deploy Workloads

### Deploy to Graviton (arm64)

```bash
kubectl apply -f examples/deploy-arm64.yaml
```

### Deploy to x86_64 (amd64)

```bash
kubectl apply -f examples/deploy-amd64.yaml
```

---

## Verify Scheduling

```bash
kubectl get pods -o wide
kubectl get nodes -L opsfleet.com/arch -L kubernetes.io/arch -L karpenter.sh/capacity-type
```

---

### Deploy Using Multi-Architecture Image (Recommended)

If the container image supports multiple architectures (e.g. most official Docker images like nginx, redis, etc.), you do not need to specify nodeSelector.

Kubernetes will automatically schedule the pod on any available node, and the container runtime will pull the correct architecture image variant.

Apply:

```bash
kubectl apply -f examples/deploy-multiarch.yaml
```

---

## Example: examples/deploy-arm64.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-arm64
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo-arm64
  template:
    metadata:
      labels:
        app: demo-arm64
    spec:
      nodeSelector:
        opsfleet.com/arch: arm64
      containers:
        - name: nginx
          image: public.ecr.aws/docker/library/nginx:stable
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
```

---

## Example: examples/deploy-amd64.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-amd64
spec:
  replicas: 1
  selector:
    matchLabels:
      app: demo-amd64
  template:
    metadata:
      labels:
        app: demo-amd64
    spec:
      nodeSelector:
        opsfleet.com/arch: amd64
      containers:
        - name: nginx
          image: public.ecr.aws/docker/library/nginx:stable
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
```

---

## Example: examples/deploy-multiarch.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-multiarch
spec:
  replicas: 2
  selector:
    matchLabels:
      app: demo-multiarch
  template:
    metadata:
      labels:
        app: demo-multiarch
    spec:
      containers:
        - name: nginx
          image: public.ecr.aws/docker/library/nginx:stable
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
```

---

## Notes

- The managed node group is intentionally small and On-Demand to keep system components stable.
- Application workloads should target Karpenter NodePools.
- Both NodePools are configured for Spot capacity.
- Instance families are restricted to general purpose / compute / memory optimized for cost control.
- If AWS releases a newer EKS version, update var.kubernetes_version accordingly.

---

## Production Considerations

- A small On-Demand managed node group is kept for system components to ensure cluster stability.
- Application workloads are provisioned dynamically by Karpenter.
- Spot capacity reduces cost, with interruption handling managed via Karpenter interruption queue.
- Multi-AZ subnets provide high availability.
- NodePools restrict instance categories to general purpose, compute, and memory optimized families.
- Consolidation policy reduces unused capacity over time.