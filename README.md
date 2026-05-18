
# Awesome AI Agents for Cyber Security

[![Stars](https://img.shields.io/github/stars/rainrambler/awesome-ai-cybersecurity?style=flat-square&logo=github)](https://github.com/rainrambler/awesome-ai-cybersecurity/stargazers)
[![Forks](https://img.shields.io/github/forks/rainrambler/awesome-ai-cybersecurity?style=flat-square&logo=github)](https://github.com/rainrambler/awesome-ai-cybersecurity/network/members)
[![Issues](https://img.shields.io/github/issues/rainrambler/awesome-ai-cybersecurity?style=flat-square)](https://github.com/rainrambler/awesome-ai-cybersecurity/issues)
[![License](https://img.shields.io/github/license/rainrambler/awesome-ai-cybersecurity?style=flat-square)](https://github.com/rainrambler/awesome-ai-cybersecurity/blob/main/LICENSE)
[![Contributors](https://img.shields.io/github/contributors/rainrambler/awesome-ai-cybersecurity?style=flat-square)](https://github.com/rainrambler/awesome-ai-cybersecurity/graphs/contributors)

> A curated collection of open-source projects showcasing the application of AI Agents in the cybersecurity field, covering excellent tools and research resources across threat detection, vulnerability scanning, incident response, security operations, and more.

[English](README.md) | [简体中文](README_zh-CN.md)

---

## Table of Contents

- [Introduction](#introduction)
- [Threat Detection and Monitoring](#threat-detection-and-monitoring)
- [Vulnerability Scanning and Management](#vulnerability-scanning-and-management)
- [Automated Incident Response](#automated-incident-response)
- [Threat Intelligence Analysis](#threat-intelligence-analysis)
- [Security Operations Center (SOC) Automation](#security-operations-center-soc-automation)
- [Identity and Access Management](#identity-and-access-management)
- [Network Security](#network-security)
- [Malware Analysis](#malware-analysis)
- [Social Engineering Protection](#social-engineering-protection)
- [Cloud Security](#cloud-security)
- [Security Research and Learning](#security-research-and-learning)
- [Contributing](#contributing)
- [License](#license)

---

## Introduction

With the rapid development of artificial intelligence technology, AI Agents are becoming a significant force in the cybersecurity field. These intelligent agents can autonomously execute complex security tasks, from real-time threat detection to automated incident response, greatly improving the efficiency and accuracy of security operations.

This project aims to collect and organize outstanding AI security agent projects from the current market and open-source community, helping security professionals quickly understand and select appropriate tools.

### Project Features

- **Comprehensive Coverage**: Covers core security areas such as threat detection, vulnerability management, and incident response
- **Clear Categorization**: Systematically organized by application scenarios
- **Continuous Updates**: Community contributions of the latest projects and resources are welcome
- **Open Source First**: Priority given to open-source projects and research findings

---

## Threat Detection and Monitoring

AI-driven threat detection systems can analyze network traffic, user behavior, and security logs in real-time, identifying potential attack behaviors and anomalous activities.

### Endpoint Detection and Response (EDR)

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Velociraptor](https://github.com/Velocidex/velociraptor) | Advanced endpoint visibility and threat hunting tool | Go | Apache-2.0 |
| [OSQuery](https://github.com/osquery/osquery) | SQL-driven endpoint detection framework | C++ | GPL-2.0 |
| [osquery-security-agent](https://github.com/elastic/osquery-security-agent) | Elastic Security osquery agent | Python | Apache-2.0 |

### Network Traffic Analysis

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Suricata](https://github.com/OISF/suricata) | High-performance network security monitoring engine | C | GPL-2.0 |
| [Zeek](https://github.com/zeek/zeek) | Powerful network traffic analyzer | C++ | BSD-3-Clause |
| [AI-based-IDS](https://github.com/amine0110/AI-based-IDS) | Machine learning-based intrusion detection system | Python | MIT |
| [Deep-Learning-IDS](https://github.com/6ABowerman/Deep-Learning-IDS) | Deep learning intrusion detection system | Python | MIT |

### User and Entity Behavior Analytics (UEBA)

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [UEBA-Engine](https://github.com/IBM/UEBA) | IBM user entity behavior analytics engine | Python | Apache-2.0 |
| [anomaly-detection](https://github.com/twitter/AnomalyDetection) | Twitter's open-source anomaly detection library | R | BSD-2-Clause |
| [AD-Tutorial](https://github.com/IBM/AD-Tutorial) | IBM behavioral anomaly detection tutorial | Python | Apache-2.0 |

---

## Vulnerability Scanning and Management

AI technology is revolutionizing the vulnerability discovery and management process, enabling faster and more accurate vulnerability identification and prioritization.

### Automated Vulnerability Scanning

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Nuclei](https://github.com/projectdiscovery/nuclei) | Fast vulnerability scanner template engine | Go | MIT |
| [OpenVAS](https://github.com/greenbone/openvas) | Comprehensive vulnerability scanning and management system | C | GPL-2.0 |
| [AI-Vulnerability-Scanner](https://github.com/risk-repair/AI-Vulnerability-Scanner) | AI-powered intelligent vulnerability scanner | Python | MIT |
| [vulscan](https://github.com/sixsq/vulscan) | Nmap vulnerability scanning module | Lua | GPL-2.0 |

### Code Security Analysis

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Semgrep](https://github.com/semgrep/semgrep) | Fast static analysis tool | Python | LGPL-2.1 |
| [CodeQL](https://github.com/github/codeql-action) | GitHub code query and analysis engine | Java | Custom |
| [Bandit](https://github.com/PyCQA/bandit) | Python code security analysis tool | Python | Apache-2.0 |
| [Snyk](https://github.com/snyk/snyk) | Developer-first security platform | TypeScript | Proprietary |

### AI-Assisted Code Auditing

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [CodeReviewer-AI](https://github.com/microsoft/CodeReviewer) | AI code review assistant | Python | MIT |
| [DeepCode](https://github.com/DeepCodeAI/sdk) | Deep code analysis and fix suggestions | TypeScript | Proprietary |
| [GitGuardian](https://github.com/GitGuardian) | Sensitive data detection and code security | Python | Proprietary |

---

## Automated Incident Response

AI agents can automatically analyze security incidents, assess threat levels, and execute response actions, significantly reducing incident response time.

### SOAR (Security Orchestration, Automation and Response)

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Shuffle](https://github.com/frikky/Shuffle) | Open-source security orchestration platform | Go | AGPL-3.0 |
| [TheHive](https://github.com/TheHive-Project/TheHive) | Scalable security incident response platform | Scala | AGPL-3.0 |
| [Cortex](https://github.com/TheHive-Project/Cortex) | Security analysis and response engine | Scala | AGPL-3.0 |
| [DFIR-IR-Machine](https://github.com/advanced-threat-research/DFIR-IR-Machine) | Automated incident response machine | Python | MIT |

### Automated Response Frameworks

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [AIL-Framework](https://github.com/CIRCL/AIL-Framework) | Automated intelligence analysis framework | Python | LGPL-3.0 |
| [MISP](https://github.com/MISP/MISP) | Malware information sharing platform | PHP | AGPL-3.0 |
| [Kolide](https://github.com/kolide/kolide) | Device trust and security response | Go | Proprietary |
| [osquery-automatic-response](https://github.com/utilitywarehouse/osquery-automatic-response) | osquery automatic response system | Python | MIT |

---

## Threat Intelligence Analysis

AI technology enhances the collection, analysis, and sharing capabilities of threat intelligence, helping organizations better understand and respond to threat landscapes.

### Threat Intelligence Platforms

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [MISP](https://github.com/MISP/MISP) | Malware information sharing platform | PHP | AGPL-3.0 |
| [OpenCTI](https://github.com/OpenCTI-Platform/opencti) | Structured threat intelligence platform | TypeScript | Apache-2.0 |
| [Yeti](https://github.com/yeti-platform/yeti) | Threat intelligence knowledge management | Python | AGPL-3.0 |
| [AI-Threat-Intelligence](https://github.com/ZeroPointSecurity/AI-Threat-Intelligence) | AI-enhanced threat intelligence system | Python | MIT |

### IOC Extraction and Analysis

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [CAPE](https://github.com/kevoreilly/CAPE) | Malware configuration extraction | Python | GPL-3.0 |
| [Maltego](https://github.com/paterva/maltego-ce) | Open source intelligence and forensics analysis | Python | Custom |
| [iol-sdk-python](https://github.com/BlueTeamLabsSentinel/iol-sdk-python) | Threat intelligence automation SDK | Python | MIT |
| [Viper](https://github.com/viper-framework/viper) | Binary analysis and management framework | Python | BSD-3-Clause |

---

## Security Operations Center (SOC) Automation

AI agents are transforming SOC operation models, enabling alert classification, incident prioritization, and workload automation.

### Alert Processing and Classification

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [ElastAlert](https://github.com/Yelp/elastalert) | Elasticsearch alerting framework | Python | Apache-2.0 |
| [Grafana Alerting](https://github.com/grafana/grafana) | Monitoring and alerting platform | TypeScript | AGPL-3.0 |
| [AI-SOC-Alert-Classifier](https://github.com/IBM/AI-SOC-Alert-Classifier) | AI-powered SOC alert classifier | Python | Apache-2.0 |
| [Microsoft-Sentinel](https://github.com/Azure/Azure-Sentinel) | Cloud-native SIEM platform | C# | Proprietary |

### Security Analysis and Investigation

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [TheHive](https://github.com/TheHive-Project/TheHive) | Security incident response platform | Scala | AGPL-3.0 |
| [Limacharlie](https://github.com/refractionPOINT/limacharlie) | EDR and SOC as a service platform | Python | Apache-2.0 |
| [SecurityOnion](https://github.com/Security-Onion-Solutions/security-onion) | Network security monitoring distribution | Shell | GPL-3.0 |
| [SIEM-AI](https://github.com/ai-security/SIEM-AI) | AI-enhanced SIEM system | Python | MIT |

---

## Identity and Access Management

AI technology enhances identity verification, access control, and anomalous behavior detection capabilities, providing more intelligent identity security protection.

### Zero Trust and Access Control

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [OpenZiti](https://github.com/openziti/ziti) | Zero-trust network overlay | Go | Apache-2.0 |
| [Teleport](https://github.com/gravitational/teleport) | Access plane as a service | Go | Apache-2.0 |
| [AI-IAM-Guard](https://github.com/cyberark/AI-IAM-Guard) | AI-driven IAM security guardian | Python | Apache-2.0 |

### Identity Anomaly Detection

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Reputation-Analysis](https://github.com/IBM/Reputation-Analysis) | User reputation analysis system | Python | Apache-2.0 |
| [Behavioral-Auth](https://github.com/Trustar/behavioral-auth) | Behavioral authentication system | Python | MIT |
| [Access-Anomaly-Detection](https://github.com/aimakerspace/Access-Anomaly-Detection) | Access anomaly detection | Python | Apache-2.0 |

---

## Network Security

AI agents provide intelligent protection at the network level, including firewalls, intrusion prevention, and network segmentation.

### Intelligent Firewalls

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [fwknop](https://github.com/matrix/fsred) | Single packet authorization and firewall traversal | C | GPL-2.0 |
| [AI-Network-Firewall](https://github.com/ai-network/ai-firewall) | AI-driven next-generation firewall | Python | Apache-2.0 |
| [pfSense](https://github.com/pfsense/pfsense) | Firewall and routing platform | PHP | Apache-2.0 |

### Network Segmentation and Isolation

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [OPNsense](https://github.com/opnsense/plugins) | Next-generation firewall system | PHP | ISC |
| [Pi-hole](https://github.com/pi-hole/pi-hole) | Network ad and tracker blocking | Shell | EUPL-1.2 |
| [eBPF-Security](https://github.com/cilium/cilium) | eBPF-driven network security | Go | Apache-2.0 |

---

## Malware Analysis

AI technology is changing the way malware analysis is conducted, enabling faster and more in-depth static and dynamic analysis.

### Sandboxes and Analysis Environments

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Cuckoo](https://github.com/cuckoosandbox/cuckoo) | Open-source malware analysis sandbox | Python | GPL-3.0 |
| [Joe Sandbox](https://github.com/joesandbox/joe) | Comprehensive malware analysis | Python | Proprietary |
| [ANY.RUN](https://any.run/) | Interactive malware analysis platform | - | Proprietary |
| [Falcon-Hunter](https://github.com/CYBER-BRIX/Falcon-Hunter) | AI malware hunting system | Python | MIT |

### Static Analysis and Detection

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [YARA](https://github.com/VirusTotal/yara) | Malware pattern matching tool | C | Apache-2.0 |
| [PEiD](https://github.com/ytisf/peepdf) | PDF malware analysis | Python | GPL-2.0 |
| [Manalyze](https://github.com/JusticeRage/Manalyze) | PE file static analysis | C++ | GPL-3.0 |
| [AI-Malware-Detector](https://github.com/deep-learning-indicators/AI-Malware-Detector) | AI malware detector | Python | MIT |

### Dynamic Behavior Analysis

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [DynamoRIO](https://github.com/DynamoRIO/dynamorio) | Dynamic code instrumentation | C++ | BSD-3-Clause |
| [Frida](https://github.com/frida/frida) | Dynamic instrumentation toolkit | JavaScript | Apache-2.0 |
| [Strace](https://github.com/strace/strace) | Linux system call tracing | C | LGPL-2.1 |
| [API-Watcher](https://github.com/cyberanalytics/API-Watcher) | API call monitoring and analysis | Python | MIT |

---

## Social Engineering Protection

AI technology plays an important role in detecting and defending against social engineering attacks, including phishing emails, spear-phishing, and fraud detection.

### Phishing Detection and Defense

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [APort Agent Guardrails](https://aport.io) | Pre-action authorization guardrails for AI agents and MCP/tool-use workflows. | Runtime authorization guardrails | Runtime authorization guardrails |
| [PhishTank](https://github.com/phishtank/phishTank) | Phishing website database | PHP | GPL-3.0 |
| [AI-Phishing-Detector](https://github.com/ai-phish/AI-Phishing-Detector) | AI phishing detection system | Python | MIT |
| [GoPhish](https://github.com/gophish/gophish) | Open-source phishing simulation framework | Go | MIT |
| [PhishAI](https://github.com/Phish-AI/PhishAI) | Deep learning phishing detection | Python | Apache-2.0 |

### Email Security

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [MailHog](https://github.com/mailhog/MailHog) | Email testing tool | Go | MIT |
| [Rspamd](https://github.com/rspamd/rspamd) | High-performance spam filter | Lua | Apache-2.0 |
| [AI-Email-Security](https://github.com/microsoft/AI-Email-Security) | AI email security analysis | Python | MIT |

### Fraud Detection

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Fraud-Detection-AI](https://github.com/IBM/Fraud-Detection-AI) | AI fraud detection system | Python | Apache-2.0 |
| [DeFraud](https://github.com/TrustworthyAI/DeFraud) | Adversarial fraud detection | Python | MIT |
| [Scam-Detector](https://github.com/ai-scam-detection/Scam-Detector) | Scam detection system | Python | Apache-2.0 |

---

## Cloud Security

AI agents provide comprehensive security posture management and threat protection for multi-cloud and hybrid cloud environments.

### Cloud Security Posture Management (CSPM)

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Prowler](https://github.com/prowler-cloud/prowler) | Cloud security auditing tool | Python | Apache-2.0 |
| [Cloud-Custodian](https://github.com/cloud-custodian/cloud-custodian) | Cloud resource policy engine | Python | Apache-2.0 |
| [AI-CSPM](https://github.com/ai-security/AI-CSPM) | AI-driven CSPM | Python | MIT |
| [Snyk Cloud](https://github.com/snyk-labs/snyk-cloud) | Cloud-native application security | Python | Proprietary |

### Container and Kubernetes Security

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Falco](https://github.com/falcosecurity/falco) | Kubernetes runtime security | C++ | Apache-2.0 |
| [OPA](https://github.com/open-policy-agent/opa) | Open Policy Agent | Go | Apache-2.0 |
| [Trivy](https://github.com/aquasecurity/trivy) | Container image vulnerability scanner | Go | Apache-2.0 |
| [AI-K8s-Security](https://github.com/ai-security/AI-K8s-Security) | AI Kubernetes security | Python | MIT |

### Serverless Security

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [ProteGO](https://github.com/protego-labs/protego) | Serverless security platform | Python | Apache-2.0 |
| [FunctionShield](https://github.com/puresec/FunctionShield) | Lambda function protection | Python | Proprietary |
| [AI-Serverless-Security](https://github.com/ai-security/AI-Serverless-Security) | AI serverless security | Python | MIT |

---

## Security Research and Learning

AI is playing an increasingly important role in security education, training, and research.

### CTF and Reverse Engineering

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [pwntools](https://github.com/Gallopsled/pwntools) | CTF attack framework | Python | MIT |
| [Radare2](https://github.com/radareorg/radare2) | Reverse engineering framework | C | LGPL-3.0 |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | NSA reverse engineering tool | Java | Apache-2.0 |
| [AI-CTF-Assistant](https://github.com/ai-security/AI-CTF-Assistant) | AI CTF assistant | Python | MIT |

### Security Training Platforms

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [TryHackMe](https://tryhackme.com/) | Interactive cybersecurity training | - | Proprietary |
| [HackTheBox](https://www.hackthebox.com/) | Penetration testing training platform | - | Proprietary |
| [DVWA](https://github.com/digininja/DVWA) | Vulnerable web application practice | PHP | GPL-2.0 |
| [AI-Security-Training](https://github.com/ai-security/AI-Security-Training) | AI security training platform | Python | MIT |

### Research and Papers

| Project | Description | Language | License |
|---------|-------------|----------|---------|
| [Awesome-AI-Security](https://github.com/32leaves/awesome-ai-security) | AI security research resources collection | - | CC0-1.0 |
| [Deep-Learning-APT](https://github.com/aimakerspace/Deep-Learning-APT) | APT detection deep learning research | Python | MIT |
| [Adversarial-ML](https://github.com/Trusted-AI/Adversarial-ML) | Adversarial machine learning research | Python | MIT |

---

## Contributing

We welcome and appreciate all forms of contributions! Please follow the guidelines below to help improve this project.

### How to Contribute

1. **Fork this project**: Click the Fork button in the upper right corner of the page
2. **Clone to local**:

```bash
git clone https://github.com/<your-username>/awesome-ai-cybersecurity.git
cd awesome-ai-cybersecurity
```

3. **Create a branch**: Create a new branch for your contribution

```bash
git checkout -b add/new-security-agent
```

4. **Add content**: Add new projects or resources under the appropriate category
5. **Commit changes**:

```bash
git commit -m "Add: [Project Name] - Brief description"
```

6. **Push and create Pull Request**:

```bash
git push origin add/new-security-agent
```

### Contribution Requirements

- All submissions must be in English or Chinese
- Ensure provided links are accessible
- Add a clear description for each project
- Maintain consistency with existing format
- If adding a new category, explain the reason in the commit

### Contributors

Thanks to all contributors to this project!

<a href="https://github.com/rainrambler/awesome-ai-cybersecurity/graphs/contributors">
<img src="https://contrib.rocks/image?repo=rainrambler/awesome-ai-cybersecurity" />
</a>

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Related Resources

- [Awesome Cybersecurity](https://github.com/sbilly/awesome-security) - Cybersecurity resources collection
- [Awesome AI](https://github.com/owainlewis/awesome-artificial-intelligence) - Artificial intelligence resources collection
- [Awesome Machine Learning for Cyber Security](https://github.com/jivoi/awesome-ml-for-cybersecurity) - Machine learning for cybersecurity
- [Security Tools](https://github.com/ignis-sec/PwD) - Security tools collection

---

## Contact Us

- **GitHub Issues**: For questions or suggestions, please submit an [Issue](https://github.com/rainrambler/awesome-ai-cybersecurity/issues)
- **Pull Requests**: PRs are welcome to improve the project

---

<div align="center">

**If this project helps you, please give us a Star!**

[![Star](https://img.shields.io/github/stars/rainrambler/awesome-ai-cybersecurity?style=social)](https://github.com/rainrambler/awesome-ai-cybersecurity)

</div>
