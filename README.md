# CartPulse Systems — Cybersecurity GRC Risk Register & Security Baseline

An End-to-End Cybersecurity Risk Assessment, Evidence-Gated Scoring, and Risk Treatment Portfolio Project

---

## 1. Project Overview
This project demonstrates the practical application of Governance, Risk, and Compliance (GRC) principles through the development of a structured cybersecurity risk register, baseline security verification, and remediation roadmap for a fictional cloud-first e-commerce organisation, **CartPulse Systems**.

The assessment follows an end-to-end risk management lifecycle—starting with business context and infrastructure boundaries, evaluating sanitized technical baseline evidence (`ss -tulnp` sockets and VPC firewall rules), enforcing evidence-gated residual risk scoring, and delivering a consolidated executive Word report aligned with **NIST Cybersecurity Framework (CSF) 2.0**.

---

## 2. Business Scenario
**CartPulse Systems** is a fictional 85-person cloud-first e-commerce organisation operating online retail checkout, authentication, and analytics services.

Its core technology environment includes:
* Cloud-hosted production and development servers (`prod-api-01`, `prod-auth-01`, `dev-metrics-01`).
* Public-facing checkout API and TLS/HSTS transport layer.
* Corporate SSO, email, and cloud IAM role infrastructure.
* Order database backups and recovery workflows.
* External payment gateway webhook integrations.
* Third-party logistics and marketing service providers.
* Corporate endpoints (laptops) and incident response procedures.

Given its reliance on cloud infrastructure, internet-facing APIs, and external vendors, CartPulse faces cybersecurity risks involving exposed management ports (`0.0.0.0/0` SSH), weak authentication coverage, missing centralized SIEM alerting, unverified backups, and third-party supply-chain exposure.

---

## 3. Project Objectives
* Document the organisation's business context, technology stack, and assessment boundaries in a clear narrative brief.
* Validate technical baseline controls using read-only, sanitized configuration and socket snapshots.
* Establish a consistent 5×5 qualitative risk scoring methodology with strict **evidence gates**.
* Build a consolidated 12-risk register mapped to **NIST CSF 2.0** outcomes with plain-English business impact statements.
* Track initial vs. residual score changes with documented rationale in a formal change log.
* Deliver a sequenced 30-60-90 day Plan of Action & Milestones (POA&M) and management sign-off block inside a single master Word deliverable.

---

## 4. Assessment Methodology & Evidence Gates
The project uses a qualitative **5 × 5 risk assessment matrix** (`Risk Score = Likelihood × Impact`):

| Risk Score | Risk Level | Action Priority |
| :---: | :--- | :--- |
| **1–4** | Low | Routine monitoring and periodic checks |
| **5–9** | Medium | Planned hardening within 30–60 days |
| **10–16** | High | Prioritized remediation within 14–45 days |
| **17–25** | Critical | Immediate containment and executive visibility |

* **Inherent Risk:** Risk exposure before considering existing security controls.
* **Residual Risk:** Risk remaining *only* after considering controls backed by verified evidence.
* **Evidence-Gate Rule:** Only controls marked **`Verified`** justify full residual risk reductions; **`Partial`**, **`Unverified`**, or **`Missing`** items remain capped or flagged as pending proof.

---

## 5. Repository Structure

```text
cartpulse-csf2-risk-baseline/
├── README.md                                  # Project overview, methodology, and file index
├── docs/
│   ├── 01-CartPulse-Scenario-Brief.md         # 1–2 page prose narrative (company, stack, boundaries)
│   └── Risk-Heatmap-Summary.png               # 5×5 risk matrix visual embedded in the Word deliverable
├── deliverables/
│   └── CartPulse-CSF2-Risk-Register.docx      # Master Word deliverable (register, change log, POA&M, sign-off)
└── evidence/
    ├── gcp-fw-rules-sample.txt                # Sanitized VPC firewall rule snapshot (R-01 / R-02)
    └── ss-tulnp-prod-auth-01.txt              # Sanitized Linux socket output (R-01)


---

**Project:** NovaCart Retail Ltd. – Cybersecurity GRC Risk Register  
**Focus:** Cybersecurity Risk Assessment and Risk Treatment  
```
---

## 6. Framework & References
NIST Cybersecurity Framework (CSF) 2.0
NIST SP 800-30 – Guide for Conducting Risk Assessments
NIST SP 800-37 – Risk Management Framework for Information Systems and Organizations
ISO/IEC 27001 – Information Security Management Systems
CIS Critical Security Controls

Note: This project uses these frameworks as supporting guidance and does not claim formal compliance or certification.

---

## 7. Skills Demonstrated
Governance, Risk, and Compliance (GRC) documentation
Technical-to-GRC translation (firewall rules & sockets → business risk)
Risk register development & evidence-gated scoring
Inherent vs. residual risk analysis & change-log traceability
30-60-90 day POA&M and remediation ownership tracking
NIST CSF 2.0 mapping & executive reporting

---

## 8. Disclaimer

CartPulse Systems is a fictional organisation created solely for educational and professional portfolio purposes. All hostnames, firewall exports, socket outputs, and scenario details are simulated and sanitized. This repository does not represent an actual client engagement, live audit, penetration test, or formal compliance certification.
