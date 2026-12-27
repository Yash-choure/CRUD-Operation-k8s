# AWS CloudShell Deployment Commands

The main [INSTRUCTION.md](INSTRUCTION.md) guide uses PowerShell for Windows.
AWS CloudShell runs Linux Bash, so use this file instead of the PowerShell
commands. The commands below cover the EKS connection, IAM OIDC setup, AWS
Load Balancer Controller installation, Kubernetes deployment, and testing.

## 1. Check CloudShell tools and AWS access

AWS CLI, `kubectl`, and Git are normally available in CloudShell:

```bash
aws --version
kubectl version --client
git --version
```

Install `eksctl` if it is missing:

```bash
if ! command -v eksctl >/dev/null 2>&1; then
  case "$(uname -m)" in
    x86_64) ARCH="amd64" ;;
    aarch64|arm64) ARCH="arm64" ;;
    *) echo "Unsupported CPU architecture: $(uname -m)" >&2; exit 1 ;;
  esac
  curl --silent --location \
    "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_${ARCH}.tar.gz" \
    | tar xz -C /tmp
  sudo mv /tmp/eksctl /usr/local/bin/eksctl
fi
eksctl version
```

Install Helm if it is missing:

```bash
if ! command -v helm >/dev/null 2>&1; then
  curl --silent --show-error https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 \
    | bash
fi
helm version
```

CloudShell already has AWS credentials. Do not run `aws configure` unless you
specifically need to use another profile. Confirm the current identity:

```bash
aws sts get-caller-identity
```

## 2. Set the cluster variables

Set these Bash variables to your EKS cluster name and AWS Region. Replace only
the values inside the quotes:

```bash
export CLUSTER_NAME="bu"
export REGION="ap-south-1"
export ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export VPC_ID="$(aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$REGION" \
  --query 'cluster.resourcesVpcConfig.vpcId' \
  --output text)"

echo "$CLUSTER_NAME"
echo "$REGION"
echo "$ACCOUNT_ID"
echo "$VPC_ID"
aws eks update-kubeconfig --name "$CLUSTER_NAME" --region "$REGION"
kubectl get nodes
```

Use the variable names exactly as shown in later commands. For example, use
`"${CLUSTER_NAME}"`, `"${REGION}"`, and `"${VPC_ID}"`. Do not write
`${bu}`, `${ap-south-1}`, or `${vpc-090941ad510601c52}`: Bash interprets the
text inside `${...}` as a variable name, so those forms expand incorrectly.

## 3. Clone the repository

```bash
cd ~
git clone https://github.com/Yash-choure/CRUD-Operation-k8s.git
cd CRUD-Operation-k8s
pwd
```

The current directory must contain `k8s`, `backend`, and `frontend`.

## 4. Prepare the application images

CloudShell is for deployment and does not provide a Docker daemon for building
these images. Build and push `bunnyop/crud:backend` and
`bunnyop/crud:frontend` from Docker Desktop, GitHub Actions, an EC2 Linux host,
or another CI runner before continuing.

If you use a different registry or image name, update these files before
applying the manifests:

```text
k8s/backend/backend.yaml
k8s/frontend/frontend.yaml
```

The frontend image must be built with:

```text
VITE_API_URL=/api
```

## 5. Enable IAM OIDC for EKS

Run this once for the cluster:

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster "$CLUSTER_NAME" \
  --region "$REGION" \
  --approve
```

Verify the provider:

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$REGION" \
  --query 'cluster.identity.oidc.issuer' \
  --output text
```

## 6. Create the AWS Load Balancer Controller IAM policy

Download the policy document:

```bash
curl --fail --location \
  --output /tmp/aws-load-balancer-controller-iam-policy.json \
  https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.14.1/docs/install/iam_policy.json
```

Create the policy. If AWS reports that it already exists, continue to the
verification command:

```bash
aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file:///tmp/aws-load-balancer-controller-iam-policy.json

aws iam get-policy \
  --policy-arn "arn:aws:iam::${ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy"
```

## 7. Create the controller IAM ServiceAccount

Run this command with `eksctl`, not `aws`. `iamserviceaccount` is an
`eksctl` subcommand and is not supported by the AWS CLI:

```bash
eksctl create iamserviceaccount \
  --cluster "$CLUSTER_NAME" \
  --region "$REGION" \
  --namespace kube-system \
  --name aws-load-balancer-controller \
  --attach-policy-arn "arn:aws:iam::${ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy" \
  --override-existing-serviceaccounts \
  --approve

kubectl -n kube-system get serviceaccount aws-load-balancer-controller -o yaml
```

If the command reports `no tasks`, do not continue to Helm yet. This means
`eksctl` found an existing CloudFormation iamserviceaccount stack and skipped
creation. The stack can contain the IAM role while the Kubernetes
ServiceAccount is missing. Verify that the Kubernetes ServiceAccount actually
exists first:

```bash
kubectl -n kube-system get serviceaccount aws-load-balancer-controller
```

If the ServiceAccount is missing, retrieve the role ARN and recreate only the
missing Kubernetes resource:

```bash
eksctl get iamserviceaccount \
  --cluster "$CLUSTER_NAME" \
  --region "$REGION" \
  --namespace kube-system

kubectl create serviceaccount \
  aws-load-balancer-controller \
  --namespace kube-system

read -r -p "Paste the ROLE ARN printed above: " ROLE_ARN

kubectl annotate serviceaccount \
  aws-load-balancer-controller \
  --namespace kube-system \
  eks.amazonaws.com/role-arn="$ROLE_ARN" \
  --overwrite

kubectl -n kube-system get serviceaccount aws-load-balancer-controller -o yaml
```

Do not delete the IAM role or CloudFormation stack when only the Kubernetes
ServiceAccount is missing. Do not continue to Helm until the final
verification succeeds.

## 8. Install the AWS Load Balancer Controller with Helm

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo update

helm upgrade --install aws-load-balancer-controller \
  eks/aws-load-balancer-controller \
  --namespace kube-system \
  --set "clusterName=${CLUSTER_NAME}" \
  --set "region=${REGION}" \
  --set "vpcId=${VPC_ID}" \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller

kubectl -n kube-system rollout status \
  deployment/aws-load-balancer-controller --timeout=180s
kubectl -n kube-system get pods \
  -l app.kubernetes.io/name=aws-load-balancer-controller
```

The controller requires correctly tagged subnets. Internet-facing subnets
normally have `kubernetes.io/role/elb=1`; internal subnets normally have
`kubernetes.io/role/internal-elb=1`.

## 9. Create the namespace and database Secret

Create the namespace:

```bash
kubectl apply -f ./k8s/namespace.yaml
```

Create the Secret without saving the password in the repository. Replace both
values with the same strong password:

```bash
read -r -s -p "MariaDB password: " DB_PASSWORD
echo
kubectl -n student-registration create secret generic mariadb-credentials \
  --from-literal="MARIADB_ROOT_PASSWORD=${DB_PASSWORD}" \
  --from-literal="DB_PASSWORD=${DB_PASSWORD}" \
  --dry-run=client -o yaml | kubectl apply -f -
unset DB_PASSWORD

kubectl -n student-registration get secret mariadb-credentials
```

The output must show `DATA 2`.

## 10. Apply the Kubernetes resources

Run this from the repository root:

```bash
kubectl apply -k ./k8s
```

Check the deployment:

```bash
kubectl -n student-registration get pods -o wide
kubectl -n student-registration rollout status statefulset/mariadb
kubectl -n student-registration rollout status deployment/backend
kubectl -n student-registration rollout status deployment/frontend
kubectl -n student-registration get svc
kubectl -n student-registration get ingress
```

The ALB can take several minutes to appear.

## 11. Get the ALB hostname and test the application

```bash
export ALB="$(kubectl -n student-registration get ingress student-registration \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')"
echo "$ALB"
```

If `ALB` is empty, wait and run the previous commands again:

```bash
kubectl -n student-registration get ingress student-registration
```

Test the frontend and backend:

```bash
curl --fail-with-body -i "http://${ALB}/"
curl --fail-with-body -i "http://${ALB}/api/users"
```

Register a student:

```bash
curl --fail-with-body -i -X POST "http://${ALB}/api/register" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test User",
    "email": "a@b.co",
    "course": "Science",
    "studentClass": "10",
    "percentage": 90,
    "branch": "A",
    "mobileNumber": "1234567890"
  }'
```

Verify the record:

```bash
curl --fail-with-body -i "http://${ALB}/api/users"
```

Open `http://${ALB}/` in a browser to view the frontend.

## Troubleshooting

Inspect the controller and Ingress events:

```bash
kubectl -n kube-system get pods \
  -l app.kubernetes.io/name=aws-load-balancer-controller
kubectl -n kube-system logs deployment/aws-load-balancer-controller --tail=100
kubectl -n student-registration describe ingress student-registration
kubectl -n student-registration get events --sort-by=.lastTimestamp
```

If the ALB has no hostname, check the controller logs, subnet tags, IAM
permissions, and the Ingress events before retrying the deployment.
