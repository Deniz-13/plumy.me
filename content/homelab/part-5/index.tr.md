---
title: "Homelab Bölüm 5: Kali ve Metasploitable"
date: 2026-05-25
draft: false
build:
  list: local
description: "Metasploitable'ı hazır disk imajından Proxmox'a aldım, ZFS'te açılmayan diski düzelttim, Kali'yi kurdum ve reboot'ta kaybolan macOS route'unu kalıcı yaptım."
tags: ["homelab", "kali", "metasploitable", "proxmox", "pentest", "vlan", "zfs"]
ShowToc: true
TocOpen: true
---

Bu bölümde PENTEST segmentine iki makine geliyor: saldıran Kali ve bilerek zafiyetli bırakılmış Metasploitable 2. İkisi aynı VLAN'da olduğu için birbirlerini doğrudan görüyorlar. Dışarı çıkmak isterlerse pfSense'ten geçmek zorundalar.

```text
PENTEST VLAN 40 / 10.10.40.0/24
        |-- Kali Linux          10.10.40.102
        |-- Metasploitable 2    10.10.40.100
pfSense gateway: 10.10.40.1
```

## Metasploitable: ISO yok, disk var

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 104 / vuln-metasploitable |
| CPU | 1 vCPU |
| RAM | 1 GB |
| Disk | 32 GB, local-zfs |
| Network | vmbr1, VLAN 40 |
| IP | 10.10.40.100 (DHCP) |

Metasploitable hazır bir VMware diski olarak dağıtılıyor, kurulacak bir ISO'su yok. Önce boş bir VM açtım, sonra diski Proxmox'un içinde hazırladım. Proxmox'a rahat girmek için laptop'ta bir alias var:

```sshconfig
Host proxmox
    HostName 192.168.1.10
    User root
```

İlk denemem, diski `qcow2` biçimine çevirip VM config'ine elle yazmaktı:

```bash
cd /var/lib/vz/images/104
wget https://downloads.metasploit.com/data/metasploitable/metasploitable-linux-2.0.0.zip
unzip metasploitable-linux-2.0.0.zip
cd Metasploitable2-Linux
qemu-img convert -f vmdk Metasploitable.vmdk -O qcow2 Metasploitable.qcow2
mv Metasploitable.qcow2 ../
vi /etc/pve/qemu-server/104.conf
```

```text
virtio0: local-zfs:104/Metasploitable.qcow2,iothread=1,size=32G
```

{{< slideshow >}}
  {{< slide src="../part-2/img/metas-vm-hardware.png" caption="Boş VM'in donanımı ve elle yazılmış disk satırı." >}}
  {{< slide src="../part-2/img/metas-01-wget.png" caption="Zip, Proxmox üzerinde indiriliyor." >}}
  {{< slide src="../part-2/img/metas-02-unzip.png" caption="Zip açılıyor." >}}
  {{< slide src="../part-2/img/metas-03.png" caption="vmdk, qcow2'ye çevriliyor." >}}
  {{< slide src="../part-2/img/metas-04.png" caption="Dosya bir üst dizine taşınıyor." >}}
  {{< slide src="../part-2/img/metas-05.png" caption="VM config'lerinin durduğu dizin." >}}
  {{< slide src="../part-2/img/metas-06.png" caption="104.conf açılıyor." >}}
  {{< slide src="../part-2/img/metas-07.png" caption="Hatalı satır: virtio0, dosya adını gösteriyor." >}}
  {{< slide src="../part-2/img/metas-08-check-config.png" caption="Arayüzde de aynı satır görünüyor." >}}
{{< /slideshow >}}

VM açılmadı:

```text
TASK ERROR: unable to parse zfs volume name '104/Metasploitable.qcow2'
```

`local-zfs` dosya tutan bir dizin değil. Her disk bir ZFS volume'u ve `vm-104-disk-1` gibi bir adı var. Dosyayı oraya kopyalayıp yolunu yazmak işe yaramıyor, Proxmox'un diski volume olarak içeri alması gerekiyor:

```bash
qm importdisk 104 /var/lib/vz/images/104/Metasploitable.qcow2 local-zfs
zfs list | grep 104
```

```text
rpool/data/vm-104-disk-0    56K   880G    56K  -
rpool/data/vm-104-disk-1  1.19G   880G  1.19G  -
```

`disk-0`, VM'i oluştururken açılan boş disk. İçinde veri olan `disk-1`. Config'teki satırı ona çevirdim:

```text
virtio0: local-zfs:vm-104-disk-1,iothread=1,size=32G
```

{{< slideshow >}}
  {{< slide src="../part-2/img/metas-zfs-fix-01.png" caption="qm importdisk ile disk ZFS'e alınıyor." >}}
  {{< slide src="../part-2/img/metas-zfs-fix-02.png" caption="zfs list: dolu olan volume vm-104-disk-1." >}}
  {{< slide src="../part-2/img/metas-zfs-fix-03.png" caption="104.conf içinde düzeltilmiş virtio0 satırı." >}}
{{< /slideshow >}}

`qm importdisk` vmdk'yı da doğrudan alıyor, baştan bilseydim `qemu-img` adımını atlardım. VM açılınca web sayfasını jumpbox üzerinden kontrol ettim:

```bash
ssh -L 8081:10.10.40.100:80 admin@10.10.1.50
# http://localhost:8081
```

## Kali

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 105 / prod-kali |
| CPU | 4 vCPU (2 socket × 2 çekirdek) |
| RAM | 4 GB |
| Disk | 64 GB, local-zfs |
| Network | vmbr1, VLAN 40 |
| IP | 10.10.40.102 (DHCP) |

Kali normal ISO kurulumu. Tek diskte varsayılan bölümleme, Xfce ve varsayılan araç seti.

{{< slideshow >}}
  {{< slide src="../part-2/img/kali-vm-config.png" caption="Kali VM özeti: vmbr1, VLAN tag 40." >}}
  {{< slide src="../part-2/img/kali-install-01.png" caption="Graphical install." >}}
  {{< slide src="../part-2/img/kali-install-02.png" caption="Hostname: kali." >}}
  {{< slide src="../part-2/img/kali-install-03.png" caption="Kullanıcı oluşturuluyor." >}}
  {{< slide src="../part-2/img/kali-install-04.png" caption="Parola belirleniyor." >}}
  {{< slide src="../part-2/img/kali-install-05.png" caption="Guided bölümleme, diskin tamamı." >}}
  {{< slide src="../part-2/img/kali-install-06.png" caption="Tek bölüm." >}}
  {{< slide src="../part-2/img/kali-install-07.png" caption="Sonuç: 65 GB ext4 ve 3.5 GB swap." >}}
  {{< slide src="../part-2/img/kali-install-08.png" caption="Diske yazma onayı." >}}
  {{< slide src="../part-2/img/kali-install-09.png" caption="Xfce ve varsayılan araçlar." >}}
  {{< slide src="../part-2/img/kali-install-10.png" caption="GRUB kuruluyor." >}}
  {{< slide src="../part-2/img/kali-install-11.png" caption="GRUB hedefi /dev/sda." >}}
  {{< slide src="../part-2/img/kali-install-12.png" caption="Kurulum bitti." >}}
  {{< slide src="../part-2/img/kali-install-13.png" caption="İlk giriş ekranı." >}}
{{< /slideshow >}}

İki makinenin birbirini gördüğünü Kali'den kontrol etmek için:

```bash
ip addr
ping -c 3 10.10.40.1
ping -c 3 10.10.40.100
nmap -sV 10.10.40.100
```

## Reboot'ta kaybolan route

Bir gün sorunsuz çalıştıktan sonra lab'e döndüm ve hiçbir makineye ulaşamadım:

```text
ssh: connect to host 10.10.1.50 port 22: Operation timed out
```

pfSense'te bir şey değişmemişti. Sorun laptop'taydı: `netstat -rn | grep 10.10` boş dönüyordu. macOS'ta `route add` ile eklenen yol yalnız çalışan sistemde duruyor, reboot'ta siliniyor.

Yolu tekrar eklerken tek tek `/24` yazmak yerine `/16` kullandım, yedi VLAN'ı ve LAN'ı tek satır kapsıyor. Kalıcı olması için de açılışta bu komutu çalıştıran bir LaunchDaemon yazdım, `/Library/LaunchDaemons/com.homelab.route.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.homelab.route</string>
    <key>ProgramArguments</key>
    <array>
        <string>/sbin/route</string>
        <string>-n</string>
        <string>add</string>
        <string>-net</string>
        <string>10.10.0.0/16</string>
        <string>192.168.1.87</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```

```bash
plutil -lint /Library/LaunchDaemons/com.homelab.route.plist
sudo chown root:wheel /Library/LaunchDaemons/com.homelab.route.plist
sudo chmod 644 /Library/LaunchDaemons/com.homelab.route.plist
sudo launchctl load /Library/LaunchDaemons/com.homelab.route.plist
netstat -rn | grep 10.10
# 10.10/16   192.168.1.87   UGSc   en0
```

`launchctl load` eski sözdizimi. Yenisi `sudo launchctl bootstrap system <plist>`. Route'u önce elle eklediysen `File exists` uyarısı normal. Daemon açılışta bir kez çalışıyor, o anda ağ hazır değilse route eklenmeyebilir, bu yüzden reboot'tan sonra `netstat` ile bakıyorum.

[Part 8]({{< ref "/homelab/part-8" >}})'de Tailscale'e geçerken bu daemon'ı kaldırıyorum. Evin dışındayken aynı route işleri bozuyor.

Saldıran ve hedef hazır, ama aralarında ne geçtiğini gören bir şey yok. [Part 6]({{< ref "/homelab/part-6" >}})'da Wazuh'u kuruyorum.
