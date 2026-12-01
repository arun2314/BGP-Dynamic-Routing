# BGP Dynamic Routing Using Cisco Packet Tracer

## Project Overview

This project demonstrates the implementation of Border Gateway Protocol (BGP), a dynamic routing protocol, using Cisco Packet Tracer.

The main objective of this project is to establish communication between different Autonomous Systems (AS) by enabling routers to dynamically exchange routing information and select optimal routing paths based on BGP path attributes and routing policies.

## Network Topology

![Network Topology](Images/Network-Topology.png)

## Project Objectives

- Design a multi-router network.
- Configure IPv4 addressing.
- Implement BGP dynamic routing.
- Configure Autonomous System numbers.
- Establish BGP neighbor relationships.
- Enable communication between different Autonomous Systems.
- Understand BGP path selection.
- Verify routing tables and end-to-end connectivity.

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- Border Gateway Protocol (BGP)
- Dynamic Routing
- IPv4 Addressing
- Autonomous Systems (AS)
- TCP
- ICMP

## Routing Protocol

BGP is a path-vector routing protocol used to exchange routing information between Autonomous Systems. It is the primary inter-domain routing protocol used on the Internet.

Unlike RIP, OSPF and EIGRP, BGP selects routes based on multiple path attributes and routing policies rather than a single routing metric.

### BGP Characteristics

| Parameter | Description |
|---|---|
| Protocol Type | Path Vector |
| Routing Type | Dynamic Routing |
| Protocol Category | Exterior Gateway Protocol (EGP) |
| Version | BGP-4 |
| Transport Protocol | TCP |
| Port Number | 179 |
| eBGP Administrative Distance | 20 |
| iBGP Administrative Distance | 200 |
| Default Keepalive Interval | 60 Seconds (Cisco default) |
| Default Hold Time | 180 Seconds (Cisco default) |
| Path Selection | Path Attributes and Routing Policies |
| Loop Prevention | AS_PATH |
| Scalability | Very High |
| Application | Internet and Inter-AS Routing |

## Types of BGP

### External BGP (eBGP)

Used to exchange routing information between routers belonging to different Autonomous Systems.

### Internal BGP (iBGP)

Used to exchange BGP routing information between routers belonging to the same Autonomous System.

## BGP Path Attributes

| Attribute | Purpose |
|---|---|
| Weight | Cisco-specific local route preference |
| Local Preference | Determines the preferred exit path from an AS |
| AS_PATH | Lists Autonomous Systems traversed by a route |
| ORIGIN | Indicates how a route originated in BGP |
| MED | Suggests a preferred entry path into an AS |
| NEXT_HOP | Identifies the next-hop address |

## Network Implementation

- Configure IP addresses on router interfaces and end devices.
- Enable router interfaces.
- Assign Autonomous System numbers to routers.
- Configure the BGP routing process.
- Configure BGP neighbors using their IP addresses and remote AS numbers.
- Advertise eligible local networks.
- Establish BGP peer relationships.
- Exchange routing information between Autonomous Systems.
- Verify dynamically learned BGP routes.
- Test communication between different networks.

## BGP Neighbor States

BGP uses the following states to establish neighbor relationships:

1. Idle
2. Connect
3. Active
4. OpenSent
5. OpenConfirm
6. Established

The Established state indicates that the BGP session is successfully formed and routing information can be exchanged.

## Verification Commands

| Command | Purpose |
|---|---|
| `show ip route` | Display routing table |
| `show ip bgp` | Display BGP table |
| `show ip bgp summary` | Verify BGP peer status |
| `show ip bgp neighbors` | Display BGP neighbor information |
| `show ip protocols` | Verify routing protocol configuration |
| `show ip interface brief` | Verify interface status |
| `show running-config` | Display device configuration |
| `ping` | Verify network connectivity |
| `traceroute` | Identify packet traversal path |

Routes marked with **B** in the IP routing table indicate routes learned through BGP.

## Connectivity Testing

Connectivity can be verified by performing ping tests between end devices belonging to different Autonomous Systems, examining BGP neighbor relationships and checking dynamically learned routes in the routing tables.

## Expected Outcome

Successful end-to-end communication between different Autonomous Systems through dynamically learned BGP routes.

## Repository Structure

- `Configurations/` – Router configuration files.
- `Image/` – Network topology and connectivity testing screenshots.
- `Network-Design/` – Cisco Packet Tracer project file.
- `README.md` – Project documentation.

## Learning Outcomes

- Understanding path-vector routing protocols.
- Configuring BGP on Cisco routers.
- Understanding Autonomous System numbers.
- Understanding eBGP and iBGP.
- Establishing BGP neighbor relationships.
- Understanding BGP path attributes.
- Understanding BGP neighbor states.
- Understanding BGP path selection and loop prevention.
- Analyzing BGP and IP routing tables.
- Verifying end-to-end network connectivity.
- Troubleshooting inter-AS routing issues.

## Conclusion

This project demonstrates how BGP enables routers to dynamically exchange routing information between Autonomous Systems, select routing paths based on path attributes and policies, and establish communication between multiple interconnected networks.
