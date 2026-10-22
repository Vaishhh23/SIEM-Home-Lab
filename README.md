# SIEM-Home-Lab
A home Security Operations Center lab using Wazuh SIEM to monitor endpoints and detect simulated attacks.
# Home SOC Lab: Wazuh SIEM & Windows Endpoint

## 📖 Project Overview
This project is a home Security Operations Center (SOC) lab designed to simulate real-world security monitoring. The goal is to ingest endpoint logs, detect suspicious activity, and map alerts to the MITRE ATT&CK framework.

## 🛠️ Technologies Used
*   **SIEM:** Wazuh (v4.14)
*   **Hypervisor:** Oracle VirtualBox
*   **Endpoint (Victim):** Windows 10/11
*   **Attacker Environment:** Windows CMD (Simulated Brute Force & User Creation)

## 🏗️ Architecture
*   **Wazuh Server:** Ubuntu-based OVA managing the Wazuh Indexer, Manager, and Dashboard. Network set to Bridged.
*   **Windows Endpoint:** Monitored via the Wazuh Agent, forwarding Windows Event Logs (Security, System, Application) to the SIEM.

## 🚀 Current Progress
- [x] Phase 1: Deployed Wazuh OVA in VirtualBox and accessed the dashboard.
- [x] Secured the default admin account.
- [ ] Phase 2: Install Wazuh agent on Windows endpoint.
- [ ] Phase 3: Simulate a brute-force attack and detect it.

## 🔍 Lessons Learned
*   Learned how to troubleshoot Wazuh API connection issues and reset passwords via Linux CLI.
*   Configured VirtualBox network adapters (Bridged) to allow cross-VM communication.
