# 🚨 Incident Response Tabletop Simulation Lab

### CloudSync Solutions — Interactive IR Plan & 3 Tabletop Scenarios

<p align="center">
  <img src="https://img.shields.io/badge/NIST_CSF-2.0-003087?style=for-the-badge&logo=nist&logoColor=white" />
  <img src="https://img.shields.io/badge/ISO-27035-0078D4?style=for-the-badge&logo=iso&logoColor=white" />
  <img src="https://img.shields.io/badge/MITRE_ATT&CK-v14-FF6B6B?style=for-the-badge&logo=mitre&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Live-00b894?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://ldenis001.github.io/incident-response-lab/ir-simulation.html">
    <img src="https://img.shields.io/badge/🚀_LAUNCH_LIVE_SIMULATION-00b4d8?style=for-the-badge" />
  </a>
</p>

---

## 📋 Overview

This project is a **fully interactive incident response simulation** built for CloudSync Solutions — the same fictional SaaS HR vendor evaluated in my [Third-Party Vendor Risk Assessment Lab](https://github.com/ldenis001/third-party-vendor-risk-assessment-lab). This time, the perspective flips: instead of assessing CloudSync as a vendor, **you're on their IR team responding to live incidents.**

The simulation includes a complete **IR Plan**, three **tabletop exercise scenarios** with step-by-step walkthroughs, **decision points** with best-practice feedback, **realistic log evidence**, **communication templates**, and full **NIST CSF 2.0 / ISO 27035 / MITRE ATT&CK** mapping.

### Company Profile

| Detail | Value |
|--------|-------|
| **Company** | CloudSync Solutions |
| **Product** | SaaS HR Platform (multi-tenant) |
| **Infrastructure** | AWS (us-east-1, us-west-2) |
| **Data Handled** | Employee PII, payroll, HR records |
| **Clients** | 500+ organizations |
| **Compliance** | SOC 2 Type II, ISO 27001, HIPAA (BAA) |

---

## 🎯 What You'll Learn

This lab teaches the **complete IR lifecycle** through hands-on simulation:

- **IR Plan Development** — Purpose, scope, team roles, severity classification, escalation matrix, communication protocols
- **Detection & Analysis** — Reading SIEM alerts, correlating IOCs, determining incident scope and severity
- **Containment Strategies** — Making real-time decisions: isolate vs. monitor, offline vs. degrade, legal engagement
- **Eradication & Recovery** — Removing threat persistence, restoring from backups, staged reconnection
- **Post-Incident Review** — Lessons learned, control improvements, risk register updates, metrics (MTTD, MTTR)
- **Regulatory Compliance** — GDPR 72-hour notification, state breach notification, HIPAA reporting, client communication
- **MITRE ATT&CK Mapping** — Every technique identified and mapped to the ATT&CK framework

---

## 🛡️ Three Tabletop Scenarios

### Scenario A: Ransomware Attack (BlackCat/ALPHV)

| Element | Detail |
|---------|--------|
| **Trigger** | Friday 2:47 AM — SOC alert from Microsoft Sentinel |
| **Impact** | 3 file servers encrypted, ransom note demanding $2.5M BTC |
| **Initial Vector** | Compromised VPN credentials (no MFA) |
| **Data at Risk** | 500+ client HR databases, payroll records |
| **ATT&CK Techniques** | T1566, T1078, T1486, T1070 |
| **Key Decision** | Do you pay the ransom? (Interactive decision with best-practice analysis) |

### Scenario B: Phishing → Credential Theft → Data Breach

| Element | Detail |
|---------|--------|
| **Trigger** | Tuesday 9:15 AM — Impossible travel alert on finance employee |
| **Impact** | 12,847 employee records exfiltrated to external cloud storage |
| **Initial Vector** | Spearphishing email with fake DocuSign portal |
| **Data at Risk** | SSNs, salary data, banking info, benefits enrollment |
| **ATT&CK Techniques** | T1566.001, T1114, T1567 |
| **Key Decision** | How do you scope the breach? When do you notify? |

### Scenario C: Insider Threat — Departing Employee Data Theft

| Element | Detail |
|---------|--------|
| **Trigger** | Thursday 4:30 PM — DLP alert on bulk download + USB write |
| **Impact** | Full customer database + contract terms exfiltrated |
| **Actor** | Departing IT Manager with elevated privileges |
| **Data at Risk** | Client list, contract values, proprietary algorithms |
| **ATT&CK Techniques** | T1074, T1052, T1567 |
| **Key Decision** | Legal hold vs. immediate termination? Law enforcement referral? |

---

## 🗺️ Framework Mapping

### NIST CSF 2.0

| Function | Categories Covered |
|----------|--------------------|
| **Detect (DE)** | DE.AE — Adverse Event Analysis, DE.CM — Continuous Monitoring |
| **Respond (RS)** | RS.MA — Incident Management, RS.AN — Incident Analysis, RS.CO — Incident Response Reporting & Communication, RS.MI — Incident Mitigation |
| **Recover (RC)** | RC.RP — Recovery Plan Execution, RC.CO — Recovery Communication |
| **Govern (GV)** | GV.RM — Risk Management Strategy |

### ISO 27035 (Incident Management)

All five phases covered: Plan & Prepare → Detect & Report → Assess & Decide → Respond → Lessons Learned

### MITRE ATT&CK

12+ techniques mapped across all three scenarios with Tactic, Technique ID, and descriptions.

---

## 📁 Repository Structure

```
incident-response-lab/
├── ir-simulation.html          # Interactive simulation dashboard (deploy via GitHub Pages)
├── README.md                   # This file
├── docs/
│   ├── IR-Plan.md              # Standalone IR Plan document
│   ├── communication-templates/
│   │   ├── executive-briefing.md
│   │   ├── client-notification.md
│   │   └── regulatory-filing.md
│   └── post-incident/
│       ├── lessons-learned.md
│       └── control-improvements.md
└── evidence/
    └── artifacts-log.md        # Chain of custody and evidence tracking
```

---

## 🚀 Getting Started

### View the Live Simulation

👉 [**Launch IR Simulation**](https://ldenis001.github.io/incident-response-lab/ir-simulation.html)

### Run Locally

```bash
git clone https://github.com/ldenis001/incident-response-lab.git
cd incident-response-lab
open ir-simulation.html
```

No dependencies. No backend. Single HTML file — works offline.

---

## 🔗 Connected Portfolio Projects

This lab is part of a connected GRC portfolio. CloudSync Solutions appears across multiple projects:

| Project | Role | Link |
|---------|------|------|
| **Third-Party Vendor Risk Assessment Lab** | Assessed CloudSync as a vendor | [Repo](https://github.com/ldenis001/third-party-vendor-risk-assessment-lab) |
| **Incident Response Simulation** (this project) | Respond to incidents AT CloudSync | You're here |
| **GRC Vendor Risk Dashboard** | Interactive risk scoring tool | [Live](https://ldenis001.github.io/third-party-vendor-risk-assessment-lab/dashboard/grc-dashboard.html) |
| **TPRM Automation Toolkit** | Python scripts for TPRM lifecycle | [Repo](https://github.com/ldenis001/tprm-automation-toolkit) |

---

## ✍️ Author

**Lazaro Denis** — GRC Analyst | Cybersecurity Professional

- 🌐 [Portfolio](https://ldenis001.github.io/LazCyber/portfolio.html)
- 💼 [LinkedIn](https://www.linkedin.com/in/lazaro-denis-cybersecurity/)
- 🐙 [GitHub](https://github.com/ldenis001)
- 📧 ldenis001@gmail.com

---

## 📜 License

This project is open source and available for educational purposes. Built as a GRC portfolio project to demonstrate incident response planning and tabletop exercise facilitation.
