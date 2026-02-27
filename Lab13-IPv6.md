# Lab 13: IPv6 Addressing and Routing

**Level:** 🟡 Advanced | **Time:** 25 minutes

---

## What You'll Learn

- Assign IPv6 addresses to router interfaces
- Configure IPv6 static routes
- Verify IPv6 connectivity
- Understand link-local vs global unicast addresses

---

## Concepts

### IPv6 Quick Facts
- **128 bits** (IPv4 is 32 bits)
- Written in hex: `2001:DB8:ACAD:1::1/64`
- No broadcast — uses multicast instead
- No NAT needed (enough addresses for everything)
- Every interface automatically gets a **link-local** address (FE80::)
- **SLAAC** lets hosts auto-configure without DHCP

### Address Types You'll Use
| Type | Prefix | Purpose |
|------|--------|---------|
| Global Unicast (GUA) | 2000::/3 | Public, routable (like IPv4 public IPs) |
| Link-Local | FE80::/10 | Single link only, auto-generated, not routable |

---

## Topology

```
  [PC1]                                      [PC2]
2001:DB8:1::10/64                      2001:DB8:2::10/64
    │                                        │
  [SW1]                                    [SW2]
    │                                        │
  Gi0/0                                   Gi0/0
  [R1] ────── Gi0/1 ──────── Gi0/1 ────── [R2]
              2001:DB8:A::1/64  2001:DB8:A::2/64
```

| Interface | IPv6 Address |
|-----------|-------------|
| R1 Gi0/0 | 2001:DB8:1::1/64 |
| R1 Gi0/1 | 2001:DB8:A::1/64 |
| R2 Gi0/0 | 2001:DB8:2::1/64 |
| R2 Gi0/1 | 2001:DB8:A::2/64 |
| PC1 | 2001:DB8:1::10/64, Gateway: 2001:DB8:1::1 |
| PC2 | 2001:DB8:2::10/64, Gateway: 2001:DB8:2::1 |

---

## Step-by-Step Configuration

### Step 1: Configure R1

```
R1> enable
R1# configure terminal

! Enable IPv6 routing (REQUIRED — off by default!)
R1(config)# ipv6 unicast-routing

! LAN interface
R1(config)# interface Gi0/0
R1(config-if)# ipv6 address 2001:DB8:1::1/64
R1(config-if)# ipv6 address FE80::1 link-local
R1(config-if)# no shutdown
R1(config-if)# exit

! WAN interface
R1(config)# interface Gi0/1
R1(config-if)# ipv6 address 2001:DB8:A::1/64
R1(config-if)# ipv6 address FE80::1 link-local
R1(config-if)# no shutdown
R1(config-if)# exit

! Static route to R2's LAN
R1(config)# ipv6 route 2001:DB8:2::/64 2001:DB8:A::2

R1(config)# end
R1# copy running-config startup-config
```

### Step 2: Configure R2

```
R2> enable
R2# configure terminal
R2(config)# ipv6 unicast-routing

R2(config)# interface Gi0/0
R2(config-if)# ipv6 address 2001:DB8:2::1/64
R2(config-if)# ipv6 address FE80::2 link-local
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface Gi0/1
R2(config-if)# ipv6 address 2001:DB8:A::2/64
R2(config-if)# ipv6 address FE80::2 link-local
R2(config-if)# no shutdown
R2(config-if)# exit

! Static route to R1's LAN
R2(config)# ipv6 route 2001:DB8:1::/64 2001:DB8:A::1

R2(config)# end
R2# copy running-config startup-config
```

> 💡 **Setting link-local manually** (FE80::1) makes the routing table cleaner and easier to read. If you don't set it, the router auto-generates one from the MAC address (long and ugly).

### Step 3: Configure PCs

In Packet Tracer, go to each PC → Desktop → IP Configuration → **IPv6 tab**:

**PC1:**
- IPv6 Address: `2001:DB8:1::10`
- Prefix Length: `64`
- IPv6 Gateway: `2001:DB8:1::1`

**PC2:**
- IPv6 Address: `2001:DB8:2::10`
- Prefix Length: `64`
- IPv6 Gateway: `2001:DB8:2::1`

---

## Verification

### Check interfaces:
```
R1# show ipv6 interface brief
```

Expected:
```
GigabitEthernet0/0     [up/up]
    FE80::1
    2001:DB8:1::1
GigabitEthernet0/1     [up/up]
    FE80::1
    2001:DB8:A::1
```

### Check routing table:
```
R1# show ipv6 route
```

```
C   2001:DB8:1::/64 [0/0] via GigabitEthernet0/0, directly connected
L   2001:DB8:1::1/128 [0/0] via GigabitEthernet0/0, receive
C   2001:DB8:A::/64 [0/0] via GigabitEthernet0/1, directly connected
S   2001:DB8:2::/64 [1/0] via 2001:DB8:A::2
```

### Check neighbors:
```
R1# show ipv6 neighbors
```

This is the IPv6 equivalent of `show arp` — shows learned MAC addresses via NDP.

---

## Testing

From PC1:
```
ping 2001:DB8:1::1        ! Gateway ✅
ping 2001:DB8:A::2        ! R2's WAN interface ✅
ping 2001:DB8:2::1        ! R2's LAN interface ✅
ping 2001:DB8:2::10       ! PC2 ✅
```

From PC2:
```
ping 2001:DB8:1::10       ! PC1 ✅
```

---

## Deep Dive: Link-Local Addresses

Every IPv6 interface automatically creates a link-local address (FE80::). These addresses:
- Are **only valid on one link** (not routable)
- Are used for **neighbor discovery**, **routing protocol communication**, and **next-hop addresses**
- Router interfaces use link-local as the **next-hop** in routing tables

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `ipv6 route` not working | Did you enable `ipv6 unicast-routing`? |
| Can't ping gateway | Interface `no shutdown`? IPv6 address correct? |
| Can't ping remote PC | Static route on BOTH routers? PC gateway configured? |
| Link-local looks weird | That's normal if auto-generated. Set manually for cleanliness. |

---

*[← Previous: STP](Lab12-STP.md) | [Next: Port Security →](Lab14-Port-Security.md)*
