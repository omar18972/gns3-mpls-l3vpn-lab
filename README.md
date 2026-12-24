# MPLS Layer 3 VPN with VRFs (GNS3 Lab)

A GNS3 lab of a service provider MPLS network that connects two branches for each of three customers. Each customer uses a different PE–CE routing method. All three reuse the same LAN subnets, kept separate by VRFs.

![Topology](images/topology.png)

## What the lab covers

- **MPLS core:** PE1, P and PE2, with OSPF process 1 as the IGP and `mpls ip` on the core links
- **MP-BGP VPNv4:** an iBGP session in AS 2 between the PE loopbacks, with extended communities
- **VRFs:** one per customer on each PE, with route distinguishers and route targets
- **Overlapping addresses:** every customer uses 1.1.1.0/24 at branch 1 and 6.6.6.0/24 at branch 2
- **PE–CE routing:** OSPF, static and EIGRP, each redistributed into MP-BGP
- **Route filtering:** route maps on BGP-to-EIGRP redistribution

## Customers and VRFs

| VRF | PE–CE routing | Branch 1 | Branch 2 | RD on PE1 | RD on PE2 | Route target |
|---|---|---|---|---|---|---|
| Tal | OSPF 2 on PEs, area 0 | CE1 – PE1 | CE2 – PE2 | 1:1 | 1:2 | 3:3 |
| Tali | Static | CE3 – PE1 | CE4 – PE2 | 2:1 | 2:2 | 4:4 |
| T-BAN | EIGRP 100 | CE5 – PE1 | CE6 – PE2 | 100:1 | 100:2 | 5:5 |

## Devices

| Device | Role | Loopback0 | Platform | Config |
|---|---|---|---|---|
| PE1 | Provider edge, branch 1 side | 7.7.7.7/32 | c7200 | [PE1.cfg](configs/PE1.cfg) |
| P | Provider core | 8.8.8.8/32 | c7200 | [P.cfg](configs/P.cfg) |
| PE2 | Provider edge, branch 2 side | 9.9.9.9/32 | c7200 | [PE2.cfg](configs/PE2.cfg) |
| CE1 | Tal, branch 1 | 11.11.11.11/32 | c7200 | [CE1.cfg](configs/CE1.cfg) |
| CE2 | Tal, branch 2 | 12.12.12.12/32 | c7200 | [CE2.cfg](configs/CE2.cfg) |
| CE3 | Tali, branch 1 | 13.13.13.13/32 | c3725 | [CE3.cfg](configs/CE3.cfg) |
| CE4 | Tali, branch 2 | 14.14.14.14/32 | c3725 | [CE4.cfg](configs/CE4.cfg) |
| CE5 | T-BAN, branch 1 | 15.15.15.15/32 | c3725 | [CE5.cfg](configs/CE5.cfg) |
| CE6 | T-BAN, branch 2 | 16.16.16.16/32 | c3725 | [CE6.cfg](configs/CE6.cfg) |

## Links and addressing

| Area | Side A | Side B | Subnet | A | B |
|---|---|---|---|---|---|
| Core | P f1/0 | PE1 f1/0 | 3.3.3.0/30 | .1 | .2 |
| Core | P f0/0 | PE2 f0/0 | 4.4.4.0/30 | .1 | .2 |
| Tal | CE1 f0/0 | PE1 f0/0 | 2.2.2.0/30 | .1 | .2 |
| Tal | CE2 f1/0 | PE2 f1/0 | 5.5.5.0/30 | .1 | .2 |
| Tali | CE3 f0/0 | PE1 f2/0 | 22.22.22.0/30 | .1 | .2 |
| Tali | CE4 f0/0 | PE2 f2/0 | 55.55.55.0/30 | .1 | .2 |
| T-BAN | CE5 f0/1 | PE1 f3/0 | 33.33.33.0/30 | .1 | .2 |
| T-BAN | CE6 f0/0 | PE2 f3/0 | 44.44.44.0/30 | .1 | .2 |

Customer LANs, where the CE is always `.1`:

| VRF | Branch 1 (1.1.1.0/24) | Branch 2 (6.6.6.0/24) |
|---|---|---|
| Tal | CE1 f1/0 – Switch1 – PC1 (.2) | CE2 f0/0 – Switch2 – PC2 (.2) |
| Tali | CE3 f0/1 – Switch3 – PC3 (.2) | CE4 f0/1 – Switch4 – PC4 (.2) |
| T-BAN | CE5 f0/0 – Switch5 – PC5 (.2) | CE6 f0/1 – Switch6 – PC6 (.2) |

These are lab-only addresses. Several fall in public ranges and should not be used on a real network.

## Key configuration

VRF and MP-BGP on PE1 (PE2 mirrors it):

```
ip vrf Tal
 rd 1:1
 route-target export 3:3
 route-target import 3:3
!
router bgp 2
 neighbor 9.9.9.9 remote-as 2
 neighbor 9.9.9.9 update-source Loopback0
 !
 address-family vpnv4
  neighbor 9.9.9.9 activate
  neighbor 9.9.9.9 send-community extended
```

EIGRP customer on PE1, with the route map that filters 44.44.44.0/30:

```
router eigrp 100
 address-family ipv4 vrf T-BAN
  redistribute bgp 2 metric 1 1 1 1 1 route-map map44
  network 33.33.33.0 0.0.0.3
  autonomous-system 100
!
access-list 44 permit 44.44.44.0 0.0.0.3
route-map map44 deny 10
 match ip address 44
route-map map44 permit 20
```

## How it works

1. A PE learns each customer's routes over OSPF, EIGRP or static routes and holds them in that customer's VRF.
2. The PE redistributes them into MP-BGP. The route distinguisher makes identical customer prefixes unique, and the route target marks which VRF should import them.
3. The remote PE imports routes with a matching route target and passes them to its CE. Tali's CEs use a default route instead.
4. Customer packets cross the core with a transport label to reach the remote PE and a VPN label to identify the customer route. P holds no customer routes.

## Design points

- **EIGRP routes appear as internal (`D`), not external (`D EX`).** Both T-BAN branches use EIGRP AS 100, and MP-BGP carries the EIGRP attributes in extended communities, so the remote PE can rebuild the route as internal.
- **Route maps hide the remote PE–CE link.** `map44` on PE1 keeps 44.44.44.0/30 from CE5, and `map33` on PE2 keeps 33.33.33.0/30 from CE6. LAN and loopback routes still pass.

## Test results

Run on 24 December 2026 on GNS3 2.2.54 with the IOS images listed in [Running the lab](#running-the-lab).

| Test | Run on | Result |
|---|---|---|
| `show mpls ldp neighbor` | P | Two sessions operational: PE1 and PE2 |
| `show ip bgp vpnv4 all summary` | PE1 | Session with 9.9.9.9 established |
| `show ip bgp vpnv4 all` | PE1 | 1.1.1.0/24 and 6.6.6.0/24 are present under 1:1, 2:1 and 100:1 |
| `show ip route vrf Tal` | PE1 | Routes from both branches are present |
| `show ip route eigrp` | CE5 | 6.6.6.0/24 is `D`; 44.44.44.0/30 is absent |
| `show ip route eigrp` | CE6 | 1.1.1.0/24 is `D`; 33.33.33.0/30 is absent |
| `ping 6.6.6.2` | PC1 (Tal) | Passed |
| `ping 6.6.6.2` | PC3 (Tali) | Passed |
| `ping 6.6.6.2` | PC5 (T-BAN) | Passed |

The first one or two replies can time out, most likely while ARP resolves along the path.

## Repository layout

| Path | Contents |
|---|---|
| `configs/` | Startup configuration of each router, named by hostname |
| `gns3/` | GNS3 project, with the same configurations in the folders GNS3 expects |
| `images/` | Topology diagram |

## Running the lab

1. Install GNS3 (the project was saved with 2.2.54).
2. Add your own licensed copies of `c7200-adventerprisek9-mz.124-24.T5` and `c3725-adventerprisek9-mz.124-15.T14`. IOS images are not included.
3. Clone this repository and open `gns3/mpls-l3vpn.gns3`.

If a router starts without its configuration, paste it from `configs/`.

## Verification commands

| Command | Run on | What to check |
|---|---|---|
| `show mpls ldp neighbor` | PE1, P, PE2 | Label sessions are up |
| `show mpls forwarding-table` | PE1, P, PE2 | Labels exist for the PE loopbacks |
| `show ip vrf interfaces` | PE1, PE2 | Each CE-facing interface is in the right VRF |
| `show ip bgp vpnv4 all summary` | PE1, PE2 | The VPNv4 session is established |
| `show ip bgp vpnv4 all` | PE1, PE2 | 1.1.1.0/24 and 6.6.6.0/24 appear under each local route distinguisher |
| `show ip route vrf T-BAN` | PE1, PE2 | Local and remote branch routes are present |
| `show ip route eigrp` | CE5, CE6 | The remote LAN is `D`; the filtered /30 is absent |
| `ping 6.6.6.2` | PC1, PC3, PC5 | Each host reaches its own customer's branch 2 |
