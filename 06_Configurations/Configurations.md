# Configurations

Settings of every device in the lab. No passwords, keys or tokens are stored here. The pfSense admin password was changed during setup and is kept outside the project.

Firewall rule lists are in `04_Progress/Progress.md`; results and screenshots are in `08_Screenshots/`.

## Host
- Dell Latitude E5470, Intel Core i7-6820HQ (4 cores / 8 threads).
- Windows laptop running Oracle VirtualBox 7.2.x, 7.9 GB RAM (the main constraint of the project).
- Windows itself runs on top of a hypervisor (WSL2 and VBS), so VirtualBox can be slower than usual.
- VM disk files are kept outside the Git folder (D:\VirtualBox_VMs). Disk images and ISOs are excluded by .gitignore.

## Addressing plan

| Network | Subnet | Gateway | VirtualBox network | Members |
|---|---|---|---|---|
| WAN | 10.0.2.0/24 | VirtualBox NAT | NAT | pfSense only (10.0.2.15, DHCP) |
| Staff (LAN) | 10.20.10.0/24 | 10.20.10.1 (pfSense) | Internal: lab-vlan10 | client-xubuntu |
| Servers (OPT1) | 10.20.20.0/24 | 10.20.20.1 (pfSense) | Internal: lab-vlan20 | ubuntu-srv, wazuh-srv |

The home network (192.168.100.0/24) is not used inside the lab to avoid address conflicts.

## Virtual machines

| VM | OS | vCPU | RAM | Disk | Network adapter(s) |
|---|---|---|---|---|---|
| pfsense-fw | pfSense CE 2.9.0 | 2 | ____ MB | 16 GB (ZFS) | Adapter 1 NAT (em0), Adapter 2 lab-vlan10 (em1), Adapter 3 lab-vlan20 (em2) |
| ubuntu-srv | Ubuntu Server 26.04.1 LTS | 1 | 1024 MB | 15 GB | lab-vlan20 |
| client-xubuntu | Xubuntu 26.04.1 (Live session) | 2 | 2048 MB | 20 GB (not installed to disk) | lab-vlan10 |
| wazuh-srv | Ubuntu Server | 2 | about 4.4 GB visible to the OS | LVM | lab-vlan20 |

Adapter type for internal networks: Intel PRO/1000 MT Desktop. Run only one to three VMs at a time because of RAM. Power Off VMs; never use Save State.

## pfSense

| Item | Value |
|---|---|
| WAN (em0) | DHCP from VirtualBox NAT, 10.0.2.15 |
| LAN (em1) | 10.20.10.1/24 |
| OPT1 (em2) | 10.20.20.1/24 |
| DHCP | LAN only, starts at 10.20.10.100; OPT1 has no DHCP |
| DNS | pfSense (10.20.10.1 / 10.20.20.1) is the DNS server for both rooms |
| Web interface | https://10.20.10.1 (self-signed certificate; accepted in the lab only) |
| Anti-Lockout rule | kept; protects access to the web interface on the LAN address |
| Hardware offloading | checksum, TCP segmentation and large receive offload all disabled (System > Advanced > Networking), required by Suricata |
| Packages | Suricata |

## ubuntu-srv (10.20.20.10)

Static address through netplan (`/etc/netplan/00-installer-config.yaml`):

```
network:
  version: 2
  ethernets:
    enp0s3:
      addresses:
        - 10.20.20.10/24
      routes:
        - to: default
          via: 10.20.20.1
      nameservers:
        addresses:
          - 10.20.20.1
```

- The DNS server was changed from 8.8.8.8 to 10.20.20.1, because OPT1 only allows DNS to the pfSense address.
- OpenSSH server installed and enabled (`sudo systemctl enable --now ssh`).
- Login user: labadmain. Password stored outside the project.

## client-xubuntu (10.20.10.100)

- Address from pfSense DHCP on enp0s3.
- Runs as a Live session: installed tools (curl, nmap) are lost after every reboot and must be reinstalled with `sudo apt install -y curl nmap`.
- The VirtualBox shared folder to Windows did not work (no Guest Additions in the Live session).

## Suricata (on pfSense)

| Setting | Value |
|---|---|
| Interface | LAN (em1) |
| Mode | IDS (blocking disabled) |
| Rule source | Emerging Threats Open (ETOpen), updated from Services > Suricata > Updates |
| Rule categories enabled | emerging-scan, emerging-icmp, emerging-info (plus the default *-events rules) |
| Log check | suricata.log: 5276 rules loaded, 5 failed (pgsql parser, not relevant) |

## wazuh-srv (10.20.20.20) - install not completed

- Ubuntu Server with hostname wazuh-srv, OpenSSH server, static address 10.20.20.20/24, gateway and DNS 10.20.20.1 (set in the installer).
- The all-in-one Wazuh installer stopped at the indexer step and the VM became unresponsive. Wazuh is not installed. See `04_Progress/Progress.md`.

## Security rules followed

- No passwords, keys, tokens or recovery codes in project files or on GitHub.
- No known default passwords left in place (the unattended installer account was avoided by deleting and recreating the VM).
- Packet captures (.pcap), VM disks and ISOs are not committed.