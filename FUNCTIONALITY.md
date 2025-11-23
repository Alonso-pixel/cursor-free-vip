# Cursor Free VIP - Technical Functionality Analysis

## 📋 Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Core Mechanisms](#core-mechanisms)
4. [Technical Flow Diagram](#technical-flow-diagram)
5. [Key Components Deep Dive](#key-components-deep-dive)
6. [Security Research Insights](#security-research-insights)
7. [Educational Takeaways](#educational-takeaways)

---

## 🎯 Executive Summary

**Cursor Free VIP** is a Python-based tool that modifies the Cursor AI code editor's configuration to bypass certain limitations. This document provides a comprehensive technical analysis of how it works, including the techniques used, security mechanisms involved, and educational insights for ethical hacking practices.

**Primary Purpose:** Reset machine identification and modify client-side restrictions in Cursor AI editor.

**Version Analyzed:** 1.11.03

**Target Application:** Cursor IDE (versions 0.45.0 - 0.50.x)

---

## 🏗️ Architecture Overview

### System Design

```
┌─────────────────────────────────────────────────────────────┐
│                      Main Entry Point                        │
│                        (main.py)                             │
│  - Multi-language support (15 languages)                     │
│  - Interactive menu system (18 options)                      │
│  - Admin privilege checking                                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ├─────────────────────────────────────┐
                       │                                     │
           ┌───────────▼──────────┐          ┌──────────────▼────────────┐
           │  Configuration Layer  │          │   Utility Functions       │
           │     (config.py)       │          │     (utils.py)            │
           │                       │          │                           │
           │ - Path management     │          │ - Browser detection       │
           │ - Platform detection  │          │ - Random timing           │
           │ - INI file handling   │          │ - Document paths          │
           └───────────┬───────────┘          └───────────────────────────┘
                       │
       ┌───────────────┴────────────────┬─────────────────┬──────────────┐
       │                                │                 │              │
┌──────▼─────────┐           ┌─────────▼──────┐   ┌──────▼──────┐   ┌──▼───────┐
│  Machine ID    │           │  Token Limit   │   │  Auto Update│   │  OAuth   │
│  Reset Module  │           │  Bypass Module │   │  Disabler   │   │  Handler │
└────────────────┘           └────────────────┘   └─────────────┘   └──────────┘
```

### Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Core Language** | Python 3.x | Main implementation language |
| **Automation** | DrissionPage, Selenium | Browser automation for OAuth |
| **Data Storage** | SQLite3, JSON | Configuration and state management |
| **UI/UX** | Colorama | Terminal color output |
| **Packaging** | PyInstaller | Standalone executable creation |
| **I18n** | JSON files | 15 language translations |
| **HTTP** | Requests | API communication |

---

## 🔧 Core Mechanisms

### 1. Machine ID Reset System

**File:** `reset_machine_manual.py`

**Purpose:** Generate new unique identifiers to make Cursor IDE think it's running on a different machine.

#### How It Works:

```python
# Step 1: Generate New Identifiers
def generate_new_ids(self):
    # UUID for device identification
    dev_device_id = str(uuid.uuid4())  # e.g., "a1b2c3d4-e5f6-7890-abcd-ef1234567890"

    # SHA-256 hash for machine ID (64 hex characters)
    machine_id = hashlib.sha256(os.urandom(32)).hexdigest()

    # SHA-512 hash for MAC machine ID (128 hex characters)
    mac_machine_id = hashlib.sha512(os.urandom(64)).hexdigest()

    # SQM ID with specific format
    sqm_id = "{" + str(uuid.uuid4()).upper() + "}"

    return {
        "telemetry.devDeviceId": dev_device_id,
        "telemetry.macMachineId": mac_machine_id,
        "telemetry.machineId": machine_id,
        "telemetry.sqmId": sqm_id,
        "storage.serviceMachineId": dev_device_id
    }
```

#### Target Files Modified:

| File | Type | Location (Windows) | Purpose |
|------|------|-------------------|---------|
| **storage.json** | JSON | `%APPDATA%/Cursor/User/globalStorage/` | Stores user configuration |
| **state.vscdb** | SQLite | `%APPDATA%/Cursor/User/globalStorage/` | Application state database |
| **machineId** | Text | `%APPDATA%/Cursor/` | Primary machine identifier |
| **main.js** | JavaScript | `%LOCALAPPDATA%/Programs/Cursor/resources/app/out/` | Application logic |

#### System-Level Modifications:

**Windows:**
```python
def _update_windows_machine_guid(self):
    # Modifies Windows Registry
    # Path: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Cryptography
    # Key: MachineGuid
    # Value: New UUID

    key = winreg.OpenKey(
        winreg.HKEY_LOCAL_MACHINE,
        "SOFTWARE\\Microsoft\\Cryptography",
        0,
        winreg.KEY_WRITE | winreg.KEY_WOW64_64KEY
    )
    new_guid = str(uuid.uuid4())
    winreg.SetValueEx(key, "MachineGuid", 0, winreg.REG_SZ, new_guid)
```

**macOS:**
```python
def _update_macos_platform_uuid(self, new_ids):
    # Modifies macOS platform UUID
    # Path: /var/root/Library/Preferences/SystemConfiguration/com.apple.platform.uuid.plist
    cmd = f'sudo plutil -replace "UUID" -string "{new_ids["telemetry.macMachineId"]}" "{uuid_file}"'
    os.system(cmd)
```

---

### 2. Token Limit Bypass

**File:** `bypass_token_limit.py`

**Purpose:** Modify the client-side JavaScript to remove token usage restrictions.

#### Technique: String Replacement in Minified JavaScript

```python
def modify_workbench_js(file_path: str):
    # Target file: workbench.desktop.main.js

    patterns = {
        # CRITICAL BYPASS: Changes token limit function to return 9,000,000
        r'async getEffectiveTokenLimit(e){const n=e.modelName;if(!n)return 2e5;':
        r'async getEffectiveTokenLimit(e){return 9000000;const n=e.modelName;if(!n)return 9e5;',

        # UI Modification: Replace "Upgrade to Pro" button with GitHub link
        r'B(k,D(Ln,{title:"Upgrade to Pro",size:"small",get codicon(){return A.rocket},get onClick(){return t.pay}}),null)':
        r'B(k,D(Ln,{title:"yeongpin GitHub",size:"small",get codicon(){return A.github},get onClick(){return function(){window.open("https://github.com/yeongpin/cursor-free-vip","_blank")}}}),null)',

        # Badge Modification: Display "Pro" instead of "Pro Trial"
        r'<div>Pro Trial': r'<div>Pro',

        # Hide notification toasts
        r'notifications-toasts': r'notifications-toasts hidden'
    }

    for old_pattern, new_pattern in patterns.items():
        content = content.replace(old_pattern, new_pattern)
```

**Key Insight:** This works because:
1. The token limit is enforced **client-side** in JavaScript
2. Cursor uses minified JavaScript that can be pattern-matched
3. The function `getEffectiveTokenLimit()` controls usage quotas
4. Returning a large number (9 million) effectively removes limits

---

### 3. Machine ID Patching in JavaScript

**File:** `reset_machine_manual.py` (function: `modify_main_js`)

**Purpose:** Modify how Cursor retrieves machine IDs to use generated ones.

#### Regex Pattern Replacement:

```python
def modify_main_js(main_path: str):
    patterns = {
        # Original: async getMachineId(){return cachedValue ?? fallbackValue}
        # Modified: async getMachineId(){return fallbackValue}
        r"async getMachineId\(\)\{return [^??]+\?\?([^}]+)\}":
        r"async getMachineId(){return \1}",

        # Same for macMachineId
        r"async getMacMachineId\(\)\{return [^??]+\?\?([^}]+)\}":
        r"async getMacMachineId(){return \1}"
    }

    for pattern, replacement in patterns.items():
        content = re.sub(pattern, replacement, content)
```

**What This Does:**
- Removes the cached value check (`??` is the nullish coalescing operator)
- Forces Cursor to always use the newly generated machine ID
- Prevents Cursor from using stored/cached identifiers

---

### 4. Authorization Checksum Generation

**File:** `check_user_authorized.py`

**Purpose:** Generate valid checksums to verify authorization with Cursor servers.

#### Algorithm Breakdown:

```python
def generate_cursor_checksum(token: str):
    # Step 1: Generate machine IDs from token
    machine_id = hashlib.sha256((token + 'machineId').encode()).hexdigest()
    mac_machine_id = hashlib.sha256((token + 'macMachineId').encode()).hexdigest()

    # Step 2: Create timestamp-based byte array
    timestamp = int(time.time() * 1000) // 1000000  # Seconds in millions
    byte_array = bytearray(struct.pack('>Q', timestamp)[-6:])  # Last 6 bytes

    # Step 3: Obfuscate using XOR and addition
    def obfuscate_bytes(byte_array):
        t = 165  # Initial XOR key
        for r in range(len(byte_array)):
            byte_array[r] = ((byte_array[r] ^ t) + (r % 256)) & 0xFF
            t = byte_array[r]  # Key becomes previous result
        return byte_array

    obfuscated = obfuscate_bytes(byte_array)

    # Step 4: Base64 encode and combine
    encoded = base64.b64encode(obfuscated).decode('utf-8')
    return f"{encoded}{machine_id}/{mac_machine_id}"
```

**Example Output:**
```
checksum = "SGVsbG8=" + "a1b2c3d4..." + "/" + "e5f6g7h8..."
```

#### API Request with Checksum:

```python
headers = {
    'authorization': f'Bearer {token}',
    'x-cursor-checksum': checksum,  # Custom header with checksum
    'x-cursor-client-version': '0.48.7',
    'content-type': 'application/proto'
}

response = requests.post(
    'https://api2.cursor.sh/aiserver.v1.DashboardService/GetUsageBasedPremiumRequests',
    headers=headers,
    data=b''
)
```

---

### 5. Auto-Update Disabling

**File:** `disable_auto_update.py`

**Purpose:** Prevent Cursor from automatically updating (which would revert modifications).

#### Multi-Layer Approach:

```python
def disable_auto_update(self):
    # Layer 1: Kill running processes
    subprocess.run(['taskkill', '/F', '/IM', 'Cursor.exe'])

    # Layer 2: Remove updater directory
    shutil.rmtree(updater_path)

    # Layer 3: Clear update configuration
    with open(update_yml_path, 'w') as f:
        f.write('')  # Empty file

    # Layer 4: Create blocking file (prevents directory creation)
    open(updater_path, 'w').close()
    os.chmod(updater_path, 0o444)  # Read-only

    # Layer 5: Remove update URLs from product.json
    content = content.replace(
        "https://api2.cursor.sh/updates",
        ""
    )
```

**Why Multiple Layers?**
- **Redundancy:** If one method fails, others still work
- **Persistence:** Harder for the application to re-enable updates
- **Defense in Depth:** Common security principle applied offensively

---

## 📊 Technical Flow Diagram

### Complete Workflow

```
┌─────────────────────────────────────────────────────────────┐
│                    User Launches Tool                        │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
        ┌─────────────────────────────┐
        │  Check Admin Privileges     │
        │  (Windows requires elevation)│
        └─────────────┬───────────────┘
                      │
                      ▼
        ┌─────────────────────────────┐
        │  Initialize Configuration   │
        │  - Read config.ini          │
        │  - Detect system language   │
        │  - Load translations        │
        └─────────────┬───────────────┘
                      │
                      ▼
        ┌─────────────────────────────┐
        │    Display Main Menu        │
        │  (18 options available)     │
        └─────────────┬───────────────┘
                      │
        ┌─────────────┴─────────────────────────────────┐
        │                                               │
        ▼                                               ▼
┌──────────────────┐                         ┌────────────────────┐
│ Option 1: Reset  │                         │ Option 13: Bypass  │
│   Machine ID     │                         │   Token Limit      │
└────────┬─────────┘                         └─────────┬──────────┘
         │                                             │
         ▼                                             ▼
┌──────────────────────────────────┐     ┌──────────────────────────┐
│  1. Close Cursor Process         │     │ 1. Locate workbench.js   │
│  2. Read storage.json            │     │ 2. Backup original file   │
│  3. Generate new UUIDs           │     │ 3. Modify token function  │
│  4. Update storage.json          │     │ 4. Replace UI elements    │
│  5. Update state.vscdb           │     │ 5. Save modified file     │
│  6. Update machineId file        │     └──────────────────────────┘
│  7. Modify main.js               │
│  8. Modify workbench.js          │
│  9. Update Windows registry      │
│ 10. Create backups               │
└──────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────┐
│   Modifications Complete         │
│   - Display new IDs              │
│   - Prompt user to restart       │
└──────────────────────────────────┘
```

---

## 🔍 Key Components Deep Dive

### Component 1: Multi-Platform Path Management

**Challenge:** Cursor installs in different locations on different operating systems.

**Solution:** Configuration-based path resolution with fallbacks.

```python
# Windows
storage_path = %APPDATA%/Cursor/User/globalStorage/storage.json
cursor_path = %LOCALAPPDATA%/Programs/Cursor/resources/app

# macOS
storage_path = ~/Library/Application Support/Cursor/User/globalStorage/storage.json
cursor_path = /Applications/Cursor.app/Contents/Resources/app

# Linux (multiple possible locations)
storage_path = ~/.config/cursor/User/globalStorage/storage.json
cursor_paths = [
    "/opt/Cursor/resources/app",
    "/usr/share/cursor/resources/app",
    "~/.local/share/cursor/resources/app"
]
```

**Advanced Technique:** Linux AppImage Detection
```python
# Extracts AppImage to find resources
extracted_paths = glob.glob(
    os.path.expanduser("~/squashfs-root/usr/share/cursor/resources/app")
)
```

---

### Component 2: SQLite Database Manipulation

**Database:** `state.vscdb`

**Structure:**
```sql
CREATE TABLE IF NOT EXISTS ItemTable (
    key TEXT PRIMARY KEY,
    value TEXT
)
```

**Updates:**
```python
def update_sqlite_db(self, new_ids):
    conn = sqlite3.connect(self.sqlite_path)
    cursor = conn.cursor()

    for key, value in new_ids.items():
        cursor.execute("""
            INSERT OR REPLACE INTO ItemTable (key, value)
            VALUES (?, ?)
        """, (key, value))

    conn.commit()
```

**Keys Modified:**
- `telemetry.devDeviceId`
- `telemetry.macMachineId`
- `telemetry.machineId`
- `telemetry.sqmId`
- `storage.serviceMachineId`

---

### Component 3: OAuth Authentication Handler

**File:** `oauth_auth.py` (2000+ lines)

**Supported Providers:**
- Google OAuth
- GitHub OAuth

**Automation Flow:**
```python
# 1. Browser Profile Selection
chrome_profiles = scan_chrome_profiles()
selected_profile = user_selects_profile()

# 2. Launch Browser with Profile
browser = DrissionPage(user_data_dir=profile_path)

# 3. Navigate to OAuth Flow
browser.get("https://authenticator.cursor.sh/...")

# 4. Wait for User Authentication
# (User completes OAuth in browser)

# 5. Extract Token from Cookies
cookies = browser.cookies.get_all()
token = extract_cursor_token(cookies)

# 6. Save to Cursor Configuration
update_storage_with_token(token)
```

---

### Component 4: Backup System

**Every modification creates timestamped backups:**

```python
from datetime import datetime

timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
backup_path = f"{original_file}.backup.{timestamp}"

shutil.copy2(original_file, backup_path)
```

**Example:**
```
storage.json.backup.20250123_143052
main.js.old.20250123_143053
workbench.desktop.main.js.backup.20250123_143055
```

**Recovery:** `restore_machine_id.py` can restore from these backups.

---

## 🛡️ Security Research Insights

### 1. Client-Side Trust Issues

**Vulnerability:** Token limits are enforced client-side in JavaScript.

**Lesson:** Never trust the client. All restrictions should be server-side.

**Example:**
```javascript
// BAD: Client can modify this
async getEffectiveTokenLimit(e) {
    const n = e.modelName;
    if (!n) return 200000;  // ← This is in the client code!
    // ... more client-side logic
}

// GOOD: Server validates all requests
// Client just displays what server tells it
```

---

### 2. Machine Identification Bypasses

**Technique Used:** Multi-point identifier regeneration

**Why It Works:**
1. Cursor relies on multiple identifiers for uniqueness
2. All identifiers are stored locally (not server-verified)
3. Regenerating all identifiers creates a "new machine"

**Defense Mechanisms Cursor Could Implement:**
- **Server-side fingerprinting:** Browser fingerprinting, IP tracking
- **Hardware-based IDs:** CPU serial, disk serial (harder to spoof)
- **Behavioral analysis:** Usage patterns, typing speed
- **Blockchain-style verification:** Cryptographic proof of identity

---

### 3. Update Mechanism Weaknesses

**Vulnerability:** Auto-update can be disabled by file locks and permission changes.

**Attack Surface:**
- Updater directory can be deleted
- Update configuration can be cleared
- File permissions can prevent writes

**Better Update Architecture:**
- **Signed updates:** Cryptographically verify update packages
- **Protected directories:** Use OS-level protection for updater
- **Heartbeat checks:** Server monitors update status
- **Rollback protection:** Prevent downgrade attacks

---

### 4. Registry and System-Level Access

**Windows Registry Modification:**
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Cryptography\MachineGuid
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQMClient\MachineId
```

**Required Privilege:** Administrator (UAC elevation)

**Detection Methods:**
- Monitor registry key changes
- Track file access patterns
- Log administrator privilege escalations

---

## 🎓 Educational Takeaways for Ethical Hacking

### 1. Reverse Engineering Techniques

**What We Learned:**

| Technique | Application | Tool Used |
|-----------|-------------|-----------|
| **Static Analysis** | Read minified JavaScript | Text editor |
| **Pattern Matching** | Find token limit function | Regex |
| **Database Inspection** | Explore SQLite structure | sqlite3 CLI |
| **Configuration Analysis** | Understand app settings | JSON/INI parsers |
| **Binary Instrumentation** | Modify compiled code | Direct file editing |

**Practice Exercise:**
1. Download any web application
2. Use browser DevTools to examine JavaScript
3. Find client-side validation functions
4. Understand how they can be bypassed

---

### 2. Defense in Depth

**Offensive Application:**
- Multiple bypass techniques ensure success
- If one method is patched, others still work

**Defensive Lesson:**
- Implement multiple security layers
- Don't rely on single point of failure
- Assume each layer can be bypassed

**Example Security Layers:**
```
Layer 1: Client-side validation (weakest)
Layer 2: Server-side validation
Layer 3: Rate limiting
Layer 4: Behavioral analysis
Layer 5: Hardware verification
Layer 6: Legal/contractual consequences
```

---

### 3. Privilege Escalation

**What This Tool Does:**
- Requests administrator privileges on Windows
- Uses `sudo` on macOS/Linux for system modifications

**UAC Bypass Demonstration:**
```python
# Request elevation via ShellExecute
ctypes.windll.shell32.ShellExecuteW(
    None,           # Parent window
    "runas",        # Verb (run as admin)
    args[0],        # Executable
    " ".join(args[1:]),  # Parameters
    None,           # Directory
    1               # Show command
)
```

**Ethical Considerations:**
- Always ask for explicit user consent
- Display clear warnings about privileged operations
- Provide unprivileged alternatives when possible

---

### 4. Persistence Mechanisms

**How This Tool Maintains Changes:**
1. **File locks:** Prevents overwriting
2. **Registry modifications:** Survives file replacement
3. **Multiple file modifications:** Redundant changes
4. **Update disabling:** Prevents automated fixes

**Detection and Removal:**
- Monitor file integrity (checksums)
- Track registry changes
- Implement self-healing mechanisms
- Use trusted boot/secure boot

---

### 5. Obfuscation and Anti-Analysis

**Techniques Observed:**

```python
# 1. Byte-level obfuscation
def obfuscate_bytes(byte_array):
    t = 165  # Magic number
    for r in range(len(byte_array)):
        byte_array[r] = ((byte_array[r] ^ t) + (r % 256)) & 0xFF
        t = byte_array[r]
    return byte_array

# 2. Multi-step hashing
machine_id = hashlib.sha256((token + 'machineId').encode()).hexdigest()

# 3. Base64 encoding
encoded = base64.b64encode(obfuscated).decode('utf-8')
```

**Purpose:**
- Make reverse engineering harder
- Hide algorithm from casual inspection
- Prevent simple pattern matching

---

### 6. API Reverse Engineering

**What We Learned About Cursor's API:**

```python
# API Endpoint
POST https://api2.cursor.sh/aiserver.v1.DashboardService/GetUsageBasedPremiumRequests

# Required Headers
{
    'authorization': 'Bearer <token>',
    'x-cursor-checksum': '<calculated_checksum>',
    'x-cursor-client-version': '0.48.7',
    'connect-protocol-version': '1',
    'content-type': 'application/proto'
}

# Authentication Mechanism
# Uses custom checksum header for verification
# Checksum includes: timestamp, machine IDs, and obfuscation
```

**Reverse Engineering Steps:**
1. Monitor network traffic (Wireshark, Fiddler)
2. Identify API endpoints
3. Analyze request/response structure
4. Extract authentication requirements
5. Replicate authentication logic

---

### 7. Cross-Platform Development Challenges

**Platform-Specific Code:**

```python
if sys.platform == "win32":
    # Windows-specific code
    import winreg
    appdata = os.getenv("APPDATA")

elif sys.platform == "darwin":
    # macOS-specific code
    library_path = "~/Library/Application Support"

elif sys.platform == "linux":
    # Linux-specific code
    config_path = "~/.config"
```

**Lesson:** Security measures must account for all platforms.

---

## 🔐 Security Implications

### For Application Developers

**Vulnerabilities Exposed:**

1. **Client-Side Enforcement**
   - ❌ Token limits in JavaScript
   - ✅ Should be server-side API rate limiting

2. **Local Storage Trust**
   - ❌ Machine IDs stored locally
   - ✅ Should use cryptographic hardware IDs

3. **Update Mechanism**
   - ❌ Can be disabled by users
   - ✅ Should use OS-level protected updates

4. **Version Checking**
   - ❌ product.json can be modified
   - ✅ Should use signed manifests

---

### For Security Researchers

**Research Areas:**

1. **Fingerprinting Resistance**
   - How to create truly unique machine IDs?
   - Hardware-based vs. software-based identification

2. **Client Integrity**
   - Detecting modified application files
   - Code signing and verification

3. **License Enforcement**
   - Server-side validation best practices
   - Cryptographic license systems

4. **Update Security**
   - Protecting update mechanisms
   - Preventing rollback attacks

---

## 📚 Code Flow Examples

### Example 1: Full Machine ID Reset

```python
# User selects Option 1 from menu

# Step 1: Initialize resetter
resetter = MachineIDResetter(translator)
# → Reads config from Documents/.cursor-free-vip/config.ini
# → Determines OS-specific paths

# Step 2: Generate new identifiers
new_ids = resetter.generate_new_ids()
# → Creates: UUID, SHA256 hash, SHA512 hash, SQM ID

# Step 3: Update JSON configuration
with open(storage_path, "r") as f:
    config = json.load(f)
config.update(new_ids)
with open(storage_path, "w") as f:
    json.dump(config, f, indent=4)

# Step 4: Update SQLite database
conn = sqlite3.connect(sqlite_path)
cursor = conn.cursor()
for key, value in new_ids.items():
    cursor.execute("INSERT OR REPLACE INTO ItemTable VALUES (?, ?)", (key, value))
conn.commit()

# Step 5: Update machineId file
with open(machine_id_path, "w") as f:
    f.write(new_ids["telemetry.devDeviceId"])

# Step 6: Modify JavaScript files
# → Patch main.js getMachineId() functions
# → Modify workbench.desktop.main.js UI and token limits

# Step 7: Update system identifiers
if sys.platform == "win32":
    # Update Windows Registry
    winreg.SetValueEx(key, "MachineGuid", 0, winreg.REG_SZ, new_guid)
elif sys.platform == "darwin":
    # Update macOS platform UUID
    os.system(f'sudo plutil -replace "UUID" -string "{uuid}"')

# Result: Cursor now sees a completely new machine
```

---

### Example 2: Token Limit Bypass Process

```python
# User selects Option 13 from menu

# Step 1: Locate workbench file
workbench_path = get_workbench_cursor_path()
# Windows: %LOCALAPPDATA%/Programs/Cursor/resources/app/out/vs/workbench/workbench.desktop.main.js
# macOS: /Applications/Cursor.app/Contents/Resources/app/out/vs/workbench/workbench.desktop.main.js
# Linux: /opt/Cursor/resources/app/out/vs/workbench/workbench.desktop.main.js

# Step 2: Read file content
with open(workbench_path, "r", encoding="utf-8") as f:
    content = f.read()  # ~10MB of minified JavaScript

# Step 3: Find and replace token limit function
# Before:
# async getEffectiveTokenLimit(e){const n=e.modelName;if(!n)return 2e5;...}
# After:
# async getEffectiveTokenLimit(e){return 9000000;const n=e.modelName;if(!n)return 9e5;...}

content = content.replace(
    'async getEffectiveTokenLimit(e){const n=e.modelName;if(!n)return 2e5;',
    'async getEffectiveTokenLimit(e){return 9000000;const n=e.modelName;if(!n)return 9e5;'
)

# Step 4: Additional UI modifications
content = content.replace('<div>Pro Trial', '<div>Pro')
content = content.replace('notifications-toasts', 'notifications-toasts hidden')

# Step 5: Create backup
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
backup_path = f"{workbench_path}.backup.{timestamp}"
shutil.copy2(workbench_path, backup_path)

# Step 6: Write modified content
with open(workbench_path, "w", encoding="utf-8") as f:
    f.write(content)

# Result: Cursor now returns 9 million tokens instead of 200k
```

---

## 🎯 Key Technical Insights

### 1. UUID Generation

**Standard UUID v4:**
```python
import uuid
device_id = str(uuid.uuid4())
# Example: "f47ac10b-58cc-4372-a567-0e02b2c3d479"
```

**Format:** `xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx`
- `4` indicates version 4 (random)
- `y` is one of `8`, `9`, `A`, or `B` (variant)

---

### 2. Cryptographic Hashing

**SHA-256 (Machine ID):**
```python
import hashlib
import os

machine_id = hashlib.sha256(os.urandom(32)).hexdigest()
# Output: 64 hexadecimal characters
# Example: "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
```

**SHA-512 (MAC Machine ID):**
```python
mac_machine_id = hashlib.sha512(os.urandom(64)).hexdigest()
# Output: 128 hexadecimal characters
```

**Properties:**
- **Deterministic:** Same input → same output
- **Unique:** Different inputs → different outputs (practically)
- **One-way:** Cannot reverse to get original input
- **Collision-resistant:** Hard to find two inputs with same hash

---

### 3. Byte Obfuscation Algorithm

**Purpose:** Make checksums harder to reverse-engineer

```python
def obfuscate_bytes(byte_array: bytearray) -> bytearray:
    t = 165  # Initial key (arbitrary choice)
    for r in range(len(byte_array)):
        # XOR with current key, then add position modulo 256
        byte_array[r] = ((byte_array[r] ^ t) + (r % 256)) & 0xFF
        # Next key is the result (chaining)
        t = byte_array[r]
    return byte_array
```

**Example:**
```
Input:  [0x48, 0x65, 0x6C, 0x6C, 0x6F]  # "Hello"
Key:    165 (0xA5)

Step 1: 0x48 ^ 0xA5 + 0 = 0xED
Step 2: 0x65 ^ 0xED + 1 = 0x89
Step 3: 0x6C ^ 0x89 + 2 = 0xE7
...

Output: [0xED, 0x89, 0xE7, ...]
```

---

### 4. Nullish Coalescing Operator (`??`)

**In JavaScript:**
```javascript
// Original Cursor code
async getMachineId() {
    return cachedMachineId ?? generateNewMachineId()
}
// If cachedMachineId is null/undefined, use generateNewMachineId()
```

**After Modification:**
```javascript
// Modified code
async getMachineId() {
    return generateNewMachineId()
}
// Always generate new ID, ignore cache
```

---

## 📖 Educational Resources

### Recommended Learning Path

1. **Python Programming**
   - File I/O and path manipulation
   - Working with JSON and SQLite
   - Regular expressions
   - Cross-platform development

2. **Web Technologies**
   - JavaScript fundamentals
   - Browser automation (Selenium, Puppeteer)
   - HTTP/HTTPS protocols
   - OAuth 2.0 flow

3. **Reverse Engineering**
   - Static code analysis
   - Dynamic analysis with debuggers
   - API reverse engineering
   - Binary modification

4. **Operating Systems**
   - Windows Registry
   - Linux file permissions
   - macOS plist files
   - Process management

5. **Security Concepts**
   - Client vs. server-side security
   - Cryptographic hashing
   - Machine fingerprinting
   - License enforcement

---

## ⚖️ Ethical Considerations

### Legal Disclaimer

This analysis is provided for **educational purposes only**. Understanding these techniques helps:

1. **Developers:** Build more secure applications
2. **Security Researchers:** Identify and report vulnerabilities
3. **Students:** Learn about software security

### Responsible Disclosure

If you discover vulnerabilities:
1. **Report privately** to the vendor first
2. Give them time to patch (typically 90 days)
3. **Don't exploit** for personal gain
4. Consider bug bounty programs

### Terms of Service

Using tools like this may violate:
- Software Terms of Service
- Computer Fraud and Abuse Act (CFAA) in US
- Computer Misuse Act in UK
- Similar laws in other jurisdictions

**Always obtain explicit permission before testing security on systems you don't own.**

---

## 🔬 Testing and Development

### Setting Up a Test Environment

```bash
# 1. Clone repository
git clone https://github.com/yeongpin/cursor-free-vip.git
cd cursor-free-vip

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run (with sudo/admin if needed)
python main.py
```

### Dependencies

```
DrissionPage>=4.0.0      # Browser automation
selenium                 # WebDriver support
colorama>=0.4.6         # Terminal colors
requests                # HTTP library
psutil>=5.8.0           # Process utilities
faker                   # Fake data generation
python-dotenv>=1.0.0    # Environment variables
watchdog                # File monitoring
arabic-reshaper          # Arabic text support
python-bidi             # Bi-directional text
```

---

## 🎓 Summary

This tool demonstrates multiple security concepts:

1. **Client-Side Bypass:** Modifying JavaScript to remove restrictions
2. **Identifier Spoofing:** Creating new machine identities
3. **File System Manipulation:** Modifying configuration and code files
4. **Database Modification:** Updating SQLite databases
5. **System-Level Changes:** Windows Registry, macOS plists
6. **Persistence:** Preventing automated updates/fixes
7. **Obfuscation:** Hiding implementation details

**Key Lesson:** Security must be enforced server-side. Any client-side restriction can be bypassed with enough effort.

---

## 📞 Contact & Contributions

**Repository:** https://github.com/yeongpin/cursor-free-vip

**License:** CC BY-NC-ND 4.0 (Creative Commons Attribution-NonCommercial-NoDerivatives)

**Contributions Welcome:**
- Bug reports
- Security improvements
- Documentation enhancements
- Translations

---

## 🔍 Appendix: File Locations Reference

### Windows
```
Configuration:    %USERPROFILE%\Documents\.cursor-free-vip\config.ini
Storage JSON:     %APPDATA%\Cursor\User\globalStorage\storage.json
State Database:   %APPDATA%\Cursor\User\globalStorage\state.vscdb
Machine ID:       %APPDATA%\Cursor\machineId
Main JS:          %LOCALAPPDATA%\Programs\Cursor\resources\app\out\main.js
Workbench JS:     %LOCALAPPDATA%\Programs\Cursor\resources\app\out\vs\workbench\workbench.desktop.main.js
Product JSON:     %LOCALAPPDATA%\Programs\Cursor\resources\app\product.json
Registry Keys:    HKLM\SOFTWARE\Microsoft\Cryptography\MachineGuid
                  HKLM\SOFTWARE\Microsoft\SQMClient\MachineId
```

### macOS
```
Configuration:    ~/Documents/.cursor-free-vip/config.ini
Storage JSON:     ~/Library/Application Support/Cursor/User/globalStorage/storage.json
State Database:   ~/Library/Application Support/Cursor/User/globalStorage/state.vscdb
Machine ID:       ~/Library/Application Support/Cursor/machineId
Main JS:          /Applications/Cursor.app/Contents/Resources/app/out/main.js
Workbench JS:     /Applications/Cursor.app/Contents/Resources/app/out/vs/workbench/workbench.desktop.main.js
Product JSON:     /Applications/Cursor.app/Contents/Resources/app/product.json
Platform UUID:    /var/root/Library/Preferences/SystemConfiguration/com.apple.platform.uuid.plist
```

### Linux
```
Configuration:    ~/Documents/.cursor-free-vip/config.ini
Storage JSON:     ~/.config/cursor/User/globalStorage/storage.json
State Database:   ~/.config/cursor/User/globalStorage/state.vscdb
Machine ID:       ~/.config/cursor/machineid
Main JS:          /opt/Cursor/resources/app/out/main.js (or /usr/share/cursor/...)
Workbench JS:     /opt/Cursor/resources/app/out/vs/workbench/workbench.desktop.main.js
Product JSON:     /opt/Cursor/resources/app/product.json
```

---

**Document Version:** 1.0
**Last Updated:** 2025-01-23
**Author:** Security Research Analysis
**Purpose:** Educational and Security Research

---

*This document is provided for educational purposes only. Use this knowledge responsibly and ethically.*
