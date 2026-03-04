# Firewall Testing Scenarios with hping3

## Scenario 1: Stateful vs Stateless Firewall Detection

**Goal:** Determine if a firewall tracks connection state.

```bash
# Send ACK to a port that has never had a SYN (no established session)
# Stateless firewall: forwards it → RST from host
# Stateful firewall: drops it → no reply
hping3 -A -p 80 -c 3 -V target.com

# Confirm with SYN first (to compare behavior)
hping3 -S -p 80 -c 3 -V target.com
```

**Expected results:**
- SYN → SYN+ACK: port is open
- ACK (unsolicited) → no reply: stateful firewall present
- ACK (unsolicited) → RST: stateless or no firewall on that path

---

## Scenario 2: Inbound vs Outbound Rule Asymmetry

**Goal:** Test if firewall rules differ for inbound vs outbound.

```bash
# From a host inside the network, probe external targets
# Check if outbound SYN on non-standard ports is allowed
hping3 -S -p 8443 -c 2 external.target.com
hping3 -S -p 4444 -c 2 external.target.com
hping3 -S -p 6667 -c 2 external.target.com
```

Compare response patterns — blocked ports = no reply or ICMP unreachable.

---

## Scenario 3: ICMP Filtering Detection

**Goal:** Check if ICMP is filtered and what types are allowed.

```bash
# ICMP echo (type 8)
hping3 -1 -c 3 target.com

# ICMP timestamp (type 13) — often forgotten in ACLs
hping3 -1 --icmptype 13 -c 2 target.com

# ICMP address mask (type 17)
hping3 -1 --icmptype 17 -c 2 target.com
```

---

## Scenario 4: Firewall Rule Order / Shadow Rules

**Goal:** Detect inconsistencies in firewall ACLs.

```bash
# Scan a range of ports looking for unexpected openings
hping3 --scan 1-1024 -S target.com 2>&1 | grep "flags=SA"

# Compare SYN vs ACK response on same port
# If SYN is blocked but ACK gets RST: inconsistent stateless rule
hping3 -S -p 443 -c 2 target.com
hping3 -A -p 443 -c 2 target.com
```

---

## Scenario 5: DMZ Traversal Test

**Goal:** Verify segmentation between zones.

```bash
# From DMZ host, probe internal network range
# Replace with your actual network ranges
for port in 22 80 443 3389 5432 6379; do
  echo -n "Port $port: "
  hping3 -S -p $port -c 1 -n 10.0.1.1 2>&1 | grep -E "flags|timeout"
done
```

---

## Scenario 6: Logging & Evidence Collection

```bash
# Full verbose capture to timestamped log
hping3 -S -p 80 -c 20 -V -n target.com 2>&1 | \
  ts '%Y-%m-%d %H:%M:%S' | tee firewall_test_$(date +%Y%m%d_%H%M%S).log

# Parallel tcpdump capture
sudo tcpdump -i eth0 host target.com -w evidence_$(date +%Y%m%d).pcap &
TCPDUMP_PID=$!
hping3 -S -p 80 -c 10 target.com
kill $TCPDUMP_PID
```

> Always collect evidence when doing authorized firewall audits.
> Logs + pcap = complete audit trail.
