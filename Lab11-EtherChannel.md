# Lab 11: EtherChannel with LACP

**Level:** 🟡 Advanced | **Time:** 20 minutes

---

## What You'll Learn

- What EtherChannel is and why it's needed
- How to configure LACP EtherChannel
- How STP interacts with EtherChannel
- How to verify and troubleshoot

---

## Concepts

### What is EtherChannel?
EtherChannel bundles **multiple physical links** between switches into **one logical link**. Without it, STP would block redundant links to prevent loops — wasting bandwidth.

```
Without EtherChannel:              With EtherChannel:
SW1 ═══ active ═══ SW2            SW1 ══╦══╦══ SW2
SW1 ─── BLOCKED ── SW2                  ║  ║
SW1 ─── BLOCKED ── SW2            All 3 links active!
                                   Logical = 1 link
2 links wasted!                    3× bandwidth!
```

### LACP vs PAgP
| Protocol | Standard | Modes |
|----------|----------|-------|
| **LACP** | Open (IEEE 802.3ad) | active / passive |
| **PAgP** | Cisco proprietary | desirable / auto |

**Always use LACP** — it's the industry standard.

**Mode combinations:**
| Side A | Side B | Result |
|--------|--------|--------|
| active | active | ✅ Forms |
| active | passive | ✅ Forms |
| passive | passive | ❌ No negotiation |

---

## Topology

```
        SW1 ══════════ SW2
        Gi0/1 ─────── Gi0/1
        Gi0/2 ─────── Gi0/2
        Gi0/3 ─────── Gi0/3
        (Port-Channel 1)
```

---

## Step-by-Step Configuration

### Step 1: Configure SW1

```
SW1> enable
SW1# configure terminal

! Select the interfaces to bundle
SW1(config)# interface range GigabitEthernet0/1-3
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
```

That's it for the basic EtherChannel! Now configure the port-channel interface:

```
! Configure the logical port-channel
SW1(config)# interface Port-Channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
SW1(config-if)# exit

SW1(config)# end
SW1# copy running-config startup-config
```

### Step 2: Configure SW2

```
SW2> enable
SW2# configure terminal

SW2(config)# interface range GigabitEthernet0/1-3
SW2(config-if-range)# channel-group 1 mode active
SW2(config-if-range)# exit

SW2(config)# interface Port-Channel 1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20
SW2(config-if)# exit

SW2(config)# end
SW2# copy running-config startup-config
```

> ⚠️ **Critical rules for EtherChannel:**
> - All member ports must have the **same speed and duplex**
> - All member ports must be in the **same VLAN or trunk mode**
> - Configure settings on the **Port-Channel interface**, not individual ports
> - If settings don't match, the channel won't form

---

## Verification

### Check EtherChannel status:
```
SW1# show etherchannel summary
```

Expected:
```
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)       LACP        Gi0/1(P) Gi0/2(P) Gi0/3(P)
```

**Flags to know:**
- **S** = Layer 2 (switching)
- **U** = In use
- **P** = Bundled in port-channel ✅
- **D** = Down
- **s** = Suspended (config mismatch!)

### Check detailed info:
```
SW1# show etherchannel port-channel
SW1# show interfaces port-channel 1
SW1# show spanning-tree          ! Should show Po1 as one link, not 3
```

---

## Deep Dive: Load Balancing

EtherChannel distributes traffic across member links. The method varies:

```
SW1# show etherchannel load-balance
EtherChannel Load-Balancing Configuration:
        src-mac

! Change load-balance method:
SW1(config)# port-channel load-balance src-dst-ip
```

| Method | Distributes Based On |
|--------|---------------------|
| src-mac | Source MAC address |
| dst-mac | Destination MAC |
| src-dst-mac | Both MACs |
| src-ip | Source IP |
| dst-ip | Destination IP |
| src-dst-ip | Both IPs (best for most cases) |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Ports show (s) suspended | Speed/duplex mismatch, VLAN mismatch, or trunk mode mismatch between members |
| Channel not forming | Both sides need compatible modes (active/active or active/passive) |
| Ports in (I) standalone | `channel-group` not configured on other side |
| Trunk not working on channel | Configure trunk on Port-Channel interface, not member ports |

---

*[← Previous: NAT/PAT](Lab10-NAT-PAT.md) | [Next: STP →](Lab12-STP.md)*
