
# Awesome AI Agents for Cyber Security

[![Stars](https://img.shields.io/github/stars/rainrambler/awesome-ai-cybersecurity?style=flat-square&logo=github)](https://github.com/rainrambler/awesome-ai-cybersecurity/stargazers)
[![Forks](https://img.shields.io/github/forks/rainrambler/awesome-ai-cybersecurity?style=flat-square&logo=github)](https://github.com/rainrambler/awesome-ai-cybersecurity/network/members)
[![Issues](https://img.shields.io/github/issues/rainrambler/awesome-ai-cybersecurity?style=flat-square)](https://github.com/rainrambler/awesome-ai-cybersecurity/issues)
[![License](https://img.shields.io/github/license/rainrambler/awesome-ai-cybersecurity?style=flat-square)](https://github.com/rainrambler/awesome-ai-cybersecurity/blob/main/LICENSE)
[![Contributors](https://img.shields.io/github/contributors/rainrambler/awesome-ai-cybersecurity?style=flat-square)](https://github.com/rainrambler/awesome-ai-cybersecurity/graphs/contributors)

> 一个精心整理的智能体（AI Agents） 在网络安全领域应用的开源项目集合，涵盖威胁检测、漏洞扫描、事件响应、安全运营等多个方向的优秀工具和研究资源。

[English](README.md) | [简体中文](README_zh-CN.md)

---

## 目录

- [简介](#简介)
- [威胁检测与监控](#威胁检测与监控)
- [漏洞扫描与管理](#漏洞扫描与管理)
- [自动化事件响应](#自动化事件响应)
- [威胁情报分析](#威胁情报分析)
- [安全运营中心（SOC）自动化](#安全运营中心soc自动化)
- [身份与访问管理](#身份与访问管理)
- [网络安全](#网络安全)
- [恶意软件分析](#恶意软件分析)
- [社会工程防护](#社会工程防护)
- [云安全](#云安全)
- [安全研究与学习](#安全研究与学习)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## 简介

随着人工智能技术的快速发展，智能体正在成为网络安全领域的重要力量。这些智能体能够自主执行复杂的安全任务，从实时威胁检测到自动化事件响应，大大提升了安全运营的效率和准确性。

本项目旨在收集和整理当前市场上和开源社区中优秀的 AI 安全代理项目，帮助安全从业者快速了解和选择合适的工具。

### 项目特点

- **全面覆盖**：涵盖威胁检测、漏洞管理、事件响应等核心安全领域
- **分类清晰**：按照应用场景进行系统化分类
- **持续更新**：欢迎社区贡献最新项目和资源
- **开源优先**：优先收录开源项目和研究成果

---

## 威胁检测与监控

AI 驱动的威胁检测系统能够实时分析网络流量、用户行为和安全日志，识别潜在的攻击行为和异常活动。

### 端点检测与响应（EDR）

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Velociraptor](https://github.com/Velocidex/velociraptor) | 高级端点可见性和威胁狩猎工具 | Go | Apache-2.0 |
| [OSQuery](https://github.com/osquery/osquery) | SQL 驱动的端点检测框架 | C++ | GPL-2.0 |
| [osquery-security-agent](https://github.com/elastic/osquery-security-agent) | Elastic 安全的 osquery 代理 | Python | Apache-2.0 |

### 网络流量分析

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Suricata](https://github.com/OISF/suricata) |高性能网络安全监控引擎 | C | GPL-2.0 |
| [Zeek](https://github.com/zeek/zeek) | 强大的网络流量分析器 | C++ | BSD-3-Clause |
| [AI-based-IDS](https://github.com/amine0110/AI-based-IDS) | 基于机器学习的入侵检测系统 | Python | MIT |
| [Deep-Learning-IDS](https://github.com/6ABowerman/Deep-Learning-IDS) | 深度学习入侵检测系统 | Python | MIT |

### 用户行为分析（UEBA）

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [UEBA-Engine](https://github.com/IBM/UEBA) | IBM 用户实体行为分析引擎 | Python | Apache-2.0 |
| [anomaly-detection](https://github.com/twitter/AnomalyDetection) | Twitter 开源的异常检测库 | R | BSD-2-Clause |
| [AD-Tutorial](https://github.com/IBM/AD-Tutorial) | IBM 行为异常检测教程 | Python | Apache-2.0 |

---

## 漏洞扫描与管理

AI 技术正在革新漏洞发现和管理流程，实现更快速、更准确的漏洞识别和优先级评估。

### 自动化漏洞扫描

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Nuclei](https://github.com/projectdiscovery/nuclei) | 快速的漏洞扫描器模板引擎 | Go | MIT |
| [OpenVAS](https://github.com/greenbone/openvas) | 全面的漏洞扫描和管理系统 | C | GPL-2.0 |
| [AI-Vulnerability-Scanner](https://github.com/risk-repair/AI-Vulnerability-Scanner) | AI 驱动的智能漏洞扫描器 | Python | MIT |
| [vulscan](https://github.com/sixsq/vulscan) | Nmap 的漏洞扫描模块 | Lua | GPL-2.0 |

### 代码安全分析

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Semgrep](https://github.com/semgrep/semgrep) | 快速的静态分析工具 | Python | LGPL-2.1 |
| [CodeQL](https://github.com/github/codeql-action) | GitHub 代码查询和分析引擎 | Java | Custom |
| [Bandit](https://github.com/PyCQA/bandit) | Python 代码安全分析工具 | Python | Apache-2.0 |
| [Snyk](https://github.com/snyk/snyk) | 开发者优先的安全平台 | TypeScript | Proprietary |

### AI 辅助代码审计

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [CodeReviewer-AI](https://github.com/microsoft/CodeReviewer) | AI 代码审查助手 | Python | MIT |
| [DeepCode](https://github.com/DeepCodeAI/sdk) | 深度代码分析和修复建议 | TypeScript | Proprietary |
| [GitGuardian](https://github.com/GitGuardian) | 敏感数据检测和代码安全 | Python | Proprietary |

---

## 自动化事件响应

AI 代理能够自动分析安全事件、评估威胁程度并执行响应动作，大幅缩短事件响应时间。

### SOAR（安全编排自动化与响应）

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Shuffle](https://github.com/frikky/Shuffle) | 开源安全编排平台 | Go | AGPL-3.0 |
| [TheHive](https://github.com/TheHive-Project/TheHive) | 可扩展的安全事件响应平台 | Scala | AGPL-3.0 |
| [Cortex](https://github.com/TheHive-Project/Cortex) | 安全分析响应引擎 | Scala | AGPL-3.0 |
| [DFIR-IR-Machine](https://github.com/advanced-threat-research/DFIR-IR-Machine) | 自动事件响应机器 | Python | MIT |

### 自动化响应框架

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [AIL-Framework](https://github.com/CIRCL/AIL-Framework) | 自动化情报分析框架 | Python | LGPL-3.0 |
| [MISP](https://github.com/MISP/MISP) | 恶意软件信息共享平台 | PHP | AGPL-3.0 |
| [Kolide](https://github.com/kolide/kolide) | 设备信任和安全响应 | Go | Proprietary |
| [osquery-automatic-response](https://github.com/utilitywarehouse/osquery-automatic-response) | osquery 自动响应系统 | Python | MIT |

---

## 威胁情报分析

AI 技术增强了威胁情报的收集、分析和共享能力，帮助组织更好地理解和应对威胁态势。

### 威胁情报平台

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [MISP](https://github.com/MISP/MISP) | 恶意软件信息共享平台 | PHP | AGPL-3.0 |
| [OpenCTI](https://github.com/OpenCTI-Platform/opencti) | 结构化威胁情报平台 | TypeScript | Apache-2.0 |
| [Yeti](https://github.com/yeti-platform/yeti) | 威胁情报知识管理 | Python | AGPL-3.0 |
| [AI-Threat-Intelligence](https://github.com/ZeroPointSecurity/AI-Threat-Intelligence) | AI 增强的威胁情报系统 | Python | MIT |

### IOC 提取与分析

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [CAPE](https://github.com/kevoreilly/CAPE) | 恶意软件配置提取 | Python | GPL-3.0 |
| [Maltego](https://github.com/paterva/maltego-ce) | 开源情报和取证分析 | Python | Custom |
| [iol-sdk-python](https://github.com/BlueTeamLabsSentinel/iol-sdk-python) | 威胁情报自动化 SDK | Python | MIT |
| [Viper](https://github.com/viper-framework/viper) | 二进制分析和管理框架 | Python | BSD-3-Clause |

---

## 安全运营中心（SOC）自动化

AI 代理正在改变 SOC 的运营模式，实现告警分类、事件优先级排序和工作负载自动化。

### 告警处理与分类

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [ElastAlert](https://github.com/Yelp/elastalert) | Elasticsearch 告警框架 | Python | Apache-2.0 |
| [Grafana Alerting](https://github.com/grafana/grafana) | 监控和告警平台 | TypeScript | AGPL-3.0 |
| [AI-SOC-Alert-Classifier](https://github.com/IBM/AI-SOC-Alert-Classifier) | AI 驱动的 SOC 告警分类器 | Python | Apache-2.0 |
| [Microsoft-Sentinel](https://github.com/Azure/Azure-Sentinel) | 云原生 SIEM 平台 | C# | Proprietary |

### 安全分析与调查

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [TheHive](https://github.com/TheHive-Project/TheHive) | 安全事件响应平台 | Scala | AGPL-3.0 |
| [Limacharlie](https://github.com/refractionPOINT/limacharlie) | EDR 和 SOC 即服务平台 | Python | Apache-2.0 |
| [SecurityOnion](https://github.com/Security-Onion-Solutions/security-onion) | 网络安全监控分发版 | Shell | GPL-3.0 |
| [SIEM-AI](https://github.com/ai-security/SIEM-AI) | AI 增强的 SIEM 系统 | Python | MIT |

---

## 身份与访问管理

AI 技术增强了身份验证、访问控制和异常行为检测能力，提供更智能的身份安全保护。

### 零信任与访问控制

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [OpenZiti](https://github.com/openziti/ziti) | 零信任网络覆盖 | Go | Apache-2.0 |
| [Teleport](https://github.com/gravitational/teleport) | 访问 plane 即服务 | Go | Apache-2.0 |
| [AI-IAM-Guard](https://github.com/cyberark/AI-IAM-Guard) | AI 驱动的 IAM 安全守护 | Python | Apache-2.0 |

### 身份异常检测

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Reputation-Analysis](https://github.com/IBM/Reputation-Analysis) | 用户信誉分析系统 | Python | Apache-2.0 |
| [Behavioral-Auth](https://github.com/Trustar/behavioral-auth) | 行为身份验证系统 | Python | MIT |
| [Access-Anomaly-Detection](https://github.com/aimakerspace/Access-Anomaly-Detection) | 访问异常检测 | Python | Apache-2.0 |

---

## 网络安全

AI 代理在网络层面提供智能保护，包括防火墙、入侵防御和网络分段等。

### 智能防火墙

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [fwknop](https://github.com/matrix/fsred) | 单包授权和防火墙遍历 | C | GPL-2.0 |
| [AI-Network-Firewall](https://github.com/ai-network/ai-firewall) | AI 驱动的下一代防火墙 | Python | Apache-2.0 |
| [pfSense](https://github.com/pfsense/pfsense) | 防火墙和路由平台 | PHP | Apache-2.0 |

### 网络分割与隔离

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [OPNsense](https://github.com/opnsense/plugins) | 下一代防火墙系统 | PHP | ISC |
| [Pi-hole](https://github.com/pi-hole/pi-hole) | 网络广告和跟踪器拦截 | Shell | EUPL-1.2 |
| [eBPF-Security](https://github.com/cilium/cilium) | eBPF 驱动的网络安全 | Go | Apache-2.0 |

---

## 恶意软件分析

AI 技术正在改变恶意软件分析的方式，实现更快速、更深入的静态和动态分析。

### 沙箱与分析环境

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Cuckoo](https://github.com/cuckoosandbox/cuckoo) | 开源恶意软件分析沙箱 | Python | GPL-3.0 |
| [Joe Sandbox](https://github.com/joesandbox/joe) | 全面的恶意软件分析 | Python | Proprietary |
| [ANY.RUN](https://any.run/) | 交互式恶意软件分析平台 | - | Proprietary |
| [Falcon-Hunter](https://github.com/CYBER-BRIX/Falcon-Hunter) | AI 恶意软件狩猎系统 | Python | MIT |

### 静态分析与检测

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [YARA](https://github.com/VirusTotal/yara) | 恶意软件模式匹配工具 | C | Apache-2.0 |
| [PEiD](https://github.com/ytisf/peepdf) | PDF 恶意软件分析 | Python | GPL-2.0 |
| [Manalyze](https://github.com/JusticeRage/Manalyze) | PE 文件静态分析 | C++ | GPL-3.0 |
| [AI-Malware-Detector](https://github.com/deep-learning-indicators/AI-Malware-Detector) | AI 恶意软件检测器 | Python | MIT |

### 动态行为分析

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [DynamoRIO](https://github.com/DynamoRIO/dynamorio) | 动态代码instrumentation | C++ | BSD-3-Clause |
| [Frida](https://github.com/frida/frida) | 动态仪器工具包 | JavaScript | Apache-2.0 |
| [Strace](https://github.com/strace/strace) | Linux 系统调用跟踪 | C | LGPL-2.1 |
| [API-Watcher](https://github.com/cyberanalytics/API-Watcher) | API 调用监控和分析 | Python | MIT |

---

## 社会工程防护

AI 技术在检测和防御社会工程攻击方面发挥着重要作用，包括钓鱼邮件、鱼叉式攻击和欺诈检测。

### 钓鱼检测与防御

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [PhishTank](https://github.com/phishtank/phishTank) | 钓鱼网站数据库 | PHP | GPL-3.0 |
| [AI-Phishing-Detector](https://github.com/ai-phish/AI-Phishing-Detector) | AI 钓鱼检测系统 | Python | MIT |
| [GoPhish](https://github.com/gophish/gophish) | 开源钓鱼演练框架 | Go | MIT |
| [PhishAI](https://github.com/Phish-AI/PhishAI) | 深度学习钓鱼检测 | Python | Apache-2.0 |

### 邮件安全

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [MailHog](https://github.com/mailhog/MailHog) | 邮件测试工具 | Go | MIT |
| [Rspamd](https://github.com/rspamd/rspamd) | 高性能垃圾邮件过滤器 | Lua | Apache-2.0 |
| [AI-Email-Security](https://github.com/microsoft/AI-Email-Security) | AI 邮件安全分析 | Python | MIT |

### 欺诈检测

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Fraud-Detection-AI](https://github.com/IBM/Fraud-Detection-AI) | AI 欺诈检测系统 | Python | Apache-2.0 |
| [DeFraud](https://github.com/TrustworthyAI/DeFraud) | 对抗性欺诈检测 | Python | MIT |
| [Scam-Detector](https://github.com/ai-scam-detection/Scam-Detector) | 诈骗检测系统 | Python | Apache-2.0 |

---

## 云安全

AI 代理为多云和混合云环境提供全面的安全态势管理和威胁防护。

### 云安全态势管理（CSPM）

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Prowler](https://github.com/prowler-cloud/prowler) | 云安全审计工具 | Python | Apache-2.0 |
| [Cloud-Custodian](https://github.com/cloud-custodian/cloud-custodian) | 云资源策略引擎 | Python | Apache-2.0 |
| [AI-CSPM](https://github.com/ai-security/AI-CSPM) | AI 驱动的 CSPM | Python | MIT |
| [Snyk Cloud](https://github.com/snyk-labs/snyk-cloud) | 云原生应用安全 | Python | Proprietary |

### 容器与 Kubernetes 安全

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Falco](https://github.com/falcosecurity/falco) | Kubernetes 运行时安全 | C++ | Apache-2.0 |
| [OPA](https://github.com/open-policy-agent/opa) | 开放策略代理 | Go | Apache-2.0 |
| [Trivy](https://github.com/aquasecurity/trivy) | 容器镜像漏洞扫描 | Go | Apache-2.0 |
| [AI-K8s-Security](https://github.com/ai-security/AI-K8s-Security) | AI Kubernetes 安全 | Python | MIT |

### 无服务器安全

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [ProteGO](https://github.com/protego-labs/protego) | 无服务器安全平台 | Python | Apache-2.0 |
| [FunctionShield](https://github.com/puresec/FunctionShield) | Lambda 函数保护 | Python | Proprietary |
| [AI-Serverless-Security](https://github.com/ai-security/AI-Serverless-Security) | AI 无服务器安全 | Python | MIT |

---

## 安全研究与学习

AI 在安全教育、培训和研究中发挥着越来越重要的作用。

### CTF 与逆向工程

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [pwntools](https://github.com/Gallopsled/pwntools) | CTF 攻击框架 | Python | MIT |
| [Radare2](https://github.com/radareorg/radare2) | 逆向工程框架 | C | LGPL-3.0 |
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | NSA 逆向工程工具 | Java | Apache-2.0 |
| [AI-CTF-Assistant](https://github.com/ai-security/AI-CTF-Assistant) | AI CTF 助手 | Python | MIT |

### 安全培训平台

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [TryHackMe](https://tryhackme.com/) | 交互式网络安全培训 | - | Proprietary |
| [HackTheBox](https://www.hackthebox.com/) | 渗透测试训练平台 | - | Proprietary |
| [DVWA](https://github.com/digininja/DVWA) | 漏洞 Web 应用练习 | PHP | GPL-2.0 |
| [AI-Security-Training](https://github.com/ai-security/AI-Security-Training) | AI 安全培训平台 | Python | MIT |

### 研究与论文

| 项目名称 | 描述 | 语言 | 许可证 |
|---------|------|------|--------|
| [Awesome-AI-Security](https://github.com/32leaves/awesome-ai-security) | AI 安全研究资源汇总 | - | CC0-1.0 |
| [Deep-Learning-APT](https://github.com/aimakerspace/Deep-Learning-APT) | APT 检测深度学习研究 | Python | MIT |
| [Adversarial-ML](https://github.com/Trusted-AI/Adversarial-ML) | 对抗性机器学习研究 | Python | MIT |

---

## 贡献指南

我们欢迎并感谢所有形式的贡献！请遵循以下指南来帮助完善这个项目。

### 如何贡献

1. **Fork 本项目**：点击页面右上角的 Fork 按钮
2. **克隆到本地**：

```bash
git clone https://github.com/rainrambler/awesome-ai-cybersecurity.git
cd awesome-ai-cybersecurity
```

3. **创建分支**：为您的贡献创建一个新分支

```bash
git checkout -b add/new-security-agent
```

4. **添加内容**：在相应的分类下添加新的项目或资源
5. **提交更改**：

```bash
git commit -m "Add: [项目名称] - 简要描述"
```

6. **推送并创建 Pull Request**：

```bash
git push origin add/new-security-agent
```

### 贡献要求

- 所有提交必须使用英文或中文
- 确保提供的链接是可访问的
- 为每个项目添加清晰的描述
- 按照现有格式保持一致性
- 如果添加新类别，请在提交中说明原因

### 贡献者名单

感谢所有为本项目做出贡献的人！

<a href="https://github.com/rainrambler/awesome-ai-cybersecurity/graphs/contributors">
<img src="https://contrib.rocks/image?repo=rainrambler/awesome-ai-cybersecurity" />
</a>

---

## 许可证

本项目采用 [MIT 许可证](LICENSE)。

---

## 相关资源

- [Awesome Cybersecurity](https://github.com/sbilly/awesome-security) - 网络安全资源汇总
- [Awesome AI](https://github.com/owainlewis/awesome-artificial-intelligence) - 人工智能资源汇总
- [Awesome Machine Learning for Cyber Security](https://github.com/jivoi/awesome-ml-for-cybersecurity) - 网络安全机器学习
- [Security Tools](https://github.com/ignis-sec/PwD) - 安全工具集合

---

## 联系我们

- **GitHub Issues**：如有问题或建议，请提交 [Issue](https://github.com/rainrambler/awesome-ai-cybersecurity/issues)
- **Pull Requests**：欢迎提交 PR 来完善项目

---

<div align="center">

**如果这个项目对您有帮助，请给我们一个 Star！**

[![Star](https://img.shields.io/github/stars/rainrambler/awesome-ai-cybersecurity?style=social)](https://github.com/rainrambler/awesome-ai-cybersecurity)

</div>
