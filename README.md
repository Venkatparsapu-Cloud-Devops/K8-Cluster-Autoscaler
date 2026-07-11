# Cluster Autoscaler in AWS EKS

A complete guide: what it is, why to use it, how it works, tool installation,
and an end-to-end hands-on demo with direct commands.

---

## 1. What it is

The **Cluster Autoscaler (CA)** is a controller that automatically adjusts the
**number of nodes** (EC2 instances) in your EKS cluster. It:

- **Adds nodes** when Pods can't be scheduled due to insufficient resources.
- **Removes nodes** that stay underutilized and whose Pods can be moved elsewhere.

### CA vs HPA
| Component | Scales | Example |
|-----------|--------|---------|
| Horizontal Pod Autoscaler (HPA) | **Pods** (replicas) | 3 → 10 replicas |
| Cluster Autoscaler (CA) | **Nodes** (EC2) | 2 → 5 nodes |

They work together: HPA adds Pods → Pods go `Pending` → CA adds nodes.

---

## 2. Why use it (use cases)

- **Cost savings:** Automatically removes idle nodes at night / low-traffic
  periods so you don't pay for unused EC2 capacity.
- **Handle traffic spikes:** Adds nodes automatically when demand grows (sales
  events, batch jobs, CI/CD load) so Pods never stay stuck in `Pending`.
- **No manual capacity planning:** You set a min/max range; CA finds the right
  number of nodes within it.
- **Batch / ML / data workloads:** Spin up many nodes for a big job, then scale
  back to near-zero when it finishes.
- **Reliability:** Prevents outages caused by Pods that can't schedule because
  the cluster ran out of room.

**When NOT to rely on it:** if your Pods have no resource `requests` set, the
scheduler thinks they fit anywhere and CA never triggers. Also, for very
dynamic / cost-optimized instance selection, consider **Karpenter** (section 13).

---

## 2b. Real-time scenario: "Big Billion Days" sale

Imagine an e-commerce app (like Flipkart during **Big Billion Days** or Amazon
during a **Great Indian Festival** sale). Normal traffic is handled by a few
Pods on a few nodes. Then the sale goes live at midnight and traffic explodes.

**What happens step by step:**

1. **Normal day:** `checkout` service runs **10 Pods** on a 3-node cluster.
   CPU is comfortable, everything schedules fine.

2. **Sale starts — traffic spikes.** CPU usage shoots up. The **HPA** (Horizontal
   Pod Autoscaler) sees high CPU and scales the Deployment from **10 → 20 Pods**.

3. **Pods go Pending.** The 3 existing nodes are already nearly full. The 10 new
   Pods can't be placed — the scheduler leaves them in `Pending`:
   ```
   0/3 nodes are available: 3 Insufficient cpu, 3 Insufficient memory.
   ```
   Result: even though HPA created more Pods, **customers still hit slowness /
   errors** because half the Pods aren't actually running.

4. **Cluster Autoscaler kicks in.** CA sees the `Pending` Pods, calculates that
   the ASG needs more capacity, and raises the node group's desired count
   (e.g., **3 → 6 nodes**). AWS launches new EC2 instances.

5. **Pods schedule.** As the new nodes join the cluster, the pending Pods get
   placed and start serving traffic. The site stabilizes.

6. **Sale ends — traffic drops.** HPA scales Pods back **20 → 10**. Nodes become
   underutilized. After the scale-down delay (~10 min), **CA drains and removes**
   the extra nodes (**6 → 3**), so you stop paying for idle EC2.

**Key takeaway:** HPA alone is not enough. HPA adds Pods, but if there's no room
on the nodes those Pods stay `Pending`. **Cluster Autoscaler provides the actual
compute** so the extra Pods have somewhere to run. In the hands-on demo below,
Steps 6 and 7 reproduce exactly this Pending → add-nodes → scale-back flow.

---

## 3. How it works

CA runs as a Deployment in `kube-system` and integrates with AWS
**Auto Scaling Groups (ASGs)** that back your managed node groups.

### Scale-up loop
1. A Pod is created but the scheduler can't place it (`Pending`, reason
   `FailedScheduling` / "Insufficient cpu/memory").
2. CA detects the unschedulable Pod.
3. CA simulates which node group, if scaled up, would let the Pod schedule.
4. CA increases the ASG `DesiredCapacity`.
5. AWS launches an EC2 instance, it joins the cluster, and the Pod schedules.

### Scale-down loop
1. CA checks node utilization continuously.
2. If a node is under the utilization threshold (default ~50%) for a sustained
   period (default 10 min) **and** all its Pods can be moved elsewhere, it's a
   candidate.
3. CA cordons/drains the node and decrements the ASG desired capacity.

### Key mechanisms
- **ASG auto-discovery** via tags:
  - `k8s.io/cluster-autoscaler/enabled`
  - `k8s.io/cluster-autoscaler/<cluster-name>`
- **IAM permissions** to describe/modify ASGs, best via **IRSA**
  (IAM Roles for Service Accounts).
- CA image **version must match your Kubernetes minor version**
  (e.g., K8s 1.30 → CA `v1.30.x`).

---

## 4. Set up your Ubuntu EC2 machine

Run this whole demo from an Ubuntu EC2 instance (t2.micro/t3.small is fine — the
tools are lightweight; the real workload runs on the EKS cluster, not here).

### 4.0 Give the EC2 instance AWS permissions
Pick ONE of these:

- **Recommended — attach an IAM role to the EC2 instance** with permissions to
  create EKS clusters, EC2, IAM, CloudFormation, and Auto Scaling (for a demo,
  an admin-level role is simplest). With a role attached you can skip
  `aws configure` entirely.
- **Or configure static credentials** on the box (section 4.5).

Update packages first:
```bash
sudo apt-get update && sudo apt-get install -y curl unzip
```

### 4.1 AWS CLI v2 (Ubuntu)
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### 4.2 kubectl (Ubuntu)
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

### 4.3 eksctl (Ubuntu)
```bash
curl --silent --location "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin
eksctl version
```

### 4.4 Helm (Ubuntu)
```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

### 4.5 Configure AWS credentials (skip if using an instance IAM role)
```bash
aws configure
# enter Access Key, Secret Key, default region us-east-1, output json
```

Confirm identity (works with role or static creds):
```bash
aws sts get-caller-identity
```

---

## 5. Step 1 — Create an EKS cluster with a managed node group

The `--asg-access` flag pre-creates the IAM policy CA needs and adds the
required ASG tags automatically.

```bash
eksctl create cluster \
  --name ca-demo \
  --region us-east-1 \
  --version 1.30 \
  --nodegroup-name ng-1 \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 5 \
  --asg-access \
  --managed
```

Verify:
```bash
kubectl get nodes
```

---

## 6. Step 2 — Confirm the ASG tags

```bash
aws autoscaling describe-auto-scaling-groups \
  --region us-east-1 \
  --query "AutoScalingGroups[?contains(Tags[?Key=='eks:cluster-name'].Value, 'ca-demo')].[AutoScalingGroupName, MinSize, MaxSize]" \
  --output table
```

Expected tags on the ASG:
- `k8s.io/cluster-autoscaler/enabled = true`
- `k8s.io/cluster-autoscaler/ca-demo = owned`

If missing, add them (replace `ASG_NAME_HERE` with the name printed above):
```bash
aws autoscaling create-or-update-tags --tags \
  ResourceId=ASG_NAME_HERE,ResourceType=auto-scaling-group,Key=k8s.io/cluster-autoscaler/enabled,Value=true,PropagateAtLaunch=true \
  ResourceId=ASG_NAME_HERE,ResourceType=auto-scaling-group,Key=k8s.io/cluster-autoscaler/ca-demo,Value=owned,PropagateAtLaunch=true
```

---

## 7. Step 3 — Set up IRSA (IAM Role for Service Account)

Enable the OIDC provider:
```bash
eksctl utils associate-iam-oidc-provider \
  --region us-east-1 \
  --cluster ca-demo \
  --approve
```

Create the IAM policy (uses `cluster-autoscaler-policy.json` in this folder):
```bash
aws iam create-policy \
  --policy-name AmazonEKSClusterAutoscalerPolicy \
  --policy-document file://cluster-autoscaler-policy.json
```

Find your account ID:
```bash
aws sts get-caller-identity --query Account --output text
```

Create the service account (replace `111122223333` with your account ID):
```bash
eksctl create iamserviceaccount \
  --cluster ca-demo \
  --region us-east-1 \
  --namespace kube-system \
  --name cluster-autoscaler \
  --attach-policy-arn arn:aws:iam::111122223333:policy/AmazonEKSClusterAutoscalerPolicy \
  --override-existing-serviceaccounts \
  --approve
```

---

## 8. Step 4 — Deploy the Cluster Autoscaler

### Option A: Official manifest
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/autoscaler/master/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml
```

Point it at your cluster (auto-discovery):
```bash
kubectl -n kube-system patch deployment cluster-autoscaler \
  --type json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/command/-","value":"--node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/ca-demo"}]'
```

Prevent CA from evicting itself:
```bash
kubectl -n kube-system annotate deployment.apps/cluster-autoscaler \
  cluster-autoscaler.kubernetes.io/safe-to-evict="false"
```

Use the SA created by IRSA:
```bash
kubectl -n kube-system patch deployment cluster-autoscaler \
  -p '{"spec":{"template":{"spec":{"serviceAccountName":"cluster-autoscaler"}}}}'
```

Set the image to match K8s 1.30:
```bash
kubectl -n kube-system set image deployment/cluster-autoscaler \
  cluster-autoscaler=registry.k8s.io/autoscaling/cluster-autoscaler:v1.30.0
```

### Option B: Helm
```bash
helm repo add autoscaler https://kubernetes.github.io/autoscaler
helm repo update

helm install cluster-autoscaler autoscaler/cluster-autoscaler \
  --namespace kube-system \
  --set autoDiscovery.clusterName=ca-demo \
  --set awsRegion=us-east-1 \
  --set rbac.serviceAccount.create=false \
  --set rbac.serviceAccount.name=cluster-autoscaler \
  --set extraArgs.balance-similar-node-groups=true \
  --set extraArgs.skip-nodes-with-system-pods=false
```

---

## 9. Step 5 — Verify CA is running

```bash
kubectl -n kube-system get pods -l app=cluster-autoscaler
kubectl -n kube-system logs -f deployment/cluster-autoscaler
```
Look for node group registration and no permission errors.

---

## 10. Step 6 — Trigger a SCALE-UP

```bash
kubectl apply -f scale-test.yaml

# Scale up so Pods go Pending
kubectl scale deployment nginx-scaleout --replicas=15

# Watch Pods get scheduled as new nodes join
kubectl get pods -o wide -w
```

In another terminal watch nodes grow:
```bash
kubectl get nodes -w
```

Watch CA logs decide to scale up:
```bash
kubectl -n kube-system logs -f deployment/cluster-autoscaler | grep -i scale
```
Within a few minutes you go from 2 → up to 5 nodes.

---

## 11. Step 7 — Trigger a SCALE-DOWN

```bash
kubectl scale deployment nginx-scaleout --replicas=1
```
After the scale-down delay (~10 min of low utilization), CA drains and removes
extra nodes:
```bash
kubectl get nodes -w
kubectl -n kube-system logs -f deployment/cluster-autoscaler | grep -i "scale.down\|removing"
```

Useful tuning flags:
- `--scale-down-unneeded-time=10m`
- `--scale-down-utilization-threshold=0.5`
- `--scale-down-delay-after-add=10m`

---

## 12. Step 8 — Clean up (avoid charges)

```bash
kubectl delete -f scale-test.yaml

# If installed with Helm:
helm uninstall cluster-autoscaler -n kube-system

# Delete the whole cluster (removes node groups, ASGs, etc.)
eksctl delete cluster --name ca-demo --region us-east-1
```

Delete the IAM policy (replace `111122223333` with your account ID):
```bash
aws iam delete-policy \
  --policy-arn arn:aws:iam::111122223333:policy/AmazonEKSClusterAutoscalerPolicy
```

---

## 13. Common pitfalls

- **Version mismatch:** CA image tag must match the cluster's K8s minor version.
- **Missing ASG tags:** CA won't discover the node group without the two tags.
- **IAM/IRSA errors:** logs show `AccessDenied` — the SA isn't bound to the policy.
- **maxSize too low:** CA can't exceed the ASG `MaxSize`; raise `--nodes-max`.
- **No resource requests:** set CPU/memory `requests` or CA never scales up.
- **PodDisruptionBudgets / local storage:** can block scale-down.

---

## 14. Alternative: Karpenter

Since ~2023 AWS promotes **Karpenter**, which provisions right-sized EC2
instances directly (no ASGs), reacts faster, and bin-packs better. Use Cluster
Autoscaler when you already rely on managed node groups / ASGs and want a
simple, well-understood setup; consider Karpenter for more dynamic, cost-
optimized workloads.

---

## Files you need on the EC2 machine

Steps 3 and 6 reference two files. Create them on the EC2 box before running
those steps (copy from this repo, or paste with the heredocs below).

### cluster-autoscaler-policy.json
```bash
cat > cluster-autoscaler-policy.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "clusterAutoscalerAll",
      "Effect": "Allow",
      "Action": [
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:DescribeAutoScalingInstances",
        "autoscaling:DescribeLaunchConfigurations",
        "autoscaling:DescribeScalingActivities",
        "autoscaling:DescribeTags",
        "ec2:DescribeInstanceTypes",
        "ec2:DescribeLaunchTemplateVersions"
      ],
      "Resource": "*"
    },
    {
      "Sid": "clusterAutoscalerOwn",
      "Effect": "Allow",
      "Action": [
        "autoscaling:SetDesiredCapacity",
        "autoscaling:TerminateInstanceInAutoScalingGroup",
        "ec2:DescribeImages",
        "ec2:GetInstanceTypesFromInstanceRequirements",
        "eks:DescribeNodegroup"
      ],
      "Resource": "*"
    }
  ]
}
EOF
```

### scale-test.yaml
```bash
cat > scale-test.yaml <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-scaleout
  labels:
    app: nginx-scaleout
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-scaleout
  template:
    metadata:
      labels:
        app: nginx-scaleout
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
EOF
```
