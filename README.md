# CCNA Labs Repository

This repository contains a collection of Cisco CCNA level lab scenarios, configured and simulated using Cisco Packet Tracer. Each folder represents an independent project focusing on specific networking concepts and technologies.

## Included Labs

### 1. [Inter-VLAN Routing (ROAS) ve Layer 2 Hardening](./Inter-Vlan%20Routing%20(ROAS)/)
* **Topics:** Router-on-a-Stick (ROAS), VLAN Configuration, Layer 2 Security Hardening, PVST+ (Per-VLAN Spanning Tree Plus).
* **Summary:** Demonstrates routing between multiple VLANs over a single physical link and applying best practices to secure switch ports and mitigate Layer 2 attacks.

### 2. [Layer 2 Security Hardening & STP Optimization](./L2-Security-STP-Hardening-main/)
* **Topics:** Rapid-PVST+, Root Bridge Hardening, BPDU Guard, Port Security, PortFast.
* **Summary:** Focuses on optimizing Spanning Tree Protocol convergence times and preventing Man-in-the-Middle (MitM) attacks via STP manipulation.

### 3. [Scalable Campus Network: LACP Etherchannel Implementation](./LACP-Etherchannel-Project-main/)
* **Topics:** Link Aggregation Control Protocol (LACP), Etherchannel, VLAN Trunking.
* **Summary:** Simulates a High-Availability Layer 2 connection by aggregating multiple physical links into a single logical Port-Channel to increase bandwidth and provide redundancy.

### 4. [DHCP Relay Agent – Packet Tracer Lab](./dhcp-relay-agent-lab-main/)
* **Topics:** DHCP Relay Agent (`ip helper-address`), OSPF, Centralized DHCP Server.
* **Summary:** Demonstrates how to configure a router to forward DHCP requests from local subnets to a centralized DHCP server located in a remote subnet.

### 5. [Enterprise Inter-VLAN Routing & Hardened WAN/LAN Architecture](./inter_vlan_static_routing_lab/)
* **Topics:** Inter-VLAN Routing, Static/Default Routing, Layer 2 Hardening, WAN Point-to-Point.
* **Summary:** Simulates a complete enterprise architecture with internal VLAN routing, hardened switches, and static routes pointing to an ISP and remote loopback servers.

## How to Use
1. Clone this repository to your local machine.
2. Ensure you have **Cisco Packet Tracer** installed (Version 8.0 or higher recommended).
3. Navigate to any of the lab folders and open the respective `.pkt` file to view and interact with the simulation.
4. Check the `README.md` inside each lab folder for detailed topology explanations and configuration steps.

## Author
**Murat Efe Nalbant**
Network Enthusiast
