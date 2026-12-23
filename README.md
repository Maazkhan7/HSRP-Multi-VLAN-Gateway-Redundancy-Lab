# 🔁 HSRP Multi-VLAN Gateway Redundancy Lab

> **Enterprise-grade gateway failover** across 5 VLANs using Hot Standby Router Protocol, OSPF, centralized DHCP relay, and HTTP reachability — built in Cisco Packet Tracer.

---

![Cisco](https://img.shields.io/badge/Cisco-PacketTracer-1ba0d7?style=flat-square&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-HSRP%20%7C%20OSPF%20%7C%20DHCP-0a6640?style=flat-square)
![VLANs](https://img.shields.io/badge/VLANs-5%20Segments-8b5cf6?style=flat-square)
![Status](https://img.shields.io/badge/Lab%20Status-Fully%20Verified-22c55e?style=flat-square)
![Level](https://img.shields.io/badge/Level-CCNA%20200--301-ef4444?style=flat-square)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Topology](#-topology)
- [IP Addressing Scheme](#-ip-addressing-scheme)
- [Technologies Used](#-technologies-used)
- [Implementation Details](#-implementation-details)
  - [Switch Configuration](#switch-sw-1)
  - [DHCP Server](#dhcp-server)
  - [R1 Configuration](#router-r1)
  - [R2 Configuration](#router-r2)
  - [ISP Configuration](#isp-router)
- [HSRP Role Distribution](#-hsrp-role-distribution)
- [Verification Screenshots](#-verification-screenshots)
- [Key Learning Outcomes](#-key-learning-outcomes)
- [How to Run](#-how-to-run)

---

## 🔍 Overview

This lab simulates a **dual-router enterprise access layer** with full gateway redundancy. The network supports **10 end-user PCs** across 5 VLANs, all receiving dynamic IP addresses from a centralized DHCP server via relay agents, routing through HSRP virtual gateways, and reaching both internal HTTP resources and an upstream ISP through OSPF.

**The core challenge solved:** If either R1 or R2 fails, hosts in every VLAN automatically switch to the surviving router — **zero manual intervention required.**

---

## 🗺 Topology

![Network topology](images/topology.png)

```
                         ┌─────────┐
                         │   ISP   │  10.1.1.0/24
                         └────┬────┘
                    1.1.1.x / 2.1.1.x (OSPF)
               ┌──────────────┴──────────────┐
          ┌────┴────┐                   ┌────┴────┐
          │   R1    │                   │   R2    │
          │ 2911    │◄──────────────────│ 2911    │
          └────┬────┘   (same switch)   └────┬────┘
               └──────────────┬──────────────┘
                          ┌───┴───┐
                          │  SW-1 │  (L2 Switch)
                          └───┬───┘
              ┌───────────────┼───────────────┐
         VLAN10           VLAN20~40        VLAN50
      192.168.1.0/24   192.168.2-4.0/24  192.168.5.0/24
       PC0, PC1          PC2–PC7          PC8, PC9

                    ┌──────────────┐
                    │ DHCP+HTTP    │  10.1.1.2
                    │ Server       │
                    └──────────────┘
```

---

## 📊 IP Addressing Scheme

| Segment | Network | HSRP VIP | R1 Subif | R2 Subif | DHCP Pool Start |
|---------|---------|-----------|----------|----------|-----------------|
| VLAN 10 | 192.168.1.0/24 | 192.168.1.1 | .2 | .3 | 192.168.1.10 |
| VLAN 20 | 192.168.2.0/24 | 192.168.2.1 | .2 | .3 | 192.168.2.10 |
| VLAN 30 | 192.168.3.0/24 | 192.168.3.1 | .2 | .3 | 192.168.3.10 |
| VLAN 40 | 192.168.4.0/24 | 192.168.4.1 | .2 | .3 | 192.168.4.10 |
| VLAN 50 | 192.168.5.0/24 | 192.168.5.1 | .2 | .3 | 192.168.5.10 |
| Server LAN | 10.1.1.0/24 | — | — | — | Static: .2 |
| R1 → ISP | 1.1.1.0/24 | — | 1.1.1.2 | — | — |
| R2 → ISP | 2.1.1.0/24 | — | — | 2.1.1.2 | — |

---

## ⚙️ Technologies Used

| Technology | Purpose |
|-----------|---------|
| **HSRP (Hot Standby Router Protocol)** | Virtual gateway redundancy — one active, one standby per VLAN |
| **802.1Q Trunking / Router-on-a-Stick** | Inter-VLAN routing via subinterfaces on R1 and R2 |
| **OSPF Area 0** | Dynamic routing between both routers and ISP |
| **DHCP Relay (ip helper-address)** | Forward DHCP broadcasts from all VLANs to centralized server |
| **Centralized DHCP Server** | Single server handles 5 VLAN pools + server pool |
| **HTTP Server** | Validates cross-VLAN and cross-router reachability |
| **VLANs + Access/Trunk Ports** | Layer-2 segmentation via managed switch |

---

## 🔧 Implementation Details

### Switch (SW-1)

```cisco
! VLAN Creation
vlan 10
 name VLAN10
vlan 20
 name VLAN20
vlan 30
 name VLAN30
vlan 40
 name VLAN40
vlan 50
 name VLAN50

! Access ports for PCs
interface range fastEthernet 0/1-2
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/3-4
 switchport mode access
 switchport access vlan 20
interface range fastEthernet 0/5-6
 switchport mode access
 switchport access vlan 30
interface range fastEthernet 0/7-8
 switchport mode access
 switchport access vlan 40
interface range fastEthernet 0/9-10
 switchport mode access
 switchport access vlan 50

! Trunk ports to R1 and R2
interface fastEthernet 0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50
interface fastEthernet 0/23
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50
```

---

### DHCP Server

Six pools configured (one per VLAN + serverPool):

| Pool Name | Default Gateway | DNS | Start IP | Max Users |
|-----------|----------------|-----|----------|-----------|
| VLAN 10 | 192.168.1.1 | 8.8.8.8 | 192.168.1.10 | 246 |
| VLAN 20 | 192.168.2.1 | 8.8.8.8 | 192.168.2.10 | 246 |
| VLAN 30 | 192.168.3.1 | 8.8.8.8 | 192.168.3.10 | 246 |
| VLAN 40 | 192.168.4.1 | 8.8.8.8 | 192.168.4.10 | 246 |
| VLAN 50 | 192.168.5.1 | 8.8.8.8 | 192.168.5.10 | 246 |
| serverPool | 0.0.0.0 | 0.0.0.0 | 10.1.1.0 | 512 |

> All DHCP gateways point to the **HSRP Virtual IP** — not the physical router interface.

---

### Router R1

```cisco
! Subinterfaces for all VLANs
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.2 255.255.255.0
 standby 1 ip 192.168.1.1
 standby 1 priority 100
 standby 1 preempt

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.2 255.255.255.0
 standby 1 ip 192.168.2.1
 standby 1 priority 100
 standby 1 preempt

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.3.2 255.255.255.0
 standby 1 ip 192.168.3.1
 standby 1 priority 110    ! R1 is ACTIVE for VLANs 30 & 40
 standby 1 preempt

interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.4.2 255.255.255.0
 standby 1 ip 192.168.4.1
 standby 1 priority 110
 standby 1 preempt

interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.5.2 255.255.255.0
 standby 1 ip 192.168.5.1
 standby 1 priority 100
 standby 1 preempt

! DHCP Relay
interface gigabitEthernet 0/0.10
 ip helper-address 10.1.1.2
! (same helper-address applied to all subinterfaces)

! Uplink to ISP
interface gigabitEthernet 0/1
 ip address 1.1.1.2 255.255.255.0

! OSPF
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
 network 192.168.5.0 0.0.0.255 area 0
 network 1.1.1.0 0.0.0.255 area 0
```

---

### Router R2

```cisco
! Subinterfaces — R2 is ACTIVE for VLANs 10, 20, 50 (priority 110)
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.3 255.255.255.0
 standby 1 ip 192.168.1.1
 standby 1 priority 110    ! R2 ACTIVE for VLANs 10, 20, 50
 standby 1 preempt

interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.3 255.255.255.0
 standby 1 ip 192.168.2.1
 standby 1 priority 110
 standby 1 preempt

interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.3.3 255.255.255.0
 standby 1 ip 192.168.3.1
 standby 1 priority 100    ! R2 STANDBY for VLANs 30, 40
 standby 1 preempt

interface gigabitEthernet 0/0.40
 encapsulation dot1Q 40
 ip address 192.168.4.3 255.255.255.0
 standby 1 ip 192.168.4.1
 standby 1 priority 100
 standby 1 preempt

interface gigabitEthernet 0/0.50
 encapsulation dot1Q 50
 ip address 192.168.5.3 255.255.255.0
 standby 1 ip 192.168.5.1
 standby 1 priority 110
 standby 1 preempt

! Uplink to ISP
interface gigabitEthernet 0/2
 ip address 2.1.1.2 255.255.255.0

! OSPF
router ospf 1
 network 192.168.1.0 0.0.0.255 area 0
 network 192.168.2.0 0.0.0.255 area 0
 network 192.168.3.0 0.0.0.255 area 0
 network 192.168.4.0 0.0.0.255 area 0
 network 192.168.5.0 0.0.0.255 area 0
 network 2.1.1.0 0.0.0.255 area 0
```

---

### ISP Router

```cisco
interface gigabitEthernet 0/0
 ip address 10.1.1.1 255.255.255.0    ! To DHCP/HTTP server

interface gigabitEthernet 0/1
 ip address 1.1.1.1 255.255.255.0    ! To R1

interface gigabitEthernet 0/2
 ip address 2.1.1.1 255.255.255.0    ! To R2

router ospf 1
 network 10.1.1.0 0.0.0.255 area 0
 network 1.1.1.0 0.0.0.255 area 0
 network 2.1.1.0 0.0.0.255 area 0
```

---

## 🏆 HSRP Role Distribution

The HSRP active/standby roles are **split deliberately** across R1 and R2 to load-balance traffic:

| VLAN | Virtual IP | Active Router | Standby Router | Active Priority |
|------|-----------|--------------|----------------|----------------|
| VLAN 10 | 192.168.1.1 | **R2** | R1 | 110 |
| VLAN 20 | 192.168.2.1 | **R2** | R1 | 110 |
| VLAN 30 | 192.168.3.1 | **R1** | R2 | 110 |
| VLAN 40 | 192.168.4.1 | **R1** | R2 | 110 |
| VLAN 50 | 192.168.5.1 | **R2** | R1 | 110 |

> `preempt` is configured on both routers, so they automatically reclaim the Active role after recovering from a failure.

---

## ✅ Verification Screenshots

| Test | Command | Result |
|------|---------|--------|
| PC0 → HTTP Server | `ping 10.1.1.2` | ✅ 4/4 replies, TTL=126 |
| PC0 → Cross-VLAN | `ping 192.168.3.11` | ✅ 4/4 replies, TTL=127 |
| PC7 → HTTP Server | `ping 10.1.1.2` | ✅ 4/4 replies, TTL=126 |
| PC7 → VLAN 10 host | `ping 192.168.1.10` | ✅ 4/4 replies, TTL=127 |
| PC4 → HTTP page | Web browser `http://10.1.1.2` | ✅ HSRP page loaded |
| R1 HSRP state | `show standby brief` | ✅ Active on VLANs 30, 40 |
| R2 HSRP state | `show standby brief` | ✅ Active on VLANs 10, 20, 50 |
| ISP routing | `show ip route` | ✅ OSPF routes for all 5 VLANs via both next-hops |

---

## 📚 Key Learning Outcomes

- **HSRP mechanics** — understanding priority, preempt, virtual MAC, Active/Standby election
- **Load balancing with HSRP** — splitting active roles across routers per VLAN avoids single-router bottleneck
- **Router-on-a-stick** — configuring 802.1Q subinterfaces for inter-VLAN routing without a Layer-3 switch
- **DHCP relay (`ip helper-address`)** — forwarding unicast DHCP requests to a server on a different subnet
- **OSPF multi-router** — advertising all VLAN subnets so ISP learns paths via both R1 and R2 (ECMP)
- **End-to-end verification** — systematic use of ping, web browser, and `show` commands to confirm every layer

---

## 🚀 How to Run

1. **Requirements:** Cisco Packet Tracer 8.x or later
2. Open the `.pkt` file in Packet Tracer
3. Wait ~30 seconds for OSPF and HSRP to converge (watch interface lights go green)
4. Open any PC → Desktop → Command Prompt
5. Run `ipconfig` to verify DHCP address assignment
6. Ping the HTTP server: `ping 10.1.1.2`
7. Open Web Browser → navigate to `http://10.1.1.2` to verify HTTP reachability
8. On R1/R2, run `show standby brief` to verify HSRP roles

**To simulate failover:** Shutdown R1's interface (`interface gig0/0` → `shutdown`) and watch R2 take over Active for all VLANs within ~10 seconds.

---

## 🏷 Tags

`#CCNA` `#HSRP` `#Cisco` `#PacketTracer` `#NetworkRedundancy` `#OSPF` `#VLAN` `#DHCPRelay` `#InterVLANRouting` `#RouterOnAStick` `#GatewayFailover` `#Networking` `#CiscoLab`

---

*Built as part of CCNA 200-301 exam preparation. Lab designed to cover exam domains: Network Fundamentals, Network Access, IP Connectivity, and IP Services.*

---

## 📸 Screenshots

**Ping**

![Ping](images/01-ping.png)

**Web browser**

![Web browser](images/02-web-browser.png)

**R2 ping**

![R2 ping](images/03-r2-ping.png)

**R2 HSRP brief**

![R2 HSRP brief](images/04-r2-hsrp-brief.png)

**R1 HSRP brief**

![R1 HSRP brief](images/05-r1-hsrp-brief.png)

**R1 HSRP brief**

![R1 HSRP brief](images/06-r1-hsrp-brief.png)

**ISP IP route**

![ISP IP route](images/07-isp-ip-route.png)

**DHCP server pools**

![DHCP server pools](images/08-dhcp-server-pools.png)
