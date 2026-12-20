# ITI Project — CI/CD on AWS with Terraform, Jenkins and Kubernetes

End-to-end DevOps project that provisions AWS infrastructure with Terraform and deploys a Dockerized Python application to Amazon EKS through Jenkins pipelines.

## Tech stack

AWS (EKS) · Terraform · Jenkins · Docker · Kubernetes · Python

## How it works

1. **Infrastructure pipeline** (`Jenkinsfile`) — runs Terraform from `terraform/` to provision the AWS infrastructure, including the EKS cluster.
2. **CI/CD pipeline** (`Jenkinsfile2`) — builds and containerizes the Python app in `App/` and deploys it to the EKS cluster using the manifests in `Kubernetes/`.

## Repository structure

```text
App/          Python application and its Dockerfile
Kubernetes/   Kubernetes deployment manifests
terraform/    Terraform configuration for the AWS infrastructure
Jenkinsfile   Infrastructure pipeline
Jenkinsfile2  Application CI/CD pipeline
```

## Prerequisites

- AWS account with credentials configured for Terraform and Jenkins
- Terraform, Docker, kubectl and a Jenkins instance with the required plugins

> Review the Terraform variables and Jenkins credentials for your own environment before running the pipelines.
