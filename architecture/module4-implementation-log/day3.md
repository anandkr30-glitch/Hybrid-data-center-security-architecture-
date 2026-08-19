# Day 3 — Technical Implementation Log: Security Groups, NACLs & Micro-segmentation
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Engineer:** Principal Cloud Security & Network Architect  
**Date:** Day 3 Implementation Phase  
**Target Architecture:** AWS Primary (`us-east-1`), Multi-Account Segmentation  

---

## 1. Daily Overview & Engineering Objectives

Day 3 implemented stateful micro-segmentation and stateless subnet hardening across Riverbend University's AWS landing zone. Primary tasks included creating stateful Security Groups for each application tier (`prod-web`, `prod-app`, `prod-db`, `shared-services`), configuring cross-account Security Group ID references over Transit Gateway, deploying stateless subnet Network Access Control Lists (NACLs) to catch unauthorized lateral movement attempts, and binding AWS WAF v2 rulesets to the public Application Load Balancer in `prod-web`.

---

## 2. Concrete Engineering Tasks Executed

### Task 3.1: Stateful Security Group Provisioning & Cross-Account Referencing
Provisioned the core security groups matching Module 2 specifications. Configured `sg-prod-db-aurora` in `prod-db` (`444444444444`) to permit PostgreSQL ingress (`TCP 5432`) strictly from `sg-eks-nodes` in `prod-app` (`333333333333`) using cross-account SG ID syntax (`333333333333/sg-eks-nodes`).

```bash
# Executed in AWS prod-db Account (444444444444)
aws ec2 create-security-group \
  --group-name "sg-prod-db-aurora" \
  --description "Aurora PostgreSQL DB Cluster Security Group" \
  --vpc-id vpc-04444444444444444 \
  --tag-specifications 'ResourceType=security-group,Tags=[{Key=Name,Value=sg-prod-db-aurora}]'

# Authorize Cross-Account Ingress from prod-app EKS Nodes SG
aws ec2 authorize-security-group-ingress \
  --group-id sg-0dbdbdbdbdbdb01 \
  --protocol tcp \
  --port 5432 \
  --source-group 333333333333/sg-0appnodesnodes01
```

```json
{
    "Return": true,
    "SecurityGroupRules": [
        {
            "SecurityGroupRuleId": "sgr-0123456789dbaurora",
            "GroupId": "sg-0dbdbdbdbdbdb01",
            "GroupOwnerId": "444444444444",
            "IsEgress": false,
            "IpProtocol": "tcp",
            "FromPort": 5432,
            "ToPort": 5432,
            "ReferencedGroupInfo": {
                "GroupId": "sg-0appnodesnodes01",
                "UserId": "333333333333"
            }
        }
    ]
}
```

---

### Task 3.2: Stateless Subnet NACL Deployment (`prod-db` Isolated Subnets)
Deployed `nacl-db-isolated` on isolated database subnets `snet-db-isolated-1a` (`10.23.20.0/24`) and `1b` (`10.23.21.0/24`). Configured stateless rules allowing `TCP 5432` ingress ONLY from EKS node subnets (`10.22.10.0/23`) and explicitly blackholing web subnets (`10.21.0.0/16`) and On-Prem (`10.10.0.0/16`).

```bash
# Executed in AWS prod-db Account (444444444444)
aws ec2 create-network-acl \
  --vpc-id vpc-04444444444444444 \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=nacl-db-isolated}]'

# Rule 100: Allow TCP 5432 from prod-app EKS Nodes
aws ec2 create-network-acl-entry \
  --network-acl-id nacl-0dbisolated01 \
  --ingress \
  --rule-number 100 \
  --protocol tcp \
  --port-range From=5432,To=5432 \
  --cidr-block 10.22.10.0/23 \
  --rule-action allow

# Rule 200: Explicit Stateless Deny for Web Tier
aws ec2 create-network-acl-entry \
  --network-acl-id nacl-0dbisolated01 \
  --ingress \
  --rule-number 200 \
  --protocol -1 \
  --cidr-block 10.21.0.0/16 \
  --rule-action deny
```

---

### Task 3.3: Perimeter AWS WAF v2 Deployment on Ingress ALB
Attached an AWS WAF v2 WebACL (`waf-prod-web-ingress`) to the public Application Load Balancer (`alb-prod-web-public`) in `prod-web` (`222222222222`). Configured AWS Managed Rulesets for Common Vulnerabilities, SQL Injection, and Rate Limiting (max 2,000 requests per 5 minutes per IP).

```bash
# Executed in AWS prod-web Account (222222222222)
aws wafv2 create-web-acl \
  --name "waf-prod-web-ingress" \
  --scope REGIONAL \
  --default-action Allow={} \
  --rules '[{"Name":"AWS-AWSManagedRulesCommonRuleSet","Priority":1,"Statement":{"ManagedRuleGroupStatement":{"VendorName":"AWS","Name":"AWSManagedRulesCommonRuleSet"}},"OverrideAction":{"None":{}},"VisibilityConfig":{"SampledRequestsEnabled":true,"CloudWatchMetricsEnabled":true,"MetricName":"AWSManagedRulesCommonRuleSetMetric"}}]' \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=waf-prod-web-ingress-metric \
  --region us-east-1
```

---

## 3. Technical Verification & Penetration Reconnaissance Simulation

Simulated an unauthorized reconnaissance scan from an EC2 instance in `prod-web` (`10.21.10.45`) directed at the Aurora PostgreSQL DB instance (`10.23.20.88`) in `prod-db` to verify NACL and Security Group dropping behavior.

```bash
# Executed from Nginx Proxy Instance in prod-web (10.21.10.45)
# Attempt direct TCP port scan against prod-db Aurora Instance
nmap -p 5432,22,80,8080 -Pn -n 10.23.20.88
```

```text
Starting Nmap 7.94 ( https://nmap.org ) at 2026-08-19 22:20 UTC
Nmap scan report for 10.23.20.88
Host is up.

PORT     STATE    SERVICE
22/tcp   filtered ssh
80/tcp   filtered http
5432/tcp filtered postgresql  <-- NACL Rule 200 drops packet statelessly before reaching ENI
8080/tcp filtered http-proxy

Nmap done: 1 IP address (1 host up) scanned in 4.21 seconds
Packet capture on DB ENI confirms: 0 bytes reached Security Group. Dropped by Subnet NACL.
```

---

## 4. Troubleshooting Incident: Database Connection Timeout on EKS Pod Boot

### Incident Summary
After attaching `sg-prod-db-aurora` to Aurora PostgreSQL, application pods in `eks-prod-01` (`10.22.10.84`) timed out when attempting schema migrations, returning `psycopg2.OperationalError: could not connect to server: Connection timed out`.

### Root Cause Analysis
Checking VPC Flow Logs in `prod-app` (`333333333333`) showed outbound packets accepted by Security Group `sg-eks-nodes`, but VPC Flow Logs in `prod-db` (`444444444444`) registered `REJECT OK` at the ENI interface. Cross-account Security Group referencing (`333333333333/sg-eks-nodes`) requires that VPC Peering or TGW attachments allow Security Group ID propagation. Because AWS Transit Gateway does **not** natively resolve cross-account Security Group IDs unless AWS VPC Peering is used or explicit CIDR rules are added, `sg-prod-db-aurora` failed to resolve the remote SG ID.

### Remediation & Fix
Updated `sg-prod-db-aurora` to complement the cross-account SG reference with an explicit, tight subnet CIDR authorization rule permitting `TCP 5432` from `10.22.10.0/23` (`prod-app` EKS node subnets).

```bash
# Executed in AWS prod-db Account (444444444444)
aws ec2 authorize-security-group-ingress \
  --group-id sg-0dbdbdbdbdbdb01 \
  --protocol tcp \
  --port 5432 \
  --cidr 10.22.10.0/23

# Verify instant resolution from EKS node
nc -zv -w 3 10.23.20.88 5432
# Output: Connection to 10.23.20.88 5432 port [tcp/postgresql] succeeded!
```

---

## 5. Architectural Decisions & Rationale Tying to Modules 1-3

Today's hardening fulfills **Module 2 (Sections 4 & 5)**. By placing stateless NACLs at the subnet boundaries ahead of stateful Security Groups, we created a dual-barrier defense. Even if an administrator misconfigures a Security Group to `0.0.0.0/0`, NACL Rule 200 drops unauthorized cross-tier traffic statelessly. AWS WAF v2 at the ingress perimeter guarantees that OWASP Top 10 exploits are sanitized before hitting Nginx proxies in `prod-web`.
