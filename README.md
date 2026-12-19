# Wazuh SOC lab

A small SOC in four virtual machines. I attack two monitored endpoints from Kali and check what Wazuh, Sysmon and Suricata detect.

I built it during a summer 2026 internship, on my own laptop. The attacks stay on a private network between my own virtual machines, and nothing here comes from a company system.

![Lab architecture](images/architecture.png)

| Machine | System | Role |
|---|---|---|
| WAZUH-SERVER | Ubuntu Server 22.04 | Wazuh manager, indexer and dashboard, plus Suricata |
| WIN-ENDPOINT-01 | Windows 10 | Monitored, with Wazuh agent and Sysmon |
| LINUX-ENDPOINT-01 | Ubuntu 22.04 | Monitored, with Wazuh agent |
| KALI-LINUX | Kali 2026.1 | Attacker, no agent |

The full report has every step and screenshot: [wazuh-soc-lab-report.pdf](report/wazuh-soc-lab-report.pdf).

## Results

| Test | Source | Wazuh rule | MITRE ATT&CK |
|---|---|---|---|
| File added, changed, deleted (Windows) | Syscheck | 554, 550, 553 | |
| File added, changed, deleted (Linux) | Syscheck | 554, 550, 553 | |
| Nmap SYN scan of the server | Suricata | 86601 | |
| Nmap SYN scan of Windows | Suricata | 86601 | |
| Failed Windows logins | Security log | 60122 | Tagged T1531, see limits |
| Failed SSH logins | sshd | 5710 | T1110.001, T1021.004 |
| EICAR test file | Defender, event 1116 | 62123 | |
| Commands run with sudo | sudo | 5402 | T1548.003 |
| Firewall rule added with netsh | Sysmon | 92043 | T1562.004 |
| Discovery commands in PowerShell | Sysmon | 92033, 92027 | T1087, T1059.001 |

Wazuh also listed the 22 software packages installed on the Windows machine.

### SSH password guessing

Each attempt with an unknown user raised an alert:

![SSH alerts](images/ssh-alerts.png)

### Firewall change

Sysmon recorded the full command, which the alert then shows:

![netsh command line](images/firewall-command.png)

## Detecting Nmap scans

The default Suricata rules did not clearly detect my scans, so I wrote three rules: [local.rules](suricata/local.rules).

![Nmap alerts](images/nmap-alerts.png)

## Limits

- **Two of my Suricata rules are too broad.** They alert on every SYN packet, so a normal connection also triggers them. The dashboard counted 4,002 alerts during my scan of the Windows machine. Rule `1000002` is better: it waits for 20 SYN packets in 10 seconds.
- **The rules use fixed lab addresses.** A real network would need variables such as `$HOME_NET`.
- **One MITRE tag is misleading.** Wazuh tags failed Windows logins as T1531 (account access removal). Password guessing (T1110) fits better.
- **The lab was not fully offline.** The Windows machine had a second network adapter with Internet access, used to download Sysmon.
- **The tests are simple.** They show that an alert appears, not how many false alerts a real company would get.

## Author

Youssef Touchani, cybersecurity engineering student, Université Internationale de Rabat
