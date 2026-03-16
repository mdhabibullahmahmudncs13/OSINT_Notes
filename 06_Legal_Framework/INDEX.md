# 06 - Legal Framework

## Chapters in This Section

### [[01_Legal_Overview|Chapter 1: Legal Framework Overview]]
- Why legal framework matters
- Jurisdiction differences
- Authorization requirements

### [[02_Bangladesh_DSA|Chapter 2: Digital Security Act 2018 (Bangladesh)]]
- Full text analysis
- Key sections for OSINT
- Penalties and implications

### [[03_CFAA|Chapter 3: Computer Fraud & Abuse Act (USA)]]
- Federal framework
- OSINT implications
- Case law examples

### [[04_GDPR|Chapter 4: GDPR (European Union)]]
- Data protection rights
- OSINT restrictions
- Compliance obligations

### [[05_ECPA|Chapter 5: Electronic Communications Privacy Act (USA)]]
- Wiretap laws
- Stored data access
- Communications metadata

### [[06_Comparative_Analysis|Chapter 6: Comparative Legal Analysis]]
- ECPA vs GDPR
- Jurisdiction conflicts
- Best practices

### [[07_Responsible_Disclosure|Chapter 7: Responsible Disclosure]]
- When to report findings
- How to report safely
- Legal protections

---

## Overview

**Most Important Concept**: Every jurisdiction has different laws. What's legal in Bangladesh may be illegal in EU. What's legal in USA may violate GDPR if EU citizens are involved.

**Your Responsibility**: Know your local laws BEFORE starting investigations.

---

## Three Questions Checklist

Before any investigation, ask:

1. ✅ **Am I authorized?** 
   - Written permission on file?
   - Scope clearly defined?
   - Time-limited engagement?

2. ✅ **Is it legal in my jurisdiction?**
   - Check your country laws
   - If international: Check all countries involved
   - If EU residents: GDPR applies regardless of your location

3. ✅ **Am I violating anyone's privacy?**
   - Using only public data?
   - Following platform ToS?
   - Not accessing private accounts?

If all three are YES → Proceed  
If any is NO or UNCERTAIN → Do not proceed

---

## Key Legal Concepts

### Unauthorized Access

**ILLEGAL** in virtually all jurisdictions:
- Guessing passwords
- Hacking into accounts
- Using stolen credentials
- Bypassing authentication

**LEGAL** in all jurisdictions:
- Viewing public posts
- Using platform APIs within ToS
- Downloading publicly available data

### Data Protection

**Your Obligation**:
- Store securely (encrypted)
- Access only by authorized users
- Delete when investigation ends
- Never sell or share

### Harassment vs. Investigation

**ILLEGAL**:
- Repeatedly contacting target
- Making threats
- Revealing private information to harm

**LEGAL**:
- One-time verification call
- Documenting public information
- Reporting through proper channels

---

## Investigation Before You Begin

### Create Checklist

```
Investigation Authorization
=====================================
Target: [Name/Username]
Date Started: [Date]
Legal Justification: [Why investigation is legal]

Authorization:
[ ] Written permission obtained
[ ] Scope defined in writing
[ ] End date specified
[ ] Authorized by [Name/Title]

Legal Framework Check:
[ ] Reviewed local laws (Bangladesh DSA 2018)
[ ] Checked CFAA implications
[ ] Checked GDPR implications (EU citizens involved?)
[ ] Registered with appropriate authority (if required)

Operational Security:
[ ] Compartimentalized investigation identity
[ ] Using VPN
[ ] Archiving all evidence
[ ] Documented methodology
[ ] Data retention period defined

Responsible Disclosure Plan:
[ ] Plan for reporting findings
[ ] Timeline for notification (usually 90 days)
[ ] Escalation path if organization unresponsive
[ ] Public disclosure policy

Investigator Signature: _________________
Date: _________________
```

---

## Jurisdiction-Specific Summary

### Bangladesh (Your Home Jurisdiction)

**Primary Law**: Digital Security Act 2018

**Key Risk**: Section 16 - Unauthorized unauthorized access = 5 years

**Your OSINT Limit**:
- ✅ Public social media
- ✅ Public records
- ✅ Published documents
- ❌ Hacking into systems
- ❌ Unauthorized access
- ❌ False information spreading

**Best Practice**: Minimize personal data collection. Focus on publicly available information.

---

### United States

**Primary Law**: Computer Fraud and Abuse Act (CFAA)

**Key Risk**: Exceeding authorized access = criminal liability

**Your OSINT Limit**:
- ✅ Public APIs within ToS
- ✅ Public databases
- ✅ Legally published records
- ❌ Scraping that violates ToS
- ❌ Accessing protected servers
- ❌ Circumventing security

**Case Law**: LinkedIn vs. Hirevue (company can't detect scraping)

---

### European Union

**Primary Law**: GDPR (General Data Protection Regulation)

**Key Risk**: Processing EU resident data = strict compliance required

**Your OSINT Limit**:
- ✅ Processing with legal basis (contract, consent, legitimate interest)
- ✅ Transparent processing
- ✅ Data minimization
- ❌ Large-scale data collection
- ❌ Aggregating profiles without consent
- ❌ Not honoring deletion requests

**How It Affects You**:
Even if you're in Bangladesh, if you gather data on EU citizens, GDPR applies to you.

---

## Real Scenario: Checking Legal Compliance

### Scenario: Investigating Fraud Suspect

**Target**: Unknown person operating @fraud_scheme_bd  
**Your Location**: Chattogram, Bangladesh  
**Targets Location**: Likely Bangladesh, possibly EU

**Legal Check**:

1. **Bangladesh DSA 2018**
   - Unauthorized access = illegal ✗
   - Public social media scraping = legal ✓
   - Conclusion: Can investigate public profiles only

2. **USA CFAA** (if target has US accounts)
   - If scraping violates platform ToS = illegal ✗
   - Manual data collection = legal ✓
   - Conclusion: Manual observation only

3. **GDPR** (if EU citizens are victims)
   - Collecting personal data of EU cybercrime victims = legal basis exists (crime prevention) ✓
   - Must protect their data = legal obligation ✓
   - Conclusion: Can investigate but must secure data

**Final Decision**: 
- ✅ Investigate public profiles
- ✅ Manually collect data
- ✅ Secure victim data
- ❌ Don't hack or scrape
- ❌ Don't aggregate large datasets
- ❌ Delete data after investigation

---

## Penalties Summary

| Jurisdiction | Violation | Penalty |
|---|---|---|
| **Bangladesh** | Unauthorized access | 5 years prison |
| **Bangladesh** | Identity fraud | 5 years prison |
| **USA (CFAA)** | Unauthorized access | 5-20 years federal prison |
| **USA (CFAA)** | Causing damage | $5,000+ fine |
| **EU (GDPR)** | Data protection violation | €20M or 4% revenue |
| **EU** | GDPR violation | Up to €10M or 2% revenue |

---

## When to Get Legal Advice

⚠️ **Contact lawyer if**:
- Investigation involves potential crime
- You're unsure about legal status
- Client asks anything suspicious
- You discover evidence of a crime
- Target threatens legal action
- Data involves minors
- Investigation crosses international borders

---

## Red Flags: When to Stop

🚩 **STOP immediately if**:
- You're asked to access private accounts
- You're asked to hack into systems
- You're given someone else's credentials
- Target is a minor
- Investigation lacks authorization
- It feels illegal or unethical
- Penalty for violation is significant

---

## Related Topics

Full details in:
- [[02_Bangladesh_DSA|Digital Security Act 2018]]
- [[03_CFAA|Computer Fraud and Abuse Act]]
- [[04_GDPR|GDPR Regulation]]
- [[05_ECPA|Electronic Communications Privacy Act]]

---

## Tags
#legal #framework #Bangladesh #USA #EU #GDPR #CFAA #Digital-Security-Act #laws #authorization

## See Also
- [[02_Ethics_Legal|Ethics Chapter]]
- [[07_Responsible_Disclosure|Responsible Disclosure]]
- [[01_Foundations/INDEX|Foundations]]

