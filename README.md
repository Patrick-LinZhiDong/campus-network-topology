# Campus Network Topology Design (OSPF / EIGRP / BGP) — Cisco Packet Tracer

A campus network topology design and implementation project built in **Cisco Packet Tracer 6.2**.
This project integrates multiple routing protocols and enterprise networking features to improve **redundancy**, **stability**, and **scalability**.

## Key Features
- **Routing protocols**
  - Multi-area **OSPF** in Campus A (Area 0/1/2)
  - **EIGRP** in Campus B
  - **BGP** between Campus A and Campus B (AS100 / AS200)
- **Layer 2 / Layer 3 design**
  - VLAN segmentation across campus sites
  - Inter-VLAN routing (router-on-a-stick in office area)
- **Services & reliability**
  - **DHCP** for dynamic IP allocation
  - **NAT** for publishing an internal Web server to external access
  - **HSRP** for gateway redundancy (Campus B)
  - **Link Aggregation** for bandwidth + redundancy

## Topology Overview
The network is split into:
- **Campus A**: VLAN10/20/30, DHCP, NAT for Web server, OSPF multi-area, BGP AS100
- **Campus B**: VLAN40/50, HSRP + link aggregation, EIGRP, BGP AS200
- **Office Area**: VLAN60/70/100, router-on-a-stick for inter-VLAN connectivity

## VLAN / IP Plan (Summary)
- Campus A:
  - VLAN10: 192.168.1.0/24 (DHCP)
  - VLAN20: 192.168.2.0/24 (DHCP)
  - VLAN30: 192.168.3.0/24 (static)
  - Web Server: 2.2.2.2 (published via NAT)
- Campus B:
  - VLAN40: 192.168.4.0/24
  - VLAN50: 192.168.5.0/24
- Office:
  - VLAN60: 192.168.6.0/24
  - VLAN70: 192.168.7.0/24
  - VLAN100: 192.168.100.0/24

## Files
- `packet-tracer/`:
  - `*.pkt` — Packet Tracer project file (open with Cisco Packet Tracer 6.2+)
- `report/`:
  - Project report / write-up (recommended PDF)
- `assets/`:
  - Screenshots (topology / ping verification)

## How to Open and Verify
1. Install **Cisco Packet Tracer 6.2+**
2. Open the `.pkt` file in `packet-tracer/`
3. Verify connectivity using `ping`:
   - Campus B → Campus A server
   - Office → Campus A server
4. Check key configurations:
   - OSPF multi-area routing in Campus A
   - EIGRP routing in Campus B
   - BGP peering between AS100 and AS200
   - HSRP gateway redundancy + link aggregation in Campus B
   - NAT for Web server external reachability
   - Router-on-a-stick inter-VLAN routing in office area

## Notes
- Raw configs are embedded in the Packet Tracer file.
- Screenshots are included for quick viewing without opening Packet Tracer.