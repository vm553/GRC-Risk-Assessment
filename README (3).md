## Cyber Risk Assessment for a Fictional Small Business

A cyber risk assessment for **Swan Valley Physio Clinic (Fictional), a physiotherapy clinic in Perth**. I described the business, identified its assets and threats, checked its security against the Essential Eight and NIST CSF 2.0, built a scored risk register, prioritised the risks and wrote a plain-English summary for the owner.

**Author:** Varshini Murali, cybersecurity student at Murdoch University

**This company is fictional.** I invented the scenario to practise GRC skills. No real business, client or employer information is used in this project.

### Problem

Small businesses hold valuable data but rarely have a security team. The owner of Swan Valley Physio Clinic wants to know what could go wrong, how serious it is and what to fix first, without needing technical language.

### Tools and Frameworks

| Tool or Framework | What I Used It For |
|------------------|-------------------|
| Essential Eight (ACSC) | Checking the business's gaps against eight security strategies and maturity levels |
| NIST Cybersecurity Framework 2.0 | Organising findings under Govern, Identify, Protect, Detect, Respond and Recover |
| Risk Register | Scoring each risk by likelihood × impact |
| Plain-English Management Summary | Explaining the results to a non-technical owner |

### Action

- Created a fictional scenario: Swan Valley Physio Clinic, a physiotherapy clinic with 15 staff across two locations.
- Listed the important assets and what happens if they are lost or leaked.
- Identified realistic threats such as phishing, ransomware and staff error.
- Assessed each Essential Eight strategy for current and target maturity.
- Mapped the findings to the six NIST CSF functions.
- Built a risk register with 10 risks, each scored from 1 to 25.
- Prioritised the risks and grouped actions into 30 day, 90 day and 6 month plans.
- Wrote a one-page management summary.

### Findings

### Top Risks

| Rank | Risk | Score | Rating |
|--------|--------|--------|--------|
| 1 | Multi-factor authentication is not enabled, increasing the risk of account compromise and data breaches. | 20 | Critical |
| 2 | Staff have limited cybersecurity awareness, increasing the risk of phishing attacks and credential theft. | 16 | High |
| 3 | Inconsistent software patching could result in malware infection and operational disruption. | 12 | Medium |

**Biggest Essential Eight Gaps:** Multi-factor authentication, application control and application patching.

**Biggest NIST CSF Gaps:** Govern and Respond, because there are no formal security policies and no documented incident response plan.

The full register is in risk-register.md.

### Recommendations

| Priority | Action | Effort | Who | When |
|----------|----------|----------|----------|----------|
| 1 | Enable multi-factor authentication for all staff accounts | Low | IT Contractor | 30 Days |
| 2 | Deliver cybersecurity awareness training to all staff | Medium | Practice Manager | 90 Days |
| 3 | Create an incident response plan and improve monitoring | High | Practice Manager & IT Contractor | 6 Months |

### Lessons Learned

- Cybersecurity risks should be prioritised according to both likelihood and business impact.
- Frameworks such as the Essential Eight and NIST CSF provide a structured way to assess security gaps.
- Simple controls such as multi-factor authentication and staff training can significantly reduce cyber risk.
- Risk assessments help businesses focus on the most important issues first instead of attempting to fix everything at once.

### Files

- report.pdf: the full risk assessment report
- scenario.md: the fictional company scenario
- risk-register.md: every risk with its score
- management-summary.pdf: the one-page summary for the owner
