# Scalable Campus Network: LACP Etherchannel Implementation

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue?style=for-the-badge&logo=cisco) ![Network](https://img.shields.io/badge/Network-Engineering-green?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Verified-success?style=for-the-badge)

## Project Overview
 Project simulates a **High-Availability Layer 2 connection** between a Core Switch and an Access Switch in a campus network environment.

By implementing **LACP (Link Aggregation Control Protocol - IEEE 802.3ad)**, I aggregated 4 physical FastEthernet links into a single logical **Port-Channel interface**. This setup provides:
* **Increased Bandwidth:** Aggregating 4x100Mbps links.
* **Redundancy:** Automatic failover if a physical link fails.
* **Loop Prevention:** Operating as a single logical interface to work seamlessly with STP.

## Network Topology
Topology consists of two Cisco 2960 switches connected via 4 physical links, carrying traffic for multiple VLANs.

![Topology Diagram](assets/topology.png)

### Configuration Details

| Feature | Setting | Reason |
| :--- | :--- | :--- |
| **Protocol** | LACP (Active/Active) | Industry standard (IEEE 802.3ad), ensures negotiation. |
| **Interfaces** | Fa0/20, Fa0/21, Fa0/22, Fa0/23 | Demonstrating cross-port configuration capability. |
| **Logical Interface** | Port-channel 1 | Bundle interface managing the physical member ports. |
| **VLANs** | 10 (IT), 20 (HR) | Segregating department traffic for security. |
| **Trunking** | Allowed VLAN 10, 20 | **VLAN Pruning** applied to optimize link performance. |

---

## Implementation Highlights & Troubleshooting
During the implementation, I focused on realistic troubleshooting scenarios often encountered in physical deployments.

### 1. Interface Range Configuration
**Challenge:** Configuring multiple ports individually is error-prone.  
**Solution:** Used the `interface range` command to apply configurations simultaneously.

```bash
Switch(config)# interface range fa0/20 - 23
Switch(config-if-range)# channel-protocol lacp
Switch(config-if-range)# channel-group 1 mode active
```

### 2. LACP Negotiation (The "Up/Down" State)
**Observation:** Upon applying the channel-group command, interfaces flapped (changed state to Down/Up).
**Analysis:** This is expected behavior. The switch suspends the individual ports to negotiate LACP parameters with the neighbor. Once the handshake is successful, the `Port-channel 1` interface comes up.
> *Log Output:* `%LINK-5-CHANGED: Interface Port-channel1, changed state to up`

### 3. Layer 2 Trunking
**Best Practice:** Instead of configuring Trunk settings on physical ports, I applied them to the logical `Port-channel 1` interface to ensure consistency across all member links.

---

## ✅ Verification
Successful formation of the Etherchannel is verified by the **(SU)** flags and the **P (Bundled)** status for all ports.

![Verification Output](assets/verification.png)

### CLI Output Analysis
```text
Group  Port-channel  Protocol    Ports
------+-------------+-----------+--------------------------------
1      Po1(SU)         LACP      Fa0/20(P)  Fa0/21(P)  Fa0/22(P)  Fa0/23(P)
```

S: Layer 2 (Operating as a switch port)

U: In Use (Active and forwarding traffic)

P: Bundled in Port-channel (Successfully aggregated)

## How to Run
- Download Cisco Packet Tracer (Version 8.0 or higher recommended).
- Clone this repository.
- Open the `LACP_Lab.pkt` file to view the live simulation.
- Check the `configs` folder to see the raw commands.

---
Created by Murat Efe Nalbant - Network Enthusiast
