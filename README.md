# Voting App EKS

Production-grade microservices voting application deployed on AWS EKS.

## Architecture

- **vote** - Python/Flask frontend for voting
- **result** - Node.js frontend showing results
- **worker** - .NET background processor
- **redis** - In-memory queue (StatefulSet)
- **postgres** - Database (StatefulSet)

## Infrastructure

- AWS EKS (Kubernetes 1.31)
- VPC with 2 AZs (public + private subnets)
- Single NAT Gateway
- AWS Load Balancer Controller
- Prometheus + Grafana monitoring

## Quick Start

### 1. Create Infrastructure
```bash
cd terraform
terraform init
terraform apply
```

### 2. Configure kubectl
```bash
aws eks update-kubeconfig --region us-east-1 --name voting-app-cluster
```

### 3. Install AWS LB Controller
```bash
# Follow docs/aws-lb-controller.md
```

### 4. Deploy Application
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

### 5. Build and Push Images
```bash
# Replace YOUR_DOCKERHUB_USERNAME
docker build -t YOUR_DOCKERHUB_USERNAME/vote:latest services/vote/
docker build -t YOUR_DOCKERHUB_USERNAME/result:latest services/result/
docker build -t YOUR_DOCKERHUB_USERNAME/worker:latest services/worker/

docker push YOUR_DOCKERHUB_USERNAME/vote:latest
docker push YOUR_DOCKERHUB_USERNAME/result:latest
docker push YOUR_DOCKERHUB_USERNAME/worker:latest
```

## CI/CD

- **vote** and **result**: GitHub Actions
- **worker**: Jenkins

## Cost Estimate

~$5-6/day on AWS
