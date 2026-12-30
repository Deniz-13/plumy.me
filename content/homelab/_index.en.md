---
title: "Segmented Cybersecurity Homelab"
date: 2026-05-19
tags: ["homelab", "proxmox", "pfsense", "networking", "linux"]
showOnHome: true
---

This is my cybersecurity lab, built on a single Proxmox server at home. I use it to work on networking, Active Directory, log collection and attack detection. There's also a honeypot in it, and two machines set aside for malware analysis.

Each VLAN has one job. If traffic passes between two of them, I want to be able to say why. The parts follow the order I built things in, including the places where I got stuck.

<!--more-->

{{< slideshow >}}
  {{< slide src="topology.png" caption="Logical topology: Tailscale, Proxmox, pfSense and seven VLANs. Unlike in the drawing, Snort runs on pfSense itself and DVWA is in VLAN 30. Splunk isn't covered in this series." >}}
{{< /slideshow >}}

## Parts

| Part | Focus |
|---:|---|
| 1 | Proxmox, pfSense, and the first internal bridge |
| 2 | Alpine jumpbox and access to pfSense |
| 3 | VLANs, gateways, and early DHCP |
| 4 | Docker, Portainer, n8n, and macvlan |
| 5 | Kali and Metasploitable in the pentest segment |
| 6 | Wazuh and the first log sources |
| 7 | Snort, T-Pot, and alerts that went missing |
| 8 | Remote access with Tailscale from behind CGNAT |
| 9 | FLARE-VM and REMnux for malware analysis |
| 10 | Active Directory, DNS, DHCP, and domain join |
| 11 | pfSense firewall rules and Sysmon |

## VLANs

| VLAN | Name | Subnet | What's in it |
|---:|---|---|---|
| none | LAN | `10.10.1.0/24` | first setup and fallback management |
| 10 | DEFENCE | `10.10.10.0/24` | Wazuh and the jumpbox |
| 20 | MANAGEMENT | `10.10.20.0/24` | Active Directory, DNS, DHCP |
| 30 | CONTAINER | `10.10.30.0/24` | Docker host, Portainer, n8n, vulnerable apps |
| 40 | PENTEST | `10.10.40.0/24` | Kali and Metasploitable |
| 50 | HONEYPOT | `10.10.50.0/24` | T-Pot |
| 60 | CLIENT | `10.10.60.0/24` | Windows client joined to the domain |
| 99 | ISOLATED | `10.10.99.0/24` | FLARE-VM and REMnux |
