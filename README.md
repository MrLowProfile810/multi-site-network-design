# Multi-Site Network Design and Configuration

A simulated enterprise network connecting a Headquarters (HQ) and a Branch Office using Cisco Packet Tracer. This project demonstrates practical networking concepts including VLSM subnetting, VLAN segmentation, IEEE 802.1Q trunking, router-on-a-stick inter-VLAN routing, and dynamic routing using OSPF.

**Tools:** Cisco Packet Tracer, Cisco IOS CLI  
**Routing Protocol:** OSPFv2 (Single Area 0)  
**Address Block:** `192.168.10.0/24`  
**Project Type:** Networking Lab / Simulation

---

## 1. Project Objectives

- Divide an IPv4 `/24` network into different-sized subnets using VLSM.
- Segment the Headquarters LAN into Sales, IT, and Guest VLANs.
- Configure switch access ports and IEEE 802.1Q trunking.
- Implement router-on-a-stick for inter-VLAN routing.
- Connect the HQ and Branch routers through a WAN link.
- Configure single-area OSPF for dynamic route exchange.
- Verify connectivity and document the network configuration.

## 2. Network Topology

The simulated network consists of two locations:

**Headquarters (HQ)**

- R1 – Headquarters Router
- SW1 – Headquarters Switch
- PC-Sales – VLAN 10
- PC-IT – VLAN 20
- PC-Guest – VLAN 30

**Branch Office**

- R2 – Branch Router
- SW2 – Branch Switch
- PC-B1
- PC-B2

The two routers are connected through the WAN network `192.168.10.144/30`.

### Complete Network Topology

![Full Network Topology](screenshots/full-topology.png)

## 3. Device and Interface Connections

| Device Interface | Connected Device | Purpose             |
| ---------------- | ---------------- | ------------------- |
| SW1 Fa0/1        | PC-Sales Fa0     | VLAN 10 Access Port |
| SW1 Fa0/2        | PC-IT Fa0        | VLAN 20 Access Port |
| SW1 Fa0/3        | PC-Guest Fa0     | VLAN 30 Access Port |
| SW1 Gi0/1        | R1 Gi0/0         | 802.1Q Trunk        |
| R1 Gi0/1         | R2 Gi0/1         | WAN Connection      |
| R2 Gi0/0         | SW2 Gi0/1        | Branch LAN          |
| SW2 Fa0/1        | PC-B1 Fa0        | Branch Access Port  |
| SW2 Fa0/2        | PC-B2 Fa0        | Branch Access Port  |

## 4. VLSM Subnetting and IP Addressing

The original network `192.168.10.0/24` was divided into smaller subnets using Variable Length Subnet Masking (VLSM), based on the host requirements of each network segment.

Larger subnets were allocated first to ensure efficient IP address utilization.

### Subnet Allocation Table

| Network    | Required Hosts | Network Address | Prefix | Subnet Mask     |
| ---------- | -------------: | --------------- | ------ | --------------- |
| Sales      |             50 | 192.168.10.0    | /26    | 255.255.255.192 |
| IT         |             25 | 192.168.10.64   | /27    | 255.255.255.224 |
| Branch LAN |             20 | 192.168.10.96   | /27    | 255.255.255.224 |
| Guest      |             10 | 192.168.10.128  | /28    | 255.255.255.240 |
| WAN        |              2 | 192.168.10.144  | /30    | 255.255.255.252 |

### End-Device IP Configuration

| Device   | IP Address     | Subnet Mask     | Default Gateway |
| -------- | -------------- | --------------- | --------------- |
| PC-Sales | 192.168.10.2   | 255.255.255.192 | 192.168.10.1    |
| PC-IT    | 192.168.10.66  | 255.255.255.224 | 192.168.10.65   |
| PC-Guest | 192.168.10.130 | 255.255.255.240 | 192.168.10.129  |
| PC-B1    | 192.168.10.98  | 255.255.255.224 | 192.168.10.97   |
| PC-B2    | 192.168.10.99  | 255.255.255.224 | 192.168.10.97   |

The complete addressing plan is available in the [IP Addressing Plan](docs/ip-addressing-plan.csv).

## 5. VLAN Configuration and Switching

Three VLANs were created on SW1 to logically separate the Headquarters departments.

| VLAN ID | VLAN Name | Assigned Port | Connected Device |
| ------- | --------- | ------------- | ---------------- |
| 10      | Sales     | Fa0/1         | PC-Sales         |
| 20      | IT        | Fa0/2         | PC-IT            |
| 30      | Guest     | Fa0/3         | PC-Guest         |

The end-device ports were configured as access ports. SW1 Gi0/1 was configured as an IEEE 802.1Q trunk to R1 Gi0/0, carrying traffic from VLANs 10, 20, and 30.

The two Branch PCs remain in the default VLAN 1 in this lab.

### VLAN Verification

![VLAN Configuration](screenshots/vlan-brief.png)

### Trunk Configuration

![Trunk Configuration](screenshots/trunk-status.png)

## 6. Inter-VLAN Routing – Router-on-a-Stick

Inter-VLAN routing was implemented on R1 using the Router-on-a-Stick technique.

The physical interface Gi0/0 uses three logical subinterfaces, each associated with a specific VLAN using IEEE 802.1Q encapsulation.

| Subinterface | VLAN ID | Gateway IP Address |
| ------------ | ------: | ------------------ |
| Gi0/0.10     |      10 | 192.168.10.1       |
| Gi0/0.20     |      20 | 192.168.10.65      |
| Gi0/0.30     |      30 | 192.168.10.129     |

This configuration allows devices in different VLANs to communicate through R1.

## 7. Router Interface Configuration

A point-to-point WAN connection was established between R1 and R2 using the `192.168.10.144/30` subnet.

| Router | Interface | IP Address     |
| ------ | --------- | -------------- |
| R1     | Gi0/1     | 192.168.10.145 |
| R2     | Gi0/1     | 192.168.10.146 |

The Branch LAN gateway was configured on R2 Gi0/0 using `192.168.10.97/27`.

### R1 – Interface Status

![R1 Interface Status](screenshots/Router-1%28HQ%29/r1-interfaces.png)

### R2 – Interface Status

![R2 Interface Status](screenshots/Router-2%28Branch%29/r2-interfaces.png)

## 8. Dynamic Routing – OSPF

Open Shortest Path First (OSPF) was configured to enable dynamic route exchange between the Headquarters and Branch routers.

Both routers participate in OSPF Area 0.

The OSPF process ID used in this lab is `1`. The process ID is locally significant and does not need to match on both routers.

### R1 OSPF Configuration

```text
router ospf 1
 network 192.168.10.0 0.0.0.63 area 0
 network 192.168.10.64 0.0.0.31 area 0
 network 192.168.10.128 0.0.0.15 area 0
 network 192.168.10.144 0.0.0.3 area 0
```

### R2 OSPF Configuration

```text
router ospf 1
 network 192.168.10.96 0.0.0.31 area 0
 network 192.168.10.144 0.0.0.3 area 0
```

The WAN subnet is included in both routers' OSPF configurations so that their WAN interfaces participate in OSPF and establish a neighbor adjacency.

### R1 – OSPF Neighbor Verification

![R1 OSPF Neighbor](screenshots/Router-1%28HQ%29/r1-ospf-neighbor.png)

### R1 – Routing Table

![R1 Routing Table](screenshots/Router-1%28HQ%29/r1-routing-table.png)

### R2 – OSPF Neighbor Verification

![R2 OSPF Neighbor](screenshots/Router-2%28Branch%29/r2-ospf-neighbor.png)

### R2 – Routing Table

![R2 Routing Table](screenshots/Router-2%28Branch%29/r2-routing-table.png)

In the routing table:

- `C` indicates a directly connected route.
- `L` indicates a local interface address.
- `O` indicates a route learned through OSPF.

## 9. Network Testing and Verification

Connectivity was tested between devices within the same network, across different VLANs, and between the Headquarters and Branch networks.

| Command                   | Purpose                           |
| ------------------------- | --------------------------------- |
| `show vlan brief`         | Verify VLAN configuration         |
| `show interfaces trunk`   | Verify trunk configuration        |
| `show ip interface brief` | Check router interface status     |
| `show ip ospf neighbor`   | Verify OSPF neighbor adjacency    |
| `show ip route`           | Inspect routing tables            |
| `show ip route ospf`      | Display OSPF-learned routes       |
| `ping`                    | Test network connectivity         |
| `tracert`                 | Examine the path to a destination |

### Connectivity Tests

| Source Device | Destination | Expected Result |
| ------------- | ----------- | --------------- |
| PC-Sales      | PC-IT       | Successful      |
| PC-Sales      | PC-Guest    | Successful      |
| PC-B1         | PC-Sales    | Successful      |
| PC-B1         | PC-IT       | Successful      |
| PC-B1         | PC-Guest    | Successful      |

### Branch-to-HQ Connectivity Verification

![Branch to HQ Ping Tests](screenshots/branch-to-hq-ping.png)

A first ping may time out while ARP resolves the destination MAC address. Repeating the test can confirm connectivity.

## 10. Technical Skills and Concepts Demonstrated

Through this project, I gained practical exposure to:

- IPv4 addressing and VLSM subnetting
- Network and broadcast address calculation
- VLAN creation and network segmentation
- Access ports and trunk ports
- IEEE 802.1Q VLAN tagging
- Router-on-a-Stick configuration
- Inter-VLAN routing
- WAN addressing and router configuration
- OSPFv2 single-area dynamic routing
- OSPF neighbor adjacency
- Routing table analysis
- Network connectivity testing and troubleshooting
- Cisco IOS command-line configuration

## 11. Project Scope and Limitations

This project is a learning simulation created using Cisco Packet Tracer. It is not intended to represent a production-ready enterprise network.

- No ACLs have been configured to restrict Guest VLAN access to Sales or IT. Inter-VLAN routing is currently permitted.
- The Branch LAN uses the default VLAN 1.
- End devices use static IPv4 addresses; DHCP is not configured.
- No redundant routers, switches, or WAN links are implemented.
- The network is simulated in Packet Tracer and has not been deployed using physical hardware.

### Possible Future Improvements

- Implement ACLs to restrict Guest VLAN access.
- Configure DHCP for automatic IP address assignment.
- Implement switch port security.
- Configure SSH-based device administration.
- Introduce network redundancy and additional security controls.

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
└── screenshots/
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

The `.pkt` file can be opened using Cisco Packet Tracer to explore the network topology and device configurations.

---

**Project completed using Cisco Packet Tracer.**
