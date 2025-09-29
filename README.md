# Kubernetes NGINX Deployment with Minikube

## Description
This project demonstrates a basic Kubernetes deployment using Minikube. An NGINX web server is deployed and exposed as a service, showcasing how to manage applications in Kubernetes locally.

## Tools Used
- Minikube
- kubectl
- Docker

## Project Structure
- `nginx-deployment.yaml.txt` – Deployment configuration for NGINX
- `nginx-service.yaml.txt` – Service configuration to expose NGINX
- `commands.txt` – Commands executed to complete the task
- `screenshots/` – Screenshots of pods and services

## Steps Performed
1. Started Minikube cluster using Docker driver.
2. Created an NGINX deployment.
3. Exposed the deployment using a NodePort service.
4. Verified pods and service using `kubectl`.
5. Scaled deployment and checked logs.
6. Captured screenshots of resources.

## Author
Aahana Cherkal
