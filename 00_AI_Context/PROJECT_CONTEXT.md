# Network Security Home Lab - Project Context

## Goal
A practical, reproducible network security lab for learning, documentation and portfolio. The goal is not just installing tools, but showing the workflow:

Network design -> Segmentation -> Firewall policy -> Traffic analysis -> IDS -> SIEM -> Detection -> Investigation -> Documentation

## Architecture
See 02_Lab_Design/Topology.md and 08_Screenshots/06-network-diagram.png.

## Main components
- pfSense: firewall and gateway (WAN, LAN staff, OPT1 servers)
- Staff network 10.20.10.0/24 with an Xubuntu client
- Server network 10.20.20.0/24 with an Ubuntu Server
- Wireshark: traffic analysis (on Windows)
- Suricata: IDS on pfSense LAN
- Wazuh: SIEM, planned but not completed (RAM)

## Roadmap and status
See 03_Roadmap/Roadmap.md.

## Documentation expectations
Every major configuration records: what and why, commands, configuration details, expected and actual result, problems and fixes, screenshots when useful.

## Source of truth
The Git repository and project files. AI assistants must not change the architecture or roadmap without a clear technical reason and the user's agreement.

## Working method
One major step at a time: explain, give the command, wait, verify, update the documentation. Do not give large lists of unrelated commands.

## Portfolio goal
Show practical understanding of network segmentation, firewall configuration, IDS, traffic analysis, troubleshooting and technical documentation, in a repository another technical person can follow.