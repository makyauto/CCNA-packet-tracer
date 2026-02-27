# Lab 15: Multi-Area OSPF with Summarization

**Level:** 🔴 Expert | **Time:** 35 minutes

---

## What You'll Learn

- Configure OSPF with multiple areas
- Understand ABR (Area Border Router) behavior
- Configure inter-area route summarization
- Verify inter-area routes (O IA)

---

## Concepts

### Why Multi-Area?
In large networks, a single OSPF area means every router has the full topology database and recalculates SPF for any change anywhere. Multi-area OSPF **limits SPF recalculation to the affected area** and reduces routing table size.

### Rules
- **Area 0** is the backbone — every other area must connect to it
- **ABR** = router with interfaces in multiple areas
- **Inter-area routes** show as `O IA` in the routing table

---

## Topology

```
        Area 1                    Area 0                    Area 2
  [PC1]──[R1]──────[R2 (ABR)]──────[R3]──────[R4 (ABR)]──────[R5]──[PC2]
  192.168.1.0/24    │        10.0.0.0/30       │         192.168.2.0/24
  172.16.1.0/24     │                          │         192.168.3.0/24
                 Area 0+1                   Area 0+2
```

**Simplified:**

| Router | Role | Area(s) | Interfaces |
|--------|------|---------|-----------|
| R1 | Internal | 1 | Gi0/0: 172.16.1.1/24, Gi0/1: 172.16.0.1/30 |
| R2 | **ABR** | 0, 1 | Gi0/0: 172.16.0.2/30 (Area 1), Gi0/1: 10.0.0.1/30 (Area 0) |
| R3 | Backbone | 0 | Gi0/0: 10.0.0.2/30, Gi0/1: 10.0.0.5/30 |
| R4 | **ABR** | 0, 2 | Gi0/0: 10.0.0.6/30 (Area 0), Gi0/1: 192.168.0.1/30 (Area 2) |
| R5 | Internal | 2 | Gi0/0: 192.168.0.2/30, Gi0/1: 192.168.2.1/24, Gi0/2: 192.168.3.1/24 |

---

## Step-by-Step Configuration

### R1 (Area 1 Internal)

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# auto-cost reference-bandwidth 10000
R1(config-router)# passive-interface Gi0/0

R1(config)# interface Gi0/0
R1(config-if)# ip address 172.16.1.1 255.255.255.0
R1(config-if)# ip ospf 1 area 1
R1(config-if)# no shutdown

R1(config)# interface Gi0/1
R1(config-if)# ip address 172.16.0.1 255.255.255.252
R1(config-if)# ip ospf 1 area 1
R1(config-if)# no shutdown
```

### R2 (ABR — Area 1 + Area 0)

```
R2(config)# router ospf 1
R2(config-router)# router-id 2.2.2.2
R2(config-router)# auto-cost reference-bandwidth 10000

R2(config)# interface Gi0/0
R2(config-if)# ip address 172.16.0.2 255.255.255.252
R2(config-if)# ip ospf 1 area 1
R2(config-if)# no shutdown

R2(config)# interface Gi0/1
R2(config-if)# ip address 10.0.0.1 255.255.255.252
R2(config-if)# ip ospf 1 area 0
R2(config-if)# no shutdown
```

### R3 (Backbone — Area 0)

```
R3(config)# router ospf 1
R3(config-router)# router-id 3.3.3.3
R3(config-router)# auto-cost reference-bandwidth 10000

R3(config)# interface Gi0/0
R3(config-if)# ip address 10.0.0.2 255.255.255.252
R3(config-if)# ip ospf 1 area 0
R3(config-if)# no shutdown

R3(config)# interface Gi0/1
R3(config-if)# ip address 10.0.0.5 255.255.255.252
R3(config-if)# ip ospf 1 area 0
R3(config-if)# no shutdown
```

### R4 (ABR — Area 0 + Area 2)

```
R4(config)# router ospf 1
R4(config-router)# router-id 4.4.4.4
R4(config-router)# auto-cost reference-bandwidth 10000

R4(config)# interface Gi0/0
R4(config-if)# ip address 10.0.0.6 255.255.255.252
R4(config-if)# ip ospf 1 area 0
R4(config-if)# no shutdown

R4(config)# interface Gi0/1
R4(config-if)# ip address 192.168.0.1 255.255.255.252
R4(config-if)# ip ospf 1 area 2
R4(config-if)# no shutdown
```

### R5 (Area 2 Internal)

```
R5(config)# router ospf 1
R5(config-router)# router-id 5.5.5.5
R5(config-router)# auto-cost reference-bandwidth 10000
R5(config-router)# passive-interface Gi0/1
R5(config-router)# passive-interface Gi0/2

R5(config)# interface Gi0/0
R5(config-if)# ip address 192.168.0.2 255.255.255.252
R5(config-if)# ip ospf 1 area 2
R5(config-if)# no shutdown

R5(config)# interface Gi0/1
R5(config-if)# ip address 192.168.2.1 255.255.255.0
R5(config-if)# ip ospf 1 area 2
R5(config-if)# no shutdown

R5(config)# interface Gi0/2
R5(config-if)# ip address 192.168.3.1 255.255.255.0
R5(config-if)# ip ospf 1 area 2
R5(config-if)# no shutdown
```

---

## Route Summarization at ABRs

### On R4 (ABR for Area 2):

R5 advertises 192.168.2.0/24 and 192.168.3.0/24. Instead of two routes, summarize:

```
R4(config)# router ospf 1
R4(config-router)# area 2 range 192.168.2.0 255.255.254.0
! Summarizes 192.168.2.0/24 + 192.168.3.0/24 into 192.168.2.0/23
```

### On R2 (ABR for Area 1):

```
R2(config)# router ospf 1
R2(config-router)# area 1 range 172.16.0.0 255.255.252.0
! Summarizes Area 1 routes into one /22
```

---

## Verification

```
R3# show ip route ospf
```

Before summarization:
```
O IA  172.16.0.0/30 [110/2] via 10.0.0.1
O IA  172.16.1.0/24 [110/3] via 10.0.0.1
O IA  192.168.0.0/30 [110/2] via 10.0.0.5
O IA  192.168.2.0/24 [110/3] via 10.0.0.5
O IA  192.168.3.0/24 [110/3] via 10.0.0.5
```

After summarization:
```
O IA  172.16.0.0/22 [110/2] via 10.0.0.1     ← Summarized!
O IA  192.168.2.0/23 [110/2] via 10.0.0.5    ← Summarized!
O IA  192.168.0.0/30 [110/2] via 10.0.0.5
```

```
R2# show ip ospf border-routers     ! Shows ABR/ASBR info
R2# show ip ospf database summary   ! Type 3 LSAs
```

---

## Testing

From PC1: `ping 192.168.2.10` and `ping 192.168.3.10` → Both should work, routing through Area 1 → Area 0 → Area 2.

---

*[← Previous: Port Security](Lab14-Port-Security.md) | [Next: HSRP →](Lab16-HSRP.md)*
