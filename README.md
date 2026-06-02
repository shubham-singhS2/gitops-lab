# GitOps Fundamentals Lab with ArgoCD

## Introduction

This repository demonstrates the fundamental concepts of GitOps using Kubernetes and ArgoCD.

The objective of this lab is to understand how Git becomes the single source of truth for Kubernetes deployments and how ArgoCD continuously reconciles the cluster state with the desired state stored in Git.

This repository intentionally uses plain Kubernetes manifests instead of Helm charts so that the GitOps concepts remain easy to understand.

---

# What is GitOps?

GitOps is an operational model where Git repositories contain the desired state of infrastructure and applications.

Instead of manually running commands such as:

```bash
kubectl apply -f deployment.yaml
```

changes are committed to Git and automatically applied to the cluster by a GitOps controller such as ArgoCD.

Traditional Workflow:

```text
Engineer
    ↓
kubectl apply
    ↓
Kubernetes
```

GitOps Workflow:

```text
Engineer
    ↓
Git Commit
    ↓
Git Repository
    ↓
ArgoCD
    ↓
Kubernetes
```

---

# What is ArgoCD?

ArgoCD is a GitOps continuous delivery tool for Kubernetes.

It continuously monitors Git repositories and ensures the Kubernetes cluster matches the desired state defined in Git.

Key Features:

* GitOps deployment model
* Drift detection
* Automatic synchronization
* Self-healing
* Resource pruning
* Rollback support
* Multi-cluster support

---

# Repository Structure

```text
gitops-lab/
└── nginx/
    ├── deployment.yaml
    └── service.yaml
```

deployment.yaml

* Creates an Nginx Deployment

service.yaml

* Creates a Kubernetes Service

---

# Prerequisites

Before starting this lab, ensure the following are available:

* Linux system
* Kubernetes cluster
* kubectl configured
* GitHub account
* Internet connectivity

Example cluster:

```text
1 Control Plane
2 Worker Nodes
```

---

# Installing ArgoCD

Create namespace:

```bash
kubectl create namespace argocd
```

Install ArgoCD:

```bash
kubectl apply -n argocd \
-f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for pods:

```bash
kubectl get pods -n argocd
```

Expected:

```text
argocd-server
argocd-repo-server
argocd-application-controller
argocd-applicationset-controller
```

All should be Running.

---

# Accessing ArgoCD UI

Check service:

```bash
kubectl get svc -n argocd
```

Change service type:

```bash
kubectl patch svc argocd-server \
-n argocd \
-p '{"spec":{"type":"LoadBalancer"}}'
```

For MetalLB users:

```bash
kubectl get svc argocd-server -n argocd
```

Example:

```text
192.168.122.242
```

Access:

```text
https://<EXTERNAL-IP>
```

---

# Getting Initial Admin Password

Retrieve password:

```bash
kubectl get secret argocd-initial-admin-secret \
-n argocd \
-o jsonpath="{.data.password}" | base64 -d
```

Username:

```text
admin
```

Password:

```text
<output from command>
```

Login to ArgoCD UI.

---

# Creating Git Repository

Create repository:

```text
gitops-lab
```

Structure:

```text
gitops-lab/
└── nginx/
    ├── deployment.yaml
    └── service.yaml
```

Push repository to GitHub.

---

# Creating First ArgoCD Application

Open ArgoCD UI.

Navigate:

```text
Applications
    ↓
NEW APP
```

Application Name:

```text
nginx-gitops
```

Project:

```text
default
```

Repository URL:

```text
https://github.com/<username>/gitops-lab.git
```

Revision:

```text
HEAD
```

Path:

```text
nginx
```

Destination Namespace:

```text
default
```

Create application.

---

# First Synchronization

Initially the application shows:

```text
OutOfSync
```

Reason:

```text
Git contains resources
Cluster does not
```

Click:

```text
SYNC
```

Then:

```text
SYNCHRONIZE
```

Verify:

```bash
kubectl get deploy
kubectl get svc
```

Expected:

```text
nginx-gitops
```

resources.

---

# Understanding Desired State

Git:

```yaml
replicas: 2
```

Cluster:

```yaml
replicas: 2
```

Result:

```text
Synced
Healthy
```

Desired State equals Actual State.

---

# Drift Detection

Manually modify cluster:

```bash
kubectl scale deployment nginx-gitops --replicas=5
```

Verify:

```bash
kubectl get deploy
```

Refresh ArgoCD.

Status:

```text
OutOfSync
Healthy
```

Explanation:

```text
Git says 2 replicas
Cluster has 5 replicas
```

This difference is called Drift.

---

# Manual Reconciliation

Click:

```text
SYNC
```

ArgoCD restores:

```text
replicas = 2
```

Cluster again matches Git.

---

# Enabling Auto Sync

Open:

```text
Application
    ↓
Details
```

Enable:

```text
Auto Sync
Self Heal
Prune
```

Save.

---

# Testing Auto Sync

Edit deployment:

```yaml
replicas: 4
```

Commit:

```bash
git add .
git commit -m "Scale to 4 replicas"
git push
```

Wait.

ArgoCD automatically updates the deployment.

Verify:

```bash
kubectl get deploy
```

Expected:

```text
4 replicas
```

---

# Testing Self Heal

Manually change cluster:

```bash
kubectl scale deployment nginx-gitops --replicas=1
```

Do nothing.

ArgoCD detects drift and automatically restores:

```text
4 replicas
```

This feature is called Self Heal.

---

# Testing Prune

Delete service manifest:

```bash
rm nginx/service.yaml
```

Commit:

```bash
git add .
git commit -m "Remove service"
git push
```

ArgoCD automatically removes the Service from Kubernetes.

Verify:

```bash
kubectl get svc
```

Service should no longer exist.

---

# Key GitOps Concepts Learned

## Source of Truth

Git is the authoritative source.

## Desired State

State defined in Git.

## Actual State

State running in Kubernetes.

## Drift

Difference between Desired State and Actual State.

## Reconciliation

Process of making Actual State match Desired State.

## Auto Sync

Automatically applies Git changes.

## Self Heal

Automatically fixes manual cluster changes.

## Prune

Automatically removes deleted resources.

---

# Cleanup

Delete application from ArgoCD.

Because Prune is enabled:

```text
Deployment deleted
Service deleted
```

automatically.

Verify:

```bash
kubectl get deploy
kubectl get svc
```

---

# Learning Outcomes

After completing this lab, you should understand:

* GitOps fundamentals
* ArgoCD architecture
* Git as source of truth
* Manual Sync
* Auto Sync
* Drift Detection
* Self Heal
* Prune
* Reconciliation

---

# Next Steps

After completing this repository, continue with:

* Helm + ArgoCD
* Multi-Environment Deployments
* ApplicationSets
* ArgoCD Projects
* Image Updater
* Multi-Cluster GitOps

These advanced concepts are covered in the companion repository:

```text
helm-gitops-lab
```
