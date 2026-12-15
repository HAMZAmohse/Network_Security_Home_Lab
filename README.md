# Screenshots

Evidence for the lab. Each image is referenced from the main README or from 04_Progress.

| File | Shows | Proves |
|---|---|---|
| 01-lan-rules.png | LAN (staff) firewall rules | Allowed ports to servers, block rule, "Default allow" disabled |
| 02-opt1-rules.png | OPT1 (servers) firewall rules | Servers blocked from staff, DNS and web to internet only |
| 03-block-test.png | Tests from the client | Ping and port 22 succeed, port 3389 times out |
| 04-suricata-alerts.png | Suricata alerts on LAN | The IDS inspects traffic and writes alerts (informational) |
| 05-suricata-interfaces.png | Suricata interface status | Running on LAN in IDS mode (blocking disabled) |
| 06-network-diagram.png | Lab network diagram | Topology and traffic policy |
| wireshark-allowed-vs-blocked.png | Wireshark capture | Allowed: SYN/SYN-ACK/ACK. Blocked: SYN retransmissions with no reply |

Naming: numbered files follow the order of the story; add new evidence with the next number (07, 08, ...).