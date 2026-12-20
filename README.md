# Multi-Site Enterprise Network: BGP, GRE, ACL and VoIP

A multi-site enterprise network built in **Cisco Packet Tracer**: two ISPs peering over eBGP, a headquarters (HQ) and two branch offices connected through GRE tunnels, per-site ACLs, DHCP, VLAN segmentation and a Cisco CME telephony server.

## Overview

| Area | What was built |
|---|---|
| Routing | eBGP between 5 autonomous systems (ISP1, ISP2, HQ, BR1, BR2) |
| Site-to-site VPN | GRE tunnels HQ to BR1 and HQ to BR2 (hub-and-spoke) |
| Segmentation | VLAN 10 (Data), VLAN 20 (Voice), VLAN 99 (DMZ) at HQ, router-on-a-stick |
| Services | DHCP on every site, DMZ server, option 150 for IP phones |
| Security | Extended ACLs on branch LANs (DMZ access limited, branch-to-branch blocked) |
| Voice | Cisco CME on a dedicated router (R-CME), 3 IP phones registered over SCCP |

## Topology

![Topology](screenshots/topology.png)

```
              eBGP
   R-ISP1 (AS200) ------- R-ISP2 (AS400)
    |        \           /        |
    |         \         /         |
 R-BR1       R-HQ (AS100)      R-BR2
(AS300)     /      \          (AS500)
   |   SW-HQ ---- R-CME           |
 SW-BR1    |  |  |             SW-BR2
  |  |    PC1 Ph1 Srv0          |  |
 PC0 Ph0                       PC2 Ph2

 GRE tunnels:  R-HQ <-> R-BR1   and   R-HQ <-> R-BR2
```

### Devices

| Device | Model | Role |
|---|---|---|
| R-ISP1, R-ISP2 | 2911 | ISP routers (AS 200, AS 400) |
| R-HQ | 2911 | HQ router, inter-VLAN routing, DHCP, GRE hub (AS 100) |
| R-BR1, R-BR2 | 2911 | Branch routers, DHCP, ACL (AS 300, AS 500) |
| R-CME | 2811 | Telephony server (Cisco Unified CME) |
| SW-HQ, SW-BR1, SW-BR2 | 2960-24TT | Access switches |

## Addressing plan

### Point-to-point links (/30)

| Link | Network | Side A | Side B |
|---|---|---|---|
| R-ISP1 to R-ISP2 | 192.168.12.0/30 | .1 | .2 |
| R-ISP1 to R-BR1 | 192.168.13.0/30 | .1 | .2 |
| R-ISP1 to R-HQ | 192.168.14.0/30 | .1 | .2 |
| R-ISP2 to R-HQ | 192.168.24.0/30 | .1 | .2 |
| R-ISP2 to R-BR2 | 192.168.25.0/30 | .1 | .2 |
| GRE Tunnel0 (HQ to BR1) | 172.16.1.0/30 | HQ .1 | BR1 .2 |
| GRE Tunnel1 (HQ to BR2) | 172.16.2.0/30 | HQ .1 | BR2 .2 |

### LANs

| Site | Segment | Network | Gateway |
|---|---|---|---|
| HQ | VLAN 10 Data | 10.1.10.0/24 | 10.1.10.1 |
| HQ | VLAN 20 Voice | 10.1.20.0/24 | 10.1.20.1 |
| HQ | VLAN 99 DMZ | 10.1.99.0/24 | 10.1.99.1 |
| BR1 | Data | 10.2.0.0/24 | 10.2.0.1 |
| BR1 | Voice (VLAN 20) | 10.2.20.0/24 | 10.2.20.1 |
| BR2 | Data | 10.3.0.0/24 | 10.3.0.1 |
| BR2 | Voice (VLAN 20) | 10.3.20.0/24 | 10.3.20.1 |

Fixed hosts: Server0 (DMZ) `10.1.99.10`, R-CME `10.1.20.2`. Loopbacks: R-HQ `1.1.1.1`, R-BR1 `2.2.2.2`, R-BR2 `3.3.3.3`.

## Cabling

| Link | Port A | Port B |
|---|---|---|
| R-ISP1 to R-ISP2 | R-ISP1 Gi0/0 | R-ISP2 Gi0/0 |
| R-ISP1 to R-BR1 | R-ISP1 Gi0/1 | R-BR1 Gi0/0 |
| R-ISP1 to R-HQ | R-ISP1 Gi0/2 | R-HQ Gi0/0 |
| R-ISP2 to R-HQ | R-ISP2 Gi0/1 | R-HQ Gi0/1 |
| R-ISP2 to R-BR2 | R-ISP2 Gi0/2 | R-BR2 Gi0/0 |
| R-HQ to SW-HQ (trunk) | R-HQ Gi0/2 | SW-HQ Gi0/1 |
| R-BR1 to SW-BR1 | R-BR1 Gi0/1 | SW-BR1 Gi0/1 |
| R-BR2 to SW-BR2 | R-BR2 Gi0/1 | SW-BR2 Gi0/1 |
| SW-HQ to R-CME | SW-HQ Fa0/4 | R-CME Fa0/0 |
| Hosts | Fa0/1 PC, Fa0/2 IP phone | SW-HQ also Fa0/3 Server0 |

## How it works

**BGP.** Every router runs its own AS. ISP1 and ISP2 peer with each other and with the sites. Each site advertises its LANs, its transit link and (for HQ and branches) its loopback.

**GRE hub-and-spoke.** HQ terminates two tunnels. Static routes with a lower administrative distance than eBGP (1 vs 20) push traffic between sites into the tunnels, so branch-to-branch and branch-to-HQ traffic goes through HQ and not directly through the ISPs. This is visible in a traceroute from BR1 to BR2, which shows `172.16.1.1` then `172.16.2.2`.

**VLANs and DHCP.** HQ uses router-on-a-stick (`Gi0/2.10`, `.20`, `.99`). Each site router runs its own DHCP pools. The voice pools hand out option 150 pointing at the CME server.

**ACLs.** `BR1-IN` and `BR2-IN` are applied inbound on the branch LAN interfaces:
- allow DHCP;
- deny branch-to-branch traffic;
- allow HQ Data and Voice networks;
- allow the DMZ server only on HTTP, HTTPS, DNS and ICMP;
- deny everything else.

**VoIP.** R-CME runs `telephony-service` with 3 extensions (1001 HQ, 1002 BR1, 1003 BR2). Phones sit in the voice VLAN, get an address by DHCP and register over SCCP, including across the GRE tunnels.

## Verification

```text
show ip bgp summary          # all neighbors Established with prefixes
show ip route bgp
show ip route static
show ip interface brief      # Tunnel0 / Tunnel1 up/up
traceroute 10.3.0.1          # from R-BR1, goes through 172.16.1.1 then 172.16.2.2
show access-lists            # match counters on BR1-IN / BR2-IN
show ephone                  # on R-CME, 3 phones REGISTERED
```

Expected connectivity:

| From | To | Result |
|---|---|---|
| PC0 (BR1) | PC1 (HQ) | Success |
| PC0 (BR1) | Server0 (DMZ) | Success |
| PC0 (BR1) | PC2 (BR2) | Blocked by ACL |
| Phone 1001 | Phone 1003 | Call rings across the tunnel |


### Screenshots

![BGP neighbors](screenshots/bgp-summary.png) 

![Traffic through the GRE tunnel](screenshots/traceroute-tunnel.png) 

![ACL blocking branch-to-branch](screenshots/acl-blocked.png) 

![CME phones registered](screenshots/show-ephone.png) 

![VoIP call](screenshots/voip-call.png) 

[Watch the call demo (17 s)](screenshots/voip-call.mp4) 


## Repository structure

```text
.
├── README.md
├── project.pkt               # Packet Tracer file
├── configs/                  # running-config of each device
│   ├── R-ISP1.txt  R-ISP2.txt  R-HQ.txt  R-BR1.txt  R-BR2.txt  R-CME.txt
│   └── SW-HQ.txt   SW-BR1.txt  SW-BR2.txt
└── screenshots/
```

## Troubleshooting notes

- **CME on a 2911.** `telephony-service` was not available on the 2911 image in Packet Tracer even after enabling the `uck9` license, so telephony runs on a separate 2811 (R-CME) attached to the voice VLAN.
- **GRE with loopbacks.** Tunnels sourced from loopbacks stayed up/up but passed no traffic. Sourcing the tunnels from the physical transit interfaces and advertising those links in BGP fixed it.
- **IP phones in branches.** Phones stayed on VLAN 1 without an address until a voice VLAN, trunk and sub-interface were configured on each branch switch and router.

## Not implemented

IPsec over GRE: the `securityk9` license could not be activated in this Packet Tracer image. It is the natural next step.

## Skills demonstrated

eBGP design, GRE tunnels, inter-VLAN routing, DHCP, extended ACLs, Cisco CME, structured troubleshooting and documentation.
