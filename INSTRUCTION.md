# EasyCRUD deployment on Amazon EKS

Run every command below in **Windows PowerShell** from the repository root.
Change only the values marked `CHANGE`.

## 1. Set your values

```powershell
$CLUSTER_NAME = "bu"          # CHANGE: your EKS cluster name
$REGION = "ap-south-1"        # CHANGE: your AWS region
$DOCKER_USER = "bunnyop"      # CHANGE: your Docker Hub username
$NAMESPACE = "student-registration"
$CONTROLLER_SA = "aws-load-balancer-controller"
```

## 2. Check tools and connect to EKS

```powershell
aws --version
kubectl version --client
eksctl version
helm version
docker version

aws eks update-kubeconfig --name $CLUSTER_NAME --region $REGION
kubectl get nodes
```

## 3. Build and push the images

The frontend must use `/api`. Do not replace it with an IP address.

```powershell
Set-Content -Path .\frontend\.env -Value "VITE_API_URL=/api"

docker login

docker build --no-cache -t "${DOCKER_USER}/crud:backend" .\backend
docker push "${DOCKER_USER}/crud:backend"

docker build --no-cache -t "${DOCKER_USER}/crud:frontend" .\frontend
docker push "${DOCKER_USER}/crud:frontend"
```

If `$DOCKER_USER` is not `bunnyop`, update the image names in:

```text
k8s\backend\backend.yaml
k8s\frontend\frontend.yaml
```

## 4. Enable EKS OIDC

```powershell
eksctl utils associate-iam-oidc-provider `
  --cluster $CLUSTER_NAME `
  --region $REGION `
  --approve
```

## 5. Create or reuse the controller IAM policy

```powershell
$PolicyFile = Join-Path $env:TEMP "aws-load-balancer-controller-iam-policy.json"
Invoke-WebRequest `
  -Uri "https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.14.1/docs/install/iam_policy.json" `
  -OutFile $PolicyFile

$PolicyArn = "arn:aws:iam::${ACCOUNT_ID}:policy/AWSLoadBalancerControllerIAMPolicy"
aws iam get-policy --policy-arn $PolicyArn *> $null
if ($LASTEXITCODE -ne 0) {
  aws iam create-policy `
    --policy-name AWSLoadBalancerControllerIAMPolicy `
    --policy-document "file://$PolicyFile"
}
```

## 6. Create and repair the controller ServiceAccount

This block also fixes an existing IAM role whose trust policy points to an old
cluster OIDC provider. Do not delete the IAM role or CloudFormation stack.

```powershell
eksctl create iamserviceaccount `
  --cluster $CLUSTER_NAME `
  --region $REGION `
  --namespace kube-system `
  --name $CONTROLLER_SA `
  --attach-policy-arn $PolicyArn `
  --override-existing-serviceaccounts `
  --approve

$RoleArn = kubectl -n kube-system get serviceaccount $CONTROLLER_SA `
  -o jsonpath="{.metadata.annotations.eks\.amazonaws\.com/role-arn}" 2>$null

if ([string]::IsNullOrWhiteSpace($RoleArn)) {
  $RoleLine = eksctl get iamserviceaccount `
    --cluster $CLUSTER_NAME `
    --region $REGION `
    --namespace kube-system |
    Select-String "arn:aws:iam::" |
    Select-Object -First 1
  $RoleArn = [regex]::Match(
    $RoleLine.ToString(),
    "arn:aws:iam::[0-9]+:role/[^\s]+"
  ).Value
}

if ([string]::IsNullOrWhiteSpace($RoleArn)) {
  throw "No IAM role was found. Check the eksctl output before continuing."
}

$ServiceAccount = kubectl -n kube-system get serviceaccount $CONTROLLER_SA `
  -o name 2>$null
if ([string]::IsNullOrWhiteSpace($ServiceAccount)) {
  kubectl create serviceaccount $CONTROLLER_SA --namespace kube-system
}
if ([string]::IsNullOrWhiteSpace(
  (kubectl -n kube-system get serviceaccount $CONTROLLER_SA `
    -o jsonpath="{.metadata.annotations.eks\.amazonaws\.com/role-arn}" 2>$null)
)) {
  kubectl annotate serviceaccount $CONTROLLER_SA `
    --namespace kube-system `
    "eks.amazonaws.com/role-arn=$RoleArn" `
    --overwrite
}

$OIDC = (aws eks describe-cluster `
  --name $CLUSTER_NAME `
  --region $REGION `
  --query "cluster.identity.oidc.issuer" `
  --output text).Trim() -replace "^https://", ""
$RoleName = ($RoleArn -split "/")[-1]
$TrustFile = Join-Path $env:TEMP "alb-controller-trust-policy.json"

$TrustPolicy = @"
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::${ACCOUNT_ID}:oidc-provider/$OIDC"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "${OIDC}:aud": "sts.amazonaws.com",
        "${OIDC}:sub": "system:serviceaccount:kube-system:$CONTROLLER_SA"
      }
    }
  }]
}
"@

[System.IO.File]::WriteAllText(
  $TrustFile,
  $TrustPolicy,
  [System.Text.UTF8Encoding]::new($false)
)

aws iam update-assume-role-policy `
  --role-name $RoleName `
  --policy-document "file://$TrustFile"

kubectl -n kube-system get serviceaccount $CONTROLLER_SA -o yaml
```

## 7. Install the AWS Load Balancer Controller

```powershell
helm repo add eks https://aws.github.io/eks-charts
helm repo update

$VPC_ID = (aws eks describe-cluster `
  --name $CLUSTER_NAME `
  --region $REGION `
  --query "cluster.resourcesVpcConfig.vpcId" `
  --output text).Trim()

helm upgrade --install aws-load-balancer-controller `
  eks/aws-load-balancer-controller `
  --namespace kube-system `
  --set clusterName=$CLUSTER_NAME `
  --set region=$REGION `
  --set vpcId=$VPC_ID `
  --set serviceAccount.create=false `
  --set serviceAccount.name=$CONTROLLER_SA

kubectl -n kube-system rollout status `
  deployment/aws-load-balancer-controller `
  --timeout=180s
```

## 8. Check subnet tags

Internet-facing ALBs require public subnets tagged:

```text
kubernetes.io/role/elb = 1
```

In the AWS console, open **VPC > Subnets**, select the public subnets in the
cluster VPC, and add that tag if it is missing.

## 9. Create the application namespace and database Secret

Change both password values to the same password. Do not commit this file.

```powershell
kubectl apply -f .\k8s\namespace.yaml
kubectl apply -f .\k8s\db\secret.example.yaml
kubectl -n $NAMESPACE get secret mariadb-credentials
```

## 10. Deploy the application

```powershell
kubectl apply -k .\k8s

kubectl -n $NAMESPACE rollout status statefulset/mariadb
kubectl -n $NAMESPACE rollout status deployment/backend
kubectl -n $NAMESPACE rollout status deployment/frontend
kubectl -n $NAMESPACE get pods
```

## 11. Get the ALB URL

```powershell
$ALB = ""
for ($i = 1; $i -le 30 -and [string]::IsNullOrWhiteSpace($ALB); $i++) {
  $ALB = kubectl -n $NAMESPACE get ingress student-registration `
    -o jsonpath="{.status.loadBalancer.ingress[0].hostname}" 2>$null
  if ($null -eq $ALB) { $ALB = "" } else { $ALB = $ALB.Trim() }
  if ([string]::IsNullOrWhiteSpace($ALB)) {
    Write-Output "Waiting for ALB ($i/30)..."
    Start-Sleep -Seconds 10
  }
}

if ([string]::IsNullOrWhiteSpace($ALB)) {
  kubectl -n $NAMESPACE describe ingress student-registration
  kubectl -n kube-system logs deployment/aws-load-balancer-controller --tail=100
  throw "ALB was not created. Check the Ingress events and controller logs above."
}

Write-Output "Application URL: http://$ALB/"
```

## 12. Test the application

```powershell
curl.exe -i "http://$ALB/"
curl.exe -i "http://$ALB/api/users"
```

If the ALB has no address, run:

```powershell
kubectl -n $NAMESPACE describe ingress student-registration
kubectl -n kube-system logs deployment/aws-load-balancer-controller --tail=100
```

## 13. Mandatory cleanup after the project

Run this after testing to remove the application, cluster, ALB, and controller
IAM policy.

```powershell
# Try to remove the ALB before deleting the cluster.
kubectl delete ingress student-registration `
  --namespace student-registration `
  --timeout=120s

if ($LASTEXITCODE -ne 0) {
  Write-Output "Ingress is stuck. Continue; eksctl will clean AWS load balancers."
}

eksctl delete cluster `
  --name bu `
  --region ap-south-1 `
  --wait
```

After the cluster deletion completes, remove every role still attached to this
project-only policy, then delete the policy:

```powershell
$PolicyArn = "arn:aws:iam::668356334247:policy/AWSLoadBalancerControllerIAMPolicy"
$AttachedRoles = (aws iam list-entities-for-policy `
  --policy-arn $PolicyArn `
  --query "PolicyRoles[].RoleName" `
  --output text) -split "\s+"

foreach ($RoleName in $AttachedRoles) {
  if (-not [string]::IsNullOrWhiteSpace($RoleName)) {
    aws iam detach-role-policy `
      --role-name $RoleName `
      --policy-arn $PolicyArn
    aws iam delete-role --role-name $RoleName
  }
}

aws iam delete-policy `
  --policy-arn $PolicyArn
```

Check the AWS console for remaining EBS volumes, VPC resources, and load
balancers. Docker Hub images are not removed automatically.
