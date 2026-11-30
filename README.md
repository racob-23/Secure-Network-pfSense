\# Secure Network Architecture with pfSense



\## Project Overview



This academic project focuses on designing and implementing a secure network architecture using \*\*pfSense\*\* as a firewall and network security platform.



The architecture is built in a virtualized laboratory environment and uses three main network segments: LAN, WAN, and DMZ. It aims to demonstrate network segmentation, traffic filtering, secure remote access, intrusion detection, and protection against common network attacks.



\## Academic Context



\- \*\*Institution:\*\* Université Alioune Diop de Bambey (UADB)

\- \*\*Faculty:\*\* UFR SATIC

\- \*\*Department:\*\* Information and Communication Technologies

\- \*\*Program:\*\* Licence 3 – Systems, Networks and Telecommunications

\- \*\*Academic Year:\*\* 2023–2024

\- \*\*Project Type:\*\* Academic team project

\- \*\*Team Members:\*\* Mouhamadou Lamine COLY, Bocar NIASSE, Edouard MENDY

\- \*\*Supervisor:\*\* Dr. Diouf



\## Network Architecture



The laboratory architecture consists of three network zones:



\- \*\*LAN:\*\* Internal network for authorized users.

\- \*\*WAN:\*\* External network used to simulate outside access and security threats.

\- \*\*DMZ:\*\* Isolated network hosting services such as FTP and HTTP/HTTPS.



pfSense manages traffic between these zones through routing and firewall rules.



\## Implemented Technologies and Features



\- \*\*pfSense:\*\* Firewall configuration, routing, and traffic filtering.

\- \*\*Network segmentation:\*\* LAN, WAN, and DMZ.

\- \*\*Apache and HTTPS:\*\* Secure web server configuration.

\- \*\*OpenVPN:\*\* Secure remote access through a VPN tunnel.

\- \*\*OpenSSH:\*\* Secure remote administration using SSH keys.

\- \*\*Snort IDS:\*\* Intrusion detection and alert monitoring.

\- \*\*Squid Proxy:\*\* Web traffic filtering and access restrictions.

\- \*\*Wireshark:\*\* Network traffic analysis.

\- \*\*Kali Linux:\*\* Security testing in an isolated laboratory environment.



\## Security Testing



Several controlled tests were performed in the virtual laboratory to evaluate the network's security, including:



\- Port scanning and network reconnaissance.

\- SYN flood and other simulated denial-of-service attacks.

\- ARP spoofing and man-in-the-middle testing.

\- Web application security tests, including SQL injection and XSS.

\- Firewall rule validation and intrusion detection monitoring.

\- VPN traffic analysis and secure SSH access verification.



All security tests were conducted in a controlled academic environment.



\## Project Report



The complete academic report is available in French:



\*\*`Security-Network-Project-Report.pdf`\*\*



\## Disclaimer



This project was developed for educational purposes only. Security testing was performed in a controlled virtual environment and was not intended to target real-world systems.

