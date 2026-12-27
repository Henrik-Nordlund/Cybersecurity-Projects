👋 **Welcome to my cybersecurity portfolio!**

<a href="https://www.linkedin.com/in/henrik-nordlund"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>

[→ Go directly to projects](#projects)

## About Me

I have a background in engineering, IT and digital marketing, and have developed a strong interest in cybersecurity over the past few years.

After careful consideration, I decided to approach cybersecurity as a generalist, where I develop knowledge and skills in both technical cybersecurity and GRC (Governance, Risk and Compliance). I have also included offensive security in my training, including the Junior Penetration Tester path on TryHackMe. This was a deliberate choice to better understand how attacks work from the perspective of a defender. This is the approach that makes the most sense to me, as I have mostly worked in smaller company environments where you are expected to chip in where you are most needed and wear many hats. I believe this broad perspective is valuable in this field - specialization can always come later. 

I have also worked for larger companies, particularly in regulated industries within heavy industry where information security is a formal business requirement – it’s not just a business advantage or a cost item on an Excel spreadsheet – it has affected system design, operations and the business model.

I am interested in **Blue Team**, **security operations**, **GRC** and **Microsoft-based environments**, especially Azure and Entra ID. I am comfortable working with both the technical and GRC sides of cybersecurity, but I prefer the technical side and have spent a lot of time working with log analysis, network traffic, vulnerability assessment, incident handling, scripting and security controls in lab environments.

My cybersecurity work includes both technical security labs and broader security and risk projects. I use these projects to develop my ability to investigate security-related events, assess findings, document conclusions and understand how technical security measures fit into a wider security process.

My background in digital marketing has also given me an interest in the human side of cybersecurity, including social engineering and the ways in which attackers exploit human behaviour. Having once worked at an advertising agency in central Stockholm, I find such topics quite interesting. Not all people in the marketing department click on “click here and win cash prizes” links in emails, you know! Personally though, I prefer the contact messages on WhatsApp from accounts displaying images of attractive young women “interested in middle-aged men in Stockholm”. Unfortunately for them, I never have time to answer.

This repository contains selected projects, labs and experiments from my cybersecurity studies and self-directed work. The projects are conducted in lab or simulated environments and are intended to demonstrate what I have worked with, what I have learned and how I approach security-related problems.

## Projects

### Incident Handling & Investigation

A collection of incident analysis and investigation exercises based on simulated security incidents. The project covers incident documentation, ransomware, phishing, malware and IoC investigation, SIEM-based analysis with Google Chronicle, and post-incident review.

The exercises were originally completed as part of the Google Cybersecurity Professional Certificate and have been documented and expanded into a standalone portfolio project.

View the project: 	<a href = "https://github.com/Henrik-Nordlund/Incident-handling">Incident Handling & Investigation</a>

### Vulnerability Assessment – Small E-Commerce Business

A vulnerability and risk assessment of a small e-commerce business whose MySQL database was publicly accessible. The project identifies key threats to confidentiality, integrity and availability, assesses likelihood and impact, and proposes security controls based on NIST SP 800-30 Rev. 1.

The assessment was originally completed as part of the Google Cybersecurity Professional Certificate in May 2024 and has since been documented and expanded into a standalone portfolio project.

View the project: <a href = "https://github.com/Henrik-Nordlund/Analyze-a-vulnerable-system-for-a-small-ecommerce-business">Vulnerability Assessment – Small E-Commerce Business</a>

### Third-Party Risk Management (TPRM)

A third-party risk assessment of a SaaS provider used by a scientific research organization for data analysis. The project reviews a supplier's responses to a TPRM questionnaire, identifies significant cybersecurity deficiencies, assesses their potential impact on the customer organization, and summarizes key risks for escalation to senior management.

The assessment was originally completed by me as a practical assessment in **GRC Mastery** and has since been documented and expanded into a standalone portfolio project.

View the project: [Third-Party Risk Management (TPRM)](https://github.com/Henrik-Nordlund/Third-Party-Risk-Management)

### Vulnerability Management Programme Assessment

An assessment of an existing vulnerability management programme at a fictional environmental engineering company. The project reviews vulnerability scan results, identifies gaps in asset management, scan coverage, remediation processes and security awareness, and provides recommendations to improve the organisation's vulnerability management practices.

The assessment was originally completed as a practical assignment in **GRC Mastery** and has since been documented as a standalone portfolio project.

View the project: [Vulnerability Management Programme Assessment](https://github.com/Henrik-Nordlund/Vulnerability-Management-Program)

### Windows Endpoint Security

A hands-on Windows security lab covering Microsoft Defender Antivirus, security update status, antivirus scan verification, and Windows Firewall configuration. Includes network profiles, application exceptions, inbound firewall rules, and an assessment of security implications and verification limitations.

View the project: [Windows-Endpoint-Security](https://github.com/Henrik-Nordlund/Windows-Endpoint-Security)

### Network Traffic Analysis with Wireshark  

**A hands-on project in Network Traffic Analysis & Protocol Security**

**PART 1 – Packet Capture and Traffic Filtering**  
Wireshark installation and configuration on Ubuntu, packet capture, HTTP/HTTPS traffic inspection, TLS Client Hello analysis, and IP- and port-based traffic filtering.

**PART 2 – Protocol Security Analysis**  
Hands-on analysis of DNS, RADIUS authentication, HTTP Basic and form-based authentication. Comparison of Telnet and SSH, including HTTPS traffic decryption using locally exported TLS session secrets.

**SECURITY FINDINGS**  
Investigation of how unencrypted protocols can expose sensitive information, how encryption protects network communications, and under which conditions encrypted traffic can be inspected.  

View the project: [Network Traffic Analysis with Wireshark](https://github.com/Henrik-Nordlund/Network-Traffic-Analysis-with-Wireshark)

### Vulnerability Scanning with Nmap – Network Scanning

A hands-on introduction to network discovery and vulnerability scanning using Nmap. The project covers host discovery, TCP port scanning, service and version identification, OS detection, customized scan options, and exporting scan results for further analysis. Includes basic security assessment of exposed services and observations of potentially relevant configuration issues.

The exercises were originally completed as part of a guided project on Coursera and have since been documented and expanded into a standalone portfolio project.

View the project: [Vulnerability Scanning with Nmap – Network Scanning](https://github.com/Henrik-Nordlund/Vulnerability-Scanning-with-Nmap---Network-Scanning/blob/main/README.md)

### SQL Data Filtering & Security Investigation

A hands-on SQL project using MariaDB to retrieve and filter employee records and login attempt data in a simulated security investigation scenario. The project covers failed login attempts, date and time filtering, country-based filtering, and identifying employees by department and office location. It demonstrates the practical use of SQL conditions, including `AND`, `OR`, `NOT`, and `LIKE`, together with the wildcard character `%`, to narrow down datasets and retrieve security-relevant information.

The project was originally completed as part of the Google Cybersecurity Professional Certificate and has since been documented as a standalone portfolio project.

View the project: [SQL Data Filtering & Security Investigation](https://github.com/Henrik-Nordlund/Apply-filters-to-SQL-queries)

## Python Scripting & Automation

Hands-on Python projects demonstrating scripting, file handling, data processing and workflow automation primarily in IT environments.

The projects include security-related file management, and automation of Excel workbooks using either **xlwings**, and **openpyxl** as they have different uses and Excel is a very familiar tool in organizations of all sizes. Openpyxl is specifically used here in an automated IT asset reporting solution integrated with a SQLite database.

These projects demonstrate how Python can be used as a cross-functional tool for automating IT tasks, processing data and supporting security-related workflows.

View the projects: [Python Scripting & Automation](https://github.com/Henrik-Nordlund/Scripting-python)

## Related Infrastructure Projects

### Microsoft Entra ID – RBAC & Least Privilege

A hands-on Microsoft Entra ID lab focused on role-based access control, scoped administrative permissions and the principle of least privilege.

<a href = "https://github.com/Henrik-Nordlund/IT-Infrastructure-Projects/blob/main/Lab%202%20%E2%80%93%20Microsoft%20Entra%20ID%20RBAC%20and%20Least%20Privilege/README.md">View the lab</a>

### Microsoft Intune – Endpoint Management

A hands-on Microsoft Intune lab covering endpoint enrollment, configuration, compliance policies, assignments and remediation concepts. Intune is primarily an endpoint management platform, but also provides security-related controls and visibility across managed devices and operating systems.

Intune supports a range of device platforms, including Windows, macOS, iOS/iPadOS and Android, making it relevant to environments with multiple operating systems and device types.

<a href = "https://github.com/Henrik-Nordlund/IT-Infrastructure-Projects/blob/main/Lab%203%20%E2%80%93%20Microsoft%20Intune%3A%20Endpoint%20Management/README.md">View the lab</a>

### Azure Infrastructure & Security

A hands-on Azure infrastructure lab covering role-based access control (RBAC), network security, Windows Server security configuration, and Azure Activity Log monitoring. Includes verification of effective NSG rules, secure VM administration, and resource lifecycle management.

[View the lab](https://github.com/Henrik-Nordlund/IT-Infrastructure-Projects/blob/main/Lab%204%20%E2%80%93%20Azure%20Administration%20%26%20Infrastructure/README.md)

### Microsoft Entra – Conditional Access

A hands-on identity security lab covering Microsoft Entra Conditional Access, MFA enforcement, legacy authentication restrictions, device compliance requirements, and location-based access controls. Includes policy evaluation using Report-only mode and What If simulations, as well as verification of access decisions through Microsoft Entra sign-in logs.

[View the lab](https://github.com/Henrik-Nordlund/IT-Infrastructure-Projects/blob/main/Lab%205%20%E2%80%93%20Microsoft%20Entra%20Conditional%20Access/README.md)

### Microsoft Entra – Privileged Identity Management (PIM)

Hands-on identity security lab focused on Privileged Access Management (PAM), reducing standing administrative privileges and mitigating risks associated with compromised administrative accounts. Covers eligible role assignments, Just-in-Time (JIT) access, MFA and justification requirements, approval workflows, separation of duties, and verification of privileged access controls through testing and audit logs.

[View the lab](https://github.com/Henrik-Nordlund/IT-Infrastructure-Projects/blob/main/Lab%206%20%E2%80%93%20Microsoft%20Entra%20Privileged%20Identity%20Management/README.md)

## Skills

### Security Analysis & Operations

* Log analysis and investigation
* Security monitoring and alert analysis
* Incident analysis and triage
* Network traffic analysis
* Vulnerability assessment and prioritization
* Basic threat detection and investigation

### Network Security

* TCP/IP, DNS and common network protocols
* Network reconnaissance and scanning
* Nmap
* Wireshark
* Network traffic analysis
* Basic network security concepts

### Endpoint & System Security

* Windows security
* Linux administration and system security
* Microsoft Defender
* Windows Firewall
* File permissions and access control
* Endpoint security concepts

### Identity & Access Management

* Active Directory
* Microsoft Entra ID
* Authentication and MFA
* Conditional Access
* Role-based access control (RBAC)
* Least privilege

### Microsoft Security & Cloud

* Microsoft 365 security
* Microsoft Intune
* Microsoft Defender
* Entra ID
* Azure security fundamentals
* Security policies and controls

### Vulnerability & Penetration Testing

* Vulnerability scanning
* Vulnerability assessment
* Basic web application security testing
* Reconnaissance
* Enumeration
* Basic penetration testing techniques

### Scripting & Automation

* Python
* PowerShell
* Bash
* Security-related scripting and automation
* Data processing and analysis

### GRC & Risk Management

* Vulnerability management
* Risk assessment
* Third-party risk management (TPRM)
* Security controls
* NIST Cybersecurity Framework
* ISO 27001 concepts
* Security documentation and reporting

## Tools & Technologies

### Microsoft & Identity

* Microsoft Entra ID
* Microsoft 365
* Microsoft Intune
* Active Directory
* Windows Server
* Microsoft Defender
* Windows Firewall
* Azure
* PowerShell
* Microsoft Graph PowerShell

### Networking & Security Analysis

* Wireshark
* tcpdump
* Nmap
* TCP/IP
* DNS
* HTTP/HTTPS
* SMB
* SSH
* Network traffic analysis
* Packet analysis

### Linux & System Tools

* Linux
* Bash
* Ubuntu
* Kali Linux
* Linux command line
* File permissions and access control

### SIEM & Security Monitoring

* Splunk
* Google Chronicle
* Snort
* Log analysis
* Security event analysis
* Alert investigation
* Phishing analysis

### Security & Vulnerability Tools

* Qualys VMDR
* Burp Suite
* OpenVAS
* Gobuster
* Nikto
* Metasploit
* Hydra
* John the Ripper
* SQLmap

### Digital Forensics & Investigation

* KAPE
* Velociraptor
* Redline
* Autopsy
* NetworkMiner
* File and artifact analysis
* Windows forensic analysis
* Network investigation

### Security Analysis & Investigation

* CyberChef
* VirusTotal
* Hash analysis
* File analysis

### Scripting & Data Analysis

* Python
* PowerShell
* Bash
* SQL
* Regular expressions
* JSON
* CSV

### Security Frameworks & Models

* MITRE ATT&CK
* Cyber Kill Chain
* Pyramid of Pain
* OWASP
* NIST Cybersecurity Framework
* ISO/IEC 27001
* ITIL 4

## Environment

### Microsoft Cloud & Identity

* Microsoft 365 Developer tenant
* Microsoft Entra ID
* Microsoft Azure
* Microsoft Intune
* Active Directory
* Windows Server

### Security Labs & Training Environments

* TryHackMe
* Coursera
* Linux virtual machines
* Windows virtual machines
* Simulated enterprise environments
* Isolated security lab environments

### Development & Automation

* GitHub
* Python
* PowerShell
* Bash
* Microsoft Graph PowerShell
* VS Code

## Certifications & Training

### Certifications

- CompTIA Security+
- ITIL 4 Foundation
- Microsoft Certified: Azure Fundamentals (AZ-900)
- Microsoft Certified: Security, Compliance, and Identity Fundamentals (SC-900)
- Microsoft Certified: Azure AI Fundamentals (AI-900)
- Microsoft 365 Certified: Fundamentals (MS-900)
- ISO/IEC 27001 Lead Auditor
- GRC Mastery
- Google Cybersecurity Professional Certificate

### Training & Learning Paths

- TryHackMe — 180+ completed rooms across four completed learning paths: Pre Security, Cyber Security 101, SOC Level 1 and Junior Penetration Tester
- Microsoft Learn — AZ-900, SC-900, MS-900, AI-900 and AZ-104
- Lexicon - <a href = "https://true.lexicon.se/diploma-lexicon-henrik-nordlund-328244-3706/?zone=truecrt&lang=se">IT Support Technician training</a>
- Pluralsight — Active Directory & Entra ID training path
- SoloLearn — Introduction to Python (completed); Python Intermediate (in progress)

  ## External Profiles

- TryHackMe - <a href = "https://tryhackme.com/p/HenrikinSweden">public profile</a>
- Microsoft Learn - <a href = "https://learn.microsoft.com/sv-se/users/henriknordlund/">public profile</a>
- Credly - <a href = "https://www.credly.com/users/henrik-nordlund/badges/credly">my certifications & badges</a> 
- Sololearn - <a href = "https://www.sololearn.com/en/profile/23242772">Python training</a>
- ITIL & Active Directory - <a href = "https://github.com/Henrik-Nordlund/professional-certifications/blob/main/README.md
">other certification and training</a>

## Professional Statement  

[**Professional statement**](https://github.com/Henrik-Nordlund/Professional-Statement)  
*A professional statement originally developed as part of the Google Cybersecurity Professional Certificate. The text has been lightly edited for language and clarity.*
