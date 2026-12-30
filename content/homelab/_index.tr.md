---
title: "Segmentli Siber Güvenlik Homelab'i"
date: 2026-05-19
tags: ["homelab", "proxmox", "pfsense", "networking", "linux"]
showOnHome: true
---

Evdeki tek bir Proxmox sunucusunda kurduğum siber güvenlik lab'ini anlatıyorum. Ağ, Active Directory, log toplama ve saldırı tespiti çalışmak için kullanıyorum. İçinde bir honeypot ve zararlı yazılım analizi için ayrılmış iki makine de var.

Her VLAN'ın tek bir işi var. İki VLAN arasında trafik geçiyorsa nedenini söyleyebilmek istiyorum. Bölümler kurulum sırasıyla gidiyor, takıldığım yerler de içinde.

<!--more-->

{{< slideshow >}}
  {{< slide src="topology.png" caption="Mantıksal topoloji: Tailscale, Proxmox, pfSense ve yedi VLAN. Çizimden farklı olarak Snort pfSense'in üzerinde, DVWA VLAN 30'da çalışıyor. Splunk bu seride yok." >}}
{{< /slideshow >}}

## Bölümler

| Bölüm | Konu |
|---:|---|
| 1 | Proxmox, pfSense ve ilk internal bridge |
| 2 | Alpine jumpbox ve pfSense'e erişim |
| 3 | VLAN'lar, gateway'ler ve ilk DHCP düzeni |
| 4 | Docker, Portainer, n8n ve macvlan |
| 5 | Pentest segmentinde Kali ve Metasploitable |
| 6 | Wazuh ve ilk log kaynakları |
| 7 | Snort, T-Pot ve kaybolan alert'ler |
| 8 | CGNAT arkasından Tailscale ile uzaktan erişim |
| 9 | Zararlı yazılım analizi için FLARE-VM ve REMnux |
| 10 | Active Directory, DNS, DHCP ve domain join |
| 11 | pfSense firewall kuralları ve Sysmon |

## VLAN'lar

| VLAN | Ad | Subnet | İçindekiler |
|---:|---|---|---|
| yok | LAN | `10.10.1.0/24` | ilk kurulum ve yedek yönetim yolu |
| 10 | DEFENCE | `10.10.10.0/24` | Wazuh ve jumpbox |
| 20 | MANAGEMENT | `10.10.20.0/24` | Active Directory, DNS, DHCP |
| 30 | CONTAINER | `10.10.30.0/24` | Docker host, Portainer, n8n, zafiyetli uygulamalar |
| 40 | PENTEST | `10.10.40.0/24` | Kali ve Metasploitable |
| 50 | HONEYPOT | `10.10.50.0/24` | T-Pot |
| 60 | CLIENT | `10.10.60.0/24` | domain'e üye Windows client |
| 99 | ISOLATED | `10.10.99.0/24` | FLARE-VM ve REMnux |
