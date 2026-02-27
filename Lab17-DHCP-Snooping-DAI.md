# Lab 17: DHCP Snooping and Dynamic ARP Inspection

**Level:** 🔴 Expert | **Time:** 30 minutes

---

## What You'll Learn

- Configure DHCP Snooping to prevent rogue DHCP servers
- Configure Dynamic ARP Inspection (DAI) to prevent ARP spoofing
- Understand trusted vs untrusted ports
- Verify the DHCP snooping binding table

---

## Concepts

### DHCP Snooping
An attacker can plug in a rogue DHCP server that hands out a fake gateway, redirecting all traffic through the attacker (man-in-the-middle). **DHCP Snooping** marks ports as **trusted** (where legitimate DHCP servers are) or **untrusted** (all other ports). Untrusted ports that send DHCP server responses (Offer/Ack) get blocked.

### Dynamic ARP Inspection (DAI)
ARP spoofing lets an attacker associate their MAC with someone else's IP. **DAI** validates ARP packets against the DHCP snooping binding table — if the IP-to-MAC mapping doesn't match, the ARP packet is dropped.

```
DHCP Snooping → builds IP-to-MAC binding table
DAI → uses that table to validate ARP packets
```

---

## Topology

```
  [Legit DHCP Server]   [Rogue DHCP]   [PC1]   [PC2]
        │                    │            │       │
      Gi0/1 (trusted)     Gi0/2        Gi0/3   Gi0/4
                    [SW1]
                      │ Gi0/5 (trunk, trusted)
                    [R1] (upstream)
```

---

## Step-by-Step Configuration

### Step 1: Enable DHCP Snooping

```
SW1> enable
SW1# configure terminal

! Enable DHCP Snooping globally
SW1(config)# ip dhcp snooping

! Enable for specific VLANs
SW1(config)# ip dhcp snooping vlan 10

! Disable Option 82 insertion (Packet Tracer may require this)
SW1(config)# no ip dhcp snooping information option
```

### Step 2: Set Trusted Ports

Only the port connected to the **legitimate DHCP server** (and uplinks) should be trusted:

```
! Trust the legitimate DHCP server port
SW1(config)# interface GigabitEthernet0/1
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# exit

! Trust the uplink trunk
SW1(config)# interface GigabitEthernet0/5
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# exit

! All other ports are UNTRUSTED by default — no config needed
! Gi0/2 (rogue DHCP) = untrusted → DHCP server messages will be DROPPED
! Gi0/3, Gi0/4 (PCs) = untrusted → can only send DHCP client messages
```

### Step 3: Rate Limiting (Optional but Recommended)

Prevent DHCP starvation attacks on untrusted ports:

```
SW1(config)# interface range Gi0/2-4
SW1(config-if-range)# ip dhcp snooping limit rate 10
! Max 10 DHCP packets per second — blocks flood attacks
SW1(config-if-range)# exit
```

### Step 4: Enable DAI

```
! Enable DAI for VLAN 10
SW1(config)# ip arp inspection vlan 10

! Trust the uplink (router port) — doesn't go through DHCP snooping
SW1(config)# interface GigabitEthernet0/5
SW1(config-if)# ip arp inspection trust
SW1(config-if)# exit

! All access ports are untrusted by default — ARP will be validated
```

### Step 5: Save

```
SW1(config)# end
SW1# copy running-config startup-config
```

---

## Testing

### Test DHCP Snooping:

1. Set PC1 and PC2 to DHCP
2. **Legitimate server** (Gi0/1, trusted) → PC1 gets an IP ✅
3. **Rogue server** (Gi0/2, untrusted) → DHCP Offers are **dropped** ❌

### Test DAI:

After PC1 gets a DHCP lease, the binding table has PC1's IP-MAC mapping. If an attacker on Gi0/2 sends a spoofed ARP reply claiming to be PC1's IP, DAI **drops it**.

---

## Verification

### DHCP Snooping Binding Table:
```
SW1# show ip dhcp snooping binding
```

```
MacAddress          IpAddress       Lease(sec)  Type           VLAN  Interface
------------------  --------------- ----------  -------------- ----  ----------
AA:BB:CC:DD:EE:01   192.168.10.11   86400       dhcp-snooping  10    Gi0/3
AA:BB:CC:DD:EE:02   192.168.10.12   86400       dhcp-snooping  10    Gi0/4
```

### DHCP Snooping Status:
```
SW1# show ip dhcp snooping
```

```
DHCP Snooping is enabled
DHCP Snooping is configured on following VLANs: 10
Insertion of option 82 is disabled

Interface        Trusted    Rate limit
-----------      -------    ----------
GigabitEthernet0/1  yes        unlimited
GigabitEthernet0/5  yes        unlimited
GigabitEthernet0/2  no         10
GigabitEthernet0/3  no         10
GigabitEthernet0/4  no         10
```

### DAI Status:
```
SW1# show ip arp inspection vlan 10
SW1# show ip arp inspection statistics vlan 10
```

---

## Deep Dive: How DAI Validates

DAI checks ARP packets against the snooping binding table:

| ARP Packet Says | Binding Table Says | Result |
|----------------|--------------------|--------|
| IP: 192.168.10.11, MAC: AA:BB | IP: 192.168.10.11, MAC: AA:BB | ✅ Match — forwarded |
| IP: 192.168.10.11, MAC: **FF:FF** | IP: 192.168.10.11, MAC: AA:BB | ❌ Mismatch — **dropped** |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| No PCs getting DHCP | Is DHCP server port trusted? Is `no ip dhcp snooping information option` set? |
| Binding table empty | PCs need to get DHCP leases AFTER snooping is enabled |
| DAI dropping legitimate traffic | Static IPs won't have binding entries — add ARP ACL or trust the port |
| Port goes err-disabled | Rate limit exceeded — `errdisable recovery cause dhcp-rate-limit` |

---

*[← Previous: HSRP](Lab16-HSRP.md) | [Next: GRE VPN →](Lab18-GRE-VPN.md)*
