# Network Lab – Packet Tracer

Dual-subnet lab with DHCP and DNS.

## Topology
- 1 Router (2911), 2 Switches (2960), 2 PCs, 1 Server
- Subnet 1: 192.168.1.0/24 (PC0 via Switch0)
- Subnet 2: 192.168.2.0/24 (Server0 + PC1 via Switch1)

## IP Addressing Table
| Device | Interface | IP Address | Subnet Mask | Gateway |
|---|---|---|---|---|
| Router0 | Gig0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router0 | Gig0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| Server0 | NIC | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC0 | NIC | DHCP | 255.255.255.0 | 192.168.1.1 |
| PC1 | NIC | DHCP | 255.255.255.0 | 192.168.2.1 |

## What Works
- DHCP: Router acts as DHCP server; `ip helper-address 192.168.2.10` forwards PC0 subnet requests
- DNS: Server0 resolves `company.local` → 192.168.2.10
- Inter-subnet routing: PC0 can ping PC1

## Problems Fixed
1. Router–switch link red → ran `no shutdown` on Gig0/0 and Gig0/1
2. Link orange → waited for STP convergence / fast-forward time
3. DHCP failed on PC0 → added `ip helper-address 192.168.2.10` on Gig0/0
4. DNS `Non-existent domain` → re-added A record `company.local → 192.168.2.10` on Server0 DNS service

## Files
- `network-lab.pkt` – Packet Tracer topology
- `screenshots/` – verification evidence
- `monitoring.md` – Prometheus/Grafana monitoring notes
