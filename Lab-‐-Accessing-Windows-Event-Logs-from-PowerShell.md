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

> 📸 **Deliverable-1**: Screenshot of Winlogon logs output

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
> 📸 **Deliverable-2**: Screenshot of modified script and result

---

## Step 9: Identify Failed Logon Attempts (Event ID 4625)
```powershell
Get-EventLog security -after (get-date).AddDays(-1) | where { $_.InstanceID -eq 4625 }
```
> 📸 **Deliverable-3**: Screenshot of failed logon attempts output

---

## Step 10: System Shutdown Logs
- Find logs with messages like **"The Event log service was stopped."**

```powershell
Get-EventLog system -after (get-date).AddDays(-1) | where { $_.EventID -eq 6006 }
```
> 📸 **Deliverable-4**: Screenshot of shutdown log command and results

---

## Bonus: Service Management

### List All Services
```powershell
Get-Service
```
> 📸 **Deliverable**: Screenshot + command output

### List Services Running Under Specific Account
```powershell
Get-WmiObject win32_service | where { $_.StartName -eq "NT AUTHORITY\NetworkService" }
```
> 📸 **Deliverable**: Screenshot + command output

### Restart a Service (Example: Windows Audio)
```powershell
Restart-Service -Name Audiosrv
```
> 📸 **Deliverable**: Screenshot + command output

### Check Status of Specific Service (Windows Update)
```powershell
Get-Service -Name wuauserv
```
> 📸 **Deliverable**: Screenshot + command output

### Change Startup Type to Manual
```powershell
Set-Service -Name wuauserv -StartupType Manual
```
> 📸 **Deliverable**: Screenshot + command output
