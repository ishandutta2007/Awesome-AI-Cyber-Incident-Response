![Awesome AI Cyber Incident Response Banner](assets/banner.svg)

# 🛡️ Awesome AI Cyber Incident Response

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top AI Cyber Incident Response, DFIR & Autonomous SOAR Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  
*Focused on AI-Powered Cyber Incident Response, Clean Room Ransomware Recovery, Autonomous SOAR & Digital Forensics (DFIR) Automation*  
**Last updated: January 2027**

This repository is the definitive curated directory of **enterprise SaaS platforms** and **open-source GitHub tools** for **AI Cyber Incident Response**. These solutions automate SOC alert triage and breach investigation, orchestrate isolated clean-room recovery environments, identify malware-free recovery points using threat intelligence, defend Active Directory/identity infrastructure, and execute AI-assisted Digital Forensics and Incident Response (DFIR) playbooks.



**Examples** include Cohesity RecoveryAgent, Rubrik Annapurna, Commvault Cleanroom Recovery, Veeam, Semperis, CrowdStrike Services, Mandiant, Palo Alto Cortex XSOAR, Tines, and Torq (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, agentic SOC triage over MCP, collaborative DFIR case management, rapid endpoint forensics, and automated SOAR playbooks — ideal for incident responders, SOC analysts, and cyber resilience engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global cyber incident response and AI-driven SOAR/cyber resilience market is estimated at **$45B–$55B+ annually** (spanning incident response services, SOAR, and cyber recovery). The sector is **moderately fragmented**: hyperscalers and major security/backup incumbents (Google/Mandiant, Palo Alto Networks, CrowdStrike, Cohesity, Rubrik, Veeam) capture enterprise-wide budgets, while agile AI-native automation and identity-recovery specialists (Torq, Tines, Semperis) win high-growth, best-of-breed workflows.

## 🏢 SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Mandiant (Google Cloud)](https://google.com)** | Frontline cyber incident response, breach investigation, and threat intelligence consulting powered by Google Threat Intelligence and AI-driven forensic triage. | Starts at ~$30,000/engagement (IR retainer / Google SecOps) | Free tier via Google Threat Intelligence / VirusTotal (500 lookups/day) | ~$400B+ parent rev (Alphabet / $5.4B Mandiant acq.) |
| **[Palo Alto Cortex XSOAR](https://paloaltonetworks.com)** | Enterprise Security Orchestration, Automation, and Response (SOAR) platform featuring AI-assisted incident lifecycle management, threat intelligence feeds, and thousands of automated playbooks. | Starts at ~$50,000/yr (Hosted SOAR base license) | 30-day free trial (Community Edition, up to 10,000 actions/mo) | ~$8.0B+ ARR (Palo Alto Networks) |
| **[CrowdStrike Services (Incident Response)](https://crowdstrike.com)** | Elite global incident response, compromise assessment, and adversary remediation services backed by Falcon telemetry and AI-assisted threat hunting. | Starts at ~$25,000/engagement (retainer / IR package) | 15-day free trial (Falcon Prevent / Insight, up to 10 endpoints) | ~$3.9B ARR |
| **[Veeam Data Platform (Cyber Secure)](https://veeam.com)** | Data resilience and ransomware recovery suite featuring AI-powered inline malware detection, automated clean-room validation via SureBackup, and orchestrated disaster recovery. | Starts at ~$600/yr (10-workload Universal License pack) | Free Community Edition (up to 10 workloads, forever free) | ~$1.7B ARR |
| **[Cohesity RecoveryAgent](https://www.cohesity.com/platform/recoveryagent/)** | AI-powered cyber recovery orchestration solution that isolates high-anomaly workloads into on-demand clean rooms, scans snapshots with threat intelligence, and automates last-mile recovery workflows. | Starts at ~$200/TB/yr (DataProtect + RecoveryAgent add-on) | 30-day free trial (Cohesity Cloud Services, up to 5TB) | ~$1.5B+ ARR (post-Veritas) |
| **[Rubrik Annapurna & Cyber Recovery](https://www.rubrik.com/products/cyber-recovery)** | Enterprise cyber resilience and AI data readiness platform combining immutable backups, preemptive clean recovery point calculation, and isolated recovery environments for post-attack forensics. | Starts at ~$150/TB/yr (Enterprise Edition) | 30-day guided proof-of-concept trial (enterprise demo environment) | ~$1.0B ARR |
| **[Commvault Cleanroom Recovery](https://www.commvault.com/cyber-security)** | Automated, on-demand isolated recovery environment (IRE) platform enabling continuous cyber readiness testing, YARA/hash threat hunting, forensic staging, and clean production restoration. | Starts at ~$120/TB/yr (Metallic / Commvault Cloud) | 30-day free trial (up to 5TB, no credit card required) | ~$900M+ ARR |
| **[Torq](https://torq.io)** | AI-driven hyperautomation platform for security operations that uses autonomous AI agents (Socrates) to investigate alerts, enrich IOCs, and execute incident response workflows. | Starts at ~$15,000/yr (Pro plan) | 14-day free trial (full hyperautomation & Socrates AI access) | ~$1.2B valuation |
| **[Tines](https://tines.com)** | AI-powered workflow orchestration and security automation platform enabling SOC and incident response teams to build resilient, human-in-the-loop remediation pipelines. | Starts at ~$12,000/yr (Team plan) | Free Community Edition (up to 3 stories, 500 events/day) | ~$1.1B valuation |
| **[Semperis](https://semperis.com)** | Identity-driven cyber resilience and incident response platform specializing in automated Active Directory and Entra ID forest recovery, compromise assessment, and post-attack remediation. | Starts at ~$5/user/yr (Directory Services Protector) | Purple Knight free forever (AD/Entra ID security assessment) | ~$1.0B valuation |





## 🔓 Open-Source GitHub Projects

- **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation, monitoring, and endpoint visibility framework for incident response query packs across Linux, macOS, and Windows.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR, SIEM, file integrity monitoring, and automated active response containment platform.

- **[MISP (Malware Information Sharing Platform)](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Open-source threat intelligence sharing platform for IOC correlation, threat hunting, and automated clean-room hash/YARA validation.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint monitoring, digital forensics, and cyber response platform capable of running live VQL queries across thousands of hosts for rapid triage and containment.

- **[Volatility 3](https://github.com/volatilityfoundation/volatility3)** [![GitHub_Stars](https://img.shields.io/github/stars/volatilityfoundation/volatility3?style=social&color=white)](https://github.com/volatilityfoundation/volatility3/stargazers)  
  Industry-standard open-source memory forensics framework for extracting volatile artifacts, injected malware, and network states from compromised Windows, Linux, and macOS systems.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable, open-source Security Incident Response Platform (SIRP) designed for SOC teams to collaborate on investigations, manage observables, and automate response.

- **[Shuffle](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  General-purpose open-source SOAR platform enabling security teams to build visual incident response workflows, connect threat intelligence APIs, and trigger automated containment actions.

- **[Timesketch](https://github.com/google/timesketch)** [![GitHub_Stars](https://img.shields.io/github/stars/google/timesketch?style=social&color=white)](https://github.com/google/timesketch/stargazers)  
  Collaborative open-source forensic timeline analysis tool with AI-assisted anomaly investigation across super-timelines.

- **[Chainsaw](https://github.com/WithSecureLabs/chainsaw)** [![GitHub_Stars](https://img.shields.io/github/stars/WithSecureLabs/chainsaw?style=social&color=white)](https://github.com/WithSecureLabs/chainsaw/stargazers)  
  High-speed forensic artifact hunting tool built in Rust to rapidly search and correlate Windows event logs, MFT records, and Sigma detection rules during active breaches.

- **[Hayabusa](https://github.com/Yamato-Security/hayabusa)** [![GitHub_Stars](https://img.shields.io/github/stars/Yamato-Security/hayabusa?style=social&color=white)](https://github.com/Yamato-Security/hayabusa/stargazers)  
  Blazing-fast Sigma-based threat hunting and fast forensics timeline generator for Windows event logs, optimized for rapid incident triage.

- **[GRR Rapid Response](https://github.com/google/grr)** [![GitHub_Stars](https://img.shields.io/github/stars/google/grr?style=social&color=white)](https://github.com/google/grr/stargazers)  
  Google's open-source remote live forensics framework designed for scalable incident response, memory/disk artifact collection, and fleet-wide hunting.

- **[Tracecat](https://github.com/TracecatHQ/tracecat)** [![GitHub_Stars](https://img.shields.io/github/stars/TracecatHQ/tracecat?style=social&color=white)](https://github.com/TracecatHQ/tracecat/stargazers)  
  Open-source AI-native security automation and alert triage platform built as a self-hosted alternative to Tines and Torq.

- **[Cortex (TheHive Project)](https://github.com/TheHive-Project/Cortex)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/Cortex?style=social&color=white)](https://github.com/TheHive-Project/Cortex/stargazers)  
  Open-source observable analysis and active response engine capable of analyzing hundreds of IOCs at scale and triggering containment responders.

- **[DFIR-IRIS](https://github.com/dfir-iris/iris-web)** [![GitHub_Stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  Collaborative open-source incident response platform featuring war rooms, evidence timelines, and graph-based AI workflows that automate alert triage and propose responder actions.

- **[SecurityBrewery Catalyst](https://github.com/SecurityBrewery/catalyst)** [![GitHub_Stars](https://img.shields.io/github/stars/SecurityBrewery/catalyst?style=social&color=white)](https://github.com/SecurityBrewery/catalyst/stargazers)  
  Self-hosted open-source incident response ticketing and SOAR platform built to streamline alert handling, case enrichment, and playbook execution.

- **[Autonomous SOC Lab](https://github.com/sandeepmothukuri/Autonomous-SOC-Lab)** [![GitHub_Stars](https://img.shields.io/github/stars/sandeepmothukuri/Autonomous-SOC-Lab?style=social&color=white)](https://github.com/sandeepmothukuri/Autonomous-SOC-Lab/stargazers)  
  Reproducible containerized SOC engineering platform integrating SIEM analytics, automated SOAR playbooks, endpoint DFIR, and AI-driven detection and response.

**Frameworks for building custom systems**: Combine **DFIR-IRIS** or **Tracecat** (case management & AI SOAR) with **Velociraptor** + **Volatility 3** (live endpoint & memory forensics), **MISP** (threat intelligence validation), and **Wazuh** (XDR/SIEM active response) for end-to-end open-source cyber incident response.

## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Cyber incident response and clean-room recovery tools require tested runbooks, immutable off-site backups, and strict network isolation to prevent reinfection during restoration.

- Self-hosted open-source solutions require proper access controls, credential vaulting, and continuous validation.



---



**Made for incident responders, DFIR analysts, SOC engineers, and cyber resilience teams.**  

Let's make cyber incident response faster, smarter, and more open.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Cyber-Incident-Response&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Cyber-Incident-Response&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Cyber Incident Response**! If you found this curated list helpful, please consider **starring, forking, and sharing** the repository with your security and DFIR community.

☕ [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
