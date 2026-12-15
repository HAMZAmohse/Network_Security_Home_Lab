# Progress

Last updated: 14 Dec 2026

## Current status
Phases 1-7 are done. Phase 8 (Wazuh) is deferred because of host RAM. Phase 10 (portfolio) is in progress.

| Phase | Name | Status |
|---|---|---|
| 1 | Foundations | DONE |
| 2 | Virtual network | DONE |
| 3 | pfSense | DONE |
| 4 | VLANs | PARTIAL (two internal networks, no 802.1Q tagging) |
| 5 | Hosts | DONE |
| 6 | Analysis (Wireshark) | DONE |
| 7 | Detection (Suricata) | DONE (basic) |
| 8 | SIEM (Wazuh) | DEFERRED |
| 9 | Scenarios | TODO |
| 10 | Portfolio | IN PROGRESS |

## Phase 1 - Foundations
- Project concept, topology, roadmap and documentation structure created.
- Git repository initialised and pushed to GitHub (main).
- Virtualization platform: Oracle VirtualBox 7.2.x.
- IP/VLAN plan defined.
- Project migrated to a new laptop (Dell Latitude E5470, 7.9 GB RAM). RAM is the main constraint of the whole project.

## Phase 2 - Virtual network
- Two VirtualBox internal networks: lab-vlan10 (staff) and lab-vlan20 (servers). WAN uses VirtualBox NAT.

## Phase 3 - pfSense
- VM pfsense-fw: 2 vCPU, 16 GB disk, 3 adapters. pfSense CE 2.9.0 installed with the Netgate Installer.
- Interfaces: WAN em0 (NAT, DHCP), LAN em1 10.20.10.1/24 (lab-vlan10), OPT1 em2 10.20.20.1/24 (lab-vlan20).
- DHCP on LAN starts at 10.20.10.100. OPT1 has no DHCP (static addresses).

### LAN rules (staff, IPv4), top to bottom
1. Pass TCP 22 to 10.20.20.0/24 (SSH to servers)
2. Pass TCP 80 to 10.20.20.0/24 (HTTP to servers)
3. Pass TCP 443 to 10.20.20.0/24 (HTTPS to servers)
4. Pass ICMP to 10.20.20.0/24 (ping to servers)
5. Block any to 10.20.20.0/24 (block the rest to servers)
6. Pass TCP/UDP 53 to LAN address (DNS to pfSense)
7. Pass TCP 80 to any (HTTP to internet)
8. Pass TCP 443 to any (HTTPS to internet)
9. "Default allow LAN to any" (IPv4): DISABLED, not deleted

### OPT1 rules (servers, IPv4), top to bottom
1. Block any to 10.20.10.0/24 (servers cannot reach staff)
2. Pass TCP/UDP 53 to OPT1 address (DNS to pfSense)
3. Pass TCP 80 to any (HTTP to internet)
4. Pass TCP 443 to any (HTTPS to internet)
5. "Temp allow all from servers (testing)": DISABLED, not deleted

### Tests passed
- Baseline before the rules: both rooms could reach each other fully in both directions.
- Client to server: ping and SSH work; port 3389 times out (blocked).
- Client to internet: HTTPS works; external DNS (8.8.8.8:53) and ping are blocked.
- Server to internet: HTTPS works; DNS works through 10.20.20.1.
- Server to staff: ping blocked, port 22 times out.

## Phase 4 - VLANs
- Staff 10.20.10.0/24 and servers 10.20.20.0/24, isolated and tested.
- Limit: implemented with two separate internal networks, not real 802.1Q tagging.

## Phase 5 - Hosts
- ubuntu-srv: Ubuntu Server 26.04.1 LTS, 1 vCPU, 1 GB RAM, 15 GB disk, static 10.20.20.10/24, gateway and DNS 10.20.20.1, OpenSSH enabled.
- client-xubuntu: Xubuntu 26.04.1, 2 vCPU, 2 GB RAM, DHCP (10.20.10.100). Runs as a Live session, so installed tools are lost on reboot.
- Windows 10 client was abandoned (install stalled at 2% with memory near 89%); replaced by Xubuntu.

## Phase 6 - Analysis (Wireshark)
- Wireshark installed on Windows. Capture taken on the pfSense LAN interface (em1), downloaded on the client and moved to Windows.
- Filter used: ip.addr == 10.20.20.10
- Ping: request/reply pairs, TTL 64 -> 63 (one hop through pfSense).
- Port 22 (allowed): SYN, SYN/ACK, ACK and an OpenSSH banner from the server.
- Port 3389 (blocked): repeated SYN retransmissions with no reply (silent drop).
- Shared folder to Windows did not work (no Guest Additions on the Live client).
- Screenshot: 08_Screenshots/wireshark-allowed-vs-blocked.png

## Phase 7 - Detection (Suricata)
- Suricata package installed on pfSense; ETOpen rules downloaded.
- Hardware checksum, TSO and LRO offloading disabled (Suricata requirement); pfSense rebooted.
- Enabled on LAN (em1) in IDS mode (blocking disabled).
- Categories enabled: emerging-scan, emerging-icmp, emerging-info.
- suricata.log: 5276 rules loaded, 5 failed (pgsql parser, not relevant to the lab); engine started on em1.
- Alerts seen: ET INFO GNU/Linux APT User-Agent (package downloads), STREAM TIMEWAIT ACK with wrong seq (informational).
- Limit: nmap SYN scans produced no scan alert. The firewall drops most probes, so little traffic matched scan signatures. Testing stopped here by decision.

## Phase 8 - SIEM (Wazuh): DEFERRED
- Created VM wazuh-srv (Ubuntu Server, static 10.20.20.20/24 on lab-vlan20); it reached the internet through the OPT1 rules.
- RAM raised to about 4.4 GB visible to the OS. Wazuh recommends 8 GB RAM and 4 vCPU.
- Ran the all-in-one installer (wazuh-install.sh -a). It stopped at "Starting Wazuh indexer installation" and the VM became unresponsive.
- Not retried. Decision: defer until a machine with more RAM is available.
- Wazuh is not installed and was not used in this lab.

## Open items
- IPv6 "allow all" rule on LAN is still active (the lab has no IPv6).
- Clean up wazuh-srv (run wazuh-install.sh -u, or delete the VM) to free disk space.
- Optional cleanup: delete client10-win and the Windows ISO (about 5 GB).
- Install Xubuntu to disk so tools persist (needs RAM and disk).
- 184 updates pending on ubuntu-srv.

## Next steps
1. Finish portfolio documentation (README, roadmap, troubleshooting, commands).
2. Phase 9: safe detection scenarios (if time allows).
3. Wazuh on a machine with more RAM.