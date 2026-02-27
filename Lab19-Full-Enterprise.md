# Lab 19: Full Enterprise Network

**Level:** 🔴 Expert | **Time:** 60 minutes

---

## What You'll Learn

- Build a complete enterprise network combining every skill from Labs 1-18
- Configure VLANs, trunking, Router-on-a-Stick, OSPF, DHCP, NAT, ACLs, HSRP, and port security
- Systematic approach to multi-technology design

---

## Topology

```
                      ┌──── [ISP] ────┐
                      │   8.8.8.0/24  │
                    Gi0/1           Gi0/1
                 203.0.113.0/30   203.0.113.4/30
                    Gi0/2           Gi0/2
                    [R1]            [R2]
                 Active HSRP    Standby HSRP
                    Gi0/0           Gi0/0
                  .2    Virtual: .1    .3
                    │               │
              ┌─────┴───────────────┴─────┐
              │         [DSW1]            │
              │    Distribution Switch     │
              │  Trunk: VLAN 10,20,30     │
              ├───────────┬───────────────┤
            Gi0/1       Gi0/2           Gi0/3
            [ASW1]      [ASW2]          [ASW3]
           VLAN 10     VLAN 20         VLAN 30
           Sales       Engineering     Management
            │  │         │  │            │
          [PC1][PC2]  [PC3][PC4]     [Admin PC]
```

---

## IP Addressing Plan

| VLAN | Network | Gateway (Virtual) | DHCP Range |
|------|---------|-------------------|------------|
| 10 - Sales | 192.168.10.0/24 | 192.168.10.1 | .50-.200 |
| 20 - Engineering | 192.168.20.0/24 | 192.168.20.1 | .50-.200 |
| 30 - Management | 192.168.30.0/24 | 192.168.30.1 | .50-.100 |

| Link | Network |
|------|---------|
| R1-ISP | 203.0.113.0/30 (R1=.1, ISP=.2) |
| R2-ISP | 203.0.113.4/30 (R2=.5, ISP=.6) |
| R1 Public NAT | 203.0.113.1 |

---

## Phase 1: VLANs and Trunking

### On ALL Switches (DSW1, ASW1, ASW2, ASW3):

```
vlan 10
 name SALES
vlan 20
 name ENGINEERING
vlan 30
 name MANAGEMENT
```

### DSW1 Trunks (to each access switch):

```
DSW1(config)# interface range Gi0/1-3
DSW1(config-if-range)# switchport mode trunk
DSW1(config-if-range)# switchport trunk allowed vlan 10,20,30
DSW1(config-if-range)# switchport nonegotiate
DSW1(config-if-range)# exit

! Trunks to R1 and R2
DSW1(config)# interface range Gi0/4-5
DSW1(config-if-range)# switchport mode trunk
DSW1(config-if-range)# switchport trunk allowed vlan 10,20,30
DSW1(config-if-range)# switchport nonegotiate
DSW1(config-if-range)# exit
```

### Access Switch Port Assignments (ASW1 example):

```
ASW1(config)# interface range Gi0/1-10
ASW1(config-if-range)# switchport mode access
ASW1(config-if-range)# switchport access vlan 10
ASW1(config-if-range)# spanning-tree portfast
ASW1(config-if-range)# spanning-tree bpduguard enable
ASW1(config-if-range)# exit
```

Repeat for ASW2 (VLAN 20) and ASW3 (VLAN 30).

---

## Phase 2: Router-on-a-Stick + HSRP (R1 and R2)

### R1 (HSRP Active):

```
R1(config)# interface Gi0/0
R1(config-if)# no shutdown

R1(config)# interface Gi0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.2 255.255.255.0
R1(config-subif)# standby 10 ip 192.168.10.1
R1(config-subif)# standby 10 priority 110
R1(config-subif)# standby 10 preempt

R1(config)# interface Gi0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.2 255.255.255.0
R1(config-subif)# standby 20 ip 192.168.20.1
R1(config-subif)# standby 20 priority 110
R1(config-subif)# standby 20 preempt

R1(config)# interface Gi0/0.30
R1(config-subif)# encapsulation dot1Q 30
R1(config-subif)# ip address 192.168.30.2 255.255.255.0
R1(config-subif)# standby 30 ip 192.168.30.1
R1(config-subif)# standby 30 priority 110
R1(config-subif)# standby 30 preempt
```

### R2 (HSRP Standby):

```
R2(config)# interface Gi0/0
R2(config-if)# no shutdown

R2(config)# interface Gi0/0.10
R2(config-subif)# encapsulation dot1Q 10
R2(config-subif)# ip address 192.168.10.3 255.255.255.0
R2(config-subif)# standby 10 ip 192.168.10.1
R2(config-subif)# standby 10 priority 100
R2(config-subif)# standby 10 preempt

R2(config)# interface Gi0/0.20
R2(config-subif)# encapsulation dot1Q 20
R2(config-subif)# ip address 192.168.20.3 255.255.255.0
R2(config-subif)# standby 20 ip 192.168.20.1
R2(config-subif)# standby 20 priority 100
R2(config-subif)# standby 20 preempt

R2(config)# interface Gi0/0.30
R2(config-subif)# encapsulation dot1Q 30
R2(config-subif)# ip address 192.168.30.3 255.255.255.0
R2(config-subif)# standby 30 ip 192.168.30.1
R2(config-subif)# standby 30 priority 100
R2(config-subif)# standby 30 preempt
```

---

## Phase 3: OSPF Between R1, R2, and ISP

### R1:

```
R1(config)# interface Gi0/2
R1(config-if)# ip address 203.0.113.1 255.255.255.252
R1(config-if)# no shutdown

R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface Gi0/2

R1(config)# interface Gi0/0.10
R1(config-subif)# ip ospf 1 area 0
R1(config)# interface Gi0/0.20
R1(config-subif)# ip ospf 1 area 0
R1(config)# interface Gi0/0.30
R1(config-subif)# ip ospf 1 area 0
R1(config)# interface Gi0/2
R1(config-if)# ip ospf 1 area 0
```

### R2 (similar, with router-id 2.2.2.2).

---

## Phase 4: DHCP on R1

```
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.49
R1(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.49
R1(config)# ip dhcp excluded-address 192.168.30.1 192.168.30.49

R1(config)# ip dhcp pool SALES
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 8.8.8.8

R1(config)# ip dhcp pool ENGINEERING
R1(dhcp-config)# network 192.168.20.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.20.1
R1(dhcp-config)# dns-server 8.8.8.8

R1(config)# ip dhcp pool MANAGEMENT
R1(dhcp-config)# network 192.168.30.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.30.1
R1(dhcp-config)# dns-server 8.8.8.8
```

---

## Phase 5: NAT on R1

```
R1(config)# access-list 1 permit 192.168.10.0 0.0.0.255
R1(config)# access-list 1 permit 192.168.20.0 0.0.0.255
R1(config)# access-list 1 permit 192.168.30.0 0.0.0.255

R1(config)# ip nat inside source list 1 interface Gi0/2 overload

R1(config)# interface Gi0/0.10
R1(config-subif)# ip nat inside
R1(config)# interface Gi0/0.20
R1(config-subif)# ip nat inside
R1(config)# interface Gi0/0.30
R1(config-subif)# ip nat inside
R1(config)# interface Gi0/2
R1(config-if)# ip nat outside
```

---

## Phase 6: ACL — Block Engineering from Management

```
R1(config)# ip access-list extended PROTECT_MGMT
R1(config-ext-nacl)# deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit

R1(config)# interface Gi0/0.20
R1(config-subif)# ip access-group PROTECT_MGMT in
```

---

## Phase 7: Port Security on Access Switches

```
! On every access switch, for user-facing ports:
ASW1(config)# interface range Gi0/1-10
ASW1(config-if-range)# switchport port-security
ASW1(config-if-range)# switchport port-security maximum 2
ASW1(config-if-range)# switchport port-security mac-address sticky
ASW1(config-if-range)# switchport port-security violation restrict
```

---

## Verification Checklist

| Check | Command | Expected |
|-------|---------|----------|
| VLANs | `show vlan brief` | VLANs 10, 20, 30 present |
| Trunks | `show interfaces trunk` | Correct allowed VLANs |
| HSRP | `show standby brief` | R1 Active, R2 Standby |
| OSPF | `show ip ospf neighbor` | Neighbors on both routers |
| DHCP | `show ip dhcp binding` | PCs received addresses |
| NAT | `show ip nat translations` | Translations after pinging ISP |
| ACL | `show access-lists` | Match counts after testing |
| Port Security | `show port-security` | Sticky MACs learned |

---

## Testing

1. All PCs get DHCP addresses ✅
2. PCs in same VLAN can ping each other ✅
3. PCs in different VLANs can ping each other ✅ (except Engineering → Management ❌)
4. All PCs can ping ISP/internet ✅ (NAT)
5. Shutdown R1's uplink → R2 takes over via HSRP ✅
6. Plug unknown device into port-secured port → violation triggered ✅

---

*[← Previous: GRE VPN](Lab18-GRE-VPN.md) | [Next: Troubleshooting Challenge →](Lab20-Troubleshooting.md)*
