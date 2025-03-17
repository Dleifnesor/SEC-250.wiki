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

