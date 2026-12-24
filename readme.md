# Init Containers and External Secrets Operator

## 1. Init containers

An init container runs **before** the main container. It does some work and exits. Only then does the main container start.

- If there are many init containers, they run one by one, in order.
- Each one must finish with exit code 0. If it fails, Kubernetes tries again, and the main container does not start.
- They run again when a new pod is created, but not when only the main container restarts.

**Uses:** check whether a dependency is reachable, prepare config files, run database migrations, fix volume permissions, download files.

| | Init container | Sidecar |
|---|---|---|
| When it runs | Before the main container | Along with the main container |
| Must it finish? | Yes | No, it keeps running |

## 2. Example: catalogue checks MongoDB

Catalogue needs MongoDB. The init container checks whether MongoDB is reachable on port 27017. Catalogue starts only after that.

```
catalogue pod
  init container ──► is mongodb:27017 open? ── no ──► wait 3 seconds, check again
                                            └─ yes ─► exit 0 ──► catalogue starts
```

`mongodb.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongodb
  namespace: roboshop
  labels:
    project: roboshop
    component: mongodb
    tier: db
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: mongodb
      tier: db
  template:
    metadata:
      labels:
        project: roboshop
        component: mongodb
        tier: db
    spec:
      containers:
      - name: mongodb
        image: joindevops/mongodb:1.0.0
        resources:
          requests:
            cpu: "50m"
            memory: "128Mi"
          limits:
            cpu: "75m"
            memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: mongodb
  namespace: roboshop
spec:
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: mongodb
    tier: db
  ports:
  - protocol: TCP
    port: 27017 # service port
    targetPort: 27017 # container port
```

`catalogue.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: catalogue
  namespace: roboshop
data:
  MONGO_URL: mongodb://mongodb:27017/catalogue
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogue
  namespace: roboshop
  labels:
    project: roboshop
    component: catalogue
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: catalogue
      tier: backend
  template:
    metadata:
      labels:
        project: roboshop
        component: catalogue
        tier: backend
    spec:
      initContainers:
      - name: check-mongodb
        image: busybox:1.28
        command: ["sh", "-c"]
        args:
        - |
          until nc -z -w 2 mongodb 27017; do
            echo "waiting for mongodb on 27017"
            sleep 3
          done
          echo "mongodb is reachable"
      containers:
      - name: catalogue
        image: joindevops/catalogue:1.0.0
        ports:
        - name: liveness-port
          containerPort: 8080
        # we are giving 5 minutes to start the application
        startupProbe:
          httpGet:
            path: /health
            port: liveness-port
          failureThreshold: 30 # if it fails for 30 times, then app is not able to start
          periodSeconds: 10
        # this is for restarting if something wrong
        livenessProbe:
          httpGet:
            path: /health
            port: liveness-port
          failureThreshold: 1
          periodSeconds: 10
        # this removes pod from service endpoint, if readiness is failed
        readinessProbe:
          httpGet:
            path: /health
            port: liveness-port
          failureThreshold: 1
          periodSeconds: 10
          initialDelaySeconds: 5 # after startup, it waits for 5seconds
        envFrom:
        - configMapRef:
            name: catalogue
        resources:
          requests:
            cpu: "50m"
            memory: "128Mi"
          limits:
            cpu: "75m"
            memory: "256Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: catalogue
  namespace: roboshop
spec:
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: catalogue
    tier: backend
  ports:
  - protocol: TCP
    port: 8080 # service port
    targetPort: 8080 # container port
```

### Understand the check

```bash
until nc -z -w 2 mongodb 27017; do
```

| Part | Meaning |
|---|---|
| `until` | Repeat until the command succeeds |
| `nc -z` | Only check whether the port is open, send no data |
| `-w 2` | Wait at most 2 seconds |
| `mongodb 27017` | Kubernetes Service name and port |

### Run it

Start catalogue first, so we can see it waiting:

```bash
kubectl create namespace roboshop      # skip if it is already there

# start clean. MongoDB data is lost, there is no volume
kubectl delete deployment catalogue mongodb -n roboshop --ignore-not-found
kubectl delete service mongodb -n roboshop --ignore-not-found

kubectl apply -f catalogue.yaml
kubectl get pods -n roboshop -l component=catalogue            # Init:0/1
kubectl logs deploy/catalogue -c check-mongodb -n roboshop     # waiting for mongodb
```

Now start MongoDB and watch catalogue:

```bash
kubectl apply -f mongodb.yaml
kubectl get pods -n roboshop -l component=catalogue -w
```

`Init:0/1` → `PodInitializing` → `Running`

This checks only the port, and only at startup. If MongoDB goes down later, the readiness probe and the application's retry logic should handle it.

## 3. Can we fetch secrets using init containers?

Yes. The init container can read a secret from AWS Secrets Manager and write it to a shared volume. The main container then reads that file. **But it is not recommended when we have many services:**

- Every deployment needs the init container, the volume and the volume mounts.
- The main container needs an extra script to load the file as environment variables.
- Every application needs AWS permission.
- If the secret changes in AWS, we must create new pods to fetch it.

For 10 services, we repeat all this 10 times. So we use the **External Secrets Operator**.

## 4. External Secrets Operator (ESO)

ESO reads secrets from AWS and creates normal Kubernetes Secrets. The application uses `secretRef` as usual, and there is no change in the image.

```
ExternalSecret ──► SecretStore ──► Service account ──► IAM role ──► AWS Secrets Manager
      │
      └── ESO creates the Kubernetes Secret ──► MySQL pod (secretRef)
```

| Resource | Meaning |
|---|---|
| SecretStore | **Where** and **who**: provider, region, service account |
| ExternalSecret | **What**: which AWS secret, and which Kubernetes Secret to create |
| ESO controller | Does the work. It reads both, fetches the value and creates the Secret |

### Prerequisites

- `aws`, `eksctl`, `helm` and `kubectl` are installed and connected to the cluster
- IAM OIDC provider is enabled for the cluster:

```bash
export CLUSTER=roboshop-dev
export REGION=us-east-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)

eksctl utils associate-iam-oidc-provider --cluster $CLUSTER --region $REGION --approve
```

### Step 1: create the secret in AWS

Skip this if the secret is already there. This password is only for the lab. In real projects don't type it in a command, because it stays in the shell history.

```bash
aws secretsmanager create-secret --region $REGION \
  --name roboshop/dev/mysql_root_password \
  --secret-string '{"MYSQL_ROOT_PASSWORD":"RoboShop@1"}'
```

### Step 2: create the IAM policy

It can read only this one secret. AWS adds 6 random characters to the secret ARN, so we need `-*` at the end.

```bash
cat > mysql-secret-policy.json <<POLICY
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "arn:aws:secretsmanager:$REGION:$ACCOUNT:secret:roboshop/dev/mysql_root_password-*"
  }]
}
POLICY

aws iam create-policy --policy-name mysql-secret-reader \
  --policy-document file://mysql-secret-policy.json
```

### Step 3: create the service account with the IAM role

```bash
eksctl create iamserviceaccount \
  --cluster=$CLUSTER \
  --region=$REGION \
  --namespace=roboshop \
  --name=roboshop-mysql \
  --attach-policy-arn=arn:aws:iam::$ACCOUNT:policy/mysql-secret-reader \
  --override-existing-serviceaccounts \
  --approve

kubectl get sa roboshop-mysql -n roboshop -o yaml | grep role-arn
```

You must see the `role-arn` line.

### Step 4: install ESO

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
helm install external-secrets external-secrets/external-secrets \
  --version 3.0.0 \
  -n external-secrets --create-namespace --wait

kubectl get pods -n external-secrets
kubectl get crd | grep external-secrets.io
```

### Step 5: create the SecretStore

`01-secret-store.yaml`
```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: mysql
  namespace: roboshop
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
      auth:
        jwt:
          serviceAccountRef:
            name: roboshop-mysql # service account from step 3
```

```bash
kubectl apply -f 01-secret-store.yaml
kubectl get secretstore -n roboshop
```

STATUS must be `Valid`. If not, don't go to the next step.

### Step 6: create the ExternalSecret

`02-external-secret.yaml`
```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: mysql
  namespace: roboshop
spec:
  refreshInterval: 1h # check AWS every 1 hour
  secretStoreRef:
    name: mysql
    kind: SecretStore
  target:
    name: mysql # Kubernetes Secret created by ESO
  data:
  - secretKey: MYSQL_ROOT_PASSWORD # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/mysql_root_password # secret name in AWS
      property: MYSQL_ROOT_PASSWORD # key inside the JSON
```

```bash
kubectl delete secret mysql -n roboshop --ignore-not-found     # old Secret, if any
kubectl apply -f 02-external-secret.yaml
kubectl get externalsecret -n roboshop                         # SecretSynced
kubectl get secret mysql -n roboshop                           # we did not create this, ESO did
```

### Step 7: use it in MySQL

`03-mysql.yaml`
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
  namespace: roboshop
  labels:
    project: roboshop
    component: mysql
    tier: db
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: mysql
      tier: db
  template:
    metadata:
      labels:
        project: roboshop
        component: mysql
        tier: db
    spec:
      containers:
      - name: mysql
        image: joindevops/mysql:1.0.0
        envFrom:
        - secretRef:
            name: mysql
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
  namespace: roboshop
spec:
  selector:
    project: roboshop
    component: mysql
    tier: db
  ports:
  - protocol: TCP
    port: 3306 # service port
    targetPort: 3306 # container port
```

There is no init container, no volume and no service account here. It is a normal deployment.

```bash
# MySQL sets the password only on first start. Its data is lost, there is no volume
kubectl delete deployment mysql -n roboshop --ignore-not-found

kubectl apply -f 03-mysql.yaml
kubectl rollout status deployment/mysql -n roboshop
```

MySQL needs about 30 seconds to load its data. Then check:

```bash
kubectl exec deploy/mysql -n roboshop -- env | grep MYSQL_ROOT
kubectl exec -it deploy/mysql -n roboshop -- mysql -uroot -p
```

## 5. If the secret changes in AWS

ESO updates the Kubernetes Secret at the next refresh. The running pod still has the old value, because environment variables are set only when the container starts. So the pod must be restarted.

A database with a volume, or RDS, also keeps its old password. There we must change the password in the database too.

## 6. Troubleshooting

| Problem | What to check |
|---|---|
| Catalogue stays in `Init:0/1` | `kubectl logs <pod> -c check-mongodb -n roboshop`. Is the MongoDB **Service** created? Is the port 27017? |
| SecretStore `InvalidProviderConfig` | Service account is missing or has no `role-arn`. See `kubectl describe secretstore mysql -n roboshop` |
| ExternalSecret `SecretSyncedError` | SecretStore is not valid, wrong secret name or key, or the policy ARN doesn't match. See `kubectl describe externalsecret mysql -n roboshop` |
| MySQL pod `CreateContainerConfigError` | Kubernetes Secret `mysql` is not created yet |

## 7. Cleanup

```bash
kubectl delete -f 03-mysql.yaml -f 02-external-secret.yaml -f 01-secret-store.yaml
kubectl delete -f catalogue.yaml -f mongodb.yaml

helm uninstall external-secrets -n external-secrets --wait
kubectl delete namespace external-secrets

eksctl delete iamserviceaccount --cluster $CLUSTER --region $REGION \
  --namespace roboshop --name roboshop-mysql --wait
aws iam delete-policy --policy-arn arn:aws:iam::$ACCOUNT:policy/mysql-secret-reader
```

Keep the AWS secret if you will do the lab again. A deleted secret stays for 30 days, and you can't create the same name until then.

## Interview questions

1. What is an init container, and how is it different from a sidecar?
2. A pod is in `Init:0/1`. How do you debug it?
3. The main container restarted. Does the init container run again?
4. Why is ESO better than an init container for secrets?
5. What is the difference between SecretStore and ExternalSecret?
6. The secret is changed in AWS, but the app uses the old value. Why?