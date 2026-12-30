# Day 2 – Networking lab ( Ubuntu)

Hands-on summary for portfolio. **No employer/customer data** — lab environment only.

## Environment snapshot (sanitized pattern)

- OS: Ubuntu 24.04, OpenSSH 9.6
- Interface: `enp1s0` UP, DHCP IP on `/24`
- Default route via lab gateway (DHCP)
- DNS: `systemd-resolved` → uplink `8.8.8.8`, `1.1.1.1`

## Commands that worked

| Area | Commands | Outcome |
|------|----------|---------|
| L3/L2 | `ip -br addr`, `ip route`, `ip route get 8.8.8.8` | Interface UP, default route OK |
| DNS | `dig github.com +short`, `resolvectl status` | Resolution via 8.8.8.8 |
| TCP | `nc -zv localhost 22`, `nc -zv google.com 443` | SSH local + HTTPS outbound OK |
| HTTP/TLS | `curl -I http/https://example.com`, `openssl s_client` | HTTP 200, TLSv1.3, cert dates valid |
| Exposure | `ss -tulnp`, `lsof -i -P -n` | Mapped listening services |
| Observe | `tcpdump -i any -n port 22 -c 5` | Saw SSH packets on lab NIC |

## Ubuntu vs RHEL (important for interviews)

| Topic | Ubuntu (this lab) | RHEL |
|-------|-------------------|------|
| SSH service (logs) | `journalctl -u ssh` | `journalctl -u sshd` |
| Host firewall | `ufw` (often) | `firewalld` |
| DNS stub | `systemd-resolved`, `127.0.0.53` | May differ |

Do **not** copy-paste lesson placeholders (`user@hostname`, `target`) — use real targets: `localhost`, `127.0.0.1`, `google.com`.

## Security observations (DevSecOps)

- **SSH on `0.0.0.0:22`** — expected in lab; in production: jump host, keys, restrict source IPs/NSG.
- **High ports on `0.0.0.0`** (e.g. node/kc-terminal) — know what process owns each port; minimize public bind.
- **DNS only on localhost** (`127.0.0.53`) — good; not exposing resolver to LAN.
- **containerd on `127.0.0.1`** — localhost-only is safer pattern.

## Common mistakes (learned)

1. Terminal bracketed paste `^[[200~` → run commands without paste artifacts.
2. `journalctl --no-pager~` → typo; use `--no-pager` only.
3. `dig +trace` IPv6 errors (`network unreachable`) — normal if IPv6 not routed; use `dig -4` if needed.
4. `firewall-cmd` missing → Ubuntu lab; use `ufw status verbose` instead.

## Mini troubleshooting cheatsheet

1. **Name fails, IP works** → DNS (`dig`, `resolvectl`).
2. **Timeout** → route, firewall, NSG, wrong IP.
3. **Connection refused** → nothing listening / wrong port (`ss -tulnp`).
4. **curl OK on server, fail on laptop** → client DNS, proxy, or network path.

## Next

- Day 3: Git/GitHub workflow for this repo
- Azure: NSG + App Gateway maps to today’s port/route/DNS concepts