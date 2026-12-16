<p align="center"><img src="assets/banner.svg" alt="Phenyo Bareki — Security Operations, Detection, Investigation and Response" width="100%"></p>

<p align="center">
  <a href="https://www.linkedin.com/in/phenyo-bareki/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-176B9C?style=flat-square"></a>
  <img alt="Based in Botswana" src="https://img.shields.io/badge/Based%20in-Botswana-334155?style=flat-square">
  <img alt="Focus: Security Operations" src="https://img.shields.io/badge/Focus-Security%20Operations-147D73?style=flat-square">
</p>

## About me

I'm Phenyo Bareki, a Computer Systems Engineering graduate with experience in IT support. I'm looking for my first **Security Operations Centre (SOC) analyst** role.

In my labs, I use Splunk, Wazuh and Microsoft Sentinel to investigate suspicious activity. Across all three platforms, I start with the same questions. Which account and host were involved? What changed? What evidence would I need to confirm my conclusion?

## Featured security projects

### [Active Directory & Splunk SOC Home Lab](https://github.com/PhenyoMB/active-directory-splunk-soc-lab)

**What can 20 failed logons followed by one success tell us?** I built a Windows domain and used SPL to match the account, source IP and timestamps across 21 events from a controlled test. The successful logon was type 3 (network). It confirmed authentication, but I would need more evidence to confirm an interactive RDP session.

I also used Atomic Red Team to simulate local account creation and traced the new account to its creator using Windows Security Event 4720.

[Authentication investigation](https://github.com/PhenyoMB/active-directory-splunk-soc-lab/blob/main/05-rdp-investigation/README.md) · [Account creation evidence](https://github.com/PhenyoMB/active-directory-splunk-soc-lab/blob/main/06-atomic-red-team/README.md)

### [Wazuh SOC Home Lab](https://github.com/PhenyoMB/wazuh-soc-lab)

I monitored file changes on Windows and Linux and refined a detection rule for repeated SSH failures. During a controlled test, I verified that Wazuh Active Response blocked the source IP and that connectivity returned after the block was lifted.

[Active Response](https://github.com/PhenyoMB/wazuh-soc-lab/blob/main/3.%20Active%20Response/README.md) · [Investigation report](https://github.com/PhenyoMB/wazuh-soc-lab/blob/main/4.%20Investigation%20Report/README.md)

### [Microsoft Sentinel & Azure Security Labs](https://github.com/PhenyoMB/cloud-security-labs)

I configured Windows Security event collection and set up a near-real-time KQL rule for group membership changes. When I tested the rule by adding a user to the local Administrators group, Sentinel generated three incidents. I checked that the automation rule assigned all three to the intended analyst.

[Detection and automation](https://github.com/PhenyoMB/cloud-security-labs/blob/main/Configure%20SIEM%20security%20operations%20using%20Microsoft%20Sentinel/03-Configure%20Microsoft%20Sentinel%20Data%20Collection%20Rules/README.md) · [Simulation results](https://github.com/PhenyoMB/cloud-security-labs/blob/main/Configure%20SIEM%20security%20operations%20using%20Microsoft%20Sentinel/04-%20Simulated%20Attacks/README.md)

## Skills in practice

| Skill | Project evidence |
| --- | --- |
| SIEM deployment and endpoint telemetry | [Splunk SOC lab](https://github.com/PhenyoMB/active-directory-splunk-soc-lab) · [Wazuh SOC lab](https://github.com/PhenyoMB/wazuh-soc-lab) |
| Authentication analysis and event correlation | [Splunk RDP investigation](https://github.com/PhenyoMB/active-directory-splunk-soc-lab/blob/main/05-rdp-investigation/README.md) |
| Detection rules and automated response | [Wazuh Active Response](https://github.com/PhenyoMB/wazuh-soc-lab/blob/main/3.%20Active%20Response/README.md) |
| KQL analytics and incident automation | [Microsoft Sentinel](https://github.com/PhenyoMB/cloud-security-labs/blob/main/Configure%20SIEM%20security%20operations%20using%20Microsoft%20Sentinel/03-Configure%20Microsoft%20Sentinel%20Data%20Collection%20Rules/README.md) |
| Active Directory and adversary simulation | [AD & Splunk lab](https://github.com/PhenyoMB/active-directory-splunk-soc-lab) |
| Security investigation and reporting | [Wazuh investigation report](https://github.com/PhenyoMB/wazuh-soc-lab/blob/main/4.%20Investigation%20Report/README.md) · [NetworkWalks assessment](https://github.com/PhenyoMB/networkwalks-cybersecurity-week4-lab) |

## Tools and technologies

**Security monitoring**

![Wazuh](https://img.shields.io/badge/Wazuh-334155?style=flat-square)
![Splunk](https://img.shields.io/badge/Splunk-334155?style=flat-square&logo=splunk)
![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-334155?style=flat-square)
![Sysmon](https://img.shields.io/badge/Sysmon-334155?style=flat-square)
![SPL](https://img.shields.io/badge/SPL-147D73?style=flat-square)
![KQL](https://img.shields.io/badge/KQL-147D73?style=flat-square)

**Infrastructure and security testing**

![Active Directory](https://img.shields.io/badge/Active%20Directory-334155?style=flat-square)
![Azure](https://img.shields.io/badge/Azure-334155?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-334155?style=flat-square&logo=linux)
![Atomic Red Team](https://img.shields.io/badge/Atomic%20Red%20Team-334155?style=flat-square)
![Nmap](https://img.shields.io/badge/Nmap-334155?style=flat-square)
![Burp Suite](https://img.shields.io/badge/Burp%20Suite-334155?style=flat-square&logo=burpsuite)

## NetworkWalks cybersecurity labs

| NetworkWalks internship | Focus |
| --- | --- |
| [Week 1](https://github.com/PhenyoMB/networkwalks-cybersecurity-week1-lab) | Virtualisation and lab network configuration |
| [Week 2](https://github.com/PhenyoMB/-networkwalks-cybersecurity-week2-lab) | OSINT, domain reconnaissance and network discovery |
| [Week 3](https://github.com/PhenyoMB/networkwalks-cybersecurity-week3-lab-) | Password security and controlled password recovery |
| [Week 4](https://github.com/PhenyoMB/networkwalks-cybersecurity-week4-lab) | Black-box web application assessment and remediation reporting |

## Certifications and continuous learning

![AZ-900](https://img.shields.io/badge/AZ--900-Azure%20Fundamentals-176B9C?style=flat-square)
![SC-900](https://img.shields.io/badge/SC--900-Security%2C%20Compliance%20%26%20Identity%20Fundamentals-176B9C?style=flat-square)

I am currently preparing for the Microsoft SC-200 examination and developing my practical skills in security operations and detection engineering.

---

All security testing documented here is conducted in controlled or authorised learning environments. I distinguish observed evidence from assumptions and document limitations where telemetry is incomplete.

[Connect with me on LinkedIn](https://www.linkedin.com/in/phenyo-bareki/)
