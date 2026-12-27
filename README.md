# Run EasyCRUD on EC2

## 1. Install Docker

Install and start Docker on your EC2 instance.

## 2. Start MariaDB and create the database

Start the MariaDB container:

```bash
docker run -d --name mariadb -p 3306:3306 -e MARIADB_ROOT_PASSWORD=admin -v data:/var/lib/mysql mariadb
```

Enter the database container:

```bash
docker exec -it mariadb mariadb -uroot -padmin
```

At the MariaDB prompt, create the database:

```sql
CREATE DATABASE student_db;
```

Type `exit` to leave MariaDB.

## 3. Start the backend

```bash
docker run -d --name backend -p 8080:8080 bunnyop/crud:backend
```

## 4. Start the frontend

```bash
docker run -d --name frontend -p 80:80 bunnyop/crud:frontend
```

## 5. Create a network

The frontend and backend containers need the same Docker network so they can communicate. Without it, the frontend can't send registration data to the backend.

```bash
docker network create student-registration
docker network connect --alias backend student-registration <backend-container-name>
docker network connect student-registration <frontend-container-name>
```

## 6. Open the application

Allow HTTP traffic on port `80` in the EC2 security group, then open `http://<EC2-PUBLIC-IP>` in your browser.

---

# Run EasyCRUD on EKS

```text
Browser → frontend Service → frontend Pod → backend Service → backend Pod → mariadb Service → MariaDB Pod
```

## 1. Write the three files

Make a folder with `mkdir k8s && cd k8s`, then create each file with `nano <filename>`.

### `mariadb.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
stringData:
  password: admin            # for practice only
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mariadb
spec:
  replicas: 1                # run one copy
  selector:
    matchLabels:
      app: mariadb           # manage Pods with this label
  template:                  # the blueprint for each Pod
    metadata:
      labels:
        app: mariadb         # the label put on the Pod
    spec:
      containers:
        - name: mariadb
          image: mariadb
          ports:
            - containerPort: 3306
          env:
            - name: MARIADB_ROOT_PASSWORD
              valueFrom:
                secretKeyRef:        # read it from the Secret
                  name: db-secret
                  key: password
            - name: MARIADB_DATABASE # creates the database for you
              value: student_db
---
apiVersion: v1
kind: Service
metadata:
  name: mariadb              # other Pods reach it by this name
spec:
  selector:
    app: mariadb             # send traffic to these Pods
  ports:
    - port: 3306             # port on the Service
      targetPort: 3306       # port in the container
```

### `backend.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: backend
          image: bunnyop/crud:backend
          ports:
            - containerPort: 8080
          env:               # these override the database settings in the app
            - name: SPRING_DATASOURCE_URL
              value: jdbc:mariadb://mariadb:3306/student_db
            - name: SPRING_DATASOURCE_USERNAME
              value: root
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: password
---
apiVersion: v1
kind: Service
metadata:
  name: backend              # same job as your --alias backend
spec:
  selector:
    app: backend
  ports:
    - port: 8080
      targetPort: 8080
```

### `frontend.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 2                # two copies, so one can fail safely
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
          image: bunnyop/crud:frontend
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  type: LoadBalancer         # ask AWS for a public address
  selector:
    app: frontend
  ports:
    - port: 80
      targetPort: 80
```

## 2. Deploy

```bash
kubectl apply -f mariadb.yaml
kubectl apply -f backend.yaml
kubectl apply -f frontend.yaml
kubectl get pods
```

## 3. Open the app

```bash
kubectl get service frontend
```

## 4. Delete everything

```bash
kubectl delete -f frontend.yaml -f backend.yaml -f mariadb.yaml
```
