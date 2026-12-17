 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:101827,100:164E63&height=170&section=header&text=PARTH%20PATEL&fontSize=48&fontColor=FFFFFF&fontAlignY=42&desc=CYBERSECURITY%20%7C%20COMPUTER%20ENGINEERING%20%7C%20DEFENSIVE%20SECURITY&descSize=13&descAlignY=68&descColor=58D6BD" width="100%" />

### Cybersecurity Master's Graduate | Computer Engineering

Interested in defensive security and computer engineering including software development, robotics, data analysis and automation.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/parthjigneshpatel)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-181717?style=for-the-badge&logo=github)](https://github.com/ParthJPatel-Portfolio)
[![Security+](https://img.shields.io/badge/CompTIA-Security%2B-EA6B24?style=for-the-badge)](https://www.comptia.org/)
[![ISC2](https://img.shields.io/badge/ISC2-Certified%20in%20Cybersecurity-008B72?style=for-the-badge)](https://www.credly.com/badges/d5829c5f-2c84-4810-85d1-ec5d2be11be1/public_url)

</div>

---

## `$ whoami`

Recent Cybersecurity Master's Graduate from Toronto Metropolitan University with a Bachelor's in Computer Engineering from York University. Hands-on project experience in security operations, vulnerability assessment, network forensics, incident response, and cloud security.

Experienced with security tools and technologies including Nessus, Wireshark, Nmap, and Kali Linux. Also interested in automation, software development, robotics, and hardware/software integration.

> 🤖 **Looking for my computer engineering work?** Jump to [Engineering & Development](#%EF%B8%8F-engineering--development) for robotics, software, and hardware projects.
---
## 💻 Technical Skills

**Security Operations & Incident Response**

![Splunk](https://img.shields.io/badge/Splunk-SIEM-000000?style=flat&logo=splunk)
![Wazuh](https://img.shields.io/badge/Wazuh-Security%20Monitoring-1675A9?style=flat)
![TheHive](https://img.shields.io/badge/TheHive-Incident%20Response-F4B942?style=flat)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK-E34F26?style=flat)

**Vulnerability & Network Security**

![Nessus](https://img.shields.io/badge/Nessus-Vulnerability%20Scanning-00A3E0?style=flat)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-4682B4?style=flat)
![Wireshark](https://img.shields.io/badge/Wireshark-Packet%20Analysis-1679A7?style=flat)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-Web%20Security-FF6633?style=flat)
![Kali](https://img.shields.io/badge/Kali%20Linux-Security%20Testing-557C94?style=flat)

**Cloud, Governance & Risk**

![AWS](https://img.shields.io/badge/AWS-Cloud%20Security-232F3E?style=flat&logo=amazonaws)
![NIST](https://img.shields.io/badge/NIST-Risk%20Management-245A81?style=flat)
![CIS](https://img.shields.io/badge/CIS-Controls-277A54?style=flat)

**Programming & Engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![ROS2](https://img.shields.io/badge/ROS%202-22314E?style=flat)

---
## 🛡️ Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🔍 Vulnerability Assessment

**Windows Server VM Security Assessment**

`Nessus` `Nmap` `Kali Linux` `VMware`

- Assessed Windows Server environments (within an isolated VMware lab) through network reconnaissance and vulnerability scanning using Nmap and Nessus, leading to the identification of 8 vulnerabilities and 15+ open ports
- Analyzed vulnerability severity, exploitability, and potential impact to develop a prioritized risk register with remediation recommendations, including restricting SNMP access, disabling unnecessary services, and replacing Telnet with SSH

[**→ Explore Project**](https://github.com/ParthJPatel-Portfolio/Windows-Server-VM-Vulnerability-Assessment)

</td>
<td width="50%" valign="top">

### 🚨 Incident Investigation

**Network Forensics & Incident Investigation Hack The Box Lab**

`Wireshark` `Kali Linux` `MITRE ATT&CK`

- Investigated a simulated cloud compromise by analyzing 2 PCAP files in Wireshark, correlating network evidence to reconstruct unauthorized access, data exfiltration, and attacker persistence
- Traced an attack sequence involving 3 failed logins followed by a successful login, access to 3 Swift containers, exfiltration of 28 user records, and privileged account creation, mapping observed activity to MITRE ATT&CK to support incident reconstruction
  

[**→ Explore Project**](https://github.com/ParthJPatel-Portfolio/Network-Forensics-Incident-Investigation)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 Intrusion Detection System

**Machine Learning-Based IDS**

`Weka` `Machine Learning` `CIC-IDS2017`

- Developed a ML-based Intrusion Detection System using the CIC-IDS2017 dataset, analyzing 200,000 network traffic flows across 118 engineered features to distinguish benign and malicous network activity
- Trained and evaluated 3 supervised models (J48 Decision Tree, k-Nearest Neighbours, and Naive Bayes) in Weka, using 10-fold cross-validation
- Reported up to 99.99% classification accuracy and applied feature selection to identify the top 10 network indicators of compromise to examine the features most useful in classifying malicious traffic

[**→ Explore Project**](https://github.com/ParthJPatel-Portfolio/Machine-Learning-Based-Intrusion-Detection-System)

</td>
<td width="50%" valign="top">

### 🔐 Secure Application Protocol Proof-of-Concept

**Authenticated Secure Messaging Application**

`Python` `Ed25519` `X25519` `AES-256-GCM`

- Developed a proof of concept Python-based secure messaging prototype implementing Ed25519 digital signatures, X25519 key
exchange, HKDF-SHA256 key derivation, and AES-256-GCM authenticated encryption between two users
- Implemented cryptographic mechanisms to support participant authentication, secure session-key establishment,
message confidentiality, and integrity
- Evaluated 7 attack scenarios with assistance from Claude to develop and test attack cases, demonstrating protection against 6 attacks including replay, man-in-the-middle, header modification, and more

[**→ Explore Project**](https://github.com/ParthJPatel-Portfolio/secure-messaging-simulation)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ☁️ Cloud Security Architecture Case Study

**Cloud ERP Security Architecture**

`AWS` `IAM` `Zero Trust` `NIST AI RMF`

- Collaborated in a team of 3 students to assess the security and governance risks associated with a fictional global ERP organization's migration to cloud-based AWS SaaS, covering identity and access management, application security, infrastructure, and data governance
- Designed a proof-of-concept security architecture with 10+ proposed security controls, including IAM, SSO, RBAC, MFA, network segmentation, and API security, with a phased 12-month implementation roadmap

[**→ Explore Project**](https://github.com/ParthJPatel-Portfolio/ERP-Security-Architecture-Case-Study)

</td>
<td width="50%" valign="top">

### 🏥 Governance & Risk

**Healthcare Clinic Risk Assessment**

`NIST RMF` `CIS Controls v8.1` `Risk Analysis`

- Collaborated within a team of 4 students to conduct a cybersecurity risk assessment for a fictional healthcare
organization, evaluating 15+ organizational assets, threats, and vulnerabilities
- Translated technical security findings into clear risk narratives and business-focused recommendations for executive
understanding
- Developed mitigation strategies aligned with CIS Controls v8.1, including MFA, access control, network hardening,
and data protection to align technical controls with organizational objectives

[**→ Explore Project**](https://github.com/ParthJPatel-Portfolio/Healthcare-Clinic-Risk-Assessment)

</td>
</tr>
</table>

## ⚙️ Computer Engineering Projects

| Project | Technologies | Highlights |
|---|---|---|
| [KingChess](https://www.kingchess.io/) | ReactJS, TypeScript, Python | Frontend development for a chess coaching platform serving 500+ users and supporting 1,000+ game analyses. Developed and refined interactive frontend components, landing pages, navigation, calls to action, and testimonial carousels using React.js and TypeScript, leveraging Claude and GitHub Copilot for AI-assisted development and to support debugging in a project-based collaborative setting |
| [Autonomous Robot Navigation](https://github.com/ParthJPatel-Portfolio/Autonomous-Robot-Navigation-) | Python, ROS 2, Gazebo, OpenCV, NumPy, Matplotlib | Developed an autonomous navigation pipeline using Python, ROS 2, and Gazebo, converting a 20m $\times$ 20m apartment floor plan into binary occupancy maps with NumPy and OpenCV, implementing RRT, Kruskal's, and Dijkstra's algorithms to process 1,000 sample points, generating a collision-free route across 29 waypoints and integrating a three-state finite state machine with odometry-based tracking and LiDAR for collision-free robot navigation |
| [Automated Plant Watering System](https://github.com/ParthJPatel-Portfolio/Automated-Watering-Project-For-Houseplants) | Java (Object-oriented Programming), Arduino Grove, Soil Moisture Sensor, Water Pump, MOSFET | Developed a Java-controlled Arduino Grove automated watering system integrating soil moisture sensing, object-oriented control logic, and consecutive-reading validation to activate a water pump at predefined moisture thresholds while reducing false triggers from sensor fluctuations| 



## 🎓 Education

**Master of Cybersecurity**  
Toronto Metropolitan University | September 2025 – August 2026  
GPA: 3.86 / 4.00

**Bachelor of Engineering, Computer Engineering**  
York University | September 2021 – April 2025

## 🏆 Certifications & Training

- **CompTIA Security+** – October 2026
- **ISC² Certified in Cybersecurity (CC)** – September 2025
- **TryHackMe CSPT 1000** – Fundamentals of Penetration Testing
- **TryHackMe CSPT 1020** – Web Application Penetration Testing
- **TryHackMe AI Odyssey CTF** – Certificate of Participation

## 🧪 Hands-on Learning

Continuously developing practical cybersecurity skills through security labs, CTF challenges, and technical exercises.

- [TryHackMe Writeups & Learning Notes](https://github.com/ParthJPatel-Portfolio/TryHackMe-Writeups)
- [CTF Writeups & Solutions](https://github.com/ParthJPatel-Portfolio/TryHackMe-CTF-Writeups)

---

<div align="center">

### Let's Connect

Interested in cybersecurity, defensive security, and technology opportunities.

[![LinkedIn](https://img.shields.io/badge/Connect%20on-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/parthjigneshpatel)
[![GitHub](https://img.shields.io/badge/Explore%20my-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/ParthJPatel-Portfolio)

<sub>Always learning. Always improving. Always securing. 🔐</sub>

</div>
