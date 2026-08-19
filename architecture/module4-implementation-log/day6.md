# Day 6 — Technical Implementation Log: ZTNA & Faculty Access Rollout
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Engineer:** Principal Cloud Security & Network Architect  
**Date:** Day 6 Implementation Phase  
**Target Architecture:** Zero Trust Network Access (ZTNA) / Identity-Aware Proxy  

---

## 1. Daily Overview & Engineering Objectives

Day 6 focused on deploying the Zero Trust Network Access (ZTNA) / Identity-Aware Proxy (IAP) architecture for ~2,500 Riverbend University faculty and staff members. Core tasks included initializing the ZTNA Gateway connectors in `shared-services` (`10.24.5.0/24`), integrating Okta SSO/MFA authentication flows with FERPA risk policies, configuring CrowdStrike Falcon EDR posture checks, and establishing differential access policies for on-campus (`10.10.100.0/22`) versus remote home users.

---

## 2. Concrete Engineering Tasks Executed

### Task 6.1: Deploy ZTNA Connector Cluster in `shared-services` VPC
Provisioned a redundant pair of ZTNA App Connectors in `shared-services` VPC (`10.24.5.10` and `10.24.5.11`) to terminate outbound-only mTLS control connections to the ZTNA cloud controller.

```bash
# Executed on ZTNA Appliance Connector 01 (10.24.5.10)
sudo ztna-connector-cli register \
  --tenant "riverbend-edu.ztna.cloud" \
  --connector-group "cg-shared-services-us-east-1" \
  --api-key-file /etc/ztna/tokens/connector-reg.key \
  --enable-posture-eval

sudo ztna-connector-cli status
```

```text
ZTNA Connector Status: ACTIVE & HEALTHY
Tenant: riverbend-edu.ztna.cloud
Connector ID: ztna-conn-0a1b2c3d4e5f
Control Plane Tunnel: ESTABLISHED (TLS 1.3, AES-256-GCM)
App Reachability Test (10.22.10.12:30443): SUCCESS (2.1ms)
CrowdStrike EDR API Bridge: CONNECTED
```

---

### Task 6.2: Configure Okta IdP & FERPA Step-Up MFA Policy
Configured OAuth2/OIDC integration between the ZTNA proxy engine and Okta. Enforced FERPA step-up MFA (FIDO2 / WebAuthn hardware keys) whenever a user requests access to student database resources.

```bash
# Verify OIDC Identity Endpoint Exchange
curl -i -X POST https://riverbend.okta.com/oauth2/v1/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials&scope=ferpa:read&client_id=0oa1b2c3d4e5f&client_secret=..."
```

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store

{
    "access_token": "eyJhbGciOiJSUzI1NiIs...",
    "token_type": "Bearer",
    "expires_in": 3600,
    "scope": "ferpa:read",
    "id_token": "eyJhbGciOiJSUzI1NiIs..."
}
```

---

### Task 6.3: Configure CrowdStrike EDR Posture Check Policies
Configured the ZTNA policy engine to evaluate device posture before granting session tokens:
- **On-Campus (`10.10.100.0/22`):** Requires CrowdStrike Zero Trust Assessment (ZTA) score $\ge 70$.
- **Remote / WFH:** Requires CrowdStrike ZTA score $\ge 85$, active BitLocker/FileVault encryption, and OS patch age $< 14$ days.

---

## 3. Technical Verification & Non-Compliant Device Rejection Test

Simulated an access attempt to `app.riverbend.edu` from a non-compliant remote laptop (`198.51.100.22`) with an outdated CrowdStrike EDR agent (ZTA score = 45).

```bash
# Executed on Remote Test Device (198.51.100.22)
curl -v -k https://app.riverbend.edu/api/v1/student-records \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1..."
```

```http
> GET /api/v1/student-records HTTP/1.1
> Host: app.riverbend.edu
> User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
> Authorization: Bearer eyJhbGciOiJSUzI1...
> 
< HTTP/1.1 403 Forbidden
< Content-Type: application/json
< X-ZTNA-Policy-Reason: Device-Posture-Failed
< 
{
    "error": "access_denied",
    "error_description": "Device posture check failed. CrowdStrike ZTA score (45) below required threshold (85) for remote access.",
    "remediation_url": "https://helpdesk.riverbend.edu/device-compliance"
}
```

---

## 4. Troubleshooting Incident: Redirect Loop on OAuth Identity Callback

### Incident Summary
During initial staging tests, faculty members attempting to log into Canvas LMS (`10.24.10.20`) via ZTNA were caught in an infinite HTTP 302 redirect loop between `app.riverbend.edu` and `riverbend.okta.com`.

### Root Cause Analysis
Inspecting HTTP headers via `curl -Iv` revealed that the Nginx reverse proxies in `prod-web` (`10.21.10.0/24`) stripped the original `Host` and `X-Forwarded-Proto` headers when forwarding requests across TGW to `shared-services`. Okta evaluated the callback URI as `http://10.24.5.10` (internal IP) rather than `https://app.riverbend.edu` (public TLS endpoint), triggering a validation failure and endless re-authentication requests.

### Remediation & Fix
Updated Nginx configuration in `prod-web` proxies to preserve host headers and enforce TLS scheme forwarding.

```text
# Nginx Configuration Fix (/etc/nginx/conf.d/ztna-proxy.conf)
location /oauth2/callback {
    proxy_pass http://10.24.5.10:8443;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;  # Fix: Force HTTPS scheme propagation
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
# Verification: SSO Callback succeeds instantly with 200 OK.
```

---

## 5. Architectural Decisions & Rationale Tying to Modules 1-3

Today's deployment implemented the **ZTNA Architecture in Module 3 (Section 5)**. By placing ZTNA App Connectors inside `shared-services` (`10.24.5.0/24`) and establishing outbound-only control connections, we eliminated the need to open inbound firewall ports on campus or in AWS. Context-aware posture checks ensure that unpatched devices cannot access FERPA-protected student records regardless of user credentials.
