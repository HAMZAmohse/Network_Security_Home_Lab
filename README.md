# Network Security Home Lab

A small company network built inside VirtualBox on one laptop, protected and monitored like a real environment.

![Network diagram](08_Screenshots/06-network-diagram.png)

## What is in the lab

- pfSense firewall with three interfaces: WAN, LAN (staff) and OPT1 (servers)
- Staff network 10.20.10.0/24 with an Xubuntu client
- Server network 10.20.20.0/24 with an Ubuntu Server
- Least-privilege firewall rules (IPv4), tested
- Packet analysis with Wireshark
- Suricata IDS on the LAN interface (alert only)

## Firewall policy

| From | To | Result |
|---|---|---|
| Staff | Servers | Allowed: SSH, HTTP, HTTPS, ping. Everything else blocked |
| Servers | Staff | Blocked |
| Staff and servers | Internet | Allowed: DNS (via pfSense) and web 80/443 only |
| Internet | Inside | Blocked |

![LAN rules](08_Screenshots/01-lan-rules.png)

## Verified results

- SSH to the server works, port 3389 times out (blocked)
- External DNS (8.8.8.8:53) and ping to the internet are blocked, as intended
- Servers cannot reach staff machines (ping and port 22 time out)
- Wireshark shows the difference: allowed traffic gets SYN, SYN/ACK, ACK; blocked traffic shows repeated SYN retransmissions with no reply
- Suricata inspects LAN traffic and writes alerts (informational alerts for package downloads)

## Known limits (honest notes)

- VLANs are simulated with two separate VirtualBox internal networks, not real 802.1Q tagging
- Suricata is in IDS mode; an nmap scan did not trigger a scan alert (the firewall drops most probes)
- Wazuh was attempted but did not run reliably on a 7.9 GB host (the install froze twice at the indexer step). It needs a machine with about 8 GB RAM for the VM alone, so it is planned for later
- The IPv6 allow-all rule on LAN is still active (the lab has no IPv6)

## Project folders

| Folder | Content |
|---|---|
| 01_Project_Overview | Project idea |
| 02_Lab_Design | Addressing plan and topology |
| 03_Roadmap | Phases in order |
| 04_Progress | Where the project stands |
| 05_Commands | Commands used, with explanations |
| 06_Configurations | Device settings (no passwords) |
| 07_Troubleshooting | Problems and fixes |
| 08_Screenshots | Evidence images |
| 09_Handoff | Notes to continue in a new chat |
| 10_Project_Journal | Daily journal |

## Security rules followed

No passwords, keys or recovery codes are stored in the project or on GitHub. VM disk files, ISOs and packet captures are excluded by .gitignore.