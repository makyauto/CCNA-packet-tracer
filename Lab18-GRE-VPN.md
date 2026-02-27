# Lab 18: GRE Tunnel VPN

**Level:** 🔴 Expert | **Time:** 25 minutes

---

## What You'll Learn

- Configure a GRE tunnel between two remote sites
- Route traffic through the tunnel
- Understand GRE encapsulation
- Run OSPF over a GRE tunnel

---

## Concepts

### What is GRE?
**Generic Routing Encapsulation** wraps one packet inside another. It creates a virtual point-to-point link between two routers across the internet. The original packet is encapsulated in a new IP header + GRE header and sent through the public network.

```
Original packet: [IP Header: 192.168.1.10 → 192.168.2.10] [Data]
                          ↓ GRE encapsulation
Tunnel packet:   [New IP: 203.0.113.1 → 198.51.100.1] [GRE] [Original packet]
                  ↑ Travels across the internet          ↑ Stripped at other end
```

### GRE vs IPsec
| Feature | GRE | IPsec |
|---------|-----|-------|
| Encryption | ❌ No | ✅ Yes |
| Multicast/routing protocols | ✅ Yes | ❌ No (by itself) |
| Common combo | GRE over IPsec = encrypted tunnel that supports routing protocols |

---

## Topology

```
  [PC1]                "Internet"                  [PC2]
192.168.1.10                                    192.168.2.10
    │                                                │
  [SW1]                                            [SW2]
    │                                                │
  Gi0/0                                           Gi0/0
  [R1]──── Gi0/1 ──── [ISP] ──── Gi0/1 ────────[R2]
   │    203.0.113.1          198.51.100.1          │
   │                                               │
   └──────── Tunnel0: 10.10.10.0/30 ──────────────┘
            .1                          .2
```

| Device | Interface | IP Address |
|--------|-----------|-----------|
| R1 | Gi0/0 | 192.168.1.1/24 |
| R1 | Gi0/1 | 203.0.113.1/30 |
| R1 | Tunnel0 | 10.10.10.1/30 |
| R2 | Gi0/0 | 192.168.2.1/24 |
| R2 | Gi0/1 | 198.51.100.1/30 |
| R2 | Tunnel0 | 10.10.10.2/30 |

---

## Step-by-Step Configuration

### Step 1: Configure Physical Interfaces + Default Routes

**R1:**
```
R1(config)# interface Gi0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface Gi0/1
R1(config-if)# ip address 203.0.113.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit

! Route to ISP (so we can reach R2's public IP)
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

**R2:**
```
R2(config)# interface Gi0/0
R2(config-if)# ip address 192.168.2.1 255.255.255.0
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# interface Gi0/1
R2(config-if)# ip address 198.51.100.1 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit

R2(config)# ip route 0.0.0.0 0.0.0.0 198.51.100.2
```

**ISP (simple router with both subnets):**
```
ISP(config)# interface Gi0/0
ISP(config-if)# ip address 203.0.113.2 255.255.255.252
ISP(config-if)# no shutdown
ISP(config)# interface Gi0/1
ISP(config-if)# ip address 198.51.100.2 255.255.255.252
ISP(config-if)# no shutdown
```

**Verify:** R1 can ping 198.51.100.1 (R2's public IP) ✅

### Step 2: Configure GRE Tunnel

**R1:**
```
R1(config)# interface Tunnel0
R1(config-if)# ip address 10.10.10.1 255.255.255.252
R1(config-if)# tunnel source GigabitEthernet0/1
R1(config-if)# tunnel destination 198.51.100.1
R1(config-if)# exit
```

**R2:**
```
R2(config)# interface Tunnel0
R2(config-if)# ip address 10.10.10.2 255.255.255.252
R2(config-if)# tunnel source GigabitEthernet0/1
R2(config-if)# tunnel destination 203.0.113.1
R2(config-if)# exit
```

| Command | Purpose |
|---------|---------|
| `tunnel source` | Our public-facing interface (outer IP source) |
| `tunnel destination` | Other router's public IP (outer IP destination) |
| `ip address` on Tunnel0 | The tunnel's own private IP (inner addresses) |

### Step 3: Route Private Networks Through the Tunnel

**Option A — Static routes:**
```
R1(config)# ip route 192.168.2.0 255.255.255.0 10.10.10.2
R2(config)# ip route 192.168.1.0 255.255.255.0 10.10.10.1
```

**Option B — OSPF over GRE (better):**
```
! R1
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# passive-interface Gi0/0
R1(config)# interface Gi0/0
R1(config-if)# ip ospf 1 area 0
R1(config)# interface Tunnel0
R1(config-if)# ip ospf 1 area 0

! R2
R2(config)# router ospf 1
R2(config-router)# router-id 2.2.2.2
R2(config-router)# passive-interface Gi0/0
R2(config)# interface Gi0/0
R2(config-if)# ip ospf 1 area 0
R2(config)# interface Tunnel0
R2(config-if)# ip ospf 1 area 0
```

OSPF forms a neighbor relationship through the tunnel and advertises private networks automatically!

---

## Verification

### Check tunnel status:
```
R1# show interface Tunnel0
```

Look for: `Tunnel source 203.0.113.1 (GigabitEthernet0/1), destination 198.51.100.1`
Status should be `up/up`.

### Check routing:
```
R1# show ip route
```

You should see 192.168.2.0/24 via 10.10.10.2 (through Tunnel0).

### Test end-to-end:
From PC1: `ping 192.168.2.10` → ✅ Travels through the GRE tunnel!

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Tunnel0 is down/down | Can the routers ping each other's public IPs? |
| Tunnel up but can't reach remote LAN | Missing route or OSPF not advertising the LAN |
| OSPF not forming neighbor | Is Tunnel0 in OSPF? Same area? |
| Recursive routing | Don't route the tunnel destination through the tunnel itself — use default route via ISP |

---

*[← Previous: DHCP Snooping & DAI](Lab17-DHCP-Snooping-DAI.md) | [Next: Full Enterprise →](Lab19-Full-Enterprise.md)*
