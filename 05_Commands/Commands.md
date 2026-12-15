# Commands

Commands used in the lab, grouped by where they run. Replace values in `<...>` with your own. No passwords appear in this file.

## 1. Git (Windows PowerShell, inside the project folder)

```
cd D:\Network_Security_Home_Lab
git init                                 # start a new repository
git status                               # show file state (modified, staged, clean)
git add .                                # stage all changes
git add file1 file2                      # stage only specific files (safer)
git commit -m "message"                  # save the change in project history
git push                                 # upload commits to GitHub
git log --oneline -3                     # last 3 commits
git remote -v                            # show the GitHub address
git fetch                                # ask GitHub for the latest state without changing files
git diff                                 # differences in modified files
git --no-pager diff --stat               # summary: lines changed per file
git diff --cached                        # differences in staged files
git --version                            # check Git is installed
```

One-time identity setup on a machine:

```
git config --global user.name "<name>"
git config --global user.email "<email>"
git config --global --list
```

Download the project on a new machine:

```
cd D:\
git clone https://github.com/HAMZAmohse/Network_Security_Home_Lab.git
```

Usual routine: `git status`, `git add <files>`, `git commit -m "..."`, `git push`, `git status`.

## 2. Windows host checks (PowerShell)

```
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, VirtualizationFirmwareEnabled
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)    # RAM in GB
Get-Volume | Where-Object DriveLetter | Select-Object DriveLetter, @{n='Free_GB';e={[math]::Round($_.SizeRemaining/1GB,1)}}, @{n='Total_GB';e={[math]::Round($_.Size/1GB,1)}}
Get-PSDrive D                            # free space on drive D
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model
Get-CimInstance Win32_PhysicalMemoryArray | Select-Object MemoryDevices, @{n='Max_GB';e={$_.MaxCapacity/1MB}}
Get-CimInstance Win32_PhysicalMemory | Select-Object BankLabel, @{n='Size_GB';e={$_.Capacity/1GB}}, Speed
```

Hypervisor and Windows features (the feature check needs PowerShell as Administrator):

```
systeminfo | findstr /i "hypervisor virtualization"
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object VirtualizationBasedSecurityStatus, SecurityServicesRunning
Get-WindowsOptionalFeature -Online | Where-Object { $_.FeatureName -match "Hyper-V$|VirtualMachinePlatform|HypervisorPlatform|Containers-DisposableClientVM" } | Select-Object FeatureName, State
wsl --status
```

Installed software and network:

```
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\* | Where-Object DisplayName -match "VirtualBox|VMware|Hyper-V" | Select-Object DisplayName, DisplayVersion
Get-NetIPConfiguration | Where-Object { $_.IPv4DefaultGateway } | Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway
Test-Path "C:\Program Files\Git\cmd\git.exe"
code --version
code .                                   # open the current folder in VS Code
```

## 3. Files and folders (PowerShell)

```
New-Item -ItemType Directory -Path "D:\VirtualBox_VMs"
Rename-Item -Path D:\old -NewName new
Remove-Item "<path>\<file>"
Move-Item "D:\Downloads\<file>.iso" "D:\VirtualBox_VMs\"
Get-ChildItem D:\VirtualBox_VMs
Get-ChildItem D:\VirtualBox_VMs -Filter *.iso | Select-Object Name, @{n='Size_GB';e={[math]::Round($_.Length/1GB,2)}}
Get-ChildItem C:\Users,D:\ -Recurse -Filter *.iso -ErrorAction SilentlyContinue | Select-Object FullName, @{n='Size_GB';e={[math]::Round($_.Length/1GB,2)}}
```

Unzip a .gz file (used for the pfSense installer ISO):

```
$src = "D:\Downloads\netgate-installer-v1.2-RELEASE-amd64.iso.gz"
$dst = "D:\VirtualBox_VMs\netgate-installer-v1.2-RELEASE-amd64.iso"
$in = [IO.File]::OpenRead($src)
$gz = New-Object IO.Compression.GzipStream($in, [IO.Compression.CompressionMode]::Decompress)
$out = [IO.File]::Create($dst)
$gz.CopyTo($out)
$out.Close(); $gz.Close(); $in.Close()
```

## 4. VBoxManage (VirtualBox command line, from PowerShell)

```
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" --version
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showvminfo ubuntu-srv --machinereadable | Select-String -Pattern '^(memory|cpus|nic1|intnet1|nic2|boot1|boot2)='
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" storageattach ubuntu-srv --storagectl "IDE" --port 0 --device 0 --type dvddrive --medium "D:\VirtualBox_VMs\ubuntu-26.04.1-live-server-amd64.iso"
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" modifyvm ubuntu-srv --boot1 dvd --boot2 disk --boot3 none --boot4 none
```

- `showvminfo`: show key VM settings (RAM, CPU, network). Read only.
- `storageattach`: attach an ISO to the optical drive. VM must be powered off.
- `modifyvm --boot...`: set the boot order. VM must be powered off.

## 5. pfSense

Console menu (type the number in the main pfSense menu):

| Number | Function | Used for |
|---|---|---|
| 1 | Assign Interfaces | em0 as WAN, em1 as LAN, em2 as OPT1 |
| 2 | Set interface IP address | OPT1 address (10.20.20.1/24), LAN and DHCP |
| 5 | Reboot system | restart |
| 6 | Halt system | safe shutdown (then y) |
| 7 | Ping host | connectivity test from pfSense |
| 8 | Shell | FreeBSD command line |

Inside the shell (option 8):

```
tcpdump -ni em2 icmp                     # show ping packets crossing em2 (servers room); stop with Ctrl+C
```

Web interface paths (https://10.20.10.1):

```
Firewall > Rules > LAN / OPT1                          # firewall rules
Diagnostics > Packet Capture                           # capture traffic (interface LAN, then Download)
System > Package Manager > Available Packages          # install Suricata
Services > Suricata > Interfaces / Alerts / Logs View  # IDS status, alerts and logs
System > Advanced > Networking                         # disable hardware offloading
```

## 6. pfSense installer shell (used while troubleshooting the failed install)

```
tail -n 40 /tmp/install-log.txt          # last 40 lines of the install log
gpart show                               # disks and partitions
ifconfig em0 | grep ether                # MAC address of the card
ping -c 4 8.8.8.8                        # internet test
ping -c 4 pkg.pfsense.org                # DNS test
reboot
```

Read the log before `reboot`; it is erased on restart.

## 7. Linux: client (client-xubuntu) and server (ubuntu-srv)

Network and reachability:

```
ip a                                     # interface addresses
ip route                                 # routing table (default via 10.20.20.1 on the server)
ip neigh                                 # ARP table (neighbours seen on the network)
ip -s link show enp0s3                   # packet counters
ping -c 3 10.20.20.10                    # 3 ping requests
nc -zv -w 3 10.20.20.10 22               # test TCP port 22 (3 second timeout)
nc -zv -w 3 10.20.20.10 3389             # blocked port: expect "timed out"
curl -sI https://google.com | head -1    # fetch headers, first line (HTTP/2 301 = web works)
nstat -az | grep -i Echo                 # ICMP counters
sudo ufw status                          # local firewall state
```

Renew a DHCP address (client):

```
nmcli device disconnect enp0s3
nmcli device connect enp0s3
```

Remote login (no space before the @):

```
ssh labadmain@10.20.20.10
```

DNS and network configuration (server):

```
resolvectl status                                      # which DNS server the machine uses
nslookup google.com 10.20.20.1                         # ask a specific DNS server for a name
sudo cat /etc/netplan/00-installer-config.yaml         # read the network config (needs sudo)
sudo nano /etc/netplan/00-installer-config.yaml        # edit (Ctrl+O, Enter to save; Ctrl+X to exit)
sudo netplan apply                                     # apply the new network config
```

Services, packages and system checks:

```
systemctl status ssh                     # is the SSH service running?
sudo systemctl enable --now ssh          # start SSH now and at every boot
sudo apt update                          # refresh the package list
sudo apt install -y curl nmap            # on the Live client, tools are lost after every reboot
free -h                                  # memory usage
df -h /                                  # disk usage of the root partition
sudo poweroff                            # shut down
```

Port scan used for the Suricata test (needs sudo for -sS; -p must be lowercase):

```
sudo nmap -sS -p 1-200 10.20.20.10
sudo nmap -T4 -p 1-1000 10.20.20.10
```

Accounts and Recovery mode (used when the server username was forgotten):

```
passwd <username>                        # reset a password
ls /home                                 # find the username
grep '/home' /etc/passwd                 # find the username (second method)
mount -o remount,rw /                    # make the disk writable in Recovery mode
```

## 8. Wireshark (Windows host)

Display filters used on the pfSense capture:

```
ip.addr == 10.20.20.10                   # only traffic to or from the server
dns                                      # DNS packets
```

## 9. Wazuh (attempted, not completed)

Run on wazuh-srv. The installer stopped at the indexer step and the VM became unresponsive.

```
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh   # check the version on documentation.wazuh.com first
sudo bash ./wazuh-install.sh -a                             # all-in-one install
sudo tail -n 20 /var/log/wazuh-install.log                  # last lines of the install log
sudo bash ./wazuh-install.sh -u                             # uninstall / clean up
```

## 10. Keyboard shortcuts

| Shortcut | Use |
|---|---|
| Right Ctrl | release mouse and keyboard from the VM window |
| Ctrl + Alt + T | open Terminal in Xubuntu |
| Ctrl + F | search inside a Firefox page |
| Ctrl and - | zoom the page out |
| Alt + F1 / Alt + F2 | switch between console screens |
| Shift or Esc at boot | open the GRUB menu |
| Ctrl + C | stop a running command |
| Ctrl + L | redraw the terminal screen |
| Ctrl + Shift + Esc | open Task Manager in Windows |

## 11. Mistakes that caused errors

- `ssh labadmain @10.20.20.10` (space before @) gave "Could not resolve hostname".
- `nc -zv -w 10.20.10.100 22` (missing timeout value) gave "timeout invalid".
- `nmap -sS 1-200 ...` (missing -p) or `-P` instead of `-p` made nmap treat 1-200 as a hostname.
- `-sS` scans need `sudo`.
- Linux is case sensitive: `~/Downloads`, not `~/downloads`.

## 12. Rule

After any command that changes something, confirm the result with a read command (such as `git status` or `ip a`) before continuing. Never write passwords in commands saved in project files.