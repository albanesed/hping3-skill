---
name: hping3
description: >
  Use this skill whenever the user wants to use hping3 for any network task,
  including TCP/IP packet crafting, port scanning, firewall testing, firewall
  evasion, idle scan, traceroute, DoS/stress testing in lab environments, OS
  fingerprinting, banner grabbing, or any low-level packet manipulation task.
  Trigger also when the user asks how to test firewall rules, simulate network
  traffic, craft raw packets, or perform reconnaissance with fine-grained TCP
  flag control. If the user mentions hping, hping2, or hping3, always use this
  skill. Also trigger when the user wants to combine hping3 with tcpdump,
  wireshark, or tee for packet capture and logging.
---

# hping3 Skill

hping3 is a powerful CLI tool for crafting and sending arbitrary TCP/IP packets.
This skill provides patterns, recipes, and best practices for common use cases in
penetration testing, firewall auditing, and network analysis.

> ⚠️ **Always operate only on authorized targets or isolated lab environments.**
> Unauthorized use is illegal. All examples assume you have explicit permission.

---

## Quick Reference: Flag Cheatsheet

| Flag | Meaning |
|------|---------|
| `-S` | SYN |
| `-A` | ACK |
| `-F` | FIN |
| `-R` | RST |
| `-P` | PSH |
| `-U` | URG |
| `-X` | Xmas (FIN+URG+PSH) |
| `-Y` | Ymas (SYN+FIN+URG+PSH) |
| `--syn` | alias for `-S` |
| `-p <port>` | destination port |
| `-s <port>` | source port |
| `--ttl <n>` | set TTL |
| `--id <n>` | IP ID field |
| `-c <n>` | packet count |
| `-i u<n>` | interval in microseconds (e.g. `u100` = 0.1ms) |
| `--flood` | send as fast as possible (no output) |
| `--rand-source` | randomize source IP |
| `-n` | numeric output (no DNS resolution) |
| `-V` | verbose |
| `-q` | quiet |
| `--data <n>` | data size in bytes |
| `--file <file>` | read data from file |

---

## Recipes

### 1. Basic Connectivity & ICMP

```bash
# Basic ping (ICMP echo)
hping3 -1 target.com

# ICMP with count
hping3 -1 -c 5 target.com

# ICMP to check if ICMP is filtered (no reply = filtered or host down)
hping3 -1 -c 3 -V target.com
```

---

### 2. TCP Port Scanning

```bash
# SYN scan on single port (half-open, stealthier than full connect)
hping3 -S -p 80 -c 1 target.com

# SYN scan on port range (iterate manually or use --scan)
hping3 --scan 1-1024 -S target.com

# ACK scan (useful to detect stateful vs stateless firewalls)
# RST reply = port reachable (no stateful firewall)
# No reply = filtered by stateful firewall
hping3 -A -p 80 -c 1 target.com

# FIN scan (bypasses some simple packet filters)
hping3 -F -p 80 -c 1 target.com

# Xmas scan (FIN+URG+PSH — RFC793: closed ports reply RST)
hping3 -X -p 80 -c 1 target.com

# NULL scan (no flags set — same logic as Xmas)
hping3 -p 80 -c 1 target.com   # no flag = NULL
```

**Interpreting TCP responses:**

| Response | Meaning |
|----------|---------|
| SYN+ACK | Port open |
| RST+ACK | Port closed |
| No reply | Port filtered (firewall dropping) |
| ICMP unreachable | Port filtered (firewall rejecting) |

---

### 3. Firewall Testing & Evasion

```bash
# Test if firewall is stateful or stateless
# Send ACK to a closed port: RST = stateless, no reply = stateful
hping3 -A -p 81 -c 2 target.com

# Fragmentation evasion (split packets to bypass shallow inspection)
hping3 -S -p 80 -f target.com

# Use unusual source port to bypass naive firewall rules (e.g. allow port 53)
hping3 -S -p 80 -s 53 target.com

# Set low TTL to probe intermediate firewalls/routers
hping3 -S -p 80 --ttl 5 target.com

# Spoof source IP (note: replies won't reach you — use for firewall log testing)
hping3 -S -p 80 -a 1.2.3.4 target.com

# Randomize source IP (stress test / log flooding test)
hping3 -S -p 80 --rand-source --flood target.com
```

---

### 4. Traceroute (TCP/UDP/ICMP)

```bash
# TCP traceroute (useful when ICMP is blocked)
hping3 --traceroute -S -p 80 target.com

# TCP traceroute on HTTPS
hping3 --traceroute -S -p 443 target.com

# UDP traceroute
hping3 --traceroute -2 -p 53 target.com

# ICMP traceroute
hping3 --traceroute -1 target.com
```

---

### 5. Idle Scan (Stealth – IP ID based)

The idle scan uses a "zombie" host with predictable IP ID increments.
You never directly contact the target — all packets appear to come from the zombie.

**Prerequisites:** zombie must have predictable/incremental IP ID (check with `-r`).

```bash
# Step 1: verify zombie has predictable IP ID
hping3 -S -r -p 445 zombie.host

# Step 2: perform idle scan
# hping3 doesn't do idle scan natively end-to-end — use nmap for full idle scan
# hping3 is used to manually probe IP ID increments on the zombie:
hping3 -S -r -p 80 zombie.host &   # baseline zombie IP ID
# Then: spoof source = zombie, send SYN to target
hping3 -S -p 80 -a zombie.host target.com
# Then: probe zombie again — if IP ID jumped by 2, target port is open
hping3 -S -r -p 80 zombie.host
```

> For full idle scan automation, use `nmap -sI zombie target` — hping3 is useful
> to manually verify zombie suitability and understand IP ID behavior.

---

### 6. OS Fingerprinting (Manual)

hping3 doesn't auto-fingerprint, but you can probe TCP stack behavior:

```bash
# Check TTL (Linux typically 64, Windows 128, Cisco 255)
hping3 -S -p 80 -c 1 -V target.com | grep ttl

# Check window size and IP ID patterns in SYN+ACK
hping3 -S -p 80 -V target.com

# Send crafted packet with specific IP ID and observe IPID in reply
hping3 -S -p 80 --id 12345 -c 1 -V target.com
```

---

### 7. DoS / Stress Testing (Lab Only)

> ⚠️ Only on isolated lab environments you own. Never on production systems.

```bash
# SYN flood (consume server connection table)
hping3 -S --flood -p 80 target.com

# UDP flood
hping3 -2 --flood -p 53 target.com

# ICMP flood
hping3 -1 --flood target.com

# SYN flood with randomized source (simulate distributed attack)
hping3 -S --flood --rand-source -p 80 target.com

# Bandwidth stress with large payload
hping3 -S -p 80 --data 1400 --flood target.com
```

---

### 8. Logging & Integration with Other Tools

```bash
# Capture hping3 output to file
hping3 -S -p 80 -c 5 -V target.com | tee scan_results.txt

# Run hping3 in background while capturing with tcpdump
tcpdump -i eth0 host target.com -w capture.pcap &
hping3 -S -p 80 -c 10 target.com
kill %1

# Parse hping3 output for RTT stats
hping3 -S -p 80 -c 10 target.com 2>&1 | grep "rtt"

# Quick availability check + RTT measurement
hping3 -S -p 443 -c 5 --fast target.com
```

---

### 9. Banner Grabbing (Data Payload)

```bash
# Send HTTP GET via hping3 (raw TCP with data)
hping3 -S -p 80 -c 1 target.com   # establish connection context
# For actual banner grab, use with --data and --file:
echo -ne "GET / HTTP/1.0\r\nHost: target.com\r\n\r\n" > /tmp/http_req.txt
hping3 -p 80 --file /tmp/http_req.txt -c 1 target.com

# Note: for reliable banner grabbing, nc or curl are more appropriate.
# hping3 shines for crafted packet behavior, not full TCP session management.
```

---

## Common Pitfalls

- **No reply ≠ filtered**: could be ICMP rate limiting, routing issue, or host down. Always verify with multiple probes.
- **--flood produces no output**: by design. Stop with Ctrl+C and check target-side effects.
- **Spoofed source packets won't return to you**: use only for firewall log testing or idle scan technique.
- **Root required**: hping3 needs root/sudo for raw socket access.
- **Interface selection**: on multi-homed hosts use `-I eth0` to specify interface.
- **DNS resolution slows scans**: always use `-n` for speed in automated runs.

---

## Decision Guide: hping3 vs Other Tools

| Task | Best Tool |
|------|-----------|
| Full port scan | nmap |
| Quick SYN probe with flag control | hping3 |
| Idle scan (automated) | nmap -sI |
| Zombie suitability check | hping3 |
| Stateful vs stateless firewall test | hping3 -A |
| TCP traceroute (ICMP blocked) | hping3 --traceroute |
| Banner grabbing | nc, curl |
| Packet capture | tcpdump, wireshark |
| Stress test / SYN flood (lab) | hping3 --flood |

---

## Further Reference

See `references/` for:
- `evasion-techniques.md` — deeper coverage of fragmentation, decoys, TTL tricks
- `firewall-testing-scenarios.md` — scenario-based firewall audit workflows
