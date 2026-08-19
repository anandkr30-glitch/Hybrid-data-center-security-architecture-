# Module 2 — Network Infrastructure & Segmentation Blueprints
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Author:** Principal Cloud Security & Enterprise Network Architect  
**Scope:** AWS Primary (`us-east-1`), On-Prem DC (`ocp-onprem-01`), GCP Secondary (`gke-research-01`)  
**Document Version:** 1.0.0  

---

## 1. Comprehensive CIDR & Subnetting Allocation Schema

Riverbend University's cloud network footprint utilizes the reserved supernet block `10.20.0.0/14` (`10.20.0.0` – `10.23.255.255`), complemented by `10.24.0.0/16` for Shared Services and `10.25.0.0/16` for Management. All subnets are dual-AZ (`us-east-1a` and `us-east-1b`) for high availability.

### 1.1 Master Supernet Breakdown

| VPC Name | AWS Account | Account ID | VPC CIDR | Primary Workload / Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `network-hub-vpc` | `network-hub` | `111111111111` | `10.20.0.0/16` | Transit Gateway, GWLB, Palo Alto Inspection |
| `prod-web-vpc` | `prod-web` | `222222222222` | `10.21.0.0/16` | External ALBs, WAF v2, Nginx Reverse Proxies |
| `prod-app-vpc` | `prod-app` | `333333333333` | `10.22.0.0/16` | EKS Cluster `eks-prod-01` Worker Nodes & Pods |
| `prod-db-vpc` | `prod-db` | `444444444444` | `10.23.0.0/16` | Aurora PostgreSQL (`prod-db-cluster`), KMS |
| `shared-services-vpc` | `shared-services` | `555555555555` | `10.24.0.0/16` | GitLab Enterprise, Canvas LMS, ZTNA Proxy |
| `mgmt-vpc` | `mgmt` | `000000000000` | `10.25.0.0/16` | IAM Identity Center, Security Hub, OpenSearch |
| *On-Prem DC* | *On-Premises* | *N/A* | `10.10.0.0/16` | OpenShift `ocp-onprem-01`, Campus Wi-Fi |
| *GCP Research* | *GCP Project* | *N/A* | `10.30.0.0/16` | GKE Cluster `gke-research-01` |

---

### 1.2 Granular Subnetting Table (All VPC Tiers × AZs)

```
                                SUBNETWORK ARCHITECTURE MATRIX
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ 10.20.0.0/16  network-hub VPC  [GWLB / Firewall / DXGW / VPN Attachments]                 │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ 10.21.0.0/16  prod-web VPC     [Public ALB: 10.21.1.0/24 | Private Proxy: 10.21.10.0/24]   │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ 10.22.0.0/16  prod-app VPC     [EKS Nodes: 10.22.10.0/23 | EKS Control: 10.22.1.0/28]      │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ 10.23.0.0/16  prod-db VPC      [DB Subnet A: 10.23.20.0/24 | DB Subnet B: 10.23.21.0/24]   │
├──────────────────────────────────────────────────────────────────────────────────────────┤
│ 10.24.0.0/16  shared-services  [GitLab/LMS: 10.24.10.0/24 | ZTNA: 10.24.5.0/24]           │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

| VPC Name | Subnet Logical Name | Subnet CIDR | AZ | Usable IPs | Route Table Type | Associated Gateway / Target |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`network-hub-vpc`** | `snet-hub-public-1a` | `10.20.1.0/24` | `us-east-1a` | 251 | Public | Internet Gateway (`igw-hub`) |
| | `snet-hub-public-1b` | `10.20.2.0/24` | `us-east-1b` | 251 | Public | Internet Gateway (`igw-hub`) |
| | `snet-hub-fw-1a` | `10.20.10.0/24` | `us-east-1a` | 251 | FW Inspection | GWLB Endpoint (`vpce-gwlb-1a`) |
| | `snet-hub-fw-1b` | `10.20.11.0/24` | `us-east-1b` | 251 | FW Inspection | GWLB Endpoint (`vpce-gwlb-1b`) |
| | `snet-hub-tgw-1a` | `10.20.200.0/28` | `us-east-1a` | 11 | TGW Dedicated | Transit Gateway (`tgw-0a1b2c3d`) |
| | `snet-hub-tgw-1b` | `10.20.200.16/28` | `us-east-1b` | 11 | TGW Dedicated | Transit Gateway (`tgw-0a1b2c3d`) |
| **`prod-web-vpc`** | `snet-web-public-1a` | `10.21.1.0/24` | `us-east-1a` | 251 | Public Ingress | Internet Gateway (`igw-web`) |
| | `snet-web-public-1b` | `10.21.2.0/24` | `us-east-1b` | 251 | Public Ingress | Internet Gateway (`igw-web`) |
| | `snet-web-private-1a` | `10.21.10.0/24` | `us-east-1a` | 251 | App Proxy | NAT Gateway / TGW |
| | `snet-web-private-1b` | `10.21.11.0/24` | `us-east-1b` | 251 | App Proxy | NAT Gateway / TGW |
| | `snet-web-tgw-1a` | `10.21.200.0/28` | `us-east-1a` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |
| | `snet-web-tgw-1b` | `10.21.200.16/28` | `us-east-1b` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |
| **`prod-app-vpc`** | `snet-app-eks-control-1a`| `10.22.1.0/28` | `us-east-1a` | 11 | Private Isolated| EKS Managed Control Plane |
| | `snet-app-eks-control-1b`| `10.22.1.16/28` | `us-east-1b` | 11 | Private Isolated| EKS Managed Control Plane |
| | `snet-app-eks-nodes-1a` | `10.22.10.0/23` | `us-east-1a` | 507 | Private EKS | TGW (`0.0.0.0/0` -> TGW Hub) |
| | `snet-app-eks-nodes-1b` | `10.22.12.0/23` | `us-east-1b` | 507 | Private EKS | TGW (`0.0.0.0/0` -> TGW Hub) |
| | `snet-app-tgw-1a` | `10.22.200.0/28` | `us-east-1a` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |
| | `snet-app-tgw-1b` | `10.22.200.16/28` | `us-east-1b` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |
| **`prod-db-vpc`** | `snet-db-isolated-1a` | `10.23.20.0/24` | `us-east-1a` | 251 | Isolated DB | Local VPC Only (No IGW/NAT) |
| | `snet-db-isolated-1b` | `10.23.21.0/24` | `us-east-1b` | 251 | Isolated DB | Local VPC Only (No IGW/NAT) |
| | `snet-db-tgw-1a` | `10.23.200.0/28` | `us-east-1a` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |
| | `snet-db-tgw-1b` | `10.23.200.16/28` | `us-east-1b` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |
| **`shared-services`** | `snet-shared-apps-1a` | `10.24.10.0/24` | `us-east-1a` | 251 | Shared App Tier | TGW Attachment |
| | `snet-shared-apps-1b` | `10.24.11.0/24` | `us-east-1b` | 251 | Shared App Tier | TGW Attachment |
| | `snet-shared-ztna-1a` | `10.24.5.0/24` | `us-east-1a` | 251 | ZTNA Proxy | TGW Attachment |
| | `snet-shared-tgw-1a` | `10.24.200.0/28` | `us-east-1a` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |
| **`mgmt-vpc`** | `snet-mgmt-sec-1a` | `10.25.10.0/24` | `us-east-1a` | 251 | Security Ops | TGW Attachment |
| | `snet-mgmt-tgw-1a` | `10.25.200.0/28` | `us-east-1a` | 11 | TGW Attachment | Transit Gateway (`tgw-0a1b2c3d`) |

---

## 2. Transit Gateway Route Table Architecture & Segmented Propagation Strategy

AWS Transit Gateway (`tgw-0a1b2c3d4e5f67890`) acts as the central router. Default route table association and propagation are **DISABLED** on the TGW to enforce explicit, least-privilege route tables per security domain.

```
                                  TGW ROUTE ISOLATION MAP
┌──────────────────────┐        Assoc        ┌────────────────────────────────────────────────┐
│ prod-web Attachment  │────────────────────>│ rtb-tgw-web                                    │
└──────────────────────┘                     │ • Route 10.22.0.0/16 -> prod-app               │
                                             │ • NO ROUTE to prod-db (10.23.0.0/16)         │
                                             └────────────────────────────────────────────────┘
┌──────────────────────┐        Assoc        ┌────────────────────────────────────────────────┐
│ prod-app Attachment  │────────────────────>│ rtb-tgw-app                                    │
└──────────────────────┘                     │ • Route 10.23.0.0/16 -> prod-db                │
                                             │ • Route 10.24.0.0/16 -> shared-services       │
                                             │ • Route 0.0.0.0/0    -> Inspection VPC         │
                                             └────────────────────────────────────────────────┘
┌──────────────────────┐        Assoc        ┌────────────────────────────────────────────────┐
│ prod-db Attachment   │────────────────────>│ rtb-tgw-db                                     │
└──────────────────────┘                     │ • Route 10.22.0.0/16 -> prod-app               │
                                             │ • NO ROUTE to prod-web or On-Prem Internet    │
                                             └────────────────────────────────────────────────┘
```

### 2.1 TGW Route Table Matrix & Rules

#### Table A: `rtb-tgw-web` (Associated with `prod-web-vpc` Attachment)
*Security Goal:* Web tier can forward traffic ONLY to `prod-app` and `shared-services`. Direct access to `prod-db`, `mgmt`, or On-Prem internal subnets is strictly prevented at the routing layer.

| Destination CIDR | Target Attachment | Route Type | Security Rationale |
| :--- | :--- | :--- | :--- |
| `10.22.0.0/16` (`prod-app`) | `tgw-attach-prod-app` | Static / Propagated | Forwards external requests to EKS worker node Ingress. |
| `10.24.0.0/16` (`shared-services`) | `tgw-attach-shared` | Propagated | Forwards authentication requests to ZTNA/IdP proxy. |
| `10.23.0.0/16` (`prod-db`) | **BLACKHOLE** | Static | **Explicit Drop:** Web servers can NEVER reach DB directly. |
| `10.10.0.0/16` (On-Prem) | **BLACKHOLE** | Static | Prevents perimeter compromises from pivoting on-prem. |
| `0.0.0.0/0` | `tgw-attach-inspection` | Static | Outbound traffic forced through central Palo Alto firewalls. |

---

#### Table B: `rtb-tgw-app` (Associated with `prod-app-vpc` Attachment)
*Security Goal:* Application tier (`eks-prod-01`) can communicate with `prod-db`, `shared-services` (GitLab/LMS), and GCP `gke-research-01`. Direct routing to `prod-web` subnets is prohibited.

| Destination CIDR | Target Attachment | Route Type | Security Rationale |
| :--- | :--- | :--- | :--- |
| `10.23.0.0/16` (`prod-db`) | `tgw-attach-prod-db` | Propagated | Allows application microservices to query PostgreSQL DB. |
| `10.24.0.0/16` (`shared-services`) | `tgw-attach-shared` | Propagated | Allows CI/CD deployment runners to push to EKS. |
| `10.30.0.0/16` (GCP Research) | `tgw-attach-gcp-vpn` | Propagated | Cross-cloud sync between `eks-prod-01` and `gke-research-01`. |
| `10.10.0.0/16` (On-Prem DC) | `tgw-attach-inspection` | Static | On-prem access forced through central FW for stateful inspection. |
| `0.0.0.0/0` | `tgw-attach-inspection` | Static | Default egress to GWLB Palo Alto FW cluster. |

---

#### Table C: `rtb-tgw-db` (Associated with `prod-db-vpc` Attachment)
*Security Goal:* Database tier is completely isolated. Routes return packets ONLY to `prod-app` and `shared-services` (for DB backup routines). No internet route (`0.0.0.0/0`) exists.

| Destination CIDR | Target Attachment | Route Type | Security Rationale |
| :--- | :--- | :--- | :--- |
| `10.22.0.0/16` (`prod-app`) | `tgw-attach-prod-app` | Propagated | Return path for SQL queries originating from EKS. |
| `10.24.0.0/16` (`shared-services`) | `tgw-attach-shared` | Propagated | Allows DB backup agent to stream to centralized backup vault. |
| `0.0.0.0/0` | **BLACKHOLE** | Static | **No Internet Access:** Database subnets have zero internet egress. |
| `10.21.0.0/16` (`prod-web`) | **BLACKHOLE** | Static | Drops any invalid packet originating from web tier. |

---

#### Table D: `rtb-tgw-onprem` (Associated with Direct Connect & VPN Attachments)
*Security Goal:* Controls ingress from On-Premises DC (`10.10.0.0/16`). Allows access ONLY to `shared-services` and `prod-app` via central inspection.

| Destination CIDR | Target Attachment | Route Type | Security Rationale |
| :--- | :--- | :--- | :--- |
| `10.24.0.0/16` (`shared-services`) | `tgw-attach-shared` | Propagated | Campus users access internal GitLab & LMS. |
| `10.22.0.0/16` (`prod-app`) | `tgw-attach-inspection` | Static | On-Prem to EKS traffic routed through Palo Alto FW first. |
| `10.23.0.0/16` (`prod-db`) | **BLACKHOLE** | Static | On-prem workstations CANNOT query DB directly. |

---

## 3. Direct Connect & Backup VPN Hybrid Architecture

Riverbend University connects its main data center (`10.10.0.0/16`) to AWS using a primary **10 Gbps AWS Direct Connect (DX)** circuit and a secondary **IPsec VPN** tunnel over the public Internet for automated failover.

```
                               HYBRID CONNECTIVITY & BGP PATH SELECTION
                               
+------------------------------------+                         +------------------------------------+
| ON-PREM ENTERPRISE DATA CENTER     |                         | AWS HUB ACCOUNT (network-hub)      |
| On-Prem Router: DXR (ASN 65010)    |                         | Transit Gateway (ASN 64513)        |
|                                    |                         |                                    |
| [Primary]  DX Transit VIF          |======== BGP Link =======| Direct Connect Gateway (ASN 64512) |
|            Med: 50 | LocalPref: 200|                         | LocalPref: 200 (Active)            |
|            AS-Path: 65010          |                         |                                    |
|                                    |                         |                                    |
| [Backup]   IPsec VPN Tunnel        |........ BGP Link .......| Virtual Private Gateway (VGW)      |
|            Med: 100| LocalPref: 100|                         | LocalPref: 100 (Standby)           |
|            AS-Path: 65010 65010 65010                        |                                    |
+------------------------------------+                         +------------------------------------+
```

### 3.1 Autonomous System Numbers (ASN) & BGP Design Matrix

| Component / Link | BGP ASN | Primary / Secondary | BGP Metric / Community | Active Path Selection Rule |
| :--- | :--- | :--- | :--- | :--- |
| **On-Prem Data Center** | `65010` | Customer Gateway | Local Pref: 200 (DX), 100 (VPN) | Prefer DX for outbound to AWS |
| **AWS Direct Connect Gateway** | `64512` | Primary DX Hub | BGP Community `7224:7200` (High) | AWS prefers DX for inbound to On-Prem |
| **AWS Transit Gateway** | `64513` | Cloud Hub | Core Interconnect | Handles cross-VPC and hybrid routes |
| **AWS VPN Gateway (VGW)** | `64513` | Backup IPsec | AS-Prepending `65010 65010 65010` | Deprioritizes VPN path over Internet |
| **GCP Cloud Router** | `65020` | Cross-Cloud Interconnect| Multi-Exit Discriminator (MED) 100| Routes `10.30.0.0/16` to TGW |

---

### 3.2 Dynamic Failover & BFD Configuration

To guarantee sub-second failure detection when the Direct Connect physical link drops:
1. **Bidirectional Forwarding Detection (BFD):** Configured on the BGP session between On-Prem Router `DXR` and AWS DXGW.
   - **BFD Minimum Interval:** `300 ms`
   - **BFD Multiplier:** `3` (Detection Time = $300\text{ ms} \times 3 = 900\text{ ms}$).
2. **Inbound Traffic Control (On-Prem to AWS):**
   - On-Prem router sets BGP `Local-Preference 200` for routes learned over Direct Connect.
   - On-Prem router sets BGP `Local-Preference 100` for routes learned over IPsec VPN.
3. **Outbound Traffic Control (AWS to On-Prem):**
   - On-Prem router advertises `10.10.0.0/16` over DX with standard AS-PATH (`65010`).
   - On-Prem router advertises `10.10.0.0/16` over IPsec VPN with **AS-PATH Prepending** (`65010 65010 65010 65010`).
   - AWS Transit Gateway selects the path with the shortest AS-PATH (Direct Connect). If DX fails, BGP withdraws the DX route within 1 second, and traffic instantly shifts to the IPsec VPN tunnel.

---

## 4. Security Group Rule Matrices (Stateful Micro-segmentation)

Security Groups enforce stateful firewalling at the Elastic Network Interface (ENI) level. Rules reference Security Group IDs across accounts wherever possible rather than IP blocks to prevent IP-spoofing and drift.

### 4.1 `prod-web` VPC Security Groups

#### SG 1: `sg-web-alb` (Public Application Load Balancer)
*Account:* `222222222222` (`prod-web`)

| Direction | Type / Protocol | Port Range | Source / Destination | Business & Security Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Ingress** | HTTPS / TCP | `443` | `0.0.0.0/0` | Public TLS ingress for faculty/students accessing web apps. |
| **Ingress** | HTTP / TCP | `80` | `0.0.0.0/0` | HTTP traffic redirected immediately to HTTPS 443 by ALB. |
| **Egress** | Custom TCP | `8080` | `sg-web-proxy` (`222222222222`) | Forwards decrypted HTTPS requests to Nginx reverse proxy tier. |

#### SG 2: `sg-web-proxy` (Nginx Reverse Proxy Tier)
*Account:* `222222222222` (`prod-web`)

| Direction | Type / Protocol | Port Range | Source / Destination | Business & Security Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Ingress** | Custom TCP | `8080` | `sg-web-alb` (`222222222222`) | Accepts forwarded traffic strictly from Public Ingress ALB. |
| **Egress** | Custom TCP | `30443` | `sg-eks-nodes` (`333333333333`) | Cross-account access over TGW to EKS NodePort Ingress. |

---

### 4.2 `prod-app` VPC Security Groups (`eks-prod-01`)

#### SG 3: `sg-eks-controlplane` (EKS Cluster Control Plane)
*Account:* `333333333333` (`prod-app`)

| Direction | Type / Protocol | Port Range | Source / Destination | Business & Security Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Ingress** | HTTPS / TCP | `443` | `sg-eks-nodes` (`333333333333`) | Kubelet communication from worker nodes to API server. |
| **Ingress** | HTTPS / TCP | `443` | `sg-mgmt-ssm-bastion` (`000000000000`) | Cluster administration from Mgmt account admin bastion. |
| **Egress** | Custom TCP | `10250` | `sg-eks-nodes` (`333333333333`) | Control plane to worker node kubelet metrics/logs API. |

#### SG 4: `sg-eks-nodes` (EKS Worker Node Group)
*Account:* `333333333333` (`prod-app`)

| Direction | Type / Protocol | Port Range | Source / Destination | Business & Security Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Ingress** | Custom TCP | `30443` | `sg-web-proxy` (`222222222222`) | Accepts ingress web app traffic from prod-web Nginx proxies. |
| **Ingress** | Custom TCP | `10250` | `sg-eks-controlplane` (`333333333333`) | Receives commands/logs requests from EKS control plane. |
| **Ingress** | All Traffic | `All` | `sg-eks-nodes` (`333333333333`) | Intra-node Pod overlay networking (Calico / AWS VPC CNI). |
| **Egress** | PostgreSQL / TCP| `5432` | `sg-prod-db-aurora` (`444444444444`) | App pods query Aurora PostgreSQL DB in `prod-db` VPC. |
| **Egress** | HTTPS / TCP | `443` | `10.20.0.0/16` (`network-hub`) | Egress to NAT Gateways / ECR Endpoints in hub VPC. |

---

### 4.3 `prod-db` VPC Security Groups (Aurora PostgreSQL)

#### SG 5: `sg-prod-db-aurora` (Aurora DB Cluster)
*Account:* `444444444444` (`prod-db`)

| Direction | Type / Protocol | Port Range | Source / Destination | Business & Security Justification |
| :--- | :--- | :--- | :--- | :--- |
| **Ingress** | PostgreSQL / TCP| `5432` | `sg-eks-nodes` (`333333333333`) | **Strict Database Access:** Allows SQL queries ONLY from EKS. |
| **Ingress** | PostgreSQL / TCP| `5432` | `sg-shared-apps` (`555555555555`) | Allows automated DB backup worker in shared-services. |
| **Egress** | **NONE** | **N/A** | **NONE** | **Stateful Isolation:** DB creates no outbound sessions. |

---

## 5. Network Access Control Lists (NACLs) by Subnet Tier

NACLs provide a stateless, mandatory defense layer below Security Groups. They operate at the subnet boundary to intercept malformed traffic, port scans, and compromised instances attempting unauthorized lateral egress.

```
                          SECURITY GROUPS vs NACL PROTECTION LAYERS
                          
+---------------------------------------------------------------------------------------------------+
| SUBNET BOUNDARY (Stateless NACL Rule Evaluation)                                                 |
|  [ Ingress Packet ] ===> Check NACL Rules (100-300) ===> Deny if unauthorized IP/Port/Protocol    |
|                             │ Pass                                                                |
|                             ▼                                                                     |
| ENI BOUNDARY (Stateful Security Group Rule Evaluation)                                            |
|  [ Ingress Packet ] ===> Check SG Ingress Rules     ===> Deny if unauthorized SG/CIDR             |
|                             │ Pass                                                                |
|                             ▼                                                                     |
| TARGET CONTAINER / INSTANCE (e.g. eks-prod-01 Pod)                                               |
+---------------------------------------------------------------------------------------------------+
```

### 5.1 Public Subnet NACL (`nacl-web-public`) — `prod-web`

| Rule # | Direction | Protocol | Port Range | Source CIDR | Action | Security Function / What it Catches |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **100** | Ingress | TCP | `443` | `0.0.0.0/0` | **ALLOW** | Permits HTTPS inbound traffic to ALB. |
| **110** | Ingress | TCP | `80` | `0.0.0.0/0` | **ALLOW** | Permits HTTP inbound traffic for TLS redirect. |
| **120** | Ingress | TCP | `1024-65535`| `0.0.0.0/0` | **ALLOW** | Return ephemeral traffic from outbound NAT responses. |
| **200** | Ingress | ALL | ALL | `10.10.0.0/16` (On-Prem) | **ALLOW** | Permits direct campus access to public web tier. |
| **999** | Ingress | ALL | ALL | `0.0.0.0/0` | **DENY** | **Default Deny:** Blocks non-web protocols (SSH, RDP, SMB). |
| **100** | Egress | TCP | `1024-65535`| `0.0.0.0/0` | **ALLOW** | Outbound responses to internet client ephemeral ports. |
| **110** | Egress | TCP | `8080` | `10.21.10.0/24` | **ALLOW** | Outbound requests to private Nginx proxies. |
| **999** | Egress | ALL | ALL | `0.0.0.0/0` | **DENY** | **Default Deny:** Catches rogue outbound connections. |

---

### 5.2 Application Private Subnet NACL (`nacl-app-private`) — `prod-app`

| Rule # | Direction | Protocol | Port Range | Source CIDR | Action | Security Function / What it Catches |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **100** | Ingress | TCP | `30443` | `10.21.0.0/16` (`prod-web`)| **ALLOW** | Permits web traffic from `prod-web` proxies only. |
| **110** | Ingress | TCP | `443` | `10.25.0.0/16` (`mgmt`) | **ALLOW** | Management API access from administrative bastions. |
| **120** | Ingress | TCP | `1024-65535`| `10.23.0.0/16` (`prod-db`) | **ALLOW** | Return traffic from Aurora DB SQL responses. |
| **130** | Ingress | TCP | `1024-65535`| `10.20.0.0/16` (`hub`) | **ALLOW** | Return traffic from internet egress via GWLB/NAT. |
| **300** | Ingress | ALL | ALL | `10.21.0.0/16` (`web`) | **DENY** | **Stateless Catch:** Denies web tier trying SSH/Kubelet. |
| **999** | Ingress | ALL | ALL | `0.0.0.0/0` | **DENY** | **Default Deny.** |
| **100** | Egress | TCP | `5432` | `10.23.0.0/16` (`prod-db`) | **ALLOW** | Egress SQL queries to `prod-db` Aurora cluster. |
| **110** | Egress | TCP | `443` | `0.0.0.0/0` | **ALLOW** | Outbound HTTPS for AWS APIs (ECR, S3, STS). |
| **120** | Egress | TCP | `1024-65535`| `10.21.0.0/16` (`web`) | **ALLOW** | Ephemeral return responses to `prod-web` proxies. |
| **300** | Egress | ALL | ALL | `10.10.0.0/16` (On-Prem) | **DENY** | **Stateless Catch:** Prevents pod exfiltration on-prem. |
| **999** | Egress | ALL | ALL | `0.0.0.0/0` | **DENY** | **Default Deny.** |

---

### 5.3 Database Isolated Subnet NACL (`nacl-db-isolated`) — `prod-db`

| Rule # | Direction | Protocol | Port Range | Source CIDR | Action | Security Function / What it Catches |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **100** | Ingress | TCP | `5432` | `10.22.10.0/23` (`prod-app`)| **ALLOW** | Permits SQL queries strictly from EKS node subnets. |
| **110** | Ingress | TCP | `5432` | `10.24.10.0/24` (`shared`)| **ALLOW** | Permits DB backup traffic from shared-services. |
| **200** | Ingress | ALL | ALL | `10.21.0.0/16` (`web`) | **DENY** | **Stateless Catch:** Blocks ALL web-tier packets completely. |
| **210** | Ingress | ALL | ALL | `10.10.0.0/16` (On-Prem) | **DENY** | **Stateless Catch:** Blocks direct on-prem traffic. |
| **999** | Ingress | ALL | ALL | `0.0.0.0/0` | **DENY** | **Default Deny.** |
| **100** | Egress | TCP | `1024-65535`| `10.22.10.0/23` (`app`) | **ALLOW** | SQL response traffic to EKS node ephemeral ports. |
| **110** | Egress | TCP | `1024-65535`| `10.24.10.0/24` (`shared`)| **ALLOW** | SQL response traffic to backup workers. |
| **999** | Egress | ALL | ALL | `0.0.0.0/0` | **DENY** | **Default Deny:** Zero outbound internet/lateral egress. |

---

### 5.4 What NACLs Catch That Security Groups Miss
1. **Compromised Instance Ephemeral Port Attacks:** Security groups are stateful and automatically permit return traffic. If a malware process on an app node opens a reverse shell on a non-standard port, an SG allowing outbound HTTPS might miss it if piggybacked. NACLs explicitly restrict destination CIDRs and ephemeral ranges statelessly.
2. **Security Group Misconfiguration Protection:** If a junior admin accidentally modifies `sg-prod-db-aurora` to `0.0.0.0/0` (allow all ingress on port 5432), **NACL rule 200/210** still drops packets from `prod-web` (`10.21.0.0/16`) and On-Prem (`10.10.0.0/16`) at the subnet boundary.
3. **Stateless Raw Protocol Block:** SGs cannot block specific non-TCP/UDP IP protocols (e.g. GRE, IGMP, ICMP sweeps). NACLs can evaluate raw IP protocol numbers and drop ICMP recon scans before reaching instance ENIs.

---

## 6. VPC Peering vs. Transit Gateway Architecture Decision Matrix

```
                             INTER-VPC INTERCONNECT ARCHITECTURE
                             
                     ┌──────────────────────────────────────────────┐
                     │          Transit Gateway Hub (TGW)           │
                     │    Centrally Inspected & Isolated Hub       │
                     └──────────────────────┬───────────────────────┘
                                            │
               ┌────────────────────────────┼────────────────────────────┐
               │ Standard Segmented Paths   │ Central Inspection Path    │
               ▼                            ▼                            ▼
   ┌──────────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
   │ prod-web <-> prod-app│     │ All Internet Egress  │     │ On-Prem <-> Cloud    │
   │ via TGW (rtb-web)    │     │ via GWLB Firewall    │     │ via DX + TGW         │
   └──────────────────────┘     └──────────────────────┘     └──────────────────────┘
```

### 6.1 Architectural Trade-Off Analysis

| Interconnection Path | Selected Mechanism | Alternative Evaluated | Trade-Off Rationale & Technical Decision |
| :--- | :--- | :--- | :--- |
| **`prod-web` $\leftrightarrow$ `prod-app`** | **Transit Gateway** | Direct VPC Peering | **Decision:** TGW. Peering creates a non-transitive mesh that bypasses central TGW route tables. TGW allows central inspection in `network-hub` if deep packet analysis is needed later. |
| **`prod-app` $\leftrightarrow$ `prod-db`** | **Transit Gateway** | Direct VPC Peering | **Decision:** TGW. Ensures `prod-db` has zero peering connections to `prod-web`. Route table isolation on TGW enforces strict blackholing of web-to-db traffic. |
| **`shared-services` $\leftrightarrow$ All VPCs** | **Transit Gateway** | VPC Peering Mesh | **Decision:** TGW. A peering mesh would require $N(N-1)/2 = 15$ separate peering connections across 6 accounts. TGW simplifies management into a single hub attachment per VPC. |
| **Central Egress to Internet** | **Transit Gateway + GWLB** | Local NAT GWs | **Decision:** TGW + Central GWLB. Placing NAT Gateways in every VPC costs more in operational overhead and prevents centralized SSL decryption inspection by Palo Alto NGWFs. |
| **Cross-Cloud (AWS $\leftrightarrow$ GCP)** | **TGW + IPsec VPN** | Dedicated Cloud Interconnect | **Decision:** IPsec VPN to TGW. Research traffic volume between `eks-prod-01` and `gke-research-01` is ~500 Mbps, making dedicated 10G Interconnect cost-prohibitive. IPsec over TGW provides AES-256 encryption at low cost. |
