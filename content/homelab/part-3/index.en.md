---
title: "Homelab Part 3: VLAN Segmentation and Initial DHCP"
date: 2026-05-21
draft: false
build:
  list: local
description: "Seven VLANs on pfSense, a gateway for each, a wide-open rule that only lives through the build phase, and the first DHCP pools."
tags: ["homelab", "pfsense", "vlan", "dhcp", "networking", "segmentation"]
ShowToc: true
TocOpen: true
---

At the end of [Part 2]({{< ref "/homelab/part-2" >}}) I could open the pfSense UI, but the lab was still one flat network. In this part I split it into seven VLANs. I don't want Kali on the same network as the domain controller, and the malware machines shouldn't see anything at all.

I didn't tighten the firewall here. No VMs exist yet and all of them will need to download updates, so that work waits for [Part 11]({{< ref "/homelab/part-11" >}}).

| VLAN | Name in pfSense | Gateway | Who lives there |
|---:|---|---|---|
| none | LAN | `10.10.1.1/24` | jumpbox |
| 10 | DEFENCE | `10.10.10.1/24` | Wazuh (SIEM) |
| 20 | MANAGEMENT | `10.10.20.1/24` | Active Directory, DNS, DHCP |
| 30 | CONTAINER | `10.10.30.1/24` | Docker host and containers |
| 40 | PENTEST | `10.10.40.1/24` | Kali and vulnerable targets |
| 50 | HONEYPOT | `10.10.50.1/24` | T-Pot |
| 60 | CLIENT | `10.10.60.1/24` | Windows clients |
| 99 | ISOLATED | `10.10.99.1/24` | malware analysis machines |

The third octet of each gateway is the VLAN number. When I see an IP in a log I know which segment it came from without checking a table.

## Defining the VLANs

```text
Interfaces -> VLANs -> Add
Parent:      vtnet1
Tag:         10, 20, 30, 40, 50, 60, 99
Description: segment name
```

They all share the parent `vtnet1`, the pfSense leg that sits on `vmbr1`. I made that bridge VLAN aware in Part 1, so Proxmox needs nothing new. Putting a VM in a segment only takes a tag on its NIC.

{{< slideshow >}}
  {{< slide src="../part-1/img/vlan-01-create-siem.png" caption="VLAN 10." >}}
  {{< slide src="../part-1/img/vlan-02-list.png" caption="VLAN 20." >}}
  {{< slide src="../part-1/img/vlan-03-iface-page.png" caption="VLAN 30." >}}
  {{< slide src="../part-1/img/vlan-04-add-iface.png" caption="VLAN 40." >}}
  {{< slide src="../part-1/img/vlan-05-enable.png" caption="VLAN 50." >}}
  {{< slide src="../part-1/img/vlan-06-rename.png" caption="VLAN 60." >}}
  {{< slide src="../part-1/img/vlan-07-assigned-list.png" caption="VLAN 99." >}}
{{< /slideshow >}}

Defining a VLAN does nothing by itself in pfSense. It gets no firewall tab, no IP and no DHCP until you also assign it as an interface:

```text
Interfaces -> Assignments
Available network ports -> vtnet1.X -> Add
```

{{< slideshow >}}
  {{< slide src="../part-1/img/vlan-iface-08-list.png" caption="All seven VLANs assigned as OPT1 through OPT7." >}}
{{< /slideshow >}}

Then on each `OPTx` page I enabled the interface, named it and set the gateway IP. **IPv4 Upstream gateway** stays at `None`. If you pick one, pfSense treats that interface as a WAN.

```text
Enable interface:         checked
Description:              segment name
IPv4 Configuration Type:  Static IPv4
IPv4 Address:             10.10.X.1/24
IPv4 Upstream gateway:    None
```

{{< slideshow >}}
  {{< slide src="../part-1/img/vlan-ip-01.png" caption="OPT1 → DEFENCE, 10.10.10.1/24." >}}
  {{< slide src="../part-1/img/vlan-ip-02.png" caption="OPT2 → MANAGEMENT, 10.10.20.1/24." >}}
  {{< slide src="../part-1/img/vlan-ip-03.png" caption="CONTAINER, 10.10.30.1/24." >}}
  {{< slide src="../part-1/img/vlan-ip-04.png" caption="OPT4 → PENTEST, 10.10.40.1/24." >}}
  {{< slide src="../part-1/img/vlan-ip-05.png" caption="HONEYPOT, 10.10.50.1/24." >}}
  {{< slide src="../part-1/img/vlan-ip-06.png" caption="CLIENT, 10.10.60.1/24." >}}
  {{< slide src="../part-1/img/vlan-ip-07.png" caption="ISOLATED, 10.10.99.1/24." >}}
{{< /slideshow >}}

## A temporary rule for the build phase

pfSense denies everything on a new interface, and in that state no VM can download a package. I copied the default allow rule from LAN to the seven VLANs:

```text
Action:       Pass
Interface:    target VLAN
Source:       the target VLAN's own subnet
Destination:  any
```

The copy keeps the source as it was, so the rule on the new tab still says `LAN subnets`. On the DEFENCE tab that matches nothing. I opened each copy and changed the source to that VLAN's subnet. The **Enable Interface Address/Net conversion** box in the copy dialog exists for this. I left it off and did it by hand.

{{< slideshow >}}
  {{< slide src="../part-1/img/vlan-iface-09-allow-rule.png" caption="Selecting the default allow rule on LAN." >}}
  {{< slide src="../part-1/img/vlan-ip-08.png" caption="Copying the rule to the CONTAINER interface." >}}
  {{< slide src="../part-1/img/copy-rule-all.png" caption="The copy on DEFENCE, with the source changed to DEFENCE subnets." >}}
{{< /slideshow >}}

As long as this rule stays, the VLANs aren't really separated. Everyone can reach everyone.

## The first DHCP pools

On the DHCP page pfSense warns that ISC DHCP is end of life and suggests moving to Kea. I switched right away. With no leases or reservations this is a single setting, and later there would be records to migrate.

```text
System -> Advanced -> Networking -> Server Backend: Kea DHCP
```

| Interface | Pool |
|---|---|
| LAN | `10.10.1.50` – `10.10.1.100` |
| DEFENCE | `10.10.10.100` – `10.10.10.200` |
| CONTAINER | `10.10.30.100` – `10.10.30.200` |
| PENTEST | `10.10.40.100` – `10.10.40.200` |
| CLIENT | `10.10.60.100` – `10.10.60.200` |

DHCP is off on MANAGEMENT, HONEYPOT and ISOLATED, where I set addresses by hand. I kept everything below `.100` free in CONTAINER because of Part 4: containers get their own IPs from that range.

{{< slideshow >}}
  {{< slide src="../part-1/img/dhcp-01-dns.png" caption="LAN pool .50–.100, with pfSense and 8.8.8.8 as DNS." >}}
  {{< slide src="../part-1/img/dhcp-02-services.png" caption="The end-of-life warning for ISC DHCP." >}}
  {{< slide src="../part-1/img/dhcp-03-backend.png" caption="Switching the backend to Kea DHCP." >}}
  {{< slide src="../part-1/img/dhcp-04-pool.png" caption="DEFENCE pool." >}}
  {{< slide src="../part-1/img/dhcp-05-defence.png" caption="CONTAINER pool." >}}
  {{< slide src="../part-1/img/dhcp-06-container.png" caption="PENTEST pool." >}}
  {{< slide src="../part-1/img/dhcp-07-client.png" caption="CLIENT pool." >}}
{{< /slideshow >}}

This setup is temporary. Once Active Directory arrives I move DHCP to Windows Server and pfSense only relays the requests. That happens in [Part 10]({{< ref "/homelab/part-10" >}}).

## Checks

When a VM gets no IP or can't reach anything, I go through these pages in order:

```text
Interfaces -> Assignments
Interfaces -> <VLAN name>
Services -> DHCP Server
Status -> DHCP Leases
Firewall -> Rules -> <VLAN name>
```

The segments are ready and empty. In [Part 4]({{< ref "/homelab/part-4" >}}) I build the Docker host in CONTAINER.
