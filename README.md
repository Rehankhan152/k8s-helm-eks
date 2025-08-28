# Kubernetes Helm EKS Deployment

Deploy a Flask app to AWS EKS using Helm with:
- LoadBalancer service
- Horizontal Pod Autoscaler
- Persistent Volume Claim (PVC)

## Build Docker Image
docker build -t <your-dockerhub-username>/myapp:latest app/
docker push <your-dockerhub-username>/myapp:latest

## Install Helm Chart
helm install myapp charts/myapp

## Upgrade after new image
helm upgrade myapp charts/myapp

## Check resources
kubectl get pods
kubectl get svc
kubectl get hpa
# k8s-helm-eks
