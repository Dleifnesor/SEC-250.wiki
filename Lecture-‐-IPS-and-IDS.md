# Introduction
Intrusion Detection Systems (IDS) and Intrusion Prevention Systems (IPS) are used to detect and prevent cyber threats on a network. 

These systems are an essential part of the network security strategy and can help protect against various types of attacks, including malware, viruses, and unauthorized access attempts.

IDS and IPS are both types of intrusion detection systems that use different methods to detect and identify potential threats on a network. IDS detects and alerts on potential security incidents, while IPS actively blocks or drops the traffic before it reaches its destination.

### Types of IDS and IPS

There are two main types of IDS: host-based and network-based. Host-based IDS is installed on a single system to detect potential threats, while network-based IDS scans the entire network to provide comprehensive coverage.

IDS can be further classified into signature-based and anomaly-based detection methods. 

Signature-based methods use predefined patterns to identify known threats

Anomaly-based methods monitor system behavior for abnormal activity that could indicate a threat.

### Detection Methods in IDS
IDS uses various detection methods to identify potential threats on the network. These include:

Network traffic analysis: This method monitors network traffic and analyzes patterns to detect suspicious behavior.

File integrity monitoring: This method checks the integrity of system files and alerts on any changes that could indicate a threat.

Log analysis: This method analyzes log data from various sources, such as firewalls and application logs, to identify potential threats.

Malware detection: This method uses signature-based or anomaly-based methods to detect malware infections on the network.

## Advantages of IDS

IDS offers several advantages over traditional security measures:

Real-time monitoring: IDS can monitor network traffic in real-time, providing instant detection of potential threats.

Detection of unknown threats: IDS can detect unknown threats that may not have a predefined signature or pattern.

Resource-friendly: IDS is a resource-friendly solution compared to IPS, which requires significant resources and computing power.

Cost-effective: IDS is a cost-effective solution compared to other security measures, such as firewalls and intrusion prevention systems.

## Disadvantages of IDS

While IDS offers several advantages, it also has some disadvantages:

False positives: IDS may generate false positives, which can lead to unnecessary alerts and resource consumption.

Limited visibility: IDS may not have comprehensive visibility into the network, making it difficult to detect unknown threats.

Detection time: IDS detection time can be slower compared to other security measures, such as IPS.

Maintenance: IDS requires regular maintenance and updating to ensure accurate detection of new threats.

# How do we protect a network?

historically this was done with a closed network, meaning that access was restricted to whitelisted users

A more modern approach to securing these services is a VPN (Virtual Private Network)

A VPN is essentially a proxy with added encryption, where traffic is sent, and redirected to the intended service through the VPN server

![image](https://github.com/user-attachments/assets/2c97859b-f989-4593-bcf8-5e868530aca0)


***

VPNs establish a "virtual tunnel" that emulates a private network link over a public network. This allows secure data transmission between two parties or networks, mitigating the risks associated with public internet connections.

## Key Features of VPNs  
- **Secure Encryption:** Encrypts data before transmission, ensuring that intercepted data remains unreadable.
- **Tunneling:** Creates an isolated path for transmitting data securely.
- **Remote Access:** Enables employees to securely access company resources from remote locations.

## VPN Components  
A VPN consists of various components that work together to ensure secure communication.

| Component  | Description  | Example |
|------------|-------------|---------|
| **VPN Client** | Software installed on a remote device to enable secure VPN connections. | Cisco AnyConnect, NordVPN Client |
| **VPN Server** | Manages and authenticates incoming VPN connections. | OpenVPN, WireGuard |
| **Encryption Protocols** | Defines how data is encrypted and transmitted securely. | IPSec, SSL/TLS, OpenVPN |

### Encryption Protocols
Encryption protocols ensure that the data being transmitted remains private and tamper-proof. Common protocols include:
- **IPSec (Internet Protocol Security):** Encrypts and authenticates packets for secure IP communication.
- **SSL/TLS (Secure Sockets Layer/Transport Layer Security):** Used mainly for web-based VPNs, providing encryption over HTTPS.
- **OpenVPN:** An open-source VPN protocol that utilizes SSL/TLS encryption.

## VPN Types  
VPNs can be deployed in different configurations based on the organization's needs.

| Type               | Description  |
|--------------------|-------------|
| **Remote Access VPN** | Provides secure access for remote users to corporate resources. |
| **Site-to-Site VPN** | Connects multiple office locations over the internet, forming a unified network. |
| **Intranet-based VPN** | Links multiple sites of the same organization into a private network. |
| **Extranet-based VPN** | Allows different organizations to share resources securely over a VPN connection. |

### Remote Access VPN
A Remote Access VPN is designed for individual users who need secure access to a corporate network. Employees working remotely can use this VPN type to securely connect to internal systems, as if they were physically present in the office.

### Site-to-Site VPN
A Site-to-Site VPN connects two or more LANs across geographical locations, allowing seamless communication between them. It is commonly used by businesses with multiple branches that need to securely share resources.

## VPNs & Firewalls  
The integration of VPNs and firewalls provides a robust security framework by ensuring that only authorized applications and users can access network resources.

| Security Measure | Function  |
|-----------------|-----------|
| **Firewall** | Filters incoming and outgoing network traffic based on security rules. |
| **VPN** | Encrypts and secures data transmission over public and private networks. |
| **Combined Deployment** | Some devices integrate both VPN and firewall features for enhanced security. |

### How VPNs and Firewalls Work Together
1. **Initial Security Check (Firewall):** The firewall inspects and filters incoming network traffic before it reaches the VPN.
2. **Secure Transmission (VPN):** Once cleared, data is encrypted and transmitted securely through the VPN tunnel.
3. **Deployment Considerations:** VPNs are usually deployed behind firewalls for better control and security.

## VPN Deployment Considerations  
Organizations must decide how to deploy VPNs based on security needs, network infrastructure, and scalability.

| Deployment Model | Description  |
|-----------------|-------------|
| **Separate Deployment** | VPN and firewalls operate as independent components. |
| **Integrated Solutions** | Firewalls and VPN capabilities combined into a single device. |
| **Cloud-based VPNs** | VPN services hosted in the cloud for scalable remote access. |
