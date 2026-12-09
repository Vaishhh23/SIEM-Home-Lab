# Home SOC Lab - Wazuh SIEM

##  Objective
The goal of this project was to build a functional Security Operations Center (SOC) home lab to practice SIEM deployment, log ingestion, and threat detection.

##  Architecture
* **SIEM Server:** Wazuh Manager (v4.14) deployed via VirtualBox OVA.
* **Endpoint:** Linux (Ubuntu) server with the Wazuh Agent installed.
* **Network:** VirtualBox Bridged Adapter.

##  Attack Simulation
To test the detection capabilities, I simulated an SSH brute-force attack against the server using the following command:
`for i in {1..5}; do ssh badguy@localhost; done`

##  Findings & Detection
The Wazuh dashboard successfully ingested the authentication logs and generated alerts. 

* The SIEM grouped the failed logins into a single "Authentication failure" alert to prevent alert fatigue.
* The activity was automatically mapped to the MITRE ATT&CK framework under **"Password Guessing"** and **"SSH"**.
* Threat Hunting Dashboard [https://github.com/Vaishhh23/SIEM-Home-Lab/blob/main/wazuh.dashboard.png]

##  What I Learned
* How to deploy and troubleshoot a Wazuh OVA in a virtualized environment.
* How to generate logs and simulate attacks.
* How to investigate alerts, use time-series charts, and understand MITRE ATT&CK mapping.
