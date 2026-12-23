# Network-Engineering-Portfolio

Cisco Packet Tracer topologies and troubleshooting labs demonstrating enterprise routing, switching, and Layer 2/3 configuration workflows.

## 🛠️ Featured Labs

### 1. Enterprise Inter-VLAN Routing (Router-on-a-Stick)
* **File:** `CET4773PacketTracerLab11_Grevon Dalrymple.pkt`
* **Summary:** Configured a Cisco ISR4331 router with 802.1Q subinterfaces (`gi0/0/0.20`, `.30`, `.60`) to route traffic between isolated HR, Sales, and Management VLANs across multiple switches. Verified with `show ip route`, `show interfaces trunk`, and end-to-end ICMP pings.

### 2. Multi-Switch VLAN & Trunk Troubleshooting
* **File:** `CET4773PacketTracerLab9_Grevon Dalrymple.pkt`
* **Summary:** Diagnosed and fixed broken inter-switch 802.1Q trunks, mismatched switchport VLAN assignments, and subnet misconfigurations across Floor 2 and Floor 4 switches while keeping Management (`VLAN 60`) isolated.

### 3. Layer 2 VLAN Segmentation
* **File:** `CET 4773 LAB 8.pkt`
* **Summary:** Built a multi-switch topology from scratch with custom VLANs (`VLAN 2`, `VLAN 3`), full-duplex Gigabit uplinks, and IEEE `802.1Q` trunking to isolate broadcast domains.

## 📋 Core Skills
* **Protocols & Switching:** Inter-VLAN Routing (ROAS), OSPF, 802.1Q Trunking, VLANs, STP, EtherChannel (LACP)
* **Tools & Diagnostics:** Cisco IOS CLI, Packet Tracer, Wireshark, IPv4/IPv6 Subnetting

* **Diagnostics & Monitoring:** Cisco IOS CLI (`show ip route`, `show int trunk`, `show vlan brief`, `show ip int brief`), Wireshark Packet Analysis, ICMP/Ping Connectivity Testing.
