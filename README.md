# Secure Hybrid Enterprise Network Architecture

Production-grade network architecture, zero-trust security design, and 7-day step-by-step engineering log for a multi-cloud enterprise network. 

Developed for the **Cisco Virtual Internship Program 2026 (Cybersecurity Domain)**.

---

## Context & Problem Statement

This project addresses the **Cisco Virtual Internship Program 2026 Cybersecurity Problem Statement**:

> *Many applications are hosted in the enterprise datacenter as well as public cloud today. Most applications and "workloads" are hybrid... Your task is to design a secure hybrid datacenter network architecture that supports applications connecting or using services between private datacenter and public cloud. How should IAM function? What kind of security groups must be utilized? How can applications be segmented in VPCs such that we can mitigate any attack on a single application from spreading into other applications, VPCs or into the enterprise network itself?*

### Project Mandates & Core Architecture
* **Hybrid Segmentation:** AWS Multi-Account landing zone (`us-east-1`, `10.20.0.0/14` supernet) connected to an On-Prem OpenShift data center (`10.10.0.0/16`) via 10 Gbps Direct Connect + IPsec VPN backup.
* **Non-Transitive Routing:** AWS Transit Gateway (`tgw-0a1b2c3d`) with explicit route tables (`rtb-tgw-web`, `rtb-tgw-app`, `rtb-tgw-db`) preventing web-tier to database lateral movement.
* **Container & Kubernetes Security:** Pod Security Standards (Restricted Profile) + 5 Calico/OVN `NetworkPolicy` objects for EKS (`eks-prod-01`) and OpenShift (`ocp-onprem-01`).
* **Zero Trust & IAM:** Identity-Aware Proxy (ZTNA) with Okta OIDC SSO, CrowdStrike Falcon EDR posture checks, and SPIFFE/SPIRE Istio service mesh cross-cloud mTLS bridge to GCP (`gke-research-01`).

---

## Network Architecture Diagram

![Hybrid Enterprise Cloud Security Architecture](architecture/hybrid_security_flowchart.jpg)

---

## Cisco Packet Tracer Simulation Solution (.pkt)

The interactive Packet Tracer simulation topology with verified 0% packet loss, Cisco ASA 5506-X DMZ firewall stateful inspection, sticky MAC port-security, and AAA TACACS+ server is available in the repository at:

👉 [**architecture/Riverbend_Hybrid_Security_Architecture.pkt**](architecture/Riverbend_Hybrid_Security_Architecture.pkt)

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
| **Program** | Cisco Virtual Internship Program 2026 (Cybersecurity Domain) |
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
