# Lab 02: Router Basics — Hostname, Passwords, SSH

**Level:** 🟢 Beginner | **Time:** 20 minutes

---

## What You'll Learn

- Navigate Cisco IOS modes (User, Privileged, Global Config)
- Set hostname, passwords, and banners
- Configure SSH for secure remote access
- Save your configuration

---

## Concepts for Beginners

### What is a Router?
A router connects **different networks** together. While a switch connects devices on the same LAN, a router decides how to forward packets between separate networks (like your home network and the internet). Every router has a **routing table** that tells it where to send packets.

### Cisco IOS Modes
Cisco devices have different "levels" of access:

```
Router>                     ← User EXEC mode (limited — can only view)
Router#                     ← Privileged EXEC mode (full view + some actions)
Router(config)#             ← Global Configuration mode (make changes)
Router(config-if)#          ← Interface Configuration mode
Router(config-line)#        ← Line Configuration mode (console/VTY)
```

| To Get Here | Type This |
|------------|-----------|
| User → Privileged | `enable` |
| Privileged → Global Config | `configure terminal` |
| Go back one level | `exit` |
| Go back to Privileged from anywhere | `end` or Ctrl+Z |

### What is SSH?
**Secure Shell (SSH)** lets you manage a router remotely over the network — with encryption. **Telnet** does the same thing but sends everything (including passwords!) in plain text. **Always use SSH, never Telnet** in production.

---

## Topology

```
    [PC1] ─── Gi0/1 [Switch1] Gi0/0 ─── [Router1] 
  192.168.1.10                         192.168.1.1
```

**Devices needed:**
- 1× Router (1941 or 4321)
- 1× Switch (2960)
- 1× PC

**Cables:**
- PC1 to Switch: Copper Straight-Through
- Switch to Router: Copper Straight-Through (Switch Gi0/1 → Router Gi0/0)

---

## Step-by-Step Configuration

### Step 1: Access the Router CLI

1. Click on **Router1**
2. Go to the **CLI** tab
3. Press **Enter** to get to the `Router>` prompt

### Step 2: Enter Privileged EXEC Mode

```
Router> enable
Router#
```

The `#` prompt means you're in privileged mode.

### Step 3: Enter Global Configuration Mode

```
Router# configure terminal
Router(config)#
```

### Step 4: Set the Hostname

```
Router(config)# hostname R1
R1(config)#
```

The prompt changes immediately to show the new name.

### Step 5: Secure Privileged EXEC Mode

```
R1(config)# enable secret Cisco123
```

> 💡 **`enable secret` vs `enable password`:** Always use `enable secret` — it stores the password as a hash (encrypted). `enable password` stores it in plain text. If both are set, `enable secret` wins.

### Step 6: Secure the Console Line

The console line is the physical port on the router (the blue cable port).

```
R1(config)# line console 0
R1(config-line)# password ConPass123
R1(config-line)# login
R1(config-line)# exec-timeout 5 0
R1(config-line)# logging synchronous
R1(config-line)# exit
```

| Command | What It Does |
|---------|-------------|
| `password ConPass123` | Sets the console password |
| `login` | Requires password to be entered (MUST include this!) |
| `exec-timeout 5 0` | Auto-logout after 5 minutes of inactivity |
| `logging synchronous` | Prevents log messages from interrupting your typing |

### Step 7: Configure the Router's IP Address

```
R1(config)# interface GigabitEthernet0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

> ⚠️ **`no shutdown` is critical!** Cisco router interfaces are **shut down by default**. You must type `no shutdown` to turn them on. Switch ports are on by default.

### Step 8: Configure SSH

```
! Set a domain name (required for SSH key generation)
R1(config)# ip domain-name lab.local

! Create a local user account
R1(config)# username admin privilege 15 secret Admin123

! Generate RSA keys (this enables SSH)
R1(config)# crypto key generate rsa
How many bits in the modulus [512]: 2048

! Configure VTY lines for SSH
R1(config)# line vty 0 4
R1(config-line)# transport input ssh
R1(config-line)# login local
R1(config-line)# exec-timeout 5 0
R1(config-line)# exit

! Set SSH version 2 (more secure)
R1(config)# ip ssh version 2
```

| Command | What It Does |
|---------|-------------|
| `ip domain-name` | Required to generate RSA keys |
| `crypto key generate rsa` | Creates the encryption keys for SSH |
| `2048` | Key size in bits (minimum 1024 for SSHv2) |
| `transport input ssh` | Only allow SSH connections (blocks Telnet) |
| `login local` | Use the local username database for authentication |
| `line vty 0 4` | Configure virtual terminal lines 0-4 (5 simultaneous sessions) |

### Step 9: Set a Login Banner

```
R1(config)# banner motd #
*** AUTHORIZED ACCESS ONLY ***
*** Unauthorized access is prohibited and will be prosecuted ***
#
```

> 💡 **Never put specific device info in banners** (like hostname, IP, model). Attackers can use it. Keep banners generic and legal.

### Step 10: Encrypt Plaintext Passwords

```
R1(config)# service password-encryption
```

This encrypts any passwords stored in plain text in the config (like the console password). It's weak encryption (Type 7) but better than nothing.

### Step 11: Save Your Configuration!

```
R1(config)# end
R1# copy running-config startup-config
Destination filename [startup-config]? 
Building configuration...
[OK]
```

> ⚠️ **If you don't save, your config is lost when the device reboots!** The running config is in RAM. `copy run start` saves it to NVRAM.

Shortcut: `wr` (write memory) does the same thing.

---

## Configure PC1

1. Click PC1 → Desktop → IP Configuration
2. Set:
   - **IP Address:** `192.168.1.10`
   - **Subnet Mask:** `255.255.255.0`
   - **Default Gateway:** `192.168.1.1`

---

## Verification

### From the Router:
```
R1# show running-config             ! View the full configuration
R1# show ip interface brief         ! Quick view of all interfaces and IPs
R1# show ip ssh                     ! SSH version and status
```

### From PC1 — Test SSH:
1. Click PC1 → Desktop → **Command Prompt**
2. Test connectivity first:
```
ping 192.168.1.1
```
3. Connect via SSH:
```
ssh -l admin 192.168.1.1
Password: Admin123
```

You should see the router's banner and get the `R1#` prompt.

---

## Deep Dive: Configuration Files

Cisco devices have two config files:

| File | Location | Survives Reboot? |
|------|----------|:----------------:|
| **Running-config** | RAM | ❌ No |
| **Startup-config** | NVRAM | ✅ Yes |

- `show running-config` — what's active right now
- `show startup-config` — what loads on next boot
- `copy running-config startup-config` — save current to NVRAM
- `erase startup-config` + `reload` — factory reset

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Interface shows "administratively down" | Forgot `no shutdown` |
| SSH connection refused | Check: RSA keys generated? VTY lines configured? `transport input ssh`? |
| "Login invalid" on SSH | Check username/password. Did you use `login local` on VTY lines? |
| Config lost after reload | Forgot to `copy running-config startup-config` |

---

## Challenge

1. Add a **second router** and configure SSH on it too
2. Change the SSH timeout to 60 seconds and max retries to 3:
   ```
   ip ssh time-out 60
   ip ssh authentication-retries 3
   ```

---

*[← Previous: First Network](Lab01-First-Network.md) | [Next: Static Routing →](Lab03-Static-Routing.md)*
