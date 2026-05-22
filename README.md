# 🐧 Analysis of Linux OS Threats using Wazuh SIEM

## 📌 Project Overview

This project demonstrates the simulation and detection of common Linux operating system threats in a controlled SOC lab environment using Wazuh SIEM.

The attack chain includes SSH brute force, successful SSH login, sudo abuse, persistence through new user creation, and log manipulation.

---

## 🧪 Lab Environment

| Component | Description |
|---|---|
| Kali Linux | Attacker machine |
| Ubuntu Client | Linux target system |
| Wazuh SIEM | Centralized log collection and analysis |
| VirtualBox NAT Network | Internal lab network |

---

## 🎯 Attack Chain Simulated

1. Network discovery using Nmap  
2. SSH service enumeration  
3. SSH brute-force attack using Hydra  
4. Successful SSH login  
5. Sudo abuse and privilege escalation  
6. Persistence through new privileged user creation  
7. Defense evasion through log manipulation  

---

## 🛠️ Tools Used

- Wazuh SIEM
- Ubuntu Linux
- Kali Linux
- Nmap
- Hydra
- Linux `/var/log/auth.log`

---

## 🔍 Key Logs Analyzed

| Activity | Log Evidence |
|---|---|
| SSH brute force | Failed password |
| Successful SSH login | Accepted password / session opened |
| Sudo abuse | sudo command logs |
| Root session | session opened for user root |
| Persistence | adduser / usermod |
| Log manipulation | truncate / auth.log modification |

---

## 📊 MITRE ATT&CK Mapping

| Attack Stage | MITRE Technique |
|---|---|
| SSH Brute Force | T1110 - Brute Force |
| Valid SSH Login | T1078 - Valid Accounts |
| Sudo Abuse | T1548 - Abuse Elevation Control Mechanism |
| Accessing /etc/shadow | T1003 - OS Credential Dumping |
| New User Creation | T1136 - Create Account |
| Log Manipulation | T1070 - Indicator Removal |

---

## 📄 Full Report

The complete project report is available 

---

## ✅ Key Learning Outcomes

- Linux authentication log analysis
- SSH brute-force detection
- Wazuh-based Linux monitoring
- Sudo activity investigation
- Persistence detection through user creation
- Defense evasion analysis through log manipulation
- Attack chain correlation from a SOC analyst perspective
