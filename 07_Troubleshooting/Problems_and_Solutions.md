# Problems and Solutions

Each entry: Symptom, Cause, Fix. Where something was not confirmed, it says so.

## 1. Setup and VirtualBox

### pfSense installation failed twice ("Failed to commit the file system changes")
- Symptom: the installer reported failure after downloading packages.
- Evidence: console output showed "Timeout was reached" while fetching package 18 of 179 from pkg.pfsense.org.
- Checks: ping 8.8.8.8 from the installer shell worked (0% loss); DNS resolution from that shell failed.
- Fix: retried on a more stable connection; it completed. Probable cause: unstable Wi-Fi (estimate, not confirmed).
- Note: /tmp/install-log.txt is lost on reboot, so read it before restarting.
- Lesson: my first guesses (leftover ZFS, RAM) were wrong; the disk and RAM were fine.

### VM rebooted into the installer after a successful install
- Cause: the installer ISO was still attached, so VirtualBox booted from it.
- Fix: remove the ISO in Settings > Storage (or put Hard Disk first in the boot order). Do not choose Install again.

### Unattended install ran by itself on the first ubuntu-srv VM
- Cause: "Proceed with Unattended Installation" was left enabled in the new-VM wizard.
- Effect: the VM was installed with the default vboxuser account and a known default password.
- Fix: deleted the VM and recreated it with the option unchecked; installed manually with my own user.

### VM stuck in "Saved" state, storage settings locked
- Cause: the VM had been closed with Save State.
- Fix: Discard saved state (VM becomes Powered Off), then attach the ISO. Always use Power Off.

### "No bootable medium found"
- Cause: the optical drive (IDE controller) was empty and the hard disk was empty.
- Fix: attach the ISO to the IDE optical drive while the VM is Powered Off.

### Windows 10 installation stuck at 2%
- Evidence: Task Manager showed memory about 89% and disk 0%; the VM used about 1.7 GB.
- Decision: drop Windows 10 on this host and use a lighter Linux client (Xubuntu). A decision based on measurement.

### Lost the login on ubuntu-srv
- Fix: boot to GRUB, open Recovery mode, read the username with `ls /home`, and reset the password if needed (`passwd <user>`). The password is stored outside the project.

### Browser warning about the pfSense certificate
- Cause: pfSense uses a self-signed certificate, which is expected on a new firewall.
- Fix: accept the risk inside the lab only. In Firefox the "Accept the Risk and Continue" button was hidden by the small window; zooming out with Ctrl and - showed it.

## 2. Network and firewall

### Server could not ping pfSense (100% loss)
- Symptom: from ubuntu-srv, ping to 10.20.20.1 failed with 100% loss.
- Checked: address, subnet and route were correct; the neighbour table showed the pfSense MAC as REACHABLE; tcpdump on em2 showed requests and replies; ICMP checksum error counter was 0; local ufw was inactive.
- Result: a later ping worked (0% loss) without any change from me.
- Cause: not confirmed (possibly pfSense or the virtual NIC had not fully settled). Recorded as "resolved by itself".
- Lesson: measure before changing settings; checksum offload was not the cause at that time.

### SSH connection refused on the server
- Symptom: `nc` to 10.20.20.10:22 returned "Connection refused" while the firewall allowed it.
- Meaning: the packet reached the server, so the firewall was not the cause (a blocked port gives "timed out").
- Cause: the SSH service was inactive and not enabled.
- Fix: `sudo systemctl enable --now ssh`.

### Block rule was created disabled
- Symptom: the copied ping rule showed a red X and was still ICMP.
- Fix: edit it (Action: Block, Protocol: Any) and untick "Disable this rule". A Block rule normally shows a red X in the States column; a disabled rule is greyed out.

### pfSense: "is not a valid destination IP address"
- Cause: a stray character before the digits.
- Note: the mask field is enabled only when the Destination type is "Network" (with "Address or Alias" it stays locked).

### apt update failed after disabling the temporary allow-all on OPT1
- Symptom: "Temporary failure resolving 'security.ubuntu.com'".
- Cause: the server used 8.8.8.8 for DNS, and OPT1 only allows DNS to the pfSense address.
- Fix: in /etc/netplan/00-installer-config.yaml set nameservers to 10.20.20.1, then `sudo netplan apply`.
- Check: `resolvectl status` shows Current DNS Server 10.20.20.1.

### Typing mistakes that looked like network problems
- `ssh labadmain @10.20.20.10` (space before @) gave "Could not resolve hostname".
- `nc -zv -w 10.20.10.100 22` (missing timeout value) gave "timeout invalid".
- `ls ~/downloads` failed because Linux is case sensitive (`~/Downloads`).

### ubuntu-srv console stops showing typed text
- Symptom: after some time, typed commands are not displayed (they still run).
- Workaround: press Ctrl+L, or work over SSH from the client VM.

### Tools disappear from the Xubuntu client
- Cause: the client runs as a Live session, so installed packages are lost after every reboot.
- Fix: reinstall when needed (`sudo apt install -y curl nmap`). Suricata and the captures live on pfSense, so they are not affected.

## 3. Analysis (Wireshark)

### Capture downloaded inside the VM, not on Windows
- Symptom: the .pcap from pfSense was saved on the Xubuntu client, but Wireshark is installed on Windows.
- Tried: VirtualBox shared folder. It did not work (`ls /media` showed only cdrom) because Guest Additions are not installed in the Live session.
- Fix: moved the file to Windows manually and opened it there.
- Note: the pfSense Packet Capture interface defaults to WAN; select LAN (em1) to see client-to-server traffic.

## 4. Detection (Suricata)

### Suricata warning about offloading
- Symptom: yellow warning on the Suricata interface page.
- Fix: System > Advanced > Networking, tick the three "Disable hardware ... offload" boxes, reboot pfSense.
- Check: suricata.log shows "assuming checksum offloading is NOT used".

### No alert from nmap scans
- Symptom: the Alerts tab stayed empty after `nmap -sS` scans.
- Checked: suricata.log shows 5276 rules loaded and the engine started; other alerts (APT User-Agent) did appear, so detection works.
- Likely cause: the firewall drops most probes, so little traffic matched scan signatures (estimate, not confirmed).
- Decision: stop here and record it as a limit, not a failure.

### nmap command typos
- `nmap -sS 1-200 ...` (missing -p) and `-P` instead of `-p` made nmap treat 1-200 as a hostname.
- `-sS` needs sudo.

## 5. SIEM (Wazuh)

### Installer showed 10.0.2.15 instead of the lab address
- Cause: the new VM still used the default NAT adapter.
- Fix: changed Adapter 1 to Internal Network lab-vlan20 and set the static address 10.20.20.20/24 in the installer. Confirmed with `ip a` and `ip route`.

### Wazuh install froze at the indexer step
- Symptom: the all-in-one installer stopped at "Starting Wazuh indexer installation" and the VM became unresponsive; the log had no later line.
- Cause: most likely not enough RAM (the host has 7.9 GB; the VM saw about 4.4 GB; Wazuh recommends 8 GB). Estimate, not confirmed.
- Result: not retried. Wazuh is