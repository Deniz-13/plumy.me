---
title: "Homelab Part 1: Proxmox and pfSense Foundation"
date: 2026-05-19
draft: false
build:
  list: local
description: "Post-install fixes on Proxmox, an internal bridge with no way out, and the pfSense VM that carries all lab traffic."
tags: ["homelab", "proxmox", "pfsense", "networking", "virtualization"]
ShowToc: true
TocOpen: true
---

I have one physical machine running Proxmox. Windows, Docker, Wazuh, Kali and the honeypot will all land on it as VMs. Before any of them I set up the network: a separate bridge for the lab, and a pfSense VM between that bridge and my home network.

At the end of this part the lab has exactly one VM, the firewall.

```text
Internet / home router
        |
      vmbr0                         192.168.1.0/24
        |
  pfSense WAN   vtnet0              192.168.1.87/24
  pfSense LAN   vtnet1              10.10.1.1/24
        |
      vmbr1     VLAN-aware, no bridge port, no Proxmox IP
        |
 future lab VLANs
```

{{< slideshow >}}
  {{< slide src="img/topology-initial-sketch.png" caption="The first sketch, before Metasploitable and the VLAN numbers were added." >}}
  {{< slide src="img/topology.png" caption="Target topology: pfSense in the middle, each job in its own VLAN." >}}
{{< /slideshow >}}

## First login and repositories

My first login to the web UI failed with `Login Failed`. I was typing the hostname into the username field. The right combination is user `root`, realm `Linux PAM standard authentication`, and the root password set during installation.

The next one came from `apt-get update`:

```text
TASK ERROR: command 'apt-get update' failed: exit code 100
```

Proxmox points at the paid enterprise repository by default, and without a subscription the request is refused. I commented out the enterprise and Ceph repositories and added the no-subscription one. Mine is Proxmox 9 (trixie):

```bash
sed -i 's/^/#/' /etc/apt/sources.list.d/pve-enterprise.sources
sed -i 's/^/#/' /etc/apt/sources.list.d/ceph.sources

echo "deb http://download.proxmox.com/debian/pve trixie pve-no-subscription" \
  >> /etc/apt/sources.list

apt update && apt dist-upgrade -y
```

On Proxmox 8 (bookworm) the repository files end in `.list`:

```bash
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/ceph.list

echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  >> /etc/apt/sources.list

apt update && apt dist-upgrade -y
```

The "No valid subscription" popup at login blocks nothing, clicking **OK** is enough.

## A separate bridge for the lab

The installer ties `vmbr0` to the physical NIC, which means my home network. I didn't want lab machines there, so I created a second bridge called `vmbr1`:

```text
System -> Network -> Create -> Linux Bridge
Name:          vmbr1
IPv4/CIDR:     empty
Bridge ports:  empty
VLAN aware:    enabled
Comment:       LAB LAN
```

Both empty fields are empty on purpose. Without a bridge port, `vmbr1` has no direct path to the physical network. Without an IP, the Proxmox host has no address on the lab side. If it had one, every lab VM could try to reach the hypervisor. The VLAN aware box is there for the tags in Part 3.

{{< slideshow >}}
  {{< slide src="img/bridge-01-overview.png" caption="Starting point: only nic0 and the vmbr0 attached to it." >}}
  {{< slide src="img/bridge-03-create.png" caption="Creating vmbr1: no IP, no bridge port, VLAN aware on." >}}
{{< /slideshow >}}

## The pfSense VM

| Setting | Value |
| --- | --- |
| VM ID / name | 101 / prod-firewall |
| CPU | 2 cores |
| RAM | 2 GB |
| Disk | 32 GB, local-zfs |
| NIC 1 | vmbr0, VirtIO (WAN) |
| NIC 2 | vmbr1, VirtIO (LAN) |

The VM wizard adds one NIC. I added the second from the Hardware tab after the VM existed. Order matters here: the first NIC shows up in pfSense as `vtnet0` and the second as `vtnet1`.

{{< slideshow >}}
  {{< slide src="img/pfsense-vm-01-general.png" caption="VM ID 101, name prod-firewall." >}}
  {{< slide src="img/pfsense-vm-02-os.png" caption="Selecting the Netgate installer ISO." >}}
  {{< slide src="img/pfsense-vm-03-system.png" caption="Disk: 32 GB on local-zfs." >}}
  {{< slide src="img/pfsense-vm-04-disks.png" caption="CPU: 1 socket, 2 cores." >}}
  {{< slide src="img/pfsense-vm-05-cpu.png" caption="RAM: 2048 MB." >}}
  {{< slide src="img/pfsense-vm-06-memory.png" caption="First NIC on vmbr0, this becomes WAN." >}}
  {{< slide src="img/pfsense-vm-07-network.png" caption="Summary before creating the VM." >}}
  {{< slide src="img/bridge-02-add-nic.png" caption="Adding the second NIC from the Hardware tab, vmbr1 becomes LAN." >}}
{{< /slideshow >}}

## Installing pfSense

I kept most installer defaults. At the subscription prompt I picked **Install CE**. The filesystem is ZFS, and with a single disk the pool type is Stripe.

```text
Edition:           pfSense CE 2.8.1
Filesystem:        ZFS
Pool type:         Stripe
Partition scheme:  GPT
WAN:               vtnet0 (DHCP)
LAN:               vtnet1
```

{{< slideshow >}}
  {{< slide src="img/pfsense-install-01-copyright.png" caption="Netgate Installer license screen." >}}
  {{< slide src="img/pfsense-install-02.png" caption="Choosing Install pfSense." >}}
  {{< slide src="img/pfsense-install-03.png" caption="The installer downloads packages, so it asks for network settings first." >}}
  {{< slide src="img/pfsense-install-04.png" caption="vtnet0 as WAN." >}}
  {{< slide src="img/pfsense-install-05.png" caption="WAN gets its address over DHCP." >}}
  {{< slide src="img/pfsense-install-06.png" caption="vtnet1 as LAN." >}}
  {{< slide src="img/pfsense-install-07.png" caption="LAN defaults to 192.168.1.1/24, the same range as my home network. It changes after install." >}}
  {{< slide src="img/pfsense-install-08-iface.png" caption="Assignment summary: LAN vtnet1, WAN vtnet0." >}}
  {{< slide src="img/pfsense-install-09.png" caption="No Plus subscription, Install CE." >}}
  {{< slide src="img/pfsense-install-10.png" caption="ZFS and GPT." >}}
  {{< slide src="img/pfsense-install-11.png" caption="Single disk, Stripe." >}}
  {{< slide src="img/pfsense-install-12-disk.png" caption="Selecting the 32 GB da0 disk." >}}
  {{< slide src="img/pfsense-install-13.png" caption="Confirming that the disk will be wiped." >}}
  {{< slide src="img/pfsense-install-14-version.png" caption="Version: 2.8.1." >}}
  {{< slide src="img/pfsense-install-15-post.png" caption="Network settings copied to the installed system." >}}
  {{< slide src="img/pfsense-install-16.png" caption="Installation done, reboot." >}}
{{< /slideshow >}}

The installer had given LAN `192.168.1.1/24`. My home network is also `192.168.1.0/24`, so WAN and LAN were sitting in the same range. After the first boot I changed LAN from the console menu with `2) Set interface(s) IP address`:

```text
LAN IPv4 address: 10.10.1.1
Subnet:           24
Gateway on LAN:   empty
```

{{< slideshow >}}
  {{< slide src="img/pfsense-console-menu.png" caption="Console after the change: WAN 192.168.1.87/24, LAN 10.10.1.1/24." >}}
{{< /slideshow >}}

## Checks

On the Proxmox side I looked at these:

```bash
pveversion
ip addr show vmbr1
qm config 101
```

The `vmbr1` output should have no `inet` line. In `qm config 101`, `net0` should point to `vmbr0` and `net1` to `vmbr1`.

Nothing lives on the LAN side yet, so I can't open the pfSense web UI either. In [Part 2]({{< ref "/homelab/part-2" >}}) I put a small Alpine VM there and reach the UI through it.
