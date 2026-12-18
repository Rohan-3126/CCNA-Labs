## Verification

### VPCS1
```text
PC1> ping 192.168.3.100

84 bytes from 192.168.3.100 icmp_seq=1 ttl=61 time=4.428 ms
84 bytes from 192.168.3.100 icmp_seq=2 ttl=61 time=2.787 ms
84 bytes from 192.168.3.100 icmp_seq=3 ttl=61 time=3.482 ms
84 bytes from 192.168.3.100 icmp_seq=4 ttl=61 time=3.049 ms
84 bytes from 192.168.3.100 icmp_seq=5 ttl=61 time=2.638 ms

PC1>
```

### Router Verifications

#### Router R3
```text
R3#show ip interface brief 
Interface                  IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0         unassigned      YES unset  administratively down down    
GigabitEthernet0/1         10.0.2.2        YES manual up                    up      
GigabitEthernet0/2         192.168.3.1     YES manual up                    up      
GigabitEthernet0/3         unassigned      YES unset  administratively down down    
GigabitEthernet0/4         unassigned      YES unset  administratively down down    
GigabitEthernet0/5         unassigned      YES unset  administratively down down    
GigabitEthernet0/6         unassigned      YES unset  administratively down down    
GigabitEthernet0/7         unassigned      YES unset  administratively down down    
```

```text
R3#show ip ospf route

            OSPF Router with ID (3.3.3.3) (Process ID 1)


                Base Topology (MTID 0)


    Area BACKBONE(0)

    Intra-area Route List

*   10.0.2.0/30, Intra, cost 1, area 0, Connected
      via 10.0.2.2, GigabitEthernet0/1
*>  10.0.1.0/30, Intra, cost 2, area 0
      via 10.0.2.1, GigabitEthernet0/1
*   192.168.3.0/24, Intra, cost 1, area 0, Connected
      via 192.168.3.1, GigabitEthernet0/2

    First Hop Forwarding Gateway Tree

 10.0.2.1 on GigabitEthernet0/1, count 1
 10.0.2.2 on GigabitEthernet0/1, count 1
 192.168.3.1 on GigabitEthernet0/2, count 1
R3#
```

#### Router R2

```text
R2#show ip ospf neighbor 

Neighbor ID     Pri   State           Dead Time   Address         Interface
3.3.3.3           1   FULL/DR         00:00:30    10.0.2.2        GigabitEthernet0/2
1.1.1.1           1   FULL/BDR        00:00:31    10.0.1.1        GigabitEthernet0/1
```