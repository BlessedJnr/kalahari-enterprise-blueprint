# kalahari-enterprise-blueprint

**Enterprise On-Premises AI Appliance Network Integration Blueprint (*Kalahari Compute*)**

A vendor-neutral network, identity, and security integration blueprint showing corporate, banking, and government IT teams how to deploy an on-premises sovereign AI appliance cleanly inside a segmented enterprise network—with **zero uncontrolled outbound data egress**.

---

## Target Enclave Architecture

```mermaid
flowchart LR
  Users["Corporate Users (VLAN 10)"] --> FW["Internal / Edge Firewall (Zero-Trust Rules)"]
  FW --> Proxy["HAProxy / Nginx L7 Gateway (Internal CA TLS + mTLS)"]
  Proxy --> Enclave["VLAN 20: AI Appliance Enclave (10.10.20.0/24 - Default-Deny Egress)"]
  Enclave --> PKI["Internal CA (step-ca) & AD / OIDC SSO"]
  Enclave --> SOC["Enterprise SOC (Syslog / SNMPv3 / NetFlow)"]
```

---

## Security & Integration Guarantees

- **Strict Network Segmentation:** Dedicated server enclave (`VLAN 20`, `10.10.20.0/24`) isolated from Guest Wi-Fi (`VLAN 30`) and Staff endpoints (`VLAN 10`).
- **Default-Deny Outbound Egress:** Appliance cannot initiate arbitrary internet connections; only explicit, audited allow-list rules (internal NTP, DNS, syslog, or approved local registries) are permitted.
- **Zero Self-Signed Warnings (Internal PKI):** Integrates with the customer's Enterprise Root/Intermediate CA and enforces **mutual TLS (mTLS)** on administrative APIs.
- **Enterprise Identity Ready:** Hooks into existing Active Directory / FreeIPA / OIDC identity providers for centralized authentication and auditability.
- **SOC Visibility Out of the Box:** Streams SNMPv3 metrics, Syslog audit events, and NetFlow telemetry directly into Prometheus/Grafana or the organization's SIEM.

---

## Repository Structure

```text
kalahari-enterprise-blueprint/
├── architecture/   # Enclave topology diagrams & trust-boundary specifications
├── configs/        # Sanitized OPNsense firewall matrices, HAProxy mTLS & syslog configs
└── docs/           # Customer IT handover guide & pre-deployment port checklist
```

---

## Planned Deliverables (Week 4 Capstone)

- [ ] Customer-ready firewall port & egress allow-list matrix
- [ ] HAProxy / Nginx L7 reverse proxy config with internal CA TLS + mTLS
- [ ] Active Directory / OIDC & Internal CA certificate trust onboarding guide
- [ ] SNMPv3 + Syslog + NetFlow SOC telemetry integration template
