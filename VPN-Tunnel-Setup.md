# VPN Tunnel Setup Lab

## Objective
This lab guides students through setting up a VPN tunnel between two sites using Windows 11, enabling file sharing across the VPN. Students will learn to configure VPN connections, share files securely, and manage network settings.

---

## Requirements
- A host computer with VMware Workstation installed.
- Two Windows 11 virtual machines (VM01 and VM02) set up on the host computer.
- Administrative access on both VMs.
- [Download Windows 11 Enterprise Evaluation](https://info.microsoft.com/ww-landing-windows-11-enterprise.html)

---

## Lab Steps

### **Preliminary Step: Disable IPv6**
Ensure IPv6 is disabled on both VMs before proceeding.

---

## **Part 1: VPN Setup on VM01 (Server Side)**

### **Task 1: Setup Two VMs on the Same Computer**
- Ensure both VMs are installed and can communicate with each other.

### **Task 2: Turn Off Firewall on Both VMs**
1. Navigate to: `Control Panel > System and Security > Windows Defender Firewall > Turn Windows Defender Firewall on or off`.
2. Turn off the firewall for both VMs.
![image](https://github.com/user-attachments/assets/9aaea58e-9350-4042-b67d-9a4ac1328450)

### **Task 3: Verify Connectivity Between VMs**
1. On VM01, open Command Prompt and ping VM02 using its IP address.
2. Repeat from VM02 to VM01.
![image](https://github.com/user-attachments/assets/08b2dd01-160a-4a08-b129-ea7f38e76f28)

### **Task 4: Configure Incoming VPN Connection on VM01**
1. Navigate to: `Control Panel > Network and Internet > Network Connections`. Ensure only one NIC adapter is active.
2. Press `ALT > File > New Incoming Connection`.
3. Select an account for VPN authentication or create a new one.
4. Choose "Through the internet" and select **TCP/IPv4**.
5. A new connection will appear under Network Connections.
![image](https://github.com/user-attachments/assets/99b350ca-6ac1-4874-952a-014f42926585)

### **Task 5: Configure IP Address Range for VPN Clients**
1. Right-click the new VPN connection > `Properties > Networking tab > Internet Protocol Version 4 (TCP/IPv4) > Properties`.
2. Select **Specify IP addresses** and set a range (e.g., `192.168.176.200 - 192.168.176.210`).
![image](https://github.com/user-attachments/assets/9bc53197-868b-40a3-8689-2f8f2e552981)

---

## **Part 2: VPN Setup on VM02 (Client Side)**

### **Task 6: Create VPN Connection on VM02**
1. Navigate to: `Settings > Network & Internet > VPN > Add a VPN connection`.
2. Configure the details:
   - **Connection name:** `Yourname-VPN`
   - **Server name or address:** (IP of VM01)
   - **VPN type:** `Automatic`
   - **Sign-in info:** Credentials created in Task 4

### **Task 7: Connect to the VPN**
1. Navigate to: `Control Panel > Network and Internet > Network Connections`.
2. Verify the VPN connection is listed.
3. Right-click **Yourname-VPN** > `Connect`.
![image](https://github.com/user-attachments/assets/06b0c317-39c7-4ead-a0a2-344a6f218b70)

### **Before Testing the VPN Connection**
- Click `Start > Network Reset` on both VMs and restart them.

---

## **Part 3: Testing the VPN Connection and File Sharing**

### **Task 8: Verify VPN Connection on VM01**
- In **Network Connections**, the VPN connection should show as **connected**.

### **Task 9: Install and Configure IIS on VM01**
1. Navigate to: `Control Panel > Programs > Programs and Features > Turn Windows features on or off`.
2. Check **Internet Information Services (IIS)**.
3. Open IIS Manager (`inetmgr`) and verify the installation.
![image](https://github.com/user-attachments/assets/2352d9e8-b633-4da8-a745-26ff1d5e6de1)


### **Task 10: Configure IIS and Access Website from VM02**
1. In IIS Manager:
   - Select **Default Website**
   - Stop it
   - Open **Bindings** > Edit IP address to **VM01's VPN IP**
   - Start the website
2. From VM02, access the website using **VM01's VPN IP address**.

![image](https://github.com/user-attachments/assets/5c70d8d6-9496-4b9e-9c58-f206265c8e8b)
---