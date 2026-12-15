# Continue From Here

Last updated: 15 Dec 2026

## Project
Network Security Home Lab (portfolio project).
Repo: github.com/HAMZAmohse/Network_Security_Home_Lab (branch: main). The repo is public; files can be read from raw.githubusercontent.com.
Treat the repo files as the source of truth. Do not restart the project or create a new roadmap (see 03_Roadmap/Roadmap.md for phases and status).

## Working rules (how the user wants to be helped)
- Work step by step: one step at a time. Explain the idea first (simple example), then the command, then how to verify.
- Never assume a step worked. Ask for a screenshot or command output and say plainly when evidence is missing.
- Reply in simple Arabic. Put commands, button names and English terms on their own lines or in code blocks, not inside Arabic sentences. Avoid heavy technical wording.
- Project documentation is written in English. Give ready-to-paste text and say exactly which file it goes in.
- The user works inside VirtualBox VMs with no copy/paste, so keep commands short and warn about typos (past errors were typing mistakes: a space before @, a missing -p or timeout value, upper/lower case).
- Be honest in portfolio material: do not claim anything that was not done (see Wazuh below).
- Never store passwords, keys, recovery codes or secrets in the project or in Git.

## Machine
Dell Latitude E5470.
- CPU: Intel Core i7-6820HQ, 4 cores / 8 threads.
- RAM: 7.9 GB. The user decided not to upgrade. RAM is the main constraint of the project.
- Storage: D: holds the project and the VMs (D:\VirtualBox_VMs, outside Git).
- Software: Oracle VirtualBox 7.2.x, Git, VS Code, Wireshark (Windows).
- Windows itself runs on a hypervisor (WSL2/VBS), so VirtualBox may be slower.

## Status
Phases 1-7 done, Phase 8 (Wazuh) deferred, Phase 9 not started, Phase 10 (portfolio) in progress.
- Firewall: pfSense with LAN (10.20.10.0/24) and OPT1 (10.20.20.0/24), rules tested, both "allow all" rules disabled (not deleted).
- Wireshark: capture taken on pfSense LAN and analysed on Windows (allowed vs blocked traffic).
- Suricata: running on pfSense LAN in IDS mode, alerts visible (informational). An nmap scan produced no scan alert; recorded as a limit.
- Wazuh: NOT installed. The all-in-one installer froze once at the indexer step on wazuh-srv (10.20.20.20) and was not retried. Never describe Wazuh as used or working.
- Documentation tidied on 15 Dec 2026: README, Roadmap, Progress, Commands, Configurations, Problems_and_Solutions, Screenshots index.

## VMs
- pfsense-fw: pfSense CE 2.9.0 (WAN NAT, LAN lab-vlan10, OPT1 lab-vlan20).
- ubuntu-srv: Ubuntu Server, 10.20.20.10, SSH enabled, DNS 10.20.20.1.
- client-xubuntu: Xubuntu Live session, DHCP 10.20.10.100. Installed tools (curl, nmap) vanish after every reboot.
- wazuh-srv: Ubuntu Server, 10.20.20.20, Wazuh install incomplete.
- Keep only one to three VMs running. Power Off, never Save State.
- ubuntu-srv console sometimes stops showing typed text; use SSH from the client instead.

## Open items
- IPv6 "allow all" rule on LAN is still active (lab has no IPv6).
- Clean up wazuh-srv (sudo bash ./wazuh-install.sh -u, or delete the VM).
- Optional: delete client10-win VM and the Windows ISO (about 5 GB).
- Optional: install Xubuntu to disk so tools persist.
- 184 updates pending on ubuntu-srv.
- Publish the LinkedIn post (honest wording about Wazuh and the Suricata scan limit).

## Next steps
1. Finish the portfolio: check README, publish the LinkedIn post.
2. Phase 9: safe detection scenarios, only if the user wants them.
3. Wazuh later, on a machine with more RAM (the VM alone needs about 8 GB), then agents on the server and client.

## Notes
- VLAN 10 and VLAN 20 are two separate VirtualBox Internal Networks, not real 802.1Q tagging (documented in Topology.md).
- The home network (192.168.100.0/24) must not be used inside the lab.
- Do not use VirtualBox unattended install for lab VMs (default known account); install manually.
- Packet captures (.pcap), VM disks and ISOs must not be committed.