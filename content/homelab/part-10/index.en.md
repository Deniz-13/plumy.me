---
title: "Homelab Part 10: Active Directory, DNS, DHCP, and Domain Join"
date: 2026-05-31T00:00:00+03:00
draft: false
build:
  list: local
description: "The ad.plumy.lab domain on Windows Server 2022, DHCP moved from pfSense to Windows, the first client joined to the domain, and Wazuh agents on both Windows machines."
tags: ["homelab", "active-directory", "windows-server", "dns", "dhcp", "pfsense", "vlan"]
ShowToc: true
TocOpen: true
---

So far the lab had no Windows side. In company networks, users, passwords and permissions mostly live in Active Directory, so attack and detection tests need a domain to look anything like the real thing.

In this part I set up a domain controller, hand DNS and DHCP to it, and join a Windows client to the domain.

```text
VLAN 20 MANAGEMENT   prod-winserver 10.10.20.20  (AD DS, DNS, DHCP)
VLAN 60 CLIENT       client1        10.10.60.100 (DHCP)
pfSense              routing + DHCP relay -> 10.10.20.20
```

## Windows Server

| Setting | Value |
| --- | --- |
| VM ID / name | 108 / prod-winserver |
| OS | Windows Server 2022 Standard Evaluation |
| CPU | 2 vCPU (2 sockets × 1 core) |
| RAM | 4 GB |
| Disk | 128 GB |
| Firmware | UEFI, q35 |
| Network | vmbr1, VLAN 20 |
| IP | 10.10.20.20 (static) |

I chose **Desktop Experience** in the installer. Server Core takes less space but makes you do everything with commands. While learning AD for the first time I wanted to see Server Manager and the DNS and DHCP windows.

For the disk driver I pointed setup to `amd64\2k22\viostor.inf` on the VirtIO ISO.

{{< slideshow >}}
  {{< slide src="img/winserver-vm-confirm-upper.png" caption="VM summary, upper half: 2 vCPU, UEFI." >}}
  {{< slide src="../part-6/img/winserver-vm-confirm.png" caption="VM summary, lower half: 4 GB RAM, VLAN 20." >}}
  {{< slide src="../part-6/img/windows-server-desktop-experience.png" caption="Standard Evaluation, Desktop Experience." >}}
  {{< slide src="img/winserver-virtio-driver.png" caption="The VirtIO disk driver for Windows Server 2022." >}}
  {{< slide src="img/winserver-disk-partitions.png" caption="Partitions on the 128 GB disk." >}}
  {{< slide src="img/winserver-first-logon.png" caption="First logon, Administrator." >}}
{{< /slideshow >}}

Before installing any role I gave it a static IP and rebooted. Everyone in the domain will point to this address, and changing it later would be painful.

The DNS field has two stages. While the server had no DNS role yet, I set `1.1.1.1` and `8.8.8.8` so it could reach the internet. Once the role is installed, it has to point to itself:

```text
IP address: 10.10.20.20
Subnet:     255.255.255.0
Gateway:    10.10.20.1
DNS:        10.10.20.20
```

{{< slideshow >}}
  {{< slide src="img/winserver-static-ip-before-ad.png" caption="Static IP. DNS is still 1.1.1.1 and 8.8.8.8 at this stage." >}}
{{< /slideshow >}}

## Active Directory and DNS

In Server Manager I installed the AD DS and DNS Server roles through **Add Roles and Features** and rebooted. Installing the role doesn't create a domain. For that you go through the **Promote this server to a domain controller** link in the notifications.

```text
Add a new forest
Root domain name:  ad.plumy.lab
NetBIOS name:      AD
Options:           DNS server, Global Catalog
```

The wizard shows a DNS delegation warning. `plumy.lab` isn't a registered domain on the internet, so there's no parent zone to find. That's fine in this lab. I rebooted once more after the promotion.

{{< slideshow >}}
  {{< slide src="../part-6/img/add-roles-installation-type.png" caption="Role-based installation." >}}
  {{< slide src="img/ad-destination-server.png" caption="Destination server 10.10.20.20." >}}
  {{< slide src="img/ad-role-selection.png" caption="Selecting AD DS and DNS Server." >}}
  {{< slide src="../part-6/img/promote-domain-controller.png" caption="The link that promotes it to a domain controller." >}}
  {{< slide src="../part-6/img/ad-new-forest.png" caption="New forest: ad.plumy.lab." >}}
  {{< slide src="../part-6/img/ad-dc-options.png" caption="DNS and Global Catalog checked." >}}
  {{< slide src="img/ad-netbios-name.png" caption="NetBIOS name AD." >}}
  {{< slide src="img/ad-role-online.png" caption="AD DS online after the reboot." >}}
  {{< slide src="../part-6/img/dns-role-online.png" caption="DNS online." >}}
{{< /slideshow >}}

### Users

I created two accounts in **Active Directory Users and Computers**. `plumy` is a regular user, and I log on to the client with it. `pAdmin` is in Domain Admins, and I use it when I change something in the domain. When I look at a record in Wazuh later, I'll be able to tell which account did the work.

I picked "Password never expires" for `plumy`. I didn't want to deal with password changes in a lab. Don't do this in a real environment.

{{< slideshow >}}
  {{< slide src="img/ad-user-new.png" caption="New → User." >}}
  {{< slide src="img/ad-user-plumy.png" caption="Regular user plumy." >}}
  {{< slide src="img/ad-user-password-never-expires.png" caption="Password never expires checked." >}}
  {{< slide src="img/ad-user-padmin.png" caption="Admin account pAdmin." >}}
  {{< slide src="img/ad-user-domain-admins.png" caption="Adding pAdmin to Domain Admins." >}}
{{< /slideshow >}}

## Taking DHCP away from pfSense

pfSense had been handing out addresses since [Part 3]({{< ref "/homelab/part-3" >}}). Clients in the domain need the DC as their DNS server. I moved DHCP to Windows Server too, so the address and the DNS setting come from one place.

After installing the DHCP Server role I authorized the server in AD through **Complete DHCP configuration**. A Windows DHCP server that belongs to a domain doesn't hand out addresses without it.

Then I created one scope each for 10, 20, 30, 40, 50 and 60. VLAN 99 has no DHCP, its two machines are static.

```text
Scope name:     vlanXX
Pool:           10.10.XX.100 - 10.10.XX.200
Subnet:         255.255.255.0
Router option:  10.10.XX.1
DNS server:     10.10.20.20
DNS domain:     ad.plumy.lab
```

{{< slideshow >}}
  {{< slide src="img/dhcp-role-installation-type.png" caption="The same wizard for the DHCP role." >}}
  {{< slide src="img/dhcp-destination-server.png" caption="The role goes on the domain controller itself." >}}
  {{< slide src="img/dhcp-role-selection.png" caption="Selecting DHCP Server, AD DS and DNS are already installed." >}}
  {{< slide src="../part-6/img/dhcp-post-deploy-config.png" caption="Complete DHCP configuration: authorization in AD." >}}
  {{< slide src="img/dhcp-scope-name.png" caption="The first scope: vlan20." >}}
  {{< slide src="../part-6/img/dhcp-scope-range.png" caption="Pool .100–.200." >}}
  {{< slide src="../part-6/img/dhcp-scope-gateway.png" caption="Gateway 10.10.20.1." >}}
  {{< slide src="../part-6/img/dhcp-scopes-active.png" caption="All six scopes active." >}}
{{< /slideshow >}}

I used the GUI. If you'd rather create the same scope in PowerShell, this is the equivalent:

```powershell
Add-DhcpServerv4Scope `
  -Name "vlan60" `
  -StartRange 10.10.60.100 `
  -EndRange 10.10.60.200 `
  -SubnetMask 255.255.255.0

Set-DhcpServerv4OptionValue `
  -ScopeId 10.10.60.0 `
  -Router 10.10.60.1 `
  -DnsServer 10.10.20.20 `
  -DnsDomain "ad.plumy.lab"
```

### DHCP relay

A client's address request is a broadcast, so it doesn't leave its own VLAN. pfSense has to carry the request from a machine in VLAN 60 to the server in VLAN 20. That's DHCP Relay, and it can't be enabled while pfSense's own DHCP server is on for any interface. So I went in order:

1. Create the scopes on Windows.
2. Make machines whose address must not change static, or give them a reservation.
3. Turn off DHCP Server on every pfSense interface.
4. Enable **Services → DHCP Relay** with `10.10.20.20` as the upstream server.

{{< slideshow >}}
  {{< slide src="../part-6/img/pfsense-dhcp-relay.png" caption="DHCP Relay on, upstream 10.10.20.20. ISOLATED isn't selected." >}}
{{< /slideshow >}}

## Joining the client

I put a Windows 10 Pro VM in VLAN 60. The edition matters, Windows Home can't join a domain.

The client didn't get an address right away. After a short wait and `ipconfig /renew`, `10.10.60.100` arrived. `10.10.20.20` on both the DHCP and DNS lines shows that the relay works:

```cmd
ipconfig /renew
ipconfig /all
nslookup ad.plumy.lab
```

If `nslookup` doesn't answer, the join won't work either, because the client finds the DC through DNS. Once it answers:

```text
sysdm.cpl -> Computer Name -> Change -> Domain -> ad.plumy.lab
```

{{< slideshow >}}
  {{< slide src="img/client-dhcp-lease.png" caption="Lease 10.10.60.100, DHCP and DNS 10.10.20.20." >}}
  {{< slide src="../part-6/img/client-domain-join.png" caption="client1 joining ad.plumy.lab." >}}
  {{< slide src="../part-6/img/client-domain-whoami.png" caption="Logged on as a domain user: ad\plumy." >}}
{{< /slideshow >}}

Two more things to check on the client. The first command shows whether it finds the DC, the second whether group policy arrives:

```cmd
nltest /dsgetdc:ad.plumy.lab
gpresult /r
```

## Wazuh agents on Windows

I had forgotten to install an agent on the DC. I noticed while writing the firewall rules in the next part, and I'm putting the step here, where it belongs.

I installed the agent's MSI package on both machines and entered `10.10.10.99` as the manager address. An install without errors doesn't mean the agent is connected, so check the service and the dashboard as well:

```powershell
Get-Service WazuhSvc
```

{{< slideshow >}}
  {{< slide src="../part-6/img/wazuh-agent-dc-running.png" caption="The agent on the DC (003) is running." >}}
  {{< slide src="../part-6/img/wazuh-agent-client-running.png" caption="The agent on client1 (004) is running." >}}
  {{< slide src="img/wazuh-windows-agents-dashboard.png" caption="Both Windows agents active. The Docker host and the honeypot are disconnected at this moment." >}}
{{< /slideshow >}}

Every machine in the lab is in place now. The traffic between them still passes on the "allow everything" rules left over from [Part 3]({{< ref "/homelab/part-3" >}}). [Part 11]({{< ref "/homelab/part-11" >}}) deals with those.
