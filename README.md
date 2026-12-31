<div align="center">

# Zagham Arshad

### Junior SOC Analyst · Splunk (SPL) · Microsoft Sentinel (KQL) · Sigma · Python

Detection engineering and security operations, backed by a software engineering and mobile security background.

Oshawa, Ontario, Canada

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zaghamarshad)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:zaghamarshad@gmail.com)

</div>

---

## About

I am a software engineer moving into security operations. I spent years building iOS apps, then worked as a Mobile Security Engineer securing production apps, and now I build detection content and SOC investigations in public so employers can see the work, not just the claims.

My current focus is detection engineering: writing and validating Sigma rules, Splunk SPL searches, and Sentinel KQL queries, plus Python automation for IOC triage and agentic SOC/SOAR workflows. The SOAR work is home-lab simulation and playbook design, labelled as such, with human approval gates before any containment action. I state the limits of lab work plainly in every write-up.

## Featured work

| Project | What it shows |
|---|---|
| [soc-labs](https://github.com/zaghamarshad/soc-labs) | SOC investigations and detection labs: Splunk SPL, Sigma rules, agentic SOC/SOAR simulation with approval gates and audit logging, 20/20 tests |
| [ioc-enrichment](https://github.com/zaghamarshad/ioc-enrichment) | Python IOC enrichment pipeline: VirusTotal and AbuseIPDB lookups, risk scoring, structured triage reports |
| [masvs-checklist](https://github.com/zaghamarshad/masvs-checklist) | Practical OWASP MASVS v2 checklist for iOS apps, 56 checks across all 7 categories |
| [ios-keychain-done-right](https://github.com/zaghamarshad/ios-keychain-done-right) | Keychain storage patterns: the mistakes seen in real apps, and the fixes |
| [ios-cert-pinning-demo](https://github.com/zaghamarshad/ios-cert-pinning-demo) | Certificate pinning done right, with the vulnerable version alongside |

## Open-source contributions

Detection-content contribution in progress: an Elastic rule split for Entra ID MFA events (issue #7411, awaiting maintainer confirmation). Merged external contributions will be listed here as they land.

## What I work on

- Detection rules in Sigma, Splunk SPL, and Microsoft Sentinel KQL, mapped to MITRE ATT&CK
- SOC investigation write-ups with exact queries, log sources, and time ranges so results can be rerun and checked
- Python automation for IOC enrichment and analyst triage
- Agentic SOC and SOAR playbook design in a home lab, with approve/deny gates and hash-chained audit logs
- Mobile application security: OWASP MASVS, secure storage, certificate pinning, secure authentication
- Checking the account behind a detection hit, so a service account on its usual host is not read the same as one on a workstation it never touches
- Checking the destination behind a network hit, so traffic to a service the host uses every day is not read the same as traffic to a host it has never talked to
- Checking the file behind a hit, so the path, hash, signer, and writing process are recorded and the same file can be matched on another host
- Checking the command line behind a hit, so a familiar program name with unusual arguments is not read the same as that program doing its usual job
- Checking the logon session behind a hit, so events from one logon are read as one chain and separate logons by the same account are not mixed together

## Certifications

| When | Certification |
|---|---|
| Sep 2026 | Microsoft SC-200, Security Operations Analyst |
| Jan 2026 | BTL1, Blue Team Level 1 |
| Nov 2025 | Splunk Core Certified Power User |
| Mar 2025 | CompTIA Network+ |
| Nov 2024 | CompTIA Security+ |
| Oct 2024 | Postgraduate Certificate in Cybersecurity, Durham College |
| Jan 2023 | Google IT Support Certificate |

## Background

| Years | Chapter |
|---|---|
| 2023 to 2025 | Application Security Consultant, freelance. Centred on a stock portfolio app serving 3,000+ customers |
| 2020 to 2022 | Mobile Security Engineer, Xero Technology. Secure authentication, encryption, and secure API communication on production iOS apps |
| 2017 to 2020 | iOS Engineer. Native iOS development in Objective-C, App Store releases and production support |

56 completed Upwork jobs with a 5.0 client rating, mostly for US clients.

## Tech

![Splunk](https://img.shields.io/badge/Splunk-65A637?style=flat&logo=splunk&logoColor=white)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=flat&logo=microsoft&logoColor=white)
![Sigma](https://img.shields.io/badge/Sigma-2E9EFF?style=flat)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat&logo=windows&logoColor=white)
![Objective-C](https://img.shields.io/badge/Objective--C-438EFF?style=flat&logo=apple&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

*Commercial app source stays private. The repos above show how I think about security.*
