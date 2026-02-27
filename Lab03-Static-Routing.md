# Lab 03: Static Routing Between Two Networks

**Level:** 🟢 Beginner | **Time:** 25 minutes

---

## What You'll Learn

- Why routing is needed between different subnets
- How to configure static routes
- How to configure a default route
- How to verify routes in the routing table

---

## Concepts for Beginners

### Why Can't PCs on Different Subnets Talk?
Devices on the **same subnet** can communicate directly through a switch. But devices on **different subnets** need a **router** to forward traffic between them. The router looks at the destination IP, checks its routing table, and forwards the packet out the correct interface.

### What is a Static Route?
A static route is a route you **manually add** to a router's routing table. You're telling the router: "To reach network X, send packets to this next-hop address (or out this interface)."

### What is a Default Route?
A default route is the "catch-all" — if the router doesn't have a specific route for a destination, it sends the packet via the default route. It's like a GPS saying "if you don't know where to go, take this highway."

---

## Topology

```
  [PC1]                                                [PC2]
192.168.1.10                                        192.168.2.10
    │                                                    │
   [SW1]                                               [SW2]
    │                                                    │
   Gi0/0                    Gi0/1          Gi0/0        Gi0/1
  [R1: 192.168.1.1] ──── 10.0.0.1  10.0.0.2 ──── [R2: 192.168.2.1]
                        10.0.0.0/30
```

**Devices:**
- 2× Router (1941 or 4321)
- 2× Switch (2960)
- 2× PC

**Connections:**
- PC1 → SW1 (straight-through)
- SW1 → R1 Gi0/0 (straight-through)
- R1 Gi0/1 → R2 Gi0/0 (straight-through or crossover)
- R2 Gi0/1 → SW2 (straight-through)
- SW2 → PC2 (straight-through)

---

## Step-by-Step Configuration

### Step 1: Configure R1

```
Router> enable
Router# configure terminal

! Hostname
Router(config)# hostname R1

! LAN interface (toward PC1)
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

! WAN interface (toward R2)
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit

! Static route: "To reach 192.168.2.0/24, send to 10.0.0.2"
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2

R1(config)# end
R1# copy running-config startup-config
```

### Step 2: Configure R2

```
Router> enable
Router# configure terminal
Router(config)# hostname R2

! WAN interface (toward R1)
R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit

! LAN interface (toward PC2)
R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

! Static route: "To reach 192.168.1.0/24, send to 10.0.0.1"
R2(config)# ip route 192.168.1.0 255.255.255.0 10.0.0.1

R2(config)# end
R2# copy running-config startup-config
```

> 💡 **Both routers need routes!** If R1 knows how to reach 192.168.2.0 but R2 doesn't know how to reach 192.168.1.0, the reply packets from PC2 will be dropped. This is the #1 mistake beginners make.

### Step 3: Configure PCs

**PC1:**
- IP Address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

**PC2:**
- IP Address: `192.168.2.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.2.1`

> ⚠️ **Don't forget the default gateway on PCs!** Without it, the PC doesn't know where to send traffic for other subnets.

---

## Verification

### Step 4: Verify on R1

```
R1# show ip route
```

You should see:
```
C    192.168.1.0/24 is directly connected, GigabitEthernet0/0
L    192.168.1.1/32 is directly connected, GigabitEthernet0/0
C    10.0.0.0/30 is directly connected, GigabitEthernet0/1
L    10.0.0.1/32 is directly connected, GigabitEthernet0/1
S    192.168.2.0/24 [1/0] via 10.0.0.2
                     ↑        ↑
                   AD=1    Next-hop
```

- **C** = Connected (interfaces with IPs on this router)
- **L** = Local (the router's own IP addresses)
- **S** = Static (the route you configured)
- **[1/0]** = Administrative Distance 1, Metric 0

### Step 5: Test End-to-End

From **PC1's command prompt:**
```
ping 192.168.1.1        ! Test gateway (should work first)
ping 10.0.0.2           ! Test remote router
ping 192.168.2.1        ! Test remote LAN gateway
ping 192.168.2.10       ! Test PC2 — the full journey!
```

From **PC2's command prompt:**
```
ping 192.168.1.10       ! Test PC1
```

If all pings succeed — congratulations! You've routed between two networks!

### Step 6: Trace the Path

From PC1:
```
tracert 192.168.2.10
```

Output:
```
1   192.168.1.1    (R1 — first hop)
2   10.0.0.2       (R2 — second hop)  
3   192.168.2.10   (PC2 — destination)
```

---

## Deep Dive: The /30 Subnet

Notice the link between routers uses `10.0.0.0/30` (mask 255.255.255.252).

A /30 has only **2 usable host addresses** — perfect for a point-to-point link between two routers:
- 10.0.0.0 = Network address (unusable)
- 10.0.0.1 = R1 (usable)
- 10.0.0.2 = R2 (usable)
- 10.0.0.3 = Broadcast (unusable)

Using a /24 (254 hosts) for a two-device link would waste 252 addresses!

---

## Deep Dive: Default Route Alternative

Instead of specific static routes, you could use a **default route** if one router is the "way out" for everything:

```
! On R1, instead of a specific route:
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2
! "For anything I don't have a specific route for, send to 10.0.0.2"
```

This shows as `S*` in the routing table (the `*` means "candidate default route").

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Ping to gateway works but not to remote PC | Missing static route on the OTHER router |
| "Destination host unreachable" | Check default gateway on PCs |
| Interface shows "down/down" | Forgot `no shutdown` or cable not connected |
| Route not in table | Check `show ip route static` — typo in route? |

---

## Challenge

1. Add a **third network** (192.168.3.0/24) behind R2 on a new interface, with a PC at 192.168.3.10. Add static routes on both routers so all three networks can communicate.
2. Replace R1's static route with a **default route** and verify it still works.

---

*[← Previous: Router Basics](Lab02-Router-Basics.md) | [Next: VLANs →](Lab04-VLANs.md)*
