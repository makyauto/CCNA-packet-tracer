# Lab 12: STP — Root Bridge and PortFast

**Level:** 🟡 Advanced | **Time:** 25 minutes

---

## What You'll Learn

- How STP prevents Layer 2 loops
- How to control root bridge election
- How to configure PortFast and BPDU Guard
- How to verify STP operation

---

## Concepts

### Why STP?
Redundant links between switches create **Layer 2 loops**. A loop means broadcast frames circle forever, multiplying endlessly — this is called a **broadcast storm**. It crashes the network in seconds.

**STP (Spanning Tree Protocol)** prevents loops by logically blocking redundant links while keeping them available as backups if the primary link fails.

### Root Bridge
STP elects one switch as the **Root Bridge** — the center of the spanning tree. All traffic paths are calculated relative to the root. The switch with the **lowest Bridge ID** wins.

```
Bridge ID = Priority (default 32768) + System ID (VLAN number) + MAC address
```

**Lower priority wins.** If priority is tied, lowest MAC wins.

---

## Topology

```
           [SW1] ← We want this to be Root
          /      \
     Gi0/1      Gi0/2
        /          \
    [SW2]──Gi0/3──[SW3]
```

Three switches, three links — one link must be blocked to prevent a loop.

**Connections:**
- SW1 Gi0/1 → SW2 Gi0/1
- SW1 Gi0/2 → SW3 Gi0/1
- SW2 Gi0/2 → SW3 Gi0/2

Add one PC to each switch on Gi0/5 for testing.

---

## Step-by-Step Configuration

### Step 1: Check Current Root Bridge

On each switch:
```
SW1# show spanning-tree
```

Look for: `This bridge is the root` — whichever switch has the lowest MAC is currently root.

### Step 2: Make SW1 the Root Bridge

```
SW1(config)# spanning-tree vlan 1 root primary
```

This automatically sets SW1's priority to 24576 (or lower if needed to beat the current root).

**Or set priority manually:**
```
SW1(config)# spanning-tree vlan 1 priority 4096
! Must be a multiple of 4096: 0, 4096, 8192, 12288, ...
```

### Step 3: Make SW2 the Backup Root

```
SW2(config)# spanning-tree vlan 1 root secondary
! Sets priority to 28672
```

### Step 4: Configure PortFast on Access Ports

PortFast skips STP's Listening/Learning states (30-second delay) and goes straight to Forwarding. **Only use on ports connected to end devices!**

On all three switches, for the PC-connected ports:
```
SW1(config)# interface Gi0/5
SW1(config-if)# spanning-tree portfast
SW1(config-if)# spanning-tree bpduguard enable
SW1(config-if)# exit
```

Do the same on SW2 and SW3 Gi0/5.

| Command | Purpose |
|---------|---------|
| `spanning-tree portfast` | Skip 30-second STP delay — instant forwarding |
| `spanning-tree bpduguard enable` | If a BPDU arrives on this port, shut it down — protects against rogue switches |

> ⚠️ **Never enable PortFast on switch-to-switch links!** It can cause temporary loops during topology changes.

### Step 5: Enable PortFast Globally (Optional)

```
SW1(config)# spanning-tree portfast default
! Enables PortFast on ALL access ports automatically
! Trunk ports are excluded
```

---

## Verification

### Check STP Status:
```
SW1# show spanning-tree
```

Expected on SW1:
```
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    4097        ← 4096 + VLAN 1
             Address     AAAA.BBBB.CCCC
             This bridge is the root  ← SW1 is root!

  Bridge ID  Priority    4097
             Address     AAAA.BBBB.CCCC
```

### Check on Non-Root Switches:
```
SW2# show spanning-tree
```

Look for port roles:
```
Interface    Role Sts   Cost   Prio.Nbr Type
Gi0/1        Root FWD   4      128.1    P2p     ← Root Port (best path to root)
Gi0/2        Desg FWD   4      128.2    P2p     ← Designated Port
Gi0/5        Desg FWD   4      128.5    Edge    ← PortFast ("Edge")
```

```
SW3# show spanning-tree
```

One of SW3's ports should be **Altn BLK** (Alternate, Blocking) — this is the blocked redundant link.

### Quick Summary:
```
SW1# show spanning-tree summary
```

---

## Deep Dive: Port Roles

| Role | Where | State |
|------|-------|-------|
| **Root Port** | Non-root switches: best path toward root | Forwarding |
| **Designated Port** | Each segment's best port toward root | Forwarding |
| **Alternate Port** | Blocked redundant path | Blocking |

**Every non-root switch has exactly ONE root port.** The root bridge has NO root ports (it IS the root).

---

## Testing Failover

1. Note which link is blocked (check `show spanning-tree`)
2. **Shut down** the active link:
   ```
   SW2(config)# interface Gi0/1
   SW2(config-if)# shutdown
   ```
3. Watch STP reconverge — the blocked port should transition to Forwarding
4. Verify with `show spanning-tree`
5. Bring the link back up: `no shutdown`

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Wrong switch is root | Set priority lower on desired root: `spanning-tree vlan 1 priority 4096` |
| Port stuck in Blocking | Normal STP behavior for redundant links. If it's an access port, add `portfast` |
| PC takes 30 seconds to connect | Missing PortFast on the access port |
| Port goes err-disabled | BPDU Guard triggered — a switch was plugged into a PortFast port |

---

*[← Previous: EtherChannel](Lab11-EtherChannel.md) | [Next: IPv6 →](Lab13-IPv6.md)*
