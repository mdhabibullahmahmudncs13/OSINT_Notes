# 03 - Core OSINT Techniques

## Chapters in This Section

### [[01_Social_Media_OSINT|Chapter 1: Social Media Investigation]]
- Facebook, Twitter/X, Instagram, TikTok techniques
- Profile analysis
- Connection mapping
- Historical data

### [[02_People_Search|Chapter 2: Finding People]]
- People search engines
- Email reverse lookup
- Phone number intelligence
- Address correlation

### [[03_Email_Investigation|Chapter 3: Email Address Investigation]]
- Email enumeration
- Account discovery
- Domain analysis
- Breach lookup

### [[04_Username_Enumeration|Chapter 4: Username Enumeration]]
- Cross-platform search
- Username patterns
- Account linking
- Real examples

### [[05_Geospatial_OSINT|Chapter 5: Geospatial Intelligence]]
- Maps and location data
- Satellite imagery
- GPS EXIF data
- Location correlation

### [[06_Image_and_Document|Chapter 6: Image & Document Analysis]]
- Metadata extraction
- Reverse image search  
- Historical verification
- Document forensics

### [[07_Search_Strategies|Chapter 7: Advanced Search Strategies]]
- Google dorking
- Custom search operators
- Database queries
- Filtering techniques

---

## Overview

Core Techniques are the bread-and-butter of OSINT investigation. These methods form the foundation of all professional investigations.

**Key Principle**: Start broad, then narrow. Cast wide net with searches, then verify findings through multiple independent sources.

---

## Investigation Methodology

### Universal OSINT Workflow

```
1. Define Objective
   └─ What exactly am I looking for?

2. Identify Known Information  
   └─ Username, email, phone, name?

3. Seed Your Search
   └─ Start with username in Sherlock

4. Collect Data
   └─ Extract from social media, websites

5. Pivot & Expand
   └─ Each finding reveals new search terms

6. Corroborate
   └─ Verify through multiple independent sources

7. Document Everything
   └─ Screenshots with URLs and timestamps

8. Report Findings
   └─ Clear, organized report with evidence
```

---

## Real Case Study

**Scenario**: [[08_Case_Studies/Case_INV_2024_0042|Case INV-2024-0042]] - Find "phantom_deals_bd"

See full case study in [[08_Case_Studies/Case_INV_2024_0042|Case Studies Section]]

---

## Confidence Scoring

Always rate your findings:

| Level | Definition | Examples |
|---|---|---|
| **HIGH** | Corroborated by 3+ independent sources | Same person in LinkedIn + Instagram + Company website |
| **MEDIUM** | Corroborated by 2 sources | Email + LinkedIn profile match |
| **LOW** | Single source only | One mention in forum post |
| **UNVERIFIED** | No corroboration | Claims from unreliable source |

---

## Common Challenges & Solutions

### Challenge 1: Privacy Settings
**Problem**: Target's profile is private  
**Solutions**:
- Check public posts (usually older)
- Use archive.today for cached versions
- Look at friend lists (often public)
- Check Wayback Machine for historical access
- Search for target's comments on public profiles

### Challenge 2: Misinformation
**Problem**: False information mixed with real  
**Solutions**:
- Verify through 3+ independent sources
- Don't rely on single social media post
- Cross-check against official records
- Consider motivation for false info
- Use metadata to verify authenticity

### Challenge 3: Account Deletion
**Problem**: Profile deleted before you could investigate  
**Solutions**:
- Use Wayback Machine (archive.org)
- Check Archive.today for screenshots
- Search for cached versions
- Look for mentions by others
- Check Google cached pages

### Challenge 4: False Positives
**Problem**: Common name matching wrong person  
**Solutions**:
- Narrow search with additional details (location, age, etc.)
- Check profile creation date (matches timeline?)
- Verify connections (friends/followers known to target?)
- Look for consistent patterns
- Use metadata for verification

---

## Quick Reference Guide

### Social Media Searches by Platform

| Platform | Best For | Search Terms |
|---|---|---|
| **Facebook** | Real names, connections, location | Name + city |
| **Twitter/X** | Real-time info, opinions, events | @username, keywords, hashtags |
| **Instagram** | Photos, locations, interests | @username, location tags |
| **LinkedIn** | Employment, education, background | Name + company |
| **Reddit** | Interests, habits, real opinions | username search in /r/PII |
| **TikTok** | Interests, location, age indicators | username + sounds |

---

## Next Steps

1. Read [[01_Social_Media_OSINT|Social Media Chapter]] - Most important
2. Practice [[02_People_Search|People Search]] on yourself
3. Follow [[08_Case_Studies/Case_INV_2024_0042|Real Case Study]] step-by-step
4. Move to [[04_Advanced_Domains/INDEX|Advanced Domains]]

---

## Related Sections
- [[02_Technical_Setup/02_OSINT_Tools|OSINT Tools]]
- [[07_Methodology/INDEX|Methodology & Documentation]]
- [[08_Case_Studies/INDEX|Real Case Studies]]

---

## Tags
#osint-techniques #social-media #people-search #investigation-methodology #verification

