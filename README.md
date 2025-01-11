# Enterprise Campus & Branch Network Design (Cisco Packet Tracer)

A multi-site enterprise network simulation built in **Cisco Packet Tracer** featuring departmental VLAN segmentation, **Router-on-a-Stick** inter-VLAN routing, centralized **DHCP** (with DHCP relay) and **DNS** services, and **OSPF (Area 0)** dynamic routing across a Headquarters and Branch Office WAN link.

![Network Topology](screenshots/topology.png)

---

## Architecture Overview

The topology models a two-site enterprise infrastructure using Cisco `2911` routers, `2960-24TT` switches, end-user workstations, and a centralized services server:

- **Headquarters (HQ)**
  - **Router1** (`Cisco 2911`): Core gateway performing inter-VLAN routing (`Router-on-a-Stick`) and OSPF routing to the branch site.
  - **Switch0** (`Cisco 2960-24TT`): Access/distribution switch isolating departments into dedicated VLANs (`10`, `20`, `30`, `50`).
  - **Server0** (`Server-PT`): Centralized DHCP and DNS server hosted in the server VLAN (`192.168.50.10`).
  - **Workstations**: `PC1` (HR), `PC2` (Sales), and `PC3` (IT).
- **Branch Office**
  - **Router2** (`Cisco 2911`): Branch gateway connected to HQ over a `/30` WAN link via OSPF.
  - **Switch2** (`Cisco 2960-24TT`): Branch LAN switch.
  - **Workstation**: `PC-Branch` (`192.168.60.10`).

---

## Key Features Implemented

- **VLAN Segmentation:** Logical isolation of HR, Sales, IT, and Server networks on `Switch0`.
- **Inter-VLAN Routing (Router-on-a-Stick):** 802.1Q subinterfaces on `Router1` (`G0/0.10`, `G0/0.20`, `G0/0.30`, `G0/0.50`).
- **Centralized DHCP & Relay:** Dynamic IP assignment across VLANs via `Server0` using `ip helper-address 192.168.50.10` on router subinterfaces.
- **Internal DNS Resolution:** Local `A` record resolution hosted on `Server0` (`192.168.50.10`).
- **Dynamic Routing (OSPF):** Single-area OSPF (`Process ID 1`, `Area 0`) advertising HQ, WAN, and Branch subnets.

---

## Network & IP Addressing Plan

### VLAN & Switch Port Allocation (`Switch0`)

| VLAN ID | Department | Subnet          | Switch Port | Default Gateway |
| ------- | ---------- | --------------- | ----------- | --------------- |
| 10      | HR         | 192.168.10.0/24 | `Fa0/1`     | 192.168.10.1    |
| 20      | SALES      | 192.168.20.0/24 | `Fa0/2`     | 192.168.20.1    |
| 30      | IT         | 192.168.30.0/24 | `Fa0/3`     | 192.168.30.1    |
| 50      | SERVER     | 192.168.50.0/24 | `Fa0/4`     | 192.168.50.1    |

### Device Interface Addressing

| Device    | Interface / Role       | IP Address      | Subnet Mask     |
| --------- | ---------------------- | --------------- | --------------- |
| Router1   | `G0/0.10` (HR GW)      | `192.168.10.1`  | `255.255.255.0` |
| Router1   | `G0/0.20` (Sales GW)   | `192.168.20.1`  | `255.255.255.0` |
| Router1   | `G0/0.30` (IT GW)      | `192.168.30.1`  | `255.255.255.0` |
| Router1   | `G0/0.50` (Server GW)  | `192.168.50.1`  | `255.255.255.0` |
| Router1   | `G0/1` (WAN to Branch) | `10.0.0.1`      | `255.255.255.252` |
| Router2   | `G0/0` (WAN to HQ)     | `10.0.0.2`      | `255.255.255.252` |
| Router2   | `G0/1` (Branch GW)     | `192.168.60.1`  | `255.255.255.0` |
| Server0   | `FastEthernet0`        | `192.168.50.10` | `255.255.255.0` |
| PC-Branch | Branch Host            | `192.168.60.10` | `255.255.255.0` |

---

## Services & Routing Configuration

### Centralized DHCP (`Server0`)

`Router1` subinterfaces forward client DHCP broadcasts to `192.168.50.10` using `ip helper-address 192.168.50.10`.

| Pool Name    | Start IP        | Subnet Mask     | Default Gateway | DNS Server      | Max Users |
| ------------ | --------------- | --------------- | --------------- | --------------- | --------- |
| `HR`         | `192.168.10.100`| `255.255.255.0` | `192.168.10.1`  | `192.168.50.10` | 50        |
| `SALES`      | `192.168.20.100`| `255.255.255.0` | `192.168.20.1`  | `192.168.50.10` | 50        |
| `IT`         | `192.168.30.100`| `255.255.255.0` | `192.168.30.1`  | `192.168.50.10` | 50        |
| `serverPool` | `192.168.50.0`  | `255.255.255.0` | `0.0.0.0`       | `0.0.0.0`       | 512       |

![DHCP Configuration](screenshots/dhcp-config.png)

### DNS Service (`Server0`)

| Record Name         | Type     | Resolved Address |
| ------------------- | -------- | ---------------- |
| `www.company.local` | A Record | `192.168.50.10`  |

![DNS Configuration](screenshots/dns-config.png)

### OSPF Routing (`Area 0`)

- **Process ID:** `1`
- **Area:** `0`
- **WAN Link:** `10.0.0.0/30` (`Router1` `10.0.0.1` ↔ `Router2` `10.0.0.2`)
- **Advertised Networks:** HQ VLAN subnets (`192.168.10.0/24`, `192.168.20.0/24`, `192.168.30.0/24`, `192.168.50.0/24`), WAN (`10.0.0.0/30`), and Branch LAN (`192.168.60.0/24`).

---

## Verification & Testing

### 1. Switch VLAN Membership (`show vlan brief`)

Confirmed active VLANs (`10`, `20`, `30`, `50`) mapped to their respective access ports:

![VLAN Verification](screenshots/vlan-config.png)

### 2. OSPF Neighbor Adjacency (`show ip ospf neighbor`)

Confirmed `FULL/DR` neighbor adjacency over `GigabitEthernet0/1` with neighbor `192.168.60.1` (`10.0.0.2`):

![OSPF Neighbor Verification](screenshots/ospf-neighbor.png)

### 3. End-to-End Cross-Site Connectivity (`ping 192.168.60.10`)

Verified HQ-to-Branch reachability from an HQ workstation to `PC-Branch` (`192.168.60.10`), achieving `10 ms` average RTT after initial ARP resolution:

![Ping Test](screenshots/ping-test.png)

---

## Repository Structure

```text
.
├── design1-co.pkt              # Cisco Packet Tracer project file
├── screenshots/
│   ├── topology.png            # Full HQ & Branch network topology
│   ├── vlan-config.png         # Switch0 VLAN table output
│   ├── dhcp-config.png         # Server0 DHCP pools configuration
│   ├── dns-config.png          # Server0 DNS A-record configuration
│   ├── ospf-neighbor.png       # Router1 OSPF neighbor adjacency
│   └── ping-test.png           # HQ-to-Branch ICMP connectivity test
├── .gitignore
└── README.md
```

---

## Getting Started

1. Install **Cisco Packet Tracer** (version 8.x or compatible).
2. Clone this repository or download `design1-co.pkt`.
3. Open `design1-co.pkt` in Cisco Packet Tracer.
4. Use **CLI** or **Desktop → Command Prompt** on any host to inspect routing tables (`show ip route`), OSPF neighbors (`show ip ospf neighbor`), VLANs (`show vlan brief`), or run `ping` / `nslookup www.company.local`.

---

## Technologies & Protocols

- **Simulator:** Cisco Packet Tracer
- **Switching:** IEEE 802.1Q Trunking, VLANs
- **Routing:** Router-on-a-Stick, OSPFv2 (Area 0)
- **Network Services:** DHCP, DHCP Relay (`ip helper-address`), DNS
