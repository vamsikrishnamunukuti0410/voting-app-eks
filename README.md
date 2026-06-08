# Voting App — EKS

A production-grade microservices voting application deployed on AWS EKS with full CI/CD, autoscaling, and monitoring.

## Architecture Overview

```
Internet
    │
    ▼
AWS ALB (Ingress)
    │
    ├──► /vote  ──► Vote Service (ClusterIP) ──► Redis (StatefulSet)
    │                                                    │
    └──► /result ──► Result Service (ClusterIP)         │
                                                  Worker (Deployment)
                                                         │
                                                         ▼
                                                 Postgres (StatefulSet)
```

### Services

| Service | Language | Role |
|---------|----------|------|
| **vote** | Python / Flask | Frontend — accepts votes, pushes to Redis |
| **result** | Node.js | Frontend — reads results from Postgres |
| **worker** | .NET | Background processor — reads Redis, writes to Postgres |
| **redis** | Redis (alpine) | In-memory queue — StatefulSet with persistent storage |
| **postgres** | Postgres 15 | Database — StatefulSet with persistent storage |

---

## Infrastructure

### AWS Resources
- **EKS** — Kubernetes v1.31, cluster name `voting-app-cluster`
- **VPC** — CIDR `10.0.0.0/16`, 2 Availability Zones
- **Subnets** — Public + Private subnets per AZ
- **NAT Gateway** — Single NAT for outbound traffic from private subnets
- **Node Group** — `m7i-flex.large`, min 2 / desired 2 / max 3 nodes
- **AWS Load Balancer Controller** — provisions ALB from Ingress resources
- **Prometheus + Grafana** — cluster monitoring

### Terraform
```
terraform/
├── providers.tf       # AWS provider, Terraform version constraints
├── variables.tf       # All configurable variables with defaults
└── ...
```

---

## Kubernetes Manifests

```
k8s-manifests/
├── namespace.yaml          # voting-app namespace
├── configmap.yaml          # Non-sensitive config (REDIS_HOST, POSTGRES_HOST, OPTION_A/B)
├── ingress.yaml            # ALB ingress — routes /vote and /result
├── postgres/
│   ├── secret.yaml         # DB credentials, DATABASE_URL, CONNECTION_STRING
│   ├── statefulset.yaml    # Postgres StatefulSet with PVC
│   └── service.yaml        # ClusterIP service on port 5432
├── redis/
│   ├── statefulset.yaml    # Redis StatefulSet with PVC
│   └── service.yaml        # ClusterIP service on port 6379
├── vote/
│   ├── deployment.yaml     # 2 replicas, rolling update, resource limits
│   ├── service.yaml        # ClusterIP on port 80
│   ├── hpa.yaml            # Autoscale 2–5 replicas at 70% CPU
│   └── pdb.yaml            # Min 1 pod available during disruptions
├── result/
│   ├── deployment.yaml     # 2 replicas, rolling update, resource limits
│   ├── service.yaml        # ClusterIP port 80 → container 4000
│   ├── hpa.yaml            # Autoscale 2–5 replicas at 70% CPU
│   └── pdb.yaml            # Min 1 pod available during disruptions
└── worker/
    ├── deployment.yaml     # 2 replicas, rolling update, resource limits
    └── (no service needed — worker has no inbound traffic)
```

### Key Design Decisions

- **StatefulSets for Redis and Postgres** — stable pod identity (`postgres-0`, `redis-0`), persistent storage via PVCs, ordered startup/shutdown
- **Deployments for vote, result, worker** — stateless, any pod can handle any request, freely scalable
- **All services are ClusterIP** — no direct external exposure, ALB ingress is the single entry point
- **HPA on vote and result** — scales based on CPU utilization to handle traffic spikes
- **PDB on vote and result** — prevents all pods being evicted simultaneously during node drains
- **Rolling update with `maxUnavailable: 0`** — zero downtime deployments
- **Non-root security context** — all containers run as non-root users

---

## CI/CD Pipeline

### vote and result — GitHub Actions

Triggered on push to `main` when files under `services/vote/**` or `services/result/**` change.

**Pipeline steps:**
1. Build Docker image
2. Push to DockerHub with `latest` and `git SHA` tags
3. Authenticate to AWS
4. Update kubeconfig for EKS
5. `kubectl set image` to deploy new image
6. `kubectl rollout status` to confirm successful rollout

### worker — Jenkins

Separate Jenkins pipeline handles the .NET worker service CI/CD.

### Required GitHub Secrets

| Secret | Description |
|--------|-------------|
| `DOCKERHUB_USERNAME` | DockerHub username |
| `DOCKERHUB_TOKEN` | DockerHub access token |
| `AWS_ACCESS_KEY_ID` | AWS credentials for EKS access |
| `AWS_SECRET_ACCESS_KEY` | AWS credentials for EKS access |

---

## Local Testing with kind

To test locally without AWS:

**1. Install prerequisites**
```bash
# Docker, kubectl, kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.23.0/kind-linux-amd64
chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
```

**2. Create kind cluster**
```bash
cat <<EOF > kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
EOF
kind create cluster --name voting-test --config kind-config.yaml
```

**3. Install nginx ingress controller**
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=90s
```

**4. Update ingress for nginx** — change `ingressClassName: alb` to `ingressClassName: nginx` in `k8s-manifests/ingress.yaml`

**5. Deploy**
```bash
kubectl apply -f k8s-manifests/namespace.yaml
kubectl apply -f k8s-manifests/configmap.yaml
kubectl apply -f k8s-manifests/postgres/
kubectl apply -f k8s-manifests/redis/
kubectl apply -f k8s-manifests/vote/
kubectl apply -f k8s-manifests/result/
kubectl apply -f k8s-manifests/worker/
kubectl apply -f k8s-manifests/ingress.yaml
```

**Or use Docker Compose for quick local testing:**
```bash
docker compose -f docker-compose-test.yml up
# vote app → http://localhost:8080
# result app → http://localhost:8081
```

---

## Deploy to EKS

**1. Provision infrastructure**
```bash
cd terraform
terraform init
terraform apply
```

**2. Configure kubectl**
```bash
aws eks update-kubeconfig --region us-east-1 --name voting-app-cluster
```

**3. Build and push images**
```bash
docker build -t YOUR_DOCKERHUB_USERNAME/vote:latest services/vote/
docker build -t YOUR_DOCKERHUB_USERNAME/result:latest services/result/
docker build -t YOUR_DOCKERHUB_USERNAME/worker:latest services/worker/

docker push YOUR_DOCKERHUB_USERNAME/vote:latest
docker push YOUR_DOCKERHUB_USERNAME/result:latest
docker push YOUR_DOCKERHUB_USERNAME/worker:latest
```

**4. Update image names in deployments**
```bash
sed -i 's/YOUR_DOCKERHUB_USERNAME/youractualusername/g' k8s-manifests/vote/deployment.yaml
sed -i 's/YOUR_DOCKERHUB_USERNAME/youractualusername/g' k8s-manifests/result/deployment.yaml
sed -i 's/YOUR_DOCKERHUB_USERNAME/youractualusername/g' k8s-manifests/worker/deployment.yaml
```

**5. Deploy manifests**
```bash
kubectl apply -f k8s-manifests/namespace.yaml
kubectl apply -f k8s-manifests/configmap.yaml
kubectl apply -f k8s-manifests/postgres/
kubectl apply -f k8s-manifests/redis/
kubectl apply -f k8s-manifests/vote/
kubectl apply -f k8s-manifests/result/
kubectl apply -f k8s-manifests/worker/
kubectl apply -f k8s-manifests/ingress.yaml
```

**6. Get the ALB URL**
```bash
kubectl get ingress -n voting-app
```

---

## Useful Commands

```bash
# Check all resources in namespace
kubectl get all -n voting-app

# Watch pod status
kubectl get pods -n voting-app -w

# View logs
kubectl logs -f deployment/vote -n voting-app
kubectl logs -f deployment/worker -n voting-app

# Check HPA status
kubectl get hpa -n voting-app

# Describe a failing pod
kubectl describe pod <pod-name> -n voting-app

# Manually scale a deployment
kubectl scale deployment vote --replicas=4 -n voting-app

# Check rollout status
kubectl rollout status deployment/vote -n voting-app

# Rollback a deployment
kubectl rollout undo deployment/vote -n voting-app
```

---

## Cost Estimate

~$5–6/day on AWS with the default configuration (2x `m7i-flex.large` nodes + NAT Gateway + ALB).

Destroy infrastructure when not in use:
```bash
cd terraform
terraform destroy
```
