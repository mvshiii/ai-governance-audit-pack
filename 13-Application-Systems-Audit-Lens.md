# 13 — AI as an Application: The Application Systems Audit Lens

**For the role:** *AI Governance and AI Risk Audit*, sitting in the **Application Systems Audit** section.
**Verified as at 3 December 2026.**

Files 01–12 approach AI from the governance end: policy, inventory, model risk, fairness. This file approaches it from the end an application systems auditor already owns: **input, processing, output, interfaces, standing data, access within the application, and the audit trail.** If you are interviewed by an application audit head, this is the language they will expect you to speak.

---

## 13.0 The one idea to carry into the room

🔴 **MUST-KNOW**

> **An AI system is an application with a probabilistic processing step.** Every application control objective you already test still applies. The one thing that breaks is *re-performance of processing* — you cannot recalculate a model's output the way you recalculate interest. So the audit effort moves to the controls *around* the processing step: what goes in, which version runs, which parameters it uses, what comes out, who can change any of it, and whether the record lets you reconstruct it later.

That gives you a clean answer to "How is AI audit different from what we already do?":

| Part of the application | Still the same | What changes with AI |
|---|---|---|
| Input | Completeness, accuracy, validity, authorisation | Inputs are often *features* derived from many sources; GenAI input is free text and can carry instructions (prompt injection) |
| Processing | The approved logic runs, unaltered, on the right data | Logic is learned, not written. You test **version integrity, parameters and monitored outcomes**, not recalculation |
| Output | Accurate, complete, reaches the right place, reviewed where required | Output is a probability or generated text. Needs thresholds, reason codes, output validation and human review design |
| Interfaces | Reconciled, complete, no unauthorised alteration | More of them: source → feature store → model → decision engine → core system |
| Standing data | Changes authorised, logged, reviewed | **Thresholds, cut-offs, prompts, rule overlays and model versions are the new standing data** |
| Access and SoD | Least privilege, no conflicting roles | Data scientists with production deploy rights; business users who can move thresholds |
| Audit trail | Who did what, when | Must also capture **model version, inputs at decision time, score, threshold and any override** |

---

## 13.1 Application control objectives mapped to AI

🔴 **MUST-KNOW.** Use this table to extend an existing application audit programme instead of writing a new one.

| Control objective | Classic application test | AI equivalent test | Mandatory anchor |
|---|---|---|---|
| **Input completeness & accuracy** | Edit and validation checks; field-level controls; rejected-items handling | Schema and range validation on model inputs; handling of nulls and defaults (a model fed a default value scores silently, it does not error); production input statistics compared with what the model was built on | RMiT technology operations; PDPA data accuracy principle |
| **GenAI input control** | Input validation | Input filtering; separation of system instructions from user content; restriction on what documents/data the assistant can retrieve | RMiT cybersecurity; RMiT Appendix 9 para 2(c) (adversarial attack) |
| **Processing integrity** | Re-perform the calculation | ① Confirm the model artefact running in production is the one validated and approved (hash/version match). ② Confirm business-rule overlays around the model are as approved. ③ Confirm the institution runs a fixed benchmark ("golden") test set on each release and compares results. ④ Review outcome monitoring over the period | RMiT change management; RMiT Appendix 9 para 2(a), 2(d) |
| **Output accuracy & use** | Reasonableness checks; output distribution; report review | Score distribution monitoring; reason codes produced for adverse decisions; GenAI output validation (format, prohibited content, grounding in source); designed human review for high-impact outputs | JPDP ADMP Guideline (information, human review); FTFC |
| **Interface completeness** | Record counts, hash totals, reconciliations | Reconcile records between source systems, feature store, model scoring and the decision written back to the core system. Look for decisions with no score and scores with no decision | RMiT technology operations |
| **Standing / master data** | Change log review for rates, limits, tables | Change log for **thresholds, cut-offs, prompt templates, guardrail configuration, model version pointers**. Every change authorised, tested, and traced to a ticket | RMiT change management |
| **Access & SoD within the application** | User access review; conflicting role analysis | Who can (a) train, (b) approve, (c) deploy, (d) change thresholds, (e) override decisions? The same person holding (a) and (c), or a business user holding (d) without approval, is an SoD conflict | RMiT access control |
| **Error & exception handling** | Suspense items cleared; error queues worked | Fallback when the model is unavailable or low-confidence; exceptions routed to a human queue with SLA; "kill switch" with named authority | RMiT Appendix 9 para 2(c); RMiT BCM |
| **Audit trail** | Logs show user, time, before/after | Decision record holds inputs at decision time, model version, score, threshold, outcome, and overrider. Retained long enough to answer complaints and disputes | RMiT logging; PDPA retention; JPDP ADMP right to human review |
| **Reports relied on (IPE)** | Test completeness and accuracy of system reports used in controls | Monitoring reports, drift reports and GenAI-generated summaries used in decisions are IPE. Test their source, logic and completeness before relying on them | Audit standards (evidence reliability) |

---

## 13.2 Testing an AI model that *is* a key automated control

🔴 **MUST-KNOW.** Common in application audit: the fraud detection engine, the transaction monitoring model, or an automated credit decision is itself a **key automated control**. The classic "test of one" (prove the logic once, rely on ITGCs for the rest of the period) does not transfer cleanly, because the logic was learned and may drift.

Use four steps:

1. **Design.** Obtain the documented logic: model purpose, inputs, threshold, rule overlays, and the expected alert or decision rate. Confirm it was validated by someone independent of the developer.
2. **Implementation.** Confirm the version and parameters in production match what was approved (13.1, processing integrity).
3. **Operating effectiveness over the period.** Rely on ITGCs (access and change on the model *and* its parameters) **plus** evidence the model was monitored throughout: performance and drift reports, threshold breaches, and the action taken on each. **Before relying on those monitoring reports, test them as IPE**: confirm their data source, re-perform one metric for one period, and check the population is complete — they are usually produced by the team that owns the model.
4. **Outcome sampling, both sides of the threshold.** Sample cases that triggered (alerts / declines) **and cases that did not**. The cases just below the threshold are where a degrading model hides. For fraud, compare to confirmed fraud cases that the model missed.

**Criteria for fraud models specifically:** RMiT **S 12.4** requires fraud detection rules and capabilities to be updated promptly on new modus operandi, supported by risk analytics, and **Appendix 11 (Fraud Detection Standards)** now names account takeover using *advanced AI tools* as a scenario to detect. These are mandatory criteria an application auditor can test directly.

---

## 13.3 The go-live gate: RMiT S 17.1 and Appendix 9

🔴 **MUST-KNOW — this is the best single "application audit" hook into AI in Malaysia.**

RMiT treats AI as **emerging technology**. Three paragraphs make that auditable:

- **S 9.2(c)** — the technology risk management framework must identify risks from new or emerging technology, referring to Appendix 9.
- **S 17.1** — before the **first-time** adoption of emerging technology for a **critical system**, the FI must consult BNM. Before consulting it must: (a) do a risk assessment following **Appendix 9** in the Appendix 7 Part A format; (b) give a readiness confirmation signed by the CISO, a senior officer or the board/committee chair (Appendix 7 Part B); and (c) commission a **third-party pre-implementation review** covering Appendix 9.
- **S 17.5** — the AI adoption roadmap (critical *and* non-critical) goes in the annual outsourcing plan, and the Appendix 9 risk assessment must be documented and available to BNM on request.

Appendix 9 para 2 is a ready-made **pre-implementation review checklist**:

| Appendix 9 para 2 requirement | What to ask for | Typical gap |
|---|---|---|
| (a) Adequately tested for service quality, resilience and security, residual risk within tolerance | Test plan and results; non-functional testing; risk acceptance with residual rating | UAT only — no performance, resilience or adversarial testing; residual risk never stated |
| (b) Industry standards available to test controls; if not, extra conservatism in risk assessment and customer scope | Which standard was used; if none, what limits were placed on the rollout | GenAI launched to all customers with no standard and no scope limit |
| (c) Ready to suspend use on extreme events such as adversarial attacks | Kill-switch procedure; named authority; tested fallback | Kill switch exists on paper; never tested; no manual fallback |
| (d) Regular monitoring of quality, security and compliance | Monitoring plan; 3 months of actual output; issues raised and closed | Monitoring of uptime only — nothing on output quality |
| (e) Disclose to users that emerging technology is used, with risk information | Customer-facing disclosure; screenshots; T&Cs | Chatbot not identified as AI; no explanation of limits |

> 💡 **Interview line:** *"Application audit already does pre-implementation reviews. RMiT S 17.1 and Appendix 9 give us a mandatory, AI-specific checklist for that review. I would start there, because it produces Tier 1 findings without waiting for an AI regulation."*

⚠️ Appendix 9 is labelled *guidance*, but S 17.1 and S 17.5 (both "S", mandatory) require the risk assessment to follow it. For **critical systems** the gate is mandatory; for non-critical systems cite S 9.2(c) and S 17.5, and treat the Appendix 9 checklist as expected practice. Check paragraph numbers against the 25 Sep 2026 issue before citing.

---

## 13.4 Application-level test cards

Same structure as [06](06-Sample-Audit-Tests.md): **Control Objective → Risk → Expected Control → Evidence → Audit Procedure → Possible Finding.** These complement Tests 1–14; they do not repeat them (access is Test 5, change is Test 10, GenAI enterprise controls are Test 14; the decision reconstruction test is in [02](02-AI-Risk-Register.md) and [05](05-Audit-Domains-and-IT-Audit-Linkage.md)).

---

### TEST A1 — Production Model Version Integrity

**Control Objective**
The model running in production is the version that was independently validated and formally approved, and it cannot be replaced without passing change control.

**Risk**
An unvalidated or experimental model makes customer decisions; validation and approval evidence describe a different model from the one actually running.

**Expected Control**
Model registry recording each approved version with a unique identifier or hash; deployment pipeline that only promotes registered, approved versions; production access restricted; deployments linked to change tickets.

**Evidence**
Model registry extract · deployment logs for the period · change tickets · validation reports and approval minutes · production configuration showing the active version · list of users with deploy rights.

**Audit Procedure**
1. For each sampled model, obtain the version identifier **from production directly** (configuration or API metadata), not from the registry.
2. Match it to the registry entry, the validation report and the approval record.
3. List every deployment in the period from the pipeline logs; trace each to a change ticket and an approval.
4. Identify who can deploy. Test whether anyone in the development team can promote to production without a second approver.
5. Check for automated retraining that promotes new versions without human approval.

**Possible Finding**
> *For 2 of 6 models sampled, the version active in production did not match the version recorded as validated. The [model name] was redeployed four times in the period by the development team; three deployments had no change ticket. Two data scientists hold production deployment rights with no second approver. Consequently, validation and approval evidence cannot be relied upon to describe the model making live decisions.*

---

### TEST A2 — Thresholds, Cut-offs and Prompts as Standing Data

**Control Objective**
Decision thresholds, score cut-offs, rule overlays, prompt templates and guardrail settings are changed only with authorisation, testing and an audit trail.

**Risk**
A threshold moved without approval changes approval rates, fraud catch rates or customer outcomes overnight, without any change to the "model" — and outside model governance.

**Expected Control**
Parameters held in a controlled configuration store; changes via ticket with business and risk approval; impact analysis before change; change log reviewed periodically; restricted edit access.

**Evidence**
Current parameter values · configuration change log for the period · change tickets and impact analyses · access list for the configuration · periodic log review sign-offs.

**Audit Procedure**
1. Obtain current values for every threshold and cut-off on the sampled models.
2. Obtain the change log; trace every change to an approved ticket and an impact analysis.
3. Compare values at period start and end — any difference with no logged change is an exception.
4. Review who can edit parameters; confirm business users cannot change their own thresholds without independent approval.
5. For GenAI: obtain the prompt template and guardrail configuration history; confirm changes followed the same process.

**Possible Finding**
> *The fraud score threshold for card-not-present transactions was changed three times in the period. None of the changes had an impact analysis and one had no change ticket; the change log is not reviewed. Fraud Operations staff can edit the threshold directly. Prompt templates for the customer service assistant are edited by the product team in the vendor console outside change management.*

---

### TEST A3 — Input Validation and Interface Reconciliation

**Control Objective**
Data reaching the model is complete, accurate and within the range the model was built for, and decisions are written back completely and accurately.

**Risk**
Missing or defaulted inputs produce confident but wrong scores; records drop between systems so customers receive no decision, or a decision with no score behind it.

**Expected Control**
Schema and range validation on model inputs; alerting on null/default rates; record-count and value reconciliations between source, feature store, scoring and decision systems; exception queue with ownership.

**Evidence**
Interface specifications · validation rules · one month of production input statistics · reconciliation reports and breaks · exception queue extract.

**Audit Procedure**
1. Map the data flow from source to decision (use the bank's diagram, then confirm with system owners).
2. Obtain the input validation rules; test a sample of edge cases in a test environment or by inspection of logs.
3. From production input statistics, compare null/default rates for key inputs against the build dataset.
4. Re-perform a reconciliation for one day: records sent to scoring vs scores returned vs decisions written to the core system.
5. Review breaks and how they were resolved.

**Possible Finding**
> *No reconciliation is performed between the credit scoring service and the loan origination system. Our re-performance for [date] identified 37 applications scored but with no decision recorded, and 5 decisions recorded with no score. Income was defaulted to zero for 9% of applications in [month] following a source-system change; the model continued to score these applications and no alert was raised.*

---

### TEST A4 — Fallback, Exceptions and the Kill Switch

**Control Objective**
When the AI component fails, degrades or is suspended, the process continues safely through a defined fallback, and someone has the authority and means to suspend it.

**Risk**
Outage or attack on the model stops a critical service or, worse, the service continues on bad output; RMiT Appendix 9 para 2(c) not met.

**Expected Control**
Documented fallback (rules engine, manual review or service pause) per AI component; low-confidence outputs routed to a human queue; kill switch with named authority; fallback tested; staff capacity for fallback volumes.

**Evidence**
Fallback design · BCP/DR test results including the AI component · exception queue volumes and SLA reports · kill-switch procedure and test evidence · staffing plan for fallback.

**Audit Procedure**
1. For each sampled AI component in a critical process, obtain the documented fallback.
2. Obtain evidence the fallback was tested in the period, including a *degradation* scenario, not only outage.
3. Review exception queue ageing; confirm low-confidence cases are not auto-approved by default.
4. Walk through the kill switch with its owner; confirm who can invoke it and how long it takes.

**Possible Finding**
> *The customer service assistant has no documented fallback; when the vendor service failed on [date] customers received an error message for 6 hours. The kill-switch procedure names a role that no longer exists and has never been tested. Low-confidence document-classification outputs default to "approved" rather than to manual review.*

---

### TEST A5 — GenAI Application Output Controls

**Control Objective**
Output from a generative AI application is constrained, checked and logged in proportion to how it is used, and users know they are dealing with AI.

**Risk**
Incorrect, harmful or confidential output reaches customers or feeds a decision; no record exists to investigate a complaint.

**Expected Control**
Output validation (format, prohibited content, grounding against source documents); retrieval limited to data the user is entitled to; human review where output feeds a decision or goes to a customer unedited; prompt/response logging classified as sensitive; AI disclosure to users.

**Evidence**
Guardrail configuration · evaluation test set and results per release · retrieval access design · sample of logged prompts/responses · human-review procedure and evidence · customer disclosure screenshots.

**Audit Procedure**
1. Run a scripted set of test prompts in a test environment (out-of-scope requests, requests for another customer's data, prompt-injection attempts). Record the responses.
2. Confirm the assistant retrieves only data the *user* is entitled to, not everything its service account can reach.
3. Sample 25 logged interactions; check for incorrect or unsupported answers and whether they were caught.
4. Confirm logs are retained, access-controlled and classified.
5. Confirm disclosure to users (RMiT Appendix 9 para 2(e)).

**Possible Finding**
> *Our scripted tests caused the internal knowledge assistant to return extracts from HR policy drafts not available to the test user, because retrieval runs under a single service account. There is no evaluation test set; releases are approved on a demonstration. Prompt and response logs are retained indefinitely in the vendor tenant and are not classified. The customer chatbot does not disclose that it is AI.*

---

### TEST A6 — Emerging-Technology Go-Live Gate (RMiT S 17.1 / Appendix 9)

**Control Objective**
AI introduced into production, and especially into critical systems, passes a documented gate that satisfies RMiT S 17.1 and Appendix 9.

**Risk**
AI goes live in a critical system without BNM consultation, a compliant risk assessment, a readiness confirmation or an independent pre-implementation review — a direct RMiT breach.

**Expected Control**
SDLC or project gate that identifies emerging technology; Appendix 9 risk assessment in Appendix 7 Part A format; Part B readiness confirmation; third-party pre-implementation review for first-time use in a critical system; BNM consultation or notification evidence; AI roadmap in the annual outsourcing plan.

**Evidence**
Project register flagging AI · risk assessment documents · readiness confirmations · third-party review reports · BNM consultation/notification correspondence · annual outsourcing plan.

**Audit Procedure**
1. From the AI inventory, list AI components that went live in the period; flag those in critical systems.
2. **Test the critical-system classification itself** for each AI component classed non-critical: apply the institution's own criticality criteria and challenge any customer-facing channel or decisioning system classed non-critical. The S 17.1 gate only applies if the classification is right.
3. For each AI component, obtain the risk assessment and check it covers Appendix 9 paras 1 and 2(a)–(e) (use the table in 13.3).
4. For first-time critical-system use, confirm BNM consultation happened **before** go-live, the Part B confirmation was signed, and an independent pre-implementation review was completed.
5. For subsequent adoptions, confirm notification under S 17.2 where required.
6. Confirm the AI roadmap appears in the annual outsourcing plan (S 17.5).

**Possible Finding**
> *Two AI components went live in critical systems during the period. For the [system], no Appendix 9 risk assessment was prepared and the project was not flagged as emerging technology, so the S 17.1 consultation, readiness confirmation and third-party pre-implementation review did not take place. The AI adoption roadmap is not included in the annual outsourcing plan. These are non-compliances with RMiT S 17.1 and S 17.5.*

---

### TEST A7 — AI Switched On Inside Vendor Applications

*Make this a standing check in every SaaS application audit — most AI in a bank's estate arrives through vendor releases, not internal builds.*

**Control Objective**
AI features delivered inside existing vendor or SaaS applications are identified, assessed and approved before they are enabled.

**Risk**
A vendor release adds AI features (summarisation, auto-classification, copilots) to an application already in production. They are enabled by default or by a business administrator, bypassing every AI and change control.

**Expected Control**
Vendor release notes reviewed for AI features; AI features disabled by default until assessed; tenant admin rights restricted; contract terms on use of bank data for training; vendor AI included in the inventory.

**Evidence**
Release notes for key SaaS applications for the period · tenant configuration showing AI feature status · admin access lists · contract clauses · AI inventory.

**Audit Procedure**
1. For the top 10 SaaS and vendor applications by data sensitivity, obtain release notes for the period and list AI features introduced.
2. Inspect tenant settings for each feature; record enabled/disabled and who enabled it.
3. For enabled features, trace to an assessment and approval, and to the inventory.
4. Check the contract for restrictions on vendor use of bank data for model training.

**Possible Finding**
> *Of 10 applications reviewed, 6 introduced AI features in the period. Four were enabled — two by default on release, two by business administrators — and none were assessed or recorded in the AI inventory. Contracts for three of these applications contain no restriction on the vendor using bank data to train its models.*

---

## 13.5 Where the AI Governance Bill will land on application controls

🟡 **NICE-TO-KNOW (forward-looking, Tier 3).** The Bill is not law yet (tabling targeted by Q1 2027). Its proposed *deployer* duties are almost all application controls, so work done now will carry over:

| Proposed duty (consultation, Jul 2026) | Application control that already evidences it |
|---|---|
| Risk assessment proportionate to tier | Appendix 9 risk assessment; go-live gate (A6) |
| Documentation | Model registry, decision logic, parameter history (A1, A2) |
| Controls and monitoring | Input/output controls, monitoring reports (A3, A5, 13.2) |
| **AI incident reporting** | Incident taxonomy covering AI failures; complaint routing; audit trail sufficient to investigate |
| Human dignity / transparency | Disclosure to users (Appendix 9 para 2(e)); ADMP right to human review |

---

## 13.6 Interview preparation for this role

### How to position yourself in one breath

> *"I come from cybersecurity and technology risk audit, so access, change, interfaces and logging are home ground. AI governance audit is those same application and ITGC controls applied to a system whose processing step is learned rather than written. My job is to test the controls around that step — version, parameters, inputs, outputs, fallback and audit trail — and to know when to bring in a specialist for the model maths."*

### Likely questions and the answer shape

| Question | Answer in three points |
|---|---|
| *What is the difference between AI governance audit and AI risk audit?* | **Governance**: is there a framework, owner, policy, inventory and oversight forum (files 05/06 Test 1–2). **Risk**: for a given AI system, are its specific risks — data, model, security, fairness, resilience — identified and controlled. In practice one audit covers both: governance at entity level, risk at application level. |
| *How would you audit an AI credit decisioning application?* | Scope the decision flow end to end. Test A1–A4 plus the reconstruction test. Test ADMP obligations (DPIA, human review, information to customers). Bring a specialist only for validation quality. |
| *You can't recalculate a model. How do you get comfort on processing?* | Version integrity, controlled parameters, independent validation, fixed benchmark test on each release, and outcome monitoring over the period — plus sampling either side of the threshold. |
| *What does BNM require on AI today?* | No AI policy document — confirmed by the Feedback Statement of 19 Nov 2026. But RMiT applies in full, and it names emerging technology directly: S 9.2(c), S 17.1–17.5, Appendix 9. Plus PDPA and the JPDP ADMP/DPIA guidelines (Apr 2026), outsourcing, FTFC, e-KYC. Industry: AICB AI Governance Framework, AI Model Risk Management Framework forthcoming. Nationally: AI Governance Bill heading to Parliament. |
| *How would you audit a GenAI chatbot?* | Test A5: scripted prompts, retrieval entitlements, output checks, logging, disclosure. Then third-party (vendor model, data use, residency) and FSA s.134 if customer data flows to the vendor. |
| *What's the first thing you'd do in this role?* | Build or validate the AI inventory with the application audit universe, flag AI in critical systems, and run the A6 go-live gate test across them — it is mandatory criteria, quick to test, and tells you where the bigger risks are. |
| *When would you rely on a data scientist?* | Assessing whether validation methodology, fairness metrics or drift thresholds are technically adequate. Not for access, change, interfaces, logging, governance or the go-live gate. See [07](07-Specialist-Reliance.md). |
| *Give an example of an AI-specific finding that is still an ITGC finding.* | A threshold changed by a business user with no ticket (A2) — classic standing-data change control, but it changed customer outcomes overnight. |

### A 30-60-90 you can say out loud

- **30 days** — learn the application audit universe; map which applications contain AI (including vendor features); read the 25 Sep 2026 RMiT and the JPDP ADMP guideline; agree criteria tiers with the section head.
- **60 days** — add the 13.1 AI control objectives to the existing application audit programme; pilot A1–A3 and A6 on one high-risk application.
- **90 days** — propose an AI audit plan for the year based on inventory and risk rating; agree specialist support; brief the section on the go-live gate.

---

## 13.7 Sources

- [BNM — Policy Document on Risk Management in Technology, issued 25 Sep 2026 (PDF)](https://www.bnm.gov.my/documents/20124/938039/pd-rmit-sep26.pdf) — paras 8.1, 9.2(c), 12.4, 17.1–17.5; Appendices 7, 9, 11
- [BNM — Feedback Statement: AI in the Malaysian Financial Sector, 19 Nov 2026](https://www.bnm.gov.my/-/fs-aifs26)
- [Baker McKenzie — Malaysia: Public Consultation on the AI Governance Bill](https://www.bakermckenzie.com/en/insight/publications/2026/07/malaysia-public-consultation-on-the-ai-governance-bill)
- [Allen & Gledhill — PDP Commissioner launches DPIA, ADMP and DPbD Guidelines](https://www.allenandgledhill.com/perspectives/publications/bulletins-malaysia/2026/pdp-commissioner-launches-guidelines-on-data-protection-impact-assessment-automated-decision-making-and-profiling-and-data-protection-by-design/)
- See [03](03-Malaysian-Landscape.md) for the full criteria set and tiering.

---

*Back to [README](README.md)*
