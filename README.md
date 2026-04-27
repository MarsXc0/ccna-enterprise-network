# 🌐 Enterprise Network Design & Implementation — Multi-Branch Infrastructure
 
> **ITI Alexandria — CCNA Capstone Project — 2025**
> **Team:** Assem Ragab · Mohamed Mostafa · Emad Singab
> **Supervisor:** Eng. Ekram Abd Elwahab
> **Tool:** Cisco Packet Tracer
 
---
 
## Table of Contents
 
- [Project Overview](#project-overview)
- [Network Topology](#network-topology)
- [Branch 1 — Alexandria](#branch-1--alexandria)
- [Branch 2 — Cairo](#branch-2--cairo)
- [Branch 3 — Data Center](#branch-3--data-center)
- [Protocols & Technologies](#protocols--technologies)
- [IP Schema](#ip-schema)
- [Security Features](#security-features)
- [Services Configuration](#services-configuration)
- [Routing — OSPF](#routing--ospf)
- [High Availability — HSRP](#high-availability--hsrp)
- [EtherChannel — LACP](#etherchannel--lacp)
- [Remote Access — SSH](#remote-access--ssh)
- [AAA Authentication — RADIUS](#aaa-authentication--radius)
- [NAT & Internet Access](#nat--internet-access)
- [Key Highlights](#key-highlights)
- [Team](#team)
---
 
## Project Overview
 
This project simulates a **real-world enterprise network** built from scratch in **Cisco Packet Tracer**. It covers three interconnected sites:
 
- **Alexandria Branch** — End-user site with VLANs 50–80
- **Cairo Branch** — End-user site with VLANs 10–40
- **Data Center** — Centralized services hub (DHCP, FTP, AAA, Web)
The design follows a **three-tier hierarchical model** (Access → Distribution → Core), ensuring scalability, redundancy, and security across all branches. Every device is fully configured and all services are verified and working.
 
---
 
## Network Topology
 
```
                        [ Internet ]
                              |
                          GW-Router
                         /    |    \
                        /     |     \
               Alex-Router  Cairo-Router  DC-Router
                   |               |           |
               SWA-D1/D2       SWC-D1/D2   DC Switches
                   |               |           |
             Access Switches  Access Switches  Servers
                   |               |
               End Devices     End Devices
```
 
| Branch | Devices | VLANs | Role |
|--------|---------|-------|------|
| **Alexandria** | 1 Router, 2 L3 Switches, 3 Access Switches | 50, 60, 70, 80 | End-user branch |
| **Cairo** | 1 Router, 2 L3 Switches, 3 Access Switches | 10, 20, 30, 40 | End-user branch |
| **Data Center** | 1 Core Router, 2 Distribution Switches | 130, 140, 150, 160 | Centralized services |
 
---
 
## Branch 1 — Alexandria
 
### Overview
The Alexandria branch serves departments segmented across **VLANs 50–80** (Finance, Marketing, Support, Guests). It uses two distribution layer switches (**SWA-D1** and **SWA-D2**) for redundancy, with HSRP providing gateway failover.
 
### Devices
- **1 Router** (RID: 1.1.1.1) — Branch gateway, handles OSPF and routing to other sites
- **2 Distribution Switches** (SWA-D1, SWA-D2) — L3 multilayer switches doing inter-VLAN routing, HSRP, OSPF, EtherChannel
- **3 Access Switches** — L2 switches providing end-user connectivity with Port Security, BPDU Guard, DHCP Snooping, ARP Inspection
### HSRP Role Split
| VLAN | Active Gateway | Standby Gateway |
|------|---------------|-----------------|
| 50, 60 | SWA-D1 (priority 102) | SWA-D2 (priority 100) |
| 70, 80 | SWA-D2 (priority 102) | SWA-D1 (priority 100) |
 
### Router Interface Configuration
```
GigabitEthernet0/0 → 192.168.1.33/30  (to SWA-D1)
GigabitEthernet0/1 → 192.168.1.37/30  (to SWA-D2)
Serial0/0/0        → 192.168.1.17/30  (WAN link)
Serial0/1/0        → 192.168.1.14/30  (WAN link)
Serial0/1/1        → 192.168.1.10/30  (WAN link)
```
 
---
 
## Branch 2 — Cairo
 
### Overview
The Cairo branch mirrors the Alexandria design, serving departments across **VLANs 10–40** (Management, HR, IT, Sales). It connects to the Data Center and other branches via OSPF over serial WAN links. It also handles internet access via **PAT** and uses **Static NAT** to expose the web server publicly.
 
### Devices
- **1 Router** (RID: 2.2.2.2) — Branch gateway with OSPF, PAT, Static NAT, SSH
- **2 Distribution Switches** (SWC-D1, SWC-D2) — L3 routing, HSRP, OSPF, LACP EtherChannel
- **3 Access Switches** — L2 with DHCP Snooping, DAI, Port Security, PortFast, BPDU Guard
### HSRP Role Split
| VLAN | Active Gateway | Standby Gateway |
|------|---------------|-----------------|
| 10, 20 | SWC-D1 (priority 102) | SWC-D2 (priority 100) |
| 30, 40 | SWC-D2 (priority 102) | SWC-D1 (priority 100) |
 
### Router Interface Configuration
```
GigabitEthernet0/0 → 192.168.1.25/30  (to SWC-D1)
GigabitEthernet0/1 → 192.168.1.29/30  (to SWC-D2)
Serial0/0/0        → 192.168.1.5/30   (WAN link)
Serial0/0/1        → 192.168.1.1/30   (WAN link)
Serial0/1/1        → 192.168.1.9/30   (WAN link)
```
 
---
 
## Branch 3 — Data Center
 
### Overview
The Data Center is the **core hub** of the entire network. It hosts all centralized services and connects to both Alexandria and Cairo branches via OSPF. All branch devices rely on the Data Center for IP addresses (DHCP), authentication (AAA/RADIUS), file backup (FTP), and web access.
 
### Devices
- **1 Core Router** (RID: 3.3.3.3) — Connects Data Center to all branches via OSPF
- **2 Distribution Switches** — L3 switches managing VLAN routing and uplinks to servers
### Hosted Services
| VLAN | Service | IP Address |
|------|---------|------------|
| VLAN 130 | DHCP Server | 192.168.130.100 |
| VLAN 140 | FTP Server | 192.168.140.100 |
| VLAN 150 | AAA (RADIUS) + Web Server | 192.168.150.200 / 192.168.150.100 |
| VLAN 160 | ADC + PDC | 192.168.160.x |
 
---
 
## Protocols & Technologies
 
| Category | Protocol / Feature | Purpose |
|----------|--------------------|---------|
| **Switching** | VLANs (10–80, 130–160) | Department segmentation |
| **Switching** | 802.1Q Trunking (Native VLAN 99) | Inter-switch VLAN traffic |
| **Switching** | Inter-VLAN Routing (SVIs) | L3 routing on multilayer switches (no Router-on-a-Stick) |
| **Switching** | Rapid-PVST+ | Loop-free L2 topology with fast STP convergence |
| **Switching** | EtherChannel (LACP) | Port-Channel22 for bandwidth aggregation & redundancy |
| **Switching** | PortFast + BPDU Guard | Fast access port activation + rogue switch protection |
| **Routing** | OSPF Area 0 | Dynamic routing between all branches |
| **Routing** | Static NAT | Web server exposed publicly via IP 50.50.50.2 |
| **Routing** | PAT | Internet access for all internal users |
| **Redundancy** | HSRP | Dual gateway failover per branch |
| **Security** | AAA / RADIUS | Centralized device authentication |
| **Security** | DHCP Snooping | Prevents rogue DHCP servers |
| **Security** | Dynamic ARP Inspection (DAI) | Prevents ARP spoofing/poisoning |
| **Security** | Port Security | Restricts MAC addresses on access ports |
| **Security** | SSH (VTY lines) | Encrypted remote management (Telnet disabled) |
| **Services** | DHCP | Centralized IP allocation per VLAN |
| **Services** | FTP | Configuration backup and recovery |
| **Services** | Web Server | Internal + external HTTP access |
 
---
 
## IP Schema
 
### User VLANs (Cairo & Alexandria Branches)
| VLAN | Department | Subnet | Virtual Gateway (HSRP) |
|------|------------|--------|------------------------|
| 10 | Management | 192.168.10.0/24 | 192.168.10.254 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.254 |
| 30 | IT | 192.168.30.0/24 | 192.168.30.254 |
| 40 | Sales | 192.168.40.0/24 | 192.168.40.254 |
| 50 | Finance | 192.168.50.0/24 | 192.168.50.254 |
| 60 | Marketing | 192.168.60.0/24 | 192.168.60.254 |
| 70 | Support | 192.168.70.0/24 | 192.168.70.254 |
| 80 | Guests | 192.168.80.0/24 | 192.168.80.254 |
 
### Data Center VLANs
| VLAN | Service | Subnet |
|------|---------|--------|
| 130 | DHCP Server | 192.168.130.0/24 |
| 140 | FTP Server | 192.168.140.0/24 |
| 150 | AAA + Web Server | 192.168.150.0/24 |
| 160 | ADC + PDC | 192.168.160.0/24 |
 
> **DHCP Pools** use the naming scheme `192.168.VLAN-ID.x/24`. Static IPs are excluded for routers and switch interfaces. All branch switches forward DHCP requests to 192.168.130.100 using `ip helper-address`.
 
---
 
## Security Features
 
### 1. AAA / RADIUS Authentication
All network devices authenticate login via a centralized RADIUS server. Local authentication is used as fallback.
 
```
aaa new-model
aaa authentication login default group radius local
radius-server host 192.168.150.200 auth-port 1645 key key
 
line con 0
 login authentication default
line vty 0 4
 login authentication default
 transport input ssh
```
 
**User Accounts:**
| Username | Role |
|----------|------|
| assem | Network User |
| emad | Network User |
| mohamed | Network User |
| admin | Local Admin |
 
### 2. DHCP Snooping
Prevents rogue DHCP servers by trusting only designated uplink ports.
 
```
ip dhcp snooping vlan 10,20,30,40,50,60,70,80
 
interface FastEthernet0/1
 ip dhcp snooping trust    ← trusted uplink to distribution switch
```
 
### 3. Dynamic ARP Inspection (DAI)
Validates ARP packets against the DHCP snooping binding table. Drops unauthorized ARP replies to prevent ARP poisoning attacks.
 
```
ip arp inspection vlan 10,20,30,40,50,60,70,80
 
interface FastEthernet0/1
 ip arp inspection trust   ← trusted uplink only
```
 
### 4. Port Security
Limits the number of MAC addresses per access port to prevent unauthorized device connections.
 
### 5. PortFast & BPDU Guard
```
interface FastEthernet0/23
 switchport access vlan 60
 switchport mode access
 spanning-tree portfast        ← skip STP listening/learning
 spanning-tree bpduguard enable  ← shutdown if BPDU received
```
 
---
 
## Services Configuration
 
### DHCP — Centralized IP Allocation
The Data Center DHCP server handles all VLANs. Branch distribution switches relay requests:
 
```
interface Vlan50
 ip address 192.168.50.251 255.255.255.0
 ip helper-address 192.168.130.100   ← forward DHCP to Data Center
```
 
### FTP — Configuration Backup & Recovery
Used to upload and retrieve device configurations for disaster recovery:
 
```
C:\>ftp 192.168.140.100
Connected to 192.168.140.100
Username: admin / Password: admin
 
ftp> dir
 0: run_config_v1   (2806 bytes)
 1: run_config_v2   (2769 bytes)
```
 
### Web Server — Internal & External Access
Internal IP: `192.168.150.100`
Public IP (via Static NAT): `50.50.50.2`
 
```
Router# show ip nat translations
Inside Global   Inside Local        
50.50.50.2      192.168.150.100    ← web server publicly reachable
```
 
---
 
## Routing — OSPF
 
All routers and L3 distribution switches run **OSPF Area 0** for full dynamic routing across all branches.
 
```
router ospf 1
 router-id 1.1.1.1
 log-adjacency-changes
 
interface GigabitEthernet0/0
 ip ospf 1 area 0
```
 
Each distribution switch advertises its VLAN subnets into OSPF:
```
router ospf 1
 network 192.168.50.0 0.0.0.255 area 0
 network 192.168.60.0 0.0.0.255 area 0
 network 192.168.70.0 0.0.0.255 area 0
 network 192.168.80.0 0.0.0.255 area 0
```
 
**Result:** All 192.168.10.0 → 192.168.160.0 subnets are reachable from any device in any branch.
 
---
 
## High Availability — HSRP
 
Two distribution switches per branch run HSRP to provide a **single virtual gateway IP** to end devices. If the active switch fails, the standby takes over with zero user downtime.
 
```
interface Vlan50
 ip address 192.168.50.251 255.255.255.0
 ip helper-address 192.168.130.100
 standby 50 ip 192.168.50.254    ← virtual gateway IP
 standby 50 priority 102         ← higher priority = active
 standby 50 preempt              ← reclaim active role after recovery
```
 
```
SWA-D1# show standby brief
Interface  Grp  Pri  State    Active           Standby          Virtual IP
Vl50       50   102  Active   local            192.168.50.252   192.168.50.254
Vl60       60   102  Active   local            192.168.60.252   192.168.60.254
Vl70       70   100  Standby  192.168.70.252   local            192.168.70.254
Vl80       80   100  Standby  192.168.80.252   local            192.168.80.254
```
 
---
 
## EtherChannel — LACP
 
Each distribution switch bundles two physical uplinks to the access layer into **Port-Channel22** using LACP active mode. This doubles available bandwidth and provides automatic failover if one link fails.
 
```
interface FastEthernet0/10
 switchport trunk native vlan 99
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 22 mode active
 
interface FastEthernet0/11
 switchport trunk native vlan 99
 switchport trunk encapsulation dot1q
 switchport mode trunk
 channel-group 22 mode active
```
 
```
SWA-D1# show etherchannel summary
Group  Port-channel  Protocol   Ports
22     Po22(SU)      LACP       Fa0/10(P) Fa0/11(P)
```
 
---
 
## Remote Access — SSH
 
All routers and switches use SSH only. Telnet is disabled on all VTY lines.
 
```
ip domain-name cairo.com
crypto key generate rsa   (1024-bit RSA key)
 
line vty 0 4
 login local
 transport input ssh       ← Telnet disabled
 
username admin secret 0000
```
 
---
 
## NAT & Internet Access
 
### Static NAT — Web Server Public Access
```
ip nat inside source static 192.168.150.100 50.50.50.2
```
Maps the internal web server to a public IP, making it reachable from the internet.
 
### PAT — Internet Access for All Users
All internal users share one public IP through Port Address Translation, enabling internet access without requiring individual public IPs.
 
---
 
## Key Highlights
 
- 🏗️ Full **3-tier hierarchical design** (Access → Distribution → Core)
- 🔁 **Dual distribution switches** per branch with HSRP auto-failover (zero downtime)
- 📦 **EtherChannel LACP** — Port-Channel22 doubling uplink bandwidth with redundancy
- 🔐 **AAA/RADIUS** — All devices authenticate against a central RADIUS server
- 💾 **FTP config backup** — All device configs stored and recoverable from FTP server
- 🌐 **Web server** accessible internally and externally via Static NAT (50.50.50.2)
- 🛡️ **DHCP Snooping + DAI + Port Security** protecting all access-layer ports
- 🔒 **SSH-only** VTY remote management with RSA encryption
- 📡 **OSPF Area 0** — Full dynamic routing, all branches reach all VLANs
- ⚡ **Rapid-PVST+** — Fast spanning tree convergence with root bridge election per VLAN
- 🖥️ Centralized **Data Center** hosting DHCP, FTP, AAA/RADIUS, and Web services
---
 
## Team
 
| Name | LinkedIn / GitHub |
|------|-------------------|
| Assem Ragab | [GitHub](https://github.com/MarsXc0) · [LinkedIn](https://www.linkedin.com/in/marsxc0/) |
| Mohamed Mostafa | — |
| Emad Singab | — |
 
---
 
*ITI Alexandria — CCNA Capstone Project — 2025*
 
 
