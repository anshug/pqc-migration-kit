# PQC Migration Kit

Open source templates to plan and run a post-quantum cryptography (PQC) migration: find your cryptography, question your vendors, and manage the work against published deadlines.

Created by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/) as a work under Project S of [Tejas Cyber Network](https://www.tejascybernetwork.com).

## What is in the kit

| # | Template | What it is for |
|---|---|---|
| 1 | [**CBOM Template**](https://docs.google.com/spreadsheets/d/1y0B9ClYfhq7ALEBd5fzmswFMKlLftFkrGDI02R6cYvM/edit?usp=sharing) | A living Cryptographic Bill of Materials: 50 fields per cryptographic instance, mapped to CycloneDX, with automatic quantum-vulnerability flags, priority scoring and a dashboard |
| 2 | [**Cryptographic Discovery Coverage Checklist**](https://docs.google.com/spreadsheets/d/1ESxyt2Jn3lFH1rYsElbfUX2jtSVkhpLmkwuK4xyQFdU/edit?usp=sharing) | Where cryptography hides, the technique that finds it, and what each technique misses |
| 3 | [**PQC Vendor Briefing Checklist**](https://docs.google.com/spreadsheets/d/10HA7hMGSsgoiO1u4rVzyV5PklgTV-RvEtH-NP1PNsXQ/edit?usp=sharing) | 88 questions to send vendors across 18 domains, with what a good answer looks like and a scorecard |
| 4 | [**PQC Migration Project Plan**](https://docs.google.com/spreadsheets/d/12_3s7Z9zfOL2aFQpY9FWd2_yYYJY7vUAfCfqmaSGC0c/edit?usp=sharing) | 78 tasks in nine phases with timeline, phase gates, RACI, risk register, KPIs, communications plan and budget |

The templates are live Google Sheets, so each link always opens the current version.

## Suggested order

1. **Project plan**: set the start date, name a sponsor and a migration lead, and confirm which deadlines apply to you.
2. **Discovery checklist**: decide which discovery techniques you will run and who owns each.
3. **CBOM template**: record what discovery finds, one row per algorithm, key, certificate or protocol.
4. **Vendor checklist**: send the questions to your critical vendors and score the answers.

The project plan links to the other three at the tasks where each one is used.

## How to use the templates

1. Open a template from the table above.
2. Choose **File > Make a copy** to save your own editable copy to Google Drive.
3. To work in Excel instead, choose **File > Download > Microsoft Excel (.xlsx)**.

Each workbook opens on a Read me tab that explains its tabs, which cells to fill in, and its sources.

## Guidance the kit draws on

Each workbook lists its own sources. The main ones are:

- NIST FIPS 203, 204 and 205, and NIST IR 8547 (transition timeline)
- NSA CNSA 2.0, and the NSA advisory *Immediate Actions to Push Toward Post-Quantum* (December 2026)
- US Executive Order 14412 and OMB M-26-15
- The Post-Quantum Cryptography Coalition (PQCC) *PQC Migration Roadmap*
- NIST NCCoE *Migration to Post-Quantum Cryptography* project
- ASD's ACSC, CISA and NSA, *Post-quantum questions to ask your vendors*
- OWASP CycloneDX CBOM

## Things to know

- These are planning aids, not legal or compliance advice. Check dates and requirements against the primary documents before relying on them.
- Standards and deadlines in this area change. The workbooks reflect research done in November and December 2026.
- Never store key material, passwords or secrets in the workbooks. Record identifiers and locations only.
- Task durations, scoring weights and risk scores are starting assumptions. Adjust them to your organization.

## License

All templates are licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to use, share and adapt them, including commercially, as long as you give attribution.

How to attribute, for example: "CBOM Template by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/), licensed under CC BY 4.0", with a link to the license and a note if you changed it.

Copyright 2026 [Anshu Gupta](https://www.linkedin.com/in/fromanshu/). Provided as is, without warranty of any kind.

## Feedback

Found a gap or an error? Open an issue, or reach out on [LinkedIn](https://www.linkedin.com/in/fromanshu/).
