# Secure Network Architecture with pfSense

## Project Overview

This project focused on the design, implementation, and security validation of a segmented network infrastructure using **pfSense** as the central firewall and network security gateway.

Developed in a virtualized laboratory environment, the architecture is divided into three security zones: **LAN, WAN, and DMZ**.

The main objective was to implement and test network segmentation, firewall policies, secure remote administration, VPN connectivity, intrusion detection, and protection mechanisms against common network attacks.

The project also involved performing controlled security assessments to evaluate the effectiveness of the implemented configurations.

## Academic Context

- **Institution:** Université Alioune Diop de Bambey (UADB)
- **Faculty:** UFR SATIC
- **Department:** Information and Communication Technologies
- **Program:** Licence 3 – Systems, Networks and Telecommunications
- **Academic Year:** 2023–2024
- **Project Type:** Academic Team Project
- **Team Members:** Mouhamadou Lamine COLY, Bocar NIASSE, Edouard MENDY
- **Supervisor:** Dr. Diouf

## Network Architecture

The virtualized network infrastructure consists of three distinct security zones:

| Network Zone | Purpose |
|---|---|
| **LAN** | Internal network for authorized users and devices. |
| **WAN** | External network simulating Internet connectivity and potential security threats. |
| **DMZ** | Isolated network hosting services accessible under controlled conditions, including FTP and HTTP/HTTPS. |

**pfSense** acts as the central security gateway, controlling communication between network segments through routing, firewall rules, and traffic filtering policies.

## Implemented Technologies and Security Features

### 1. Firewall and Network Segmentation
- Deployment and configuration of pfSense.
- LAN, WAN, and DMZ interface configuration.
- Routing and inter-network communication management.
- Firewall rules and traffic filtering between security zones.

### 2. Secure Web Services
- Apache web server deployment.
- HTTPS configuration for encrypted web communication.
- Secure service exposure within the DMZ.

### 3. Secure Remote Access
- OpenVPN configuration for encrypted remote connectivity.
- OpenSSH deployment for secure remote administration.
- SSH key-based authentication.

### 4. Intrusion Detection and Traffic Filtering
- Snort IDS deployment for intrusion detection and alert monitoring.
- Squid Proxy configuration for web traffic filtering and access restrictions.

### 5. Network Monitoring and Security Analysis
- Wireshark for packet capture and network traffic inspection.
- Kali Linux for controlled security assessments in the virtual laboratory.

## Security Assessment and Testing

A series of controlled security tests was performed to evaluate the network architecture and its defensive mechanisms.

The tests included:

- **Network reconnaissance:** Port scanning and service discovery.
- **Denial-of-Service simulation:** SYN flood testing in the isolated laboratory.
- **ARP spoofing:** Evaluation of local network security and potential man-in-the-middle scenarios.
- **Web application security:** SQL injection and Cross-Site Scripting (XSS) testing.
- **Firewall validation:** Verification of filtering rules and access restrictions.
- **Intrusion detection:** Observation and analysis of Snort alerts.
- **Secure access verification:** VPN connectivity and SSH key-based authentication tests.

These exercises helped assess network exposure, validate security controls, and understand the behavior of different attack and detection mechanisms.

## Technologies and Tools

| Category | Technologies |
|---|---|
| Firewall and Routing | pfSense |
| Network Segmentation | LAN, WAN, DMZ |
| Web Services | Apache, HTTPS |
| VPN | OpenVPN |
| Remote Administration | OpenSSH, SSH keys |
| Intrusion Detection | Snort IDS |
| Web Proxy | Squid |
| Network Analysis | Wireshark |
| Security Testing | Kali Linux, Nmap, hping3 |
| Web Security Testing | SQL Injection, XSS |

## Key Learning Outcomes

This project provided practical experience in:

- Designing and implementing segmented network architectures.
- Configuring firewall policies and access control rules.
- Deploying secure remote access solutions using VPN and SSH.
- Implementing intrusion detection and web traffic filtering.
- Analyzing network traffic and identifying suspicious activities.
- Performing controlled penetration testing and evaluating defensive mechanisms.
- Understanding the relationship between network attacks and security controls.

## Project Report

The complete academic report, written in French, is available in this repository:

**[Security-Network-Project-Report.pdf](Security-Network-Project-Report.pdf)**

## Disclaimer

This project was conducted for academic and educational purposes only. All security assessments and attack simulations were performed within a controlled, isolated virtual laboratory. No real-world systems or networks were targeted.
