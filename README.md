# Enterprise Branch & HQ Network Infrastructure Lab

![Cisco IOS](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Simulator-Packet%20Tracer%20%7C%20GNS3-2E8B57?style=flat-square)
![Networking](https://img.shields.io/badge/Focus-Switching%20%26%20Routing-0A66C2?style=flat-square)

A multi-site enterprise network engineering lab built in **Cisco Packet Tracer / GNS3** demonstrating end-to-end Layer 1 through Layer 3 design, segmentation, Inter-VLAN routing, static routing, and systematic fault-injection troubleshooting.

---

## Table of Contents
- [Project Overview](#-project-overview)
- [Network Topology](#-network-topology)
- [IPv4 VLSM Addressing Plan](#-ipv4-vlsm-addressing-plan)
- [Key Concepts Implemented](#-key-concepts-implemented)
- [Device Configurations](#-device-configurations)
- [Verification & Validation](#-verification--validation)
- [Fault-Injection Troubleshooting Labs](#-fault-injection-troubleshooting-labs)
- [How to Run This Lab](#-how-to-run-this-lab)

---

## 📌 Project Overview

This project simulates connectivity between a **Branch Office (Site A)** and **Headquarters (Site B)** over a point-to-point WAN link:
- **Site A (Branch Office):** Uses a Layer 2 access switch (`SW1`) segmented into multiple VLANs, connected via a hardened IEEE 802.1Q trunk (with a dedicated Native VLAN) to a branch router (`R1`) performing **Router-on-a-Stick (ROAS)** Inter-VLAN routing.
- **Site B (Headquarters):** Uses a multilayer switch (`L3-SW2`) performing wire-speed hardware **Layer 3 SVI routing** and connecting to the WAN via a **Layer 3 Routed Port**.
- **WAN & Reachability:** Both sites exchange traffic using bidirectional **Static Routes** and utilize virtual **Loopback interfaces** (`/32`) for deterministic reachability testing and device identification.

---

## 🗺️ Network Topology

```text
  [PC1 - VLAN 10]                                         [PC3 - VLAN 30]
  192.168.100.50/26                                       192.168.100.100/28
        | (Fa0/1)                                               | (Fa0/1)
     +-----+       Gi0/1 (Trunk)       Gi0/1 (WAN /30)       +--------+
     | SW1 |=========================[ R1 ]-----------------[ L3-SW2 ]
     +-----+      Native VLAN 999      |  10.10.10.1   .2     +--------+
        | (Fa0/2)                  [Lo0: 1.1.1.1/32]       [Lo0: 2.2.2.2/32]
  [PC2 - VLAN 20]                                               | (Fa0/2)
  192.168.100.70/27                                      [Server1 - VLAN 40]
                                                          192.168.100.115/29
```

### Hardware & Simulation Inventory
| Device | Role | Model (Packet Tracer / GNS3) | Key Interfaces |
| :--- | :--- | :--- | :--- |
| **`SW1`** | Site A Access Switch | Cisco Catalyst 2960 | `Fa0/1`, `Fa0/2`, `Gi0/1` |
| **`R1`** | Site A Branch Router | Cisco 1941 / 2911 ISR | `Lo0`, `Gi0/0` (`.10`, `.20`, `.999`), `Gi0/1` |
| **`L3-SW2`** | Site B Core Multilayer Switch | Cisco Catalyst 3560 / 3650 | `Lo0`, `Fa0/1`, `Fa0/2`, `Gi0/1`, `Vlan30`, `Vlan40` |
| **`PC1` – `PC3`** | Department Workstations | Generic End Devices | NIC (`FastEthernet0`) |
| **`Server1`** | Internal Application Server | Generic Server | NIC (`FastEthernet0`) |

---

## 🧮 IPv4 VLSM Addressing Plan

The internal address space `192.168.100.0/24` is carved using **Variable Length Subnet Masking (VLSM)** from largest to smallest host requirement to prevent address overlap and conserve IP space, paired with a `/30` subnet for the point-to-point WAN link.

| Segment / Purpose | Host Need | Network / CIDR | Subnet Mask | First Usable (Gateway) | Last Usable | Broadcast |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLAN 10 (`Sales`)** | 50 hosts | `192.168.100.0/26` | `255.255.255.192` | `192.168.100.1` | `192.168.100.62` | `192.168.100.63` |
| **VLAN 20 (`HR`)** | 25 hosts | `192.168.100.64/27` | `255.255.255.224` | `192.168.100.65` | `192.168.100.94` | `192.168.100.95` |
| **VLAN 30 (`IT_Admin`)** | 12 hosts | `192.168.100.96/28` | `255.255.255.240` | `192.168.100.97` | `192.168.100.110` | `192.168.100.111` |
| **VLAN 40 (`Servers`)** | 6 hosts | `192.168.100.112/29` | `255.255.255.248` | `192.168.100.113` | `192.168.100.118` | `192.168.100.119` |
| **WAN Link (`R1`–`L3-SW2`)** | 2 hosts | `10.10.10.0/30` | `255.255.255.252` | `10.10.10.1` (`R1`) | `10.10.10.2` (`L3-SW2`) | `10.10.10.3` |
| **`R1` Loopback0** | Router ID | `1.1.1.1/32` | `255.255.255.255` | `1.1.1.1` | — | — |
| **`L3-SW2` Loopback0** | Core ID | `2.2.2.2/32` | `255.255.255.255` | `2.2.2.2` | — | — |

### End-Host Static IP Assignments
| Host | VLAN | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| **`PC1`** | VLAN 10 | `192.168.100.50` | `255.255.255.192` | `192.168.100.1` |
| **`PC2`** | VLAN 20 | `192.168.100.70` | `255.255.255.224` | `192.168.100.65` |
| **`PC3`** | VLAN 30 | `192.168.100.100` | `255.255.255.240` | `192.168.100.97` |
| **`Server1`** | VLAN 40 | `192.168.100.115` | `255.255.255.248` | `192.168.100.113` |

---

## 🧠 Key Concepts Implemented

- **Layer 1 Characteristics & Collision Domains:** Explicit `speed` and `duplex` configuration (`100/full` on access links, `1000/full` on WAN links) to eliminate half-duplex collisions and prevent duplex mismatches.
- **Layer 2 Switching, MAC Learning & ARP:** Dynamic MAC address table population, Layer 2 broadcast domain isolation per VLAN, and local ARP resolution boundaries across router hops.
- **IEEE 802.1Q Trunking & Native VLAN Hardening:** Trunk link configured with `switchport nonegotiate`, restricted allowed VLAN lists, and a dedicated unused Native VLAN (`999`) to mitigate VLAN hopping risks.
- **Inter-VLAN Routing Architectures:**
  - **Router-on-a-Stick (ROAS):** Logical `802.1Q` subinterfaces (`Gi0/0.10`, `Gi0/0.20`, `Gi0/0.999 native`) on `R1`.
  - **Multilayer Switching:** Global `ip routing`, Switched Virtual Interfaces (`interface vlan 30`, `interface vlan 40`), and a Layer 3 Routed Port (`no switchport`) on `L3-SW2`.
- **Network Layer Routing & Loopbacks:** Evaluation of Connected (`C`), Local (`L` `/32`), and Static (`S`) routes, Longest Prefix Match behavior, and always-up `Loopback0` interfaces for resilient reachability testing.

---

## ⚙️ Device Configurations

<details>
<summary><strong>1. SW1 Configuration (Layer 2 Access Switch)</strong></summary>

```ios
enable
configure terminal
hostname SW1

! Create Data VLANs and Dedicated Native VLAN
vlan 10
 name Sales
vlan 20
 name HR
vlan 999
 name Native_Unused
exit

! Configure Access Ports with explicit Layer 1 Speed & Duplex
interface FastEthernet0/1
 description PC1_Sales
 switchport mode access
 switchport access vlan 10
 speed 100
 duplex full
 no shutdown

interface FastEthernet0/2
 description PC2_HR
 switchport mode access
 switchport access vlan 20
 speed 100
 duplex full
 no shutdown

! Configure Hardened 802.1Q Trunk to R1
interface GigabitEthernet0/1
 description Trunk_to_R1
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,999
 no shutdown
end
write memory
```
</details>

<details>
<summary><strong>2. R1 Configuration (Branch Router — ROAS & Static Routing)</strong></summary>

```ios
enable
configure terminal
hostname R1

! Logical Loopback Interface
interface Loopback0
 ip address 1.1.1.1 255.255.255.255
exit

! Router-on-a-Stick Subinterfaces
interface GigabitEthernet0/0
 no shutdown
exit

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.100.1 255.255.255.192

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.100.65 255.255.255.224

interface GigabitEthernet0/0.999
 encapsulation dot1Q 999 native
exit

! Point-to-Point WAN Link to HQ Core Switch
interface GigabitEthernet0/1
 description WAN_to_HQ_L3-SW2
 ip address 10.10.10.1 255.255.255.252
 speed 1000
 duplex full
 no shutdown
exit

! Static Routes to Site B Subnets and Loopback
ip route 192.168.100.96 255.255.255.240 10.10.10.2
ip route 192.168.100.112 255.255.255.248 10.10.10.2
ip route 2.2.2.2 255.255.255.255 10.10.10.2
end
write memory
```
</details>

<details>
<summary><strong>3. L3-SW2 Configuration (Core Layer 3 Switch — SVIs & Routed Port)</strong></summary>

```ios
enable
configure terminal
hostname L3-SW2

! Enable Layer 3 IP Routing Globally
ip routing

! Create VLANs and Assign Access Ports
vlan 30
 name IT_Admin
vlan 40
 name Servers
exit

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
 no shutdown

interface FastEthernet0/2
 switchport mode access
 switchport access vlan 40
 no shutdown

! Switched Virtual Interfaces (Default Gateways)
interface vlan 30
 ip address 192.168.100.97 255.255.255.240
 no shutdown

interface vlan 40
 ip address 192.168.100.113 255.255.255.248
 no shutdown

! Layer 3 Routed Port for WAN Uplink
interface GigabitEthernet0/1
 no switchport
 ip address 10.10.10.2 255.255.255.252
 speed 1000
 duplex full
 no shutdown

! Logical Loopback Interface
interface Loopback0
 ip address 2.2.2.2 255.255.255.255
exit

! Return Static Routes to Site A Subnets and Loopback
ip route 192.168.100.0 255.255.255.192 10.10.10.1
ip route 192.168.100.64 255.255.255.224 10.10.10.1
ip route 1.1.1.1 255.255.255.255 10.10.10.1
end
write memory
```
</details>

---

## 🔍 Verification & Validation

Use the following Cisco IOS and host CLI commands to validate each layer of the network:

| Layer / Feature | Device | Command | Expected Result |
| :--- | :--- | :--- | :--- |
| **Layer 1 Status & Duplex** | `SW1` / `R1` | `show interfaces status` | `Fa0/1` & `Fa0/2` show `connected`, `100`, `full`; zero CRC/late collision errors. |
| **VLAN & Trunking** | `SW1` | `show interfaces trunk` | `Gi0/1` is `trunking` (`802.1q`), Native VLAN `999`, allowed VLANs `10,20,999`. |
| **Routing Table (`C`/`L`/`S`)** | `R1` / `L3-SW2` | `show ip route` | Displays `/32` `L` routes, directly attached `C` routes, and remote `S` routes. |
| **Loopback Reachability** | `R1` | `ping 2.2.2.2 source loopback 0` | `!!!!!` (100% success), verifying bidirectional WAN routing. |
| **End-to-End Connectivity** | `PC1` | `ping 192.168.100.115` | Successful ICMP replies from `Server1` across both sites. |
| **ARP & MAC Scope** | `PC1` / `SW1` | `arp -a` / `show mac address-table` | `PC1` caches only its gateway MAC (`192.168.100.1`), confirming local MAC scope. |


## 🚀 How to Run This Lab

1. Clone this repository or download the `.pkt` topology file from the `/topology` directory.
2. Open the topology in **Cisco Packet Tracer** (v8.2 or newer) or recreate the connections in **GNS3**.
3. Apply the startup configurations from the `/configs` directory (`SW1.cfg`, `R1.cfg`, `L3-SW2.cfg`).
4. Run the verification commands listed in [Verification & Validation](#-verification--validation) to confirm full cross-site connectivity.
