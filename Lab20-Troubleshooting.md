# Lab 20: Troubleshooting Challenge

**Level:** 🔴 Expert | **Time:** 45 minutes

---

## Overview

This lab contains a **pre-built network with 10 intentional errors**. Your job is to find and fix them all — just like the CCNA exam troubleshooting scenarios.

**No step-by-step instructions here.** Use your skills from Labs 1-19.

---

## Topology

```
  [PC1: VLAN 10]    [PC2: VLAN 20]    [Server: VLAN 30]
  DHCP              DHCP               192.168.30.10
      │                 │                    │
    Gi0/1             Gi0/2                Gi0/3
                  [SW1]
               Gi0/5 (trunk)
                   │
               Gi0/0 (subinterfaces)
                [R1]
               Gi0/1
            203.0.113.1/30
                   │
               Gi0/0
            203.0.113.2/30
                [ISP]
               Gi0/1
             8.8.8.1/24
                   │
              [ExtServer: 8.8.8.8]
```

---

## What Should Work (When All Errors Are Fixed)

1. ✅ PC1 and PC2 get DHCP addresses
2. ✅ PC1 (VLAN 10) can ping PC2 (VLAN 20)
3. ✅ PC1 can ping Server (VLAN 30)
4. ✅ PC1 can ping 8.8.8.8 (internet via NAT)
5. ✅ SSH from PC1 to R1 works
6. ✅ OSPF neighbor between R1 and ISP is FULL

---

## The Broken Configuration (Load This)

Build the topology above, then apply these **intentionally broken** configs:

### SW1 Configuration (Has 3 Errors)

```
hostname SW1

vlan 10
 name SALES
vlan 20
 name ENGINEERING
! ERROR: VLAN 30 not created

interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10

interface GigabitEthernet0/2
 switchport mode access
 switchport access vlan 20

interface GigabitEthernet0/3
 switchport mode access
 switchport access vlan 30

interface GigabitEthernet0/5
 switchport mode trunk
 switchport trunk allowed vlan 10,20
! ERROR: VLAN 30 not in allowed list
```

### R1 Configuration (Has 7 Errors)

```
hostname R1

interface GigabitEthernet0/0
 no ip address
 ! no shutdown is present

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 200
 ! ERROR: Wrong VLAN tag — should be 20
 ip address 192.168.20.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0

interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 no shutdown

ip dhcp pool SALES
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8

ip dhcp pool ENGINEERING
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.254
 ! ERROR: Wrong gateway — should be .1
 dns-server 8.8.8.8

! ERROR: No DHCP excluded addresses

! ERROR: ip nat inside missing from subinterfaces
! ERROR: No NAT overload rule

access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 permit 192.168.30.0 0.0.0.255

router ospf 1
 router-id 1.1.1.1

interface GigabitEthernet0/1
 ip ospf 1 area 1
 ! ERROR: Should be area 0 to match ISP

! ERROR: No SSH configuration (but SSH access should work)

ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

---

## Your Mission

Find and fix all 10 errors. Use these tools:

```
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
show ip ospf neighbor
show ip dhcp binding
show ip nat translations
show access-lists
show running-config
```

---

## Error Checklist

Use this to track your progress. Try to find them all before looking at the answers.

| # | Category | Found? | Fixed? |
|---|----------|:------:|:------:|
| 1 | Switch - VLAN | ☐ | ☐ |
| 2 | Switch - Trunk | ☐ | ☐ |
| 3 | Router - Encapsulation | ☐ | ☐ |
| 4 | Router - DHCP gateway | ☐ | ☐ |
| 5 | Router - DHCP excluded | ☐ | ☐ |
| 6 | Router - NAT inside | ☐ | ☐ |
| 7 | Router - NAT overload | ☐ | ☐ |
| 8 | Router - OSPF area | ☐ | ☐ |
| 9 | Router - SSH config | ☐ | ☐ |
| 10 | Switch - VLAN 30 trunk | ☐ | ☐ |

---

## Hints (Read Only If Stuck)

<details>
<summary>Hint 1: PC2 not getting DHCP</summary>
Check the VLAN tag on R1's Gi0/0.20 subinterface. Does it match the actual VLAN number?
</details>

<details>
<summary>Hint 2: Server unreachable</summary>
Does VLAN 30 exist on the switch? Is it allowed on the trunk?
</details>

<details>
<summary>Hint 3: Can't reach internet</summary>
NAT requires `ip nat inside` on LAN interfaces AND a NAT overload rule. Check both.
</details>

<details>
<summary>Hint 4: OSPF not forming</summary>
Both routers must be in the same area on their shared link.
</details>

---

## Solutions

<details>
<summary>Click to reveal all 10 fixes</summary>

### Fix 1: Create VLAN 30 on SW1
```
SW1(config)# vlan 30
SW1(config-vlan)# name MANAGEMENT
```

### Fix 2: Allow VLAN 30 on trunk
```
SW1(config)# interface Gi0/5
SW1(config-if)# switchport trunk allowed vlan 10,20,30
```

### Fix 3: Correct VLAN tag on subinterface
```
R1(config)# no interface Gi0/0.20
R1(config)# interface Gi0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
```

### Fix 4: Correct DHCP gateway
```
R1(config)# ip dhcp pool ENGINEERING
R1(dhcp-config)# default-router 192.168.20.1
```

### Fix 5: Add DHCP exclusions
```
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
R1(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.10
R1(config)# ip dhcp excluded-address 192.168.30.1 192.168.30.10
```

### Fix 6: Add NAT inside to subinterfaces
```
R1(config)# interface Gi0/0.10
R1(config-subif)# ip nat inside
R1(config)# interface Gi0/0.20
R1(config-subif)# ip nat inside
R1(config)# interface Gi0/0.30
R1(config-subif)# ip nat inside
```

### Fix 7: Add NAT overload rule
```
R1(config)# ip nat inside source list 1 interface Gi0/1 overload
```

### Fix 8: Fix OSPF area
```
R1(config)# interface Gi0/1
R1(config-if)# no ip ospf 1 area 1
R1(config-if)# ip ospf 1 area 0
```

### Fix 9: Configure SSH
```
R1(config)# ip domain-name lab.local
R1(config)# crypto key generate rsa modulus 2048
R1(config)# username admin privilege 15 secret cisco123
R1(config)# line vty 0 4
R1(config-line)# transport input ssh
R1(config-line)# login local
```

### Fix 10: Already covered in Fix 2 (VLAN 30 on trunk)
Note: Errors 2 and 10 are related — VLAN 30 needs to both exist AND be allowed on the trunk.

</details>

---

## After Fixing Everything

Run through the full verification:

1. `show ip dhcp binding` — PC1 and PC2 have addresses
2. Ping from PC1 to PC2 (inter-VLAN) ✅
3. Ping from PC1 to Server ✅
4. Ping from PC1 to 8.8.8.8 ✅
5. `show ip nat translations` — NAT entries visible
6. `show ip ospf neighbor` — FULL state with ISP
7. SSH from PC1 to R1: `ssh -l admin 192.168.10.1` ✅

**If all 7 checks pass — you've mastered CCNA networking! 🎓**

---

*[← Previous: Full Enterprise](Lab19-Full-Enterprise.md) | [Back to README →](README.md)*
