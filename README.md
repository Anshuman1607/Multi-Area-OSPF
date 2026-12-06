# Multi-Area OSPF Enterprise WAN (Cisco Packet Tracer)

I built this lab to understand how OSPF behaves in a network with more than one area. It models a company with a headquarters in Hyderabad and four branch offices in Indore, Mumbai, Delhi and Pune. Each branch has its own OSPF area and connects to the core over two separate WAN links, so losing one link or one core router doesn't cut a branch off.

I started from a simpler version of this lab and rebuilt it from scratch with a cleaner addressing plan, so each area could be summarized into a single route.

![Topology](screenshots/topology.png)

## Devices used

- 7 Cisco 2811 routers: HYD-R1, HYD-R2, IND-R, MUM-R, DEL-R, PUN-R and an ISP router
- 5 Cisco 2960 switches, one per site
- 8 PCs (two per branch), an HQ server, and a server acting as the internet (8.8.8.8)
- Serial links for all WAN connections

## How the network is laid out

| Site | OSPF area | Router | LAN |
|---|---|---|---|
| Hyderabad (core and HQ) | 0 | HYD-R1, HYD-R2 | 10.0.0.0/24 |
| Indore | 1 | IND-R | 10.1.0.0/24 |
| Mumbai | 2 | MUM-R | 10.2.0.0/24 |
| Delhi | 3 | DEL-R | 10.3.0.0/24 |
| Pune | 4 | PUN-R | 10.4.0.0/24 |

HYD-R1 and HYD-R2 are the area border routers. Every branch connects to both of them, and all traffic between branches passes through Area 0.

## Addressing plan

Each area gets its own 10.X.0.0/16 block. That is what makes summarization possible.

| Area | Block | WAN to HYD-R1 | WAN to HYD-R2 |
|---|---|---|---|
| 0 | 10.0.0.0/16 | 10.0.255.0/30 (between the two core routers) | n/a |
| 1 | 10.1.0.0/16 | 10.1.255.0/30 | 10.1.255.4/30 |
| 2 | 10.2.0.0/16 | 10.2.255.0/30 | 10.2.255.4/30 |
| 3 | 10.3.0.0/16 | 10.3.255.0/30 | 10.3.255.4/30 |
| 4 | 10.4.0.0/16 | 10.4.255.0/30 | 10.4.255.4/30 |

Other addresses:

- Router loopbacks, used as OSPF router IDs: 10.255.0.1 and .2 (core), .11 to .14 (branches)
- HYD-R1 to ISP: 203.0.113.0/30
- ISP to the test server: 8.8.8.0/24, with the server at 8.8.8.8

## What I set up

**OSPF**
- Multi-area OSPF with Area 0 at the core and one area per branch
- Router IDs set from loopback addresses
- Passive interfaces on every LAN port, so no OSPF hellos go out to the PCs
- Route summarization on the two ABRs, one /16 route per area
- MD5 authentication on every WAN link

**Internet access**
- A static default route on HYD-R1 pointing at the ISP
- PAT on HYD-R1, so every site shares one public address
- `default-information originate`, so the branches learn the default route through OSPF instead of needing their own

## What I tested

| Test | Result |
|---|---|
| All OSPF neighbors reach the FULL state | Works |
| `show ip route` on a branch shows O IA routes for other areas | Works |
| PC to PC across different branches | Works |
| Branch PCs reach 8.8.8.8 through PAT | Works |
| Branch routers learn the default route as O*E2 | Works |
| Summary routes reduce the routing table on the branches | Works, with before and after screenshots |
| Wrong MD5 key on one link drops that neighbor | Works, the branch stayed reachable over its second link |
| Shutting down one WAN link to a branch | Traffic moved to the backup path |
| Powering off one core router | Branches stayed connected through the other one |

Screenshots for each test are in the `screenshots` folder.

## Route summarization

Before summarization, a branch router carried a separate route for every LAN and WAN link in every other area. After adding `area range` on the ABRs, each remote area appears as one route. The branch loopbacks sit outside the area blocks, so they are still listed individually. I left them that way on purpose to keep the lab simple.

## What I learned

- An `up/up` interface and a working neighbor are different things. Most of my early problems were small mismatches, like a wrong area number or a key that didn't match on both ends.
- Authentication has to be configured on both ends of a link. Turning it on at one end drops the neighbor until the other end catches up.
- The ISP side showed me how NAT depends on correct inside and outside markings. A missing `ip nat outside` line made the router ping work while every PC ping failed.
- Summarization only works well when the addressing is planned for it from the start.

## Limits of this design

- There is only one link between the two core routers, so Area 0 has a single point of failure.
- HYD-R1 is the only router connected to the ISP and the HQ LAN. If it fails, those go down.
- MD5 is old. A real network would use stronger authentication.
- Packet Tracer is a simulator, so timing and some behavior differ from real equipment.

## Ideas for next steps

- A second ISP link on HYD-R2
- A second link between the core routers
- Stub or totally stubby areas for the branches
- OSPF cost tuning, so traffic prefers one path
- A central DHCP server with relay at each branch

## Files in this repo

- `multi-area-ospf.pkt`: the Packet Tracer file
- `configs/`: running configs of all seven routers
- `screenshots/`: topology, neighbor tables, routing tables, NAT and failover tests
