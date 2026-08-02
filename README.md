# Secure Network Design 🛡️

## 📌 Project Overview
This project is a cybersecurity home lab created to simulate an enterprise-grade network security architecture. Built on the **pfSense** firewall, it includes two isolated network zones: **LAN** and **DMZ**. **Suricata IDS/IPS** is integrated for deep network traffic analysis and threat detection.

## 🏗️ Architecture & Implementation
*   **Network Segmentation:** Isolated infrastructure for the internal network (LAN) and externally exposed services (DMZ).
*   **Suricata IDS/IPS Integration:** Intrusion detection and prevention system running simultaneously on both network interfaces (LAN and DMZ).
*   **Rule Management (SID Tuning):** Custom rule configurations to reduce false positives and focus on specific network threats.
*   **Threat Detection & Logging:** Real-time capture and alerting of malicious or suspicious network traffic.
*   **External Access:** Isolated web server environment ready for tunneling architecture (Ngrok/Cloudflare).

## 📸 System Screenshots

### 1. Suricata Interface & Protection Status
<img width="1023" height="615" alt="Ekran görüntüsü 2026-07-03 005413" src="https://github.com/user-attachments/assets/4e6e41bc-575e-47af-8e3a-ee5eb0a6758d" />

> **Description:** Interface screen showing Suricata actively configured on the LAN and DMZ interfaces.

### 2. Rule Management (SID Overrides)
<img width="976" height="615" alt="Ekran görüntüsü 2026-07-03 020746" src="https://github.com/user-attachments/assets/00f40510-231c-4f6c-9021-d09b6f148355" />

> **Description:** Custom threat signatures (SID) enabled/disabled based on system requirements.

### 3. Threat Detection & Log Screen
<img width="935" height="442" alt="Ekran görüntüsü 2026-07-03 022220" src="https://github.com/user-attachments/assets/138bcac8-e4e8-4c28-ad7c-a0490552ca64" />

> **Description:** Live alert and log records of suspicious (ATTACK_RESPONSE) network traffic captured by Suricata.

## 🛠️ Technologies Used
*   **pfSense:** Firewall & Routing
*   **Suricata:** IDS / IPS Engine
*   **Kali Linux / Debian:** Local service and testing environment
*   **VirtualBox / VMware:** Virtualization Infrastructure
