# AI Governance & AI Audit — Capability Build Pack

**For:** IT Audit / Technology Risk professionals moving into AI Governance assurance
**Context:** Malaysian financial institutions
**Currency:** Information verified as at **3 December 2026** (first built September 2026)
**Role focus:** *AI Governance and AI Risk Audit* within an **Application Systems Audit** section — start with [13](13-Application-Systems-Audit-Lens.md) if that is you
**Framing:** This is an *IT Audit capability-building* pack, not AI engineering training.

---

## How to read this pack

| # | File | Covers | Read it when |
|---|------|--------|--------------|
| 01 | [AI Governance Fundamentals](01-AI-Governance-Fundamentals.md) | What AI actually is (auditor-level), what AI Governance is, the AI lifecycle | First. Everything else assumes it. |
| 02 | [AI Risk Register](02-AI-Risk-Register.md) | 9 risk families (incl. application control risks) → banking example → control → audit test | Building a risk-and-control matrix |
| 03 | [Malaysian Landscape](03-Malaysian-Landscape.md) | What is regulation vs guidance vs voluntary standard, and the baseline to audit against | Setting audit criteria |
| 04 | [Audit Methodology](04-Audit-Methodology.md) | 6-phase methodology + practical walkthrough, inventory, risk rating, sampling, embedding AI in the application audit plan (Step 5) | Planning an engagement |
| 05 | [Audit Domains & IT Audit Linkage](05-Audit-Domains-and-IT-Audit-Linkage.md) | 11 consolidated audit domains; how they extend existing IT general controls (§8.2) and application controls (§8.4) | Building the audit programme |
| 06 | [Sample Audit Tests](06-Sample-Audit-Tests.md) | 14 detailed test cards (objective→risk→control→evidence→procedure→finding) | Fieldwork |
| 07 | [Specialist Reliance](07-Specialist-Reliance.md) | Where you stop and a specialist starts | Scoping and resourcing |
| 08 | [Presentation Deck](08-Presentation-Deck.md) | 13 slides, ready-to-copy content + speaker notes (Slide 11: application audit lens + RMiT go-live gate) | Presenting to CIA / application audit head / senior management |
| — | **[Rendered deck (web page)](https://claude.ai/code/artifact/a4d3f107-34f2-49cf-9552-ec999d2c0714)** | The same deck, laid out, with a Presenter / Slides-only toggle | Rehearsing or sharing the deck |
| 09 | [Knowledge Review](09-Knowledge-Review.md) | 36 questions with model answers (Q31–36: application audit role) | Self-testing, interviews, team training |
| 10 | [Transferable Skills](10-Transferable-Skills.md) | How cybersecurity audit experience maps across, plus application audit skills for this role (§10.7) | Personal development planning |
| 11 | [Cheat Sheet](11-Cheat-Sheet.md) | One-page revision sheet | Before a meeting or exam |
| 12 | [Critical Review](12-Critical-Review.md) | Head of IT Audit challenging this methodology, plus a Head of Application Systems Audit addendum | Before you commit to the approach |
| 13 | [Application Systems Audit Lens](13-Application-Systems-Audit-Lens.md) | AI as an application: input / processing / output / interface / standing-data controls, RMiT S 17.1 + Appendix 9 go-live gate, 7 application-level test cards, interview prep for the role | Interviewing for, or working in, application systems audit |

---

## The three sentences that matter most

1. **AI audit is not a new discipline — it is your existing discipline applied to a new class of asset.** The chain is unchanged: Requirement → Risk → Control → Evidence → Test → Finding → Recommendation.
2. **You audit whether appropriate validation happened; you do not personally perform statistical model validation.** Confusing these two is the single most common failure mode for new AI auditors.
3. **In Malaysia today, most AI-specific expectations are guidance or voluntary — BNM's Nov 2026 Feedback Statement confirmed no AI policy document is planned — but the *existing* mandatory requirements (RMiT, FSA s.134 secrecy, outsourcing, PDPA) already bite on AI systems, and RMiT names AI directly as emerging technology (S 17.1, Appendix 9).** Audit against what is enforceable first.

---

## Notation used throughout

- 🔴 **MUST-KNOW** — core concept; you will be asked about this
- 🟡 **NICE-TO-KNOW** — useful context; not required to run an audit
- ⚖️ **MANDATORY** — enforceable regulatory requirement
- 📘 **GUIDANCE / DISCUSSION** — regulator-issued but not binding
- 🏛️ **INDUSTRY FRAMEWORK** — issued by an industry body
- 📗 **VOLUNTARY STANDARD** — international standard, adopt by choice

---

## Source discipline

Regulatory positions in this pack were verified against primary sources in September 2026 and refreshed on 3 December 2026. Where a status may have moved, the file says so explicitly. **Before issuing any audit report, re-verify the version and effective date of every policy document you cite** — BNM reissued RMiT on 25 September 2026 (less than a year after the November 2025 revision), the JPDP guidelines were issued on 30 April 2026, and the national AI Governance Bill is expected in Parliament by Q1 2027, so criteria in this space are moving quickly.

### What changed in the December 2026 refresh

| Development | Date | Effect on the pack |
|---|---|---|
| BNM **Feedback Statement** on AI in the financial sector | 19 Nov 2026 | Principles-based, proportionate; **no AI policy document**. Strengthens reliance on existing rules + industry frameworks |
| **RMiT reissued** (BNM/RH/PD 028-98) | 25 Sep 2026 | Adds NCII Code of Practice (Cyber Security Act 2024), stronger cyber and third-party rules. Emerging-tech provisions (S 17.1, Appendix 9) now used as an AI go-live gate — see 13 |
| **AI Governance Bill** consultation → Cabinet | Jul–Oct 2026 | Risk tiers, developer/deployer duties, AI incident reporting, Central AI Authority under AI Malaysia Bhd. Tabling by Q1 2027. Tier 3 only |
| AICB **AI Model Risk Management Framework** | Forthcoming | Named by BNM; future Tier 2 benchmark for validation and monitoring |
| SC Malaysia **MCCG review** consultation | Jul 2026 | Board oversight and disclosure of AI use for PLCs |
| New file **13** | Dec 2026 | Application systems audit lens for the *AI Governance and AI Risk Audit* role |
| Role framing across 01–12 | Dec 2026 | 01 §2.2 lifecycle as application lifecycle · 02 §9 application control risks · 04 Step 5 embedding AI in the application audit plan · 05 §8.4 application controls table · 06 links to A1–A7 · 08 new Slide 11 · 09 Section E · 10 §10.7 · 11 application lens box · 12 application audit head addendum |
