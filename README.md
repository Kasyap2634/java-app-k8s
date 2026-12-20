cat > README.md <<'EOF'
# Java Web App on Kubernetes

A Java web app (Tomcat) packaged as a Docker image and deployed on Kubernetes (minikube) with a Deployment, Service, ConfigMap, Secret, health probes and resource limits.

## Architecture

    Docker Hub (kasyap7/javaapp)
              |
              v
    Deployment (2 replicas, rolling updates)
              |
        Pod 1   Pod 2
              |
    Service (NodePort 30080) --> User

## Tech stack
Java, Tomcat, Docker, Docker Hub, Kubernetes, minikube, kubectl, AWS EC2 (Ubuntu), Git

## Project structure

    app/   Dockerfile and sample.war
    k8s/   Kubernetes manifests (namespace, deployment, service, configmap, secret)

## How to run

    git clone https://github.com/Kasyap2634/java-app-k8s.git
    cd java-app-k8s
    minikube start --driver=docker
    kubectl apply -f k8s/
    kubectl get pods -n javaapp
    curl -I http://$(minikube ip):30080/sample/

## What I implemented
- Containerized the app with a Dockerfile and pushed the image to Docker Hub
- Deployment with 2 replicas and self-healing
- Zero-downtime rolling updates (maxSurge 1, maxUnavailable 0)
- Rollback with `kubectl rollout undo`
- Readiness and liveness probes
- ConfigMap for settings and Secret for sensitive values
- CPU and memory requests and limits

## Problems I hit and how I fixed them
| Problem | Cause | Fix |
|---|---|---|
| Browser said "site can't be reached" | Container ran on EC2, and `localhost` pointed to my laptop | Tested with curl on the server, then used the public IP and a security group rule |
| `docker login` failed | Used wrong credentials | Created a Docker Hub access token |
| ImagePullBackOff | Deployed an image tag that did not exist (v99) | Checked `kubectl describe pod`, then ran `kubectl rollout undo` |

## Screenshots
![Pods running](docs/pods.png)
![App in browser](docs/browser.png)

## Notes
The secret in this repo is a placeholder. In production, secrets would come from a secret manager and never be stored in Git.
EOF
