# 03 - Virtual Machines for OSINT

See: [[INDEX|Back to Foundations]]

---

## Why Virtual Machines Matter

### Security Isolation
A Virtual Machine (VM) is a simulated computer running inside your real computer. Think of it as a sandbox where anything you do can't affect your main system.

**Real Scenario**: You visit a suspicious website as part of OSINT investigation. In a VM, if malware infects the system, you simply delete the VM and start fresh. Your real computer stays clean.

---

## OSINT-Specific VM Benefits

### 1. Compartmentalization
- Keeps investigative work separate from personal use
- Different accounts, different browsers, different history
- If your investigative VM is compromised, personal data is safe

### 2. No Digital Traces
- Your real IP doesn't connect to investigated targets
- Your real email isn't in the web history
- investigative activity siloed from personal browsing

### 3. Rapid Reset
- If VM gets suspicious, delete and restore
- No need to format entire computer
- Cost-effective cleanup

### 4. Tool Testing
- Test scrapers, bots, automation safely
- If it breaks, revert to snapshot
- No risk to main system

### 5. Multiple Environments
- Windows VM for certain tools
- Linux VM for command-line tools
- macOS simulation if needed
- Each can be specialized

---

## Practical Example: The Safe Investigation

### Without VM (❌ Risky)
```
You → Your Real Computer → Visited Website
Result: Computer potentially infected, history embedded, 
personal data exposed
```

### With VM (✅ Safe)
```
You → VPN → VM (Isolated) → Visited Website
If infected: VM destroyed, reinstalled, all clean
Your real computer: Untouched
```

---

## VM Software Options

### Free Options
- **VirtualBox** (Windows, Mac, Linux) - Most popular for OSINT
- **Hyper-V** (Windows 10/11 Pro)
- **KVM** (Linux)

### Paid Options
- **VMware Fusion** (macOS) - Professional grade
- **Parallels Desktop** (macOS) - Better Mac integration
- **VMware Workstation Pro** (Windows/Linux)

**For OSINT**: VirtualBox is sufficient and free.

---

## Recommended OSINT VM Setup

### Host OS
- **LINUX** (Ubuntu/Debian) - Best for OSINT professionals
- **Windows 11** - Good if you need Windows-only tools
- **macOS** - Works but more limited for OSINT

### Guest OS (Inside VM)
- **Linux (Ubuntu 22.04 LTS)** - Primary OSINT environment
- **Windows 10/11** - For Windows-specific tools
- **Specialized distros**: Tails, Whonix (for privacy)

### Resources to Allocate
- **CPU**: 4-8 cores (minimum 2)
- **RAM**: 8-16GB for VM (minimum 4GB)
- **Storage**: 100GB SSD space per VM
- **Network**: Bridged to VPN connection

---

## Recommended OSINT Tools Inside VM

### Search & Collection
- [[03_Core_Techniques/Search_Queries|Custom Search Tools]]
- Sherlock (username search)
- Maigret (advanced username search)
- Google dorking

### Social Media
- Twint (Twitter archive)
- InstagramOSINT
- Facebook API tools

### Image/Metadata
- ExifTool (EXIF data extraction)
- Google Reverse Image Search
- Yandex Reverse Image Search

### Email/People Search
- Holehe (email validation)
- Hunter.io (email finder)
- Truecaller (phone search)

### Infrastructure
- WHOIS tools
- Shodan (IoT search)
- SecurityTrails (domain intelligence)
- DNSdumpster (DNS reconnaissance)

### Geolocation
- Google Maps
- Satellite imagery tools
- Geolocation by timestamp

### Aggregation/Correlation
- Maltego Community Edition (paid has more data sources)
- CSV analysis tools
- Database tools

See: [[02_Technical_Setup/OSINT_Tools_List|Complete Tools List]]

---

## VM Setup Checklist

- [ ] Install VirtualBox on host machine
- [ ] Download Ubuntu 22.04 LTS ISO
- [ ] Create new VM with 8GB RAM, 100GB disk
- [ ] Install Ubuntu inside VM
- [ ] Set up user account (investigative username)
- [ ] Install updates and security patches
- [ ] Install VPN client (ProtonVPN, Mullvad)
- [ ] Install Firefox + uBlock Origin
- [ ] Configure separate network from host
- [ ] Create snapshot of clean installation
- [ ] Install OSINT tools from [[02_Technical_Setup/OSINT_Tools_List|tools list]]
- [ ] Test basic investigation (find your own profile)
- [ ] Create another snapshot with tools installed

---

## Operating Safely in Your VM

### Before Starting Investigation
1. Start VM from clean snapshot
2. Connect VPN
3. Open investigation-specific browser profile
4. Clear cache frequently

### During Investigation  
5. Take screenshots with timestamp visible
6. Save findings to encrypted folder
7. Don't minimize VM (someone seeing screen)
8. Log all activities

### After Investigation
9. Export final report/evidence
10. Clear history and cache
11. Shutdown VM (don't save state)
12. Restore from clean snapshot for next use

---

## Real-World Scenario: Fraud Investigation VM

### Setup
- **VM Name**: FraudInv-001
- **OS**: Ubuntu 22.04
- **Tools**: Maltego CE, Sherlock, ExifTool, Shodan, WHOIS
- **Network**: VPN only, no direct internet
- **History**: Deleted after each case

### Workflow
```
Investigation Case: INV-2026-042
Day 1: Boot clean snapshot → Connect VPN → Open Sherlock → Search username
Day 2: Boot fresh → Connect VPN → Review findings → Reverse image search  
Day 3: Boot fresh → Connect VPN → Email verification → Document final report
After: Wipe VM, restore to snapshot
```

### Result
All investigation isolated, untraceable to your real identity, can be safely deleted if compromised.

---

## Important Notes

⚠️ **VM is NOT Complete OPSEC**
- VPN is still necessary
- Browser fingerprinting exists
- Metadata can leak
- Nothing is 100% safe

✅ **VM IS Excellent Defense**
- Isolates investigation from personal use
- Protects your main system
- Allows safe tool testing
- Enables rapid cleanup

See: [[02_Technical_Setup/OPSEC_Guide|Full OPSEC Guide]]

---

## Next Steps
1. Install VirtualBox
2. Create first VM with Ubuntu
3. Follow [[02_Technical_Setup/INDEX|Technical Setup Guide]]
4. Practice on your own accounts first
5. Move to [[08_Case_Studies/Case_INV_2024_0042|real case study example]]

---

## Tags
#virtual-machines #vm #security #compartmentalization #opsec #vbox

## See Also
- [[02_Technical_Setup/INDEX|Technical Setup]]
- [[02_Technical_Setup/OPSEC_Guide|OPSEC Guide]]
- [[02_Ethics_Legal|Ethics & Legal Chapter]]

