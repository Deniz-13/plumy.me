---
title: "Homelab Bölüm 11: Final pfSense Firewall Kuralları ve Segmentasyon Hardening"
date: 2026-06-02T00:00:00+03:00
draft: false
build:
  list: local
description: "Kurulumdan kalan geniş izinlerin yerine VLAN VLAN pfSense kuralları yazdım. Hangi segment nereye çıkabiliyor, nerede hâlâ açık kapı var ve Sysmon kayıtları Wazuh'a nasıl geldi."
tags: ["homelab", "pfsense", "firewall", "segmentation", "wazuh", "sysmon", "tailscale", "vlan"]
ShowToc: true
TocOpen: true
---

Kurulum boyunca her VLAN'da "her yere izin ver" kuralı vardı. Makineler güncelleme aldı, paket indirdi, domain'e katıldı ve hiçbirinde "acaba firewall mı kesiyor" diye bakmam gerekmedi. O kural dururken VLAN'ların bir anlamı da yok: Kali, domain controller'a doğrudan ulaşabiliyor.

Bu bölümde o kuralın yerine her segment için ihtiyacı kadarını yazıyorum.

## Kurallar nasıl okunuyor

pfSense kuralı, trafiğin pfSense'e **girdiği** interface'te değerlendiriyor. Client'tan DC'ye giden trafiğin kuralı CLIENT sekmesinde duruyor, DC'nin bulunduğu MANAGEMENT sekmesinde değil. Sekmenin içinde yukarıdan aşağıya bakıyor ve eşleşen ilk kuralda duruyor. İzin verilmiş bir bağlantının cevabı için ayrıca kural gerekmiyor.

Kuralları okunur tutmak için adreslere isim verdim (**Firewall → Aliases**): `DC`, `WAZUH`, `DOCKER`, `n8n`, `JUMPBOX`, `MAC_LAN_IP`, `MAC_TAILSCALE_IP`, `PROXMOX_TAILSCALE_IP`.

## ISOLATED

En kısa kural seti [Part 9]({{< ref "/homelab/part-9" >}})'daki zararlı yazılım segmentinin. ISOLATED sekmesinde tek kural var: her şeyi engelle ve logla.

Bu kural yalnız içeriden başlayan trafiği durduruyor. Başka bir VLAN'dan ISOLATED'e açılan bağlantı o VLAN'ın sekmesinde değerlendirildiği için, diğer VLAN'ların sekmelerine de "ISOLATED'e gitme" kuralı ekledim. Geniş izin kuralının üstünde durması gerekiyor, altında kalırsa sıra ona hiç gelmiyor.

{{< slideshow >}}
  {{< slide src="img/isolated-interface-block.png" caption="ISOLATED sekmesi: her yerden her yere engelle, logla." >}}
  {{< slide src="img/isolated-rules-final.png" caption="CLIENT sekmesinde ISOLATED'i engelleyen kural." >}}
  {{< slide src="img/client-isolated-block-order.png" caption="Engelleme, geniş izin kuralının üstünde." >}}
{{< /slideshow >}}

## Jumpbox'ı VLAN 10'a taşımak

Alpine jumpbox [Part 2]({{< ref "/homelab/part-2" >}})'den beri LAN'daydı. Ağ kartına tag 10 verip DEFENCE'a aldım, adresi sabit kalsın diye Windows DHCP'de `10.10.10.50` için bir reservation açtım. Windows, [scope aralığının dışındaki bir adrese reservation kabul etmiyor](https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/cant-add-dhcp-reservation). `.50`, [Part 10]({{< ref "/homelab/part-10" >}})'daki `.100–.200` havuzunun dışında kalıyor. VLAN 10 scope'unun aralığını `.50`'yi kapsayacak kadar genişlet, dağıtılmasını istemediğin adresleri exclusion olarak ekle.

SSH komutlarındaki adres de değişti. Önceki bölümlerdeki `admin@10.10.1.50` artık `admin@10.10.10.50`.

{{< slideshow >}}
  {{< slide src="img/jumpbox-dhcp-reservation.png" caption="Windows DHCP'de Jumpbox için reservation." >}}
  {{< slide src="img/jumpbox-vlan10-ip.png" caption="Alpine, 10.10.10.50 adresini 10.10.20.20'den alıyor." >}}
{{< /slideshow >}}

## Segment segment kurallar

| Segment | İzin verilen | Sekmenin sonu |
| --- | --- | --- |
| CLIENT | DC: 53, 88, 123, 135, 389, 445, 49152–65535. WAZUH: 1514, 1515. Her yer: 80, 443 | engelle |
| CONTAINER | n8n: DC 53, her yer 80/443. DOCKER: DC 53, WAZUH 1514, her yer 80/443 | engelle |
| HONEYPOT | WAZUH: 1514 | engelle |
| PENTEST | yok | engelle |
| MANAGEMENT | DC: her yer 80, 123, 443. WAZUH 1514, 1515 | **hâlâ izin ver** |
| DEFENCE | jumpbox: pfSense 22, 80, 443 ve Kali 22 | **hâlâ izin ver** |

**CLIENT** en uzun liste, çünkü domain üyeliği tek bir port değil. DNS ve Kerberos'un yanında LDAP, saat için NTP, group policy dosyaları için SMB ve RPC gerekiyor. RPC önce 135'e bağlanıyor, sonra `49152–65535` aralığından bir porta geçiyor. Kural setini yazdıktan sonra client'ta denedim:

```cmd
nltest /dsgetdc:ad.plumy.lab
gpupdate /force
whoami /fqdn
```

{{< slideshow >}}
  {{< slide src="img/client-ad-wazuh-rules.png" caption="CLIENT kuralları, en altta engelleme." >}}
  {{< slide src="img/client-domain-controller-test.png" caption="Client, DC'yi buluyor." >}}
  {{< slide src="img/client-final-block.png" caption="gpupdate ve whoami /fqdn da çalışıyor." >}}
{{< /slideshow >}}

**CONTAINER**'da izinler makine adına göre veriliyor. Part 4'te container'lara macvlan ile kendi IP'lerini vermemin karşılığı burada: yalnız n8n ve Docker host internete çıkıyor, zafiyetli uygulamalar çıkamıyor. İnternete ihtiyacı olan yeni bir container eklersem onun için ayrı kural yazacağım.

Docker host'un DHCP'ye gönderdiği client kimliği beklediğim gibi değildi, elle reservation yazmak uğraştırdı. DHCP sunucusunun oluşturduğu kaydı olduğu gibi kabul edip `DOCKER` alias'ını o adrese göre tanımladım.

**HONEYPOT** yalnız Wazuh'a konuşuyor. İçeriden başlayan başka bağlantı yok, internet dahil.

**PENTEST**'ten hiçbir yere çıkış yok. Kali'ye jumpbox üzerinden SSH ile giriyorum. Part 7'deki gibi Kali'den honeypot'a tarama yapmak istediğimde bu sekmeye geçici bir izin ekleyip sonra kaldırmam gerekiyor.

{{< slideshow >}}
  {{< slide src="img/container-explicit-egress.png" caption="CONTAINER: yalnız n8n ve Docker host için izin." >}}
  {{< slide src="img/honeypot-wazuh-only.png" caption="HONEYPOT: yalnız Wazuh 1514." >}}
  {{< slide src="img/pentest-default-deny.png" caption="PENTEST: iki engelleme kuralı, izin yok." >}}
{{< /slideshow >}}

## Hâlâ açık olan yerler

MANAGEMENT ve DEFENCE sekmelerinin en altında kurulumdan kalan "Default allow LAN to any" kuralı ekran görüntülerinde duruyor. O kural dururken üstündeki izinler hiçbir şeyi kısıtlamıyor. DC, Wazuh ve jumpbox, ISOLATED dışında her yere gidebiliyor.

{{< slideshow >}}
  {{< slide src="img/management-dc-rules.png" caption="MANAGEMENT: DC kuralları ve en altta geniş izin." >}}
  {{< slide src="img/jumpbox-rules.png" caption="DEFENCE: jumpbox kuralları ve en altta geniş izin." >}}
{{< /slideshow >}}

Silmeden önce ona dayanan yolları tek tek yazmak gerekiyor. Jumpbox tunnel'ları Docker host'a, Portainer'a, n8n'e ve T-Pot'a bu kuralla ulaşıyor. Wazuh da güncellemelerini bu kuralla alıyor. Önce izinler, sonra silme.

İkinci açık, hedefi `*` olan 80 ve 443 kuralları. Bunları internet için yazdım ama `*` lab'in içini de kapsıyor. CLIENT'taki bir makine bu kuralla Wazuh dashboard'unun ve pfSense arayüzünün giriş sayfasına ulaşabiliyor. Kapatmanın yolu, DC ve Wazuh izinlerinin altına, 80/443 kurallarının üstüne hedefi `10.10.0.0/16` ve `192.168.1.0/24` olan bir engelleme koymak. CONTAINER için de aynısı geçerli.

## Yönetim yolları

Lab'i yönetmek için asıl yolum Tailscale. [Part 8]({{< ref "/homelab/part-8" >}})'de tailnet'teki her cihaza verdiğim izni tek cihaza, MacBook'a indirdim:

```text
MAC_TAILSCALE_IP -> This Firewall          22, 80, 443
MAC_TAILSCALE_IP -> JUMPBOX                22
MAC_TAILSCALE_IP -> WAZUH                  443
MAC_TAILSCALE_IP -> PROXMOX_TAILSCALE_IP   22, 8006
any              -> ISOLATED               block
any              -> any                    block
```

Proxmox satırı pek bir iş yapmıyor. Proxmox'un kendi Tailscale'i var, Mac ona pfSense'e uğramadan bağlanıyor.

Tailscale çalışmazsa diye iki yedek yol var. WAN sekmesinde yalnız MacBook'un ev ağındaki adresi pfSense'in SSH ve web portlarına ulaşabiliyor. Buradaki WAN internet değil, evdeki ağ. LAN tarafında ise pfSense'in anti-lockout kuralı ve LAN'ın geniş izni duruyor. O izin de temizlenecekler arasında.

{{< slideshow >}}
  {{< slide src="img/tailscale-management-plane.png" caption="Tailscale: tek cihaz, belirli hedefler, sonra engelleme." >}}
  {{< slide src="img/wan-break-glass.png" caption="WAN: yalnız MacBook'tan pfSense'e." >}}
  {{< slide src="img/lan-break-glass.png" caption="LAN: anti-lockout, MacBook kuralları ve hâlâ duran geniş izin." >}}
{{< /slideshow >}}

## Sysmon kayıtlarını Wazuh'a almak

Firewall daraldıktan sonra client'ın Wazuh'a hâlâ kayıt gönderip göndermediğini görmek istedim, sıradaki saldırı denemeleri için de Sysmon lazımdı. Windows'un kendi logları hangi programın hangisini başlattığını varsayılan ayarda yazmıyor, Sysmon yazıyor.

[Microsoft'un sayfasından](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) indirip client'ta yönetici PowerShell ile kurdum:

```powershell
.\Sysmon64.exe -accepteula -i
Get-Service Sysmon64
```

Sonra client'taki Wazuh agent'ın `ossec.conf` dosyasına, `<ossec_config>` içine Sysmon kanalını ekledim. Bu dosya Windows'taki agent'ın, manager'daki değil:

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

Discover'da aradığımda 16 kayıt geldi:

```text
agent.name:client1 AND data.win.system.providerName:"Microsoft-Windows-Sysmon"
```

{{< slideshow >}}
  {{< slide src="img/sysmon-service-running.png" caption="Sysmon64 servisi çalışıyor." >}}
  {{< slide src="img/sysmon-wazuh-eventchannel.png" caption="Agent'ın ossec.conf dosyasında Sysmon kanalı." >}}
  {{< slide src="img/sysmon-discover-events.png" caption="client1'den 16 Sysmon kaydı." >}}
{{< /slideshow >}}

Kayıtlar geliyor, yani yol açık. Sysmon'u ayar dosyası vermeden kurdum, hangi olayları kaydedeceğini daha seçmedim.

Part 12'de Atomic Red Team ile birkaç saldırı tekniği çalıştırıp Wazuh'un hangisini gördüğüne bakacağım. Ondan önce MANAGEMENT ve DEFENCE'taki geniş izinleri kaldırmam gerekiyor.
