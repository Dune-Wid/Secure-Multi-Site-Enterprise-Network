# Secure Multi-Site Enterprise Architecture & SDN Deployment

## Objective
This project demonstrates the end-to-end design, configuration, and securing of a multi-site enterprise network. As an undergraduate specializing in Computer Networking at SLIIT CITY UNI, my goal was to bridge the gap between academic theory and real-world NetDevOps by engineering an architecture that features dynamic routing, an IPsec VPN, Zero-Trust network segmentation, and centralized SDN management.

## Network Topology
![Network Topology](img/topology.png)

## Architecture Overview
The infrastructure is divided into three distinct zones, connected over a simulated ISP WAN:
* **Corporate Headquarters (AS 65001):** A hierarchical LAN utilizing 802.1Q VLANs, Inter-VLAN routing via a Multilayer Core switch, and centralized DHCP.
* **Remote Branch (AS 65002):** A remote office securely tunneled back to HQ.
* **Demilitarized Zone (DMZ):** A public-facing subnet hosting internal web services.

## Core Technologies Deployed

### 1. Enterprise Routing (OSPF & eBGP)
Configured **eBGP** peering between the enterprise edge routers and the ISP for internet connectivity, while deploying **OSPF** single-area routing for internal LAN/WAN subnet advertisement.
![Routing Table](img/ip_routes.png)

### 2. Site-to-Site IPsec VPN & NAT
Engineered a military-grade **IPsec VPN** tunnel to encrypt branch-to-HQ communications over the public WAN. Implemented NAT Overload (PAT) with strict extended ACL exemptions to prevent VPN traffic drops.
![DMZ Access via VPN](img/dmz.png)

### 3. Zero-Trust Internal Security
Deployed stateless firewalling via Extended Access Control Lists (ACLs) on the Core switch to isolate the Human Resources VLAN from the IT and Branch networks.
![Zero Trust Firewall](img/zero_trust.png)

### 4. Software-Defined Networking (SDN)
Provisioned a Cisco SDN Network Controller to perform automated device discovery and configuration management via SSH.
![SDN Dashboard](img/dashboard.png)

## Validation Matrix
The network successfully passes the following user acceptance tests:
- [x] Internal PCs can successfully ping external ISP addresses (NAT functionality verified).
- [x] Remote Branch PCs can securely access HQ management subnets via the IPsec tunnel.
- [x] External/Remote traffic can successfully load the web application hosted in the isolated DMZ.
- [x] Security ACLs successfully block unauthorized ICMP/TCP traffic attempting to enter the HR department from the IT and Branch subnets.
