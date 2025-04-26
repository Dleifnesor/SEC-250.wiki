# Security Log Analysis Lab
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
![image](https://github.com/user-attachments/assets/c977790d-38e7-4526-acf2-14d34b3f66ea)

- Right-click on the Security log > **Filter Current Log**.
- In the filter box, input the following Event IDs: `4625, 4648, 4720, 1102`

![image](https://github.com/user-attachments/assets/a42d8216-54b5-47c9-91ea-622f61d6bb48)

login failed:
![image](https://github.com/user-attachments/assets/1cb15e59-69e5-4a68-baf2-3525e4c13d92)

Logon with Explicit Credentials:
![image](https://github.com/user-attachments/assets/0fee61b4-334d-49c6-a4ad-ea323ef913f1)


### Step 5: Critical Log Analysis
Look for:
- Unusual login hours (e.g., 3 AM logins).
- Logins from multiple locations in short time frames.
- Rapid sequences of failed login attempts.

Late login time:
![image](https://github.com/user-attachments/assets/cb7a6678-0e1d-47f7-9dbc-e966b0deea21)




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

![image](https://github.com/user-attachments/assets/fa381af7-b3c1-4aeb-8c98-d063a3743835)

### Step 2: Setup Alerts
**Optional advanced task** – Attach a task to send an email:

1. Right-click a log entry > **Attach Task to This Event**.
![image](https://github.com/user-attachments/assets/1c1ce984-416b-4bd6-8c0e-cb66ad4cc743)

![image](https://github.com/user-attachments/assets/0374a69d-a7e0-44c7-a9e2-1ca7ef3fbbc9)

![image](https://github.com/user-attachments/assets/171eed33-fc0e-45e1-8988-b2760fb88d7d)

2. Use Task Scheduler to:
   - Name your task.
   - Trigger: When the event occurs.
   - Action: Send an email (may require a script as the built-in email function is deprecated).
![image](https://github.com/user-attachments/assets/83dc9531-dd76-4226-b8ea-00a9efdf17b9)

set email alert for event tag 4625 and 1102
---

