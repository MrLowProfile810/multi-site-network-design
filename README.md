# Multi-Site Network Design Using Cisco Packet Tracer

A practical computer networking project demonstrating the design, configuration, and verification of a small multi-site enterprise network using Cisco Packet Tracer.

The project connects a Head Office (HQ) and a Branch Office through routers, switches, and end devices. It implements VLSM subnetting, VLAN segmentation, trunking, inter-VLAN routing, and dynamic routing using OSPF.

## 1. Project Overview

The objective of this project is to simulate a small organization's network infrastructure consisting of two locations:

- **Head Office (HQ):** Contains separate Sales, IT, and Guest networks.
- **Branch Office:** Contains a separate LAN for branch users.
- **WAN Connection:** Connects both locations through two routers.

The network uses a single `192.168.10.0/24` address block, which is divided into smaller subnets using Variable Length Subnet Masking (VLSM).

## 2. Technologies and Concepts Used

- Cisco Packet Tracer
- IPv4 Addressing and Subnetting
- Variable Length Subnet Masking (VLSM)
- Virtual LANs (VLANs)
- Access Ports and Trunk Ports
- Inter-VLAN Routing (Router-on-a-Stick)
- Open Shortest Path First (OSPF)
- Static IP Configuration
- Network Connectivity Testing
- Cisco IOS CLI

## 3. Network Topology

The simulated network consists of:

| Device | Role |
|---|---|
| R1 | Head Office Router |
| R2 | Branch Office Router |
| SW1 | Head Office Switch |
| SW2 | Branch Office Switch |
| PC-Sales | Sales Department |
| PC-IT | IT Department |
| PC-Guest | Guest Network |
| PC-B1 | Branch User 1 |
| PC-B2 | Branch User 2 |

### Complete Network Topology

![Complete Network Topology](./Screenshots/full-topology.png)

## 4. IP Addressing and VLSM Plan

The `192.168.10.0/24` network was divided according to the requirements of each network segment.

| Network | VLAN | Network Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| Sales | 10 | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 |
| IT | 20 | 192.168.10.64/27 | 255.255.255.224 | 192.168.10.65 |
| Branch LAN | 1 | 192.168.10.96/27 | 255.255.255.224 | 192.168.10.97 |
| Guest | 30 | 192.168.10.128/28 | 255.255.255.240 | 192.168.10.129 |
| WAN Link | — | 192.168.10.144/30 | 255.255.255.252 | — |

### End Device IP Configuration

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC-Sales | 192.168.10.2 | 255.255.255.192 | 192.168.10.1 |
| PC-IT | 192.168.10.66 | 255.255.255.224 | 192.168.10.65 |
| PC-Guest | 192.168.10.130 | 255.255.255.240 | 192.168.10.129 |
| PC-B1 | 192.168.10.98 | 255.255.255.224 | 192.168.10.97 |
| PC-B2 | 192.168.10.99 | 255.255.255.224 | 192.168.10.97 |

### WAN Interface Addressing

| Router | Interface | IP Address |
|---|---|---|
| R1 (HQ) | GigabitEthernet 0/1 | 192.168.10.145 |
| R2 (Branch) | GigabitEthernet 0/1 | 192.168.10.146 |

The complete addressing plan is also available in the CSV file:

[View IP Addressing Plan (CSV)](./docs/ip-addressing-plan.csv)

## 5. VLAN Configuration

VLANs were implemented at the Head Office to logically separate different departments and network users.

| VLAN ID | VLAN Name | Assigned Device |
|---:|---|---|
| 10 | Sales | PC-Sales |
| 20 | IT | PC-IT |
| 30 | Guest | PC-Guest |

### Switch Port Assignment

| Switch Port | Connected Device | Configuration |
|---|---|---|
| SW1 Fa0/1 | PC-Sales | Access VLAN 10 |
| SW1 Fa0/2 | PC-IT | Access VLAN 20 |
| SW1 Fa0/3 | PC-Guest | Access VLAN 30 |
| SW1 Gi0/1 | R1 Gi0/0 | Trunk |
| SW2 Fa0/1 | PC-B1 | Access VLAN 1 |
| SW2 Fa0/2 | PC-B2 | Access VLAN 1 |

VLANs provide logical network separation, while trunking allows multiple VLANs to communicate with the router over a single physical connection.

### VLAN Verification

![VLAN Configuration](./Screenshots/vlan-brief.png)

### Trunk Configuration Verification

![Trunk Status](./Screenshots/trunk-status.png)

## 6. Inter-VLAN Routing

Router-on-a-Stick was configured on R1 to enable communication between the different VLANs at the Head Office.

The physical interface `GigabitEthernet 0/0` was divided into logical subinterfaces:

- `GigabitEthernet 0/0.10` – VLAN 10 (Sales)
- `GigabitEthernet 0/0.20` – VLAN 20 (IT)
- `GigabitEthernet 0/0.30` – VLAN 30 (Guest)

Each subinterface was assigned its respective default gateway IP address and configured using 802.1Q encapsulation.

This allows the router to route traffic between the different VLANs.

## 7. OSPF Dynamic Routing

Open Shortest Path First (OSPF) was configured to establish dynamic routing between the Head Office and Branch Office.

**Configuration details:**

- Routing Protocol: OSPFv2
- Process ID: 1
- Area: 0 (Backbone Area)
- Router R1: Head Office
- Router R2: Branch Office

The routers exchange routing information through the WAN connection and learn routes to the networks available at the opposite location.

### OSPF Network Configuration

**R1 – Head Office**

```cisco
router ospf 1
 network 192.168.10.0 0.0.0.63 area 0
 network 192.168.10.64 0.0.0.31 area 0
 network 192.168.10.128 0.0.0.15 area 0
 network 192.168.10.144 0.0.0.3 area 0
```

**R2 – Branch Office**

```cisco
router ospf 1
 network 192.168.10.96 0.0.0.31 area 0
 network 192.168.10.144 0.0.0.3 area 0
```

## 8. Router Configuration and Verification

The following screenshots demonstrate the router interface status, OSPF neighbor relationships, and routing tables.

### R1 – Head Office Router

**Interface Status**

![R1 Interface Status](<./Screenshots/Router-1(HQ)/r1-interfaces.png>)

**OSPF Neighbor Verification**

![R1 OSPF Neighbor](<./Screenshots/Router-1(HQ)/r1-ospf-neighbor.png>)

**Routing Table**

![R1 Routing Table](<./Screenshots/Router-1(HQ)/r1-routing-table.png>)

### R2 – Branch Office Router

**Interface Status**

![R2 Interface Status](<./Screenshots/Router-2(Branch)/r2-interfaces.png>)

**OSPF Neighbor Verification**

![R2 OSPF Neighbor](<./Screenshots/Router-2(Branch)/r2-ospf-neighbor.png>)

**Routing Table**

![R2 Routing Table](<./Screenshots/Router-2(Branch)/r2-routing-table.png>)

## 9. Connectivity Testing

Connectivity was tested using the `ping` command from different end devices.

The following tests were performed:

- Communication between devices within the same network.
- Communication between different HQ VLANs.
- Communication between the Head Office and Branch Office.
- Verification of routing between remote networks.

The OSPF neighbor relationship was also checked to confirm that both routers successfully established an adjacency.

### Branch-to-HQ Connectivity Test

![Branch to HQ Ping](./Screenshots/branch-to-hq-ping.png)

### Verification Commands

The following Cisco IOS commands were used during configuration and troubleshooting:

| Command | Purpose |
|---|---|
| `show ip interface brief` | Checks interface status and IP addresses |
| `show vlan brief` | Displays VLAN information |
| `show interfaces trunk` | Verifies trunk port configuration |
| `show ip ospf neighbor` | Checks OSPF neighbor adjacency |
| `show ip route` | Displays the routing table |
| `ping` | Tests network connectivity |
| `traceroute` | Helps identify the path taken by packets |

## 10. Project Limitations

The project demonstrates fundamental enterprise networking concepts, but it has some limitations:

- No Access Control Lists (ACLs) have been implemented to restrict communication between VLANs.
- Guest VLAN traffic is not isolated through firewall or ACL policies.
- Branch users are currently connected through the default VLAN.
- IP addresses are manually configured rather than assigned through DHCP.
- The network does not include redundant routers or switches.
- The implementation is a simulation in Cisco Packet Tracer, not a production deployment.

## 11. Possible Future Improvements

The network can be extended with additional enterprise networking features:

- Implement ACLs to restrict Guest VLAN access to internal networks.
- Configure DHCP for automatic IP address assignment.
- Create a dedicated VLAN for Branch Office users.
- Implement port security on access switches.
- Configure SSH for secure remote device management.
- Introduce network redundancy and failover mechanisms.
- Add firewall policies for improved network security.

## 12. Project Files

```text
multi-site-network-design/
│
├── Multi_Site_Network_Design.pkt
├── README.md
│
├── docs/
│   └── ip-addressing-plan.csv
│
└── Screenshots/
    ├── full-topology.png
    ├── vlan-brief.png
    ├── trunk-status.png
    ├── branch-to-hq-ping.png
    │
    ├── Router-1(HQ)/
    │   ├── r1-interfaces.png
    │   ├── r1-ospf-neighbor.png
    │   └── r1-routing-table.png
    │
    └── Router-2(Branch)/
        ├── r2-interfaces.png
        ├── r2-ospf-neighbor.png
        └── r2-routing-table.png
```

## Conclusion

This project provided practical experience in designing and configuring a multi-site network using Cisco Packet Tracer.

It helped demonstrate how subnetting, VLANs, trunking, inter-VLAN routing, and OSPF work together to connect different departments and office locations.

The project also provided hands-on experience with Cisco IOS commands, IP addressing, routing table analysis, and network troubleshooting.

---

**Project Type:** Computer Networking / Network Design  
**Simulation Tool:** Cisco Packet Tracer  
**Routing Protocol:** OSPFv2  
**Addressing:** IPv4 with VLSM  
**Repository:** [GitHub – Multi-Site Network Design](https://github.com/MrLowProfile810/multi-site-network-design)
