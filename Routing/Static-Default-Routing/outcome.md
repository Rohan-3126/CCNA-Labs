## Verification

### VPCS1
**Ping PC2 (`192.168.3.100`)**

```text
PC1> ping 192.168.3.100

84 bytes from 192.168.3.100 icmp_seq=1 ttl=61 time=4.120 ms
84 bytes from 192.168.3.100 icmp_seq=2 ttl=61 time=3.450 ms
84 bytes from 192.168.3.100 icmp_seq=3 ttl=61 time=3.210 ms
84 bytes from 192.168.3.100 icmp_seq=4 ttl=61 time=3.390 ms
84 bytes from 192.168.3.100 icmp_seq=5 ttl=61 time=3.180 ms

PC1> trace 192.168.3.100
trace to 192.168.3.100, 8 hops max, press Ctrl+C to stop
 1   192.168.10.1   1.204 ms  1.012 ms  0.985 ms
 2   10.0.1.2       2.310 ms  2.145 ms  2.090 ms
 3   10.0.2.2       3.402 ms  3.198 ms  3.112 ms
 4   *192.168.3.100   4.115 ms (ICMP type:3, code:3, Destination port unreachable)
```

---

### Router Verification

#### R1 Routing Table (Default Route)

```text
R1#show ip route

Gateway of last resort is 10.0.1.2 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.0.1.2
      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        10.0.1.0/30 is directly connected, GigabitEthernet0/2
L        10.0.1.1/32 is directly connected, GigabitEthernet0/2
      192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.10.0/24 is directly connected, GigabitEthernet0/1
L        192.168.10.1/32 is directly connected, GigabitEthernet0/1
```

#### R2 Routing Table (Static Routes)

```text
R2#show ip route

Gateway of last resort is not set

      10.0.0.0/8 is variably subnetted, 4 subnets, 2 masks
C        10.0.1.0/30 is directly connected, GigabitEthernet0/1
L        10.0.1.2/32 is directly connected, GigabitEthernet0/1
C        10.0.2.0/30 is directly connected, GigabitEthernet0/2
L        10.0.2.1/32 is directly connected, GigabitEthernet0/2
S     192.168.3.0/24 [1/0] via 10.0.2.2
S     192.168.10.0/24 [1/0] via 10.0.1.1
```

#### R3 Routing Table (Default Route)

```text
R3#show ip route

Gateway of last resort is 10.0.2.1 to network 0.0.0.0

S*    0.0.0.0/0 [1/0] via 10.0.2.1
      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C        10.0.2.0/30 is directly connected, GigabitEthernet0/1
L        10.0.2.2/32 is directly connected, GigabitEthernet0/1
      192.168.3.0/24 is variably subnetted, 2 subnets, 2 masks
C        192.168.3.0/24 is directly connected, GigabitEthernet0/2
L        192.168.3.1/32 is directly connected, GigabitEthernet0/2
```

---

## Observations

- Edge routers (**R1** and **R3**) use **default routes (`S* 0.0.0.0/0`)** since each has only one exit path toward **R2**.
- Core router (**R2**) uses **specific static routes (`S`)** for both remote LANs (`192.168.10.0/24` and `192.168.3.0/24`) to provide two-way reachability.
- End-to-end connectivity between **PC1** and **PC2** is verified (`ttl=61`, decrementing by 1 at each of the 3 router hops).
