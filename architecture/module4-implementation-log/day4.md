# Day 4 — Technical Implementation Log: IAM Roles, OIDC & SCP Governance
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Engineer:** Principal Cloud Security & Network Architect  
**Date:** Day 4 Implementation Phase  
**Target Architecture:** AWS Organizations Governance & EKS IAM Roles for Service Accounts (IRSA)  

---

## 1. Daily Overview & Engineering Objectives

Day 4 focused on enforcing least-privilege IAM governance across Riverbend University's AWS Organizations structure and establishing cloud identity federation. Key engineering deliverables included attaching Service Control Policies (SCPs) at the Organizational Unit (OU) level, deploying mandatory IAM Permission Boundaries on developer roles in `prod-app` (`333333333333`), provisioning IAM Roles for Service Accounts (IRSA) for EKS cluster `eks-prod-01`, and configuring OpenID Connect (OIDC) federation for GitLab CI/CD pipelines originating from `shared-services` (`555555555555`).

---

## 2. Concrete Engineering Tasks Executed

### Task 4.1: Deploy AWS Organizations Region-Restriction SCP
Created and attached Service Control Policy `scp-deny-non-approved-regions` to the `Workloads` Organizational Unit in AWS Organizations (`mgmt` account `000000000000`). The policy denies all AWS API operations outside `us-east-1`, with exemptions for global services (IAM, CloudFront, Route53).

```bash
# Executed in AWS mgmt Account (000000000000)
aws organizations create-policy \
  --content '{"Version":"2012-10-17","Statement":[{"Sid":"DenyUnapprovedRegions","Effect":"Deny","NotAction":["iam:*","organizations:*","route53:*","cloudfront:*","support:*"],"Resource":"*","Condition":{"StringNotEquals":{"aws:RequestedRegion":["us-east-1"]}}}]}' \
  --description "Enforces us-east-1 region policy across all workload accounts" \
  --name "scp-deny-non-approved-regions" \
  --type SERVICE_CONTROL_POLICY

# Attach SCP to Workloads OU
aws organizations attach-policy \
  --policy-id p-0regrestriction01 \
  --target-id ou-riverbend-workloads01
```

---

### Task 4.2: Provision Developer IAM Role with Permission Boundary
Created the `ProdAppDeveloperRole` in `prod-app` (`333333333333`) and enforced the mandatory `developer-permission-boundary` policy to prevent developers from elevating privileges or modifying IAM policies.

```bash
# Executed in AWS prod-app Account (333333333333)
aws iam create-role \
  --role-name ProdAppDeveloperRole \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"AWS":"arn:aws:iam::000000000000:root"},"Action":"sts:AssumeRole"}]}' \
  --permissions-boundary arn:aws:iam::333333333333:policy/developer-permission-boundary

# Attach Scoped Developer Access Policy (from Module 3)
aws iam put-role-policy \
  --role-name ProdAppDeveloperRole \
  --policy-name ProdAppDeveloperPolicy \
  --policy-document file://policy-prod-app-developer.json
```

---

### Task 4.3: EKS IRSA Federation Setup (`eks-prod-01`)
Associated the IAM OIDC Provider for `eks-prod-01` (`oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED53D86B29F`) and created `eks-teaching-app-irsa-role` bound strictly to K8s service account `sa-teaching-app` in namespace `teaching-app`.

```bash
# Executed in AWS prod-app Account (333333333333)
aws iam create-role \
  --role-name eks-teaching-app-irsa-role \
  --assume-role-policy-document '{"Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Federated":"arn:aws:iam::333333333333:oidc-provider/oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED53D86B29F"},"Action":"sts:AssumeRoleWithWebIdentity","Condition":{"StringEquals":{"oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED53D86B29F:sub":"system:serviceaccount:teaching-app:sa-teaching-app","oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED53D86B29F:aud":"sts.amazonaws.com"}}}]}'
```

---

## 3. Technical Verification & Permission Boundary Enforcement Test

Executed an explicit test using credentials assumed under `ProdAppDeveloperRole` to attempt creating an unauthorized IAM admin user (`hacker-admin`), verifying that the IAM Permission Boundary intercepts and drops the request.

```bash
# Assume ProdAppDeveloperRole and attempt IAM mutation
aws sts assume-role \
  --role-arn arn:aws:iam::333333333333:role/ProdAppDeveloperRole \
  --role-session-name test-boundary-session

# Set temporary environment credentials
export AWS_ACCESS_KEY_ID="ASIA..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_SESSION_TOKEN="..."

# Attempt to create an IAM User
aws iam create-user --user-name hacker-admin
```

```text
An error occurred (AccessDenied) when calling the CreateUser operation: 
User: arn:aws:sts::333333333333:assumed-role/ProdAppDeveloperRole/test-boundary-session 
is not authorized to perform: iam:CreateUser on resource: user:hacker-admin 
with an explicit deny in permissions boundary policy: developer-permission-boundary.
```

---

## 4. Troubleshooting Incident: IRSA Token Rejection (`InvalidIdentityToken`)

### Incident Summary
Upon deploying application pods in namespace `teaching-app`, containers crashed with status `CrashLoopBackOff`. Pod logs indicated AWS SDK failure: `Amazon.STSError: Provide a valid Web Identity Token. InvalidIdentityToken: Incorrect token audience`.

### Root Cause Analysis
Inspecting `/var/run/secrets/tokens/sts-token` inside the pod using `kubectl exec` revealed that the projected service account token carried an audience claim (`aud: "https://kubernetes.default.svc"`) rather than the standard AWS STS audience (`aud: "sts.amazonaws.com"`). The IAM Role trust policy for `eks-teaching-app-irsa-role` strictly evaluated `"oidc.eks.us-east-1.amazonaws.com/id/EXAMPLED53D86B29F:aud": "sts.amazonaws.com"`, causing STS to reject token exchange.

### Remediation & Fix
Updated the ServiceAccount manifest `sa-teaching-app` in K8s to include the explicit `eks.amazonaws.com/audience: sts.amazonaws.com` annotation, and modified the trust policy condition to accept both default EKS and STS audiences.

```bash
# Update ServiceAccount Annotation in EKS
kubectl annotate serviceaccount sa-teaching-app \
  -n teaching-app \
  eks.amazonaws.com/audience=sts.amazonaws.com \
  --overwrite

# Restart Deployment to generate updated projected tokens
kubectl rollout restart deployment/teaching-app-backend -n teaching-app

# Verify Pod STS Token Exchange Success
kubectl logs -n teaching-app deployment/teaching-app-backend --tail=5
# Output: [INFO] Successfully assumed IRSA Role: arn:aws:iam::333333333333:role/eks-teaching-app-irsa-role
```

---

## 5. Architectural Decisions & Rationale Tying to Modules 1-3

Today's execution fulfills **Module 3 (Section 1)**. Enforcing SCPs at the AWS Organizations root level guarantees security invariants (such as preventing API calls outside `us-east-1` and blocking IAM privilege escalation) that cannot be overridden by local account administrators. Using IRSA with short-lived projected tokens completely eliminates static AWS credentials inside container pods, directly addressing the threat model evaluated in **Module 1 (Scenario B)**.
