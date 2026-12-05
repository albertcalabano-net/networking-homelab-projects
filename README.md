# 🌐 Network Engineering Lab Portfolio: Beginner to Advanced

![Status](https://img.shields.io/badge/Status-Active-success)
![Platform](https://img.shields.io/badge/Platform-EVE--NG-blue)
![Focus](https://img.shields.io/badge/Focus-Network%20Engineering-orange)
![Documentation](https://img.shields.io/badge/Documentation-Markdown-informational)

## 🎯 Repository Goal

This repository documents my end-to-end progression in **Network Engineering**, advancing systematically from foundational Layer 2 switching concepts to complex, enterprise-grade routing, security, and high-availability architectures.

Rather than storing raw configuration dumps, every lab in this portfolio is engineered and documented to reflect **real-world operational standards**:

- **Problem-First Architecture:** Each lab explains *why* a protocol or security control is deployed, not just *how* to configure it.
- **Production Hygiene:** Configurations are structured, commented, and accompanied by hardening notes and edge-case considerations.
- **Verification & Troubleshooting:** Every lab includes relevant `show` commands, validation criteria, expected outputs, and common troubleshooting scenarios.
- **AI-Assisted Documentation:** All network topologies, CLI configurations, and verification tests were manually engineered and validated in EVE-NG. AI tools were used to help structure, comment, and standardize the Markdown documentation.

---

## 🗂️ Repository Structure

```text
network-engineering-portfolio/
├── README.md
│
├── 01-beginner/
│   ├── lab-01-basic-switch-and-router-setup/
│   ├── lab-02-ipv4-subnetting-and-router-connectivity/
│   ├── lab-03-vlans-and-8021q-trunking/
│   ├── lab-04-etherchannel-lacp-and-pagp/
│   ├── lab-05-port-security-cdp-lldp/
│   ├── lab-06-router-on-a-stick-roas/
│   └── lab-07-inter-vlan-routing/
│
├── 02-intermediate/
│   ├── lab-08-stp-rstp-pvst/
│   ├── lab-09-static-and-default-routing/
│   ├── lab-10-single-area-ospfv2/
│   ├── lab-11-dhcp-server-and-relay/
│   ├── lab-12-nat-and-pat/
│   └── lab-13-standard-and-extended-acls/
│
└── 03-advanced/
    └── ...
```

---

## 📚 Lab Index & Progression Roadmap

### 🟢 Level 1: Beginner (Core Switching & Inter-VLAN Foundations)

*Focus: Initial CLI provisioning, IPv4 subnetting, VLAN segmentation, link aggregation, Layer 2 access hardening, and basic inter-VLAN routing.*

- **[Lab 01: Basic Switch and Router Setup](./beginner/Lab%2001%20-%20Basic%20Switch%20%26%20Router%20Setup)** — Console/VTY access, hostnames, password encryption, banners, and baseline device management.
- **[Lab 02: IPv4 Subnetting and Router-to-Router Connectivity](./beginner/Lab%2002%20-%20IPv4%20Subnetting%20and%20Router-to-Route)** — VLSM addressing, interface activation, and point-to-point Layer 3 reachability. 
- **[Lab 03: VLANs and 802.1Q Trunking](.beginner/Lab%2003%20-%20VLANs%20and%20802.1Q%20Trunking%20Across%20Two%20Switches)** — Broadcast domain segmentation and IEEE 802.1Q tagged trunk links.
- **[Lab 04: EtherChannel (LACP and PAgP)](./beginner/Lab%2004%20-%20EtherChannel%20LACP%20and%20PAgP)** — Link aggregation, load balancing, and active/passive versus desirable/auto negotiation modes.
- **[Lab 05: Port Security, CDP and LLDP](./beginner/Lab%2005%20-%20Port%20Security%2C%20CDP%20and%20LLDP)** — Sticky MAC learning, `shutdown`/`restrict`/`protect` violation modes, and proprietary versus open neighbor discovery protocols.
- **[Lab 06: Router-on-a-Stick (ROAS)](beginner/Lab%2006%20-%20(ROAS)%20Inter-VLAN%20Routing)** — Subinterface encapsulation (`dot1q`) and single-router inter-VLAN routing.
- **[Lab 07: Inter-VLAN Routing Using Layer 3 Switches (SVIs)](.beginner/Lab%2007%20-%20Inter-VLAN%20Routing%20via%20Layer%203%20Switch)** — Multilayer switching, Switched Virtual Interfaces (SVIs), and IP routing.

### 🟡 Level 2: Intermediate (Loop Prevention, Dynamic Routing & Network Services)

*Focus: Spanning-tree convergence, resilient static/dynamic routing, automated IP assignment, address translation, and packet filtering.*

- **[Lab 08: STP, RSTP and PVST](./02-intermediate/lab-08-stp-rstp-pvst/README.md)** — Root bridge election, port roles/states, rapid convergence, and per-VLAN load balancing.
- **[Lab 09: Static and Default Routing](beginner/Lab%2009%20-%20Static%20and%20Default%20Routing)** — Next-hop/exit-interface routing, default routes, and floating static routes using Administrative Distance (AD).
- **[Lab 10: Single-Area OSPFv2](./02-intermediate/lab-10-single-area-ospfv2/README.md)** — Neighbor adjacencies, DR/BDR election, passive interfaces, and wildcard mask network advertisements.
- **[Lab 11: DHCP Server and Relay](./02-intermediate/lab-11-dhcp-server-and-relay/README.md)** — Local router DHCP address pools, excluded addresses, and `ip helper-address` forwarding across subnets.
- **[Lab 12: NAT and PAT](./02-intermediate/lab-12-nat-and-pat/README.md)** — Static 1:1 NAT mappings, dynamic NAT pools, and Port Address Translation (NAT Overload).
- **[Lab 13: Standard and Extended ACLs](./02-intermediate/lab-13-standard-and-extended-acls/README.md)** — Source/destination/port-based traffic filtering, implicit deny behavior, and optimal ACL placement.

### 🔴 Level 3: Advanced (Enterprise Routing, High Availability & Security)

*Focus: First-hop redundancy, multi-area routing, BGP peering, VPN tunneling, infrastructure security, monitoring, and automation.*

- **Lab 14: First-Hop Redundancy Protocols (HSRP / VRRP)** — Gateway redundancy, virtual IP addresses, priority, and failover behavior. `Planned`
- **Lab 15: Multi-Area OSPFv2 & Route Redistribution** — OSPF area design, ABRs, ASBRs, and redistribution between routing protocols. `Planned`
- **Lab 16: eBGP Peering & Path Attribute Manipulation** — BGP neighbor establishment, AS paths, local preference, and route selection. `Planned`
- **Lab 17: Site-to-Site IPsec VPNs & SSH Management Hardening** — Encrypted site-to-site connectivity, secure remote access, and management-plane protection. `Planned`
- **Lab 18: IPv6 Routing & Addressing** — IPv6 addressing, static routing, and OSPFv3 fundamentals. `Planned`
- **Lab 19: Network Monitoring & Management** — SNMP, Syslog, NTP, and infrastructure monitoring fundamentals. `Planned`
- **Lab 20: Network Automation Fundamentals** — Python, Ansible, and automated network device configuration and verification. `Planned`

---

## 📖 Lab Documentation Standard

Each lab follows a consistent documentation structure designed to reflect practical network engineering workflows:

1. **Objective** — The technical goal and problem the lab addresses.
2. **Network Topology** — Logical network diagram and device connections.
3. **IP Addressing Table** — Device interfaces, IP addresses, subnet masks, and gateways.
4. **Configuration** — Complete, structured, and commented CLI configurations.
5. **Verification** — Relevant `show` commands, expected outputs, and connectivity tests.
6. **Troubleshooting** — Common configuration mistakes, symptoms, and corrective actions.
7. **Key Takeaways** — Technical concepts learned and operational considerations.

---

## 💻 Technical Skills Demonstrated

The following table represents the technologies covered throughout this portfolio. Skills will be expanded as additional labs are completed and validated.

| Category | Technologies |
|---|---|
| Layer 2 Switching | VLANs, 802.1Q, STP, RSTP, PVST, EtherChannel |
| Routing | Static Routing, Default Routing, OSPF, BGP |
| Network Services | DHCP, NAT, PAT |
| Network Security | Port Security, Standard ACLs, Extended ACLs, SSH |
| High Availability | HSRP, VRRP |
| VPN Technologies | Site-to-Site IPsec VPN |
| Network Monitoring | SNMP, Syslog, NTP |
| Network Automation | Python, Ansible |
| Network Simulation | EVE-NG, Cisco IOSv, Cisco IOSvL2, VPCS |

---

## 🛠️ Lab Environment & Tooling

| Component | Technology |
|---|---|
| Network Emulation | EVE-NG |
| Virtual Routers | Cisco IOSv |
| Virtual Switches | Cisco IOSvL2 |
| Virtual Firewalls | Fortigate |
| End Devices | VPCS |
| Topology Files | EVE-NG `.unl` files |
| Documentation | Markdown |
| Network Diagrams | ASCII Architecture Diagrams and EVE-NG Topology Exports |

---

## 📬 Connect & Feedback

If you are a fellow network engineer, hiring manager, or student reviewing these labs, feel free to open an issue or reach out.

- **LinkedIn:** `(https://www.linkedin.com/in/albert-calabano/)`
- **Certifications / Target Track:** `CCNA, Fortinet NSE 4`

Feedback, technical discussions, and suggestions for improving these labs are always welcome.

---

*This portfolio is an ongoing technical learning project focused on developing practical network engineering skills through hands-on implementation, verification, and troubleshooting.*
