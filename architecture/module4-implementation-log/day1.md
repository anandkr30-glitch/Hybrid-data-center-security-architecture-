# Day 1 — Technical Implementation Log: TGW & VPC Foundation
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Engineer:** Principal Cloud Security & Network Architect  
**Date:** Day 1 Implementation Phase  
**Target Architecture:** AWS Primary (`us-east-1`), Multi-Account Landing Zone  

---

## 1. Daily Overview & Engineering Objectives

Day 1 focused on building the network foundation across Riverbend University's AWS Organizations account structure. The objective was to provision the core Transit Gateway (`tgw-0a1b2c3d4e5f67890`) in the `network-hub` account (`111111111111`), deploy the multi-tier VPCs across four spoke accounts (`prod-web`, `prod-app`, `prod-db`, `shared-services`), create dedicated `/28` Transit Gateway attachment subnets in each Availability Zone (`us-east-1a`, `us-east-1b`), and establish strict routing isolation by disabling automatic TGW route propagation.

---

## 2. Concrete Engineering Tasks Executed

### Task 1.1: AWS Transit Gateway Provisioning in `network-hub`
Provisioned the central AWS Transit Gateway with BGP Autonomous System Number (ASN) `64513`. Enforced strict security posture by disabling `DefaultRouteTableAssociation` and `DefaultRouteTablePropagation` during initialization to prevent default, uninspected spoke-to-spoke connectivity.

```bash
# Executed in AWS network-hub Account (111111111111)
aws ec2 create-transit-gateway \
  --description "Riverbend-University-Central-TGW" \
  --options "AmazonSideAsn=64513,AutoAcceptSharedAttachments=enable,DefaultRouteTableAssociation=disable,DefaultRouteTablePropagation=disable,DnsSupport=enable,VpnEcmpSupport=enable" \
  --tag-specifications 'ResourceType=transit-gateway,Tags=[{Key=Name,Value=tgw-riverbend-us-east-1},{Key=Environment,Value=Production}]' \
  --region us-east-1
```

```json
{
    "TransitGateway": {
        "TransitGatewayId": "tgw-0a1b2c3d4e5f67890",
        "TransitGatewayArn": "arn:aws:ec2:us-east-1:111111111111:transit-gateway/tgw-0a1b2c3d4e5f67890",
        "State": "pending",
        "OwnerId": "111111111111",
        "Description": "Riverbend-University-Central-TGW",
        "Options": {
            "AmazonSideAsn": 64513,
            "AutoAcceptSharedAttachments": "enable",
            "DefaultRouteTableAssociation": "disable",
            "DefaultRouteTablePropagation": "disable",
            "DnsSupport": "enable",
            "VpnEcmpSupport": "enable"
        }
    }
}
```

---

### Task 1.2: Spoke VPC Provisioning & Subnet Allocation
Provisioned the primary spoke VPCs across target accounts according to the Module 2 CIDR schema:
- `prod-web` (`222222222222`): VPC CIDR `10.21.0.0/16`
- `prod-app` (`333333333333`): VPC CIDR `10.22.0.0/16`
- `prod-db` (`444444444444`): VPC CIDR `10.23.0.0/16`
- `shared-services` (`555555555555`): VPC CIDR `10.24.0.0/16`

Below is the CLI provisioning log for `prod-app` VPC (`10.22.0.0/16`):

```bash
# Executed in AWS prod-app Account (333333333333)
aws ec2 create-vpc \
  --cidr-block 10.22.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=vpc-prod-app-us-east-1}]' \
  --region us-east-1

# Create Dedicated TGW Attachment Subnets (/28 per AZ)
aws ec2 create-subnet \
  --vpc-id vpc-02222222222222222 \
  --cidr-block 10.22.200.0/28 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=snet-app-tgw-1a}]'

aws ec2 create-subnet \
  --vpc-id vpc-02222222222222222 \
  --cidr-block 10.22.200.16/28 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=snet-app-tgw-1b}]'
```

---

### Task 1.3: Transit Gateway Attachment & Explicit Route Table Creation
Created cross-account Resource Access Manager (RAM) shares for `tgw-0a1b2c3d4e5f67890` from `network-hub` to `prod-app` and attached `vpc-prod-app` using the dedicated TGW subnets. Then, initialized dedicated TGW route tables (`rtb-tgw-web`, `rtb-tgw-app`, `rtb-tgw-db`).

```bash
# Executed in network-hub Account (111111111111)
# Create Isolated TGW Route Tables
aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id tgw-0a1b2c3d4e5f67890 \
  --tag-specifications 'ResourceType=transit-gateway-route-table,Tags=[{Key=Name,Value=rtb-tgw-web}]'

aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id tgw-0a1b2c3d4e5f67890 \
  --tag-specifications 'ResourceType=transit-gateway-route-table,Tags=[{Key=Name,Value=rtb-tgw-app}]'

aws ec2 create-transit-gateway-route-table \
  --transit-gateway-id tgw-0a1b2c3d4e5f67890 \
  --tag-specifications 'ResourceType=transit-gateway-route-table,Tags=[{Key=Name,Value=rtb-tgw-db}]'

# Associate prod-app Attachment to rtb-tgw-app
aws ec2 associate-transit-gateway-route-table \
  --transit-gateway-route-table-id tgw-rtb-0appappappapp01 \
  --transit-gateway-attachment-id tgw-attach-prod-app-01
```

---

## 3. Technical Verification & Testing Step

Conducted verification to validate that `prod-web` (`10.21.0.0/16`) can route to `prod-app` (`10.22.0.0/16`), but has an explicit **BLACKHOLE** route for `prod-db` (`10.23.0.0/16`) in `rtb-tgw-web`.

```bash
# Executed in network-hub Account (111111111111)
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-0webwebwebweb01 \
  --filters Name=state,Values=active,blackhole
```

```json
{
    "Routes": [
        {
            "DestinationCidrBlock": "10.22.0.0/16",
            "TransitGatewayAttachments": [
                {
                    "ResourceId": "vpc-02222222222222222",
                    "TransitGatewayAttachmentId": "tgw-attach-prod-app-01",
                    "ResourceType": "vpc"
                }
            ],
            "Type": "static",
            "State": "active"
        },
        {
            "DestinationCidrBlock": "10.23.0.0/16",
            "TransitGatewayAttachments": [],
            "Type": "static",
            "State": "blackhole"
        }
    ]
}
```

---

## 4. Troubleshooting Incident: Unmapped Subnet Association Failure

### Incident Summary
During step 1.3, attaching `prod-app` to `tgw-0a1b2c3d4e5f67890` resulted in state `failed` with error message `IncorrectState: Subnet snet-app-eks-nodes-1a is not in an authorized Availability Zone for TGW attachment`.

### Root Cause Analysis
The TGW attachment command was executed passing the main worker node subnets (`/23`) instead of the dedicated `/28` TGW attachment subnets. Because `snet-app-eks-nodes-1a` lacked appropriate local route table bindings to the TGW ENIs, AWS EC2 API rejected the attachment.

### Remediation & Fix
Deleted the failed attachment and re-created the attachment specifying strictly the dedicated `/28` TGW subnets (`snet-app-tgw-1a` `10.22.200.0/28` and `snet-app-tgw-1b` `10.22.200.16/28`).

```bash
# Cleanup broken attachment
aws ec2 delete-transit-gateway-vpc-attachment \
  --transit-gateway-attachment-id tgw-attach-failed-01

# Re-create with correct dedicated /28 TGW subnets
aws ec2 create-transit-gateway-vpc-attachment \
  --transit-gateway-id tgw-0a1b2c3d4e5f67890 \
  --vpc-id vpc-02222222222222222 \
  --subnet-ids subnet-0tgw1a11111111 subnet-0tgw1b22222222 \
  --tag-specifications 'ResourceType=transit-gateway-vpc-attachment,Tags=[{Key=Name,Value=tgw-attach-prod-app}]'
```

---

## 5. Architectural Decisions & Rationale Tying to Modules 1-3

Today's execution realized the core principles defined in **Module 1 (Section 1.1)** and **Module 2 (Section 2.1)**. By creating dedicated `/28` subnets for TGW attachments in each AZ, we decoupled application workload routing from TGW ENI cross-AZ interfaces, preventing asymmetric routing. Disabling default route propagation on `tgw-0a1b2c3d4e5f67890` guarantees that spoke VPCs remain completely isolated until explicit, audited routes are added to dedicated route tables (`rtb-tgw-web`, `rtb-tgw-app`, `rtb-tgw-db`).
