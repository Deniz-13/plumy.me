---
title: "Homelab Bölüm 9: FLARE-VM ve REMnux Malware Analysis Segmenti"
date: 2026-05-29T12:00:00+03:00
draft: false
build:
  list: local
description: "Zararlı yazılım analizi için FLARE-VM ve REMnux'u VLAN 99'a kurdum. Defender'ı kapatma sırası, REMnux diskinin boot etmemesi ve henüz denemediğim INetSim planı."
tags: ["homelab", "malware-analysis", "flare-vm", "remnux", "inetsim", "proxmox", "isolation"]
ShowToc: true
TocOpen: true
---

Lab'in geri kalanında bir makineyi ağa bağlamak için uğraşıyorum. VLAN 99'da tersi geçerli: zararlı yazılım çalıştıracağım makineler ne internete ne diğer VLAN'lara ulaşabilmeli.

İki makine var. FLARE-VM, örneğin çalışacağı Windows. REMnux, onun trafiğini karşılayacak Linux.

```text
FLARE-VM 10.10.99.20
        |  gateway + DNS
        v
REMnux 10.10.99.10
        |
   (no gateway)
```

FLARE'in gateway'i ve DNS'i pfSense yerine REMnux. REMnux'un gateway alanı boş. Zararlı yazılım bir adres sorduğunda cevabı REMnux verecek, paketin gidecek başka yeri olmayacak.

Burada Wazuh agent da yok. Agent, Wazuh'a sürekli açık bir bağlantı tutuyor. Kapalı olması gereken ağda dışarıya giden bir kanal istemiyorum. Bazı zararlılar izleme aracı görünce davranışını da değiştiriyor. Olanı makinenin içinden Procmon ve ProcDOT ile, ağ tarafını REMnux'tan izleyeceğim.

## FLARE-VM

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 110 / lab-flarevm |
| İşletim sistemi | Windows 10 22H2 |
| CPU | 6 vCPU (2 socket × 3 çekirdek) |
| RAM | 16 GB |
| Disk | 128 GB |
| Firmware | UEFI, q35 |
| Network | vmbr1 |

FLARE-VM hazır bir imaj değil, temiz bir Windows'un üstüne çalışan bir kurulum betiği. Betik araçları internetten indirdiği için izolasyon sona kalıyor. Aşağıdaki ekranda ağ kartında VLAN tag'i yok, makine kurulum boyunca lab'in LAN'ından internete çıkıyor. İçinde bir örnek çalıştırmadan önce karta tag `99` vermek şart.

Windows kurulumu diski görmüyor, çünkü disk VirtIO SCSI'ye bağlı. Kurulum ekranında VirtIO ISO'sundan `amd64\w10\vioscsi.inf` sürücüsünü gösterdim, Windows açıldıktan sonra da aynı ISO'daki `virtio-win-gt-x64` paketini kurdum.

{{< slideshow >}}
  {{< slide src="../part-5/img/flare-vm-desktop.png" caption="lab-flarevm donanımı: 6 vCPU, 16 GB RAM, vmbr1, tag yok." >}}
  {{< slide src="../part-5/img/flare-vm-virtio-drivers.png" caption="Kurulumda VirtIO SCSI sürücüsü seçiliyor." >}}
  {{< slide src="../part-5/img/flare-vm-driver-install.png" caption="Masaüstünde kalan VirtIO sürücüleri kuruluyor." >}}
{{< /slideshow >}}

### Güncellemeyi ve Defender'ı kapatmak

FLARE'in araçları Defender'a zararlı görünüyor, açık kalırsa kurulum sırasında dosyaları silebiliyor. Sırasıyla:

1. `gpedit.msc` → **Windows Update → Configure Automatic Updates** → Disabled
2. Resource Monitor'da `MsMpEng.exe` → **Suspend Process**
3. Windows Security'de real-time, cloud-delivered ve sample submission → kapalı
4. `gpedit.msc` → **Turn off real-time protection** → Enabled
5. `gpedit.msc` → **Turn off Microsoft Defender Antivirus** → Enabled
6. Yeniden başlat

Bunlar yalnız bu VM için. Günlük kullandığın Windows'ta yapma.

{{< slideshow >}}
  {{< slide src="../part-5/img/flare-vm-disable-updates.png" caption="gpedit.msc açılıyor." >}}
  {{< slide src="../part-5/img/flare-vm-security-settings.png" caption="Configure Automatic Updates → Disabled." >}}
  {{< slide src="../part-5/img/flare-vm-disable-tamper.png" caption="MsMpEng.exe, yani Defender'ın kendisi, askıya alınıyor." >}}
  {{< slide src="../part-5/img/flare-vm-install-script.png" caption="Windows Security'de üç koruma kapalı." >}}
  {{< slide src="../part-5/img/flare-vm-installer-running.png" caption="Turn off real-time protection → Enabled." >}}
  {{< slide src="../part-5/img/flare-vm-reboot.png" caption="Turn off Microsoft Defender Antivirus → Enabled, sonra yeniden başlatma." >}}
{{< /slideshow >}}

Buradan sonra bir şey ters giderse geri dönebilmek için `clean-windows-before-flare` adıyla snapshot aldım. Kurulumun kendisi yönetici PowerShell'de, [FLARE-VM deposundaki](https://github.com/mandiant/flare-vm) adımlarla:

```powershell
cd $env:USERPROFILE\Desktop
(New-Object net.webclient).DownloadFile(
  'https://raw.githubusercontent.com/mandiant/flare-vm/main/install.ps1',
  "$([Environment]::GetFolderPath('Desktop'))\install.ps1"
)
Unblock-File .\install.ps1
Set-ExecutionPolicy Unrestricted -Scope CurrentUser -Force
.\install.ps1
```

{{< slideshow >}}
  {{< slide src="../part-5/img/flare-vm-installed.png" caption="FLARE-VM masaüstü. Duvar kâğıdındaki INTERNET ENABLED yazısı, izolasyonun daha yapılmadığını gösteriyor." >}}
{{< /slideshow >}}

Kurulum bitince ikinci snapshot'ı aldım: `clean-flare-installed`.

## REMnux

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 111 / lab-remnux |
| CPU | 4 vCPU (2 socket × 2 çekirdek) |
| RAM | 8 GB |
| Disk | 128 GB |
| Network | vmbr1, VLAN 99 |

[REMnux](https://remnux.org) kurulu bir disk imajı olarak iniyor. Proxmox'ta bu imaj ancak var olan bir VM'e aktarılabiliyor, bu yüzden önce ISO'suz boş bir VM oluşturdum, sonra host'un kabuğunda:

```bash
mkdir -p /var/lib/vz/images/remnux
cd /var/lib/vz/images/remnux
curl -L -C - --progress-bar -o remnux.qcow2 "<REMNUX_QCOW2_URL>"
qm importdisk 111 /var/lib/vz/images/remnux/remnux.qcow2 local-zfs
```

VM'i başlattığımda REMnux açılmadı, makine CD-ROM'dan ve ağdan boot etmeye çalışıyordu. Aktarılan disk VM'e takılı değildi, Hardware sayfasında "Unused Disk" olarak duruyordu. Diski takıp boot sırasının başına aldım:

```bash
qm set 111 --scsihw virtio-scsi-pci
qm set 111 --scsi1 local-zfs:vm-111-disk-1
qm set 111 --boot order=scsi1
```

{{< slideshow >}}
  {{< slide src="../part-5/img/remnux-empty-vm-confirm.png" caption="Aktarımdan önce boş VM: VLAN 99, ISO yok." >}}
  {{< slide src="../part-5/img/remnux-attach-unused-disk.png" caption="Unused Disk, SCSI 1 olarak takılıyor." >}}
  {{< slide src="../part-5/img/remnux-first-boot.png" caption="REMnux açıldı." >}}
{{< /slideshow >}}

## VLAN tag'i izolasyon değil

VLAN 99'un pfSense'te bir bacağı var ve kurulumdan kalma geniş izin kuralı bu bölümü yazdığım aşamada hâlâ duruyor. Tag, trafiği ayırıyor ama kapatmıyor. Kapatan şey [Part 11]({{< ref "/homelab/part-11" >}})'deki kurallar.

İkinci seçenek, VLAN 99'u pfSense'e hiç bağlamamak. Fiziksel karta ve pfSense'e bağlı olmayan bir Proxmox bridge'inde paketin çıkacağı yol olmuyor, firewall kuralında yapılacak bir hata da bunu değiştirmiyor:

```text
auto vmbr99
iface vmbr99 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
```

Ben `vmbr1` ve tag 99 ile kurdum. İlk gerçek örneği çalıştırmadan önce `vmbr99`'a geçmek daha güvenli olur, çünkü iki makinenin birbirinden başka kimseyle konuşmasına gerek yok.

## INetSim, henüz denenmedi

INetSim, DNS ve HTTP gibi servislerin sahtesini çalıştırıyor. Zararlı bir alan adı sorduğunda her seferinde REMnux'un adresini alacak, bağlandığında da karşısında sahte bir web sunucusu bulacak. Planladığım ağ ayarı:

| Makine | IP | Gateway | DNS |
| --- | --- | --- | --- |
| FLARE-VM | 10.10.99.20/24 | 10.10.99.10 | 10.10.99.10 |
| REMnux | 10.10.99.10/24 | boş | 127.0.0.1 |

REMnux'ta `/etc/inetsim/inetsim.conf`:

```text
service_bind_address    10.10.99.10
dns_default_ip          10.10.99.10
```

```bash
sudo systemctl restart inetsim
```

İlk örnekten önce FLARE'de çalıştıracağım kontroller ve beklediğim sonuçlar:

```powershell
ping 10.10.99.10            # REMnux: OK
nslookup microsoft.com      # 10.10.99.10
curl.exe http://example.com # INetSim page
ping 8.8.8.8                # timeout
ping 10.10.10.99            # Wazuh: timeout
```

Her örnekten önce snapshot alıp analizden sonra temiz hâle döneceğim. Bir örneğin geride ne bıraktığını elle temizleyerek bilemem.

[Part 10]({{< ref "/homelab/part-10" >}})'da lab'e Windows domain'i ekliyorum: Active Directory, DNS ve DHCP.
