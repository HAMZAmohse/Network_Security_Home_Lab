# Detailed Roadmap

Status key: DONE = implemented, tested and documented | PARTIAL = done with limits | DEFERRED = postponed | TODO = not started

## Phase 1 - Foundations: DONE
- Confirm virtualization platform (VirtualBox 7.2.x)
- Review available CPU/RAM/storage (host has 7.9 GB RAM, the main constraint)
- Define IP/VLAN plan
- Define virtual topology

## Phase 2 - Virtual Network: DONE
- Create required virtual networks (lab-vlan10, lab-vlan20, NAT for WAN)
- Verify isolation and connectivity

## Phase 3 - pfSense: DONE
- Install pfSense CE
- Configure WAN/LAN/OPT1
- Configure DHCP/DNS as needed
- Create firewall rules (LAN and OPT1, IPv4)
- Test and document behavior

## Phase 4 - VLANs: PARTIAL
- Staff network 10.20.10.0/24 and server network 10.20.20.0/24
- Permitted and blocked traffic tested
- Limit: implemented as two separate VirtualBox internal networks, not real 802.1Q tagging

## Phase 5 - Hosts: DONE
- Ubuntu Server (ubuntu-srv) configured with a static IP and SSH
- Client: Xubuntu replaced Windows 10 (Windows install stalled on 7.9 GB RAM)
- Basic administration and networking configured

## Phase 6 - Analysis (Wireshark): DONE
- Captured traffic on the pfSense LAN interface
- Identified ICMP, TCP handshake and blocked-traffic retransmissions
- Compared allowed and blocked traffic

## Phase 7 - Detection (Suricata): DONE (basic)
- Suricata installed on pfSense, IDS mode on LAN
- ETOpen rules loaded, alerts verified
- Limit: an nmap SYN scan produced no scan alert

## Phase 8 - SIEM (Wazuh): DEFERRED
- Install attempted on a dedicated VM; it froze once at the indexer step and was not retried- Reason: the host RAM (7.9 GB) is below the recommended 8 GB for the Wazuh VM alone
- Plan: run on a larger machine, then add agents on the server and client

## Phase 9 - Scenarios: TODO
- Build safe defensive scenarios
- Collect evidence
- Investigate
- Document findings and response

## Phase 10 - Portfolio: IN PROGRESS
- Final network diagram: done
- Screenshots: done
- Final README: in progress
- Architecture explanation, detection examples, lessons learned: to do
- LinkedIn presentation: to do

## Project rule
Do not mark a phase complete until it is implemented, tested and documented.

## Security rule
Never store passwords, API keys, private keys, tokens or other secrets in this folder or in public repositories.