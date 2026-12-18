# Lab 05 - OSPF (Open Shortest Path First) Routing Protocol

## Objective

Configure three routers R1, R2, R3 to route packets between two VPCS by using OSPF protocol

## Topology

![Topology](topology.png)

## Devices Used

- 3 Cisco IOS Routers
- 2 VPCS

## IP Addressing

| Device | IP Address | Subnet Mask | Default Gateway |
|---------|------------|-------------|-----------------|
| PC1 | 192.168.1.100 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.3.100 | 255.255.255.0 | 192.168.3.1 |

| Router / Port | IP Address | Subnet Mask |
|---------|------------|-------------|
| R1 / Gig 0/1 | 192.168.1.1 | 255.255.255.0 |
| R1 / Gig 0/2 | 10.0.1.1 | 255.255.255.252 |
| R2 / Gig 0/1 | 10.0.1.2 | 255.255.255.252 |
| R2 / Gig 0/2 | 10.0.2.1 | 255.255.255.252 |
| R3 / Gig 0/1 | 10.0.2.2 | 255.255.255.252 |
| R3 / Gig 0/2 | 192.168.3.1 | 255.255.255.0 |

## Concepts covered

- Layer 3 Routing
- IPv4 Addressing & Subnetting (`/24` & `/30`)
- OSPF
- OSPF areas
- ICMP Ping & Traceroute

