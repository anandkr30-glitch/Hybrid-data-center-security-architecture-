# Secure Hybrid Enterprise Network Architecture

Production-grade network architecture, zero-trust security design, and 7-day step-by-step engineering log for a multi-cloud enterprise network. 

The design bridges an on-premises enterprise data center running Red Hat OpenShift with an AWS multi-account landing zone (`us-east-1`) and a secondary GCP research footprint.

---

## Network Architecture Overview

```
+---------------------------------------------------------------------------------------------------+
|                               HYBRID NETWORK ARCHITECTURE AT A GLANCE                             |
+---------------------------------------------------------------------------------------------------+
|  [ ON-PREM DC ]          ==== Direct Connect (10G) ====>   [ AWS HUB ACCOUNT ]                    |
|  10.10.0.0/16            .... IPsec VPN (Backup) ....>   Transit Gateway (tgw-0a1b2c3d)         |
|  OpenShift (ocp-onprem)                                  Direct Connect Gateway (64512)           |
|                                                                    │                              |
|  [ GCP RESEARCH ]        <=== Cross-Cloud IPsec VPN ===            │ Attachments                  |
|  10.30.0.0/16                                                      ▼                              |
|  GKE (gke-research-01)   ┌──────────────────┬──────────────────┬──────────────────┐                |
|                          │ prod-web VPC     │ prod-app VPC     │ prod-db VPC      │                |
|                          │ 10.21.0.0/16      │ 10.22.0.0/16     │ 10.23.0.0/16     │                |
|                          │ Ingress ALB      │ EKS eks-prod-01  │ Aurora Postgres  │                |
|                          └──────────────────┴──────────────────┴──────────────────┘                |
+---------------------------------------------------------------------------------------------------+
```

### Core Specs
* **CIDR Supernet:** `10.20.0.0/14` allocated across 6 AWS accounts (`network-hub`, `prod-web`, `prod-app`, `prod-db`, `shared-services`, `mgmt`).
* **Hybrid Connectivity:** 10 Gbps AWS Direct Connect with sub-second BFD failover ($300\text{ ms} \times 3$) to dual IPsec VPN tunnels over internet.
* **Routing Isolation:** Transit Gateway with disabled default propagation; explicit route tables (`rtb-tgw-web`, `rtb-tgw-app`, `rtb-tgw-db`) enforcing non-transitive web-to-database isolation.
* **Kubernetes Hardening:** Pod Security Standards (Restricted Profile) + 5 Calico/OVN `NetworkPolicy` objects for EKS (`eks-prod-01`) and OpenShift (`ocp-onprem-01`).
* **Zero Trust & Identity:** Identity-Aware Proxy (ZTNA) with Okta OIDC SSO, CrowdStrike Falcon EDR posture checks, and SPIFFE/SPIRE Istio service mesh cross-cloud mTLS bridge.

---

## Repository Structure

```
.
├── README.md
└── architecture/
    ├── module1-high-level-architecture.md
    ├── module2-network-segmentation.md
    ├── module3-iam-ztna-k8s-security.md
    └── module4-implementation-log/
        ├── day1.md
        ├── day2.md
        ├── day3.md
        ├── day4.md
        ├── day5.md
        ├── day6.md
        └── day7.md
```

---

## Modules Directory & Links

### [Module 1 — High-Level Architecture & Traffic Flow](architecture/module1-high-level-architecture.md)
* **Mermaid & ASCII Topologies:** Complete hybrid topology mapping On-Prem DC (`10.10.0.0/16`), AWS TGW (`tgw-0a1b2c3d`), spoke VPCs, and GCP (`10.30.0.0/16`).
* **End-to-End Request Sequence:** Step-by-step sequence tracing a faculty user from campus Wi-Fi through ZTNA, public ALB, EKS microservices, and Aurora PostgreSQL.
* **Boundary Inspection Matrix:** Explicit security control mapping (TGW route tables, NACLs, SGs, NetworkPolicies, IRSA) at every network boundary.
* **Blast Radius Analysis:** Failure containment walkthroughs for (1) a compromised container pod in EKS, and (2) a leaked developer AWS access key.

### [Module 2 — Network Infrastructure & Segmentation Blueprints](architecture/module2-network-segmentation.md)
* **Subnet Allocation Table:** Full CIDR breakdown across web, app, db, and management tiers in dual AZs (`us-east-1a`/`us-east-1b`).
* **TGW Routing Design:** Route propagation, association strategies, and explicit blackhole configurations per VPC attachment.
* **Hybrid BGP Setup:** ASN assignment breakdown (On-Prem `65010`, DXGW `64512`, TGW `64513`, GCP `65020`), BFD timer configs, BGP Local Preference (`200` DX vs `100` VPN), and triple AS-PATH prepending.
* **Firewall & Security Rules:** Stateful Security Group matrices, stateless NACLs by subnet tier, and a VPC Peering vs. TGW decision matrix.

### [Module 3 — IAM, ZTNA & Kubernetes Security Policies](architecture/module3-iam-ztna-k8s-security.md)
* **AWS IAM Policies:** JSON policies with condition keys (`aws:PrincipalTag`, `aws:SourceVpc`, `aws:FederatedProvider`) covering Platform Engineers, Developers, Network Admins, and CI/CD.
* **K8s RBAC Federation:** AWS Identity Center to native K8s `ClusterRole` / `RoleBinding` mapping across namespaces.
* **NetworkPolicy Manifests:** 5 production `networking.k8s.io/v1` policies (`default-deny-all`, `allow-web-to-app`, `allow-app-to-db`, `allow-prometheus`, `allow-dns-egress`).
* **Pod Security Standards:** Namespace labeling spec + Restricted PSS-compliant Deployment manifest.
* **ZTNA & Service Mesh:** Context-aware proxy access control with CrowdStrike EDR scoring, and Istio SPIFFE/SPIRE cross-cloud mTLS bridge.

### [Module 4 — Daily Technical Implementation Log (7-Day Build Log)](architecture/module4-implementation-log/)
* [**Day 1 — TGW & VPC Foundation**](architecture/module4-implementation-log/day1.md): Spoke VPC provisioning, dedicated `/28` TGW attachment subnets, route isolation, and subnet binding fixes.
* [**Day 2 — Direct Connect, Backup VPN & Routing**](architecture/module4-implementation-log/day2.md): DXGW setup, BGP peering, BFD failover testing ($880\text{ ms}$ empirical failover), and asymmetric route fixes.
* [**Day 3 — Security Groups, NACLs & Micro-segmentation**](architecture/module4-implementation-log/day3.md): Stateful SGs, stateless NACLs, WAF v2 configuration, Nmap scan verification, and cross-account SG ID fixes.
* [**Day 4 — IAM Roles, OIDC Federation & Organizations SCPs**](architecture/module4-implementation-log/day4.md): AWS Organizations SCPs, permission boundaries, EKS IRSA setup, and OIDC token claim fixes.
* [**Day 5 — Kubernetes Security, PSS & NetworkPolicies**](architecture/module4-implementation-log/day5.md): PSS Restricted enforcement, NetworkPolicy deployment, admission rejection tests, and CoreDNS egress fixes.
* [**Day 6 — ZTNA & Faculty Access Rollout**](architecture/module4-implementation-log/day6.md): ZTNA App Connectors, Okta FERPA MFA setup, CrowdStrike posture checks, posture violation tests, and CORS header fixes.
* [**Day 7 — SIEM Integration & End-to-End Verification**](architecture/module4-implementation-log/day7.md): Centralized Security Hub/GuardDuty, automated credential revocation Lambda, cross-account KMS fixes, and final verification matrix.

---

## Verification & Testing

Every module includes concrete verification commands to validate configuration state:

```bash
# Verify Transit Gateway Route Isolation (Confirm DB subnets are blackholed from Web tier)
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-0webwebwebweb01 \
  --filters Name=state,Values=active,blackhole

# Validate Pod Security Admission enforcement on restricted namespaces
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: privileged-test-pod
  namespace: teaching-app
spec:
  containers:
  - name: test
    image: alpine
    securityContext:
      privileged: true
EOF
# Output: Forbidden: violates PodSecurity "restricted:v1.29"

# Test network isolation between EKS pods and Aurora DB
kubectl exec -it -n teaching-app deployment/teaching-app-backend -- nc -zv -w 3 10.23.20.88 5432
```

---

## Key Baseline Reference

| Parameter | Value |
| :--- | :--- |
| **AWS Region** | `us-east-1` |
| **On-Prem Subnet** | `10.10.0.0/16` (`ocp-onprem-01`) |
| **Cloud Supernet** | `10.20.0.0/14` |
| **GCP Research Subnet** | `10.30.0.0/16` (`gke-research-01`) |
| **Transit Gateway ID** | `tgw-0a1b2c3d4e5f67890` (ASN `64513`) |
| **Direct Connect Gateway ID** | `dxgw-0a1b2c3d4e5f67890` (ASN `64512`) |
| **On-Prem BGP ASN** | `65010` |
| **GCP BGP ASN** | `65020` |

---

## License

[MIT License](LICENSE)
