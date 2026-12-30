---
title: "Homelab Part 5: Kali and Metasploitable Target Access"
date: 2026-05-25
draft: false
build:
  list: local
description: "I imported Metasploitable from a ready-made disk image, fixed a disk that wouldn't start on ZFS, installed Kali, and made a macOS route survive reboots."
tags: ["homelab", "kali", "metasploitable", "proxmox", "pentest", "vlan", "zfs"]
ShowToc: true
TocOpen: true
---

Two machines join the PENTEST segment in this part: Kali as the attacker, and Metasploitable 2, which is vulnerable on purpose. They share a VLAN and see each other directly. Anything leaving the segment has to go through pfSense.

```text
PENTEST VLAN 40 / 10.10.40.0/24
        |-- Kali Linux          10.10.40.102
        |-- Metasploitable 2    10.10.40.100
pfSense gateway: 10.10.40.1
```

## Metasploitable: a disk, not an ISO

| Setting | Value |
| --- | --- |
| VM ID / name | 104 / vuln-metasploitable |
| CPU | 1 vCPU |
| RAM | 1 GB |
| Disk | 32 GB, local-zfs |
| Network | vmbr1, VLAN 40 |
| IP | 10.10.40.100 (DHCP) |

Metasploitable ships as a ready-made VMware disk, there is no ISO to install from. I created an empty VM and prepared the disk on Proxmox itself. For quick access I have this alias on the laptop:

```sshconfig
Host proxmox
    HostName 192.168.1.10
    User root
```

My first attempt was to convert the disk to `qcow2` and write it into the VM config by hand:

```bash
cd /var/lib/vz/images/104
wget https://downloads.metasploit.com/data/metasploitable/metasploitable-linux-2.0.0.zip
unzip metasploitable-linux-2.0.0.zip
cd Metasploitable2-Linux
qemu-img convert -f vmdk Metasploitable.vmdk -O qcow2 Metasploitable.qcow2
mv Metasploitable.qcow2 ../
vi /etc/pve/qemu-server/104.conf
```

```text
virtio0: local-zfs:104/Metasploitable.qcow2,iothread=1,size=32G
```

{{< slideshow >}}
  {{< slide src="../part-2/img/metas-vm-hardware.png" caption="The empty VM's hardware and the hand-written disk line." >}}
  {{< slide src="../part-2/img/metas-01-wget.png" caption="Downloading the zip on Proxmox." >}}
  {{< slide src="../part-2/img/metas-02-unzip.png" caption="Unpacking it." >}}
  {{< slide src="../part-2/img/metas-03.png" caption="Converting vmdk to qcow2." >}}
  {{< slide src="../part-2/img/metas-04.png" caption="Moving the file one directory up." >}}
  {{< slide src="../part-2/img/metas-05.png" caption="The directory that holds the VM configs." >}}
  {{< slide src="../part-2/img/metas-06.png" caption="Opening 104.conf." >}}
  {{< slide src="../part-2/img/metas-07.png" caption="The wrong line: virtio0 points to a file name." >}}
  {{< slide src="../part-2/img/metas-08-check-config.png" caption="The same line as seen in the UI." >}}
{{< /slideshow >}}

The VM didn't start:

```text
TASK ERROR: unable to parse zfs volume name '104/Metasploitable.qcow2'
```

`local-zfs` isn't a directory of files. Each disk is a ZFS volume with a name like `vm-104-disk-1`. Writing a file path there can't work, Proxmox has to import the disk as a volume:

```bash
qm importdisk 104 /var/lib/vz/images/104/Metasploitable.qcow2 local-zfs
zfs list | grep 104
```

```text
rpool/data/vm-104-disk-0    56K   880G    56K  -
rpool/data/vm-104-disk-1  1.19G   880G  1.19G  -
```

`disk-0` is the empty disk created with the VM. `disk-1` is the one with data in it, so I pointed the config there:

```text
virtio0: local-zfs:vm-104-disk-1,iothread=1,size=32G
```

{{< slideshow >}}
  {{< slide src="../part-2/img/metas-zfs-fix-01.png" caption="Importing the disk into ZFS with qm importdisk." >}}
  {{< slide src="../part-2/img/metas-zfs-fix-02.png" caption="zfs list: the volume with data is vm-104-disk-1." >}}
  {{< slide src="../part-2/img/metas-zfs-fix-03.png" caption="The corrected virtio0 line in 104.conf." >}}
{{< /slideshow >}}

`qm importdisk` accepts the vmdk directly too, so the `qemu-img` step wasn't needed. Once the VM was up I checked its web page through the jumpbox:

```bash
ssh -L 8081:10.10.40.100:80 admin@10.10.1.50
# http://localhost:8081
```

## Kali

| Setting | Value |
| --- | --- |
| VM ID / name | 105 / prod-kali |
| CPU | 4 vCPU (2 sockets × 2 cores) |
| RAM | 4 GB |
| Disk | 64 GB, local-zfs |
| Network | vmbr1, VLAN 40 |
| IP | 10.10.40.102 (DHCP) |

Kali is a normal ISO install: default partitioning on one disk, Xfce, and the default tool set.

{{< slideshow >}}
  {{< slide src="../part-2/img/kali-vm-config.png" caption="Kali VM summary: vmbr1, VLAN tag 40." >}}
  {{< slide src="../part-2/img/kali-install-01.png" caption="Graphical install." >}}
  {{< slide src="../part-2/img/kali-install-02.png" caption="Hostname: kali." >}}
  {{< slide src="../part-2/img/kali-install-03.png" caption="Creating the user." >}}
  {{< slide src="../part-2/img/kali-install-04.png" caption="Setting the password." >}}
  {{< slide src="../part-2/img/kali-install-05.png" caption="Guided partitioning, entire disk." >}}
  {{< slide src="../part-2/img/kali-install-06.png" caption="All files in one partition." >}}
  {{< slide src="../part-2/img/kali-install-07.png" caption="Result: 65 GB ext4 and 3.5 GB swap." >}}
  {{< slide src="../part-2/img/kali-install-08.png" caption="Confirming the disk write." >}}
  {{< slide src="../part-2/img/kali-install-09.png" caption="Xfce and the default tools." >}}
  {{< slide src="../part-2/img/kali-install-10.png" caption="Installing GRUB." >}}
  {{< slide src="../part-2/img/kali-install-11.png" caption="GRUB goes to /dev/sda." >}}
  {{< slide src="../part-2/img/kali-install-12.png" caption="Installation finished." >}}
  {{< slide src="../part-2/img/kali-install-13.png" caption="First login screen." >}}
{{< /slideshow >}}

To check from Kali that the two machines see each other:

```bash
ip addr
ping -c 3 10.10.40.1
ping -c 3 10.10.40.100
nmap -sV 10.10.40.100
```

## The route that didn't survive a reboot

After a day of everything working I came back to the lab and couldn't reach a single machine:

```text
ssh: connect to host 10.10.1.50 port 22: Operation timed out
```

Nothing had changed on pfSense. The problem was my laptop: `netstat -rn | grep 10.10` came back empty. On macOS a route added with `route add` lives only in the running system and is gone after a reboot.

This time I used a `/16`, so one line covers LAN and all seven VLANs. To make it permanent I wrote a LaunchDaemon that runs the command at boot, `/Library/LaunchDaemons/com.homelab.route.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.homelab.route</string>
    <key>ProgramArguments</key>
    <array>
        <string>/sbin/route</string>
        <string>-n</string>
        <string>add</string>
        <string>-net</string>
        <string>10.10.0.0/16</string>
        <string>192.168.1.87</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

```bash
plutil -lint /Library/LaunchDaemons/com.homelab.route.plist
sudo chown root:wheel /Library/LaunchDaemons/com.homelab.route.plist
sudo chmod 644 /Library/LaunchDaemons/com.homelab.route.plist
sudo launchctl load /Library/LaunchDaemons/com.homelab.route.plist
netstat -rn | grep 10.10
# 10.10/16   192.168.1.87   UGSc   en0
```

`launchctl load` is the old syntax, the current form is `sudo launchctl bootstrap system <plist>`. If you added the route by hand first, a `File exists` message is normal. The daemon runs once at boot, and if the network isn't ready at that moment the route may not be added, so I check with `netstat` after a reboot.

I remove this daemon in [Part 8]({{< ref "/homelab/part-8" >}}) when I move to Tailscale. Away from home, the same route breaks things.

Attacker and target are ready, but nothing sees what passes between them. In [Part 6]({{< ref "/homelab/part-6" >}}) I install Wazuh.
