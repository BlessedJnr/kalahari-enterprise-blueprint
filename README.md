# kalahari-enterprise-blueprint

Reference network integration blueprint for deploying **Kalahari Compute** (an on-premises sovereign AI appliance) into security-conscious corporate, banking, or government IT environments.

## Planned Deliverables (Week 4 Capstone)
- **Segmented Enclave Design (`architecture/`):** Dedicated server VLAN (`10.10.20.0/24`) with default-deny outbound internet egress and explicit allow-listing.
- **Identity, TLS & Reverse Proxy (`configs/`):** Internal Corporate CA certificate trust, HAProxy/Nginx L7 mTLS gateway, and Active Directory / OIDC integration hooks.
- **SOC & IT Handover Docs (`docs/`):** Syslog, SNMPv3, and NetFlow telemetry integration guide plus pre-deployment IT firewall port matrix.
