# Lab 08: Single-Area OSPF

**Level:** 🟡 Advanced | **Time:** 30 minutes

---

## What You'll Learn

- How OSPF discovers neighbors and builds routes dynamically
- How to configure single-area OSPF on multiple routers
- Passive interfaces, router ID, and cost tuning
- How to verify OSPF operation

---

## Concepts

### What is OSPF?
**Open Shortest Path First** is a dynamic routing protocol. Instead of manually adding static routes, OSPF-enabled routers **discover each other automatically**, share their link information, and each router independently calculates the best paths using Dijkstra's algorithm. When a link goes down, OSPF recalculates and updates routes automatically.

### Key OSPF Facts
- **Link-state protocol** — each router builds a complete map of the network
- **Administrative Distance:** 110
- **Metric:** Cost (based on bandwidth — lower cost = better path)
- **Hello timer:** 10 seconds (Ethernet), **Dead timer:** 40 seconds
- **Multicast:** 224.0.0.5 (all OSPF routers)
- **Process ID** is locally significant — it does NOT need to match between routers

---

## Topology

```
  [PC1]         [PC2]         [PC3]
192.168.1.10  192.168.2.10  192.168.3.10
    │              │              │
  [SW1]          [SW2]          [SW3]
    │              │              │
  Gi0/0          Gi0/0          Gi0/0
  [R1]───Gi0/1───[R2]───Gi0/1───[R3]
   .1    10.0.0.0/30  .1  10.0.0.4/30  .1
         .1     .2        .5     .6
```

| Network | Purpose | Addresses |
|---------|---------|-----------|
| 192.168.1.0/24 | R1 LAN | R1 Gi0/0 = .1, PC1 = .10 |
| 192.168.2.0/24 | R2 LAN | R2 Gi0/0 = .1, PC2 = .10 |
| 192.168.3.0/24 | R3 LAN | R3 Gi0/0 = .1, PC3 = .10 |
| 10.0.0.0/30 | R1-R2 link | R1 Gi0/1 = .1, R2 Gi0/1 = .2 |
| 10.0.0.4/30 | R2-R3 link | R2 Gi0/2 = .5, R3 Gi0/1 = .6 |

---

## Step-by-Step Configuration

### Step 1: Configure R1

```
Router> enable
Router# configure terminal
Router(config)# hostname R1

! Interfaces
R1(config)# interface Gi0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface Gi0/1
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit

! OSPF Configuration
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# auto-cost reference-bandwidth 10000
R1(config-router)# passive-interface GigabitEthernet0/0
R1(config-router)# exit

! Enable OSPF on interfaces (preferred method)
R1(config)# interface Gi0/0
R1(config-if)# ip ospf 1 area 0
R1(config-if)# exit
R1(config)# interface Gi0/1
R1(config-if)# ip ospf 1 area 0
R1(config-if)# exit

R1(config)# end
R1# copy running-config startup-config
```

### Step 2: Configure R2

```
Router> enable
Router# configure terminal
Router(config)# hostname R2

R2(config)# interface Gi0/0
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface Gi0/1
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface Gi0/2
R2(config-if)# ip address 10.0.0.5 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# router ospf 1
R2(config-router)# router-id 2.2.2.2
R2(config-router)# auto-cost reference-bandwidth 10000
R2(config-router)# passive-interface Gi0/0
R2(config-router)# exit

R2(config)# interface Gi0/0
R2(config-if)# ip ospf 1 area 0
R2(config-if)# exit
R2(config)# interface Gi0/1
R2(config-if)# ip ospf 1 area 0
R2(config-if)# exit
R2(config)# interface Gi0/2
R2(config-if)# ip ospf 1 area 0
R2(config-if)# exit

R2(config)# end
R2# copy running-config startup-config
```

### Step 3: Configure R3

```
Router> enable
Router# configure terminal
Router(config)# hostname R3

R3(config)# interface Gi0/0
R3(config-if)# ip address 192.168.3.1 255.255.255.0
R3(config-if)# no shutdown
R3(config-if)# exit

R3(config)# interface Gi0/1
R3(config-if)# ip address 10.0.0.6 255.255.255.252
R3(config-if)# no shutdown
R3(config-if)# exit

R3(config)# router ospf 1
R3(config-router)# router-id 3.3.3.3
R3(config-router)# auto-cost reference-bandwidth 10000
R3(config-router)# passive-interface Gi0/0
R3(config-router)# exit

R3(config)# interface Gi0/0
R3(config-if)# ip ospf 1 area 0
R3(config-if)# exit
R3(config)# interface Gi0/1
R3(config-if)# ip ospf 1 area 0
R3(config-if)# exit

R3(config)# end
R3# copy running-config startup-config
```

### Step 4: Configure PCs

| PC | IP | Mask | Gateway |
|----|----|------|---------|
| PC1 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 |

---

## Key Commands Explained

| Command | Purpose |
|---------|---------|
| `router-id 1.1.1.1` | Manually sets the OSPF router ID (always do this) |
| `auto-cost reference-bandwidth 10000` | Fixes cost calculation for gigabit links (set on ALL routers) |
| `passive-interface Gi0/0` | Don't send Hellos on the LAN interface (no OSPF neighbor there) |
| `ip ospf 1 area 0` | Enable OSPF process 1 on this interface in Area 0 |

---

## Verification

```
R1# show ip ospf neighbor
```
Shows OSPF neighbors — **check this first!**
```
Neighbor ID   Pri   State          Dead Time   Address     Interface
2.2.2.2         1   FULL/  -       00:00:35    10.0.0.2    Gi0/1
```

```
R1# show ip route ospf
```
Shows only OSPF-learned routes:
```
O    192.168.2.0/24 [110/2] via 10.0.0.2, GigabitEthernet0/1
O    192.168.3.0/24 [110/3] via 10.0.0.2, GigabitEthernet0/1
O    10.0.0.4/30 [110/2] via 10.0.0.2, GigabitEthernet0/1
```

```
R1# show ip ospf interface brief
R1# show ip protocols
```

---

## Testing

From PC1:
```
ping 192.168.2.10     ! PC2 ✅
ping 192.168.3.10     ! PC3 ✅ (two hops away!)
tracert 192.168.3.10  ! Shows path: R1 → R2 → R3 → PC3
```

---

## Troubleshooting

| Problem | Check |
|---------|-------|
| No OSPF neighbor | Same area? Same subnet? Hello/Dead timers match? Interface up? |
| Missing routes | Is the network/interface in OSPF? Check `show ip ospf interface brief` |
| Suboptimal path | Check costs — `auto-cost reference-bandwidth` the same everywhere? |

---

*[← Previous: Router-on-a-Stick](Lab07-Router-on-a-Stick.md) | [Next: ACLs →](Lab09-ACLs.md)*
