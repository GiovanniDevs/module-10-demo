# Module 10 – Helm & Helmfile Demo

A learning repo from my DevOps bootcamp. It deploys Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) microservices app to Kubernetes using **Helm charts** and **Helmfile**.

## What's in here

```
.
├── charts/
│   ├── my-microservices/   # one reusable chart for all 10 microservices
│   └── redis/              # chart for the Redis cart database
├── values/                 # one values file per service (name, image, ports, env vars)
└── helmfile.yaml           # declares all 11 releases in one place
```

Instead of writing separate manifests for every service, a single generic chart (`my-microservices`) is reused, and each service gets its own values file.

## Prerequisites

- A Kubernetes cluster (I used Minikube)
- `kubectl`
- `helm`
- `helmfile` (plus `helmfile init` to install the helm-diff plugin)

## Usage

Deploy everything:

```bash
helmfile sync
```

Check the releases and pods:

```bash
helmfile list
kubectl get pods
```

Access the frontend (it's a `LoadBalancer` service). On Minikube:

```bash
minikube service frontendservice
```

Tear everything down:

```bash
helmfile destroy
```
