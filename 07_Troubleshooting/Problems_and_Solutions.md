# Problems and Solutions

## Template
### Problem
### Environment
### Investigation
### Cause
### Fix
### Verification
### Lesson learned
## pfSense installation failed twice ("Failed to commit the file system changes")
- Symptom: the installer reported failure after downloading packages.
- Evidence: console output showed "Timeout was reached" while fetching package 18 of 179 from pkg.pfsense.org.
- Checks: ping 8.8.8.8 from the installer shell worked (0% loss, ~80 ms); DNS resolution from that shell failed.
- Fix: retried the installation on a stable connection; it completed. Probable cause: unstable download (Wi-Fi).
- Note: /tmp/install-log.txt is lost on reboot, so read it before restarting if you need it.

## VM rebooted into the installer after a successful install
- Cause: the installer ISO was still attached, so VirtualBox booted from it.
- Fix: remove the ISO from Settings > Storage (or put Hard Disk first in the boot order). Do not choose Install again.

## Unattended install ran by itself on the first ubuntu-srv VM
- Cause: "Proceed with Unattended Installation" was left enabled in the VirtualBox new-VM wizard.
- Effect: the VM was installed with the default vboxuser account.
- Fix: deleted the VM and recreated it with the option unchecked; installed manually with my own user.

## VM stuck in "Saved" state, storage settings locked
- Cause: the VM had been closed with Save State.
- Fix: Discard saved state (VM becomes Powered Off), then attach the ISO. Use Power Off instead of Save State.

## ISO would not attach / VM said "No bootable medium found"
- Cause: the optical drive was empty (IDE controller) and the VM was in Saved state.
- Fix: attach the ISO to the IDE optical drive while the VM is Powered Off.

## Windows 10 installation stuck at 2%
- Evidence: Task Manager showed memory ~89% and disk 0%; VirtualBox VM using ~1.7 GB.
- Decision: abandon Windows 10 for this host; use a lighter Linux client.


### SSH not working on the server
- Symptom: nc to port 22 returned "Connection refused" while the firewall allowed it.
- Cause: the SSH service was inactive and not enabled.
- Fix: sudo systemctl enable --now ssh
- Note: the server username is labadmain.

### Block rule showed as disabled
- Symptom: the copied ping rule was disabled and still set to ICMP.
- Fix: edit it (Action: Block, Protocol: Any) and untick "Disable this rule".

### pfSense address validation error
- Symptom: "is not a valid destination IP address".
- Cause: a stray character before the digits. Also, switching Destination to "Network" is what enables the mask field.
### SSH connection refused on the server
- Symptom: nc to 10.20.20.10:22 returned "Connection refused" while the firewall allowed it.
- Meaning: the packet reached the server; the firewall was not the cause.
- Cause: the ssh service was inactive and not enabled.
- Fix: sudo systemctl enable --now ssh
- Note: server username is labadmain.

### Block rule was created disabled
- Symptom: the copied ping rule showed a red X and was still ICMP.
- Fix: edit it (Action: Block, Protocol: Any) and untick "Disable this rule".

### pfSense: "is not a valid destination IP address"
- Cause: a stray character before the digits.
- Note: the mask field is enabled only when Destination type is "Network".

### Typing mistakes that looked like network problems
- "ssh labadmain @10.20.20.10" (space before @) gave "Could not resolve hostname".
- "nc -zv -w 10.20.10.100 22" (missing timeout value) gave "timeout invalid".

### apt update failed after disabling the temporary allow-all on OPT1
- Symptom: "Temporary failure resolving 'security.ubuntu.com'".
- Cause: the server used 8.8.8.8 for DNS; OPT1 only allows DNS to the pfSense address.
- Fix: in /etc/netplan/00-installer-config.yaml set nameservers to 10.20.20.1, then sudo netplan apply.
- Check: resolvectl status shows Current DNS Server 10.20.20.1.

### ubuntu-srv console stops showing typed text
- Symptom: after some time, typed commands are not displayed (they still run).
- Workaround: press Ctrl+L, or work over SSH from the client VM.

### Suricata warning about offloading
- Symptom: yellow warning on the Suricata interface page.
- Fix: System > Advanced > Networking, tick the three "Disable hardware ... offload" boxes, reboot.
- Check: suricata.log shows "assuming checksum offloading is NOT used".

### nmap command typos
- "nmap -sS 1-200 ..." (missing -p) and "-P" instead of "-p" made nmap treat 1-200 as a hostname.
- "-sS" needs sudo.