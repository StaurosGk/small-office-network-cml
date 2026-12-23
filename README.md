# Small Office Network

## Overview

A small office network topology implemented in Cisco Modeling Labs (CML).

The network separates two departments (IT and HR) using VLANs and provides inter-VLAN communication and Internet connectivity through a Cisco router.

## Topology
![Small Office Network Topology](images/topology.png)

**Network Devices**

| Device | Type | Role |
|---|---|---|
| R1 | Cisco IOSv | Router |
| SW1 | Cisco IOSvL2 | Main Switch |
| SW2 | Cisco IOSvL2 | Access Switch |
| PC1 | Alpine Linux | IT Workstation |
| PC2 | Alpine Linux | HR Workstation |
| Internet | External Connector | WAN Connectivity |

## Network Addressing

| Network | VLAN | Subnet | Gateway |
|---|---|---|---|
| IT | 10 | 192.168.10.0/24 | 192.168.10.1 |
| HR | 20 | 192.168.20.0/24 | 192.168.20.1 |

### End Devices

| Device | IP Address | VLAN |
|---|---|---|
| PC1 | 192.168.10.10/24 | 10 |
| PC2 | 192.168.20.10/24 | 20 |

### WAN

- R1 WAN interface: DHCP
- Default route: 192.168.255.1 (lab environment)

## Network Configuration

### Switching

- VLAN 10 – IT
- VLAN 20 – HR
- VTP Transparent Mode
- Access Port Configuration
- IEEE 802.1Q Trunking

### Routing

- Router-on-a-Stick
- 802.1Q Subinterfaces
- Inter-VLAN Routing
- DHCP-learned Default Route

### NAT and Internet Access

- NAT Inside / Outside
- Standard ACL (`NAT_INSIDE`)
- PAT (NAT Overload)
- WAN IP Address Assignment via DHCP

## Connectivity Verification

The following tests were performed:

| Test | Result |
|---|---|
| PC1 to R1 Gateway | PASS |
| PC2 to R1 Gateway | PASS |
| PC1 to PC2 | PASS |
| PC2 to PC1 | PASS |
| PC1 to Internet | PASS |
| PC2 to Internet | PASS |
| DNS Resolution | PASS |
| NAT/PAT Translation | PASS |

All tested ICMP ping operations completed with 0% packet loss.

NAT translations were verified for both internal VLANs.

## Repository Contents

- `small-office-network.yaml` – CML topology and device configurations
- `images/topology.png` – Network topology diagram
- `README.md` – Lab documentation

## Requirements

- Cisco Modeling Labs (CML)
- Cisco IOSv
- Cisco IOSvL2
- Alpine Linux node image
- Configured external network connectivity

Note: Required Cisco software images are not included.

## Import

1. Open Cisco Modeling Labs.
2. Select Import Lab.
3. Select `small-office-network.yaml`.
4. Import the topology.
5. Start the lab nodes.
6. Verify connectivity.

## Purpose

This lab provides a practical example of VLAN segmentation, switching, inter-VLAN routing, and NAT/PAT configuration in a small office network environment.
