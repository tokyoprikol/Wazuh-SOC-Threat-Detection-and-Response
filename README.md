# 🛡️ Wazuh SIEM Lab: SSH Brute-Force Detection, Active Response & Custom Rules

## 📌 Overview
This hands-on lab demonstrates end-to-end SOC monitoring and threat mitigation using **Wazuh SIEM/XDR**. 
The setup simulates a real-world attacker vs. target environment where SSH brute-force authentication attacks are detected, automatically mitigated via host-based IPS (Active Response), and analyzed using custom detection rules mapped to the MITRE ATT&CK framework.

---

## 🏗️ Architecture & Lab Environment
* **Wazuh Manager / Dashboard:** `Ubuntu Host` (`192.168.122.123`) — Centralized log analysis, rule execution & alert indexing.
* **Target Machine (Wazuh Agent):** `Ubuntu Target` (`192.168.122.115`) — Log collector & Active Response execution host.
* **Attacker Machine:** `Kali Linux` (`192.168.122.243`) — SSH password spraying & dictionary attacks via Hydra.

---

## 🚀 Lab Phases & Executed Scenarios

### 1. SSH Brute-Force Attack Simulation & Detection
* Executed high-rate SSH dictionary attacks against `Ubuntu Target` using **THC-Hydra**.
* **Detection:** Wazuh Manager parsed authentication failures via `sshd-session` / `journald` and triggered `Rule 5712` (*sshd: brute force trying to get access to the system*).

### 2. Automated Incident Response (Active Response)
* Configured `firewall-drop` Active Response on the Wazuh Manager to automatically block offending IP addresses upon rule threshold triggering (`Rule 5712`).
* **Mitigation:** The target system dynamically injected `iptables` drop rules for the attacker IP (`192.168.122.243`), severing connection attempts and triggering Active Response log events (`Rule 651` / `Rule 652`).

### 3. Custom Rule Engine (MITRE ATT&CK T1078)
* Authored a custom detection rule (`id: 100001`, `level: 10`) in `local_rules.xml` to escalate alerts for high-risk authentication events (e.g., successful SSH logins by privileged or critical system users like `ubuntu-target`).
* **Result:** Mapped detection capabilities to **MITRE ATT&CK T1078 (Valid Accounts)** and ensured high-priority dashboard visibility.

---
