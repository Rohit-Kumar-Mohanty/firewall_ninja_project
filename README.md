# firewall_ninja_project
This repository contains my projects regarding the DevTown Topics
## Overview
This project is part of the DevTown Bootcamp: **Network Ninja’s Firewall Defense Hack**.  
The goal is to build and demonstrate a working network defense stack that detects and mitigates three types of attacks:
- Port Scan (pfSense firewall rule)
- SYN Flood / DDoS (Snort/Suricata rule with thresholds)
- DNS Tunneling with VLAN segmentation (Suricata + pfSense)

---

## Architecture & Network Topology
[Kali Linux] --- (eth0) ---> [pfSense WAN] --- (LAN) ---> [Metasploitable]
                              |
                              +--- VLAN 10 (Isolated Network)


**Machines Used:**
- **pfSense** → Gateway/Router (Firewall + VLAN)
- **Kali Linux** → Attacker Machine
- **Metasploitable** → Victim Machine  

(A network topology diagram will be added here.)

---

## Defenses Implemented
1. **Port Scan Defense (Easy)**  
   - pfSense rule to detect/block SYN scans.  
   - Tested using `nmap -sS`.  
   - Evidence: PCAPs + screenshots.  

2. **SYN Flood Defense (Medium)**  
   - Suricata rule with threshold to detect SYN floods.  
   - Tested using `hping3`.  
   - Evidence: eve.json logs + Wireshark visuals.  

3. **DNS Tunneling + VLAN Segmentation (Hard)**  
   - Suricata DNS rule to detect tunneling.  
   - VLAN isolation configured on pfSense.  
   - Evidence: PCAPs + config snippets.  

---

## Evidence
All evidence files (PCAPs, eve.json, screenshots) are stored in the `/evidence` folder of this repo.  

---

## Reproduce Steps
1. Clone the repo.  
2. Set up pfSense, Kali, and Metasploitable VMs in VMware/VirtualBox.  
3. Follow the rules/configs in `/configs`.  
4. Run attacks using provided commands (nmap, hping3, DNS tunneling script).  
5. Verify detection in logs and PCAPs.  

---

## Demo
A 30-second demo video is available here:  
👉 []  

---

## Presentation
The 5-slide presentation is available here:  
👉 [https://docs.google.com/presentation/d/1BvlAxJ4xVDXXKLwKwRskCuE3pNAt3eKF/edit?usp=drive_link&ouid=108366832186498970170&rtpof=true&sd=true]  
