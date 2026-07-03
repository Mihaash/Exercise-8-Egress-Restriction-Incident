# Exercise 8 – Egress Restriction Incident

## Incident

The application cannot access Amazon DynamoDB.

### Logs

```text
Connection timeout
```

### Curl Test

```bash
curl https://dynamodb.us-east-1.amazonaws.com
```

Output

```text
Connection timed out
```

This indicates that the request is **not reaching DynamoDB**.

---

# Step 3: Deploy the Test Application

Apply the deployment:

```bash
kubectl apply -f egress.yaml
```

Verify the pod is running:

```bash
kubectl get pods
```

Example output:

```text
NAME                                  READY   STATUS    RESTARTS   AGE
egress-test-app-6db7b98f9c-k5g7m      1/1     Running   0          20s
```

---

# Step 4: View the Logs

Monitor the application logs:

```bash
kubectl logs -f deployment/egress-test-app
```

### If networking is working

```text
--- Testing Connection ---

HTTP/2 400
server: Server
```

or

```text
MissingAuthenticationToken
```

### Interpretation

```text
Pod
 │
 ▼
Reached DynamoDB
 │
 ▼
Authentication Missing
```

**Result:** Networking is working correctly.

---

### If networking is NOT working

```text
Connection timed out
```

### Interpretation

```text
Pod
 │
 ▼
Cannot Reach DynamoDB
```

Proceed with troubleshooting.

---

# Step 5: Check Kubernetes Network Policies

List all Network Policies:

```bash
kubectl get networkpolicy -A
```

### If output is

```text
No resources found
```

There are **no Kubernetes egress restrictions**.

---

### If you find a policy

Example:

```text
deny-all-egress
```

Describe it:

```bash
kubectl describe networkpolicy deny-all-egress
```

Example:

```yaml
policyTypes:
- Egress

egress: []
```

### Meaning

```text
No Outgoing Traffic Allowed
```

This blocks all outbound connections from the pod.

---

# Step 6: Check Security Groups

Check the worker node Security Group:

```bash
aws ec2 describe-security-groups
```

Verify the outbound rules.

Expected:

```text
Outbound Rules

Protocol : TCP
Port     : 443
Destination : 0.0.0.0/0
```

or

```text
All Traffic
Destination : 0.0.0.0/0
```

### If outbound traffic is blocked

```text
Pod
 │
 ▼
Worker Node
 │
 ▼
Security Group
 │
 ✖
Internet
```

**Result:** Connection timeout.

---

# Step 7: Check Route Tables

View Route Tables:

```bash
aws ec2 describe-route-tables
```

## Public Subnet

Expected route:

```text
0.0.0.0/0
    ↓
Internet Gateway
```

---

## Private Subnet

Expected route:

```text
0.0.0.0/0
    ↓
NAT Gateway
```

### If no default route exists

```text
Pod
 │
 ▼
Private Subnet
 │
 ▼
No Route
 │
 ▼
Connection Timeout
```

---

# Step 8: Check VPC Endpoints

List all VPC Endpoints:

```bash
aws ec2 describe-vpc-endpoints
```

Look for:

```text
com.amazonaws.us-east-1.dynamodb
```

If your worker nodes are in a **private subnet without a NAT Gateway**, a **Gateway VPC Endpoint** for DynamoDB must exist.

### If missing

```text
Private Subnet
 │
 ▼
No NAT Gateway
 │
 ▼
No DynamoDB VPC Endpoint
 │
 ▼
Connection Timeout
```

---

# Step 9: Verify from Inside the Pod

Open a shell inside the pod:

```bash
kubectl exec -it deployment/egress-test-app -- sh
```

### Check DNS Resolution

```bash
nslookup dynamodb.us-east-1.amazonaws.com
```

Expected output:

```text
Name:
dynamodb.us-east-1.amazonaws.com

Address:
52.x.x.x
```

---

### Test Connectivity

```bash
curl -I https://dynamodb.us-east-1.amazonaws.com
```

#### Good Result

```text
MissingAuthenticationToken
```

Meaning:

```text
Pod
 │
 ▼
Reached DynamoDB
 │
 ▼
Network Working
```

---

#### Bad Result

```text
Connection timed out
```

Meaning:

```text
Pod
 │
 ▼
Cannot Reach DynamoDB
 │
 ▼
Network Issue
```

---

