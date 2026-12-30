---
title: "Homelab Part 8: Tailscale Remote Access Behind CGNAT"
date: 2026-05-29T00:00:00+03:00
draft: false
build:
  list: local
description: "My home connection is behind CGNAT, so port forwarding was out. pfSense became a Tailscale subnet router, and Proxmox got a second path that doesn't depend on pfSense."
tags: ["homelab", "tailscale", "vpn", "cgnat", "pfsense", "proxmox", "remote-access"]
ShowToc: true
TocOpen: true
---

Before starting on the malware analysis segment I had something to solve. The server would stay at home while I was out of town, and I wanted to reach the lab from my phone's connection.

Exposing the pfSense UI or SSH to the internet wasn't an option. Bots find an open management port soon enough. That left a VPN: get inside the lab first, then reach everything from there.

```text
Remote Mac / phone
       |
   Tailscale
       |
pfSense tailscale0 (subnet router)      Proxmox (own Tailscale node)
       |
10.10.0.0/16 lab VLANs
```

## Why not WireGuard

My first idea was a WireGuard server on pfSense. That needs a forwarded port on the router, and a forwarded port needs a public IP that belongs to me. The "what is my IP" sites showed a normal public address. The router's WAN page showed something else:

```text
Router WAN:  100.71.x.x
CGNAT:       100.64.0.0/10
```

`100.64.0.0/10` is the range carriers use for CGNAT. The address those sites show is the carrier's shared exit, and many subscribers sit behind it. Whatever port I open on my router, an incoming connection never gets to me. The place to check on your own line is the router's WAN address: if it starts between `100.64` and `100.127`, you're in the same position.

With Tailscale both ends connect outward, so no port has to be open. Personal use is free.

## pfSense as a subnet router

I didn't install Tailscale on every VM. I installed it on pfSense only and advertised the whole lab network through it.

```text
System -> Package Manager -> Available Packages -> Tailscale -> Install
VPN -> Tailscale -> Settings
  Enable Tailscale:   checked
  Advertised Routes:  10.10.0.0/16
```

**The login screen hung.** pfSense said "a browser should open" and waited, but it has no browser. An auth key solves this: I generated one in the Tailscale admin console under **Settings → Keys → Generate auth key** and pasted it into **VPN → Tailscale → Authentication** on pfSense. The Mac and the phone got the app with the same account.

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-public-ip-check.png" caption="Tailscale in the pfSense Package Manager." >}}
  {{< slide src="../part-4/img/tailscale-router-wan-cgnat.png" caption="VPN → Tailscale → Settings with Enable Tailscale checked." >}}
  {{< slide src="../part-4/img/tailscale-package-search.png" caption="Further down the same page, Advertised Routes: 10.10.0.0/16." >}}
  {{< slide src="../part-4/img/tailscale-pfsense-auth.png" caption="A single-use auth key in the Tailscale admin console." >}}
  {{< slide src="../part-4/img/tailscale-auth-key.png" caption="The pfSense page where the key goes, not connected yet." >}}
{{< /slideshow >}}

**The Mac couldn't see pfSense.** `tailscale ping 10.10.1.1` returned `no matching peer`. Advertising the route on pfSense isn't enough, it also has to be approved in the admin console under **Machines → pfsense → Edit route settings**. After the approval the route appeared.

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-approve-route.png" caption="Approving the 10.10.0.0/16 route." >}}
{{< /slideshow >}}

**The old route got in the way.** In Part 2 and Part 5 I had told the Mac to use `192.168.1.87` as the gateway for `10.10` addresses. Away from home that address doesn't exist, and the traffic went nowhere. I looked at the table first:

```bash
netstat -rn | grep 10.10
route -n get 10.10.10.99
```

If you set up the LaunchDaemon from Part 5, remove that first, or the old route returns at every boot. I move the file aside so I can bring it back:

```bash
sudo launchctl unload /Library/LaunchDaemons/com.homelab.route.plist
sudo mv -i /Library/LaunchDaemons/com.homelab.route.plist /Library/com.homelab.route.plist.disabled
```

Then I deleted the old entries that were still in the table and reconnected Tailscale. The line that goes through `utun` is Tailscale's own route, leave it alone:

```bash
sudo route -n delete -net 10.10.1.0/24 192.168.1.87
sudo route -n delete -net 10.10.0.0/16 192.168.1.87
sudo tailscale set --accept-routes
sudo tailscale down && sudo tailscale up
netstat -rn | grep 10.10
# 10.10/16 -> utun...
```

**pfSense answered, the machines behind it didn't.** `10.10.1.1` responded and Wazuh (`10.10.10.99`) didn't, so the tunnel itself was fine. Packets from the tailnet enter pfSense on the `tailscale0` interface, and that interface had no pass rule. I added one under **Firewall → Rules → Tailscale**:

```text
Action:       Pass
Protocol:     Any
Source:       100.64.0.0/10
Destination:  10.10.0.0/16
```

This rule opens the whole lab to every device in the tailnet. In [Part 11]({{< ref "/homelab/part-11" >}}) I cut it down to the MacBook and a few destinations.

## Testing from outside for real

A test from the home Wi-Fi doesn't show anything. I put the Mac on my phone's hotspot and tried from there:

```bash
tailscale ping 10.10.1.1
ping -c 3 10.10.10.99
nc -vz 10.10.10.99 443
```

`tailscale ping` gets its answer from pfSense (`pong from pfsense`) whichever lab address you give it, so it says nothing about the machine behind it. For that I use plain `ping` and `nc`. With no port open anywhere, the pfSense, Wazuh and T-Pot UIs and SSH to the jumpbox all worked.

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-pfsense-rule.png" caption="The pfSense login page from the hotspot." >}}
  {{< slide src="../part-4/img/tailscale-wazuh-mobile-test.png" caption="The Wazuh login page from the hotspot." >}}
{{< /slideshow >}}

## A separate path to Proxmox

In this setup all access goes through pfSense, and pfSense is a VM. If I write a bad firewall rule or the VM goes down, I'm locked out of the lab. I'd also be locked out of Proxmox, which I need to fix it, because Proxmox lives on the home network (`192.168.1.10`) and the `10.10.0.0/16` I advertise doesn't cover it.

So I installed Tailscale on the Proxmox host as well:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

`tailscale up` prints a login URL, which I opened and approved on the laptop. Proxmox is now in the tailnet with its own `100.x.y.z` address and stays reachable with pfSense down:

```text
https://100.x.y.z:8006
ssh root@100.x.y.z
```

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-route-table.png" caption="The Proxmox UI on its own tailnet address." >}}
  {{< slide src="../part-4/img/tailscale-machines-subnet.png" caption="Four devices in the tailnet: pfSense, Mac, Proxmox and phone." >}}
{{< /slideshow >}}

The web UI opened right away but SSH didn't connect. I had made two mistakes. The `proxmox` alias in `~/.ssh/config` still pointed to the old home IP. I had also tried the address through the jumpbox (`ssh -J`), and that hung, because the jumpbox has no Tailscale and doesn't know the `100.x` address. Tailnet addresses are reached directly:

```sshconfig
Host proxmox
    HostName 100.x.y.z
    User root
    ProxyJump none
```

## Keys that expire

Tailscale has two separate lifetimes. The auth key I pasted into pfSense is only used for the first registration, and a connected device survives its expiry. The one to watch is the node key: it [expires after 180 days by default](https://tailscale.com/kb/1028/key-expiry), and the device then drops out of the tailnet until someone logs it in again. If pfSense and Proxmox both drop while I'm away, the lab is closed to me.

In the admin console, under **Machines**, the menu of each device has **Disable key expiry**. Tailscale suggests it for subnet routers.

I can now work without being at home. In [Part 9]({{< ref "/homelab/part-9" >}}) I build the segment that isn't supposed to reach anything.
