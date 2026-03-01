# hping3 Evasion Techniques

## 1. Packet Fragmentation

Split TCP headers across multiple IP fragments to bypass shallow DPI:

```bash
# Fragment packets (minimum fragment size)
hping3 -S -p 80 -f target.com

# Force specific MTU for fragmentation
hping3 -S -p 80 -f --mtu 8 target.com
```

**How it works:** Some IDS/IPS inspect individual fragments rather than
reassembling them. Fragmented SYN packets may pass undetected if the firewall
doesn't do stateful reassembly.

**Limitation:** Modern NGFWs reassemble before inspecting. Effective mainly
against legacy or simple ACL-based filters.

---

## 2. TTL Manipulation

Use low TTL values to probe intermediate network devices:

```bash
# TTL=1 reaches only the first hop
hping3 -S -p 80 --ttl 1 target.com

# Increment TTL to map each hop's response to SYN packets
for ttl in $(seq 1 20); do
  echo "TTL=$ttl"
  hping3 -S -p 80 --ttl $ttl -c 1 -n target.com 2>&1 | grep -E "from|timeout"
done
```

**Use case:** Identify at which hop a firewall drops SYN packets vs ICMP.

---

## 3. Source Port Manipulation

Exploit naive firewall rules that allow traffic from trusted ports:

```bash
# Simulate traffic appearing to come from DNS (port 53)
hping3 -S -p 80 -s 53 target.com

# Simulate traffic from HTTP
hping3 -S -p 443 -s 80 target.com

# Simulate traffic from ephemeral range
hping3 -S -p 22 -s 32000 target.com
```

**Use case:** Bypass ACLs like "allow established from port 53" on stateless firewalls.

---

## 4. IP ID Field Manipulation

Craft packets with specific IP ID values to test IDS signature evasion:

```bash
# Fixed IP ID (detect if IDS correlates by IP ID)
hping3 -S -p 80 --id 0 -c 5 target.com

# Incremental IP ID (mimic normal OS behavior)
hping3 -S -p 80 -c 5 target.com   # default behavior is incremental

# Random IP ID
hping3 -S -p 80 --id $RANDOM -c 1 target.com
```

---

## 5. Decoy / Source Spoofing

Send packets with spoofed source to obscure origin (no reply):

```bash
# Use a specific decoy IP
hping3 -S -p 80 -a 10.0.0.99 target.com

# Random source IPs
hping3 -S -p 80 --rand-source target.com

# Combine with flood for log poisoning test
hping3 -S -p 80 --rand-source --flood target.com
```

> Note: You won't receive replies. Use tcpdump on target-side or a controlled
> lab to observe effects.

---

## 6. Combining Techniques

```bash
# Fragmented SYN from spoofed source, low TTL, unusual source port
hping3 -S -p 80 -s 53 --ttl 64 -f -a 192.168.1.100 -c 3 target.com

# Slow scan to evade rate-based IDS detection
hping3 -S -p 80 -i u500000 -c 10 target.com  # 1 packet per 0.5s
```
