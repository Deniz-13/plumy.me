---
title: "Homelab Bölüm 1: Proxmox ve pfSense Temeli"
date: 2026-05-19
draft: false
build:
  list: local
description: "Proxmox kurulumu sonrası düzeltmeler, dışarıya bağlı olmayan bir internal bridge ve lab'in bütün trafiğini taşıyacak pfSense VM'i."
tags: ["homelab", "proxmox", "pfsense", "networking", "virtualization"]
ShowToc: true
TocOpen: true
---

Elimde tek bir fiziksel makine var ve üzerinde Proxmox çalışıyor. Windows, Docker, Wazuh, Kali ve honeypot'un hepsi bu makineye VM olarak gelecek. Onlardan önce ağı kurdum: lab için ayrı bir bridge ve o bridge ile ev ağı arasında duran bir pfSense.

Bu bölüm bittiğinde lab'de tek VM var, o da firewall.

```text
Internet / home router
        |
      vmbr0                         192.168.1.0/24
        |
  pfSense WAN   vtnet0              192.168.1.87/24
  pfSense LAN   vtnet1              10.10.1.1/24
        |
      vmbr1     VLAN-aware, no bridge port, no Proxmox IP
        |
 future lab VLANs
```

{{< slideshow >}}
  {{< slide src="img/topology-initial-sketch.png" caption="İlk taslak. Metasploitable ve VLAN numaraları henüz yok." >}}
  {{< slide src="img/topology.png" caption="Hedef topoloji: pfSense ortada, her iş kendi VLAN'ında." >}}
{{< /slideshow >}}

## Proxmox'ta ilk giriş ve repo ayarı

Kurulumdan sonra web arayüzüne giremedim, `Login Failed` aldım. Kullanıcı adı alanına hostname'i yazıyordum. Doğrusu `root` kullanıcısı, `Linux PAM standard authentication` realm'i ve kurulumda belirlenen root parolası.

İkinci takılma `apt-get update` sırasında geldi:

```text
TASK ERROR: command 'apt-get update' failed: exit code 100
```

Proxmox varsayılan olarak ücretli enterprise repo'sunu kullanıyor, aboneliğim olmadığı için erişim reddediliyordu. Enterprise ve Ceph repo'larını kapatıp no-subscription repo'sunu ekledim. Benim kurulumum Proxmox 9 (trixie):

```bash
sed -i 's/^/#/' /etc/apt/sources.list.d/pve-enterprise.sources
sed -i 's/^/#/' /etc/apt/sources.list.d/ceph.sources

echo "deb http://download.proxmox.com/debian/pve trixie pve-no-subscription" \
  >> /etc/apt/sources.list

apt update && apt dist-upgrade -y
```

Proxmox 8'de (bookworm) repo dosyaları `.list` uzantılı:

```bash
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/pve-enterprise.list
sed -i 's/^deb/#deb/' /etc/apt/sources.list.d/ceph.list

echo "deb http://download.proxmox.com/debian/pve bookworm pve-no-subscription" \
  >> /etc/apt/sources.list

apt update && apt dist-upgrade -y
```

Her girişte çıkan "No valid subscription" penceresi hiçbir şeyi engellemiyor, **OK** deyip geçebilirsin.

## Lab için ayrı bridge

Proxmox kurulumda `vmbr0`'ı fiziksel ağ kartına bağlıyor, yani ev ağıma. Lab makinelerini oraya koymadım. `vmbr1` adında ikinci bir bridge açtım:

```text
System -> Network -> Create -> Linux Bridge
Name:          vmbr1
IPv4/CIDR:     empty
Bridge ports:  empty
VLAN aware:    enabled
Comment:       LAB LAN
```

Boş bıraktığım iki alanın ikisi de bilerek boş. Bridge port olmayınca `vmbr1`'den fiziksel ağa doğrudan çıkış olmuyor. IP vermeyince de Proxmox host'un lab tarafında bir adresi kalmıyor. Burada IP olsaydı lab'deki her VM hypervisor'a ulaşmayı deneyebilirdi. VLAN aware seçeneği Part 3'teki tag'ler için gerekli.

{{< slideshow >}}
  {{< slide src="img/bridge-01-overview.png" caption="Başlangıç: yalnız nic0 ve ona bağlı vmbr0 var." >}}
  {{< slide src="img/bridge-03-create.png" caption="vmbr1 oluşturuluyor: IP yok, bridge port yok, VLAN aware açık." >}}
{{< /slideshow >}}

## pfSense VM

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 101 / prod-firewall |
| CPU | 2 çekirdek |
| RAM | 2 GB |
| Disk | 32 GB, local-zfs |
| 1. NIC | vmbr0, VirtIO (WAN) |
| 2. NIC | vmbr1, VirtIO (LAN) |

VM sihirbazı tek NIC ekliyor. İkincisini VM oluştuktan sonra Hardware sekmesinden ekledim. Sıra önemli: ilk eklenen NIC pfSense'te `vtnet0`, ikincisi `vtnet1` oluyor.

{{< slideshow >}}
  {{< slide src="img/pfsense-vm-01-general.png" caption="VM ID 101, ad prod-firewall." >}}
  {{< slide src="img/pfsense-vm-02-os.png" caption="Netgate installer ISO'su seçiliyor." >}}
  {{< slide src="img/pfsense-vm-03-system.png" caption="Disk: local-zfs üzerinde 32 GB." >}}
  {{< slide src="img/pfsense-vm-04-disks.png" caption="CPU: 1 socket, 2 çekirdek." >}}
  {{< slide src="img/pfsense-vm-05-cpu.png" caption="RAM: 2048 MB." >}}
  {{< slide src="img/pfsense-vm-06-memory.png" caption="İlk NIC vmbr0 üzerinde, bu WAN olacak." >}}
  {{< slide src="img/pfsense-vm-07-network.png" caption="Oluşturmadan önceki özet." >}}
  {{< slide src="img/bridge-02-add-nic.png" caption="Hardware sekmesinden ikinci NIC ekleniyor, vmbr1 LAN olacak." >}}
{{< /slideshow >}}

## pfSense kurulumu

Installer'da çoğu şeyi varsayılan bıraktım. Abonelik sorusunda **Install CE** seçtim, dosya sistemi ZFS, tek disk olduğu için havuz tipi Stripe.

```text
Edition:           pfSense CE 2.8.1
Filesystem:        ZFS
Pool type:         Stripe
Partition scheme:  GPT
WAN:               vtnet0 (DHCP)
LAN:               vtnet1
```

{{< slideshow >}}
  {{< slide src="img/pfsense-install-01-copyright.png" caption="Netgate Installer lisans ekranı." >}}
  {{< slide src="img/pfsense-install-02.png" caption="Install pfSense seçiliyor." >}}
  {{< slide src="img/pfsense-install-03.png" caption="Kurulum paketleri ağdan indirileceği için önce ağ ayarı isteniyor." >}}
  {{< slide src="img/pfsense-install-04.png" caption="WAN için vtnet0." >}}
  {{< slide src="img/pfsense-install-05.png" caption="WAN adresini DHCP ile alıyor." >}}
  {{< slide src="img/pfsense-install-06.png" caption="LAN için vtnet1." >}}
  {{< slide src="img/pfsense-install-07.png" caption="LAN varsayılanı 192.168.1.1/24. Ev ağımla aynı aralık, kurulumdan sonra değişecek." >}}
  {{< slide src="img/pfsense-install-08-iface.png" caption="Atamaların özeti: LAN vtnet1, WAN vtnet0." >}}
  {{< slide src="img/pfsense-install-09.png" caption="Plus aboneliği yok, Install CE." >}}
  {{< slide src="img/pfsense-install-10.png" caption="ZFS ve GPT." >}}
  {{< slide src="img/pfsense-install-11.png" caption="Tek disk, Stripe." >}}
  {{< slide src="img/pfsense-install-12-disk.png" caption="32 GB'lık da0 seçiliyor." >}}
  {{< slide src="img/pfsense-install-13.png" caption="Diskin silineceğine dair onay." >}}
  {{< slide src="img/pfsense-install-14-version.png" caption="Sürüm: 2.8.1." >}}
  {{< slide src="img/pfsense-install-15-post.png" caption="Ağ ayarları kurulan sisteme aktarıldı." >}}
  {{< slide src="img/pfsense-install-16.png" caption="Kurulum bitti, reboot." >}}
{{< /slideshow >}}

Installer LAN'a `192.168.1.1/24` vermişti. Ev ağım da `192.168.1.0/24`, yani WAN ile LAN aynı aralığa düşüyordu. İlk boot'tan sonra console menüsünden `2) Set interface(s) IP address` ile LAN'ı değiştirdim:

```text
LAN IPv4 address: 10.10.1.1
Subnet:           24
Gateway on LAN:   empty
```

{{< slideshow >}}
  {{< slide src="img/pfsense-console-menu.png" caption="LAN değiştikten sonra console: WAN 192.168.1.87/24, LAN 10.10.1.1/24." >}}
{{< /slideshow >}}

## Kontrol

Proxmox tarafında baktıklarım:

```bash
pveversion
ip addr show vmbr1
qm config 101
```

`vmbr1` çıktısında `inet` satırı olmamalı. `qm config 101` içinde `net0` satırı `vmbr0`'ı, `net1` satırı `vmbr1`'i göstermeli.

LAN tarafında henüz kimse yok, bu yüzden pfSense'in web arayüzüne de giremiyorum. [Part 2]({{< ref "/homelab/part-2" >}})'de oraya küçük bir Alpine VM koyup arayüze onun üzerinden ulaşıyorum.
