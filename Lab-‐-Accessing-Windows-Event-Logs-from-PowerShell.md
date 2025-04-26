# Accessing Windows Event Logs from PowerShell

## Objective
Use PowerShell to access, filter, and analyze Windows Event Logs, as well as manage system services.

---

## Step-by-Step Instructions

### Step 1: Launch Windows VM
- Start your Windows Virtual Machine (VM) environment for the lab exercises.

### Step 2: Open PowerShell ISE as Administrator
- Search **"PowerShell ISE"** in Start Menu.
- Right-click > **Run as administrator**.

### Step 3: Prepare for Scripting
- Click **New** to create a new script.

### Step 4: Set Execution Policy
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
```
- Confirm with **Yes to All**.

### Step 5: First Script – View Winlogon Events
```powershell
Get-EventLog system -source Microsoft-Windows-Winlogon
```
- **Save as**: `EventLogs.ps1`
- **InstanceID 7001** = User Logon
- **InstanceID 7002** = User Logoff

![image](https://github.com/user-attachments/assets/e9f06193-5e78-472f-8822-1ef2e979f7bd)


---

## Step 6: Trigger Logon Event
1. Sign out using Windows icon > Sign out.
2. Attempt an incorrect login, then retry correctly.

---

## Step 7: Filter Recent Logs (Last 1 Day)
```powershell
Get-EventLog system -source Microsoft-Windows-Winlogon -after (get-date).AddDays(-1)
```

### Step 8: Filter Logs from Last 20 Minutes
```powershell
Get-EventLog system -source Microsoft-Windows-Winlogon -after (get-date).AddMinutes(-20)
```
![image](https://github.com/user-attachments/assets/aceadf5c-111d-437c-8c54-d646a22c88b8)


---

## Step 9: Identify Failed Logon Attempts (Event ID 4625)
```powershell
Get-EventLog security -after (get-date).AddDays(-1) | where { $_.InstanceID -eq 4625 }
```
![image](https://github.com/user-attachments/assets/00f22d27-5b6f-41f5-bfab-7752a1e884ca)


---

## Step 10: System Shutdown Logs
- Find logs with messages like **"The Event log service was stopped."**

```powershell
Get-EventLog system -after (get-date).AddDays(-1) | where { $_.EventID -eq 6006 }
```
![image](https://github.com/user-attachments/assets/d2e7ddc4-f747-4fa1-ae06-32dfc88d7905)
---

## Bonus: Service Management

### List All Services
```powershell
Get-Service
```
![image](https://github.com/user-attachments/assets/5388d138-b3a1-4d27-9e6f-40f8ee7a1eca)


### List Services Running Under Specific Account
```powershell
Get-WmiObject win32_service | where { $_.StartName -eq "NT AUTHORITY\NetworkService" }
```
![image](https://github.com/user-attachments/assets/83d87bae-9406-44da-a10b-62e3b0cdbcea)

### Restart a Service (Example: Windows Audio)
```powershell
Restart-Service -Name Audiosrv
```
![image](https://github.com/user-attachments/assets/cd007a63-b775-4d0e-bfcd-690b419d307b)
### Check Status of Specific Service (Windows Update)
```powershell
Get-Service -Name wuauserv
```
![image](https://github.com/user-attachments/assets/4caad0ec-a557-4fc4-814f-5dacc06eb984)

### Change Startup Type to Manual
```powershell
Set-Service -Name wuauserv -StartupType Manual
```
![image](https://github.com/user-attachments/assets/55a71037-cfcc-4b44-af59-8de07e876a62)

