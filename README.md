# nextcloud + onlyoffice deploy
Deploy with docker compose
1. Copy **.env.example** file **.env**
fill fields and generate secret for onlyoffice

generate secret
```bash
openssl rand -hex 32
```
2. Docker compose deploy
```bash
docker compose up -d 
```
3. Docker compose destroy
```bash
docker compose down -v
```
Deploy with kubernetes
1. In kubrnrtes secret and config need modify username and password 
Install one line command
```bash
kubectl apply -f kubernetes/namespace.yaml && kubectl apply -f kubernetes/configmap.yaml && kubectl apply -f kubernetes/secret.yaml && kubectl apply -f kubernetes/pvc.yaml && kubectl apply -f kubernetes/service.yaml && kubectl apply -f kubernetes/deployment.yaml
```
