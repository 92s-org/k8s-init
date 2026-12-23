# Init Containers and External Secrets Operator

## What this is / why it matters
An application often needs some work done **before** it starts: wait for the database, prepare a file, fetch a password. If we put that work in the app image, the image gets bigger and needs extra tools and permissions. An **init container** does this work separately and exits. Only then does the app start.

Fetching secrets is a common example. Kubernetes Secrets written in YAML are only base64 encoded, not encrypted, so they must not be committed to Git. The real value should stay in a secret store like **AWS Secrets Manager**. This note covers two ways to bring it to our pods:

1. **Init container**: each pod fetches the secret when it starts.
2. **External Secrets Operator (ESO)**: one operator fetches secrets for all apps. This is the better fit when there are many services, like RoboShop.

---

# Part 1: Init containers

## How it works
- Init containers run **one by one, in order**. The next one starts only after the previous one exits with code 0.
- The main container starts only after all of them are completed.
- If one fails, kubelet retries it until it succeeds. With `restartPolicy: Never`, the pod is marked Failed.
- They have their own image, so tools like `aws` or `git` don't go into the app image.
- They can't set environment variables in the main container. They share data only through a **volume**, usually `emptyDir`.

### Init container vs sidecar

| | Init container | Sidecar |
|---|---|---|
| When it runs | Before the main container | Along with the main container |
| Must it finish? | Yes | No, it keeps running |
| Use | Wait for DB, fetch secrets, migration | Log shipping, proxy |

Native sidecars are also written under `initContainers`, with `restartPolicy: Always`.

### When does it run again?

| What happens | Init container runs again? | `emptyDir` data |
|---|---|---|
| Container restarts in the same pod (crash, liveness failure) | No | Still there |
| New pod (`rollout restart`, pod deleted, node drain, scaling) | Yes | New and empty |

### Common uses

| Use | Example |
|---|---|
| Wait for a dependency | Shipping waits for MySQL on 3306 |
| Fetch secrets or config | This lab |
| Database migration | Flyway or Liquibase before the new version starts |
| Fix volume permissions | `chown` an EBS volume for a non-root app |
| Download files | ML model from S3, plugins, Git repo |
| Add an agent | Copy a Java monitoring agent into a shared volume |

## Example 1: order and waiting

`init-containers/01-init-basics.yaml`
```yaml
# Init containers run one by one, before the main container starts.
# This pod stays in Init:0/2 until the service init-demo-db exists.
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
  namespace: roboshop
spec:
  initContainers:
  # 1st: wait for a dependency
  - name: wait-for-db
    image: busybox:1.28
    command: ["sh", "-c"]
    args:
    - |
      until nslookup init-demo-db.roboshop.svc.cluster.local; do
        echo "waiting for init-demo-db"
        sleep 3
      done
  # 2nd: runs only after the 1st one exits with 0
  - name: create-page
    image: busybox:1.28
    command: ["sh", "-c"]
    args:
    - echo "<h1>This page is created by init container</h1>" > /work/index.html
    volumeMounts:
    - name: html
      mountPath: /work
  # main container starts only after all init containers are completed
  containers:
  - name: nginx
    image: nginx:1.26
    ports:
    - containerPort: 80
    volumeMounts:
    - name: html
      mountPath: /usr/share/nginx/html
  volumes:
  - name: html
    emptyDir: {}
```

```bash
kubectl apply -f init-containers/01-init-basics.yaml
kubectl get pod init-demo -n roboshop                      # Init:0/2
kubectl logs init-demo -c wait-for-db -n roboshop

# create the dependency, now the pod starts
kubectl create service clusterip init-demo-db --tcp=3306:3306 -n roboshop
kubectl get pod init-demo -n roboshop -w
kubectl exec init-demo -c nginx -n roboshop -- curl -s localhost
```

## Example 2: fetch a secret from AWS Secrets Manager

```
Secrets Manager (roboshop/dev/rabbitmq)
      ▲
      │ 1. get-secret-value, using IAM role from Pod Identity
      │
init container ──2. writes──► emptyDir (RAM) ──3. reads──► main container
```

### Step 1: create the secret

```bash
export CLUSTER=roboshop-dev
export REGION=us-east-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)

# random password, so nobody types it
newpass() {
  aws secretsmanager get-random-password --region $REGION \
    --password-length 20 --exclude-punctuation \
    --query RandomPassword --output text
}

aws secretsmanager create-secret --region $REGION --name roboshop/dev/rabbitmq \
  --secret-string "{\"username\":\"roboshop\",\"password\":\"$(newpass)\"}"
```

### Step 2: give the pod permission
A pod gets AWS access through its **service account**. EKS Pod Identity connects the service account to an IAM role, so there are no access keys in the pod.

Install the agent, one time per cluster:

```bash
eksctl create addon --cluster $CLUSTER --region $REGION --name eks-pod-identity-agent
kubectl get pods -n kube-system | grep eks-pod-identity-agent
```

Create a policy for only this secret. Secrets Manager adds 6 random characters to the ARN, so we need `-*` at the end:

```bash
cat > secret-policy.json <<POLICY
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "arn:aws:secretsmanager:$REGION:$ACCOUNT:secret:roboshop/dev/rabbitmq-*"
  }]
}
POLICY

aws iam create-policy --policy-name roboshop-dev-rabbitmq-secret \
  --policy-document file://secret-policy.json
```

`init-containers/02-service-account.yaml`
```yaml
# Pods using this service account get the IAM role, through EKS Pod Identity.
# No annotation is needed here, the mapping is done on the AWS side.
apiVersion: v1
kind: ServiceAccount
metadata:
  name: rabbitmq-secret-reader
  namespace: roboshop
```

```bash
kubectl apply -f init-containers/02-service-account.yaml

eksctl create podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace roboshop \
  --service-account-name rabbitmq-secret-reader \
  --role-name roboshop-dev-rabbitmq-secret \
  --permission-policy-arns arn:aws:iam::$ACCOUNT:policy/roboshop-dev-rabbitmq-secret
```

### Step 3: read the secret as a file

`init-containers/03-secret-pod.yaml`
```yaml
# Init container fetches the secret, nginx reads it from the shared volume
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
  namespace: roboshop
spec:
  serviceAccountName: rabbitmq-secret-reader
  initContainers:
  - name: fetch-secret
    image: amazon/aws-cli:2.44.7
    env:
    - name: AWS_REGION
      value: us-east-1
    # image entrypoint is "aws", we override it to run a shell
    command: ["sh", "-c"]
    args:
    - |
      aws sts get-caller-identity
      aws secretsmanager get-secret-value \
        --secret-id roboshop/dev/rabbitmq \
        --query SecretString --output text > /secrets/rabbitmq.json || exit 1
      echo "secret is fetched"
    volumeMounts:
    - name: secrets
      mountPath: /secrets
  containers:
  - name: nginx
    image: nginx:1.26
    volumeMounts:
    - name: secrets
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: secrets
    emptyDir:
      medium: Memory # stays in RAM, not written to node disk
      sizeLimit: 1Mi
```

```bash
kubectl apply -f init-containers/03-secret-pod.yaml
kubectl logs secret-demo -c fetch-secret -n roboshop       # shows the IAM role in use
kubectl exec secret-demo -c nginx -n roboshop -- cat /secrets/rabbitmq.json
```

### Step 4: use it in RoboShop
RabbitMQ and payment need environment variables, not a JSON file. So the init container writes `export` lines to a file, and the main container loads that file before starting the app.

`command` replaces the image's ENTRYPOINT and CMD, so we must start the app ourselves. `exec` makes the app PID 1, so it gets the stop signal directly.

`init-containers/04-rabbitmq.yaml`
```yaml
# Same as k8s-roboshop/rabbitmq, but there is no Kubernetes Secret now
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
  namespace: roboshop
  labels:
    project: roboshop
    component: rabbitmq
    tier: db
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: rabbitmq
      tier: db
  template:
    metadata:
      labels:
        project: roboshop
        component: rabbitmq
        tier: db
    spec:
      serviceAccountName: rabbitmq-secret-reader
      initContainers:
      - name: fetch-secret
        image: amazon/aws-cli:2.44.7
        env:
        - name: AWS_REGION
          value: us-east-1
        command: ["sh", "-c"]
        args:
        - |
          SECRET=$(aws secretsmanager get-secret-value \
            --secret-id roboshop/dev/rabbitmq \
            --query SecretString --output text) || exit 1

          # @sh adds quotes, so special characters in the password are safe
          echo "$SECRET" | jq -r '
            "export RABBITMQ_DEFAULT_USER=" + (.username | @sh),
            "export RABBITMQ_DEFAULT_PASS=" + (.password | @sh)
          ' > /secrets/app.env || exit 1
          echo "secret is fetched"
        volumeMounts:
        - name: secrets
          mountPath: /secrets
      containers:
      - name: rabbitmq
        image: rabbitmq:3.13
        # load the variables, then start the same process the image starts
        command: ["sh", "-c"]
        args:
        - . /secrets/app.env && exec docker-entrypoint.sh rabbitmq-server
        volumeMounts:
        - name: secrets
          mountPath: /secrets
          readOnly: true
      volumes:
      - name: secrets
        emptyDir:
          medium: Memory
          sizeLimit: 1Mi
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: roboshop
spec:
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: rabbitmq
    tier: db
  ports:
  - protocol: TCP
    port: 5672 # service port
    targetPort: 5672 # container port
```

`init-containers/05-payment.yaml`
```yaml
# Same as k8s-roboshop/payment, but AMQP_USER and AMQP_PASS are removed
# from the ConfigMap, and there is no Kubernetes Secret now
apiVersion: v1
kind: ConfigMap
metadata:
  name: payment
  namespace: roboshop
data:
  CART_HOST: "cart"
  CART_PORT: "8080"
  USER_HOST: "user"
  USER_PORT: "8080"
  AMQP_HOST: "rabbitmq"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment
  namespace: roboshop
  labels:
    project: roboshop
    component: payment
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: payment
      tier: backend
  template:
    metadata:
      labels:
        project: roboshop
        component: payment
        tier: backend
    spec:
      serviceAccountName: rabbitmq-secret-reader
      initContainers:
      - name: fetch-secret
        image: amazon/aws-cli:2.44.7
        env:
        - name: AWS_REGION
          value: us-east-1
        command: ["sh", "-c"]
        args:
        - |
          SECRET=$(aws secretsmanager get-secret-value \
            --secret-id roboshop/dev/rabbitmq \
            --query SecretString --output text) || exit 1

          # @sh adds quotes, so special characters in the password are safe
          echo "$SECRET" | jq -r '
            "export AMQP_USER=" + (.username | @sh),
            "export AMQP_PASS=" + (.password | @sh)
          ' > /secrets/app.env || exit 1
          echo "secret is fetched"
        volumeMounts:
        - name: secrets
          mountPath: /secrets
      containers:
      - name: payment
        image: joindevops/payment:1.0.0
        # load the variables, then run the same CMD as in payment/Dockerfile
        command: ["sh", "-c"]
        args:
        - . /secrets/app.env && exec gunicorn --config gunicorn.conf.py --no-control-socket payment:app
        envFrom:
        - configMapRef:
            name: payment
        volumeMounts:
        - name: secrets
          mountPath: /secrets
          readOnly: true
        resources:
          requests:
            cpu: "50m"
            memory: "128Mi"
          limits:
            cpu: "75m"
            memory: "256Mi"
      volumes:
      - name: secrets
        emptyDir:
          medium: Memory
          sizeLimit: 1Mi
---
apiVersion: v1
kind: Service
metadata:
  name: payment
  namespace: roboshop
spec:
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: payment
    tier: backend
  ports:
  - protocol: TCP
    port: 8080 # service port
    targetPort: 8080 # container port
```

This replaces the running RabbitMQ pod. It has no volume in our lab, so its data is lost.

```bash
kubectl apply -f init-containers/04-rabbitmq.yaml
kubectl rollout status deployment/rabbitmq -n roboshop
kubectl apply -f init-containers/05-payment.yaml
kubectl rollout status deployment/payment -n roboshop

# must show "rabbitmq": true. A 503 error means payment cannot connect to RabbitMQ
kubectl exec deploy/payment -c payment -n roboshop -- wget -qO- localhost:8080/health
```

### Can we delete the file after loading it?
We can, but we should not. If the container restarts in the same pod, the init container does not run again. The file is gone, so the pod goes into `CrashLoopBackOff`. It also adds little security, because the password is still in the app's environment (`/proc/1/environ`). It is better to limit who can `exec` into pods, using RBAC.

### Limitations of this method
- Every deployment needs the init container, the volume and a custom `command`.
- We must know the start command of every image.
- Every app needs AWS permission.
- The secret is fetched only when a new pod is created.

With many services this is a lot of repeated YAML. ESO solves this.

---

# Part 2: External Secrets Operator

## How it works
ESO reads secrets from AWS and creates normal Kubernetes Secrets. Apps use `secretRef` as usual and don't know about AWS.

```
AWS Secrets Manager         ExternalSecret     Kubernetes Secret     Deployment
roboshop/dev/mysql     ──►  mysql         ──►  mysql            ──►  mysql
                       ──►  shipping      ──►  shipping         ──►  shipping
roboshop/dev/rabbitmq  ──►  rabbitmq      ──►  rabbitmq         ──►  rabbitmq
                       ──►  payment       ──►  payment          ──►  payment
```

| Resource | Meaning |
|---|---|
| SecretStore | **Where** the secrets are: AWS Secrets Manager, us-east-1 |
| ExternalSecret | **What** to fetch, and which Kubernetes Secret to create |

These are CRDs, and ESO is the operator that watches them. MySQL and shipping read the same value from AWS, so their passwords always match.

### Step 1: create the MySQL secret
`roboshop/dev/rabbitmq` is already there from Part 1. Use the same terminal, because we need `newpass` and the variables.

```bash
aws secretsmanager create-secret --region $REGION --name roboshop/dev/mysql \
  --secret-string "{\"root_password\":\"$(newpass)\",\"shipping_password\":\"$(newpass)\"}"
```

### Step 2: IAM permission for ESO
The role is for ESO's service account, not for the apps. It can read only `roboshop/dev/*`.

```bash
cat > eso-policy.json <<POLICY
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "secretsmanager:GetSecretValue",
    "Resource": "arn:aws:secretsmanager:$REGION:$ACCOUNT:secret:roboshop/dev/*"
  }]
}
POLICY

aws iam create-policy --policy-name roboshop-dev-eso \
  --policy-document file://eso-policy.json

eksctl create podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace external-secrets \
  --service-account-name external-secrets \
  --role-name roboshop-dev-eso \
  --permission-policy-arns arn:aws:iam::$ACCOUNT:policy/roboshop-dev-eso
```

### Step 3: install ESO

```bash
helm repo add external-secrets https://charts.external-secrets.io
helm repo update
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets --create-namespace \
  --set serviceAccount.name=external-secrets --wait

helm list -n external-secrets          # note the version, pin it with --version in real projects
kubectl get pods -n external-secrets
kubectl get crd | grep external-secrets.io
```

### Step 4: create the SecretStore

`external-secrets/01-secret-store.yaml`
```yaml
# Which provider and region to use. There is no auth section here, so ESO uses
# the IAM role given to its own pod through EKS Pod Identity.
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: aws-secrets
  namespace: roboshop
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
```

```bash
kubectl apply -f external-secrets/01-secret-store.yaml
kubectl get secretstore -n roboshop    # STATUS Valid, READY True
```

`Valid` means ESO got AWS credentials. It does not check the permission on each secret.

### Step 5: remove the old setup
This deletes the running MySQL and RabbitMQ pods. They have no volume in our lab, so their data is lost. Don't do this where the data matters.

```bash
kubectl delete deployment mysql shipping rabbitmq payment -n roboshop --ignore-not-found
kubectl delete secret mysql shipping rabbitmq payment -n roboshop --ignore-not-found
```

MySQL must be new, because it sets passwords only on first start with an empty data directory.

### Step 6: the manifests

`external-secrets/02-mysql.yaml`
```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: mysql
  namespace: roboshop
spec:
  refreshInterval: 1h # check AWS every 1 hour
  secretStoreRef:
    name: aws-secrets
    kind: SecretStore
  target:
    name: mysql # ESO creates a Kubernetes Secret with this name
  data:
  - secretKey: MYSQL_ROOT_PASSWORD # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/mysql # secret name in AWS
      property: root_password # key inside the JSON
  - secretKey: MYSQL_PASSWORD # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/mysql # secret name in AWS
      property: shipping_password # key inside the JSON
---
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
        env:
        # MySQL image creates this user on first start, with MYSQL_PASSWORD
        - name: MYSQL_USER
          value: shipping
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
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: mysql
    tier: db
  ports:
  - protocol: TCP
    port: 3306 # service port
    targetPort: 3306 # container port
```

Shipping also has an init container, which waits for MySQL.

`external-secrets/03-shipping.yaml`
```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: shipping
  namespace: roboshop
spec:
  refreshInterval: 1h # check AWS every 1 hour
  secretStoreRef:
    name: aws-secrets
    kind: SecretStore
  target:
    name: shipping # ESO creates a Kubernetes Secret with this name
  data:
  - secretKey: DB_PASSWORD # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/mysql # secret name in AWS
      property: shipping_password # key inside the JSON
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: shipping
  namespace: roboshop
data:
  CART_ENDPOINT: "cart:8080"
  DB_HOST: "mysql"
  DB_USER: "shipping"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shipping
  namespace: roboshop
  labels:
    project: roboshop
    component: shipping
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: shipping
      tier: backend
  template:
    metadata:
      labels:
        project: roboshop
        component: shipping
        tier: backend
    spec:
      initContainers:
      - name: wait-for-mysql
        image: busybox:1.28
        command: ["sh", "-c"]
        args:
        - |
          until nc -z -w 2 mysql 3306; do
            echo "waiting for mysql"
            sleep 3
          done
      containers:
      - name: shipping
        image: joindevops/shipping:1.0.0
        envFrom:
        - configMapRef:
            name: shipping
        - secretRef:
            name: shipping
---
apiVersion: v1
kind: Service
metadata:
  name: shipping
  namespace: roboshop
spec:
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: shipping
    tier: backend
  ports:
  - protocol: TCP
    port: 8080 # service port
    targetPort: 8080 # container port
```

RabbitMQ and payment have no init container, volume or custom `command` now.

`external-secrets/04-rabbitmq.yaml`
```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: rabbitmq
  namespace: roboshop
spec:
  refreshInterval: 1h # check AWS every 1 hour
  secretStoreRef:
    name: aws-secrets
    kind: SecretStore
  target:
    name: rabbitmq # ESO creates a Kubernetes Secret with this name
  data:
  - secretKey: RABBITMQ_DEFAULT_USER # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/rabbitmq # secret name in AWS
      property: username # key inside the JSON
  - secretKey: RABBITMQ_DEFAULT_PASS # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/rabbitmq # secret name in AWS
      property: password # key inside the JSON
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rabbitmq
  namespace: roboshop
  labels:
    project: roboshop
    component: rabbitmq
    tier: db
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: rabbitmq
      tier: db
  template:
    metadata:
      labels:
        project: roboshop
        component: rabbitmq
        tier: db
    spec:
      containers:
      - name: rabbitmq
        image: rabbitmq:3.13
        envFrom:
        - secretRef:
            name: rabbitmq
---
apiVersion: v1
kind: Service
metadata:
  name: rabbitmq
  namespace: roboshop
spec:
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: rabbitmq
    tier: db
  ports:
  - protocol: TCP
    port: 5672 # service port
    targetPort: 5672 # container port
```

`external-secrets/05-payment.yaml`
```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: payment
  namespace: roboshop
spec:
  refreshInterval: 1h # check AWS every 1 hour
  secretStoreRef:
    name: aws-secrets
    kind: SecretStore
  target:
    name: payment # ESO creates a Kubernetes Secret with this name
  data:
  - secretKey: AMQP_USER # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/rabbitmq # secret name in AWS
      property: username # key inside the JSON
  - secretKey: AMQP_PASS # key in Kubernetes Secret
    remoteRef:
      key: roboshop/dev/rabbitmq # secret name in AWS
      property: password # key inside the JSON
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: payment
  namespace: roboshop
data:
  CART_HOST: "cart"
  CART_PORT: "8080"
  USER_HOST: "user"
  USER_PORT: "8080"
  AMQP_HOST: "rabbitmq"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment
  namespace: roboshop
  labels:
    project: roboshop
    component: payment
    tier: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      project: roboshop
      component: payment
      tier: backend
  template:
    metadata:
      labels:
        project: roboshop
        component: payment
        tier: backend
    spec:
      containers:
      - name: payment
        image: joindevops/payment:1.0.0
        envFrom:
        - configMapRef:
            name: payment
        - secretRef:
            name: payment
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
  name: payment
  namespace: roboshop
spec:
  # this service will go and find the pods with below selector labels
  selector:
    project: roboshop
    component: payment
    tier: backend
  ports:
  - protocol: TCP
    port: 8080 # service port
    targetPort: 8080 # container port
```

### Step 7: deploy and verify

```bash
kubectl apply -f external-secrets/02-mysql.yaml -f external-secrets/03-shipping.yaml
kubectl apply -f external-secrets/04-rabbitmq.yaml -f external-secrets/05-payment.yaml

kubectl get externalsecret -n roboshop      # STATUS SecretSynced, READY True
kubectl get pods -n roboshop
```

You may see `CreateContainerConfigError` for a few seconds, because the pod started before ESO created the Secret. It recovers by itself.

```bash
# shipping user can log in to MySQL with the password from AWS
kubectl exec deploy/mysql -n roboshop -- \
  sh -c 'mysql -ushipping -p"$MYSQL_PASSWORD" -e "select count(*) from cities.cities"'

# shipping can read from MySQL
kubectl exec deploy/shipping -c shipping -n roboshop -- wget -qO- localhost:8080/count

# payment can log in to RabbitMQ
kubectl exec deploy/payment -n roboshop -- wget -qO- localhost:8080/health
```

### Step 8: change a password (rotation)

```bash
aws secretsmanager put-secret-value --region $REGION --secret-id roboshop/dev/rabbitmq \
  --secret-string "{\"username\":\"roboshop\",\"password\":\"$(newpass)\"}"

# don't wait 1 hour, sync now
kubectl annotate externalsecret rabbitmq payment -n roboshop force-sync=$(date +%s) --overwrite
kubectl get externalsecret -n roboshop
```

The Kubernetes Secret is new now, but the pods still have the old password. Environment variables are set only when a container starts, so restart them:

```bash
kubectl rollout restart deployment/rabbitmq -n roboshop
kubectl rollout status deployment/rabbitmq -n roboshop
kubectl rollout restart deployment/payment -n roboshop
```

In real projects, Stakater Reloader can do this restart automatically.

This works for RabbitMQ only because it has no volume here. A database with a volume, or RDS, keeps its old password. There you must also change it in the database (`ALTER USER`), or use Secrets Manager rotation.

---

# Which one to use?

| | Init container | ESO |
|---|---|---|
| Extra installation | No | Operator |
| Change in each app | Init container, volume, `command` | Nothing, normal `secretRef` |
| Who has the AWS role | Each app | Only ESO |
| Kubernetes Secret in etcd | Not created | Created, so protect it with RBAC |
| AWS is down | New pods can't start | New pods start, the Secret is already there |
| New value from AWS | Create a new pod | Automatic sync, then restart pods |

Other options: **Secrets Store CSI Driver** when secrets must not be stored in etcd, or the **AWS SDK** in the app code when you own the code.

## Common problems and how to solve them
- **Pod stays in `Init:0/1`**: the init container is still running. Check `kubectl logs <pod> -c <init-container> -n roboshop`.
- **`Init:Error` or `Init:CrashLoopBackOff`**: the init container failed. Check the same logs.
- **AccessDenied with the node role name**: Pod Identity is not used. Check the agent, namespace and service account name. If the association was created after the pod, create the pod again.
- **AccessDenied with the correct role**: the policy ARN, region or secret name does not match.
- **SecretStore is not Ready**: ESO has no AWS credentials. Check the association, then run `kubectl rollout restart deployment/external-secrets -n external-secrets`.
- **`SecretSyncedError`**: run `kubectl describe externalsecret <name> -n roboshop`. Usually it is a permission problem, or a wrong `key` or `property`.
- **`CreateContainerConfigError` for a long time**: the Kubernetes Secret is not created. Check the ExternalSecret.
- **Access denied for user 'shipping'**: MySQL was started earlier with another password. Delete the MySQL pod.
- **Password looks correct but login fails**: the value has a newline. Use `echo -n "value" | base64`, or `stringData`.

## Cleanup

```bash
# Part 2
kubectl delete -f external-secrets/05-payment.yaml -f external-secrets/04-rabbitmq.yaml
kubectl delete -f external-secrets/03-shipping.yaml -f external-secrets/02-mysql.yaml
kubectl delete -f external-secrets/01-secret-store.yaml
helm uninstall external-secrets -n external-secrets
eksctl delete podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace external-secrets --service-account-name external-secrets
aws iam delete-policy --policy-arn arn:aws:iam::$ACCOUNT:policy/roboshop-dev-eso

# Part 1
kubectl delete pod init-demo secret-demo -n roboshop
kubectl delete service init-demo-db -n roboshop
kubectl delete -f init-containers/02-service-account.yaml
eksctl delete podidentityassociation --cluster $CLUSTER --region $REGION \
  --namespace roboshop --service-account-name rabbitmq-secret-reader
aws iam delete-policy --policy-arn arn:aws:iam::$ACCOUNT:policy/roboshop-dev-rabbitmq-secret

# secrets in AWS
aws secretsmanager delete-secret --region $REGION --secret-id roboshop/dev/mysql
aws secretsmanager delete-secret --region $REGION --secret-id roboshop/dev/rabbitmq
```

In AWS, a deleted secret stays for 30 days, and you can't create the same name until then. To use it again, run `aws secretsmanager restore-secret --region $REGION --secret-id <name>`.

## Key takeaways
- Init containers run in order, before the main container, and each one must exit with code 0.
- They share data with the main container only through a volume.
- They run again for a new pod, not for a container restart.
- Pods get AWS access through a service account and an IAM role, never through access keys.
- ESO keeps the real value in AWS and creates a normal Kubernetes Secret, so the apps don't change.
- A changed password reaches the app only after a restart, with both methods.

### Interview questions
1. What is the difference between an init container and a sidecar?
2. A pod is in `Init:1/3`. What does it mean, and how do you debug it?
3. The main container crashed and restarted. Will the init container run again?
4. How does an init container pass data to the main container?
5. How does a pod read AWS Secrets Manager without access keys?
6. What is the difference between SecretStore and ExternalSecret?
7. You changed the secret in AWS, but the app still uses the old password. Why?
8. Three replicas each run a database migration in an init container. What can go wrong?