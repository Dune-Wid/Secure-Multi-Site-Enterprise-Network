# Secure Multi-Site Enterprise Network & SDN Deployment

## 1. Project Objective
This repository documents the end-to-end design, configuration, and security validation of a comprehensive, multi-site enterprise network. As an undergraduate specializing in Computer Networking, my goal was to bridge the gap between academic theory and real-world NetDevOps by engineering a secure, automated architecture featuring advanced routing, an IPsec VPN, and Zero-Trust segmentation.

---

## 2. Master Architecture (Network Topology)
This hierarchical design connects a Corporate Headquarters, a Remote Branch, and a secure DMZ over a simulated ISP WAN.

![Master Network Topology](img/topology.png)

### Key Architectural Zones:
* **Corporate Headquarters (AS 65001):** FeaturesHierarchical switching, VLAN segmentation, Inter-VLAN routing via a Multilayer Core, and centralized DHCP.
* **Remote Branch (AS 65002):** A remote office connected back to HQ via a secure tunnel.
* **Demilitarized Zone (DMZ):** An isolated perimeter zone hosting public-facing web services.

---

## 3. Core Technologies Deployed

### Pillar 1: Secure Enterprise Routing
I implemented a robust multi-protocol routing architecture to handle both internal traffic and internet peering.

![IP Routing Table](img/ip_routes.png)

* **Internal Routing (OSPF):** Configured single-area OSPF across the enterprise LAN/WAN to dynamically advertise internal subnets.
* **External Routing (eBGP):** Peer-to-Peer eBGP established between the enterprise Edge routers and the ISP, utilizing dynamic BGP-advertised default routes for internet egress.

---

### Pillar 2: Cross-Site VPN & Application Delivery
The Remote Branch requires secure access to both internal HQ subnets and the DMZ application server without dropping internet connectivity.

![Successful DMZ Web Server Access from Branch](img/dmz.png)

* **IPsec Site-to-Site VPN:** Engineered a military-grade IPsec tunnel to encrypt all traffic between the Headquarters and the Branch.
* **NAT with Exemption:** Configured Network Address Translation (NAT Overload) on the Edge routers with strict extended ACL exemptions to ensure VPN traffic is never dropped or translated incorrectly.

---

### Pillar 3: Zero-Trust Internal Security
In a production environment, sensitive departments like Human Resources must be segmented from the rest of the network.

![Firewall Blocking Access to HR](img/zero_trust.png)

* **Stateless Firewalling:** Deployed surgical, extended ACLs on the Headquarters Core switch to enforce network segmentation.
* **The Proof:** The image above shows a `tracert` being actively blocked by the `HR-SHIELD` ACL, proving unauthorized departments (IT and Branch) are locked out of the HR VLAN.

---

### Pillar 4: Software-Defined Networking (SDN)
This project is future-proofed by utilizing centralized automation instead of traditional box-by-box management.

![SDN Network Controller Dashboard](img/dashboard.png)

* **Cisco Network Controller:** Provisioned an SDN controller to automate device discovery across the entire topology.
* **Automation:** Integrated the switches and routers into the controller via SSH, enabling GUI-based network visibility and configuration management.

---

## 4. Final Validation Matrix
The entire system has been verified through strict User Acceptance Testing (UAT):

| Test Case | Objective | Verdict |
| :--- | :--- | :--- |
| **Outbound Internet** | PCs from all sites can ping ISP public IP (NAT verified). | **[PASS]** |
| **Site-to-Site VPN** | PC-BRANCH can access PC-IT (Encrypted tunnel verified). | **[PASS]** |
| **Application Access** | PC-BRANCH can load the DMZ Web Server via VPN (NAT exemption verified). | **[PASS]** |
| **HR Segmentation** | PC-IT/PC-BRANCH are blocked from pinging PC-HR (Zero-Trust ACL verified). | **[PASS]** |
