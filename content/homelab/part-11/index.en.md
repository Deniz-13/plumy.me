---
title: "Homelab Part 11: Final pfSense Firewall Rules and Segmentation Hardening"
date: 2026-06-02T00:00:00+03:00
draft: false
build:
  list: local
description: "pfSense rules written VLAN by VLAN to replace the wide permissions of the build phase. What each segment may reach, where doors are still open, and how Sysmon records got to Wazuh."
tags: ["homelab", "pfsense", "firewall", "segmentation", "wazuh", "sysmon", "tailscale", "vlan"]
ShowToc: true
TocOpen: true
---

During the build every VLAN had an "allow everything" rule. Machines pulled updates, downloaded packages and joined the domain, and I never had to ask whether the firewall was in the way. With that rule in place the VLANs don't mean much, though: Kali can reach the domain controller directly.

In this part I replace it, segment by segment, with what each one needs.

## How the rules are read

pfSense evaluates a rule on the interface where traffic **enters** it. The rule for traffic from the client to the DC lives on the CLIENT tab, not on MANAGEMENT where the DC is. Within a tab it reads from top to bottom and stops at the first match. Replies to a permitted connection don't need a rule of their own.

To keep the rules readable I gave names to the addresses (**Firewall → Aliases**): `DC`, `WAZUH`, `DOCKER`, `n8n`, `JUMPBOX`, `MAC_LAN_IP`, `MAC_TAILSCALE_IP`, `PROXMOX_TAILSCALE_IP`.

## ISOLATED

The malware segment from [Part 9]({{< ref "/homelab/part-9" >}}) has the shortest rule set. There's one rule on the ISOLATED tab: block everything and log it.

That rule only stops traffic that starts inside. A connection opened from another VLAN towards ISOLATED is evaluated on that VLAN's tab, so I added a "don't go to ISOLATED" rule to the tabs of the other VLANs too. It has to sit above the wide pass rule. Below it, the rule is never reached.

{{< slideshow >}}
  {{< slide src="img/isolated-interface-block.png" caption="ISOLATED tab: block any to any, with logging." >}}
  {{< slide src="img/isolated-rules-final.png" caption="The rule on the CLIENT tab that blocks ISOLATED." >}}
  {{< slide src="img/client-isolated-block-order.png" caption="The block sits above the wide pass rule." >}}
{{< /slideshow >}}

## Moving the jumpbox to VLAN 10

The Alpine jumpbox had been on LAN since [Part 2]({{< ref "/homelab/part-2" >}}). I gave its network card tag 10, which puts it in DEFENCE, and created a reservation for `10.10.10.50` in Windows DHCP so the address stays put. Windows [refuses a reservation outside the scope's range](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/cant-add-dhcp-reservation), and `.50` falls outside the `.100–.200` pool from [Part 10]({{< ref "/homelab/part-10" >}}). Widen the VLAN 10 scope to cover `.50` and add exclusions for the addresses you don't want handed out.

The address in the SSH commands changed as well. `admin@10.10.1.50` from the earlier parts is now `admin@10.10.10.50`.

{{< slideshow >}}
  {{< slide src="img/jumpbox-dhcp-reservation.png" caption="The reservation for Jumpbox in Windows DHCP." >}}
  {{< slide src="img/jumpbox-vlan10-ip.png" caption="Alpine gets 10.10.10.50 from 10.10.20.20." >}}
{{< /slideshow >}}

## Rules by segment

| Segment | Allowed | End of the tab |
| --- | --- | --- |
| CLIENT | DC: 53, 88, 123, 135, 389, 445, 49152–65535. WAZUH: 1514, 1515. Anywhere: 80, 443 | block |
| CONTAINER | n8n: DC 53, anywhere 80/443. DOCKER: DC 53, WAZUH 1514, anywhere 80/443 | block |
| HONEYPOT | WAZUH: 1514 | block |
| PENTEST | nothing | block |
| MANAGEMENT | DC: anywhere 80, 123, 443. WAZUH 1514, 1515 | **still allow** |
| DEFENCE | jumpbox: pfSense 22, 80, 443 and Kali 22 | **still allow** |

**CLIENT** has the longest list, because domain membership isn't a single port. Besides DNS and Kerberos it needs LDAP, NTP for the clock, SMB for group policy files, and RPC. RPC connects to 135 first and then moves to a port between `49152` and `65535`. I tested on the client after writing the rules:

```cmd
nltest /dsgetdc:ad.plumy.lab
gpupdate /force
whoami /fqdn
```

{{< slideshow >}}
  {{< slide src="img/client-ad-wazuh-rules.png" caption="CLIENT rules with the block at the bottom." >}}
  {{< slide src="img/client-domain-controller-test.png" caption="The client finds the DC." >}}
  {{< slide src="img/client-final-block.png" caption="gpupdate and whoami /fqdn work too." >}}
{{< /slideshow >}}

In **CONTAINER** the permissions go by machine name. This is where giving containers their own IPs through macvlan in Part 4 pays off: only n8n and the Docker host reach the internet, the vulnerable apps don't. If I add another container that needs it, I'll write a separate rule.

The client identifier the Docker host sends to DHCP wasn't what I expected, and writing a reservation by hand was a struggle. I accepted the entry the DHCP server had created and defined the `DOCKER` alias from that address.

**HONEYPOT** only talks to Wazuh. No other connection can start from inside, internet included.

**PENTEST** has no way out at all. I get into Kali over SSH through the jumpbox. When I want to scan the honeypot from Kali as in Part 7, I have to add a temporary pass rule on this tab and remove it afterwards.

{{< slideshow >}}
  {{< slide src="img/container-explicit-egress.png" caption="CONTAINER: permissions for n8n and the Docker host only." >}}
  {{< slide src="img/honeypot-wazuh-only.png" caption="HONEYPOT: Wazuh 1514 only." >}}
  {{< slide src="img/pentest-default-deny.png" caption="PENTEST: two block rules, nothing allowed." >}}
{{< /slideshow >}}

## What's still open

In the screenshots, the "Default allow LAN to any" rule from the build phase is still at the bottom of the MANAGEMENT and DEFENCE tabs. As long as it's there, the permissions above it don't restrict anything. The DC, Wazuh and the jumpbox can go anywhere except ISOLATED.

{{< slideshow >}}
  {{< slide src="img/management-dc-rules.png" caption="MANAGEMENT: the DC rules, with the wide pass rule at the bottom." >}}
  {{< slide src="img/jumpbox-rules.png" caption="DEFENCE: the jumpbox rules, with the wide pass rule at the bottom." >}}
{{< /slideshow >}}

Before deleting it I have to write out every path that depends on it. The jumpbox tunnels reach the Docker host, Portainer, n8n and T-Pot through this rule, and Wazuh gets its updates through it. Permissions first, then the delete.

The second gap is the 80 and 443 rules with `*` as the destination. I wrote them for the internet, but `*` covers the inside of the lab too. With these rules a machine in CLIENT can reach the login pages of the Wazuh dashboard and pfSense. The way to close it is a block with destinations `10.10.0.0/16` and `192.168.1.0/24`, placed below the DC and Wazuh permissions and above the 80/443 rules. The same goes for CONTAINER.

## Management paths

Tailscale is my main way to manage the lab. In [Part 8]({{< ref "/homelab/part-8" >}}) I had let in every device in the tailnet. I cut that down to one device, the MacBook:

```text
MAC_TAILSCALE_IP -> This Firewall          22, 80, 443
MAC_TAILSCALE_IP -> JUMPBOX                22
MAC_TAILSCALE_IP -> WAZUH                  443
MAC_TAILSCALE_IP -> PROXMOX_TAILSCALE_IP   22, 8006
any              -> ISOLATED               block
any              -> any                    block
```

The Proxmox line doesn't do much. Proxmox has its own Tailscale, and the Mac connects to it without going through pfSense.

There are two fallback paths in case Tailscale is down. On the WAN tab, only the MacBook's home network address can reach pfSense's SSH and web ports. WAN here is the network at home, not the internet. On the LAN side there's pfSense's anti-lockout rule and LAN's wide pass rule. That rule is on the cleanup list too.

{{< slideshow >}}
  {{< slide src="img/tailscale-management-plane.png" caption="Tailscale: one device, specific destinations, then a block." >}}
  {{< slide src="img/wan-break-glass.png" caption="WAN: only the MacBook to pfSense." >}}
  {{< slide src="img/lan-break-glass.png" caption="LAN: anti-lockout, the MacBook rules, and the wide pass rule that's still there." >}}
{{< /slideshow >}}

## Getting Sysmon records into Wazuh

After tightening the firewall I wanted to see whether the client still sent records to Wazuh, and I needed Sysmon for the attack tests that come next. By default, Windows' own logs don't record which program started which. Sysmon does.

I downloaded it from [Microsoft's page](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) and installed it on the client in an administrator PowerShell:

```powershell
.\Sysmon64.exe -accepteula -i
Get-Service Sysmon64
```

Then I added the Sysmon channel to the `ossec.conf` of the Wazuh agent on the client, inside `<ossec_config>`. That's the agent's file on Windows, not the one on the manager:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

```powershell
Restart-Service WazuhSvc
Get-Service WazuhSvc
```

A search in Discover returned 16 records:

```text
agent.name:client1 AND data.win.system.providerName:"Microsoft-Windows-Sysmon"
```

{{< slideshow >}}
  {{< slide src="img/sysmon-service-running.png" caption="The Sysmon64 service is running." >}}
  {{< slide src="img/sysmon-wazuh-eventchannel.png" caption="The Sysmon channel in the agent's ossec.conf." >}}
  {{< slide src="img/sysmon-discover-events.png" caption="16 Sysmon records from client1." >}}
{{< /slideshow >}}

Records are arriving, so the path is open. I installed Sysmon without a configuration file and haven't chosen which events it should record yet.

In Part 12 I'll run a few attack techniques with Atomic Red Team and see which ones Wazuh notices. Before that, the wide pass rules in MANAGEMENT and DEFENCE have to go.
