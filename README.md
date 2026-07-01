# wazuh-siem-lab
Mini-SIEM lab using Wazuh for endpoint monitoring and threat detection — VirtualBox, Windows/Linux agents, Sysmon, FIM, MITRE ATT&amp;CK mapping
# Wazuh SIEM Lab — Endpoint Monitoring and Threat Detection

> A cybersecurity home lab built on VirtualBox demonstrating real-time
> endpoint monitoring, log analysis, and threat detection using Wazuh SIEM.
> All testing performed in an isolated virtual network.
> No external systems involved.

---

## Lab architecture

```
[Windows 10 Agent]  ──► [Wazuh Server + Dashboard]  ◄── https://192.168.56.100
[Linux Agent]       ──►

[Kali Linux]        ──►  (testing only — isolated lab traffic)
```

| VM | OS | IP | RAM | Role |
|---|---|---|---|---|
| Wazuh Server | Ubuntu Server 22.04 LTS | 192.168.56.100 | 4 GB | SIEM core |
| Windows Endpoint | Windows 10 | 192.168.56.101 | 2 GB | Monitored endpoint |
| Linux Endpoint | Ubuntu 22.04 Desktop | 192.168.56.102 | 2 GB | Monitored endpoint |
| Kali Linux | Kali Linux 2024 | 192.168.56.103 | 2 GB | Testing only |

---

## Tools used

| Tool | Purpose |
|---|---|
| Wazuh 4.7 | SIEM Manager + Indexer + Dashboard |
| Microsoft Sysmon | Enhanced Windows endpoint telemetry |
| SwiftOnSecurity Sysmon config | Sysmon detection rule configuration |
| VirtualBox 7.0 | Hypervisor — virtual lab environment |
| Kali Linux 2024 | Safe lab testing (Nmap, Hydra) |

---

## Project structure

```
wazuh-siem-lab/
├── README.md
├── architecture/
│   ├── lab-diagram.png
│   └── ip-table.md
├── installation/
│   ├── wazuh-server.md
│   ├── windows-agent.md
│   ├── linux-agent.md
│   └── sysmon-setup.md
├── config/
│   ├── ossec-server.conf
│   ├── ossec-windows.conf
│   ├── ossec-linux.conf
│   └── sysmon-config.xml
├── tests/
│   ├── test-01-windows-bruteforce.md
│   ├── test-02-linux-ssh.md
│   ├── test-03-fim.md
│   ├── test-04-eicar.md
│   ├── test-05-nmap.md
│   ├── test-06-sudo.md
│   ├── test-07-software-install.md
│   └── test-08-firewall-events.md
├── screenshots/
│   └── (annotated screenshots per test)
├── analysis/
│   └── alert-analysis-table.md
└── report/
    └── Wazuh_SIEM_Lab_Report.pdf
```

---

## Test scenarios — MITRE ATT&CK mapping

| # | Test | Machine | MITRE Technique | Wazuh Rule | Result |
|---|---|---|---|---|---|
| 1 | Windows failed login attempts | WIN-ENDPOINT-01 | T1110 — Brute Force | 60204 | Pending |
| 2 | Linux SSH failed logins | LINUX-ENDPOINT-01 | T1110.001 — Password Guessing | 5712 | Pending |
| 3 | File Integrity Monitoring | Both | T1565 — Data Manipulation | 550/553/554 | Pending |
| 4 | EICAR antivirus detection | WIN-ENDPOINT-01 | T1587.001 — Malware simulation | Defender rules | Pending |
| 5 | Nmap port scan | LINUX-ENDPOINT-01 | T1046 — Network Service Discovery | connection logs | Pending |
| 6 | Sudo command monitoring | LINUX-ENDPOINT-01 | T1548 — Abuse Elevation Control | 5401 | Pending |
| 7 | Software installation detection | WIN-ENDPOINT-01 | T1072 — Software Deployment | Syscollector | Pending |
| 8 | Firewall event monitoring | WIN-ENDPOINT-01 | T1562.004 — Disable Firewall | 4946/4948 | Pending |

---

## MITRE ATT&CK tactics covered

| Tactic | Techniques |
|---|---|
| Credential Access | T1110, T1003.001 |
| Persistence | T1547.001, T1053.003, T1136 |
| Privilege Escalation | T1548, T1068 |
| Defense Evasion | T1562.001, T1562.004 |
| Discovery | T1046, T1082 |
| Command and Control | T1071 |
| Impact | T1490, T1486, T1565 |
| Collection | T1005 |

---

## Key findings

> This section will be completed after all test scenarios are executed.

---

## Installation summary

Full step-by-step guides are in the `/installation` folder.

1. Install VirtualBox and configure Host-Only network (192.168.56.0/24)
2. Deploy Ubuntu Server 22.04 and run the Wazuh all-in-one installer
3. Deploy Wazuh agents on Windows and Linux endpoints
4. Install Sysmon on Windows with SwiftOnSecurity config
5. Configure FIM directories in ossec.conf on both agents
6. Access the dashboard at https://192.168.56.100

---

## Report

Full technical report available in `/report/Wazuh_SIEM_Lab_Report.pdf`

Covers: lab architecture, implementation, all 8 test scenarios with
incident analysis, alert analysis table, MITRE ATT&CK mapping,
limitations, and security recommendations.

---

## Author

**[Your Full Name]**  
3rd Year IT Student — [Your School Name]  
[Your LinkedIn URL]  
[Your Email]

---

## Disclaimer

> All tests were performed exclusively inside an isolated VirtualBox
> Host-Only network. No external systems, real networks, company assets,
> or production environments were involved at any stage of this project.
> All activities are legal, ethical, and educational.
