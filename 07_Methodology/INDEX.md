# 07 - Methodology & Reporting

## Chapters in This Section

### [[01_OSINT_Workflow|Chapter 1: OSINT Workflow & Methodology]]
- Investigation phases
- Pivot strategies
- Verification process
- Documentation standards

### [[02_Query_Optimization|Chapter 2: Advanced Query Optimization]]
- Database searches
- Search engine operators
- Filter techniques
- Automation strategies

### [[03_Documentation_Standards|Chapter 3: Documentation Standards]]
- Evidence gathering
- Screenshot best practices
- Chain of custody
- Archival methods

### [[04_Professional_Reporting|Chapter 4: Professional Reporting]]
- Report structure
- Evidence presentation
- Confidence scoring
- Action recommendations

### [[05_Ethics_in_Reporting|Chapter 5: Ethics in Reporting]]
- Responsible disclosure
- Privacy preservation
- Bias recognition
- Impact assessment

---

## Overview

**Core Principle**: Poor documentation = worthless investigation.

Even if you find the "right" answer, without proper methodology and documentation:
- ❌ Findings inadmissible in court
- ❌ Can't be replicated by others
- ❌ Creates legal liability
- ❌ Appears unprofessional

---

## The Universal OSINT Methodology

```
┌─────────────────────────────────────────────────────────┐
│ Phase 1: Define Objective                               │
│         "What exactly am I looking for?"                │
└──┬──────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Phase 2: Identify Known Information                     │
│         "What do I already know?"                       │
└──┬──────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Phase 3: Seed Your Search (Broad)                       │
│         "Where to start investigation?"                 │
└──┬──────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Phase 4: Collect Data (Many Sources)                    │
│         "Gather info from all available sources"        │
└──┬──────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Phase 5: Pivot & Expand (Smart)                         │
│         "Each finding → new search angle"               │
└──┬──────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Phase 6: Corroborate (Verify Multiple Sources)          │
│         "Confirm through independent sources (3+)"      │
└──┬──────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Phase 7: Document Everything                            │
│         "Screenshot, archive, timestamp, source"        │
└──┬──────────────────────────────────────────────────────┘
   │
   ▼
┌─────────────────────────────────────────────────────────┐
│ Phase 8: Report Findings                                │
│         "Clear, organized, evidence-backed report"      │
└─────────────────────────────────────────────────────────┘
```

---

## Investigation Journal Template

**Use this for EVERY investigation:**

```
INVESTIGATION JOURNAL
====================
Case Number: INV-2026-042
Date Started: 2026-03-16
Investigator: [Your Name]
Authorization: [Written permission on file]
Objective: Identify person behind @username

Timeline:
─────────

2026-03-16, 10:00 AM
Action: Searched "username" in Sherlock
Result: Found on 12 platforms
Evidence: screenshot_01.png
Status: Complete

2026-03-16, 10:30 AM  
Action: Reviewed Instagram profile @username
Result: Location tag = Chattogram
Evidence: screenshot_02.png
Status: Complete

2026-03-16, 11:00 AM
Action: Downloaded profile images
Result: 5 photos collected
Evidence: /images/profile_*.jpg
Status: Complete

2026-03-16, 14:00 PM
Action: Extracted EXIF from images
Result: GPS coords 22°19'6.96"N, 91°50'2.44"E
Evidence: EXIF_extraction.txt
Status: Complete

FINDINGS SO FAR:
─────────────────
- Location: Chattogram
- Phone: +88017XXXXXX
- Email: **@**.gmail.com
- Platforms: Instagram, Telegram, Facebook

CONFIDENCE: MEDIUM (3 sources corroborate location)

NEXT STEPS:
───────────
- Phone number reverse lookup
- Email verification via Holehe
- Domain WHOIS search
```

---

## Evidence Archival Best Practices

### Screenshot Checklist

When taking screenshot:
- [ ] **URL visible** in address bar
- [ ] **Timestamp visible** (browser or system)
- [ ] **Username/profile** clearly shown
- [ ] **Date taken** noted
- [ ] **Platform** identified
- [ ] **Full page** captured (scroll if needed)
- [ ] **Saved as**: `platform_username_date.png`

### Example Screenshot Naming

```
Evidence Folder Structure:
│
├── facebook_john_smith_2026_03_16.png
├── instagram_phantom_deals_20260316.png
├── telegram_username_20260316_140030.png
├── exif_location_confirm_20260316.txt
├── archive_capture_instagram_profile.html
│
└── README.txt
    Date Collected: 2026-03-16
    Investigation: INV-2026-042
    Total Items: 47
    All archived via: archive.today
```

### Archival via Archive.today

**Process**:
1. Copy URL of page/profile
2. Visit: https://archive.today/
3. Paste URL
4. Click "Save Page"
5. Get archive link
6. Document in investigation report

**Result**: Timestamped snapshot proving page existed on that date

---

## Confidence Scoring System

| Score | Criteria | Corroborating Sources |
|---|---|---|
| **HIGH** | Very strong evidence; little doubt | 3+ independent sources |
| **MEDIUM** | Likely correct; some concerns | 2 sources or strong single source |
| **LOW** | Possible but uncertain | Single source or limited evidence |
| **UNVERIFIED** | No corroboration | Claim without evidence |

### Example from Case INV-2024-0042

```
Finding: Location is Chattogram

Evidence Sources:
1. Instagram location tag "Chattogram Shopping Mall"
2. EXIF GPS: 22°19'6.96"N (maps to Chattogram)
3. Instagram bio comment: "Meet at mall 2-6 PM"
4. Telegram account profile mentions Chattogram

Corroborating Sources: 4
Confidence: HIGH
```

---

## Report Structure

### Professional Report Template

```
INVESTIGATION REPORT
====================

CASE NUMBER: INV-2026-042
INVESTIGATOR: [Name]
DATE: March 16, 2026
CLASSIFICATION: [CONFIDENTIAL/INTERNAL/PUBLIC]

EXECUTIVE SUMMARY
─────────────────
[2-3 sentences: What was investigated, what was found]

OBJECTIVES & SCOPE  
──────────────────
Primary Objective: Identify person behind @username
Secondary Objectives: Map related accounts
Scope: Passive OSINT only (no unauthorized access)

METHODOLOGY
───────────
Phase 1: Username search via Sherlock
Phase 2: Social media profile analysis  
Phase 3: Image metadata extraction
Phase 4: Contact information cross-reference
Phase 5: Evidence synthesis and verification

FINDINGS
────────

Finding 1: Location (HIGH Confidence)
Evidence: Instagram location tags, EXIF GPS, profile comments
Corroboration: 4 independent sources
Details: Located to Chattogram Shopping Mall area (22°19'N, 91°50'E)

Finding 2: Contact Phone (HIGH Confidence)
Evidence: Telegram profile, payment links, Truecaller lookup
Corroboration: 3 independent sources
Details: +88017XXXXXX (Grameenphone, Chattogram)

Finding 3: Email (HIGH Confidence)
Evidence: Platform profiles, Holehe verification
Corroboration: 2 sources
Details: fraud.seller.2025@gmail.com linked to 8+ platforms

LIMITATIONS
───────────
- Real legal name not identified
- No accomplices identified
- Financial transaction history not accessible
- Limited device details

RECOMMENDATIONS
───────────────
1. Share findings with law enforcement
2. Monitor accounts for continued activity
3. Coordinate with telecommunications provider if warrant obtained
4. Consider international coordination if victims in other countries

EVIDENCE ARCHIVE
────────────────
All evidence saved in: /Evidence/INV-2026-042/
├── Screenshots
├── EXIF Data
├── Archive.today snapshots  
└── Investigation Journal

INVESTIGATOR SIGNATURE: _________________ DATE: _______
REVIEWER SIGNATURE: _________________ DATE: _______
```

---

## Real Investigation Example

See [[08_Case_Studies/Case_INV_2024_0042|Case INV-2024-0042]] for complete example.

---

## Common Documentation Mistakes

❌ **Mistake 1**: No timestamps
- ❌ "Found profile with information"
- ✅ "Found Instagram profile @username on 2026-03-16 at 10:30 AM"

❌ **Mistake 2**: Lost evidence source
- ❌ "Email found somewhere online"
- ✅ "Email fraud.seller.2025@gmail.com identified in Telegram profile bio @phantom_deals_bd accessed 2026-03-16"

❌ **Mistake 3**: Mixing opinion with facts
- ❌ "Subject is probably in Dhaka because profile says so"
- ✅ "Profile states location as Dhaka; verified via EXIF GPS 23°47'N, 90°21'E"

❌ **Mistake 4**: Single source for major finding
- ❌ "Subject is John Smith" (from Facebook only)
- ✅ "Named 'John Smith' on Facebook, LinkedIn, and Telegram; corroborated via phone number"

---

## Responsible Disclosure Workflow

```
Finding Discovered
       ↓
Legal Review
  [Is it legal to report?]
       ↓
Organization Notification
  [Direct contact with organization]
  [Give them 90 days to fix]
       ↓
       ├─ Fixed? → Close case
       │
       └─ Not fixed? → 
              Escalation
              [Contact executives, board, regulators]
                  ↓
                  ├─ Fixed? → Close case  
                  │
                  └─ Not fixed? →
                         Media/Public Disclosure
                         [With full context and evidence]
```

---

## Tags
#methodology #documentation #reporting #evidence #chain-of-custody #professional

## See Also
- [[08_Case_Studies/Case_INV_2024_0042|Real Case Study Example]]
- [[01_Foundations/02_Ethics_Legal|Ethics & Legal]]
- [[06_Legal_Framework/INDEX|Legal Framework]]

