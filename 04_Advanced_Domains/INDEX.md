# 04 - Advanced OSINT Domains

## Chapters in This Section

### [[01_Virtual_Currencies|Chapter 1: Virtual Currencies & Blockchain Intelligence]]
- Bitcoin transaction tracking
- Wallet analysis
- Exchange investigations
- Blockchain forensics

### [[02_Data_Breaches|Chapter 2: Data Breach Investigation]]
- Breach detection
- Leaked database analysis
- Stealer logs
- Forensics implications

### [[03_Dark_Web|Chapter 3: Dark Web & Deep Web Intelligence]]
- Understanding dark web markets
- Tor network OSINT
- Platform forensics
- Anonymous communication analysis

### [[04_Ransomware|Chapter 4: Ransomware Intelligence]]
- Ransomware group tracking
- Victim identification
- Infrastructure mapping
- Payment pattern analysis

### [[05_Corporate_Intelligence|Chapter 5: Corporate & Business Intelligence]]
- Company OSINT
- Executive research
- Competitive analysis
- Supply chain intelligence

---

## Overview

Advanced OSINT domains require:
1. **Technical knowledge** - Understanding blockchain, databases, networks
2. **Specialized tools** - Beyond basic Sherlock/ExifTool
3. **Careful legal review** - These areas often have complex regulations
4. **Expert guidance** - Consider consulting professionals

Most investigations **do not require** advanced domains. Master fundamentals first ([[03_Core_Techniques/INDEX|Core Techniques]]).

---

## When to Use Advanced Domains

### Appropriate Cases
- ✅ Corporate security incidents
- ✅ Law enforcement investigations
- ✅ Financial fraud with blockchain component
- ✅ Ransomware attacks
- ✅ Data breach attribution

### NOT Appropriate For
- ❌ Personal investigations (privacy concerns)
- ❌ Revenge/harassment cases
- ❌ Without proper authorization
- ❌ Without legal review

---

## Advanced Tools Overview

| Domain | Primary Tools | Expertise Required |
|---|---|---|
| **Blockchain** | Chainalysis, TxStreet, Blockchair | Medium-High |
| **Data Breaches** | HIBP, Dehashed, LeakDB | Low-Medium |
| **Dark Web** | Tor Browser, Ahmia, DuckDuckGo | Medium |
| **Ransomware** | Ransomware tracker, Shodan | Medium |
| **Corporate** | SEC EDGAR, Bloomberg, D&B | Low |

---

## Real Scenario: Ransomware Attack Attribution

**Situation**: Company attacked; ransom payment demanded via Bitcoin

**Investigation Process**:
1. Extract Bitcoin wallet address from ransom note
2. Use Chainalysis to track transaction history
3. Map wallet relationships (clustering analysis)
4. Identify exchange deposit points
5. Correlate with ransomware group known patterns
6. Attribute to likely threat actor

**Result**: Identify ransomware group membership

**Legal Note**: Law enforcement would handle prosecution; your role is attribution support.

---

## Next Steps

1. Master [[03_Core_Techniques/INDEX|Core Techniques]] first
2. Review [[06_Legal_Framework/INDEX|Legal Framework]] carefully
3. Choose ONE advanced domain to learn
4. Start with [[01_Virtual_Currencies|Cryptocurrency Intelligence]] (most accessible)
5. Get proper authorization before practicing

---

## Related Topics
- [[03_Core_Techniques/INDEX|Core Techniques]]
- [[07_Methodology/INDEX|Methodology]]
- [[06_Legal_Framework/INDEX|Legal Framework]]
- [[08_Case_Studies/Case_INV_2024_0042|Case Studies]]

---

## Tags
#advanced-osint #blockchain #data-breaches #dark-web #ransomware #corporate-intelligence

