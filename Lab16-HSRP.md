# Lab 16: HSRP Gateway Redundancy

**Level:** 🔴 Expert | **Time:** 25 minutes

---

## What You'll Learn

- Configure HSRP so two routers share one virtual gateway IP
- Set priority and preemption
- Configure interface tracking for automatic failover
- Test failover behavior

---

## Concepts

### The Problem
PCs have ONE default gateway. If that router dies, all PCs lose connectivity — even if a backup router sits right next to it.

### The Solution: HSRP
**Hot Standby Router Protocol** creates a **virtual IP and MAC** shared between two routers. PCs point to the virtual IP as their gateway. One router is **Active** (forwards traffic), the other is **Standby** (waits). If Active fails, Standby takes over instantly.

---

## Topology

```
                [Internet / ISP]
                    │
               Gi0/1 (uplinks)
         ┌─────[R1]────────[R2]─────┐
         │   .2 (Active)  .3 (Standby) │
         │   Priority 110  Priority 100 │
         │     Virtual IP: .1           │
         │          Gi0/0               │
         └──────────┬───────────────────┘
                  [SW1]
                 /     \
              [PC1]   [PC2]
           Gateway: 192.168.1.1 (virtual)
```

| Device | Interface | IP Address | Role |
|--------|-----------|-----------|------|
| R1 | Gi0/0 | 192.168.1.2/24 | HSRP Active |
| R2 | Gi0/0 | 192.168.1.3/24 | HSRP Standby |
| Virtual | — | 192.168.1.1 | Gateway for PCs |
| R1 | Gi0/1 | 10.0.0.1/30 | Uplink |
| R2 | Gi0/1 | 10.0.0.5/30 | Uplink |

---

## Step-by-Step Configuration

### Step 1: Configure R1 (Active)

```
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.2 255.255.255.0
R1(config-if)# no shutdown

! HSRP Configuration
R1(config-if)# standby 1 ip 192.168.1.1
R1(config-if)# standby 1 priority 110
R1(config-if)# standby 1 preempt
R1(config-if)# exit

R1(config)# interface GigabitEthernet0/1
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# no shutdown
R1(config-if)# exit
```

| Command | Purpose |
|---------|---------|
| `standby 1 ip 192.168.1.1` | Virtual IP for HSRP group 1 |
| `standby 1 priority 110` | Higher than default (100) → becomes Active |
| `standby 1 preempt` | If R1 recovers after failure, it takes Active back |

### Step 2: Configure R2 (Standby)

```
R2(config)# interface GigabitEthernet0/0
R2(config-if)# ip address 192.168.1.3 255.255.255.0
R2(config-if)# no shutdown

R2(config-if)# standby 1 ip 192.168.1.1
R2(config-if)# standby 1 priority 100
R2(config-if)# standby 1 preempt
R2(config-if)# exit

R2(config)# interface GigabitEthernet0/1
R2(config-if)# ip address 10.0.0.5 255.255.255.252
R2(config-if)# no shutdown
R2(config-if)# exit
```

### Step 3: Configure PCs

Both PCs:
- Default Gateway: **192.168.1.1** (the virtual IP — NOT .2 or .3!)

---

## Step 4: Interface Tracking

What if R1's **uplink** (Gi0/1) fails but its LAN (Gi0/0) is still up? R1 stays Active but can't actually route traffic!

**Solution:** Track the uplink. If it goes down, decrease R1's HSRP priority so R2 takes over.

```
R1(config)# track 1 interface GigabitEthernet0/1 line-protocol

R1(config)# interface Gi0/0
R1(config-if)# standby 1 track 1 decrement 20
R1(config-if)# exit
```

**How it works:**
- R1 priority = 110 (Active)
- If Gi0/1 goes down → priority drops by 20 → becomes 90
- R2 priority = 100 → now higher → R2 becomes Active!
- When R1's uplink recovers → priority goes back to 110 → R1 preempts and becomes Active again

---

## Verification

```
R1# show standby
```

```
GigabitEthernet0/0 - Group 1
  State is Active
  Virtual IP address is 192.168.1.1
  Active virtual MAC address is 0000.0c07.ac01
  Local virtual MAC address is 0000.0c07.ac01 (v1 default)
  Hello time 3 sec, hold time 10 sec
  Preemption enabled
  Active router is local
  Standby router is 192.168.1.3, priority 100
  Priority 110 (configured 110)
    Track object 1 state Up decrement 20
```

```
R1# show standby brief
```

```
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gi0/0       1    110 P Active   local           192.168.1.3     192.168.1.1
```

---

## Testing Failover

### Test 1: Normal Operation
From PC1: `ping 10.0.0.1` (through R1) → ✅

### Test 2: Simulate Failure
```
R1(config)# interface Gi0/1
R1(config-if)# shutdown
```

Wait a few seconds. Check R2:
```
R2# show standby brief
```

R2 should now be **Active**! PC1 continues to work via R2 — no gateway change needed.

### Test 3: Recover
```
R1(config)# interface Gi0/1
R1(config-if)# no shutdown
```

With preemption, R1 takes Active back within a few seconds.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Both routers show Active | Different HSRP group numbers? Different virtual IPs? |
| Failover doesn't happen | Is the standby router actually configured? Check `show standby` |
| R1 doesn't preempt back | Missing `standby 1 preempt` on R1 |
| PCs lose connectivity during failover | Normal for 1-2 pings — HSRP failover takes ~10 seconds (3× hello) |

---

*[← Previous: Multi-Area OSPF](Lab15-Multi-Area-OSPF.md) | [Next: DHCP Snooping & DAI →](Lab17-DHCP-Snooping-DAI.md)*
