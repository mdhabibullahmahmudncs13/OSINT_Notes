# 01 - Linux Mastery for OSINT

See: [[INDEX|Back to Technical Setup]]

---

## Why Linux?

### For OSINT Work
- ✅ Open-source (can audit what tools do)
- ✅ Command-line powerful for automation
- ✅ Most security/hacking tools built for Linux
- ✅ Better for bulk scripting
- ✅ Lightweight (runs well in VMs)
- ✅ Free

---

## Essential Linux Commands for OSINT

### Navigation & Files

```bash
# Current directory
pwd

# List files
ls -la              # List all with details
ls -lh              # Human-readable size

# Change directory
cd Documents
cd ..               # Parent directory
cd ~                # Home directory

# Create/Remove
mkdir osint_data    # Create folder
rm file.txt         # Remove file
rm -r folder        # Remove folder recursively

# Copy/Move
cp file.txt file2.txt       # Copy
mv file.txt Documents/      # Move
```

### Searching & Filtering

```bash
# Find files
find . -name "*.txt"                    # Find all txt files
find . -type f -name "*fraud*"          # Find files with "fraud" in name

# Search file content
grep "keyword" file.txt                 # Find line containing keyword
grep -r "password" /DATA/               # Recursive search

# Count results
grep "email" data.csv | wc -l           # Count lines matching "email"

# Filter data
cat data.txt | grep "@" | sort | uniq   # Get unique emails
```

### Real OSINT Example

```bash
# Scenario: Download Twitter archive, extract usernames

# 1. Check what we have
ls -la twitter_archive/

# 2. Extract all text containing "username"
grep -i "username" twitter_archive/* > all_usernames.txt

# 3. Clean and sort unique usernames
cat all_usernames.txt | cut -d':' -f2 | sort | uniq > clean_usernames.txt

# 4. Count total
wc -l clean_usernames.txt

# 5. Show first 10
head -10 clean_usernames.txt
```

---

## Working with Data Files

### CSV/Tab-Separated Data

```bash
# Show first 10 rows
head -10 data.csv

# Show last 5 rows  
tail -5 data.csv

# Count total rows
wc -l data.csv

# Show specific column (cut)
# Extract 2nd column from comma-separated file
cut -d',' -f2 data.csv | head

# Get unique values from a column
cut -d',' -f3 data.csv | sort | uniq
```

### Text Processing

```bash
# Remove duplicates (assuming file is already sorted)
sort data.txt | uniq > cleaned.txt

# Reverse sort (unique and sorted reverse)
sort -r data.txt | uniq

# Find and replace
sed 's/old_text/new_text/g' input.txt > output.txt

# Example: Remove "http://" from URL list
sed 's/http:\/\///g' urls.txt > urls_cleaned.txt
```

---

## Working with Archives & Compressed Files

```bash
# Extract ZIP file
unzip archive.zip

# Extract TAR file
tar -xf archive.tar

# Extract compressed TAR (gzip)
tar -xzf archive.tar.gz

# Create compressed archive
tar -czf backup.tar.gz folder/

# List contents without extracting
unzip -l archive.zip | head
```

---

## Network & URL Tools

```bash
# Test if URL is alive
curl -I https://example.com

# Download file
wget https://example.com/file.zip

# Test DNS
nslookup example.com
dig example.com

# Check IP info
whois 8.8.8.8
ip addr show
```

---

## Text Editors for OSINT

### nano (Easiest for beginners)
```bash
nano investigation_log.txt

# Basic keys:
# Ctrl+O = Save
# Ctrl+X = Exit
# Ctrl+W = Search
```

### vim (Powerful but steep learning curve)
```bash
vim investigation_log.txt

# Type 'i' to insert
# Press Esc to exit insert mode
# Type ':wq' to save and quit
# Type ':q!' to exit without saving
```

**Recommendation**: Start with nano, learn vim later.

---

## Real OSINT Investigation Workflow

### Scenario: Analyzing 1000 usernames to find duplicates

```bash
#!/bin/bash
# Script: deduplicate_usernames.sh

echo "=== OSINT Username Deduplication ==="
echo "Reading from: instagram_users.txt"

# Step 1: Check file exists
if [ ! -f "instagram_users.txt" ]; then
    echo "ERROR: File not found"
    exit 1
fi

# Step 2: Count original
ORIGINAL=$(wc -l < instagram_users.txt)
echo "Original records: $ORIGINAL"

# Step 3: Remove duplicates (sort for efficiency)
sort instagram_users.txt | uniq > instagram_users_clean.txt

# Step 4: Count cleaned
CLEANED=$(wc -l < instagram_users_clean.txt)
echo "After dedup: $CLEANED"

# Step 5: Calculate duplicates
DUPS=$((ORIGINAL - CLEANED))
echo "Duplicates found: $DUPS"

# Step 6: Find most common username
echo ""
echo "=== Most Frequently Occurring Usernames ==="
sort instagram_users.txt | uniq -c | sort -rn | head -5

```

**Usage**:
```bash
chmod +x deduplicate_usernames.sh
./deduplicate_usernames.sh

# Output:
# === OSINT Username Deduplication ===
# Reading from: instagram_users.txt
# Original records: 1247
# After dedup: 1089
# Duplicates found: 158
# === Most Frequently Occurring Usernames ===
#    25 john_smith_2025
#    18 photographer.dev
#    12 travel.blogger
```

---

## Python for OSINT Automation

### Why Python?
- Simple syntax
- Great OSINT libraries (Requests, BeautifulSoup, Tweepy)
- Quick to learn
- Perfect for data processing

### Basic Python

```python
# Save as: osint_search.py

# 1. Read list of usernames
usernames = open('usernames.txt').readlines()
print(f"Loaded {len(usernames)} usernames")

# 2. Remove whitespace
usernames = [u.strip() for u in usernames]

# 3. Find matches to pattern
gmail_users = [u for u in usernames if 'gmail' in u]
print(f"Gmail accounts: {len(gmail_users)}")

# 4. Save results
with open('gmail_users.txt', 'w') as f:
    f.write('\n'.join(gmail_users))
```

**Run it**:
```bash
python3 osint_search.py
```

---

## OSINT-Specific Linux Tools

### Already Covered Separately:
- [[02_OSINT_Tools|OSINT Tools (Sherlock, Maltego, etc.)]]
- [[03_APIs_and_Scripting|APIs Section]]

### Quick Installs

```bash
# Update package manager
sudo apt update && sudo apt upgrade

# Install curl (download files)
sudo apt install curl

# Install wget (download files)
sudo apt install wget

# Install git (version control)
sudo apt install git

# Install Python3
sudo apt install python3 python3-pip

# Install common tools
sudo apt install vim nano htop
```

---

## File Permissions (Important for OSINT Work)

```bash
# Show permissions
ls -la file.txt
# Example output:
# -rw-r--r-- user group 1024 Mar 16 14:30 file.txt

# Permissions explained:
# -rw-r--r--
# - = regular file (d = directory)
# rw- = owner can read/write (not execute)
# r-- = group can read only
# r-- = others can read only

# Change permissions (make executable)
chmod +x script.sh

# Make file readable only by owner (secure for private data)
chmod 600 private_keys.txt

# Make folder only accessible by owner
chmod 700 secret_data/
```

---

## Real-World Practice: Finding Sensitive Data

### Scenario: Local file system OSINT

```bash
# Find all text files modified in last 7 days
find ~ -name "*.txt" -mtime -7

# Find all files larger than 100MB
find ~ -size +100M

# Find files with "password" in name
find ~ -name "*password*"

# Find hidden files (start with .)
find ~ -name ".*"

# Search for specific content across all files
grep -r "TODO:" ~/ 2>/dev/null
```

**Real Use Case**: Company security audit - find forgotten credentials in text files

---

## Important OPSEC with Linux

### Secure Deletion (Not Just Delete)

```bash
# Regular delete (can be recovered)
rm file.txt

# Secure delete (overwrite with random data)
sudo apt install secure-delete
shred -vfz -n 3 file.txt    # Overwrite 3 times then delete

# Or use wipe
sudo apt install wipe
wipe -r folder/
```

### Clear History

```bash
# Clear bash history
history -c
cat /dev/null > ~/.bash_history

# Use private mode
bash --nohistory    # This session won't be logged
```

---

## Troubleshooting Common Issues

### Permission Denied
```bash
# Problem: "Permission denied"
# Solution: Add sudo or change permissions
sudo command
chmod +x file.sh
```

### Command Not Found
```bash
# Problem: "command not found"
# Solution: Install it or check path
sudo apt install packagename
which command
```

### File Not Found
```bash
# Problem: "file not found"
# Solution: Check exact path
ls -la file.txt
pwd
find . -name file.txt
```

---

## Next Steps

1. **Practice**: Open terminal, navigate folders, create files
2. **Try**: Copy/paste examples above and run them
3. **Automate**: Write small scripts for data processing
4. **Integrate**: Use Linux in VM setup from [[01_Foundations/03_Virtual_Machines|VM Chapter]]
5. **Apply**: Use commands in [[03_Core_Techniques/INDEX|Core Techniques]]

---

## Learning Resources

- Linux manual: `man command` (example: `man ls`)
- Online tutorial: https://www.linuxcommandline.com/
- Practice: TryHackMe.com (free Linux labs)

---

## Tags
#linux #command-line #bash #scripting #data-processing #osint-tools

## See Also
- [[02_OSINT_Tools|OSINT Tools Chapter]]
- [[03_APIs_and_Scripting|APIs & Scripting]]
- [[04_OPSEC_Guide|OPSEC Guide]]

