# 🌐 Cisco CCNA Labs & Projects Repository

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-049fd9?style=for-the-badge&logo=cisco&logoColor=white)
![Network](https://img.shields.io/badge/Network-Engineering-2ea44f?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

Welcome to my **Cisco CCNA Labs Repository**! This repository serves as a portfolio of enterprise-grade network scenarios designed, configured, and simulated using **Cisco Packet Tracer**. 

Each laboratory within this repository focuses on critical networking concepts ranging from fundamental switching to advanced Layer 3 routing and Layer 2 security hardening.

---

## 📋 Table of Contents
- [Included Projects](#-included-projects)
  - [1. Inter-VLAN Routing (ROAS)](#1-inter-vlan-routing-roas-ve-layer-2-hardening)
  - [2. Layer 2 Security Hardening](#2-layer-2-security-hardening--stp-optimization)
  - [3. LACP Etherchannel](#3-scalable-campus-network-lacp-etherchannel-implementation)
  - [4. DHCP Relay Agent](#4-dhcp-relay-agent--packet-tracer-lab)
  - [5. Enterprise Inter-VLAN Routing](#5-enterprise-inter-vlan-routing--hardened-wanlan-architecture)
  - [6. IP Default Gateway Configuration](#6-ip-default-gateway-configuration-on-layer-2-switches)
- [How to Use](#-how-to-use)
- [Project Structure](#-project-structure)
- [License & Contribution](#-license--contribution)
- [Author](#-author)

---

## 🚀 Included Projects

### 1. [Inter-VLAN Routing (ROAS) ve Layer 2 Hardening](./inter-vlan-routing-roas/)
* **🔑 Key Technologies:** `Router-on-a-Stick (ROAS)`, `VLAN Configuration`, `Layer 2 Security Hardening`, `PVST+`.
* **📖 Summary:** Demonstrates routing between multiple VLANs over a single physical link and applying best practices to secure switch ports and mitigate Layer 2 attacks.

### 2. [Layer 2 Security Hardening & STP Optimization](./l2-security-stp-hardening/)
* **🔑 Key Technologies:** `Rapid-PVST+`, `Root Bridge Hardening`, `BPDU Guard`, `Port Security`, `PortFast`.
* **📖 Summary:** Focuses on optimizing Spanning Tree Protocol convergence times and preventing Man-in-the-Middle (MitM) attacks via STP manipulation.

### 3. [Scalable Campus Network: LACP Etherchannel Implementation](./lacp-etherchannel-project/)
* **🔑 Key Technologies:** `LACP (Link Aggregation Control Protocol)`, `Etherchannel`, `VLAN Trunking`.
* **📖 Summary:** Simulates a High-Availability Layer 2 connection by aggregating multiple physical links into a single logical Port-Channel to increase bandwidth and provide redundancy.

### 4. [DHCP Relay Agent – Packet Tracer Lab](./dhcp-relay-agent-lab/)
* **🔑 Key Technologies:** `DHCP Relay Agent (ip helper-address)`, `OSPF`, `Centralized DHCP Server`.
* **📖 Summary:** Demonstrates how to configure a router to forward DHCP requests from local subnets to a centralized DHCP server located in a remote subnet.

### 5. [Enterprise Inter-VLAN Routing & Hardened WAN/LAN Architecture](./inter-vlan-static-routing-lab/)
* **🔑 Key Technologies:** `Inter-VLAN Routing`, `Static & Default Routing`, `Layer 2 Hardening`, `WAN Point-to-Point`.
* **📖 Summary:** Simulates a complete enterprise architecture with internal VLAN routing, hardened switches, and static routes pointing to an ISP and remote loopback servers.

### 6. [IP Default Gateway Configuration on Layer 2 Switches](./ip-default-gateway/)
* **🔑 Key Technologies:** `IP Default-Gateway`, `Remote Management`, `VTY (Telnet/SSH)`.
* **📖 Summary:** Demonstrates the importance of configuring a default gateway on a Layer 2 switch to enable remote management from different subnets.

---

## 🛠️ How to Use

1. **Clone the repository:**
   ```bash
   git clone https://github.com/muratEfeN/Packet-Tracer-Projects.git
   ```
2. **Prerequisites:** Ensure you have **Cisco Packet Tracer** installed (Version 8.0 or higher is highly recommended for compatibility).
3. **Explore:** Navigate to any of the lab folders and open the respective `.pkt` file to view and interact with the live simulation.
4. **Documentation:** Check the `README.md` inside each individual lab folder for detailed topology explanations, architectural decisions, and step-by-step configuration commands.

---

## 📁 Project Structure

This repository follows a strict and clean structure for ease of navigation:
- `[lab-name]/`
  - `configs/` -> Raw `.cfg` configuration files for Routers & Switches.
  - `docs/` or `images/` -> Screenshots of topology, ping tests, and traceroute outputs.
  - `*.pkt` -> The Cisco Packet Tracer simulation file.
  - `README.md` -> Detailed documentation for the specific lab.

---

## ⚖️ License & Contribution

This repository is licensed under the [MIT License](LICENSE). Feel free to clone, modify, and use these labs for your own learning or teaching purposes. 

If you find a bug or want to suggest an improvement, feel free to open an **Issue** or submit a **Pull Request**.

---

## 👤 Author

**Murat Efe Nalbant**  
*Computer Engineering Student & Network Enthusiast*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/murat-efe-nalbant-554495332/)
