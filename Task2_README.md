# Phishing Email Detection & Awareness Report

**Future Interns — Cyber Security Task 2 (2026)**
**Author:** Maxwel

## Overview

This project analyzes four realistic phishing email samples — each representing a distinct attack category seen in real corporate environments — and produces a professional awareness report suitable for employee training or a security audit deliverable.

## Analysis Approach

Each email was assessed manually using the following methodology:
1. Inspect sender domain for spoofing or typosquatting
2. Analyze subject line for urgency, fear, or authority manipulation
3. Review email body for red flags (generic greeting, threats, suspicious links)
4. Identify phishing indicators and map to known attack patterns
5. Classify risk: **Phishing / Suspicious / Safe**
6. Document how the attack works in plain language
7. Provide clear prevention steps for non-technical staff

## Tools Used

- [Google Messageheader](https://toolbox.googleapps.com/apps/messageheader/) — email header analysis
- [MXToolbox Email Header Analyzer](https://mxtoolbox.com/EmailHeaders.aspx) — header inspection
- Manual domain & URL review (browser-based, no exploitation)
- Microsoft Word / PDF for report production

## Emails Analyzed

| ID | Attack Category | Risk |
|----|----------------|------|
| E-01 | Credential Harvesting | Phishing |
| E-02 | Business Email Compromise / Malware Delivery | Phishing |
| E-03 | Invoice Fraud / Financial Social Engineering | Phishing |
| E-04 | Internal IT Impersonation / Credential Theft | Phishing |

## Report Contents

The full report includes:
- Executive summary with findings overview
- What is phishing? (plain-language explainer)
- Common phishing indicator reference table
- Full analysis of all 4 email samples (headers, body, indicators, how the attack works, prevention)
- Email risk classification framework (Safe / Suspicious / Phishing)
- Employee Do's and Don'ts
- Incident response steps (what to do if you already clicked)

## Repository Contents

```
/report
  Phishing_Detection_Awareness_Report.pdf   — full report
README.md
```

## Disclaimer

All phishing email samples in this report are reconstructed from common, publicly documented attack patterns for educational purposes only. No real individuals, organizations, or live accounts were targeted. This report is for security awareness and training.
