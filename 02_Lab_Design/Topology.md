# Topology

Final diagram: `08_Screenshots/06-network-diagram.png`

![Network diagram](../08_Screenshots/06-network-diagram.png)

```text
                 INTERNET (VirtualBox NAT)
                            |
                  WAN em0  10.0.2.15
                  +-------------------+
                  |      pfSense      |
                  |     Firewall      |
                  | + Suricata (IDS)  |   on LAN, alert only
                  +---+-----------+---+
        LAN em1 10.20.10.1     OPT1 em2 10.20.20.1
                    |               |
              lab-vlan10       lab-vlan20
             10.20.10.0/24    10.20.20.0/24
                    |               |
            client-xubuntu     ubuntu-srv   10.20.20.10
            10.20.10.100       wazuh-srv    10.20.20.20 (install not completed)
```

## Design notes
- Suricata runs as a pfSense package on the LAN interface (IDS mode, no blocking), not on a separate VM.
- Wazuh was planned on its own VM in the server network. The install did not complete (RAM), so it is deferred.
- VLAN 10 and VLAN 20 are two separate VirtualBox Internal Networks (lab-vlan10, lab-vlan20), each attached to its own pfSense adapter. This isolates the segments reliably but does not use 802.1Q tagging. Real tagging may be added later.
- The home network (192.168.100.0/24) is intentionally not reused in the lab.

## Host and platform

| Item | Value |
|---|---|
| Host | Dell Latitude E5470 |
| CPU | Intel Core i7-6820HQ, 4 cores / 8 threads |
| RAM | 7.9 GB (the main constraint) |
| Storage | D: holds the VMs and the project |
| Platform | Oracle VirtualBox 7.2.x |
| Firewall | pfSense CE 2.9.0 (Netgate Installer) |

Windows runs on a hypervisor (VBS active, Virtual Machine Platform enabled for WSL2), so VirtualBox may run slower. Nothing was changed on the host.

## IP and VLAN plan

| Network | Subnet | Gateway | Hosts |
|---|---|---|---|
| WAN (VirtualBox NAT) | 10.0.2.0/24 | VirtualBox default | pfSense (10.0.2.15) |
| Staff (LAN, lab-vlan10) | 10.20.10.0/24 | 10.20.10.1 (pfSense) | client-xubuntu 10.20.10.100 (DHCP, range starts at .100) |
| Servers (OPT1, lab-vlan20) | 10.20.20.0/24 | 10.20.20.1 (pfSense) | ubuntu-srv 10.20.20.10, wazuh-srv 10.20.20.20 |

## Firewall policy (implemented and tested, IPv4)

| From -> To | Decision |
|---|---|
| Staff -> Servers | Allow only SSH (22), HTTP (80), HTTPS (443), ICMP; block the rest |
| Servers -> Staff | Block |
| Staff and Servers -> Internet | Allow DNS (to pfSense) and HTTP/HTTPS only |
| Internet -> inside | Block |

The exact rules and test results are in `04_Progress/Progress.md`.

## As-built VMs

| VM | OS | RAM | vCPU | Disk | Network |
|---|---|---|---|---|---|
| pfsense-fw | pfSense CE 2.9.0 | 1024 MB | 2 | 16 GB | em0 NAT, em1 lab-vlan10, em2 lab-vlan20 |
| ubuntu-srv | Ubuntu Server 26.04.1 LTS | 1024 MB | 1 | 15 GB | lab-vlan20, static 10.20.20.10/24 |
| client-xubuntu | Xubuntu 26.04.1 (Live session) | 2048 MB | 2 | not installed to disk | lab-vlan10, DHCP |
| wazuh-srv | Ubuntu Server | about 4.4 GB visible | 2 | LVM | lab-vlan20, static 10.20.20.20/24 (install incomplete) |

## Changes from the original plan
- Client changed from Windows 10 to Xubuntu: the Windows 10 install stalled at 2% on a 7.9 GB host (memory at about 89%).
- Suricata placed on pfSense instead of a separate Ubuntu VM (saves RAM).
- Wazuh deferred (needs about 8 GB RAM for the VM alone).
- VMs are not run all together because of RAM.