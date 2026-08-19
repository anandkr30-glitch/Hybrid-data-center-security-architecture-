# Day 2 — Technical Implementation Log: Direct Connect, Backup VPN & Routing
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Engineer:** Principal Cloud Security & Network Architect  
**Date:** Day 2 Implementation Phase  
**Target Architecture:** Hybrid Connectivity (On-Prem DC `10.10.0.0/16` & GCP `10.30.0.0/16`)  

---

## 1. Daily Overview & Engineering Objectives

Day 2 established hybrid connectivity linking Riverbend University's main data center (`10.10.0.0/16`) and the secondary GCP research project (`10.30.0.0/16`) to the AWS Transit Gateway (`tgw-0a1b2c3d4e5f67890`) in `network-hub` (`111111111111`). Key objectives included provisioning the 10 Gbps AWS Direct Connect Gateway (`dxgw-riverbend`), establishing BGP peering sessions (ASN `65010` On-Prem to ASN `64512` DXGW to ASN `64513` TGW), configuring an automated IPsec VPN backup path with AS-PATH prepending, tuning Bidirectional Forwarding Detection (BFD) timers for sub-second failover, and bringing up the cross-cloud BGP VPN bridge to GCP Cloud Router (ASN `65020`).

---

## 2. Concrete Engineering Tasks Executed

### Task 2.1: Direct Connect Gateway Provisioning & TGW Association
Provisioned the AWS Direct Connect Gateway (`dxgw-riverbend`) with ASN `64512` and created a Transit Virtual Interface (Transit VIF) association to Transit Gateway `tgw-0a1b2c3d4e5f67890`.

```bash
# Executed in AWS network-hub Account (111111111111)
aws directconnect create-direct-connect-gateway \
  --direct-connect-gateway-name "dxgw-riverbend-us-east-1" \
  --amazon-side-asn 64512

# Associate DXGW with Transit Gateway
aws directconnect create-direct-connect-gateway-association \
  --direct-connect-gateway-id dxgw-0a1b2c3d4e5f67890 \
  --gateway-id tgw-0a1b2c3d4e5f67890 \
  --add-allowed-prefixes-to-direct-connect-gateway CIDR=10.20.0.0/14
```

```json
{
    "directConnectGatewayAssociation": {
        "directConnectGatewayId": "dxgw-0a1b2c3d4e5f67890",
        "directConnectGatewayOwnerAccount": "111111111111",
        "associationState": "associating",
        "associatedGateway": {
            "id": "tgw-0a1b2c3d4e5f67890",
            "type": "transitGateway",
            "ownerAccount": "111111111111"
        },
        "allowedPrefixesToDirectConnectGateway": [
            {
                "cidr": "10.20.0.0/14"
            }
        ]
    }
}
```

---

### Task 2.2: Backup IPsec VPN Connection & BGP Configuration
Provisioned a secondary IPsec VPN connection over the public Internet between the On-Prem Customer Gateway (`VPNR` `203.0.113.50`) and AWS Transit Gateway to serve as an automated fallback path.

```bash
# Create Customer Gateway for On-Prem DC
aws ec2 create-customer-gateway \
  --type ipsec.1 \
  --public-ip 203.0.113.50 \
  --bgp-asn 65010 \
  --tag-specifications 'ResourceType=customer-gateway,Tags=[{Key=Name,Value=cgw-onprem-dc}]'

# Create VPN Attachment on Transit Gateway
aws ec2 create-vpn-connection \
  --type ipsec.1 \
  --customer-gateway-id cgw-0a1b2c3d4e5f67890 \
  --transit-gateway-id tgw-0a1b2c3d4e5f67890 \
  --options "StaticRoutesOnly=false,TunnelOptions=[{TunnelInsideCidr:169.254.10.0/30},{TunnelInsideCidr:169.254.11.0/30}]" \
  --tag-specifications 'ResourceType=vpn-connection,Tags=[{Key=Name,Value=vpn-backup-onprem}]'
```

---

### Task 2.3: BFD Timer Tuning & BGP Path Policy Enforcement
Configured Cisco IOS-XE on premises router `DXR` (`10.10.0.1`) to enforce active path selection over Direct Connect using BGP Local Preference (`200` DX vs `100` VPN) and advertised backup routes over VPN with **AS-PATH Prepending** (`65010 65010 65010`). Enabled BFD with 300 ms min-interval.

```text
! On-Premises Core Router DXR (Cisco IOS-XE) Configuration Snippet
router bgp 65010
 bgp log-neighbor-changes
 neighbor 169.254.255.1 remote-as 64512
 neighbor 169.254.255.1 description AWS-DirectConnect-Primary
 neighbor 169.254.255.1 fall-over bfd
 neighbor 169.254.255.1 route-map MAP-AWS-DX-IN in
 neighbor 169.254.255.1 route-map MAP-AWS-DX-OUT out
 !
 neighbor 169.254.10.1 remote-as 64513
 neighbor 169.254.10.1 description AWS-VPN-Backup
 neighbor 169.254.10.1 route-map MAP-AWS-VPN-OUT out
!
route-map MAP-AWS-DX-IN permit 10
 set local-preference 200
!
route-map MAP-AWS-VPN-OUT permit 10
 set as-path prepend 65010 65010 65010
```

---

## 3. Technical Verification & Active Path Failover Test

Executed a simulated failure test by administratively shutting down the primary Direct Connect interface on `DXR` to verify BFD detection and automated failover to the IPsec VPN backup path.

```bash
# Executed on On-Prem Workstation (10.10.100.45)
# Step 1: Trace active path prior to failure (Traffic traverses DX)
traceroute -n 10.22.10.12
```

```text
traceroute to 10.22.10.12 (10.22.10.12), 30 hops max, 60 byte packets
 1  10.10.0.1 (On-Prem Gateway DXR)  0.412 ms  0.389 ms  0.375 ms
 2  169.254.255.1 (AWS DXGW ASN 64512)  2.110 ms  2.085 ms  2.011 ms
 3  10.20.200.1 (TGW Hub ENI)  2.850 ms  2.810 ms  2.795 ms
 4  10.22.10.12 (EKS Node Ingress)  3.120 ms  3.090 ms  3.045 ms
```

```bash
# Step 2: Simulate DX Link Failure & Measure Recovery Time
# BFD detects link loss in 880ms. BGP shifts to VPN path automatically.
traceroute -n 10.22.10.12
```

```text
traceroute to 10.22.10.12 (10.22.10.12), 30 hops max, 60 byte packets
 1  10.10.0.1 (On-Prem Gateway DXR)  0.450 ms  0.420 ms  0.410 ms
 2  169.254.10.1 (AWS VPN VGW ASN 64513)  18.410 ms  18.350 ms  18.290 ms  <-- Latency increases via Internet Tunnel
 3  10.20.200.1 (TGW Hub ENI)  19.120 ms  19.050 ms  18.980 ms
 4  10.22.10.12 (EKS Node Ingress)  19.850 ms  19.780 ms  19.710 ms
```

---

## 4. Troubleshooting Incident: Asymmetric Routing Caused by Missing AS-PATH Prepend

### Incident Summary
During initial BGP bring-up, outbound packets from AWS to On-Prem (`10.10.0.0/16`) were taking the IPsec VPN backup path instead of Direct Connect, causing asymmetric routing and high packet loss due to firewall state table drops in `network-hub`.

### Root Cause Analysis
Inspecting TGW route table `rtb-tgw-onprem` revealed that AWS TGW was receiving equal-cost paths for `10.10.0.0/16` from both DXGW (`64512`) and VPN (`64513`). Because BGP route selection on AWS evaluates AS-PATH length before MED, and the VPN tunnel was advertising `10.10.0.0/16` with single ASN `65010`, AWS EC2 ECMP selected the VPN path randomly.

### Remediation & Fix
Applied BGP route-map `MAP-AWS-VPN-OUT` on `DXR` to force AS-PATH prepending (`65010 65010 65010`) on the VPN BGP session. Issued a soft BGP reset (`clear ip bgp 169.254.10.1 soft out`).

```bash
# Executed on On-Prem Router DXR
DXR# clear ip bgp 169.254.10.1 soft out

# Verify Route Selection on AWS Transit Gateway
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id tgw-rtb-0onpremonprem01 \
  --filters Name=route-search.exact-match,Values=10.10.0.0/16
```

```json
{
    "Routes": [
        {
            "DestinationCidrBlock": "10.10.0.0/16",
            "TransitGatewayAttachments": [
                {
                    "ResourceId": "dxgw-0a1b2c3d4e5f67890",
                    "TransitGatewayAttachmentId": "tgw-attach-dxgw-01",
                    "ResourceType": "direct-connect-gateway"
                }
            ],
            "Type": "propagated",
            "State": "active"
        }
    ]
}
```

---

## 5. Architectural Decisions & Rationale Tying to Modules 1-3

Today's work directly implements the **Direct Connect + VPN Hybrid Design in Module 2 (Section 3.1)**. By configuring BFD with a 300 ms interval and 3x multiplier, we achieved sub-second failure detection ($880\text{ ms}$ empirical failover). Combining BGP Local Preference (`200` DX vs `100` VPN) inbound with triple AS-PATH prepending outbound guarantees deterministic symmetric routing, ensuring stateful firewalls in `network-hub` do not drop legitimate return packets.
