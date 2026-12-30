---
title: "Homelab Bölüm 2: Alpine Jumpbox ve pfSense Erişimi"
date: 2026-05-20
draft: false
build:
  list: local
description: "LAN tarafına küçük bir Alpine jumpbox koydum, DHCP ve DNS takılmalarını çözdüm, pfSense arayüzüne SSH tunnel ile ulaştım."
tags: ["homelab", "alpine", "jumpbox", "pfsense", "ssh", "networking"]
ShowToc: true
TocOpen: true
---

[Part 1]({{< ref "/homelab/part-1" >}}) sonunda pfSense çalışıyordu ama LAN tarafı boştu. İlk iç makine olarak küçük bir Alpine VM kurdum. Görevi jumpbox olmak: laptop'tan ona SSH ile giriyorum, lab'deki web arayüzlerini de onun üzerinden tunnel ile açıyorum. Böylece her servis için ayrı port açmıyorum.

Kurulum kâğıt üstünde basit görünüyordu. Alpine tarafında üç, pfSense arayüzüne ulaşırken dört ayrı yerde takıldım.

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

## Alpine VM

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 102 / prod-alpine |
| CPU | 1 çekirdek |
| RAM | 1 GB |
| Disk | 16 GB |
| Network | vmbr1, VLAN tag yok |
| IP | 10.10.1.50/24 |

{{< slideshow >}}
  {{< slide src="../part-1/img/alpine-vm-01-general.png" caption="VM ID 102, ad prod-alpine." >}}
  {{< slide src="../part-1/img/alpine-vm-02-os.png" caption="Alpine standard 3.23.4 ISO'su." >}}
  {{< slide src="../part-1/img/alpine-vm-03-system.png" caption="System sekmesi varsayılan: i440fx, SeaBIOS, VirtIO SCSI." >}}
  {{< slide src="../part-1/img/alpine-vm-04-disks.png" caption="Disk: local-zfs üzerinde 16 GB." >}}
  {{< slide src="../part-1/img/alpine-vm-05-cpu.png" caption="CPU: 1 çekirdek." >}}
  {{< slide src="../part-1/img/alpine-vm-06-memory.png" caption="RAM: 1024 MB." >}}
  {{< slide src="../part-1/img/alpine-vm-07-network.png" caption="NIC vmbr1 üzerinde, yani pfSense'in LAN tarafında." >}}
  {{< slide src="../part-1/img/alpine-vm-08-confirm.png" caption="Oluşturmadan önceki özet." >}}
{{< /slideshow >}}

## pfSense'te LAN DHCP

Alpine'ın adres alabilmesi için pfSense console'dan (`2) Set interface(s) IP address`) LAN DHCP'yi açtım:

```text
LAN IP:                    10.10.1.1
Subnet bit count:          24
Upstream gateway:          empty
DHCP server on LAN:        yes
DHCP range start:          10.10.1.50
DHCP range end:            10.10.1.100
Revert web config to HTTP: yes
```

LAN IP sorusuna `10.10.1.1` yazılıyor. `10.10.1.0/24` ağın adresi, bir makineye verilemez.

## Alpine kurulumu

Live ISO `root` kullanıcısıyla parolasız açılıyor. Kurulumu `setup-alpine` yapıyor, kalıcı root parolası da orada soruluyor.

### Yanlış ağdan gelen adres

Alpine'ın aldığı ilk adres `192.168.1.100` oldu. Bu ev ağımın aralığı, yani VM pfSense'i değil doğrudan router'ı görüyordu. Böyle bir durumda bakılacak yer Proxmox'ta VM → Hardware → Network Device: bridge `vmbr1` olmalı, VLAN tag boş. Sonra VM'i yeniden başlatmadan yeni lease istedim:

```sh
udhcpc -i eth0
ip a
```

Bu sefer havuzun ilk adresini aldı: `10.10.1.50`. Serinin sonraki bölümlerinde jumpbox adresi olarak bunu kullanıyorum.

Hâlâ adres gelmeseydi DHCP'yi aradan çıkarıp elle geçici bir IP deneyecektim:

```sh
ip link set eth0 up
ip addr add 10.10.1.50/24 dev eth0
ping -c 3 10.10.1.1
ip addr del 10.10.1.50/24 dev eth0
```

Ping cevap veriyorsa ağ sağlam, sorun DHCP ayarında. Vermiyorsa bridge ya da VM'in ağ ayarı yanlış.

### Mirror adımı ve syslinux

Installer mirror listesini çekemedi:

```text
wget: bad address 'mirrors.alpinelinux.org'
```

`ping 8.8.8.8` ve `nslookup google.com 8.8.8.8` çalışıyor, `ping google.com` çalışmıyordu. Ağ vardı, `/etc/resolv.conf` içindeki DNS ayarı tutmuyordu. Mirror adımını atlayıp sonraya bıraktım.

Atlayınca bedeli diske kurulumda çıktı:

```text
ERROR: unable to select packages:
  syslinux (no such package):
    required by: world[syslinux]
```

`syslinux` bootloader paketi. Çalışan bir repo olmadığı için bulunamıyordu. Bu arada `eth0` da `DOWN` durumuna düşmüştü. Sırayla:

```sh
ip link set eth0 up
setup-apkrepos
apk update
setup-disk -m sys /dev/sda
```

`setup-apkrepos` içinde `f` en hızlı mirror'ı seçiyor. Community repo sorusuna da `y` dedim, `sudo` o repo'da. Diskten açıldıktan sonra ağ ve DNS normal çalıştı.

### Paketler ve admin kullanıcısı

```sh
apk add openssh sudo nano tmux curl
apk upgrade
rc-update add sshd
service sshd start

adduser admin
addgroup admin wheel
visudo
```

`visudo` içinde şu satırın başındaki yorum işaretini kaldırdım:

```text
%wheel ALL=(ALL:ALL) ALL
```

{{< slideshow >}}
  {{< slide src="../part-1/img/alpine-visudo.png" caption="wheel grubuna sudo yetkisi. NOPASSWD satırı kapalı kaldı." >}}
{{< /slideshow >}}

## pfSense arayüzüne ulaşmak

Laptop `192.168.1.0/24` içinde, pfSense'in LAN'ı `10.10.1.0/24` içinde. Arayüzün açılması için dört ayrı şeyin düzelmesi gerekti.

**1. Laptop yolu bilmiyor.** macOS'a `10.10.1.0/24` için pfSense'in WAN adresini gateway olarak gösterdim:

```sh
sudo route -n add -net 10.10.1.0/24 192.168.1.87
```

**2. pfSense WAN'dan gelen private adresleri düşürüyor.** WAN'ın internet olduğunu varsayıyor, internetten `192.168.x.x` kaynaklı paket gelmemesi gerekiyor. Benim WAN'ım ev ağım olduğu için bu koruma beni de kesiyordu. O gün `config.xml` içindeki `<blockpriv>` ve `<blockbogons>` değerlerini `sed` ile `0` yaptım. Bu yetmiyor, çünkü pfSense [etiketin değerine değil varlığına bakıyor](https://github.com/pfsense/pfsense/blob/master/src/etc/inc/util.inc). İki satırı da silmek gerekiyor. pfSense shell'inde (console'da 8) `viconfig` ile WAN bölümünü açıp satırları sil, sonra kuralları yeniden yükle:

```sh
viconfig
/etc/rc.filter_configure
```

**3. WAN'da izin kuralı yok.** pfSense WAN'dan gelen her şeyi varsayılan olarak reddediyor. Ben o gün `pfctl -f -` ile WAN'daki her şeye izin veren tek satırlık bir kural yükledim. İşe yaradı ama sen yapma. `pfctl -f` kural eklemiyor, yüklü kural setinin tamamını verdiğin dosyayla değiştiriyor. O tek satır yüklüyken NAT dahil başka kural kalmıyor ve WAN herkese açık oluyor. İlk config reload'da pfSense kendi kurallarını `config.xml`'den yeniden kuruyor, bu satır da siliniyor. Aynı iş için pfSense'in kendi aracı var, yalnız gereken yolu açıyor:

```sh
easyrule pass wan tcp 192.168.1.40 10.10.1.50 22
```

`easyrule` kuralı config'e yazdığı için reload'da kaybolmuyor, işin bitince arayüzden silmen gerekir. [Netgate'in EasyRule sayfası](https://docs.netgate.com/pfsense/en/latest/firewall/easyrule.html) sözdizimini anlatıyor. Bu komutu kendi kurulumumda denemedim.

**4. Alpine port yönlendirmeye izin vermiyor.** SSH bağlanıyor ama tunnel `channel 3: open failed: administratively prohibited` diyordu. Alpine'da `/etc/ssh/sshd_config` içinde şu satır gerekiyor:

```text
AllowTcpForwarding yes
```

```sh
sudo service sshd restart
```

O sırada `GatewayPorts yes` satırını da açmıştım. `ssh -L` için gerekmiyor, eklemene gerek yok.

Dördü de tamam olunca tunnel açıldı:

```sh
ssh -L 8080:10.10.1.1:80 admin@10.10.1.50
# http://localhost:8080
```

Kurulum sihirbazında NTP sunucusunu varsayılan (`2.pfsense.pool.ntp.org`) bıraktım, ikinci adımda kapattığım iki WAN engelinin işaretsiz olduğunu kontrol ettim ve varsayılan admin parolasını değiştirdim.

{{< slideshow >}}
  {{< slide src="../part-1/img/wizard-01-general.png" caption="Hostname, domain ve DNS sunucuları." >}}
  {{< slide src="../part-1/img/wizard-02-block-private.png" caption="WAN'da private ve bogon engeli kapalı." >}}
  {{< slide src="../part-1/img/wizard-03-lan.png" caption="LAN 10.10.1.1/24 olarak kalıyor." >}}
  {{< slide src="../part-1/img/wizard-04-password.png" caption="Admin parolası değiştiriliyor." >}}
{{< /slideshow >}}

Arayüze girince geçici çözümü kalıcı bir WAN kuralıyla değiştirdim: kaynak yalnız MacBook'um (`192.168.1.40`), port yalnız TCP/22. Hedef alanı `Any` kaldı, yani MacBook lab'deki her makineye SSH deneyebiliyor. Hedefleri [Part 11]({{< ref "/homelab/part-11" >}})'de daraltıyorum.

{{< slideshow >}}
  {{< slide src="../part-1/img/fw-wan-ssh-rule.png" caption="Kalıcı WAN kuralı: kaynak 192.168.1.40, TCP/22, hedef Any." >}}
{{< /slideshow >}}

## Kontrol

```sh
ssh admin@10.10.1.50
sudo whoami              # root
ping -c 2 10.10.1.1
```

SSH key ile giriş, root SSH girişini kapatma ve fail2ban bu bölümde yok. Notlarımda yapılacak iş olarak duruyorlar.

[Part 3]({{< ref "/homelab/part-3" >}})'te artık açılan arayüzden VLAN'ları tanımlıyorum.
