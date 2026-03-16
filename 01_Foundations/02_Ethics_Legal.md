# 02 - Ethics, Legal Framework & Responsible Investigation

See: [[INDEX|Back to Foundations]]

---

## Why Ethics Comes First

### The Dual-Use Problem

The same OSINT technique has two faces:

| **Legitimate Use** | **Malicious Use** |
|---|---|
| Finding missing person via social media | Stalking an individual |
| Security testing of company infrastructure | Unauthorized corporate espionage |
| Journalist verification of war crimes | Doxxing activist |
| Academic research on conspiracy theories | Coordinating harassment campaigns |

**The only difference:** Authorization and intent.

---

## Legal Responsibility Framework

### Three Questions Before ANY Investigation

1. **Do I have authorization?**
   - For investigation to proceed legally, you need written permission
   - Test on your own accounts first
   - Never investigate someone without consent unless legally authorized

2. **Is it legal in my jurisdiction?**
   - [[06_Legal_Framework/02_Bangladesh_DSA|Digital Security Act 2018 (Bangladesh)]]
   - [[06_Legal_Framework/03_CFAA|Computer Fraud & Abuse Act (USA)]]
   - [[06_Legal_Framework/04_GDPR|GDPR (European Union)]]
   - [[06_Legal_Framework/05_ECPA|ECPA (USA)]]

3. **Am I violating anyone's privacy?**
   - Personal data collection restrictions
   - Expectation of privacy considerations
   - Data retention and deletion obligations

### Real-World Scenarios

#### Scenario 1: Finding Missing Person ✅ LEGAL
**Situation**: Local police ask you to help find missing teenager
**Actions**:
- ✅ Search public social media
- ✅ Check geolocations from posts
- ✅ Contact mutual friends
- ✅ Report findings to police
**Legal Basis**: Authorized, consent obtained, minimal data retention

---

#### Scenario 2: Investigating Your Ex ❌ ILLEGAL
**Situation**: You want to monitor your ex-partner's movements
**Actions**:
- ❌ Stalking their social media constantly
- ❌ Using reverse image search on their photos
- ❌ Attempting to correlate their location
- ❌ Creating fake accounts to monitor them
**Legal Consequences**: Stalking laws, harassment charges, restraining order

---

#### Scenario 3: Competitor Intelligence (Gray Zone) ⚠️ JURISDICTION-DEPENDENT
**Situation**: You want to research competitor's business strategy
**Actions**:
- ✅ Review public financial disclosures
- ✅ Monitor their blog and press releases
- ✅ Analyze LinkedIn profiles of employees
- ✅ Review domain registration records
- ❌ Scrape their website systematically
- ❌ Extract customer database
**Legal Basis**: Varies by country and nature of data

**Bangladesh**: Likely legal (public data only)  
**EU**: Requires GDPR compliance if EU citizens' data involved  
**USA**: Varies (Computer Fraud and Abuse Act may apply if scraping violates ToS)

---

#### Scenario 4: Authorized Security Testing ✅ LEGAL
**Situation**: Company hires you for red team exercise
**Actions**:
- ✅ Map their infrastructure using free tools
- ✅ Identify email formats using public records
- ✅ Test phishing on authorized list only
- ✅ Document all findings
- ✅ Report through responsible disclosure
**Legal Basis**: Written contract, explicit scope, authorized targets

---

## Key Legal Frameworks

### Bangladesh: Digital Security Act 2018 (DSA)
**Critical Sections**:
- Section 16: Unauthorized system access = 5 years prison
- Section 20: Identity fraud = 5 years prison  
- Section 24: Spreading false information = 1-3 years prison

**OSINT Implication**: Focus on publicly available data only. Avoid unauthorized access entirely.

See: [[06_Legal_Framework/02_Bangladesh_DSA|Full Digital Security Act]]

---

### USA: Computer Fraud and Abuse Act (CFAA)
**Critical Section**: 18 U.S.C. § 1030

Prohibits:
- Unauthorized access to protected computer
- Exceeding authorized access
- Damaging computer systems

**OSINT Implication**: Using public APIs within ToS is fine. Scraping may violate CFAA if it exceeds authorization.

See: [[06_Legal_Framework/03_CFAA|Full CFAA Reference]]

---

### EU: General Data Protection Regulation (GDPR)
**Critical Articles**:
- Article 6: Processing must be lawful, fair, transparent
- Article 5: Data must be minimized, accurate, secure
- Article 17: Right to erasure ("right to be forgotten")

**OSINT Implication**: Collecting EU resident data requires legal basis. Can't aggregate profiles without consent.

See: [[06_Legal_Framework/04_GDPR|Full GDPR Reference]]

---

### USA: Electronic Communications Privacy Act (ECPA)
**Three Titles**:
1. Wiretap Act - Real-time interception
2. Stored Communications Act - Accessing stored messages
3. Pen Register Act - Capturing metadata

**OSINT Implication**: Can't intercept email or communications. Can use publicly available data.

See: [[06_Legal_Framework/05_ECPA|Full ECPA Reference]]

---

## Responsible Disclosure Principles

### 1. Document Everything BEFORE Acting

**Good Practice**:
```
Investigation Log Entry:
Date: 2026-03-16
Time: 14:30 UTC
Target: @username_example
Sources: Instagram public profile
Data Collected: 10 posts, 2 geolocations
Authorization: Written permission from [entity]
Legal Basis: Public data collection under [jurisdiction law]
```

**Bad Practice**:
- No documentation
- Vague notes
- No timestamp
- No legal basis recorded

### 2. Verify Authorization In Writing

**Before Starting Investigation**:
- Get signed agreement
- Define scope clearly
- Set data retention period
- Clarify reporting method
- Establish end date

**Email Template**:
```
Subject: OSINT Investigation Scope - INV-2026-001

I understand I have been authorized to conduct OSINT investigation on the following:
- Target: [Specific identifier]
- Scope: [What is included]
- Duration: [Start - End date]
- Data Retention: [How long data kept]
- Reporting: [To whom and what format]

I confirm this investigation is for [stated purpose] and complies with [jurisdiction] laws.

Authorized by: [Name], [Title]
Date: [Date]
Signature: [Signature]
```

### 3. Minimize Data Collection

**Principle**: Collect only what you need

**Example**: 
- ❌ Download entire social media profile history
- ✅ Screenshot only relevant posts

**How**:
- Define "relevant" data at start
- Delete data after investigation ends
- Use data minimization techniques
- Architect minimum-viable dataset

### 4. Store Securely & Delete When Done

**Storage**:
- Encrypted file system
- Separate from personal data
- Access-controlled
- Backup only if necessary

**Deletion**:
- Set deletion date at project start
- Use secure deletion (not just delete key)
- Verify deletion with file recovery tool
- Document deletion

### 5. Report Through Proper Channels

**Vulnerability Found?**:
1. Never post publicly
2. Contact organization directly
3. Give them 90 days to fix
4. Report to authorities if they don't respond
5. Only then go public if needed

**Example**: [[08_Case_Studies/Case_INV_2024_0042|Case INV-2024-0042 Report Structure]]

### 6. Never Use Findings for Personal Gain

**Prohibited**:
- Blackmailing anyone
- Taking money for silence
- Selling findings to unauthorized parties
- Using information for personal advantage

**Allowed**:
- Reporting to intended recipient
- Publishing journalistically (with verification)
- Sharing with authorities
- Legitimate business use if authorized

---

## Mindset Principles

### 1️⃣ Patience Over Speed
- OSINT rewards methodical investigation
- Rushing leads to errors
- Wait for confirmation
- Let data marinate overnight

### 2️⃣ Document As You Go
- If it's not documented, it didn't happen
- Use timestamps
- Screenshot everything
- Archive sources

**Tools**:
- [[02_Technical_Setup/OSINT_Tools_List|Archive.today]] - Snapshot websites
- Obsidian - Document findings
- Screenshots - Timestamp proof
- Investigation journal - Chronological record

### 3️⃣ Question Everything
- Verify through 3+ independent sources
- Assume misinformation until confirmed
- Consider counter-narrative
- Check publication date

**Confirmation Process**:
```
Claim: John Smith works at XYZ Corporation

Source 1: LinkedIn profile says XYZ Corporation
Source 2: Instagram post from company event
Source 3: Company website employee directory
Source 4: Independent journalist article

Status: HIGH CONFIDENCE (4 sources)
```

### 4️⃣ Curiosity Without Obsession
- Investigate methodically
- Know when to stop
- Step away from intense investigations
- Return with fresh perspective

**When to Stop**:
- Investigation objective achieved
- No new sources available
- Evidence sufficiently corroborated
- Mental fatigue setting in

### 5️⃣ Compartmentalization
- Create separate investigative identity
- Keep personal life private
- Use different email, username
- Different VPN endpoints
- Don't mix research with personal browsing

**Operational Security (OPSEC)**:
```
Personal Life (Real Identity)
├─ Personal laptop (no VPN)
├─ Real email
└─ Personal social media

Investigative Identity
├─ OSINT VM
├─ Separate email (ProtonMail)
├─ Research accounts
└─ Investigation laptop
```

---

## Compartmentalization Checklist

- [ ] Created fresh email address for research
- [ ] Set up separate investigative laptop/VM
- [ ] Using VPN for all research activity
- [ ] Have different username for OSINT work
- [ ] Keep research separate from personal browsing
- [ ] Use different payment method (prepaid card)
- [ ] Don't link investigative accounts to real identity
- [ ] Clean browser history regularly
- [ ] Different phone number if possible (VOIP)

---

## Ethics Decision Tree

```
START → Is investigation authorized?
           ├─ YES → Is it legal in my jurisdiction?
           │         ├─ YES → Proceed with safeguards
           │         └─ NO → STOP - Illegal
           └─ NO → STOP - Unauthorized
```

---

## Red Flags: When NOT to Investigate

🚩 **STOP immediately if:**
- No written authorization
- For revenge/personal reasons
- Violates local laws
- Involves minors (complex legal issues)
- Could cause harm if discovered
- Violates terms of service knowingly
- No legitimate business/legal purpose

---

## Case Study: Ethics in Action

### Case: Missing Person Investigation (✅ Ethical)

**Scenario**: Local police ask help finding endangered teenager

**Ethical Approach**:
1. Got written authority from police
2. Only searched public data
3. Focused on safety, not private info
4. Deleted data after case resolved
5. Reported directly to police
6. Never disclosed publicly

**Result**: Safe return of person ✅

---

### Case: Stalking Investigation (❌ Unethical)

**Scenario**: User wants to monitor their ex-partner

**Why It's Wrong**:
1. No authorization
2. Violates stalking laws
3. Personal revenge motivation
4. Could cause psychological harm
5. No legitimate purpose
6. Violates privacy laws

**Result**: Legal liability, criminal charges ❌

---

## Your OSINT Oath

```
I will:
✓ Only investigate with authorization
✓ Know and follow the law
✓ Document everything
✓ Minimize data collection
✓ Delete data when done
✓ Report through proper channels
✓ Never use findings for personal gain
✓ Question my assumptions
✓ Respect privacy and dignity
✓ Be patient and methodical
```

---

## Resources

- [[06_Legal_Framework/INDEX|Full Legal Framework Section]]
- [[07_Methodology/INDEX|Methodology & Documentation]]
- [[02_Technical_Setup/OPSEC_Guide|OPSEC Checklist]]

## Tags
#ethics #legal #responsible-disclosure #authorization #privacy #mindset

## See Also
- [[03_Virtual_Machines|Chapter 3: Virtual Machines]]
- [[06_Legal_Framework/INDEX|Legal Framework Detail]]
- [[INDEX|Main Index]]

