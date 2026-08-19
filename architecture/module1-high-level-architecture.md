# Module 1 — High-Level Architecture & Traffic Flow
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Author:** Principal Cloud Security & Enterprise Network Architect  
**Scope:** AWS Primary (`us-east-1`), On-Prem DC (`ocp-onprem-01`), GKE Secondary (`gke-research-01`), ZTNA Access  
**Document Version:** 1.0.0  

---

## 1. Executive Summary & Baseline Architecture Parameters

Riverbend University's enterprise network topology bridges an on-premises data center with a multi-account AWS cloud environment and a dedicated GCP research environment. The primary security mandate is strict compliance with **FERPA** regulations governing student data, protection of high-value research intellectual property, and zero-trust isolation between educational, administrative, web, application, and database tiers.

### 1.1 Enterprise Baseline Constants
All subsequent architectural specifications, subnetting, route tables, security controls, and logs adhere strictly to these non-negotiable parameters:

| Parameter | Value / Range | Description / Owner Account |
| :--- | :--- | :--- |
| **Organization Name** | Riverbend University | AWS Organizations Root |
| **On-Prem Data Center** | `10.10.0.0/16` | Main Campus DC (`ocp-onprem-01`) |
| **On-Prem K8s Cluster** | `ocp-onprem-01` | Red Hat OpenShift Container Platform v4.14 |
| **AWS Primary Region** | `us-east-1` | Primary Cloud Footprint |
| **AWS Cloud CIDR Allocation** | `10.20.0.0/14` | Supernet (`10.20.0.0` - `10.23.255.255`) |
| **AWS Hub Account** | `network-hub` | Account ID: `111111111111` |
| **AWS Mgmt Account** | `mgmt` | Account ID: `000000000000` |
| **AWS Web Account** | `prod-web` | Account ID: `222222222222` |
| **AWS App Account** | `prod-app` | Account ID: `333333333333` |
| **AWS DB Account** | `prod-db` | Account ID: `444444444444` |
| **AWS Shared Svcs Account** | `shared-services` | Account ID: `555555555555` |
| **AWS EKS Cluster** | `eks-prod-01` | Kubernetes v1.29 in `prod-app` VPC |
| **GCP Project & Cluster** | `riverbend-research-gcp` | GKE Cluster: `gke-research-01` (`10.30.0.0/16`) |
| **Hybrid Interconnect** | AWS Direct Connect | 10 Gbps DX Dedicated (Backup: IPsec VPN) |
| **User Base** | ~2,500 Faculty & Staff | Campus Wi-Fi + Remote ZTNA Users |

---

## 2. High-Level Hybrid Topology (Mermaid Diagram)

The overall hybrid network architecture utilizes an AWS Transit Gateway (`tgw-0a1b2c3d4e5f67890`) hosted in the `network-hub` account as the central routing hub. Spoke VPCs attach to the TGW via dedicated Transit Gateway Subnets (`/28` per AZ). Cross-cloud connection to GCP uses a high-performance IPsec VPN / Interconnect bridge terminating on the TGW.

```mermaid
flowchart TB
    subgraph ONPREM["On-Premises Enterprise Data Center (10.10.0.0/16)"]
        direction TB
        OCP["OpenShift Cluster<br/><b>ocp-onprem-01</b><br/>(10.10.10.0/23)"]
        FAC_LAN["Faculty Campus Wi-Fi / Subnet<br/>(10.10.100.0/22)"]
        DXR["On-Prem DX Router<br/>(BGP ASN 65010)"]
        VPNR["On-Prem IPsec Gateway<br/>(Backup Path)"]
        FAC_LAN --> DXR
        OCP --> DXR
        FAC_LAN -. Backup .-> VPNR
    end

    subgraph AWS_HUB["AWS network-hub Account (111111111111)"]
        direction TB
        DXGW["AWS Direct Connect Gateway<br/>(DXGW - ASN 64512)"]
        VGW["AWS Virtual Private Gateway<br/>(VPN Backup)"]
        TGW["AWS Transit Gateway<br/><b>tgw-0a1b2c3d4e5f67890</b><br/>(ASN 64513)"]
        FW_VPC["Inspection VPC<br/>(10.20.0.0/16)<br/>Palo Alto / GWLB Firewall Tier"]
        
        DXGW <--> TGW
        VGW <--> TGW
        TGW <--> FW_VPC
    end

    subgraph AWS_SPOKES["AWS Spoke VPCs (10.20.0.0/14)"]
        direction TB
        subgraph VPC_WEB["prod-web Account (222222222222) - VPC (10.21.0.0/16)"]
            ALB_WEB["External Ingress ALB<br/>(Public Subnets)"]
            WEB_EC2["Nginx / App Proxies<br/>(Private Subnets)"]
            ALB_WEB --> WEB_EC2
        end

        subgraph VPC_APP["prod-app Account (333333333333) - VPC (10.22.0.0/16)"]
            EKS["AWS EKS Cluster<br/><b>eks-prod-01</b><br/>(Private Subnets 10.22.10.0/23)"]
        end

        subgraph VPC_DB["prod-db Account (444444444444) - VPC (10.23.0.0/16)"]
            RDS["Amazon Aurora PostgreSQL<br/><b>prod-db-cluster</b><br/>(Isolated DB Subnets 10.23.20.0/24)"]
        end

        subgraph VPC_SHARED["shared-services Account (555555555555) - VPC (10.24.0.0/16)"]
            GITLAB["GitLab Enterprise<br/>(10.24.10.15)"]
            LMS["Canvas LMS<br/>(10.24.10.20)"]
            ZTNA["ZTNA / IdP Gateway<br/>(10.24.5.10)"]
        end
    end

    subgraph GCP_CLOUD["GCP Research Project (riverbend-research-gcp)"]
        GKE["GKE Cluster<br/><b>gke-research-01</b><br/>(10.30.0.0/16)"]
        GCP_VPN["GCP Cloud VPN / Interconnect<br/>(ASN 65020)"]
        GCP_VPN <--> GKE
    end

    subgraph REMOTE_USERS["Remote Faculty & Staff"]
        CLIENT["Remote User Device<br/>(ZTNA Client / Posture Checked)"]
    end

    %% Physical and Virtual Connections
    DXR <== "10 Gbps Direct Connect Primary" ==> DXGW
    VPNR -. "IPsec VPN Backup over Internet" .-> VGW
    GCP_VPN <== "IPsec VPN Bridge" ==> TGW

    TGW <== "TGW Attachment" ==> VPC_WEB
    TGW <== "TGW Attachment" ==> VPC_APP
    TGW <== "TGW Attachment" ==> VPC_DB
    TGW <== "TGW Attachment" ==> VPC_SHARED

    CLIENT -. "TLS 1.3 ZTNA Tunnel" .-> ALB_WEB
    CLIENT -. "ZTNA Auth / SSO" .-> ZTNA
```

---

## 3. ASCII Fallback Topology Diagram

For environments unable to render Mermaid vector graphics, the following ASCII diagram details the network boundaries, ASN assignments, and VPC CIDRs:

```
===================================================================================================
                                RIVERBEND UNIVERSITY HYBRID NETWORK TOPOLOGY
===================================================================================================

[ ON-PREMISES DATA CENTER ]                                [ GCP RESEARCH PROJECT ]
CIDR: 10.10.0.0/16                                         CIDR: 10.30.0.0/16
+------------------------------------+                     +------------------------------------+
|  Faculty Campus Wi-Fi              |                     |  GKE Cluster: gke-research-01      |
|  (10.10.100.0/22)                  |                     |  Subnet: 10.30.10.0/24             |
|                                    |                     +-----------------+------------------+
|  OpenShift Cluster: ocp-onprem-01  |                                       |
|  (10.10.10.0/23)                   |                                       | HA Cloud VPN
|                                    |                                       | (ASN 65020)
|  On-Prem DX Router (ASN 65010)     |                                       |
+-----------------+------------------+                                       |
                  |                                                          |
                  | 10 Gbps Direct Connect                                   |
                  v                                                          v
+-------------------------------------------------------------------------------------------------+
| AWS HUB ACCOUNT (111111111111) — network-hub                                                    |
| Direct Connect Gateway (ASN 64512) <---> Transit Gateway: tgw-0a1b2c3d4e5f67890 (ASN 64513)    |
| Inspection VPC (10.20.0.0/16) - Firewall / GWLB Traffic Chokepoint                              |
+-------------------------------------------------------------------------------------------------+
          |                                  |                                  |
          | TGW Attachment                   | TGW Attachment                   | TGW Attachment
          v                                  v                                  v
+-----------------------+          +-----------------------+          +-----------------------+
| PROD-WEB VPC          |          | PROD-APP VPC          |          | PROD-DB VPC           |
| Acct: 222222222222    |          | Acct: 333333333333    |          | Acct: 444444444444    |
| CIDR: 10.21.0.0/16    |          | CIDR: 10.22.0.0/16    |          | CIDR: 10.23.0.0/16    |
|                       |          |                       |          |                       |
| Public Ingress ALB    |          | EKS: eks-prod-01      |          | Aurora PostgreSQL     |
| Subnet: 10.21.1.0/24  |          | Subnet: 10.22.10.0/23 |          | Subnet: 10.23.20.0/24 |
+-----------------------+          +-----------------------+          +-----------------------+
                                             |
                                             v TGW Attachment
                                   +-----------------------+
                                   | SHARED-SERVICES VPC   |
                                   | Acct: 555555555555    |
                                   | CIDR: 10.24.0.0/16    |
                                   |                       |
                                   | GitLab (10.24.10.15)  |
                                   | ZTNA Gateway          |
                                   +-----------------------+

[ REMOTE USERS ] ---> TLS 1.3 ZTNA Tunnel ---> Ingress ALB / ZTNA Gateway (prod-web / shared-services)
===================================================================================================
```

---

## 4. End-to-End Request Sequence & Inspection Flow (Mermaid Sequence Diagram)

The following sequence traces a real-world transaction: A faculty member on campus Wi-Fi (`10.10.100.45`) requests student research records through the hybrid teaching app hosted in `eks-prod-01` (`prod-app` VPC), which queries sensitive records in `prod-db-cluster` (`prod-db` VPC). 

Every single security enforcement point (IdP Device Posture Check, WAF, Security Groups, NACLs, TGW Route Isolation, K8s NetworkPolicy, IAM IRSA) is explicitly identified at each step.

```mermaid
sequenceDiagram
    autonumber
    actor Faculty as Faculty Device<br/>(10.10.100.45)
    participant ZTNA as ZTNA / IdP Gateway<br/>(shared-services)
    participant ALB as Ingress ALB<br/>(prod-web 10.21.1.50)
    participant TGW as AWS Transit Gateway<br/>(network-hub)
    participant EKS_ING as EKS Ingress Controller<br/>(eks-prod-01 10.22.10.12)
    participant EKS_POD as Teaching App Pod<br/>(ns: teaching-app)
    participant DB as Aurora Postgres DB<br/>(prod-db 10.23.20.88)

    %% Step 1: Authentication & Posture
    Faculty->>ZTNA: HTTPS Request (mTLS + OAuth2/OIDC Token)
    Note over ZTNA: <b>Control 1: Identity & Posture Check</b><br/>IdP validates Okta SSO + CrowdStrike EDR posture.<br/>Enforces FERPA-compliant MFA policy.
    ZTNA-->>Faculty: Issues Signed Short-Lived JWT Token

    %% Step 2: Access Ingress ALB
    Faculty->>ALB: HTTPS Request (Host: app.riverbend.edu, JWT Header)
    Note over ALB: <b>Control 2: Public NACL & AWS WAF v2</b><br/>• NACL Ingress: Permit TCP 443 from 10.10.100.0/22.<br/>• WAF v2: Inspects SQLi/XSS, enforces rate limiting.<br/>• SG sg-web-alb: Permits TCP 443 from 0.0.0.0/0.

    %% Step 3: ALB to Web Proxy
    ALB->>TGW: Route traffic across TGW to EKS Ingress
    Note over TGW: <b>Control 3: TGW Route Table Isolation</b><br/>• TGW Table: rtb-tgw-web routes 10.22.0.0/16 to VPC-APP attachment.<br/>• Explicitly prevents routing to prod-db (10.23.0.0/16).

    %% Step 4: Web Tier to EKS Node Ingress
    TGW->>EKS_ING: Forward packet to EKS Ingress Node (10.22.10.12:30443)
    Note over EKS_ING: <b>Control 4: App Subnet NACL & SG</b><br/>• NACL in prod-app: Permits ingress TCP 30000-32767 from 10.21.0.0/16.<br/>• SG sg-eks-nodes: Allows TCP 30443 from sg-web-alb ID only.

    %% Step 5: K8s Ingress to App Pod
    EKS_ING->>EKS_POD: Intra-cluster pod proxy (Pod IP: 10.22.11.84:8080)
    Note over EKS_POD: <b>Control 5: K8s NetworkPolicy & PSS</b><br/>• NetworkPolicy: ingress-allow-from-ingress-controller.<br/>• Pod Security Standard: Restricted profile (no root, read-only FS).<br/>• JWT Validation: App microservice validates JWT signature & FERPA claims.

    %% Step 6: App Pod to DB Query
    EKS_POD->>TGW: SQL Query (TCP 5432) to prod-db (10.23.20.88)
    Note over EKS_POD: <b>Control 6: K8s Egress NetworkPolicy & IRSA</b><br/>• K8s NetworkPolicy: egress-allow-to-prod-db-only (blocks all other IPs).<br/>• IAM IRSA: sa-teaching-app assumes role with KMS decrypt permission.

    %% Step 7: TGW to DB Subnet
    TGW->>DB: Forward SQL Query packet to DB Instance (10.23.20.88:5432)
    Note over DB: <b>Control 7: DB Subnet Isolation & SG</b><br/>• TGW Table: rtb-tgw-app routes 10.23.0.0/16 to VPC-DB attachment.<br/>• DB NACL: Ingress allow TCP 5432 ONLY from 10.22.10.0/23.<br/>• SG sg-prod-db: Allows TCP 5432 ONLY from sg-eks-nodes ID.<br/>• Database Level: PostgreSQL TLS + FERPA Row-Level Security (RLS).

    %% Step 8: Database Response
    DB-->>EKS_POD: Encrypted Query Results (TLS 1.3)
    EKS_POD-->>Faculty: JSON Response via ALB Gateway
```

---

## 5. Ingress/Egress Data Path & Boundary Security Walkthrough

To ensure zero-trust separation across Riverbend University's multi-account AWS landing zone, every network boundary enforces distinct, non-redundant controls. 

```
                                      TRAFFIC BOUNDARY MATRIX
┌──────────────────────┐    TGW Route    ┌──────────────────────┐     Subnet NACL    ┌──────────────────────┐
│  prod-web VPC        │───────────────>│  prod-app VPC        │───────────────────>│  prod-db VPC         │
│  (10.21.0.0/16)      │  Isolation      │  (10.22.0.0/16)      │  Stateless Filter  │  (10.23.0.0/16)      │
└──────────────────────┘                 └──────────────────────┘                    └──────────────────────┘
         │                                          │                                           │
         ▼ Stateful SG                              ▼ K8s NetworkPolicy                         ▼ KMS / IAM Policy
┌──────────────────────┐                 ┌──────────────────────┐                    ┌──────────────────────┐
│ Permit TCP 443 Only  │                 │ Default-Deny In/Out  │                    │ KMS Decrypt Scoped   │
└──────────────────────┘                 └──────────────────────┘                    └──────────────────────┘
```

### 5.1 Ingress Path Detail (External / Faculty -> `prod-web` -> `prod-app`)
1. **Perimeter Ingress (`prod-web` Public Subnet):**
   - **AWS WAF v2:** Enforces rate-limiting (max 2,000 requests / 5 min per IP), blocking OWASP Top 10 exploits, SQLi patterns, and geo-blocking non-US access for administrative endpoints.
   - **Public Subnet NACL (`nacl-web-public`):** Ingress rule 100 permits `TCP 443` from `0.0.0.0/0`. Ingress rule 110 permits `TCP 1024-65535` (ephemeral return traffic). All other ingress DENIED.
   - **ALB Security Group (`sg-web-alb`):** Stateful rule allowing `TCP 443` from `0.0.0.0/0` (or restricted campus CIDR `10.10.0.0/16`). Egress allowed only to `sg-web-ec2` on `TCP 8080`.

2. **Web-to-App Boundary (`prod-web` Private Subnet -> TGW -> `prod-app` EKS Nodes):**
   - **TGW Ingress Route Table (`rtb-tgw-web`):**
     - Target `10.22.0.0/16` (`prod-app` VPC) -> Attachment `tgw-attach-prod-app`.
     - Target `10.23.0.0/16` (`prod-db` VPC) -> **NO ROUTE (Blackhole)**. Web tier cannot physically route to the database.
   - **App Subnet NACL (`nacl-app-private`):** Ingress rule 100 permits `TCP 30000-32767` (K8s NodePorts) ONLY from source CIDR `10.21.0.0/16` (`prod-web` VPC). 
   - **EKS Node Security Group (`sg-eks-nodes`):** Stateful rule allowing `TCP 30443` ONLY referenced from source SG `222222222222/sg-web-alb` (cross-account SG reference over TGW/Peering) or CIDR `10.21.10.0/24`.

3. **Kubernetes Cluster Boundary (`eks-prod-01` Namespace Ingress):**
   - **AWS VPC CNI & Calico Engine:** Enforces K8s `NetworkPolicy` objects.
   - **Namespace Policy (`allow-web-ingress`):** Selects pods with label `app=teaching-app` in namespace `teaching-app`. Permits ingress ONLY from namespaces matching label `kubernetes.io/metadata.name: ingress-nginx` on port `8080`. Default ingress deny for all unlabelled pods.

---

### 5.2 Egress & Application-to-Database Path (`prod-app` -> `prod-db` & External Egress)
1. **Application-to-Database Boundary (`prod-app` EKS Pod -> TGW -> `prod-db` Aurora):**
   - **K8s Pod Egress NetworkPolicy (`egress-to-db-only`):** Limits outbound connections from `teaching-app` pods strictly to target IP block `10.23.20.0/24` on port `5432`. All other egress (including internet `0.0.0.0/0`) is explicitly blocked.
   - **TGW App Route Table (`rtb-tgw-app`):**
     - Target `10.23.0.0/16` (`prod-db` VPC) -> Attachment `tgw-attach-prod-db`.
     - Target `0.0.0.0/0` -> Attachment `tgw-attach-inspection-vpc` (All internet-bound traffic forced through central Palo Alto firewalls).
   - **DB Isolated Subnet NACL (`nacl-db-isolated`):**
     - Ingress rule 100: Permit `TCP 5432` ONLY from `10.22.10.0/23` (`prod-app` EKS subnet).
     - Egress rule 100: Permit `TCP 1024-65535` ONLY to `10.22.10.0/23`.
     - Explicit DENY for all cross-VPC communication from `prod-web` (`10.21.0.0/16`) or On-Prem (`10.10.0.0/16`).
   - **Database Security Group (`sg-prod-db`):** Stateful rule permitting `TCP 5432` ingress ONLY from security group `sg-eks-nodes` (`333333333333/sg-eks-nodes`).
   - **AWS IAM & KMS Authorization:** To read encrypted DB storage snapshots or secret credentials stored in Secrets Manager, the application pod uses IRSA (IAM Roles for Service Accounts) bound to `arn:aws:iam::333333333333:role/eks-teaching-app-irsa-role`. The underlying KMS key policy for `kms-prod-db-key` mandates `kms:ViaService: rds.us-east-1.amazonaws.com` AND `aws:SourceVpc: vpc-prod-app`.

2. **Internet Egress Path (Centralized Egress Inspection):**
   - EKS Nodes needing external dependencies (e.g., container images or OS patches) route egress to TGW (`0.0.0.0/0` -> TGW).
   - TGW forwards to `network-hub` Inspection VPC (`10.20.0.0/16`).
   - Traffic traverses Gateway Load Balancer (GWLB) to Palo Alto VM-Series Next-Gen Firewalls.
   - Firewalls perform **SSL/TLS Decryption Inspection**, URL filtering (allowing only approved repos like `quay.io`, `ecr.us-east-1.amazonaws.com`), and SNI inspection before sending out NAT Gateways in `network-hub`.

---

## 6. Failure and Blast Radius Analysis

To validate the defense-in-depth design, two catastrophic security breach scenarios were modeled to trace attacker lateral movement step-by-step and identify which exact control halts the breach.

```
+---------------------------------------------------------------------------------------------------+
|                                  BLAST RADIUS CONTAINMENT SUMMARY                                 |
+---------------------------------------------------------------------------------------------------+
| SCENARIO A: Compromised Pod in eks-prod-01                                                        |
| [ Pod RCE ] ===> (K8s NetworkPolicy Deny)  x====> Cannot Scan Neighbor Pods / Namespaces          |
|             ===> (IMDSv2 + Hop Limit 1)    x====> Cannot Retrieve EC2 IAM Credentials             |
|             ===> (TGW Route Isolation)     x====> Cannot Access prod-web or ocp-onprem-01         |
|             ===> (DB SG sg-prod-db)        x====> Cannot Connect to Database (Non-DB Port/Protocol)|
+---------------------------------------------------------------------------------------------------+
| SCENARIO B: Leaked Developer AWS Access Key (prod-app Account)                                   |
| [ Leaked Key ] ===> (Org SCP Deny Region)   x====> Blocked Outside us-east-1                     |
|                ===> (IAM Boundary Policy)  x====> Blocked From Accessing prod-db or Creating IAM  |
|                ===> (KMS Key Condition)    x====> Blocked From Decrypting DB Backups Outside VPC  |
|                ===> (CloudTrail & GuardDuty)x====> Anomaly Detected -> Automated Credential Revoke |
+---------------------------------------------------------------------------------------------------+
```

---

### Scenario A: Compromised Container Pod in `eks-prod-01` (`prod-app` Account)

#### Threat Vector
An unpatched Remote Code Execution (RCE) vulnerability in a third-party Python library deployed inside the `teaching-app` namespace allows an external attacker to obtain an interactive web shell inside container pod `teaching-app-7f89d-x4z2l` (`10.22.11.84`).

#### Attacker Execution Trace & Defense Containment

```mermaid
flowchart TD
    A[Attacker executes Web Shell in Pod] --> B{Attempt 1: Port Scan Local K8s Cluster}
    B -- Blocked by --> C[Calico NetworkPolicy: default-deny-all-ingress]
    
    A --> D{Attempt 2: Steal Node IAM Credentials via IMDS}
    D -- Blocked by --> E[EC2 IMDSv2 Hop Limit = 1 + K8s NetPol Block 169.254.169.254]
    
    A --> F{Attempt 3: Pivot to On-Prem ocp-onprem-01}
    F -- Blocked by --> G[TGW Route Table rtb-tgw-app: No Route to 10.10.0.0/16]
    
    A --> H{Attempt 4: Direct Attack on PostgreSQL prod-db}
    H -- Blocked by --> I[DB Security Group sg-prod-db: Rejects non-DB traffic & unauthorized SGs]
```

1. **Step 1: Attacker attempts reconnaissance/port scanning against neighboring namespaces (`monitoring`, `kube-system`, `prod-db-web`).**
   - **Movement Outcome:** **HALTED.**
   - **Enforcing Control:** K8s Calico `NetworkPolicy` (`default-deny-all`) isolates namespaces. The pod lacks egress permissions to any cluster IPs outside its immediate Service endpoints. Port scans yield `100% packet loss`.

2. **Step 2: Attacker attempts to query AWS Instance Metadata Service (`http://169.254.169.254/latest/meta-data/`) to steal the worker node's IAM Instance Profile.**
   - **Movement Outcome:** **HALTED.**
   - **Enforcing Control:** 
     1. AWS EKS Launch Template configures `HttpTokens=required` (IMDSv2 mandatory) and `HttpPutResponseHopLimit=1`. Containers in pod networking space cannot reach IMDS over multi-hop veth pairs.
     2. Calico Egress `NetworkPolicy` explicitly blocks IP `169.254.169.254/32`.

3. **Step 3: Attacker attempts lateral pivot to On-Premises Data Center (`10.10.0.0/16`) or `ocp-onprem-01`.**
   - **Movement Outcome:** **HALTED.**
   - **Enforcing Control:** TGW Route Table `rtb-tgw-app` associated with `prod-app` attachment does NOT contain a route to `10.10.0.0/16`. All unmatched traffic defaults to `0.0.0.0/0` -> Inspection VPC, where Palo Alto firewalls drop unauthorized SSH/SMB/RPC attempts from application subnets to on-prem CIDRs.

4. **Step 4: Attacker attempts raw connection to Aurora Database (`10.23.20.88`) on unauthorized ports (e.g. SSH 22, HTTP 8080) or via unauthorized tools.**
   - **Movement Outcome:** **HALTED.**
   - **Enforcing Control:** Security Group `sg-prod-db` in `prod-db` VPC allows ONLY `TCP 5432` from `sg-eks-nodes`. Even on port 5432, PostgreSQL enforces mandatory SSL/TLS and FERPA Row-Level Security (RLS) requiring short-lived IAM DB Authentication tokens.

---

### Scenario B: Leaked Developer AWS Credentials (`prod-app` IAM User / Role)

#### Threat Vector
A software developer accidentally commits AWS IAM Access Keys (`AKIA...`) belonging to the `ProdAppDeveloperRole` into a public GitHub repository. An automated bot harvests the key within seconds and attempts to exfiltrate database backups and take over infrastructure.

#### Attacker Execution Trace & Defense Containment

```mermaid
flowchart TD
    A[Attacker obtains Access Keys for ProdAppDeveloperRole] --> B{Attempt 1: Create Admin IAM User / Modify Roles}
    B -- Blocked by --> C[Developer IAM Permission Boundary: Deny iam:* Modification]
    
    A --> D{Attempt 2: Exfiltrate Aurora DB Snapshots}
    D -- Blocked by --> E[AWS Org SCP: Deny rds:CopyDBSnapshot + KMS Key Condition]
    
    A --> F{Attempt 3: Spin up GPU EC2 Instances for Crypto Mining}
    F -- Blocked by --> G[AWS Org SCP: Allowed Instance Types Constraint + Quota]
    
    A --> H{Attempt 4: Access S3 Buckets in prod-db Account}
    H -- Blocked by --> I[S3 Bucket Policy: Rejects Requests without aws:PrincipalArn matching prod-db]
```

1. **Step 1: Attacker attempts to escalate privileges by creating a new administrator IAM user or attaching `AdministratorAccess` to themselves.**
   - **Movement Outcome:** **HALTED.**
   - **Enforcing Control:** AWS IAM **Permission Boundary** (`policy/developer-permission-boundary`) attached to all developer roles explicitly denies `iam:Create*`, `iam:Attach*`, `iam:Put*`, and `iam:Delete*`. Any API call attempting IAM mutation returns `AccessDenied`.

2. **Step 2: Attacker attempts to read or exfiltrate Aurora DB Snapshots or S3 backups in the `prod-db` account.**
   - **Movement Outcome:** **HALTED.**
   - **Enforcing Control:** 
     1. AWS Organizations **Service Control Policy (SCP)** (`scp-enforce-account-boundaries`) attached to `prod-app` OU prevents cross-account data access unless explicitly authorized by `shared-services`.
     2. KMS Key Policy for `kms-prod-db-key` mandates that decryption calls must originate from `aws:PrincipalAccount: 444444444444` (`prod-db`) or match condition `aws:ViaService: rds.us-east-1.amazonaws.com`.

3. **Step 3: Attacker attempts to deploy large EC2 instances (`g5.4xlarge`) in unused AWS regions (e.g. `eu-central-1`) for cryptomining.**
   - **Movement Outcome:** **HALTED.**
   - **Enforcing Control:** 
     1. AWS Organizations Region Restriction SCP (`scp-deny-non-approved-regions`) denies ALL API requests outside `us-east-1` (with standard exemptions for global services like IAM/CloudFront).
     2. Account-level Service Quotas enforce an EC2 vCPU limit of `0` for unapproved instance families.

4. **Step 4: Automated Detection and Immediate Remediation.**
   - **Detection Control:** AWS GuardDuty detects `Unusual API Execution` from an unrecognised external IP address. AWS Secrets Manager / GitHub Secret Scanning alerts AWS Security Hub within 30 seconds.
   - **Automated Remediation:** EventBridge rule triggers EventBridge Lambda `func-revoke-leaked-key`, which immediately attaches an inline AWS IAM `DenyAll` policy to `ProdAppDeveloperRole` and invalidates all active AWS STS sessions.
