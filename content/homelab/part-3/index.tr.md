---
title: "Homelab Bölüm 3: VLAN Segmentasyonu ve İlk DHCP"
date: 2026-05-21
draft: false
build:
  list: local
description: "pfSense üzerinde yedi VLAN tanımladım, her birine gateway verdim, kurulum süresince geçerli geniş izin kuralını ve ilk DHCP havuzlarını kurdum."
tags: ["homelab", "pfsense", "vlan", "dhcp", "networking", "segmentation"]
ShowToc: true
TocOpen: true
---

[Part 2]({{< ref "/homelab/part-2" >}}) sonunda pfSense arayüzüne girebiliyordum ama lab hâlâ tek bir düz ağdı. Bu bölümde onu yedi VLAN'a böldüm. Kali ile domain controller'ın aynı ağda durmasını istemiyorum, zararlı yazılım makinelerinin ise hiçbir şeyi görmemesi gerekiyor.

Firewall kurallarını burada sıkılaştırmadım. VM'ler daha kurulmadı ve hepsi güncelleme indirecek, o iş [Part 11]({{< ref "/homelab/part-11" >}})'e kaldı.

| VLAN | pfSense'teki adı | Gateway | Kim oturacak |
|---:|---|---|---|
| yok | LAN | `10.10.1.1/24` | jumpbox |
| 10 | DEFENCE | `10.10.10.1/24` | Wazuh (SIEM) |
| 20 | MANAGEMENT | `10.10.20.1/24` | Active Directory, DNS, DHCP |
| 30 | CONTAINER | `10.10.30.1/24` | Docker host ve container'lar |
| 40 | PENTEST | `10.10.40.1/24` | Kali ve zafiyetli hedefler |
| 50 | HONEYPOT | `10.10.50.1/24` | T-Pot |
| 60 | CLIENT | `10.10.60.1/24` | Windows client'lar |
| 99 | ISOLATED | `10.10.99.1/24` | malware analiz makineleri |

Gateway'in üçüncü hanesi VLAN numarasıyla aynı. Bir IP gördüğümde hangi segmentten geldiğini tabloya bakmadan anlıyorum.

## VLAN'ları tanımlamak

```text
Interfaces -> VLANs -> Add
Parent:      vtnet1
Tag:         10, 20, 30, 40, 50, 60, 99
Description: segment name
```

Hepsinin parent'ı `vtnet1`, yani pfSense'in `vmbr1`'e bağlı LAN bacağı. Bridge'i Part 1'de VLAN aware açtığım için Proxmox tarafında yeni bir şey gerekmedi. Bir VM'i segmente koymak için NIC'ine tag yazmak yetiyor.

{{< slideshow >}}
  {{< slide src="../part-1/img/vlan-01-create-siem.png" caption="VLAN 10." >}}
  {{< slide src="../part-1/img/vlan-02-list.png" caption="VLAN 20." >}}
  {{< slide src="../part-1/img/vlan-03-iface-page.png" caption="VLAN 30." >}}
  {{< slide src="../part-1/img/vlan-04-add-iface.png" caption="VLAN 40." >}}
  {{< slide src="../part-1/img/vlan-05-enable.png" caption="VLAN 50." >}}
  {{< slide src="../part-1/img/vlan-06-rename.png" caption="VLAN 60." >}}
  {{< slide src="../part-1/img/vlan-07-assigned-list.png" caption="VLAN 99." >}}
{{< /slideshow >}}

pfSense'te VLAN tanımı tek başına bir şey yapmıyor. Interface olarak atanana kadar ne firewall sekmesi var, ne IP'si, ne DHCP'si:

```text
Interfaces -> Assignments
Available network ports -> vtnet1.X -> Add
```

{{< slideshow >}}
  {{< slide src="../part-1/img/vlan-iface-08-list.png" caption="Yedi VLAN OPT1'den OPT7'ye kadar atandı." >}}
{{< /slideshow >}}

Sonra her `OPTx` sayfasında interface'i açtım, adını verdim ve gateway IP'sini yazdım. **IPv4 Upstream gateway** alanı `None` kalıyor. Oraya bir şey seçersen pfSense o interface'i WAN gibi görüyor.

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

## Kurulum süresince geçici izin

pfSense yeni bir interface'te her şeyi reddediyor. Bu hâliyle hiçbir VM paket indiremez. LAN'daki varsayılan izin kuralını yedi VLAN'a kopyaladım:

```text
Action:       Pass
Interface:    hedef VLAN
Source:       hedef VLAN'ın kendi subnet'i
Destination:  any
```

Kopyalarken source alanı olduğu gibi geliyor, yani yeni sekmede hâlâ `LAN subnets` yazıyor. O kural DEFENCE sekmesinde hiçbir pakete uymaz. Her kopyayı açıp source'u o VLAN'ın subnet'iyle değiştirdim. Kopyalama penceresindeki **Enable Interface Address/Net conversion** kutusu bu dönüşüm için var, ben işaretlemeden elle yaptım.

{{< slideshow >}}
  {{< slide src="../part-1/img/vlan-iface-09-allow-rule.png" caption="LAN'daki varsayılan izin kuralı seçiliyor." >}}
  {{< slide src="../part-1/img/vlan-ip-08.png" caption="Kural CONTAINER interface'ine kopyalanıyor." >}}
  {{< slide src="../part-1/img/copy-rule-all.png" caption="DEFENCE'teki kopya: source, DEFENCE subnets olarak düzeltildi." >}}
{{< /slideshow >}}

Bu kural dururken VLAN'lar arasında gerçek bir ayrım yok, herkes herkese ulaşıyor.

## İlk DHCP havuzları

DHCP sayfasında pfSense, ISC DHCP'nin artık geliştirilmediğini söyleyip Kea'ya geçmeyi öneriyor. Geçişi hemen yaptım. Ortada lease ya da reservation yokken bu tek bir ayar, sonra yapınca taşınacak kayıt birikiyor.

```text
System -> Advanced -> Networking -> Server Backend: Kea DHCP
```

| Interface | Havuz |
|---|---|
| LAN | `10.10.1.50` – `10.10.1.100` |
| DEFENCE | `10.10.10.100` – `10.10.10.200` |
| CONTAINER | `10.10.30.100` – `10.10.30.200` |
| PENTEST | `10.10.40.100` – `10.10.40.200` |
| CLIENT | `10.10.60.100` – `10.10.60.200` |

MANAGEMENT, HONEYPOT ve ISOLATED'da DHCP kapalı, oradaki makinelere IP'yi elle veriyorum. CONTAINER'da `.100` altını boş bırakmamın sebebi Part 4: container'lar kendi IP'lerini o aralıktan alacak.

{{< slideshow >}}
  {{< slide src="../part-1/img/dhcp-01-dns.png" caption="LAN havuzu .50–.100, DNS olarak pfSense ve 8.8.8.8." >}}
  {{< slide src="../part-1/img/dhcp-02-services.png" caption="ISC DHCP için end-of-life uyarısı." >}}
  {{< slide src="../part-1/img/dhcp-03-backend.png" caption="Backend Kea DHCP'ye çevriliyor." >}}
  {{< slide src="../part-1/img/dhcp-04-pool.png" caption="DEFENCE havuzu." >}}
  {{< slide src="../part-1/img/dhcp-05-defence.png" caption="CONTAINER havuzu." >}}
  {{< slide src="../part-1/img/dhcp-06-container.png" caption="PENTEST havuzu." >}}
  {{< slide src="../part-1/img/dhcp-07-client.png" caption="CLIENT havuzu." >}}
{{< /slideshow >}}

Bu düzen geçici. Active Directory gelince DHCP'yi Windows Server'a taşıyorum, pfSense yalnız istekleri ona iletiyor. O geçiş [Part 10]({{< ref "/homelab/part-10" >}})'da.

## Kontrol

Bir VM IP alamadığında ya da dışarı çıkamadığında sırayla şu sayfalara bakıyorum:

```text
Interfaces -> Assignments
Interfaces -> <VLAN name>
Services -> DHCP Server
Status -> DHCP Leases
Firewall -> Rules -> <VLAN name>
```

Segmentler hazır, içleri boş. [Part 4]({{< ref "/homelab/part-4" >}})'te CONTAINER'a Docker host'u kuruyorum.
