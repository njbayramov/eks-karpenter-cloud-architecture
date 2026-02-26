# Innovate Inc. — Cloud Architecture (AWS, Managed Kubernetes)

Goal: design a robust, scalable, secure, and cost-effective platform for a Flask REST API + React SPA + PostgreSQL handling sensitive data, with CI/CD and growth from low traffic to millions of users.

This proposal uses AWS with EKS as the managed Kubernetes service.

---

## High-Level Diagram (HDL)

```mermaid
flowchart TB
  U[Users / Browsers] --> R53[Route 53 DNS]
  R53 --> CF[CloudFront CDN + WAF]
  CF -->|/ (SPA assets)| S3[S3 Static Website Bucket (Private) via OAC]
  CF -->|/api/*| ALB[ALB Ingress (Public)]

  subgraph AWS["AWS Organization"]
    subgraph Prod["Prod Account"]
      subgraph VPC["VPC (3 AZs)"]
        subgraph Pub["Public Subnets (3 AZs)"]
          ALB
          NAT[NAT Gateways]
        end

        subgraph Priv["Private Subnets (3 AZs)"]
          EKS[EKS Cluster]
          NGsys[Managed Node Group (system)]
          Karp[Karpenter / Autoscaling NodePools]
          IRSA[IRSA / Pod Identity]
          EKS --> NGsys
          EKS --> Karp
        end

        subgraph Data["Data Subnets (3 AZs)"]
          RDS[(RDS/Aurora PostgreSQL Multi-AZ)]
          Redis[(ElastiCache Redis)]
        end
      end

      ECR[ECR (Container Registry)]
      SM[Secrets Manager]
      CW[CloudWatch Logs/Metrics + Managed Prometheus]
      OTEL[OpenTelemetry Collector]
      KMS[KMS Keys]
      S3logs[S3 Log Buckets]
    end

    subgraph Shared["Shared Services Account"]
      IdP[SSO / IAM Identity Center]
      SecHub[Security Hub / GuardDuty]
      Audit[Centralized Audit Logs]
      TFState[S3 + DynamoDB for Terraform State]
    end

    subgraph Dev["Dev Account"]
      DevEKS[EKS (smaller) / or Namespace-based]
    end
  end

  ALB --> EKS
  EKS --> RDS
  EKS --> Redis
  EKS --> SM
  EKS --> CW
  CW --> S3logs
  EKS --> ECR
  ECR --> EKS
  KMS --> RDS
  KMS --> S3
```

---

## 1) Cloud Environment Structure (Accounts / Projects)

Recommendation: 3 AWS accounts (minimum) + optional 4th, using AWS Organizations.

1. Shared Services / Security Account
   - Identity Center (SSO), central logging, Security Hub/GuardDuty, Terraform state (S3+DynamoDB), shared CI/CD secrets.
2. Production Account
   - Prod EKS, RDS, networking, CloudFront/WAF, monitoring.
3. Development Account
   - Dev EKS (smaller), dev database (or ephemeral), integration testing.
4. Optional Staging Account
   - For pre-prod validation mirroring production.

Why this structure:
- Strong isolation, reduced blast radius, clearer IAM boundaries, and better billing separation.

---

## 2) Network Design (VPC Architecture + Network Security)

VPC layout per environment:
- 1 VPC per environment (Prod/Dev/Stage)
- 3 Availability Zones
- Subnets:
  - Public subnets: ALB ingress, NAT Gateways
  - Private subnets: EKS nodes/pods
  - Data subnets: RDS/Aurora and Redis (no direct internet route)

Network security:
- No public access to worker nodes; nodes run in private subnets only.
- RDS private only (no public endpoint).
- Security Groups:
  - ALB SG allows inbound 443 from the internet (optionally only from CloudFront).
  - EKS node SG only allows traffic from ALB SG and cluster internal.
  - RDS SG only allows inbound from EKS node/pod SG on 5432.
- Network Policies (Calico or Cilium):
  - Default deny for namespaces; allow only required service-to-service flows.
- Egress controls:
  - NAT for required outbound access.
  - Consider AWS Network Firewall for stricter egress later.
- Private endpoints:
  - VPC endpoints for S3, ECR, CloudWatch, Secrets Manager.

---

## 3) Compute Platform (Managed Kubernetes on EKS)

Cluster approach:
- EKS with managed addons (VPC CNI, CoreDNS, kube-proxy).
- Private node subnets across 3 AZs.
- Workload separation via namespaces:
  - frontend
  - backend
  - observability
  - ingress
  - system

Node groups and scaling:
- Small managed node group (On-Demand) for system components:
  - Ingress controller, CoreDNS, observability agents, Karpenter controller.
- Karpenter for application workloads:
  - Spot for stateless workloads.
  - On-Demand fallback optional.
  - arm64 (Graviton) default for cost/performance.
  - amd64 for compatibility.
- HPA for pod scaling.
- Karpenter for node scaling.
- Resource requests and limits mandatory.
- LimitRanges and ResourceQuotas per namespace.
- PodDisruptionBudgets for backend.

Ingress and TLS:
- AWS Load Balancer Controller.
- ACM for TLS certificates.
- Optional CloudFront + WAF in front of ALB.

Containerization strategy:
- Backend: multi-stage Docker build (gunicorn + Flask).
- Frontend: build React static files; serve via S3 + CloudFront.
- Registry: ECR.
- Deployment: GitOps with Argo CD or Flux.
- Progressive delivery optional (Argo Rollouts).

---

## 4) CI/CD

Pipeline:
- GitHub Actions or GitLab CI.
- Lint + tests.
- Build images.
- Image scanning (Trivy).
- Push to ECR.
- Update Helm chart or GitOps repo.
- Argo CD deploys to cluster.

Environments:
- PR → optional ephemeral namespace.
- Merge to main → Dev.
- Release tag → Prod.

---

## 5) Database (PostgreSQL)

Recommended service:
- Amazon RDS PostgreSQL initially.
- Aurora PostgreSQL when scale increases.

Why:
- Managed backups, Multi-AZ HA, patching, monitoring, encryption.

Backups and HA:
- Multi-AZ enabled.
- Automated backups (7–35 days).
- Point-in-time recovery.
- Snapshot lifecycle management.
- Cross-region read replica for DR (future).
- Regular restore testing.
- KMS encryption at rest.
- TLS in transit.
- Secrets in Secrets Manager with rotation.
- DB access restricted to backend only.

---

## 6) Security Best Practices

- IRSA or Pod Identity for least-privileged IAM roles.
- No static AWS keys in pods.
- AWS Secrets Manager.
- KMS encryption for RDS, EBS, S3.
- AWS WAF with managed rules.
- Centralized logging with CloudTrail.
- EKS audit logs enabled.
- Image scanning and signed images (future).

---

## 7) Cost Optimization

- Graviton (arm64) as default.
- Spot for stateless workloads.
- Minimal baseline cluster size.
- CDN for SPA to reduce backend load.
- Start with RDS; migrate to Aurora only when needed.

---

## 8) Growth Path

When traffic increases:
- Increase replicas + HPA.
- Redis caching.
- Aurora or read replicas.
- Multi-region DR with Route 53 failover.
- Service mesh only if justified.

---

## Developer Scheduling Example

- arm64:
  nodeSelector:
    opsfleet.com/arch: arm64

- amd64:
  nodeSelector:
    opsfleet.com/arch: amd64

Karpenter provisions nodes dynamically based on scheduling constraints.