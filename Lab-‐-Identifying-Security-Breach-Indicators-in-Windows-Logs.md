# Security Log Analysis Lab

## Objective
Learn to identify log entries in Windows Event Viewer that may indicate a security breach and create alerts for critical security events.

---

## Part 1: Security Log Analysis

### Step 1: Open the Security Log
1. Press `Windows + R`, type `eventvwr.msc`, and press Enter.
2. Navigate to: `Windows Logs > Security`

### Step 2: Understand Event IDs
| Event ID | Description |
|----------|-------------|
| 4625 | Account login failure – often indicates unauthorized access attempts. |
| 4648 | Logon with explicit credentials – may indicate privilege escalation or impersonation. |
| 4720 | A user account was created – watch for unauthorized account creation. |
| 1102 | Audit log cleared – could be an attempt to cover tracks. |

### Step 3: Locate Events
Use the **Filter Current Log** feature:
- Right-click on the Security log > **Filter Current Log**.
- In the filter box, input the following Event IDs: `4625, 4648, 4720, 1102`

### Step 4: Record Events
For each found event:
- Note the **Event ID**, **Date/Time**, **User Account**, and **Computer Name**.
- Take a **screenshot** showing the log details.
- **Upload screenshots on Canvas**.

### Step 5: Critical Log Analysis
Look for:
- Unusual login hours (e.g., 3 AM logins).
- Logins from multiple locations in short time frames.
- Rapid sequences of failed login attempts.

Document findings and take **screenshots**.

---

## Part 2: Create Alerts in Event Viewer

### Step 1: Create a Custom View
1. In Event Viewer, expand `Custom Views` > right-click > **Create Custom View**.
2. Set filter:
   - Logged: Any time
   - Event level: Critical, Error, Warning
   - By log: `Security`
   - By Event ID: `4625, 4648, 4720, 1102`
3. Name your view (e.g., `Critical Security Events`).
4. Take a **screenshot** of the Custom View settings and save it.

### Step 2: Setup Alerts
**Optional advanced task** – Attach a task to send an email:

1. Right-click a log entry > **Attach Task to This Event**.
2. Use Task Scheduler to:
   - Name your task.
   - Trigger: When the event occurs.
   - Action: Send an email (may require a script as the built-in email function is deprecated).
3. Document the process with **screenshots**.

---

