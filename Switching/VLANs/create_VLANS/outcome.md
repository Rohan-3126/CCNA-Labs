## Verification

### VPCS1
**Ping PC2 and PC3**

```text
PC1> ping 192.168.10.200                 

84 bytes from 192.168.10.200 icmp_seq=1 ttl=64 time=1.805 ms
84 bytes from 192.168.10.200 icmp_seq=2 ttl=64 time=1.906 ms
84 bytes from 192.168.10.200 icmp_seq=3 ttl=64 time=1.168 ms
84 bytes from 192.168.10.200 icmp_seq=4 ttl=64 time=1.406 ms
84 bytes from 192.168.10.200 icmp_seq=5 ttl=64 time=1.614 ms
^C
PC1> ping 192.168.20.100            

host (255.255.255.0) not reachable

PC1> 
```

---

### VPCS3
**Ping PC4**

```text
PC3> ping 192.168.20.200                 

84 bytes from 192.168.20.200 icmp_seq=1 ttl=64 time=1.241 ms
84 bytes from 192.168.20.200 icmp_seq=2 ttl=64 time=1.350 ms
84 bytes from 192.168.20.200 icmp_seq=3 ttl=64 time=1.446 ms
84 bytes from 192.168.20.200 icmp_seq=4 ttl=64 time=1.499 ms
^C

PC3> 
```

---

### VPCS4
**Ping PC2**

```text
PC4> ping 192.168.10.200

host (255.255.255.0) not reachable
PC4>
```
---

### Switch Verification

#### VLAN Information

```text
Switch#show vlan brief

VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Gi0/0, Gi0/1, Gi1/2, Gi1/3
10   IT                               active    Gi0/2, Gi0/3
20   HR                               active    Gi1/0, Gi1/1
1002 fddi-default                     act/unsup 
1003 token-ring-default               act/unsup 
1004 fddinet-default                  act/unsup 
1005 trnet-default                    act/unsup


#### Interfaces Information

```text
Switch#show interfaces status 

Port      Name               Status       Vlan       Duplex  Speed Type 
Gi0/0                        notconnect   1            auto   auto unknown
Gi0/1                        notconnect   1            auto   auto unknown
Gi0/2                        connected    10           auto   auto unknown
Gi0/3                        connected    10           auto   auto unknown
Gi1/0                        connected    20           auto   auto unknown
Gi1/1                        connected    20           auto   auto unknown
Gi1/2                        notconnect   1            auto   auto unknown
Gi1/3                        notconnect   1            auto   auto unknown
```

## Observations

- Two VLANs (IT and HR) has been created succesfully
- PCs from different VLANS cannot communicate with each other (even though VLAN isn't a cause)
- The ports and vlans information are all verified