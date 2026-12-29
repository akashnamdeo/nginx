# Deploy Nginx with Argo CD

A small GitOps demo. The Nginx manifests live in this repo, and Argo CD, running in a kind cluster on an EC2 instance, deploys them.

```
GitHub repo (YAML)  -->  Argo CD (argocd namespace)  -->  Nginx pods (default namespace)
```

## Files

| File | Purpose |
|---|---|
| `deployment.yaml` | Runs the Nginx pods |
| `service.yaml` | Gives those pods one fixed address inside the cluster |

## Values to replace

| Placeholder | Meaning |
|---|---|
| `<username>` | GitHub username |
| `<repo>` | Name of this repo |
| `<folder>` | Folder that holds the YAML files. Use `.` if they are in the repo root |
| `<EC2-public-IP>` | Public IP of the EC2 instance |

## Prerequisites

- An Ubuntu EC2 instance (x86_64) with about 4 GB RAM or more
- Security Group inbound rules, with **My IP** as the source:

| Port | Used for |
|---|---|
| 22 | SSH |
| 8080 | Argo CD UI |
| 8081 | Nginx |

Run all the commands below on the EC2 instance.

## 1. Install the tools

Docker:

```bash
sudo apt-get update
sudo apt-get install -y docker.io
sudo usermod -aG docker $USER
newgrp docker
```

kind:

```bash
curl -Lo kind https://github.com/kubernetes-sigs/kind/releases/latest/download/kind-linux-amd64
sudo install -m 555 kind /usr/local/bin/kind
```

kubectl:

```bash
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 555 kubectl /usr/local/bin/kubectl
```

Helm:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

## 2. Create the cluster

```bash
kind create cluster --name argocd
kubectl get nodes
```

The node should be `Ready`.

## 3. Install Argo CD

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm install argocd argo/argo-cd -n argocd
kubectl get pods -n argocd
```

Wait until the pods are `Running`.

## 4. Open the Argo CD UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443 --address=0.0.0.0 &
```

Get the initial password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Open `https://<EC2-public-IP>:8080` and log in as `admin`. The browser shows a certificate warning because the certificate is self-signed.

## 5. Install the Argo CD CLI and log in

```bash
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
argocd login localhost:8080 --username admin --insecure
```

## 6. Create and sync the app

```bash
argocd app create nginx \
  --repo https://github.com/<username>/<repo>.git \
  --path <folder> \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default

argocd app sync nginx
```

`https://kubernetes.default.svc` means the same cluster that Argo CD runs in.

Check the result:

```bash
argocd app get nginx
kubectl get pods,svc -n default
```

The app should be `Synced` and `Healthy`.

## 7. Open Nginx

```bash
kubectl port-forward svc/nginx -n default 8081:80 --address=0.0.0.0 &
```

Open `http://<EC2-public-IP>:8081`. The "Welcome to nginx!" page should appear.

## Update the app

1. Change the YAML, for example `replicas`, and push it to GitHub.
2. Run:

```bash
argocd app get nginx --refresh
argocd app sync nginx
```

## Troubleshooting

| Problem | Likely cause |
|---|---|
| Page times out | Port is not open in the Security Group, or the private IP was used |
| Connection refused | Port-forward has stopped, or `--address=0.0.0.0` is missing |
| `broken pipe` in the port-forward log | Harmless. The client closed the connection |
| App is `OutOfSync` | Git and the cluster differ. Run `argocd app sync nginx` |

## Clean up

```bash
argocd app delete nginx
kind delete cluster --name argocd
```

Stop or terminate the EC2 instance too, so that it does not keep using credits.
