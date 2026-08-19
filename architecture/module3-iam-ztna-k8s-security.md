# Module 3 — IAM, ZTNA & Kubernetes Security Policies
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Author:** Principal Cloud Security & Enterprise Network Architect  
**Scope:** AWS Primary (`us-east-1`), On-Prem DC (`ocp-onprem-01`), GCP Secondary (`gke-research-01`)  
**Document Version:** 1.0.0  

---

## 1. AWS IAM Policies (Least-Privilege JSON Manifests)

The following four production-grade JSON policies enforce rigid least privilege across Riverbend University's AWS Organizations structure. All policies utilize actual AWS condition keys (`aws:PrincipalTag`, `aws:RequestedRegion`, `eks:kubernetes-namespace`, `aws:SourceVpc`, `aws:PrincipalArn`) and integrate with AWS Organizations Service Control Policies (SCPs) and Permission Boundaries.

### 1.1 Policy 1: Platform Engineers (`policy-platform-engineer-eks.json`)
*Target Account:* `prod-app` (`333333333333`)  
*Scope:* Full administration of EKS cluster `eks-prod-01`, node groups, and VPC CNI, but **explicitly blocked** from viewing database secrets or modifying IAM permissions without approval.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EKSClusterFullAdmin",
      "Effect": "Allow",
      "Action": [
        "eks:DescribeCluster",
        "eks:ListClusters",
        "eks:DescribeNodegroup",
        "eks:ListNodegroups",
        "eks:UpdateClusterConfig",
        "eks:UpdateNodegroupConfig",
        "eks:AccessEntry*",
        "eks:ListAccessEntries"
      ],
      "Resource": "arn:aws:eks:us-east-1:333333333333:cluster/eks-prod-01"
    },
    {
      "Sid": "EC2NodeManagementScoped",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeSubnets",
        "ec2:DescribeSecurityGroups",
        "ec2:DescribeVpcs",
        "ec2:CreateNetworkInterface",
        "ec2:DeleteNetworkInterface",
        "ec2:ModifyNetworkInterfaceAttribute"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    },
    {
      "Sid": "DenyDatabaseSecretsAccess",
      "Effect": "Deny",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret",
        "kms:Decrypt"
      ],
      "Resource": [
        "arn:aws:secretsmanager:us-east-1:444444444444:secret:prod-db-*",
        "arn:aws:kms:us-east-1:444444444444:key/*"
      ]
    }
  ]
}
```

---

### 1.2 Policy 2: Application Developers (`policy-prod-app-developer.json`)
*Target Account:* `prod-app` (`333333333333`)  
*Scope:* Scoped strictly to namespace `teaching-app` via IRSA and EKS Access Entries. Uses an AWS IAM **Permission Boundary** (`policy/developer-permission-boundary`) attached at the IAM role level.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EKSServerReadOnlyAccess",
      "Effect": "Allow",
      "Action": [
        "eks:DescribeCluster",
        "eks:ListClusters"
      ],
      "Resource": "arn:aws:eks:us-east-1:333333333333:cluster/eks-prod-01"
    },
    {
      "Sid": "S3AppAssetsScopedAccess",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::riverbend-teaching-app-assets",
        "arn:aws:s3:::riverbend-teaching-app-assets/*"
      ],
      "Condition": {
        "StringEquals": {
          "aws:PrincipalTag/Department": "ComputerScience",
          "aws:ResourceTag/Environment": "Production"
        }
      }
    },
    {
      "Sid": "DenyIAMMutationAndCrossAccount",
      "Effect": "Deny",
      "Action": [
        "iam:Create*",
        "iam:Attach*",
        "iam:Put*",
        "iam:Delete*",
        "sts:AssumeRole"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotLike": {
          "aws:PrincipalArn": "arn:aws:iam::333333333333:role/eks-teaching-app-irsa-role"
        }
      }
    }
  ]
}
```

---

### 1.3 Policy 3: Network Administrators (`policy-network-admin-tgw.json`)
*Target Account:* `network-hub` (`111111111111`)  
*Scope:* Manages AWS Transit Gateway, Direct Connect Gateway, and VPN attachments in `network-hub`. Requires multi-factor authentication (MFA) and enforces `us-east-1` region restrictions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TGWAndVPNCoreManagement",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateTransitGateway*",
        "ec2:DeleteTransitGateway*",
        "ec2:ModifyTransitGateway*",
        "ec2:CreateTransitGatewayRouteTable",
        "ec2:AssociateTransitGatewayRouteTable",
        "ec2:EnableTransitGatewayRouteTablePropagation",
        "ec2:CreateVpnConnection",
        "ec2:ModifyVpnConnection",
        "directconnect:*"
      ],
      "Resource": "*",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        },
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    },
    {
      "Sid": "DenyTGWRouteToDatabaseVPC",
      "Effect": "Deny",
      "Action": [
        "ec2:CreateTransitGatewayRoute"
      ],
      "Resource": "arn:aws:ec2:us-east-1:111111111111:transit-gateway-route-table/rtb-tgw-web",
      "Condition": {
        "IpAddress": {
          "ec2:DestinationCidrBlock": "10.23.0.0/16"
        }
      }
    }
  ]
}
```

---

### 1.4 Policy 4: CI/CD Pipeline Deployment Role (`policy-cicd-pipeline-eks.json`)
*Target Account:* `prod-app` (`333333333333`)  
*Scope:* Assumed by GitLab CI/CD runners in `shared-services` (`555555555555`) via OpenID Connect (OIDC) federation. Restricted to deploying images from AWS ECR to `eks-prod-01`.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ECRAuthAndPullPush",
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:PutImage",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload"
      ],
      "Resource": "arn:aws:ecr:us-east-1:333333333333:repository/teaching-app/*"
    },
    {
      "Sid": "EKSDescribeForDeployment",
      "Effect": "Allow",
      "Action": [
        "eks:DescribeCluster"
      ],
      "Resource": "arn:aws:eks:us-east-1:333333333333:cluster/eks-prod-01"
    },
    {
      "Sid": "EnforceOIDCFederationSource",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:FederatedProvider": "arn:aws:iam::333333333333:oidc-provider/gitlab.shared.riverbend.edu"
        }
      }
    }
  ]
}
```

---

## 2. Kubernetes RBAC Mapping Matrix

The mapping matrix bridges IAM identities in AWS Identity Center with native Kubernetes `ClusterRole` and `RoleBinding` resources inside `eks-prod-01` and `ocp-onprem-01`.

```
                        IAM TO KUBERNETES RBAC FEDERATION MAP
┌─────────────────────────┐       EKS Access Entry      ┌─────────────────────────┐
│ AWS IAM Role / Group    │────────────────────────────>│ Kubernetes ClusterRole  │
│ (AWS Identity Center)   │                             │ (Native K8s API Scoped) │
└─────────────────────────┘                             └────────────┬────────────┘
                                                                     │
                                                                     ▼ RoleBinding
                                                        ┌─────────────────────────┐
                                                        │ Target K8s Namespace    │
                                                        │ (e.g. teaching-app)     │
                                                        └─────────────────────────┘
```

| Identity / Role | AWS IAM Role / SSO Group | K8s ClusterRole / Role | Target K8s Namespace | Permission Summary |
| :--- | :--- | :--- | :--- | :--- |
| **Platform Engineer** | `arn:aws:iam::333333333333:role/AWSReservedSSO_PlatformAdmin` | `cluster-admin` | `*` (Cluster-wide) | Full control over all K8s resources, CRDs, namespaces, nodes. |
| **App Developer** | `arn:aws:iam::333333333333:role/AWSReservedSSO_Developer` | `teaching-app-developer-role` | `teaching-app` | `get, list, watch, update, patch` on Pods, Deployments, Services. No Secret read. |
| **Security Auditor**| `arn:aws:iam::333333333333:role/AWSReservedSSO_SecAuditor` | `view` (Built-in) | `*` (Cluster-wide) | Read-only inspection of manifests, events, logs, NetworkPolicies. |
| **CI/CD Pipeline** | `arn:aws:iam::333333333333:role/gitlab-runner-cicd-irsa` | `deployment-manager-role` | `teaching-app`, `research-app` | Rollout restarts, image updates on Deployments, StatefulSets. |
| **Helpdesk Support**| `arn:aws:iam::333333333333:role/AWSReservedSSO_Helpdesk` | `pod-log-viewer-role` | `teaching-app` | `get, list, logs` on Pods only. No exec or port-forward. |

---

## 3. Kubernetes NetworkPolicy YAML Manifests (EKS & OpenShift Compatible)

These manifests adhere to the `networking.k8s.io/v1` API standard, valid for both AWS VPC CNI / Calico on `eks-prod-01` and OVN-Kubernetes on OpenShift `ocp-onprem-01`.

### 3.1 Policy 1: Default Deny All Traffic (`default-deny-all.yaml`)
*Applied to:* Namespaces `teaching-app`, `prod-web-ingress`, `monitoring`

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: teaching-app
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

---

### 3.2 Policy 2: Allow Ingress from Ingress Controller (`allow-web-to-app.yaml`)
*Applied to:* Namespace `teaching-app`  
*Scope:* Permits incoming HTTP traffic on port `8080` strictly from pods labeled `app.kubernetes.io/name: ingress-nginx` in namespace `prod-web-ingress`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-web-to-app
  namespace: teaching-app
spec:
  podSelector:
    matchLabels:
      app: teaching-app-backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: prod-web-ingress
      podSelector:
        matchLabels:
          app.kubernetes.io/name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8080
```

---

### 3.3 Policy 3: Allow Egress to Database Subnet Only (`allow-app-to-db.yaml`)
*Applied to:* Namespace `teaching-app`  
*Scope:* Restricts outbound DB traffic strictly to the `prod-db` Aurora subnet CIDR `10.23.20.0/24` on PostgreSQL port `5432`. Blocks all other internet/lateral egress.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-app-to-db
  namespace: teaching-app
spec:
  podSelector:
    matchLabels:
      app: teaching-app-backend
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 10.23.20.0/24
    ports:
    - protocol: TCP
      port: 5432
```

---

### 3.4 Policy 4: Allow Prometheus Monitoring Scraping (`allow-prometheus-monitoring.yaml`)
*Applied to:* Namespaces `teaching-app`, `kube-system`  
*Scope:* Permits Prometheus scraper pods in namespace `monitoring` to reach app metrics endpoints on port `9090`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-prometheus-monitoring
  namespace: teaching-app
spec:
  podSelector:
    matchLabels:
      app: teaching-app-backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: monitoring
      podSelector:
        matchLabels:
          app.kubernetes.io/name: prometheus
    ports:
    - protocol: TCP
      port: 9090
```

---

### 3.5 Policy 5: Allow CoreDNS Resolution Egress (`allow-dns-egress.yaml`)
*Applied to:* All Application Namespaces  
*Scope:* Allows mandatory UDP/TCP DNS resolution queries on port `53` to CoreDNS pods running in `kube-system`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: teaching-app
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system
      podSelector:
        matchLabels:
          k8s-app: kube-dns
    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```

---

### 3.6 CNI Platform Differences: EKS vs. OpenShift (OVN-Kubernetes)

| Feature / Behavior | AWS EKS (AWS VPC CNI + Calico) | OpenShift v4.14 (OVN-Kubernetes) |
| :--- | :--- | :--- |
| **Pod IP Allocation** | Pods receive secondary private IPv4 addresses directly from VPC subnets (`10.22.10.0/23`). | Pods receive IPs from internal overlay SDN CIDR (`10.128.0.0/14`), NATed at node egress. |
| **Egress IP Filtering** | Enforced via `ipBlock` CIDRs matching VPC subnets directly. | Enforced via native `EgressFirewall` custom resources to handle SDN NAT translation. |
| **Egress NetworkPolicy**| Native K8s NetworkPolicy enforced by Calico eBPF/iptables engine. | Enforced at the OVN logical switch pipeline level before physical interface transit. |

---

## 4. Pod Security Standards (PSS) & Compliant Manifest

Riverbend University enforces Kubernetes **Pod Security Standards (Restricted Profile)** on all workload namespaces (`teaching-app`, `research-app`).

### 4.1 Namespace Enforcement Configuration (`namespace-teaching-app.yaml`)

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: teaching-app
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/enforce-version: "v1.29"
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

---

### 4.2 Production PSS-Restricted Pod Manifest (`pod-teaching-app-backend.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: teaching-app-backend
  namespace: teaching-app
  labels:
    app: teaching-app-backend
    sec.riverbend.edu/ferpa-tier: "sensitive"
spec:
  replicas: 3
  selector:
    matchLabels:
      app: teaching-app-backend
  template:
    metadata:
      labels:
        app: teaching-app-backend
    spec:
      serviceAccountName: sa-teaching-app
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
      - name: app-container
        image: 333333333333.dkr.ecr.us-east-1.amazonaws.com/teaching-app/backend:v1.4.2
        imagePullPolicy: Always
        securityContext:
          allowPrivilegeEscalation: false
          readOnlyRootFilesystem: true
          capabilities:
            drop:
            - ALL
        ports:
        - containerPort: 8080
          name: http
        resources:
          limits:
            cpu: "1"
            memory: "512Mi"
          requests:
            cpu: "250m"
            memory: "256Mi"
        volumeMounts:
        - name: tmp-volume
          mountPath: /tmp
      volumes:
      - name: tmp-volume
        emptyDir:
          medium: Memory
```

---

## 5. Zero Trust Network Access (ZTNA) / SASE Architecture for Faculty Access

To satisfy FERPA requirements and accommodate ~2,500 faculty members operating both on-campus and remotely, Riverbend University deploys an Identity-Aware Proxy (IAP) + Device Posture Architecture integrated with Okta Identity Cloud and CrowdStrike Falcon EDR.

```
                            ZTNA AUTHENTICATION & POSTURE EVALUATION FLOW
                            
┌────────────────────────┐      1. SSO / MFA Token       ┌────────────────────────┐
│ Faculty Device         │------------------------------>│ Okta IdP               │
│ (Campus Wi-Fi / Remote)│<------------------------------│ (Enforces FERPA MFA)   │
└───────────┬────────────┘      2. Signed ID Token       └────────────────────────┘
            │
            │ 3. TLS 1.3 Request + Device Health Telemetry
            ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ ZTNA GATEWAY & POLICY ENGINE (shared-services VPC 10.24.5.10)                   │
│                                                                                 │
│  [ Step A: Verify Identity ]  ===> Check Okta OIDC JWT Signature                │
│  [ Step B: Verify Posture  ]  ===> Query CrowdStrike API (EDR Zero-Trust Score) │
│  [ Step C: Context Check   ]  ===> Evaluate Location, Device Ownership, Time    │
└────────────────────────────────────────┬────────────────────────────────────────┘
                                         │
                                         │ 4. Dynamic Access Granted (mTLS Tunnel)
                                         ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ Target Application (e.g. eks-prod-01 Teaching App / GitLab / LMS)               │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### 5.1 On-Campus vs. Remote Access Pattern Matrix

| Context Parameter | On-Campus Access (`10.10.100.0/22`) | Remote / Work-From-Home Access |
| :--- | :--- | :--- |
| **Network Path** | Campus Wi-Fi $\rightarrow$ Direct Connect $\rightarrow$ ZTNA Proxy | Public Internet $\rightarrow$ Encrypted TLS 1.3 ZTNA Client |
| **Authentication** | IEEE 802.1X Certificate + Okta SSO (MFA cached 12h) | Okta WebAuthn / FIDO2 Hardware Key (MFA required every session) |
| **Device Posture** | CrowdStrike EDR Score $\ge 70$ + Managed Jamf/Intune Cert | CrowdStrike EDR Score $\ge 85$ + Disk Encryption (BitLocker/FileVault) |
| **Session Control** | Idle timeout: 4 hours. Maximum duration: 12 hours. | Idle timeout: 30 minutes. Re-authentication enforced. |

---

## 6. Cross-Cloud Inter-Cluster Security Design (`eks-prod-01` $\leftrightarrow$ `gke-research-01`)

To enable secure data interchange between the primary EKS cluster (`eks-prod-01`) and the GCP research cluster (`gke-research-01`) without exposing static credentials or public endpoints, Riverbend University deploys a **SPIFFE/SPIRE-driven Istio Service Mesh Bridge**.

```
                         CROSS-CLOUD SERVICE MESH ARCHITECTURE
                         
+------------------------------------+                         +------------------------------------+
| AWS EKS CLUSTER: eks-prod-01       |                         | GCP GKE CLUSTER: gke-research-01   |
| Namespace: teaching-app            |                         | Namespace: research-workloads      |
|                                    |                         |                                    |
| [ App Pod ]                        |                         |                      [ GKE Pod ]   |
|   │ (SPIFFE ID)                    |                         |                    (SPIFFE ID) │   |
|   ▼                                |                         |                                ▼   |
| [ Envoy Sidecar ]                  |                         |                [ Envoy Sidecar ]   |
|   │                                |                         |                                ▲   |
+───┼────────────────────────────────+                         +────────────────────────────────┼───+
    │                                                                                           │
    │ 1. Mutual TLS 1.3 (mTLS) with SPIFFE X.509 SVID Cryptographic Identity                   │
    └==================== Encrypted IPsec Tunnel over TGW ======================================┘
```

### 6.1 Architectural Selection & Technical Justification

- **Selected Pattern:** **Istio Service Mesh with SPIFFE/SPIRE Identity Federation over IPsec Tunnel.**
- **Alternative Evaluated:** Public API Gateways with API Key / OAuth Tokens over Public Internet.
- **Justification:** 
  1. **Zero Static Credentials:** SPIRE automatically issues short-lived X.509 cryptographic identities (SVIDs) directly to pods based on K8s service account tokens. No static API keys exist to leak.
  2. **Mutual TLS (mTLS):** All inter-cluster TCP traffic is transparently encrypted using TLS 1.3 with AES-256-GCM without application code modifications.
  3. **Granular Authorization:** Istio `AuthorizationPolicy` manifests enforce service-to-service access rules based on cryptographic SPIFFE IDs (`spiffe://riverbend.edu/ns/teaching-app/sa/sa-teaching-app`).

---

### 6.2 Cross-Cloud AuthorizationPolicy Manifest (`istio-cross-cloud-authz.yaml`)

```yaml
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: allow-gke-research-sync
  namespace: teaching-app
spec:
  selector:
    matchLabels:
      app: teaching-app-backend
  action: ALLOW
  rules:
  - from:
    - source:
        principals: ["spiffe://riverbend.edu/ns/research-workloads/sa/gke-research-runner"]
    to:
    - operation:
        methods: ["POST"]
        paths: ["/api/v1/research-data/sync"]
```
