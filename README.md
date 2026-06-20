# SIEM Detection Lab

A hands-on Splunk detection-engineering lab built to mirror real SOC workflows:
phishing investigation, VPN authentication anomaly detection, Data Loss Prevention
(DLP) triage, and malware containment. Every detection ships with sample data, an
SPL search, a matching [Sigma](https://github.com/SigmaHQ/sigma) rule, and an
incident-response playbook.

The goal of this lab is to demonstrate the full detection lifecycle the way it
happens on a real security team: **log source → detection logic → alert → triage
→ response**.

---

## Why this exists

Most "SIEM tutorials" stop at running one search. In a real SOC, a detection is
only useful if an analyst can act on it. So each detection in this repo answers
four questions:

1. **What threat does this catch?** (the behavior, mapped to MITRE ATT&CK)
2. **How do we detect it?** (SPL + a portable Sigma rule)
3. **How do we know it's real?** (triage steps, what to check, false-positive notes)
4. **What do we do about it?** (an incident-response playbook)

---

## Repository structure

```
siem-detection-lab/
├── detections/
│   ├── phishing/        # Malicious email IOCs, attachment + link analysis
│   ├── vpn-auth/        # Impossible travel, brute force, off-hours auth
│   ├── dlp/             # Data exfiltration and policy-violation alerts
│   └── malware/         # Suspicious process + persistence behavior
├── data/
│   └── sample-logs/     # Synthetic logs you can ingest into Splunk to test
├── playbooks/           # Step-by-step IR runbooks (phishing, malware, DLP)
├── dashboards/          # Splunk dashboard (Simple XML) for SOC monitoring
├── scripts/             # Helper scripts (log generator, IOC enrichment)
└── setup/               # How to stand up Splunk free + ingest the data
```

## MITRE ATT&CK coverage

| Detection | Technique | ID |
|-----------|-----------|----|
| Phishing link/attachment | Phishing | T1566 |
| VPN brute force | Brute Force | T1110 |
| Impossible travel | Valid Accounts | T1078 |
| DLP large outbound transfer | Exfiltration Over C2/Web | T1041 / T1567 |
| Suspicious process spawn | Command and Scripting Interpreter | T1059 |
| Registry run-key persistence | Boot or Logon Autostart Execution | T1547.001 |

---

## Quick start

1. Install Splunk Free (see [`setup/README.md`](setup/README.md)).
2. Generate or load sample data: `python scripts/generate_sample_logs.py`.
3. Ingest the logs from `data/sample-logs/` into a `lab` index.
4. Open any detection folder and run the SPL against the index.
5. Walk the matching playbook to see how an analyst would respond.

---

## Skills demonstrated

- Detection engineering in Splunk (SPL) and Sigma
- Phishing analysis: header, attachment, and URL triage
- Authentication anomaly detection (brute force, impossible travel)
- DLP alert triage and data-exfiltration detection
- Incident-response runbook design
- MITRE ATT&CK mapping
- Light security automation in Python

---

## Disclaimer

All logs in this repo are **synthetic**. No real user data, hostnames, or IP
addresses are included. This lab is for learning and demonstration only.
# siem-detection-lab
