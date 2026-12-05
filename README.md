# Segmented & Hardened Enterprise IP CCTV Surveillance Network

## Project Overview
Designed and simulated a segmented enterprise IP CCTV surveillance infrastructure in **Cisco Packet Tracer**. The architecture isolates 4 PoE IP cameras and a centralized Network Video Recorder (NVR) onto a dedicated security VLAN (`VLAN 30`), separating video surveillance traffic from administrative workstations (`VLAN 10`) and enforcing outbound firewall Access Control Lists (ACLs) to block unauthorized internet access.

---

## Network Topology & Security Architecture
![Network Topology](screenshots/topology.png)

### Key Engineering Controls
* **Layer 2 VLAN Segmentation:** Isolated surveillance endpoints (`VLAN 30`) from corporate admin workstations (`VLAN 10`) to prevent broadcast congestion and lateral network movement.
* **802.1Q Trunking & Router-on-a-Stick:** Configured subinterfaces (`Gig0/0/0.10` and `Gig0/0/0.30`) on a Cisco PT8200 router for controlled inter-VLAN routing.
* **Extended ACL Security Hardening:** Applied inbound ACL `BLOCK_CCTV_WAN` on `Gig0/0/0.30` to drop outbound WAN traffic (`8.8.8.8`) originating from `192.168.30.0/24`, mitigating IoT botnet and firmware exploit risks while allowing `Admin-PC` (`192.168.10.10`) full NVR monitoring and external connectivity.

---

## IP Addressing & Port Allocation

| Device | Interface / Port | VLAN | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Core-Router** | `Gig0/0/0.10` (Trunk) | VLAN 10 | `192.168.10.1` | `255.255.255.0` | — |
| **Core-Router** | `Gig0/0/0.30` (Trunk) | VLAN 30 | `192.168.30.1` | `255.255.255.0` | — |
| **Core-Router** | `Gig0/0/1` (WAN) | — | `8.8.8.1` | `255.0.0.0` | — |
| **ISP-Test-Server** | `FastEthernet0` | — | `8.8.8.8` | `255.0.0.0` | `8.8.8.1` |
| **Admin-PC** | `FastEthernet0` (`Switch Fa0/1`) | VLAN 10 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| **NVR-Server** | `FastEthernet0` (`Switch Fa0/2`) | VLAN 30 | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` |
| **CAM-01** | `GigabitEthernet3` (`Switch Fa0/3`) | VLAN 30 | `192.168.30.11` | `255.255.255.0` | `192.168.30.1` |
| **CAM-02** | `GigabitEthernet3` (`Switch Fa0/4`) | VLAN 30 | `192.168.30.12` | `255.255.255.0` | `192.168.30.1` |
| **CAM-03** | `GigabitEthernet3` (`Switch Fa0/5`) | VLAN 30 | `192.168.30.13` | `255.255.255.0` | `192.168.30.1` |
| **CAM-04** | `GigabitEthernet3` (`Switch Fa0/6`) | VLAN 30 | `192.168.30.14` | `255.255.255.0` | `192.168.30.1` |

---

## Capacity & Infrastructure Engineering
* **PoE Power Budget:** 4 × 4MP PoE IP Cameras @ ~7W each = **28W total load** (well within an IEEE 802.3af/at 65W PoE switch budget).
* **Bandwidth Requirement:** 4 × 1080p H.265 streams @ ~2 Mbps each = **~8 Mbps** continuous local Layer 2 switching throughput.
* **Storage Retention:** ~8 Mbps continuous bitrate requires **~1.2 TB** of surveillance HDD capacity for 14 days of 24/7 recording.

---

## Verification & Troubleshooting Log
* **Inter-VLAN Connectivity:** Verified `Admin-PC` (`192.168.10.10`) reaches `NVR-Server` (`http://192.168.30.10`) and pings all 4 cameras (`192.168.30.11`–`.14`) with `0%` packet loss.
* **Multi-NIC Gateway Resolution:** Resolved asymmetric inter-VLAN ping timeouts on IoT webcams by disabling unused `Wireless0` interfaces so Packet Tracer routes return traffic through `GigabitEthernet3` to `192.168.30.1`.
* **ACL Policy Verification:** Confirmed `Admin-PC` pings `8.8.8.8` (`0%` loss) while outbound traffic from `VLAN 30` is dropped at `Core-Router` (`show access-lists` match counters verified).

![NVR Camera Feeds](screenshots/nvr-camera-feeds.png)