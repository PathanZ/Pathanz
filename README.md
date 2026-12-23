<div align="center">

# Zaid Pathan

### Application Security · Vulnerability Management · Incident Response

<sub>MSc Cybersecurity · Security+ · ISC² CC · A+ · Surrey, BC, Canada</sub>

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohammedzaid-pathan/)
[![Email](https://img.shields.io/badge/Email-0A66C2?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pathanzaid3746@gmail.com)
[![Portfolio](https://img.shields.io/badge/Terminal_Portfolio-0A66C2?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://pathanZ.github.io/Pathanz/)

</div>

<br>

## About

I'm a cybersecurity and IT support professional with an MSc in Cybersecurity from NYIT Vancouver. I enjoy finding and fixing the weak spots attackers look for.

As an MSS Security Engineer at Indusface, I validated **200+ vulnerabilities** across **120+ applications** for **30+ enterprise clients**, cut WAF false positives by **~90%**, and investigated **20–30 security incidents a week**. Today I triage **1,000+ physical security alerts a week** in a command centre, and I build security projects using AI coding tools.

**What I bring**

- Web application security testing (Burp Suite, OWASP Top 10)
- Vulnerability management (Tenable Nessus, triage, virtual patching)
- Incident response (alert triage, log and HTTP traffic analysis, root cause analysis, escalation)
- WAF tuning, bot mitigation and DDoS prevention
- Phishing triage and Microsoft Defender for Endpoint
- Identity and access (Active Directory, Entra ID, Microsoft 365)
- Service desk and end-user support (ServiceNow, Jira)

<br>

## Experience

<table>
<tr>
<td width="220" valign="top"><b>Security Command<br>Centre Operator</b><br><sub>Strategic Defence Inc.<br>New Westminster, BC</sub><br><sub>May 2025 – Present</sub></td>
<td><ul><li>Triage 1,000+ physical security alerts a week (~200 per shift) from intrusion alarms and cameras, ruling out false positives and assessing severity</li><li>Escalate verified threats to clients, police and fire departments</li><li>Develop SOPs and training documentation for consistent response</li></ul></td>
</tr>
<tr>
<td valign="top"><b>Service Technician</b><br><sub>London Drugs<br>Delta, BC</sub><br><sub>Feb 2025 – Present · Part-time</sub></td>
<td><ul><li>Service 10–15 devices a week, troubleshooting Windows, hardware and network issues and removing malware</li><li>Teach customers safe browsing, strong passwords, and phishing awareness</li></ul></td>
</tr>
<tr>
<td valign="top"><b>IT Assistant</b><br><sub>NYIT<br>Vancouver, BC</sub><br><sub>Sep 2023 – Dec 2024</sub></td>
<td><ul><li>Identified and escalated phishing threats using email headers, links, and SPF, DKIM and DMARC results</li><li>Supported phishing simulations and security awareness campaigns</li><li>Mapped the attack surface of 500+ IT assets by building an inventory</li><li>Resolved ~100 ServiceNow tickets a week and turned recurring issues into SOPs</li><li>Deployed 150 devices and administered Active Directory, Entra ID and Group Policy</li></ul></td>
</tr>
<tr>
<td valign="top"><b>MSS Security<br>Engineer</b><br><sub>Indusface Pvt. Ltd.<br>Vadodara, India</sub><br><sub>Mar 2022 – Apr 2023</sub></td>
<td><ul><li>Validated 200+ vulnerabilities across 120+ applications for 30+ enterprise clients with Burp Suite and proof-of-concept exploits</li><li>Reduced WAF false positives by ~90% by tuning ModSecurity and AppTrana policies</li><li>Investigated 20–30 security incidents a week using WAF alerts, HTTP/S traffic and application logs</li><li>Deployed virtual patches and custom rules to protect apps until permanent fixes were released</li><li>Automated authenticated and unauthenticated vulnerability scans by adapting existing scripts</li><li>Explained risk and remediation to technical and business stakeholders</li></ul></td>
</tr>
<tr>
<td valign="top"><b>BreachPoint Intern</b><br><sub>Information Sharing &amp;<br>Analysis Center · Remote</sub><br><sub>Sep 2022 – Nov 2022</sub></td>
<td><ul><li>Mapped the attack surface of government web apps through recon and subdomain enumeration</li><li>Assessed apps for OWASP Top 10 issues and documented fixes</li></ul></td>
</tr>
<tr>
<td valign="top"><b>Cybersecurity Intern</b><br><sub>TalaKunchi Networks<br>Remote</sub><br><sub>Jan 2021 – May 2021</sub></td>
<td><ul><li>Supported VAPT engagements and documented vulnerabilities with remediation steps</li><li>Assisted data localization compliance audits</li></ul></td>
</tr>
</table>

<br>

## Projects

| Project | Description | Stack |
|---|---|---|
| **[web-pentest-report-hacksmarter](https://github.com/PathanZ/web-pentest-report-hacksmarter)** | Grey-box pentest of a purpose-built vulnerable e-commerce app — 29 findings (2 Critical, 11 High), with an unauthenticated SQL injection to remote code execution chain in under 10 minutes | `Burp Suite` `SQLMap` `SysReptor` |
| **[phishing-email-analyser](https://github.com/PathanZ/phishing-email-analyser)** | Browser-only tool that scores emails 0–100 using 26 phishing checks, including SPF, DKIM and DMARC failures. No email data leaves the browser. Built with AI coding tools | `JavaScript` `CSP` |
| **[ai-vuln-triage](https://github.com/PathanZ/ai-vuln-triage)** | Prototype that parses Nmap results, rates exploitability with an LLM, and maps findings to NIST 800-53 controls with confidence scores | `Python` `Claude API` `NIST 800-53` |
| **[Uptraqr](https://uptraqr.com)** | Live website monitoring service that detects tampering (card-skimming code, hidden redirects) and tracks uptime, APIs and SSL expiry. Built with AI coding tools; source is private | `FastAPI` `JWT` `Stripe` |
| **[Dawat-e-Islami Canada](https://dawateislami.ca)** | Live national website for a registered charity, built as a volunteer with AI coding tools; source is private | `Cloudflare` |
| **[threat-intel-feed-integrator](https://github.com/PathanZ/threat-intel-feed-integrator)** | IOC enrichment pipeline that combines 3 live threat intelligence feeds into a weighted risk score | `Python` `OTX` `VirusTotal` `AbuseIPDB` |
| **[sentinel-soc-lab](https://github.com/PathanZ/sentinel-soc-lab)** | Microsoft Sentinel lab — three MITRE ATT&CK-mapped KQL detections validated with Atomic Red Team, incident reports, and an RDP lateral movement threat hunt | `Sentinel` `KQL` `Atomic Red Team` |
| **[python-autorecon](https://github.com/PathanZ/python-autorecon)** | Modular recon tool automating Nmap, Whois, DNS, HTTP, subdomain enumeration, banner grabbing, and SSL analysis | `Python` `Nmap` |
| **[mini-home-soc](https://github.com/PathanZ/mini-home-soc)** | 24/7 SOC sensor built on a repurposed Android device — no cloud, no VM | `Termux` `Bash` `Nmap` |

<br>

## Community

Active in Vancouver's security community through regular meetups:

- **DC604 (DEF CON Group Vancouver)**: technical talks on topics such as attack surface management and CTEM
- **DMZ604**: IT/OT security meetup
- **White-Hat Security Community (WSC)**: monthly cybersecurity coffee chats
- **Hack The Box Meetup Vancouver**
- 🏆 Top 10, CyberSci Regionals Vancouver 2024

<br>

## Technical Toolkit

<div align="center">

**SOC & Detection**
![Sentinel](https://img.shields.io/badge/Microsoft_Sentinel-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=flat-square&logo=splunk&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-67B076?style=flat-square&logo=wazuh&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata_IDS-EF7D00?style=flat-square)
![MITRE](https://img.shields.io/badge/MITRE_ATT%26CK-C8102E?style=flat-square)

**Network & Traffic Analysis**
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-000000?style=flat-square&logo=nmap&logoColor=white)
![WAF](https://img.shields.io/badge/AppTrana_%7C_ModSecurity_WAF-4B4B4B?style=flat-square)

**Pentesting & Vulnerability Management**
![Burp](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=flat-square&logo=metasploit&logoColor=white)
![Nessus](https://img.shields.io/badge/Tenable_Nessus-00A6CE?style=flat-square)

**Languages & Platforms**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Kali](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![M365](https://img.shields.io/badge/Microsoft_365-D83B01?style=flat-square)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

</div>

<br>

## Certifications

<div align="center">

![Security+](https://img.shields.io/badge/CompTIA_Security+-0A66C2?style=flat-square)
![A+](https://img.shields.io/badge/CompTIA_A+-0A66C2?style=flat-square)
![ISC2](https://img.shields.io/badge/ISC2_CC-0A66C2?style=flat-square)
![AWS](https://img.shields.io/badge/AWS_Cloud_Security_Foundations-0A66C2?style=flat-square)
![RMF](https://img.shields.io/badge/NIST_RMF_v2-0A66C2?style=flat-square)
![PaloAlto](https://img.shields.io/badge/Palo_Alto_Cybersecurity_Fundamentals-0A66C2?style=flat-square)
![Kairos](https://img.shields.io/badge/Foundations_of_Web_App_Pentesting_(Kairos_Sec)-0A66C2?style=flat-square)

</div>
