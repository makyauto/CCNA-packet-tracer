# Lab 09: Standard and Extended ACLs

**Level:** 🟡 Advanced | **Time:** 30 minutes

---

## What You'll Learn

- How to write standard ACLs (filter by source IP)
- How to write extended ACLs (filter by source, destination, protocol, port)
- Where to place each type
- How to apply ACLs to interfaces and VTY lines

---

## Concepts

### What is an ACL?
An **Access Control List** is an ordered set of permit/deny rules that a router checks against every packet. Think of it as a bouncer at a door with a checklist. ACLs are processed **top-down** — the first matching rule wins, and the rest are ignored.

### Critical Rules
1. **First match wins** — order matters!
2. **Implicit deny any** at the bottom — if nothing matches, the packet is dropped
3. **Standard ACLs:** Only check SOURCE IP → place **near the destination**
4. **Extended ACLs:** Check source, destination, protocol, port → place **near the source**

---

## Topology

```
  [PC1: 192.168.1.10]     [Server: 10.0.0.5]
  [PC2: 192.168.1.20]          │
         │                   Gi0/1
        Gi0/0               [R2]
        [R1]────Gi0/1──────Gi0/0
     192.168.1.1    10.0.0.0/30   10.0.0.5
```

**Goal 1 (Standard ACL):** Block PC2 from reaching anything beyond R1.
**Goal 2 (Extended ACL):** Allow PC1 HTTP access to Server, block Telnet, allow everything else.

---

## Part A: Standard ACL

### Configuration

```
R1# configure terminal

! Create standard ACL — block PC2 only
R1(config)# access-list 10 deny host 192.168.1.20
R1(config)# access-list 10 permit any
!                                  ↑ Without this, the implicit deny blocks EVERYONE

! Apply near the destination (outbound on Gi0/1)
R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip access-group 10 out
R1(config-if)# exit
```

### Testing

From PC1: `ping 10.0.0.5` → ✅ Works
From PC2: `ping 10.0.0.5` → ❌ Blocked

### Why "Near Destination"?

If we placed this ACL on Gi0/0 inbound, PC2 couldn't reach ANYTHING — not even other devices on R1's other interfaces. Standard ACLs are too blunt for source-side placement.

---

## Part B: Extended ACL

### Remove the Standard ACL First

```
R1(config)# interface Gi0/1
R1(config-if)# no ip access-group 10 out
R1(config-if)# exit
R1(config)# no access-list 10
```

### Create Named Extended ACL

```
R1(config)# ip access-list extended CONTROL_TRAFFIC

! Allow HTTP from PC1 to Server
R1(config-ext-nacl)# 10 permit tcp host 192.168.1.10 host 10.0.0.5 eq 80

! Allow HTTPS from PC1 to Server
R1(config-ext-nacl)# 20 permit tcp host 192.168.1.10 host 10.0.0.5 eq 443

! Block Telnet from anyone to Server
R1(config-ext-nacl)# 30 deny tcp any host 10.0.0.5 eq 23

! Allow ICMP (ping) from anywhere
R1(config-ext-nacl)# 40 permit icmp any any

! Allow everything else
R1(config-ext-nacl)# 50 permit ip any any
R1(config-ext-nacl)# exit

! Apply near source (inbound on Gi0/0)
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip access-group CONTROL_TRAFFIC in
R1(config-if)# exit
```

### Testing

From PC1:
- `ping 10.0.0.5` → ✅ (rule 40 — ICMP permitted)
- Web browser to `http://10.0.0.5` → ✅ (rule 10 — HTTP permitted)
- Telnet to 10.0.0.5 → ❌ (rule 30 — denied)

From PC2:
- `ping 10.0.0.5` → ✅ (rule 40)
- Telnet to 10.0.0.5 → ❌ (rule 30)

---

## Part C: VTY ACL (Secure SSH Access)

Restrict who can SSH into the router:

```
R1(config)# access-list 5 permit 192.168.1.0 0.0.0.255
! Only the admin subnet

R1(config)# line vty 0 4
R1(config-line)# access-class 5 in
R1(config-line)# transport input ssh
R1(config-line)# login local
R1(config-line)# exit
```

> ⚠️ **It's `access-class` for VTY lines, NOT `access-group`!** This is a common exam trap.

---

## Verification

```
R1# show access-lists
```
Shows all ACLs with **match counts**:
```
Extended IP access list CONTROL_TRAFFIC
    10 permit tcp host 192.168.1.10 host 10.0.0.5 eq www (5 matches)
    20 permit tcp host 192.168.1.10 host 10.0.0.5 eq 443
    30 deny tcp any host 10.0.0.5 eq 23 (2 matches)
    40 permit icmp any any (12 matches)
    50 permit ip any any (45 matches)
```

```
R1# show ip interface Gi0/0 | include access
  Inbound  access list is CONTROL_TRAFFIC
  Outgoing access list is not set
```

---

## Editing Named ACLs

Named ACLs can be edited without deleting the whole ACL:

```
R1(config)# ip access-list extended CONTROL_TRAFFIC
R1(config-ext-nacl)# no 30                ! Delete rule 30
R1(config-ext-nacl)# 25 permit tcp host 192.168.1.10 host 10.0.0.5 eq 22
!                    ↑ Insert new rule at sequence 25
R1(config-ext-nacl)# exit
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Everything blocked | Missing `permit any` at the end? Implicit deny catches all |
| ACL not working at all | Is it applied to the right interface AND direction? |
| Wrong traffic blocked | Check rule order — first match wins |
| VTY access denied | Using `access-class` (not `access-group`)? |

---

*[← Previous: OSPF](Lab08-OSPF-Single-Area.md) | [Next: NAT/PAT →](Lab10-NAT-PAT.md)*
