![PQC Migration Kit: free templates to plan and run your post-quantum cryptography migration, including test and validation, and the 15 March 2027 certificate deadline. By Anshu Gupta, with the Tejas, G-CISO and Fixin Security logos.](assets/banner.jpg)

# PQC Migration Kit: Post-Quantum Cryptography Migration Templates

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-blue)](LICENSE) [![GitHub stars](https://img.shields.io/github/stars/anshug/pqc-migration-kit)](https://github.com/anshug/pqc-migration-kit/stargazers)

**Free, open source templates for CISOs, security architects, PKI and GRC teams who have to move an organization to post-quantum cryptography (PQC).** They open in Google Workspace and download to Excel, Word or PowerPoint.

**Start with what you need:**
[CBOM template](#what-is-in-the-kit) | [Project plan](#suggested-order) | [15 March 2027 certificate deadline](#how-to-use-the-certificate-readiness-checklist) | [Contract clauses](#how-to-use-the-contract-clause-library) | [Test and validation plan](#how-to-use-the-test-and-validation-plan) | [Tabletop exercise](#how-to-run-the-tabletop-exercise) | [Board deck](#how-to-use-the-briefing-deck) | [FAQ](#faq)

If the kit saves you time, please star the repo. It helps other security teams find it.

Use the kit to plan and run a PQC migration: find your cryptography, rank the risk, question your vendors, put the commitments in the contract, set the rules, manage the work against published deadlines, track the exceptions, prove each system is ready before go-live, rehearse an emergency with a tabletop exercise, brief executives and the board, and get public certificates ready for the 15 March 2027 browser cutoff.

Created by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/) as a work under [Project S (Skills)](https://docs.google.com/presentation/d/1LvQ-neAuVhU2dEkUm3f8KwKn3T94VR9SngJ53Xx52NI/edit?usp=sharing) of [Tejas Cyber Network](https://www.tejascybernetwork.com). [Join Tejas](https://www.tejascybernetwork.com)

## Guide and video

- **Full guide to the kit:** [anshugupta.com/pqc-migration-kit](https://www.anshugupta.com/pqc-migration-kit) and [fixinsecurity.com/pqc-migration-kit.html](https://www.fixinsecurity.com/pqc-migration-kit.html)
- **Video:** [NSA's Post-Quantum Emergency: What You Need to Know and What to Do About It](https://youtu.be/mMdg-4-VuRc)

## What is in the kit

| # | Template | What it is for |
|---|---|---|
| 1 | [**CBOM Template**](https://docs.google.com/spreadsheets/d/1cJLGOviS_Umj7KW12YEyTShMKskcFxrz3gZ7atClBpA/edit?usp=sharing) (v1.2) | A living Cryptographic Bill of Materials (CBOM), also called a cryptographic inventory: 53 fields per cryptographic instance, mapped to CycloneDX, with automatic quantum-vulnerability flags, a CNSA 1.0 interim hardening check, priority scoring and a dashboard |
| 2 | [**Cryptographic Discovery Coverage Checklist**](https://docs.google.com/spreadsheets/d/1ESxyt2Jn3lFH1rYsElbfUX2jtSVkhpLmkwuK4xyQFdU/edit?usp=sharing) | Where cryptography hides, the technique that finds it, and what each technique misses |
| 3 | [**PQC Vendor Briefing Checklist**](https://docs.google.com/spreadsheets/d/10HA7hMGSsgoiO1u4rVzyV5PklgTV-RvEtH-NP1PNsXQ/edit?usp=sharing) | 88 questions to send vendors across 18 domains, with what a good answer looks like and a scorecard |
| 4 | [**PQC Migration Project Plan**](https://docs.google.com/spreadsheets/d/1C3Ys-iwjaK5-frDZRVtuLOOnARuoxzzuR9OiHffQiH8/edit?usp=sharing) (v1.1) | 79 tasks in nine phases with timeline, phase gates, RACI, risk register, KPIs, communications plan and budget |
| 5 | [**Quantum Risk Assessment and Prioritization Worksheet**](https://docs.google.com/spreadsheets/d/1ZIA_Oqjjnj7EeZgiykSwAgr8PdBZtMD6q7vNPxYHLlA/edit?usp=sharing) (v1.1) | Scores each system with Mosca's test and a likelihood and impact matrix, checks it against the 2030 and 2031 deadlines, flags interim hardening, and sorts systems into migration waves |
| 6 | [**PQC Exception and Risk Acceptance Register**](https://docs.google.com/spreadsheets/d/15mjbA3EnWhOXEqX47Q4G6VKw1uPEKktbfCGbaQhGsTA/edit?usp=sharing) | A register for systems that cannot migrate in time: the reason, the compensating controls, who accepted the risk, the expiry date and the exit plan, with a one-page record for sign-off |
| 7 | [**PQC Cryptographic Policy and Standard**](https://docs.google.com/document/d/1qmPkdXkvkt6xs7opSAIBIyZUYFgMsTUCz5Rz6yqrYp8/edit?usp=sharing) (v1.2) | A ready-to-adopt policy and technical standard: approved algorithms and parameter sets, legacy and banned lists, hybrid rules, key and certificate lifetimes, migration dates and the exception process |
| 8 | **Quantum-Break Tabletop Exercise: Operation Shattered Curve** (v1.1): [Facilitator edition](https://docs.google.com/document/d/1yqye8j_4KwfH7IldZyt1BtjPofqAHcOTjIfoRuZI49s/edit?usp=sharing) and [Player edition](https://docs.google.com/document/d/14S559OFnI1ILXCEo410KdhJBN7UbSKkxBgarisChugg/edit?usp=sharing) | A discussion-based exercise that tests how you would respond if 256-bit elliptic curves were broken overnight: 4 modules, 19 injects, 18 decisions, facilitator notes, a scoring rubric and a 90-day roadmap |
| 9 | [**PQC Executive and Board Briefing Deck**](https://docs.google.com/presentation/d/1CwCwYYo86llK-Bxcxwfbql6NmOQeDs06fCIGYfkT_Wo/edit?usp=sharing) (v1.2) | A 16-slide deck to win funding and report status: the decisions needed, where you are exposed, the dates, three options, a 90-day plan, six oversight measures and the motion, with speaker notes and sources |
| 10 | [**15 March 2027 Certificate Readiness Checklist**](https://docs.google.com/spreadsheets/d/14R1FJQcljE8gql45ox5mG1w9uxpgVQCIeDi3LcJKLZc/edit?usp=sharing) (v1.2) | Finds every public certificate path that depends on a P-256 certificate authority before Windows (23 February 2027) and Chrome, Edge, Firefox and Apple (15 March 2027) stop trusting it: key dates, scope rules, a CA and provider guide, check commands, an inventory that works out what is affected, 21 cases a website scan misses, 23 readiness steps and a dashboard |
| 11 | [**PQC Contract Clause Library**](https://docs.google.com/document/d/13RZXKjLbQkEN0Ks3-elbatPaDIAPqGdbNHA5tAovguU/edit?usp=sharing) (v1.4) | Procurement wording to adapt with counsel: 23 clauses on PQC support, updatable roots of trust, dated commitments and exit rights, each with a fallback position and a negotiator's note, plus a selector by contract type, a short form for low-risk purchases, three schedules and replies to common supplier objections |
| 12 | [**PQC Test and Validation Plan**](https://docs.google.com/spreadsheets/d/1SMhSZ_sTr9wYfHkW-hE2FefegpenSa9BLxsfGSLOHJY/edit?usp=sharing) (v1.4) | Proves that a system still works, still performs and can be rolled back before its PQC goes live: 60 interoperability and security tests and 20 performance measures for TLS, SSH, IPsec, PKI, signing and HSM or KMS, 12 rollback triggers, a rehearsed rollback plan, sign-off per system, a six-stage rollout log, test commands and a dashboard |

The templates are live Google Sheets. The policy, the tabletop exercise and the contract clause library are live Google Docs, and the briefing deck is a live Google Slides file. The links above always point to the latest version of each one.

## Suggested order

1. **Project plan**: set the start date, name a sponsor and a migration lead, and confirm which deadlines apply to you.
2. **Cryptographic policy and standard**: adopt the rules early, so every later step has something to measure against.
3. **Discovery checklist**: decide which discovery techniques you will run and who owns each.
4. **CBOM template**: record what discovery finds, one row per algorithm, key, certificate or protocol.
5. **Risk assessment worksheet**: score each system, decide what moves first, and set the migration waves.
6. **Vendor checklist**: send the questions to your critical vendors and score the answers.
7. **Exception register**: record every system that cannot migrate in time, with an approver, an expiry date and an exit plan.
8. **Tabletop exercise**: run it once the inventory and policy exist, to find out whether the plan holds up when the timeline shrinks from years to days. Repeat it every 12 months.
9. **Executive and board briefing deck**: use it first to win funding, filling it with what you know so far, then again each quarter to report progress from the other templates.
10. **15 March 2027 certificate readiness checklist**: start this one now, alongside the plan. It has fixed dates in January, February and March 2027 and does not wait for the rest of the kit.
11. **Contract clause library**: use it with the vendor checklist, at every new purchase and renewal, to turn a vendor's answers into dated commitments. Start with devices that cannot be updated after purchase.
12. **Test and validation plan**: set it up as each migration wave starts. Test every system, rehearse its rollback and collect the approvals before go-live, then log each rollout stage.

The project plan links to the CBOM, discovery checklist, vendor checklist and risk worksheet at the tasks where each one is used. The exception register supports phase 8 of the plan, and the policy sets the algorithms, dates and exception rules the others rely on. The tabletop exercise points back to each template at the module where it closes a gap. The contract clause library takes its default algorithms from the policy and sets most supplier dates about six months ahead of the policy's targets. The test and validation plan checks systems against the policy's approved algorithms, and points to the exception register when a failure has to be accepted for a limited time.

## How to use the templates

1. Open a template from the table above.
2. Choose **File > Make a copy** to save your own editable copy to Google Drive.
3. To work in Excel instead, choose **File > Download > Microsoft Excel (.xlsx)**. For the policy or the clause library, choose **File > Download > Microsoft Word (.docx)**.

Each workbook has a Read me tab, at or near the front, that explains its tabs, which cells to fill in, and its sources. The policy opens with an About section: replace the items in [square brackets] and have legal and compliance review it before you adopt it.

## How to use the briefing deck

The deck is a template for an internal audience. It holds no real company data.

1. Open the deck from the table above and make your own copy (**File > Make a copy**). To work in PowerPoint, choose **File > Download > Microsoft PowerPoint (.pptx)**.
2. Replace every item in [square brackets]. The numbers come from the other templates: exposure and risk tiers from the risk worksheet, inventory coverage from the CBOM, vendor readiness from the vendor checklist, open exceptions from the exception register, and cost from the project plan.
3. Read the speaker notes. They hold the detail, the wording for the motion and the sources.
4. Slides 1 to 11 are the live presentation, and slides 12 to 15 are appendix and pre-read. Delete slide 16 (About this template) before you present, and keep the attribution line.
5. If you only have five minutes, present slides 2, 4, 8 and 11.

External facts in the deck were checked on 6 December 2026. Re-check them before each meeting.

## How to use the certificate readiness checklist

From 15 March 2027, Chrome, Edge, Firefox and Apple platforms plan to stop trusting public TLS certificates whose path contains a CA key on ECDSA P-256. Windows plans to remove trust in P-256 root certificates on 23 February 2027, and some CAs and providers have earlier dates. A certificate can stop working before it expires.

1. Open the checklist from the table above and make your own copy (**File > Make a copy**).
2. On the **Inventory** tab, clear the yellow cells in the three EXAMPLE rows. Clear the contents only, so the formulas stay.
3. Set your internal completion date on **Key Dates**. Read **Scope Rules** and the **CA Guide** to see what is affected and what your CA has announced.
4. Use the commands on **How to Check** to read the key type of every CA certificate on each path, including the root.
5. Add one row per public hostname, port and path to the **Inventory**. It works out whether a P-256 CA is on the path, the earliest date that applies and what to do.
6. Work through **Beyond Websites** and **Readiness Steps**, and report from the **Dashboard**.

Deal with the earliest dates first. AWS Certificate Manager's ACME endpoint rejects P-256 requests from 6 January 2027.

Facts in the checklist were checked on 20 December 2026. Browser and CA plans are changing week by week, so open the links on its Sources tab before you act.

## How to use the contract clause library

The clauses are a starting point written from the customer's side. They are not legal advice. Have qualified counsel review any clause before you use it.

1. Open the library from the table above and make your own copy (**File > Make a copy**).
2. Find your contract type in section 1 and take the clauses it lists. For a low-risk purchase, use the short-form clause in section 8 instead.
3. Copy the shaded text into your contract or security addendum. Always include Clause 1, because the other clauses rely on its definitions.
4. Replace every item in [square brackets], and complete Schedules 1 and 2 with the supplier. Complete Schedule 3 wherever you use Clause 7, 10 or 22.
5. Send the draft to counsel, then negotiate with the fallback positions, the notes and Part D.

Legal and standards references in the library were checked on 22 December 2026. NIST has said a faster deprecation timeline is coming, and the US federal contractor rule on PQC had not been found in the Federal Register on that date, so re-check both before you sign.

## How to use the test and validation plan

Use one copy for all your migration waves. It holds up to 50 system IDs, and works out from your answers which tests each one needs.

1. Open the plan from the table above and make your own copy (**File > Make a copy**). The Cover tab links to every other tab.
2. Look at the three EXAMPLE systems to see how the tabs work together. Then clear their yellow cells. Clear the contents only, so the formulas stay.
3. Change the yellow limits on **Performance Limits** and **Rollback Triggers** to suit your services. They are starting values, not standards.
4. On **Systems**, add one row for each TLS, SSH or IPsec path. Fill in the yellow columns and choose the packs that apply: TLS, SSH, IPsec, PKI, Signing or HSM-KMS.
5. Pick the system on **System Report** to see the tests and measures it needs. **Test Catalog** says how to run each one, and **How to Test** has example commands.
6. Record each run on **Test Results** and **Performance Results**, with a date and a link to the evidence. For a retest, add a new row and keep the old one.
7. Fill in the **Rollback Plan** and rehearse it on the same release.
8. On **Sign-off**, each approver enters a name, a decision and a date. The status stays blocked while a needed test is missing, the rollback is not ready, or something was retested after approval.
9. During go-live, record each stage on **Rollout Log** and watch the **Rollback Triggers**.

Run the refusal tests and network simulations in a test environment, never in production. Commands marked "Not run" have not been checked, so try them on your own system first. A typed name is a record, not a signature: keep the signed approval in your change system and link to it.

Facts in the plan were checked on 25 December 2026. Open the links on its Sources and Rules and Dates tabs before you rely on a date or a standard.

## How to run the tabletop exercise

The scenario is fiction. As of 6 December 2026 no government agency or standards body has said that 256-bit elliptic curves are broken. The exercise is a discussion, and no systems are touched.

1. Open both editions from the table above and make your own copy of each (**File > Make a copy**).
2. Keep the **Facilitator edition** with the exercise staff only. It holds the injects, expected actions, scoring rubric, decision log and appendices.
3. Send the **Player edition** to players one week before. It holds the overview, roles, ground rules and baseline environment, with no injects or answers.
4. Replace the items in [square brackets] and the scenario numbers with your own, and work through the preparation checklist in section 6.
5. Plan for about 4 hours with 8 to 15 players, a facilitator, an evaluator and a timekeeper. A 90 minute executive version is in Appendix D of the facilitator edition.
6. Score the exercise with section 14, then issue the after-action report and improvement plan in section 16 within two weeks.

Version 1.1 is a pilot release. Run it once with a facilitator who knows your environment and adjust before wide use.

## FAQ

**What is a CBOM?**
A Cryptographic Bill of Materials is an inventory of the algorithms, keys, certificates and protocols your systems use. The CBOM template in this kit is mapped to CycloneDX.

**Where should I start a PQC migration?**
Start with the project plan and the cryptographic policy, then run discovery and record the results in the CBOM. Run the 15 March 2027 certificate checklist alongside them, because its dates do not wait. See [Suggested order](#suggested-order).

**Which standards does the kit use?**
NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0, among others. See [Guidance the kit draws on](#guidance-the-kit-draws-on).

**Can I use the templates commercially?**
Yes, with attribution. See [License](#license).

**Do I need a Google account?**
You need one to make a copy in Google Drive. To work in Microsoft Office instead, use File > Download.

## Guidance the kit draws on

Each workbook and document lists its own sources. The main ones are:

- NIST [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) and [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final), and [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) (transition timeline)
- NSA [CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071836/-1/-1/0/CSI_CNSA_2.0__FAQ_v2.2.PDF), and the NSA advisory [*Immediate Actions to Push Toward Post-Quantum*](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) (December 2026)
- US [Executive Order 14412](https://www.federalregister.gov/documents/2026/06/25/2026-12909/securing-the-nation-against-advanced-cryptographic-attacks) and [OMB M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/M-26-15-Execution-of-the-Migration-to-Post-Quantum-Cryptography.pdf)
- Mosca and Mulholland, [*A Methodology for Quantum Risk Assessment*](https://globalriskinstitute.org/mp-files/a-methodology-for-quantum-risk-assessment-pdf.pdf/), and the Global Risk Institute [*Quantum Threat Timeline Report*](https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/)
- [NIST SP 800-30 Rev. 1](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-30r1.pdf), *Guide for Conducting Risk Assessments*
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final), control CA-5 *Plan of Action and Milestones*, and the [PCI DSS](https://www.pcisecuritystandards.org/document_library/) compensating controls worksheet
- NIST's [statement of 3 December 2026](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security) on recent research, [RFC 10024](https://datatracker.ietf.org/doc/rfc10024/) (hybrid key agreement for TLS 1.3) and the [CA/Browser Forum certificate lifetime schedule](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/)
- The Chrome Security Team's [December 2026 notice](https://blog.google/security/keeping-https-connections-safe-in-chrome/) on CA keys that use ECDSA P-256, the Chrome Root Program's [notice on the CCADB list](https://groups.google.com/a/ccadb.org/g/public/c/E4M_IG6VT_o), Microsoft's [Trusted Root Program announcement](https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md) and Mozilla's [intent to distrust P-256 CA certificates](https://groups.google.com/a/mozilla.org/g/dev-security-policy/c/Hz2eddjL68c)
- For the tabletop exercise: the [CISA Tabletop Exercise Package](https://www.cisa.gov/resources-tools/resources/ctep-package-documents) documents, [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) and the [joint statement by Anthropic and OpenAI](https://www.anthropic.com/news/joint-statement-cryptography) of 5 December 2026
- The [Post-Quantum Cryptography Coalition (PQCC)](https://pqcc.org) *PQC Migration Roadmap*
- NIST NCCoE [*Migration to Post-Quantum Cryptography*](https://www.nccoe.nist.gov/applied-cryptography/migration-to-pqc) project
- ASD's ACSC, CISA and NSA, [*Post-quantum questions to ask your vendors*](https://www.cyber.gov.au/business-government/secure-design/quantum/post-quantum-questions-to-ask-your-vendors)
- OWASP CycloneDX [*Authoritative Guide to CBOM*](https://cyclonedx.org/guides/OWASP_CycloneDX-Authoritative-Guide-to-CBOM-en.pdf)

## Things to know

- These are planning aids, not legal or compliance advice. Check dates and requirements against the primary documents before relying on them.
- Standards and deadlines in this area change. The workbooks reflect research done in November and December 2026.
- Never store key material, passwords or secrets in the workbooks. Record identifiers and locations only.
- Task durations, scoring weights and risk scores are starting assumptions. Adjust them to your organization.

## Share and cite

To cite the kit, use **Cite this repository** in the sidebar. To share it, link to https://github.com/anshug/pqc-migration-kit.

## License

All templates are licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to use, share and adapt them, including commercially, as long as you give attribution.

How to attribute, for example: "CBOM Template by [Anshu Gupta](https://www.linkedin.com/in/fromanshu/), licensed under CC BY 4.0", with a link to the license and a note if you changed it.

Copyright 2026 [Anshu Gupta](https://www.linkedin.com/in/fromanshu/). Provided as is, without warranty of any kind.

## Feedback

Found a gap or an error? Open an issue, or reach out on [LinkedIn](https://www.linkedin.com/in/fromanshu/).
