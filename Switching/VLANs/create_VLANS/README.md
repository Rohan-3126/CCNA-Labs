# Lab 02 - Create two VLANs (HR and IT), with two PCs each 


## Objective

Configure two VLANs one named IT (vlan 10) and HR (vlan 20). Add two PCs to each VLAN and make sure that a PC from one VLAN cannot communicate with another from a different VLAN

## Topology

![Topology](topology.png)

## Devices Used

- 1 Cisco IOS Layer 2 Switch
- 4 VPCS

## IP Addressing

| Device | IP Address | Subnet Mask | Port |
|---------|------------|-------------|----------|
| PC1 | 192.168.10.100 | 255.255.255.0 | Gig 0/2 |
| PC2 | 192.168.10.200 | 255.255.255.0 | Gig 0/3 |
| PC3 | 192.168.20.100 | 255.255.255.0 | Gig 1/0 |
| PC4 | 192.168.20.200 | 255.255.255.0 | Gig 1/1 |

## Concepts covered
- Virtual LANs