# Day 5 — Technical Implementation Log: Kubernetes Security & NetworkPolicies
**Project:** Riverbend University Hybrid Cloud & Enterprise Network Security  
**Engineer:** Principal Cloud Security & Network Architect  
**Date:** Day 5 Implementation Phase  
**Target Architecture:** EKS Cluster `eks-prod-01` & OpenShift `ocp-onprem-01`  

---

## 1. Daily Overview & Engineering Objectives

Day 5 focused on hardening container workloads across both AWS EKS (`eks-prod-01`) and OpenShift on-premises (`ocp-onprem-01`). Engineering activities included enabling Kubernetes Pod Security Standards (PSS) under the **Restricted** profile at the namespace level, deploying five core `NetworkPolicy` objects (default-deny, ingress allow, egress allow to DB, monitoring, DNS egress), verifying admission webhook enforcement against unsecure container manifests, and configuring Calico CNI policy engines.

---

## 2. Concrete Engineering Tasks Executed

### Task 5.1: Apply Pod Security Standards (Restricted Profile) Labels
Enforced PSS Restricted admission rules on namespaces `teaching-app` and `research-app` across both `eks-prod-01` and `ocp-onprem-01`.

```bash
# Executed against EKS eks-prod-01 & OpenShift ocp-onprem-01
kubectl label namespace teaching-app \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=v1.29 \
  pod-security.kubernetes.io/audit=restricted \
  pod-security.kubernetes.io/warn=restricted \
  --overwrite
```

```text
namespace/teaching-app labeled
```

---

### Task 5.2: Deploy Kubernetes NetworkPolicies (5 Manifests)
Applied the standard `networking.k8s.io/v1` NetworkPolicies specified in Module 3 (Section 3) to enforce default-deny ingress/egress, explicit web-to-app routing, app-to-db egress, Prometheus scraping, and CoreDNS egress.

```bash
# Apply NetworkPolicies in teaching-app namespace
kubectl apply -f default-deny-all.yaml -n teaching-app
kubectl apply -f allow-web-to-app.yaml -n teaching-app
kubectl apply -f allow-app-to-db.yaml -n teaching-app
kubectl apply -f allow-prometheus-monitoring.yaml -n teaching-app
kubectl apply -f allow-dns-egress.yaml -n teaching-app

# List active policies
kubectl get networkpolicies -n teaching-app
```

```text
NAME                           POD-SELECTOR                AGE
allow-app-to-db                app=teaching-app-backend    42s
allow-dns-egress               <none>                      42s
allow-prometheus-monitoring    app=teaching-app-backend    42s
allow-web-to-app               app=teaching-app-backend    42s
default-deny-all               <none>                      42s
```

---

### Task 5.3: Deploy Restricted Profile Workload (`teaching-app-backend`)
Deployed the security-hardened backend application Deployment (`pod-teaching-app-backend.yaml`) complying with Restricted PSS requirements (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`).

```bash
kubectl apply -f pod-teaching-app-backend.yaml -n teaching-app
kubectl get pods -n teaching-app -o wide
```

```text
NAME                                    READY   STATUS    RESTARTS   AGE   IP            NODE
teaching-app-backend-6d8b5c9769-h827x   1/1     Running   0          18s   10.22.11.84   ip-10-22-10-12.ec2.internal
teaching-app-backend-6d8b5c9769-m912k   1/1     Running   0          18s   10.22.11.95   ip-10-22-10-12.ec2.internal
```

---

## 3. Technical Verification & PSS Admission Violation Test

Attempted to deploy an unhardened, privileged test pod (`bad-pod-root.yaml`) requesting `privileged: true` and `hostNetwork: true` into namespace `teaching-app` to verify that the Kubernetes Pod Security Admission Controller rejects the manifest.

```bash
# Attempt to create non-compliant pod
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: privileged-root-pod
  namespace: teaching-app
spec:
  hostNetwork: true
  containers:
  - name: root-shell
    image: alpine:latest
    securityContext:
      privileged: true
EOF
```

```text
Error from server (Forbidden): error when creating "STDIN": pods "privileged-root-pod" is forbidden: 
violates PodSecurity "restricted:v1.29": 
- hostNetwork (hostNetwork=true is forbidden)
- privileged (container "root-shell" must not set securityContext.privileged=true)
- allowPrivilegeEscalation (container "root-shell" must set securityContext.allowPrivilegeEscalation=false)
- runAsNonRoot (container "root-shell" must set securityContext.runAsNonRoot=true)
- seccompProfile (pod or container "root-shell" must set seccompProfile.type to "RuntimeDefault" or "Localhost")
```

---

## 4. Troubleshooting Incident: Cluster-Wide DNS Resolution Outage Post-Policy Apply

### Incident Summary
Immediately after applying `default-deny-all.yaml` in namespace `teaching-app`, backend application pods stopped functioning. Logs showed database lookup failures: `Fatal Error: Could not resolve hostname prod-db-cluster.cluster-ro-444444444444.us-east-1.rds.amazonaws.com: Name or service not known`.

### Root Cause Analysis
Inspecting `default-deny-all.yaml` revealed that setting `policyTypes: ["Ingress", "Egress"]` without an active egress allow rule for CoreDNS blocked outbound UDP/TCP packets on port `53` to the `kube-dns` service (`10.100.0.10` / `kube-system`). Because application microservices rely on DNS hostnames to resolve Aurora database endpoints, all external connections failed.

### Remediation & Fix
Deployed `allow-dns-egress.yaml` to explicitly permit egress traffic on UDP/TCP port `53` to pods matching label `k8s-app: kube-dns` in namespace `kube-system`.

```bash
# Apply DNS Egress Allow Policy
kubectl apply -f allow-dns-egress.yaml -n teaching-app

# Exec into pod to test DNS lookup & connectivity
kubectl exec -it -n teaching-app deployment/teaching-app-backend -- nslookup prod-db-cluster.cluster-ro-444444444444.us-east-1.rds.amazonaws.com
```

```text
Server:         10.100.0.10
Address:        10.100.0.10#53

Name:   prod-db-cluster.cluster-ro-444444444444.us-east-1.rds.amazonaws.com
Address: 10.23.20.88  <-- DNS Resolution Restored!
```

---

## 5. Architectural Decisions & Rationale Tying to Modules 1-3

Today's implementation directly realized **Module 3 (Sections 3 & 4)**. Enforcing the PSS **Restricted** profile guarantees that even if a container suffers a Remote Code Execution (RCE) exploit, the attacker cannot gain host root privileges or mount host filesystems, validating the blast radius containment model in **Module 1 (Scenario A)**. Layering Calico/OVN `NetworkPolicy` objects ensures zero-trust isolation down to individual pod IP addresses.
