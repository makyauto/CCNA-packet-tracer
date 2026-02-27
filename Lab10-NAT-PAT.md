# Lab 10: NAT and PAT Configuration

**Level:** 🟡 Advanced | **Time:** 25 minutes

---

## What You'll Learn

- Configure Static NAT for a server
- Configure PAT (overload) for internet access
- Verify NAT translations
- Understand inside/outside interface designation

---

## Concepts

### Why NAT?
Private IPs (192.168.x.x, 10.x.x.x) can't be routed on the internet. **NAT translates private addresses to public addresses** so internal hosts can reach the outside world. Your home router does PAT right now.

### NAT Types Quick Review
- **Static NAT:** 1 private IP ↔ 1 public IP (permanent). For servers.
- **PAT (overload):** Many private IPs → 1 public IP (using port numbers). For everyone else.

---

## Topology

```
  [PC1: 192.168.1.10]  [Server: 192.168.1.100]
         │                    │
        Gi0/0 (inside)      Gi0/0
        [R1]                  │
     192.168.1.1              │
         │                    │
        Gi0/1 (outside)       │
     203.0.113.1              │
         │                    │
      [Internet/Cloud]────────┘
     (simulated with a server at 8.8.8.8)
```

For Packet Tracer, simulate "the internet" with a router or server connected to R1's Gi0/1.

**Simplified lab topology:**
```
  [PC1]  [WebServer]
    │       │
   Gi0/1  Gi0/2
     [SW1]
      │ Gi0/5
      │
    Gi0/0 (inside: 192.168.1.1)
    [R1]
    Gi0/1 (outside: 203.0.113.1)
      │
    Gi0/0 (203.0.113.2)
    [ISP]
    Gi0/1 (8.8.8.1)
      │
   [ExtServer: 8.8.8.8]
```

---

## Step-by-Step Configuration

### Step 1: Configure R1 Interfaces

```
R1(config)# interface Gi0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# ip nat inside
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface Gi0/1
R1(config-if)# ip address 203.0.113.1 255.255.255.252
R1(config-if)# ip nat outside
R1(config-if)# no shutdown
R1(config-if)# exit

! Default route to ISP
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

> ⚠️ **You MUST mark interfaces as `ip nat inside` or `ip nat outside`.** Forgetting this is the #1 NAT configuration error.

### Step 2: Configure Static NAT (for Web Server)

```
R1(config)# ip nat inside source static 192.168.1.100 203.0.113.100
! Maps: 192.168.1.100 (inside local) ↔ 203.0.113.100 (inside global)
! Permanent, bidirectional — external users can reach the web server
```

### Step 3: Configure PAT (for All Other Hosts)

```
! Define which internal hosts can use NAT
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255

! Enable PAT using the outside interface's IP
R1(config)# ip nat inside source list 1 interface GigabitEthernet0/1 overload
!                                                                     ↑
!                                                            "overload" = PAT!
```

### Step 4: Configure ISP Router (Simulating Internet)

```
ISP(config)# interface Gi0/0
ISP(config-if)# ip address 203.0.113.2 255.255.255.252
ISP(config-if)# no shutdown
ISP(config-if)# exit

ISP(config)# interface Gi0/1
ISP(config-if)# ip address 8.8.8.1 255.255.255.0
ISP(config-if)# no shutdown
ISP(config-if)# exit

! Route back to R1's public IPs
ISP(config)# ip route 203.0.113.100 255.255.255.255 203.0.113.1
```

### Step 5: Configure Devices

- **PC1:** 192.168.1.10, mask 255.255.255.0, gateway 192.168.1.1
- **WebServer:** 192.168.1.100, mask 255.255.255.0, gateway 192.168.1.1
- **ExtServer:** 8.8.8.8, mask 255.255.255.0, gateway 8.8.8.1

---

## Verification

```
R1# show ip nat translations
```

After PC1 pings 8.8.8.8:
```
Pro  Inside global      Inside local       Outside local      Outside global
icmp 203.0.113.1:1024   192.168.1.10:1024  8.8.8.8:1024       8.8.8.8:1024
---  203.0.113.100      192.168.1.100      ---                ---
```

| Column | Meaning |
|--------|---------|
| Inside local | Private IP of your host (192.168.1.10) |
| Inside global | Public IP it appears as (203.0.113.1 with port 1024) |
| Outside global | Real IP of the external server |

```
R1# show ip nat statistics
```

Shows hit/miss counts, active translations, inside/outside interfaces.

---

## Testing

### PAT Test (PC1 → External Server):
From PC1: `ping 8.8.8.8` → ✅ (PC1's private IP is translated to 203.0.113.1)

### Static NAT Test (External → Web Server):
From ExtServer: `ping 203.0.113.100` → ✅ (translated to 192.168.1.100)

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| No translations appearing | Check `ip nat inside` / `ip nat outside` on interfaces |
| PC can't reach internet | ACL matching? Is `overload` keyword present? Default route configured? |
| External can't reach server | Static NAT configured? ISP has route back to public IP? |
| "Pool exhausted" | You're using dynamic NAT without overload — switch to PAT |

```
! Clear all NAT translations (useful when debugging)
R1# clear ip nat translation *
```

---

*[← Previous: ACLs](Lab09-ACLs.md) | [Next: EtherChannel →](Lab11-EtherChannel.md)*
