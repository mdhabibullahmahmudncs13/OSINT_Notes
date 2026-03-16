# 01 - Social Media OSINT Investigation

See: [[INDEX|Back to Core Techniques]]

---

## Facebook Investigation

### Why Facebook?
- Links real name to profile
- Location data often public
- Friends list reveals connections
- Job history commonly shared
- Photos with EXIF data

### Search Strategies

**Basic Search**:
1. Go to facebook.com/search/
2. Enter name + city
3. Look for obvious matches

**Advanced**:
```
site:facebook.com "John Smith" Chattogram
```

### Profile Analysis

**What to Extract**:
- ✅ Full legal name
- ✅ Current employment
- ✅ Education history
- ✅ Relationship status
- ✅ Location/City
- ✅ Phone number (if visible)
- ✅ Email (if visible)
- ✅ Friends (connections)
- ✅ Groups joined
- ✅ Photos posted

**What to Avoid**:
- ❌ Sending friend requests (alerts target)
- ❌ Accessing private messages
- ❌ Creating fake accounts to spy

### Real Example: Case INV-2024-0042

**Finding**:
- Alias: @phantom_deals_bd
- Facebook Name: "Deals BD" (common name)
- Location: Chattogram
- Friends: 234 people
- Recent post: Operating from mall

**Analysis**:
1. Location matches investigation
2. Posts timing aligns with fraud reports
3. Comments suggest retail sales background
4. Image suggests young male, 25-35 years old

**Pivot**: Search friends for "John Smith" or other names (next step)

---

## Twitter/X Investigation

### Why Twitter?
- Real-time information
- Location tags common
- Retweets show network
- Tweet history extensive
- Less privacy-conscious than Facebook

### Search Operators

**Basic**:
```
@username
```

**Advanced**:
```
from:@username since:2025-01-01
@username has:geo
@username Chattogram
```

**Tools**:
- **Twint**: Download full archive without API
- **Twitter Advanced Search**: Twitter.com/search-advanced

### Tweet Analysis

**What to Look For**:
1. **Timing**: When does target post? (Sleep schedule = timezone)
2. **Language**: Typing style, grammar, languages spoken
3. **Interests**: Topics they retweet, hashtags used
4. **Connections**: Who they follow and who follows them
5. **Locations**: Geotagged tweets, place mentions
6. **Metadata**: Posted from iPhone/Android? Location embedded?

### Real Scenario

**Investigation**: Track online fraud group  
**Finding**: Tweets from @fraud_gang include:
- 2:30 AM posts (suggests IST timezone = Bangladesh/India)
- Tweets in Bangla and English
- References to "Dhaka Office"
- Follows payment processor accounts
- Photos from internet cafe

**Conclusion**: Group likely based in Bangladesh time zone

---

## Instagram Investigation

### Why Instagram?
- Geolocation data in captions
- EXIF data in photos
- Stories show real-time activity
- Hashtag usage reveals interests
- Location mentions common

### Investigation Methods

**Profile Analysis**:
1. Username (already in Sherlock search)
2. Bio (often contains location/contact)
3. Profile picture (reverse search it)
4. Follower count and followed accounts
5. Post frequency and timing

**Photo Analysis**:
1. Download all visible photos
2. Extract EXIF data (ExifTool)
3. Reverse image search each
4. Check geolocation tags
5. Look for landmarks

### Real Example

**Scenario**: Verify target's claimed residence

**Investigation**:
- Download 10 recent Instagram photos
- Check location tags
- Extract EXIF GPS data:
  - 6 photos: 22.3193° N, 91.8340° E (Central Chattogram)
  - 3 photos: 23.8103° N, 90.2564° E (Dhaka - fraud site location)
  - 1 photo: Oman (holiday)

**Conclusion**: Target primarily in Chattogram, occasional visits to Dhaka

---

## TikTok Investigation

### Why TikTok?
- Real-time video of actual location
- Less privacy-conscious creators
- Geolocation evident in backgrounds
- Audio timestamps
- Young demographic (easy indicator)

### Investigation Methods

1. Find username via Sherlock
2. Watch posted videos
3. Look for background clues:
   - Store signs (business location)
   - Traffic direction signage
   - Architecture/landmarks
   - People (connections)
4. Audio analysis (accent, language)
5. Upload frequency (when online?)

### Geolocation from Video

**Example Analysis**:
- Video shows "Welcome to [Mall Name]"
- Maps search: Chattogram malls
- Only matches XYZ Shopping Mall
- Video posted 3:45 PM Saturday
- Previous video from same location Saturday 2:00 PM
- **Conclusion**: Target works at this mall Saturdays

---

## LinkedIn Investigation

### Why LinkedIn?
- Employment history verified (some)
- Education history
- Location matches job
- Endorsements reveal skills
- Connections show professional network

### What to Search

1. **Name + Any Available Info**:
   - Name + company (past or present)
   - Name + university
   - Name + location

2. **Company Search**:
   - Search suspected employer
   - Look through employees
   - Check for target name

3. **Common Connections**:
   - If you have LinkedIn, search mutual contacts
   - They might know target
   - Connections reveal peer group

### Real Scenario

**Investigation**: Verify employment claim

**Finding**:
- Target claims: "Engineer at TechCorp Dhaka"
- LinkedIn search for "TechCorp Dhaka" employees
- Found similar name but different person
- Employment dates don't match
- **Conclusion**: Likely false claim or old profile

---

## Advanced: Cross-Platform Correlation

### Linking Accounts

**Process**:
1. Start with one confirmed username
2. Extract visible email/phone
3. Search email across all platforms
4. Search phone number
5. Create profile connections

### Real Example: Phantom Deals

**Starting Point**: @phantom_deals_bd

**Platform Search Results**:
| Platform | Found Username | Email Found | Phone Found |
|---|---|---|---|
| Instagram | phantom_deals_bd | - | 88017XXXXXX |
| Telegram | phantom_deals_bd | fraud@example.com | - |
| Facebook | Deals BD | - | - |
| WhatsApp | phantom_deals_bd | - | 88017XXXXXX |
| Bikroy.com | phantom_deals_bd | fraud.seller@gmail.com | - |

**Correlation Analysis**:
- Email appears on multiple platforms
- Phone number appears consistently
- Usernames similar/identical
- **Confidence**: HIGH - Same person across platforms

---

## Data Extraction Template

```
Target: @phantom_deals_bd
Investigation Date: 2026-03-16

FACEBOOK
├─ Account Found: "Deals BD"
├─ Friends: 234
├─ Location: Chattogram
├─ Employment: Self-employed (Electronics Sales)
└─ Recent Activity: Posted 2 hours ago

INSTAGRAM
├─ Followers: 1,247
├─ Posts: 89
├─ Bio: "Selling quality electronics at best prices"
├─ Location Tags:
│  ├─ Chattogram Mall (15 posts)
│  └─ City Center (3 posts)
└─ EXIF Data: GPS coordinates match Chattogram

TELEGRAM
├─ Username: phantom_deals_bd
├─ Phone: +88017XXXXXX
├─ Channel: 2,300 members
└─ Last Activity: 30 minutes ago

ANALYSIS
├─ Confidence Level: HIGH
├─ Multiple platforms linked
├─ Same phone number across platforms
├─ Location consistent
└─ Recommendation: Proceed to next phase
```

---

## Common Mistakes to Avoid

❌ **Mistake 1**: Alert target by friending them
- Solution: Observe only, never interact

❌ **Mistake 2**: Accept false information
- Solution: Verify across 3+ sources

❌ **Mistake 3**: Over-interpret data
- Solution: Document only facts, separate analysis

❌ **Mistake 4**: Ignore privacy settings
- Solution: Many platforms cache old public data

❌ **Mistake 5**: Violate platform ToS
- Solution: Stay within rules; don't scrape private data

---

## Tools for Social Media OSINT

| Tool | Purpose | Cost |
|---|---|---|
| **Sherlock** | Search username across platforms | Free |
| **Twint** | Download Twitter archive | Free |
| **Maigret** | Advanced username search | Free |
| **InstagrAPI** | Instagram automation | Free |
| **Facebook Graph API** | Programmatic search | Free tier |
| **Maltego** | Visual correlation | Free CE, paid advanced |

---

## Best Practices

✅ **DO**:
- Archive important posts/profiles
- Take screenshots with metadata
- Verify information multiple ways
- Document your process
- Stay within legal bounds

❌ **DON'T**:
- Contact targets
- Create deceptive accounts
- Violate platform ToS
- Share private data
- Make accusations without proof

---

## Next Steps

1. Practice on yourself: Find your own profiles
2. See how Sherlock finds you across platforms
3. Follow [[08_Case_Studies/Case_INV_2024_0042|Case Study INV-2024-0042]]
4. Learn [[02_People_Search|People Search techniques]]

---

## Tags
#facebook #twitter #instagram #tiktok #linkedin #social-media #correlation #geolocation

## See Also
- [[02_People_Search|People Search Chapter]]
- [[05_Geospatial_OSINT|Geospatial Intelligence]]
- [[02_OSINT_Tools|OSINT Tools]]

