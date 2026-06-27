# Diploma Kubernetes manifests

## Application

The test application is deployed from app/:

kubectl apply -f app/

Application URL:

http://158.160.176.150

## Monitoring

Monitoring stack was installed with Helm:

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace

Grafana service was exposed as LoadBalancer:

kubectl patch svc monitoring-grafana -n monitoring \
  -p '{"spec":{"type":"LoadBalancer"}}'

Grafana URL:

http://158.160.172.142

Grafana login:

admin

Grafana password command:

kubectl --namespace monitoring get secrets monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d ; echo

## Useful checks

kubectl get nodes
kubectl get pods --all-namespaces
kubectl get svc
kubectl get svc -n monitoring
