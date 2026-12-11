# Local Kubernetes Deployment and Service Guide

This is the simplest Kubernetes version of the app:

- 4 Kubernetes Deployments
- 4 Kubernetes Services
- No Ingress
- No ConfigMap
- No Secret
- No persistent volume

Use this for local testing or learning. The database data will disappear when the database pod is recreated.

## Application Components

| Compose service | Kubernetes Deployment | Service name | Port |
|---|---|---|---:|
| `frontend` | `frontend` | `frontend` | 4173 |
| `api` | `api` | `api` | 3000 |
| `database` | `database` | `database` | 5432 |
| `web` | `web` | `web` | 80 |

## 1. Build or Pull the Images Locally

Run these commands from the project root. The frontend, API, and Nginx images are built locally. PostgreSQL uses the public image, so pull it rather than building it.

```bash
docker build -t classroom-frontend:v1 ./frontend
docker build -t classroom-api:v1 ./backend
docker build -t classroom-web:v1 ./nginx
docker pull postgres:17-alpine
docker images
```

The Nginx Dockerfile is at `nginx/Dockerfile`; it copies the existing `nginx/default.conf` into the Nginx image.

For Docker Desktop Kubernetes, locally built Docker images are available to the cluster. If using Minikube, load them into Minikube:

```bash
minikube image load classroom-frontend:v1
minikube image load classroom-api:v1
minikube image load classroom-web:v1
minikube image load postgres:17-alpine
```

## 2. Create `k8s/app.yaml`

Create one file containing all Deployments and Services.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database
spec:
  replicas: 1
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
        - name: postgres
          image: postgres:17-alpine
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_DB
              value: classroom
            - name: POSTGRES_USER
              value: classroom
            - name: POSTGRES_PASSWORD
              value: classroom-demo-only
---
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  selector:
    app: database
  ports:
    - port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 1
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: classroom-api:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          env:
            - name: DB_HOST
              value: database
            - name: DB_PORT
              value: "5432"
            - name: DB_NAME
              value: classroom
            - name: DB_USER
              value: classroom
            - name: DB_PASSWORD
              value: classroom-demo-only
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector:
    app: api
  ports:
    - port: 3000
      targetPort: 3000
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: frontend
          image: classroom-frontend:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 4173
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  selector:
    app: frontend
  ports:
    - port: 4173
      targetPort: 4173
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: classroom-web:v1
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

The Nginx configuration stays simple:

```text
/api/*  -> api:3000
/*      -> frontend:4173
```

## 3. Deploy

```bash
kubectl apply -f k8s/app.yaml
```

Check all resources:

```bash
kubectl get deployments
kubectl get services
kubectl get pods
```

## 4. Open the App

If your Kubernetes environment provides an external LoadBalancer:

```bash
kubectl get service web
```

Open the address shown in `EXTERNAL-IP`.

On Docker Desktop, Minikube, or a local cluster:

```bash
kubectl port-forward service/web 8081:80
```

Open:

```text
http://localhost:8081
```

## 5. Test

```bash
curl http://localhost:8081/api/notes

curl -X POST http://localhost:8081/api/notes \
  -H "Content-Type: application/json" \
  -d '{"body":"Hello Kubernetes"}'
```

## 6. Troubleshooting

```bash
kubectl get pods
kubectl logs deployment/api
kubectl logs deployment/database
kubectl logs deployment/web
kubectl describe pod POD_NAME
```

If the API restarts or reports database errors, wait for PostgreSQL to start, then check the API logs.
