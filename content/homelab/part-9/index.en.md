---
title: "Homelab Part 9: Malware Analysis Segment with FLARE-VM and REMnux"
date: 2026-05-29T12:00:00+03:00
draft: false
build:
  list: local
description: "FLARE-VM and REMnux for malware analysis in VLAN 99. The order for switching Defender off, a REMnux disk that wouldn't boot, and an INetSim plan I haven't tested yet."
tags: ["homelab", "malware-analysis", "flare-vm", "remnux", "inetsim", "proxmox", "isolation"]
ShowToc: true
TocOpen: true
---

Everywhere else in the lab I work to get a machine onto the network. VLAN 99 is the reverse: the machines where I'll run malware must not reach the internet or any other VLAN.

There are two of them. FLARE-VM is the Windows machine where the sample runs. REMnux is the Linux machine that will answer its traffic.

```text
FLARE-VM 10.10.99.20
        |  gateway + DNS
        v
REMnux 10.10.99.10
        |
   (no gateway)
```

FLARE uses REMnux as its gateway and DNS, not pfSense. The gateway field on REMnux stays empty. When the malware asks for an address, REMnux will answer, and the packet has nowhere else to go.

There's no Wazuh agent here either. An agent keeps a connection to Wazuh open all the time, and I don't want an outgoing channel on a network that should be closed. Some malware also changes its behavior when it sees a monitoring tool. I'll watch from inside the machine with Procmon and ProcDOT, and from REMnux for the network side.

## FLARE-VM

| Setting | Value |
| --- | --- |
| VM ID / name | 110 / lab-flarevm |
| OS | Windows 10 22H2 |
| CPU | 6 vCPU (2 sockets × 3 cores) |
| RAM | 16 GB |
| Disk | 128 GB |
| Firmware | UEFI, q35 |
| Network | vmbr1 |

FLARE-VM isn't a ready-made image. It's an install script that runs on top of a clean Windows. The script downloads its tools from the internet, so isolation has to come last. In the screen below the network card has no VLAN tag, and the machine goes out through the lab LAN during the install. Before running any sample in it, the card has to get tag `99`.

Windows Setup doesn't see the disk, because the disk is on VirtIO SCSI. I pointed it to `amd64\w10\vioscsi.inf` on the VirtIO ISO, and after Windows booted I installed the `virtio-win-gt-x64` package from the same ISO.

{{< slideshow >}}
  {{< slide src="../part-5/img/flare-vm-desktop.png" caption="lab-flarevm hardware: 6 vCPU, 16 GB RAM, vmbr1, no tag." >}}
  {{< slide src="../part-5/img/flare-vm-virtio-drivers.png" caption="Picking the VirtIO SCSI driver during setup." >}}
  {{< slide src="../part-5/img/flare-vm-driver-install.png" caption="Installing the remaining VirtIO drivers on the desktop." >}}
{{< /slideshow >}}

### Turning off updates and Defender

FLARE's tools look malicious to Defender. If it stays on, it can delete files in the middle of the install. In order:

1. `gpedit.msc` → **Windows Update → Configure Automatic Updates** → Disabled
2. Resource Monitor, `MsMpEng.exe` → **Suspend Process**
3. Windows Security: real-time, cloud-delivered and sample submission → off
4. `gpedit.msc` → **Turn off real-time protection** → Enabled
5. `gpedit.msc` → **Turn off Microsoft Defender Antivirus** → Enabled
6. Reboot

This is for this VM only. Don't do it on a Windows you use every day.

{{< slideshow >}}
  {{< slide src="../part-5/img/flare-vm-disable-updates.png" caption="Opening gpedit.msc." >}}
  {{< slide src="../part-5/img/flare-vm-security-settings.png" caption="Configure Automatic Updates → Disabled." >}}
  {{< slide src="../part-5/img/flare-vm-disable-tamper.png" caption="Suspending MsMpEng.exe, which is Defender itself." >}}
  {{< slide src="../part-5/img/flare-vm-install-script.png" caption="Three protections off in Windows Security." >}}
  {{< slide src="../part-5/img/flare-vm-installer-running.png" caption="Turn off real-time protection → Enabled." >}}
  {{< slide src="../part-5/img/flare-vm-reboot.png" caption="Turn off Microsoft Defender Antivirus → Enabled, then a reboot." >}}
{{< /slideshow >}}

I took a snapshot named `clean-windows-before-flare` so I could come back if something went wrong. The install itself runs in an administrator PowerShell, following the steps in the [FLARE-VM repository](https://github.com/mandiant/flare-vm):

```powershell
cd $env:USERPROFILE\Desktop
(New-Object net.webclient).DownloadFile(
  'https://raw.githubusercontent.com/mandiant/flare-vm/main/install.ps1',
  "$([Environment]::GetFolderPath('Desktop'))\install.ps1"
)
Unblock-File .\install.ps1
Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force
.\install.ps1
```

{{< slideshow >}}
  {{< slide src="../part-5/img/flare-vm-installed.png" caption="The FLARE-VM desktop. INTERNET ENABLED on the wallpaper means isolation is still to come." >}}
{{< /slideshow >}}

When it finished I took the second snapshot: `clean-flare-installed`.

## REMnux

| Setting | Value |
| --- | --- |
| VM ID / name | 111 / lab-remnux |
| CPU | 4 vCPU (2 sockets × 2 cores) |
| RAM | 8 GB |
| Disk | 128 GB |
| Network | vmbr1, VLAN 99 |

[REMnux](https://remnux.org) comes as an already installed disk image. Proxmox can only import such an image into an existing VM, so I created an empty one without an ISO first, and then, in the host's shell:

```bash
mkdir -p /var/lib/vz/images/remnux
cd /var/lib/vz/images/remnux
curl -L -C - --progress-bar -o remnux.qcow2 "<REMNUX_QCOW2_URL>"
qm importdisk 111 /var/lib/vz/images/remnux/remnux.qcow2 local-zfs
```

REMnux didn't come up when I started the VM. It was trying to boot from CD-ROM and the network. The imported disk wasn't attached, it sat on the Hardware page as "Unused Disk". I attached it and put it first in the boot order:

```bash
qm set 111 --scsihw virtio-scsi-pci
qm set 111 --scsi1 local-zfs:vm-111-disk-1
qm set 111 --boot order=scsi1
```

{{< slideshow >}}
  {{< slide src="../part-5/img/remnux-empty-vm-confirm.png" caption="The empty VM before the import: VLAN 99, no ISO." >}}
  {{< slide src="../part-5/img/remnux-attach-unused-disk.png" caption="Attaching the unused disk as SCSI 1." >}}
  {{< slide src="../part-5/img/remnux-first-boot.png" caption="REMnux is up." >}}
{{< /slideshow >}}

## A VLAN tag isn't isolation

VLAN 99 has a leg on pfSense, and at this stage the wide pass rule from the build phase is still there. The tag separates the traffic but doesn't stop it. What stops it is the rules in [Part 11]({{< ref "/homelab/part-11" >}}).

The other option is to keep VLAN 99 off pfSense entirely. On a Proxmox bridge that connects to neither a physical card nor pfSense, a packet has no way out, and a mistake in a firewall rule can't change that:

```text
auto vmbr99
iface vmbr99 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

I built it with `vmbr1` and tag 99. Moving to `vmbr99` before the first real sample would be safer, since these two machines only need to talk to each other.

## INetSim, not tested yet

INetSim runs fake versions of services like DNS and HTTP. When the malware looks up a domain it will always get REMnux's address, and when it connects it will find a fake web server. The network settings I'm planning:

| Machine | IP | Gateway | DNS |
| --- | --- | --- | --- |
| FLARE-VM | 10.10.99.20/24 | 10.10.99.10 | 10.10.99.10 |
| REMnux | 10.10.99.10/24 | empty | 127.0.0.1 |

On REMnux, `/etc/inetsim/inetsim.conf`:

```text
service_bind_address    10.10.99.10
dns_default_ip          10.10.99.10
```

```bash
sudo systemctl restart inetsim
```

The checks I'll run on FLARE before the first sample, and what I expect:

```powershell
ping 10.10.99.10            # REMnux: OK
nslookup microsoft.com      # 10.10.99.10
curl.exe http://example.com # INetSim page
ping 8.8.8.8                # timeout
ping 10.10.10.99            # Wazuh: timeout
```

I'll take a snapshot before each sample and go back to the clean state after the analysis. Cleaning up by hand wouldn't tell me what a sample left behind.

[Part 10]({{< ref "/homelab/part-10" >}}) adds a Windows domain to the lab: Active Directory, DNS and DHCP.
