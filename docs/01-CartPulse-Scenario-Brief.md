# CartPulse Systems - Business Context & Security Scenario Brief

**Document Reference:** CP-SCEN-2026-001  
**Organisation:** CartPulse Systems *(Fictional Portfolio Entity)*  
**Assessment Framework:** NIST Cybersecurity Framework (CSF) 2.0  
**Date:** December 26, 2026  

---

## Organisational Profile & Business Operations

CartPulse Systems is a fictional, cloud-first e-commerce company employing approximately 85 personnel across engineering, product, operations, customer support, finance, and vendor management. The organisation operates an online retail storefront and checkout platform serving individual consumers, relying on continuous service availability, fast checkout flows, and uninterrupted authentication to sustain daily revenue. Because CartPulse does not operate traditional on-premises data centres, its entire operational footprint resides inside cloud infrastructure integrated with external software-as-a-service platforms and specialised third-party service providers.

Over the past eighteen months, CartPulse expanded its engineering team and deployment cadence to support higher seasonal order volumes. While this growth accelerated feature delivery, formal security governance and infrastructure hardening did not scale at the same pace. Leadership subsequently commissioned an internal, baseline Governance, Risk, and Compliance (GRC) assessment to document the company's current security posture, translate technical infrastructure observations into plain-English business risk, and establish an evidence-based remediation roadmap prior to pursuing larger commercial partnerships.

## Technology Environment & Critical Dependencies

CartPulse's production and internal operations centre on a compact set of interconnected cloud systems and corporate platforms. Customer-facing checkout traffic terminates at the public-facing API server (`prod-api-01`), which communicates with an authentication backend (`prod-auth-01`) responsible for session handling and administrative access paths. Internal observability and service telemetry are collected on a development metrics node (`dev-metrics-01`), while transactional state is preserved through scheduled order database backups. Beyond these core compute assets, employees rely on corporate single sign-on (SSO), business email, cloud Identity and Access Management (IAM) roles, and company-issued laptops to manage deployments and support customers.

The business is equally dependent on external partners outside its direct infrastructure control. Checkout completion depends on webhook callbacks and API reliability from an external payment service provider, while order fulfilment and customer outreach rely on third-party logistics and marketing vendors that process customer contact details and transaction references. Consequently, the confidentiality, integrity, and availability of CartPulse's platform are shaped as much by identity governance, logging visibility, and vendor contractual controls as by server-level firewall configurations.

## Emerging Security Concerns & Baseline Observations

Initial read-only baseline checks and stakeholder interviews revealed several areas where informal practices have created measurable exposure. Most urgently, a simulated cloud firewall snapshot and socket inspection on `prod-auth-01` indicate that port `22/tcp` (SSH) is listening across all interfaces (`0.0.0.0:22`) with an ingress rule permitting public traffic (`0.0.0.0/0`), exposing an administrative entry point directly to the internet. In parallel, internal telemetry on `dev-metrics-01` requires verification to confirm that its exporter remains restricted strictly to private VPC ranges rather than leaking operational metadata externally.

Beyond network exposure, governance evidence across identity, monitoring, and resilience remains incomplete. Phishing-resistant multi-factor authentication across corporate SSO and email is only partially evidenced, standing cloud administrator roles lack a documented quarterly access review, and centralised authentication and firewall log forwarding into a SIEM with automated brute-force alerting is currently absent. Similarly, database backup restoration has not yet been validated through a timed recovery drill measuring actual recovery time and recovery point objectives (RTO/RPO), and vendor compliance documentation—such as current SOC 2 or ISO reports and data processing agreements with explicit breach-notification timelines—remains uncollected across key logistics and marketing partners. Corporate endpoints and the incident response playbook also exhibit partial or missing operational proof.

## Assessment Scope, Objectives & Guardrails

This assessment covers CartPulse Systems core cloud servers (`prod-api-01`, `prod-auth-01`, `dev-metrics-01`), transport-layer security (`TLS 1.2+` and HSTS headers), corporate SSO and IAM governance, centralised logging, database backup resilience, payment gateway webhook integration, Tier-1 logistics and marketing vendors, corporate laptops, and incident response readiness. The primary objective is to compile a defensible 12-risk register aligned with **NIST CSF 2.0**, supported by a strict **evidence-gate policy**: controls backed by verified artifacts may justify residual risk reductions, whereas partial, unverified, or missing controls remain capped and tracked until documented proof is supplied.

Active penetration testing, destructive vulnerability exploitation, full source-code security audits, physical office inspections, and formal third-party compliance certifications are explicitly excluded from this engagement. All hostnames, firewall exports, socket outputs, and organisational metrics referenced in this brief and its accompanying Word risk register (`deliverables/CartPulse-CSF2-Risk-Register.docx`) are fictional and sanitised for portfolio demonstration purposes only.
