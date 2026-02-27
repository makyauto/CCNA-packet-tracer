# Lab 14: Port Security and Violation Modes

**Level:** 🟡 Advanced | **Time:** 20 minutes

---

## What You'll Learn

- Configure port security with MAC address limits
- Test all three violation modes (shutdown, restrict, protect)
- Configure sticky MAC learning
- Recover from err-disabled state

---

## Concepts

### What is Port Security?
Port security limits **how many MAC addresses** can be learned on a switch port. This prevents **MAC flooding attacks** (where an attacker floods the switch's MAC table, causing it to behave like a hub and broadcast all traffic).

### Violation Modes
| Mode | Drops Traffic? | Logs? | Shuts Port? |
|------|:-:|:-:|:-:|
| **Shutdown** (default) | ✅ | ✅ | ✅ err-disabled |
| **Restrict** | ✅ | ✅ | ❌ stays up |
| **Protect** | ✅ | ❌ | ❌ stays up |

---

## Topology

```
    [PC1]  [PC2]  [Attacker-PC]
      │      │        │
    Gi0/1  Gi0/2    Gi0/3
         [SW1]
```

---

## Step-by-Step Configuration

### Step 1: Configure Port Security on Gi0/1

```
SW1> enable
SW1# configure terminal

SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10

! Enable port security
SW1(config-if)# switchport port-security

! Allow only 1 MAC address (default)
SW1(config-if)# switchport port-security maximum 1

! Dynamically learn and remember the MAC
SW1(config-if)# switchport port-security mac-address sticky

! Shutdown violation mode (default, but let's be explicit)
SW1(config-if)# switchport port-security violation shutdown
SW1(config-if)# exit
```

### Step 2: Configure Gi0/2 with Restrict Mode

```
SW1(config)# interface GigabitEthernet0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation restrict
SW1(config-if)# exit
```

### Step 3: Configure Gi0/3 with Protect Mode

```
SW1(config)# interface GigabitEthernet0/3
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation protect
SW1(config-if)# exit

SW1(config)# end
SW1# copy running-config startup-config
```

---

## Step 4: Test — Trigger a Violation

1. Connect **PC1** to Gi0/1 and ping something (this learns PC1's MAC)
2. Now **disconnect PC1** and connect a **different PC** (Attacker-PC) to Gi0/1
3. Try to ping from the new PC

### What happens on each port:

**Gi0/1 (shutdown):** The port goes **err-disabled**. Link light turns orange/red. Nothing works.
```
SW1# show interfaces Gi0/1 status
Gi0/1    err-disabled   10        a-full  a-1000
```

**Gi0/2 (restrict):** The port stays up, but violating frames are **dropped and logged**. The original MAC still works.

**Gi0/3 (protect):** The port stays up, violating frames are **silently dropped**. No log entry.

---

## Step 5: Recover from err-disabled

### Manual Recovery:
```
SW1(config)# interface Gi0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

### Automatic Recovery:
```
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval 300
! Auto-recover after 300 seconds (5 minutes)
```

Check timer:
```
SW1# show errdisable recovery
```

---

## Verification

### Check port security on all ports:
```
SW1# show port-security
```

```
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
-----------  -------------  -----------  -----------------  ---------------
    Gi0/1           1            1               1          Shutdown
    Gi0/2           1            1               0          Restrict
    Gi0/3           1            1               0          Protect
```

### Check a specific port:
```
SW1# show port-security interface Gi0/1
```

```
Port Security              : Enabled
Port Status                : Secure-shutdown    ← err-disabled!
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : AABB.CCDD.EE02:10  ← The violating MAC!
Security Violation Count   : 1
```

### Check learned sticky MACs:
```
SW1# show port-security address
```

```
Secure Mac Address Table
-------------------------------------------------------------------
Vlan    Mac Address       Type          Ports     Remaining Age
----    -----------       ----          -----     -------------
  10    AABB.CCDD.EE01    SecureSticky  Gi0/1     -
```

### Check running config (sticky MACs saved):
```
SW1# show running-config interface Gi0/1
```

```
interface GigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky AABB.CCDD.EE01
                                             ↑ Automatically added!
```

---

## Deep Dive: Sticky vs Static

| Type | How Added | Survives Reboot? |
|------|-----------|:----------------:|
| **Dynamic** | Learned automatically | ❌ No |
| **Sticky** | Learned, then saved to running-config | ✅ If you `copy run start` |
| **Static** | Manually configured | ✅ Yes |

Static MAC example:
```
SW1(config-if)# switchport port-security mac-address AABB.CCDD.EE01
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `switchport port-security` rejected | Port must be in `access` mode first |
| Port goes err-disabled unexpectedly | Check MAC count — device may have multiple MACs (VM, IP phone) |
| Sticky MAC not saving | Run `copy running-config startup-config` |

---

*[← Previous: IPv6](Lab13-IPv6.md) | [Next: Multi-Area OSPF →](Lab15-Multi-Area-OSPF.md)*
