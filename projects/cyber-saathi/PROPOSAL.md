# Cyber Saathi — CEP Project Proposal

**Status:** Draft v0.1 — for faculty / team review  
**CEP theme:** Crypto Suraksha — Cyber Security, Blockchain, Data Privacy, Decentralised AI, Cloud/Fog Computing and IoT  
**Selected focus:** Cybersecurity first; data privacy and cloud AI as supporting technologies  
**Platform:** Android application + web dashboard  
**Target users:** General smartphone users, with a senior-friendly experience  
**Team / faculty guide / duration:** To be filled in after approval

## 1. Executive summary

Cyber Saathi is a consent-based, AI-assisted cyber-safety companion intended to help people recognise suspicious digital communications and respond safely. Users can share a suspicious SMS, WhatsApp message, URL or selected document with the Android app. The system checks known threat indicators, applies explainable detection rules and uses cloud AI to produce a plain-language risk explanation and recommended next steps. A later Android module may screen incoming calls using the supported call-screening role and a fast local reputation cache.

The project is also a community intervention. The team will work with a local group of smartphone users, including senior citizens, conduct a baseline assessment, deliver practical training using safe simulations, pilot the application and measure whether participants improve their ability to identify and respond to common scams.

Cyber Saathi will not claim to monitor every call, message or app. It will not record calls, silently read WhatsApp conversations, or upload an entire inbox. Content analysis will be initiated by the user and limited to the selected item.

## 2. Problem statement

Smartphone users receive fraudulent or misleading communications through calls, SMS, messaging applications, links and documents. These may imitate banks, government departments, delivery services, employers or family members. Users may have difficulty checking the source, understanding warning signs and knowing what to do next. Senior citizens and less-confident digital users may face additional barriers.

Existing Android platform and app-store restrictions also mean a normal third-party app cannot freely inspect all SMS, call logs or other applications. A realistic solution must work with user-selected content, supported Android roles and explicit permissions.

**Problem statement:** There is a need for an accessible, explainable and privacy-conscious tool that helps everyday smartphone users assess suspicious communications and take appropriate protective or reporting actions, supported by practical community education.

## 3. Goal and objectives

**Primary goal:** Improve community members' ability to recognise, verify and respond to common cyber-fraud attempts.

**Objectives:**
1. Build an Android app to analyse user-submitted messages, URLs and selected documents.
2. Explain why an item is suspicious instead of showing an unexplained AI verdict.
3. Provide safe next steps, including official reporting guidance.
4. Pilot the app and training with approximately 30–50 community participants, subject to partner access.
5. Measure baseline, immediate post-intervention and 30-day follow-up outcomes.
6. Produce an anonymised community findings report and reusable learning material.

## 4. Proposed solution

### Android application
- Share-to-app / paste suspicious SMS or messaging-app content.
- URL inspection using threat-intelligence sources and deterministic checks.
- Selected-document inspection, initially for text-based PDFs and extracted links.
- A risk result: **Likely suspicious / Needs verification / No known indicator found**. Avoid presenting a clean scan as a guarantee of safety.
- Plain-language explanation showing the indicators that triggered the warning.
- Safe-response checklist: do not share OTP/PIN/passwords, do not install unknown APKs, verify through official channels, contact the bank where relevant.
- Links to the official National Cyber Crime Reporting Portal and 1930 financial-fraud helpline.

### Incoming call screening — later phase
- Use Android's user-selected CallScreeningService role where available.
- Use cached/local reputation data for the time-critical decision; cloud enrichment must not delay the Android callback.
- Show a warning or allow/block action supported by the platform.
- Do not record or analyse call audio.

### Web dashboard
- Project-team dashboard for aggregate usage, scam categories, test outcomes and intervention metrics.
- Optional user account and opt-in report history.
- No raw message/document content in the dashboard or analytics.
- No family surveillance feature in the MVP.

## 5. Proposed architecture and technology

| Layer | Proposed technology | Responsibility |
|---|---|---|
| Android | Kotlin, Jetpack Compose | Sharing, user consent, scan result, notifications and supported call screening |
| Web dashboard | React + TypeScript | Aggregate project metrics and administration |
| API | Python + FastAPI | Authentication, analysis orchestration and reporting |
| Database | PostgreSQL | User settings, scan metadata, threat indicators and aggregate metrics |
| Detection | Python rules + reputation feeds | URL and message indicator checks |
| AI | Cloud LLM API | Explain evidence in plain language; not the sole detection authority |
| Documents | PDF text extraction; QR decoding in a later phase | Inspect user-selected files |
| Deployment | Docker + managed cloud hosting | API and web deployment |

**Analysis pipeline:** User explicitly shares an item → app previews what will be uploaded → user consents → backend normalises/redacts where feasible → deterministic checks and reputation lookups → optional AI explanation → risk result with evidence and actions → selected minimal metadata retained under a defined retention policy.

## 6. Privacy and security safeguards

The selected architecture is cloud-based, but it must not become a central repository of users' private communications.

- Analyse only content the user deliberately submits.
- Display a clear upload/consent screen before cloud processing.
- Never collect the whole inbox, call audio, contact list or WhatsApp database.
- Redact OTPs, payment credentials and unrelated personal identifiers where feasible.
- Encrypt data in transit and at rest; apply authenticated access and least privilege.
- Do not retain raw submitted content by default after analysis; define a short, documented exception only where required for a user-requested report.
- Provide deletion controls and a clear privacy notice.
- Do not use participant content for model training.
- Use synthetic or consented test cases during development.
- Review the selected AI provider's retention and data-processing terms before using real participant data.
- Obtain faculty / institutional approval and follow applicable data-protection requirements.

## 7. Community engagement plan

**Proposed community:** One senior-citizen association, neighbourhood group or community organisation in Pimpri-Chinchwad, with a mixed cohort of general smartphone users and senior citizens.

**Access route:** Seek a formal introduction through the college / faculty coordinator to a local senior-citizen association or community partner. Approach the relevant police cyber-safety outreach unit or housing/community organisation for expert guidance where available. No partnership is assumed until written or explicit approval is obtained.

**Field method:**
1. Obtain partner approval and informed consent.
2. Recruit approximately 30–50 volunteers, subject to access.
3. Conduct a short baseline questionnaire and scenario test.
4. Run safe, fictional scam scenarios; never send deceptive messages to unsuspecting people or collect real credentials.
5. Demonstrate the app and teach verification and incident-response steps.
6. Collect feedback and conduct a post-test.
7. Revisit or contact participants after 30 days for a follow-up check.

## 8. Evaluation metrics

Provisional targets to be validated with the faculty guide:

| Metric | Proposed measure |
|---|---|
| Community reach | 30–50 participants recruited |
| Learning gain | Change in scam-scenario identification score from baseline to post-test |
| Safer response | Percentage correctly choosing the next action in simulated incidents |
| App usefulness | Completion rate and participant-reported usefulness |
| Detection quality | Precision / recall on a labelled, consent-safe test set |
| False alarms | Number of benign examples incorrectly flagged |
| Retention of learning | 30-day follow-up score and reported safe practices |

Do not claim that the app prevented real fraud unless a verified case supports that claim. Report educational outcomes separately from technical detection performance.

## 9. MVP scope and exclusions

**MVP:**
- Android share-to-app and paste flow.
- Message and URL analysis.
- Evidence-based risk explanation.
- Safe-response and official reporting guide.
- Basic FastAPI backend and PostgreSQL data model.
- Minimal web dashboard with aggregate, anonymised metrics.
- English first; Marathi and Hindi interface/content where team capacity allows.
- Safe field pilot and pre/post/follow-up evaluation.

**Not in MVP:**
- Silent monitoring of calls, SMS, WhatsApp or other applications.
- Call recording or audio surveillance.
- Automatic reading of all device documents.
- Automatic submission of complaints or blocking without user confirmation.
- Claims of guaranteed scam detection.
- Blockchain or decentralised AI without a demonstrated requirement.

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Android / Play policy restrictions | Use share-to-app for messages; keep SMS permissions out unless the app genuinely qualifies as a default handler and is approved |
| Call-screening latency | Use local cached lookups and respond within Android's deadline; defer network enrichment |
| False positives / false negatives | Show evidence and uncertainty; test on labelled examples; allow users to mark false alarms |
| Cloud privacy exposure | Explicit submission, redaction, encryption, minimal retention and deletion controls |
| LLM hallucination | Deterministic evidence checks first; constrain AI to explain findings, not invent threat intelligence |
| Community access not secured | Obtain partner approval before committing to sample size or field dates |
| Scope creep | Finish message/URL scanning and the community pilot before adding call screening and advanced document support |

## 11. Indicative implementation plan

| Phase | Duration | Deliverable |
|---|---:|---|
| 1. Faculty approval and field discovery | Week 1 | Approved scope, partner leads, interview plan |
| 2. Requirements and threat taxonomy | Week 2 | User flows, scam categories, test cases, privacy notice draft |
| 3. Android and API foundation | Weeks 3–4 | Android share flow, FastAPI endpoints, authentication |
| 4. Detection and AI explanation | Weeks 5–6 | URL/message checks, evidence schema, explanation interface |
| 5. Web dashboard and integration | Week 7 | Aggregate dashboard and integrated MVP |
| 6. Technical validation | Week 8 | Labelled test results, false-positive review, security checks |
| 7. Community pilot | Weeks 9–10 | Workshop, participant feedback and post-test |
| 8. Follow-up and final report | Week 11 onward | 30-day follow-up, outcome analysis and final CEP report |

Timeline is indicative and depends on the college's CEP calendar, team size and partner availability.

## 12. Expected deliverables

1. Android application prototype.
2. Web dashboard for anonymised project metrics.
3. Backend and detection service.
4. Scam scenario and evaluation dataset built from public examples or fictionalised cases.
5. Community workshop and multilingual educational material.
6. Baseline/post-test/follow-up analysis.
7. Final CEP report with limitations and recommendations.

## 13. Review decisions required

Before implementation, the faculty guide / team should approve:
- Whether the project is acceptable as a community-engagement intervention.
- Which community partner and participant cohort can be accessed.
- Whether cloud processing of explicitly submitted content is permitted by the institution.
- The pilot sample size and timeline.
- Whether call screening is retained as a stretch goal or removed from the CEP scope.

## 14. References

- Android CallScreeningService: https://developer.android.com/reference/android/telecom/CallScreeningService
- Google Play SMS and Call Log permissions policy: https://support.google.com/googleplay/android-developer/answer/16558241
- National Cyber Crime Reporting Portal: https://cybercrime.gov.in/
- Official suspect reporting facility: https://cybercrime.gov.in/Webform/cyber_suspect.aspx
- MeitY DPDP Rules, 2025 Gazette: https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf
