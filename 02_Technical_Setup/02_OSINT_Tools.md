# 02 - OSINT Tools & Installation

See: [[INDEX|Back to Technical Setup]]

---

## Complete OSINT Toolkit

This is your essential toolkit for conducting investigations. All tools listed are free or have free tiers.

---

## 🔷 Category 1: Username & Identity Search

### Sherlock
**Purpose**: Search username across 300+ websites
**Installation**:
```bash
git clone https://github.com/sherlock-project/sherlock.git
cd sherlock
pip3 install -r requirements.txt
python3 sherlock.py username
```

**Example Usage**:
```bash
python3 sherlock.py phantom_deals_bd
```

**Real Scenario**: [[08_Case_Studies/Case_INV_2024_0042|Case INV-2024-0042]] used Sherlock to find target across multiple platforms

---

### Maigret
**Purpose**: Advanced username search with correlation
**Installation**:
```bash
pip3 install maigret
maigret username
```

**Real Scenario**: Confirms findings from Sherlock with different sources

---

### WhatsMyName
**Purpose**: Web interface for username search
**Installation**: Online tool (no installation)
**URL**: whatsyourname.app

---

## 🔷 Category 2: Email Investigation

### Holehe
**Purpose**: Check if email exists on multiple platforms
**Installation**:
```bash
pip3 install holehe
holehe email@example.com
```

**Example**: Discover all accounts linked to target email

---

### Hunter.io
**Purpose**: Find email addresses from domain
**Installation**: Open account at hunter.io
**Use**: Search "company_domain" to find employee emails

**Real Scenario**: Researcher searches "xyzcompany.com" → Gets 50 employee emails → Cross-references with LinkedIn

---

### Have I Been Pwned (HIBP)
**Purpose**: Check if email in data breach
**URL**: haveibeenpwned.com
**Real Scenario**: Identifies if target's account compromised in past breaches

---

## 🔷 Category 3: Image & Metadata Analysis

### ExifTool
**Purpose**: Extract metadata from images
**Installation**:
```bash
sudo apt install exiftool
exiftool photo.jpg
```

**Example Output**:
```
GPS coordinates: 40.7128° N, 74.0060° W
Camera: iPhone 14 Pro
Date Taken: 2026-03-15 14:30:22
Software: Instagram
```

**Real Scenario**: [[08_Case_Studies/Case_INV_2024_0042|Case INV-2024-0042]] used EXIF to geolocate target to Chattogram

---

### Reverse Image Search
**Google**: https://www.google.com/imghp
**Yandex**: https://yandex.com/images/
**TinEye**: https://tineye.com/

**Real Usage**: Upload screenshot → Find original source → Use to verify authenticity

---

## 🔷 Category 4: Domain & Infrastructure

### WHOIS Lookup
**Web**: whois.com or domaintools.com
**Command line**:
```bash
whois example.com
```

**Output**: Registrant name, email, phone, registration date

**Real Scenario**: Domain registered by "John Smith" with phone "555-1234" → Cross-reference phone number

---

### Shodan
**Purpose**: Search for internet-connected devices
**URL**: shodan.io
**Installation**: Create free account

**Example Query**:
```
city:Chattogram country:BD
port:22
```

This finds servers in Chattogram, Bangladesh running SSH on port 22

**Real Scenario**: Find servers operated by company under investigation

---

### SecurityTrails
**Purpose**: DNS history, subdomains, linked domains
**URL**: securitytrails.com
**Installation**: Free account

**Real Scenario**: See all domains ever linked to IP address → Find related entities

---

### DNSDumpster
**Purpose**: DNS reconnaissance
**URL**: dnsdumpster.com
**Installation**: Online tool, no setup needed

**Output**: All subdomains (mail.example.com, ftp.example.com, etc.)

---

## 🔷 Category 5: Social Media Specific

### Twint
**Purpose**: Archive Twitter without API
**Installation**:
```bash
pip3 install twint
twint -u @username --since 2020-01-01
```

**Real Scenario**: Download all tweets from target account → Analyze for connections, locations, timeline

---

### InstagramOSINT
**Purpose**: Instagram profile analysis
**Installation**:
```bash
pip3 install instagrapi
```

**Real Scenario**: Analyze posted photos, tags, followers for investigation

---

### Facebook Investigation
**Method**: Manual + Archived pages
**Tool**: archive.today or Wayback Machine
**Real Scenario**: Screenshot important posts before account deleted

---

## 🔷 Category 6: Geolocation & Maps

### Google Maps
**Purpose**: Location verification, business info
**URL**: maps.google.com
**Real Scenario**: Verify business address → Check reviews → Screenshot proof

---

### Satellite Imagery
**Google Earth**: earth.google.com
**Bing Maps**: bing.com/maps
**Real Scenario**: See property from above → Check street view for physical markers

---

### Location Correlation
**Process**:
1. Extract geolocations from social media posts
2. Map on Google Maps
3. Look for patterns
4. Cross-reference with other OSINT

**Real Scenario**: [[08_Case_Studies/Case_INV_2024_0042|Case Study]] - 5 Instagram posts all geotagged to same shopping mall

---

## 🔷 Category 7: Data & Aggregation

### Maltego Community Edition
**Purpose**: Visual data correlation and aggregation
**Installation**: Download from maltego.com
**Free Tier**: Limited transforms but sufficient for beginners

**Real Scenario**: Create visual graph showing connections between:
- Email addresses
- Usernames
- Domains
- Phone numbers
- Locations

**Example Output**:
```
phantom_deals_bd → Email → Domain → IP → Hosting Server
                 → Phone → Telecom → Coordinates
```

---

### Spreadsheet Tools
**LibreOffice Calc**: Free alternative to Excel
**Function**: Organize and analyze collected data

**Example**:
```
Column A: Username
Column B: Found On (Platform)
Column C: Email
Column D: Phone
Column E: Geolocation
Column F: Confidence Level
```

---

## 🔷 Category 8: Archival & Verification

### Archive.today (also archive.is)
**Purpose**: Store snapshot of webpage
**Usage**: Archive.today/archive.php?url=targeturl

**Real Scenario**: Arrest warrant search result found today → Archive immediately → Proof it existed

---

### Wayback Machine
**URL**: web.archive.org
**Purpose**: Historical snapshots of websites

**Real Scenario**: See old version of company website from 2020 → Was different person listed as owner?

---

### Screenshot Tools
**Built-in**: Firefox has screenshot tool (right-click → Take screenshot)
**Better**: Flameshot (Linux)
```bash
sudo apt install flameshot
flameshot gui
```

**Good Practice**: Always include URL and timestamp in screenshot

---

## Installation Quick Reference

```bash
# Update system
sudo apt update && sudo apt upgrade

# Install tools
pip3 install sherlock
pip3 install maigret
pip3 install holehe
pip3 install twint
sudo apt install exiftool

# Create tools folder
mkdir ~/OSINT_Tools
cd ~/OSINT_Tools

# Clone repositories
git clone https://github.com/sherlock-project/sherlock.git
git clone https://github.com/smicallef/spiderfoot.git

# Test installation
python3 sherlock.py --help
```

---

## Real Investigation: Tools in Action

### Scenario: Finding "phantom_deals_bd"

**Step 1: Username Search**
```bash
python3 sherlock.py phantom_deals_bd
# Output: Found on Instagram, Telegram, Facebook, and Bikroy
```

**Step 2: Email from Those Accounts**  
```bash
# Manually visit each platform
# Extract email: fraud.seller.2025@gmail.com
# Verify exists: holehe fraud.seller.2025@gmail.com
```

**Step 3: Reverse Image Search**
```bash
# Visit Instagram profile
# Download profile picture
# Upload to yandex.com/images
# Found: Same image on "John Smith" Facebook from 2022
```

**Step 4: Image Metadata**
```bash
exiftool profile_picture.jpg
# GPS coordinates found (probably random from phone)
# Camera model: iPhone 12  
```

**Step 5: Phone Number**
```bash
# Extracts phone "+88017XXXXXXXX" from Telegram
# Cross-reference: Truecaller or Whitepages
# Location: Chattogram, Bangladesh
```

**Step 6: Aggregate in Maltego**
```
Visual connection created:
@phantom_deals_bd --link-to--> fraud.seller.2025@gmail.com
fraud.seller.2025@gmail.com --link-to--> +88017XXXXXXXX  
+88017XXXXXXXX --link-to--> Chattogram, BD
```

**Step 7: Documentation**
```bash
# Create report
# Save all screenshots
# Archive pages with Archive.today
# Document sources and confidence levels
```

**Result**: High-confidence identification of person behind alias

---

## Tool Selection Guide

| Investigation Type | Primary Tools | Secondary Tools |
|---|---|---|
| **Person Finding** | Sherlock, Maigret | WhatsMyName, Google |
| **Email Investigation** | Holehe, Hunter.io, HIBP | Gmail search tricks |
| **Image Analysis** | ExifTool, Reverse Search | Google Lens |
| **Domain/Infrastructure** | WHOIS, Shodan, SecurityTrails | DNS Dumpster |
| **Social Media** | Twint (Twitter), Manual (IG) | Archive.today |
| **Correlation** | Maltego, Spreadsheet | Graph/Mind Map |
| **Geolocation** | Google Maps, Satellite | Street View |
| **Data Aggregation** | LibreOffice, CSV tools | Database software |

---

## Next Steps

1. **Install VirtualBox** from [[01_Foundations/03_Virtual_Machines|VM Chapter]]
2. **Create Ubuntu VM**
3. **Install 3 tools**: Sherlock, ExifTool, Twint
4. **Test**: Search your own username/email
5. **Practice**: Follow [[08_Case_Studies/Case_INV_2024_0042|Real Case Study]]

---

## Advanced Tool Resources

**Tool Repositories**:
- Awesome OSINT: https://github.com/jivoi/awesome-osint
- WebBreacher Resources: https://github.com/WebBreacher/offensiveinterview

**Learning**:
- TryHackMe: https://tryhackme.com/
- HackTheBox: https://www.hackthebox.com/ (free tier)

---

## Tags
#tools #open-source #sherlock #maltego #exif #whoami #reverse-search

## See Also
- [[01_Linux_Mastery|Linux Commands]]
- [[03_APIs_and_Scripting|APIs & Scripting]]
- [[03_Core_Techniques/INDEX|Core Techniques]]

