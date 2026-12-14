# Lab 02 - Create two VLANs (HR and IT), with two PCs each 


## Objective

Configure two VLANs one named IT (vlan 10) and HR (vlan 20). Add two PCs to each VLAN and make sure that a PC from one VLAN cannot communicate with another from a different VLAN

## Topology

![Topology](topology.png)

## Devices Used

- 1 Cisco IOS Layer 2 Switch
- 4 VPCS

## IP Addressing

| Device | IP Address | Subnet Mask |
|---------|------------|-------------|
| PC1 | 10.1.1.100 | 255.255.255.0 |
| PC2 | 10.1.1.200 | 255.255.255.0 |

## Concepts covered

- Layer 2 Switching
- IPv4 Addressing
- ARP
- MAC Address Learning
- ICMP Ping