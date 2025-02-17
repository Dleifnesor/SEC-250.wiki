# Network Security

## CH 9: InfoSec Handbook

### Introduction to Network Security
Network Security refers to the strategies, policies, and technologies designed to protect the integrity, confidentiality, and availability of networked systems and data.

#### Importance of Network Security:
- Protects sensitive data from unauthorized access
- Prevents cyberattacks and disruptions to services
- Ensures compliance with regulatory standards

**Example:** Implementing a firewall to monitor and control incoming and outgoing network traffic to prevent unauthorized access.

---

## Network Security Concepts

### Vulnerability
An inherent weakness in the network or network device. Examples include:
- Switches, routers, servers, security devices
- Protocols themselves

### Threat
A possible exploit of vulnerabilities or an attack on assets. Examples include:
- Data theft
- Unauthorized access/modification

### Attack
An unauthorized action intended to cause damage, hinder, or breach network security.

---

## Data States
The different forms data takes during its lifecycle in a network.

### Components:
- **Data in Transit:** Data moving across the network (e.g., emails, file transfers)
- **Data at Rest:** Data stored on devices (e.g., files on a server)
- **Data in Use:** Data being actively processed (e.g., an open document)

**Example:** Encrypting data in transit using HTTPS to protect information sent between a user and a website.

---

## Networking Components

### Networking Medium
Defines the physical or logical medium for communication.

### Networking Protocols
Rules that govern data transmission over a network.

**Examples:**
- **TCP/IP:** Core protocol for the internet, ensures data is sent and received correctly.
- **HTTP/HTTPS:** Used for web browsing; HTTPS is the secure version.
- **FTP:** File Transfer Protocol used for transferring files between systems.

**Example:** HTTPS secures web traffic, encrypting data between the user’s browser and the website.

---

## Network Security Threats and Vulnerabilities

### Common Network Vulnerabilities:
- **Weak Passwords:** Easily guessable or default passwords
- **Unpatched Software:** Outdated software with known security flaws
- **Open Ports:** Unnecessary open ports that can be exploited

**Example:** An attacker exploits an unpatched software vulnerability to gain unauthorized access.

### Network Threats:
- **Internal:** Mishaps, mistakes, or oversight leading to data exposure
- **External:** 
  - **Structured:** Cybercrime, nation-state actors
  - **Unstructured:** Individuals experimenting with hacking tools

---

## Common Network Attacks

### Reconnaissance (RECON)
Attackers gather intelligence on targets:
- Scan for open ports, services, and vulnerabilities
- Sniff network traffic (e.g., packet capture)

### Denial-of-Service (DoS) & Distributed Denial-of-Service (DDoS)
Attackers generate massive amounts of network traffic to make resources inaccessible.

**Example:** SYN Flood attack - an attacker sends numerous ‘junk’ SYN requests to consume network/system resources.

### Other Attacks:
- **Spoofing:** IP, ARP, MAC, DNS address manipulation
- **Tunneling:** Repackaging traffic to bypass security (e.g., using HTTP or SSH)
- **Session Hijacking:** Taking over a valid session between a user and server

---

## Preventative Measures

![image](https://github.com/user-attachments/assets/c0888689-95d0-4ee2-9d33-6ea2793b1773)


### Hardening Network Security
- Apply appropriate configurations and firmware updates
- Change default passwords and use strong ones
- Implement **Defense in Depth** tactics:
  - Firewalls
  - Network Segmentation
  - Subnets
  - PKI & Digital Certificates
  - VLANs
  - VPNs
  - Session Management & Timeouts
![image](https://github.com/user-attachments/assets/86b0034e-0a82-4728-ac5b-dca6889bca40)

### Security Awareness & Policies
- Create clear security policies
- Educate employees on best practices
- Use different usernames and passwords for different systems
- Ensure cookies, history, and offline content are cleared after sensitive transactions
- Avoid clicking on suspicious email links

**Reminder:** Admin accounts are prime targets for attacks!

---

This wiki provides an overview of **Network Security** concepts, vulnerabilities, threats, and mitigation strategies. Implementing strong security policies and technical measures can significantly reduce risks.
