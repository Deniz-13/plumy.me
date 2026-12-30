---
title: "Homelab Part 2: Alpine Jumpbox and pfSense Access"
date: 2026-05-20
draft: false
build:
  list: local
description: "I put a small Alpine jumpbox on the LAN side, got past the DHCP and DNS problems, and reached the pfSense UI through an SSH tunnel."
tags: ["homelab", "alpine", "jumpbox", "pfsense", "ssh", "networking"]
ShowToc: true
TocOpen: true
---

At the end of [Part 1]({{< ref "/homelab/part-1" >}}) pfSense was running but nothing lived on its LAN side. The first internal machine is a small Alpine VM that works as a jumpbox. I SSH into it from my laptop and tunnel to the web UIs inside the lab, so I don't open a port for every service.

It looked simple on paper. I got stuck in three places on Alpine and four more on the way to the pfSense UI.

```text
Laptop                 192.168.1.40
  |
home LAN / upstream router
  |
pfSense WAN            192.168.1.87
pfSense LAN            10.10.1.1
  |
Alpine jumpbox         10.10.1.50
```

## The Alpine VM

| Setting | Value |
| --- | --- |
| VM ID / name | 102 / prod-alpine |
| CPU | 1 core |
| RAM | 1 GB |
| Disk | 16 GB |
| Network | vmbr1, no VLAN tag |
| IP | 10.10.1.50/24 |

{{< slideshow >}}
  {{< slide src="../part-1/img/alpine-vm-01-general.png" caption="VM ID 102, name prod-alpine." >}}
  {{< slide src="../part-1/img/alpine-vm-02-os.png" caption="Alpine standard 3.23.4 ISO." >}}
  {{< slide src="../part-1/img/alpine-vm-03-system.png" caption="System tab at its defaults: i440fx, SeaBIOS, VirtIO SCSI." >}}
  {{< slide src="../part-1/img/alpine-vm-04-disks.png" caption="Disk: 16 GB on local-zfs." >}}
  {{< slide src="../part-1/img/alpine-vm-05-cpu.png" caption="CPU: 1 core." >}}
  {{< slide src="../part-1/img/alpine-vm-06-memory.png" caption="RAM: 1024 MB." >}}
  {{< slide src="../part-1/img/alpine-vm-07-network.png" caption="NIC on vmbr1, the LAN side of pfSense." >}}
  {{< slide src="../part-1/img/alpine-vm-08-confirm.png" caption="Summary before creating the VM." >}}
{{< /slideshow >}}

## DHCP on the pfSense LAN

Alpine needs an address, so I turned on LAN DHCP from the pfSense console (`2) Set interface(s) IP address`):

```text
LAN IP:                    10.10.1.1
Subnet bit count:          24
Upstream gateway:          empty
DHCP server on LAN:        yes
DHCP range start:          10.10.1.50
DHCP range end:            10.10.1.100
Revert web config to HTTP: yes
```

The LAN IP prompt wants `10.10.1.1`. `10.10.1.0/24` is the network address and can't be given to a host.

## Installing Alpine

The live ISO logs in as `root` with no password. `setup-alpine` does the installation and asks for the permanent root password.

### An address from the wrong network

The first address Alpine got was `192.168.1.100`. That's my home range, so the VM was talking to the router and not to pfSense. The place to look is VM → Hardware → Network Device in Proxmox: the bridge has to be `vmbr1` and the VLAN tag empty. Then I asked for a new lease without rebooting:

```sh
udhcpc -i eth0
ip a
```

This time it got the first address in the pool, `10.10.1.50`. That's the jumpbox address in the next parts of the series.

If it still hadn't received one, my next step was to take DHCP out of the picture with a temporary manual IP:

```sh
ip link set eth0 up
ip addr add 10.10.1.50/24 dev eth0
ping -c 3 10.10.1.1
ip addr del 10.10.1.50/24 dev eth0
```

If the ping answers, the network is fine and the DHCP settings are wrong. If it doesn't, the bridge or the VM's network settings are.

### The mirror step and syslinux

The installer couldn't fetch the mirror list:

```text
wget: bad address 'mirrors.alpinelinux.org'
```

`ping 8.8.8.8` and `nslookup google.com 8.8.8.8` worked, `ping google.com` didn't. The network was up but the DNS setting in `/etc/resolv.conf` wasn't sticking. I skipped the mirror step.

Skipping it came back during the disk install:

```text
ERROR: unable to select packages:
  syslinux (no such package):
    required by: world[syslinux]
```

`syslinux` is the bootloader package, and without a working repository apk can't find it. `eth0` had also gone `DOWN` in the meantime. In order:

```sh
ip link set eth0 up
setup-apkrepos
apk update
setup-disk -m sys /dev/sda
```

In `setup-apkrepos`, `f` picks the fastest mirror. I answered `y` to the community repository, because `sudo` lives there. After booting from disk, network and DNS worked normally.

### Packages and an admin user

```sh
apk add openssh sudo nano tmux curl
apk upgrade
rc-update add sshd
service sshd start

adduser admin
addgroup admin wheel
visudo
```

In `visudo` I uncommented this line:

```text
%wheel ALL=(ALL:ALL) ALL
```

{{< slideshow >}}
  {{< slide src="../part-1/img/alpine-visudo.png" caption="sudo for the wheel group. The NOPASSWD line stays commented out." >}}
{{< /slideshow >}}

## Reaching the pfSense UI

My laptop is in `192.168.1.0/24` and the pfSense LAN is `10.10.1.0/24`. Four separate things had to be fixed before the UI would open.

**1. The laptop doesn't know the way.** I told macOS to use the pfSense WAN address as the gateway for `10.10.1.0/24`:

```sh
sudo route -n add -net 10.10.1.0/24 192.168.1.87
```

**2. pfSense drops private addresses on WAN.** It assumes WAN is the internet, where packets from `192.168.x.x` shouldn't exist. My WAN is my home network, so the protection was cutting me off too. That day I used `sed` to set `<blockpriv>` and `<blockbogons>` to `0` in `config.xml`. That isn't enough, because pfSense [checks whether the tag exists, not its value](https://github.com/pfsense/pfsense/blob/master/src/etc/inc/util.inc). Both lines have to go. In the pfSense shell (option 8 on the console), open the WAN section with `viconfig`, delete them, then reload the rules:

```sh
viconfig
/etc/rc.filter_configure
```

**3. WAN has no pass rule.** pfSense denies everything arriving on WAN by default. That day I used `pfctl -f -` to load a single rule that allowed everything on WAN. It worked, but don't copy it. `pfctl -f` doesn't add a rule, it replaces the whole loaded ruleset with the file you give it. While that one line is loaded there are no other rules, NAT included, and WAN is open to anyone. The next config reload rebuilds the real rules from `config.xml` and wipes it. pfSense ships its own tool for this, and it opens only the path you need:

```sh
easyrule pass wan tcp 192.168.1.40 10.10.1.50 22
```

`easyrule` writes the rule to the config, so it survives a reload and you have to delete it from the UI when you're done. [Netgate's EasyRule page](https://docs.netgate.com/pfsense/en/latest/firewall/easyrule.html) covers the syntax. I haven't run this command on my own setup.

**4. Alpine refuses port forwarding.** SSH connected but the tunnel said `channel 3: open failed: administratively prohibited`. On Alpine, `/etc/ssh/sshd_config` needs this line:

```text
AllowTcpForwarding yes
```

```sh
sudo service sshd restart
```

I had also enabled `GatewayPorts yes` at the time. `ssh -L` doesn't need it, so leave it out.

With all four in place the tunnel came up:

```sh
ssh -L 8080:10.10.1.1:80 admin@10.10.1.50
# http://localhost:8080
```

In the setup wizard I kept the default NTP server (`2.pfsense.pool.ntp.org`), checked that the two WAN blocks from step 2 were still off, and changed the default admin password.

{{< slideshow >}}
  {{< slide src="../part-1/img/wizard-01-general.png" caption="Hostname, domain and DNS servers." >}}
  {{< slide src="../part-1/img/wizard-02-block-private.png" caption="Private and bogon blocking off on WAN." >}}
  {{< slide src="../part-1/img/wizard-03-lan.png" caption="LAN stays 10.10.1.1/24." >}}
  {{< slide src="../part-1/img/wizard-04-password.png" caption="Changing the admin password." >}}
{{< /slideshow >}}

Once I was in, I replaced the temporary fix with a permanent WAN rule: source only my MacBook (`192.168.1.40`), port only TCP/22. The destination stayed `Any`, so the MacBook can try SSH to any lab machine. I narrow the destinations in [Part 11]({{< ref "/homelab/part-11" >}}).

{{< slideshow >}}
  {{< slide src="../part-1/img/fw-wan-ssh-rule.png" caption="The permanent WAN rule: source 192.168.1.40, TCP/22, destination Any." >}}
{{< /slideshow >}}

## Checks

```sh
ssh admin@10.10.1.50
sudo whoami              # root
ping -c 2 10.10.1.1
```

SSH keys, disabling root login over SSH and fail2ban are not part of this post. They're still on my to-do list.

In [Part 3]({{< ref "/homelab/part-3" >}}) I use the UI I can finally open to define the VLANs.
