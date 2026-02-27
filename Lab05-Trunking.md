# Lab 05: Trunk Links Between Switches

**Level:** 🟢 Beginner | **Time:** 20 minutes

---

## What You'll Learn

- What trunking is and why it's needed
- How to configure trunk links between switches
- How 802.1Q tagging works
- How to restrict VLANs on a trunk

---

## Concepts for Beginners

### What is a Trunk?
When you have the **same VLAN on two different switches**, you need a way to carry that VLAN traffic between them. A **trunk link** carries traffic for **multiple VLANs** over a single cable.

### How Does 802.1Q Work?
When a frame crosses a trunk, the switch inserts a **4-byte tag** into the frame header that includes the VLAN ID. The receiving switch reads the tag, knows which VLAN the frame belongs to, and forwards it accordingly.

### What is the Native VLAN?
Frames on the **native VLAN** cross the trunk **without a tag** (untagged). By default, the native VLAN is VLAN 1. Both sides of a trunk must agree on the native VLAN, or strange things happen.

---

## Topology

```
      [SW1]                              [SW2]
   Gi0/1  Gi0/2  ===Gi0/5 TRUNK Gi0/5===  Gi0/1  Gi0/2
    │      │                                │      │
  [PC1]  [PC2]                            [PC3]  [PC4]
  V10    V20                              V10    V20
```

| PC | Switch | Port | VLAN | IP Address |
|----|--------|------|------|-----------|
| PC1 | SW1 | Gi0/1 | 10 | 192.168.10.10 |
| PC2 | SW1 | Gi0/2 | 20 | 192.168.20.10 |
| PC3 | SW2 | Gi0/1 | 10 | 192.168.10.20 |
| PC4 | SW2 | Gi0/2 | 20 | 192.168.20.20 |

---

## Step-by-Step Configuration

### Step 1: Configure SW1

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1

! Create VLANs
SW1(config)# vlan 10
SW1(config-vlan)# name SALES
SW1(config-vlan)# exit
SW1(config)# vlan 20
SW1(config-vlan)# name ENGINEERING
SW1(config-vlan)# exit

! Assign access ports
SW1(config)# interface Gi0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# exit

SW1(config)# interface Gi0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config-if)# exit

! Configure trunk port
SW1(config)# interface Gi0/5
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 999
SW1(config-if)# switchport trunk allowed vlan 10,20
SW1(config-if)# switchport nonegotiate
SW1(config-if)# exit

SW1(config)# end
SW1# copy running-config startup-config
```

### Step 2: Configure SW2 (Same Pattern)

```
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW2

! Create VLANs (must exist on BOTH switches)
SW2(config)# vlan 10
SW2(config-vlan)# name SALES
SW2(config-vlan)# exit
SW2(config)# vlan 20
SW2(config-vlan)# name ENGINEERING
SW2(config-vlan)# exit

! Assign access ports
SW2(config)# interface Gi0/1
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 10
SW2(config-if)# exit

SW2(config)# interface Gi0/2
SW2(config-if)# switchport mode access
SW2(config-if)# switchport access vlan 20
SW2(config-if)# exit

! Configure trunk port (MUST match SW1!)
SW2(config)# interface Gi0/5
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk native vlan 999
SW2(config-if)# switchport trunk allowed vlan 10,20
SW2(config-if)# switchport nonegotiate
SW2(config-if)# exit

SW2(config)# end
SW2# copy running-config startup-config
```

### Step 3: Configure PCs

Set IPs via Desktop → IP Configuration (no gateway needed yet):
- PC1: 192.168.10.10 / 255.255.255.0
- PC2: 192.168.20.10 / 255.255.255.0
- PC3: 192.168.10.20 / 255.255.255.0
- PC4: 192.168.20.20 / 255.255.255.0

---

## Trunk Command Breakdown

| Command | Why |
|---------|-----|
| `switchport mode trunk` | Forces the port to be a trunk (don't negotiate) |
| `switchport trunk native vlan 999` | Changes native VLAN from 1 to 999 (security — prevents VLAN hopping) |
| `switchport trunk allowed vlan 10,20` | Only carries VLANs 10 and 20 (blocks everything else) |
| `switchport nonegotiate` | Disables DTP (Dynamic Trunking Protocol) — security best practice |

> 💡 **Always change the native VLAN** from 1 and **always disable DTP** in production. These are security best practices that prevent VLAN hopping attacks.

---

## Verification

### Check trunk status:
```
SW1# show interfaces trunk
```

Expected output:
```
Port        Mode         Encapsulation  Status        Native vlan
Gi0/5       on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gi0/5       10,20

Port        Vlans allowed and active in management domain
Gi0/5       10,20
```

### Check VLANs:
```
SW1# show vlan brief
```

> 💡 **Trunk ports do NOT appear in `show vlan brief`!** They only appear in `show interfaces trunk`. This confuses many beginners.

---

## Testing

### Same VLAN across switches (should work ✅):
From PC1: `ping 192.168.10.20` → PC3 (both VLAN 10)
From PC2: `ping 192.168.20.20` → PC4 (both VLAN 20)

### Different VLANs (should fail ❌):
From PC1: `ping 192.168.20.10` → PC2 (VLAN 10 to VLAN 20)

The trunk carries both VLANs, but inter-VLAN traffic still requires a router.

---

## Deep Dive: What is DTP?

**Dynamic Trunking Protocol** lets switches automatically negotiate trunk links. Sounds convenient, but it's a **security risk** — an attacker could plug in a device that negotiates a trunk and gain access to all VLANs.

| DTP Mode | Behavior |
|----------|----------|
| `dynamic auto` (default) | Will become trunk if other side asks |
| `dynamic desirable` | Actively tries to form trunk |
| `trunk` | Forces trunk |
| `access` | Forces access |
| `nonegotiate` | Disables DTP entirely |

**Best practice:** Set `switchport mode trunk` + `switchport nonegotiate` on trunk ports, and `switchport mode access` on access ports. Never leave ports on `dynamic auto`.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Trunk shows "not-trunking" | Both sides must be `switchport mode trunk` |
| Native VLAN mismatch warning | Both trunk ends must have the same native VLAN |
| VLAN traffic not crossing trunk | Check `allowed vlan` list — is the VLAN listed? |
| VLAN exists on SW1 but not SW2 | VLANs must be created on BOTH switches |

---

*[← Previous: VLANs](Lab04-VLANs.md) | [Next: DHCP →](Lab06-DHCP.md)*
