# GitOps-Based Microservices Deployment on Amazon EKS

> Status: work in progress

Code push → GitHub Actions builds and pushes the Docker image → updates the image tag in the Helm values → Argo CD detects the change and syncs it to Amazon EKS.

**Tech stack:** Amazon EKS · Terraform · GitHub Actions · Docker · Helm · Argo CD

## Repository structure

```
eks-gitops-microservices/
├── app/                  # Flask microservice + Dockerfile
├── helm/app/             # Helm chart (Deployment, Service, probes, resources)
├── argocd/               # Argo CD Application (auto-sync, self-heal)
├── terraform/            # VPC + EKS cluster with managed node group
└── .github/workflows/    # CI: build, push, update Helm tag
```

## 1. Create the cluster

```bash
cd terraform
terraform init
terraform apply
aws eks update-kubeconfig --region ap-south-1 --name gitops-eks
```

## 2. Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -f argocd/application.yaml
```

## 3. CI setup

Add `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` as GitHub repository secrets. Every push to `app/` builds a new image tagged with the commit SHA and updates `helm/app/values.yaml`. Argo CD then rolls out the new version.

## Clean up (avoid AWS charges)

```bash
cd terraform
terraform destroy
```

## Roadmap

- [ ] Second microservice
- [ ] Prometheus and Grafana (kube-prometheus-stack)
- [ ] Ingress with AWS Load Balancer Controller
- [ ] Remote Terraform state (S3 + DynamoDB locking)
