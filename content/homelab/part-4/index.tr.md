---
title: "Homelab Bölüm 4: Docker Host, Portainer ve Macvlan"
date: 2026-05-24
draft: false
build:
  list: local
description: "VLAN 30'da Ubuntu üzerine Docker ve Portainer kurdum, container'lara macvlan ile kendi IP'lerini verdim, zafiyetli uygulamaları ve n8n'i ayağa kaldırdım."
tags: ["homelab", "docker", "portainer", "macvlan", "ubuntu", "n8n", "networking"]
ShowToc: true
TocOpen: true
---

Lab'de çalışacak servislerin çoğu container: n8n, zafiyetli web uygulamaları, ileride phishing analizi için kuracağım parçalar. Hepsi [Part 3]({{< ref "/homelab/part-3" >}})'te açtığım CONTAINER segmentindeki tek bir Docker host'ta duracak.

Docker varsayılan ayarda bütün container'ları host'un IP'sinin arkasına saklıyor. pfSense'ten ve Wazuh'tan bakınca hepsi `10.10.30.100` görünür, "yalnız n8n internete çıksın" gibi bir kural yazılamaz. Bu yüzden macvlan kullandım: her container VLAN 30'da kendi IP'siyle, ayrı bir makine gibi duruyor.

## Docker host

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 103 / prod-docker |
| İşletim sistemi | Ubuntu Server 26.04 |
| CPU | 4 vCPU (2 socket × 2 çekirdek) |
| RAM | 6 GB |
| Disk | 64 GB, local-zfs |
| Network | vmbr1, VLAN 30 |
| IP | 10.10.30.100 (pfSense DHCP) |

{{< slideshow >}}
  {{< slide src="../part-1/img/ubuntu-vm-01-general.png" caption="VM ID 103, ad prod-docker." >}}
  {{< slide src="../part-1/img/ubuntu-vm-02-os.png" caption="Ubuntu Server ISO'su." >}}
  {{< slide src="../part-1/img/ubuntu-vm-03-system.png" caption="System sekmesi varsayılan." >}}
  {{< slide src="../part-1/img/ubuntu-vm-04-disks.png" caption="Disk: 64 GB." >}}
  {{< slide src="../part-1/img/ubuntu-vm-06-memory.png" caption="CPU: 2 socket × 2 çekirdek." >}}
  {{< slide src="../part-1/img/ubuntu-vm-05-cpu.png" caption="RAM: 6144 MB." >}}
  {{< slide src="../part-1/img/ubuntu-vm-07-network.png" caption="NIC vmbr1 üzerinde, VLAN tag 30." >}}
  {{< slide src="../part-1/img/ubuntu-vm-08-confirm.png" caption="Oluşturmadan önceki özet." >}}
{{< /slideshow >}}

Ubuntu installer'da iki şeye dikkat ettim. OpenSSH'i kurulum sırasında seçtim, çünkü makineyi jumpbox üzerinden yöneteceğim. Snap listesinden hiçbir şey seçmedim, Docker'ı kendi APT repo'sundan kuracağım.

Varsayılan LVM düzeni diskin yarısını boşta bırakıyor: 64 GB diskte root 31 GB, kalan 31 GB LVM içinde ayrılmamış duruyor. Yer daralırsa önce orayı büyütürüm.

{{< slideshow >}}
  {{< slide src="../part-1/img/ubuntu-install-01.png" caption="Dil." >}}
  {{< slide src="../part-1/img/ubuntu-install-02.png" caption="Klavye." >}}
  {{< slide src="../part-1/img/ubuntu-install-03.png" caption="Normal Ubuntu Server, minimized değil." >}}
  {{< slide src="../part-1/img/ubuntu-install-04.png" caption="VLAN 30'dan gelen DHCP lease: 10.10.30.100." >}}
  {{< slide src="../part-1/img/ubuntu-install-05.png" caption="Proxy yok." >}}
  {{< slide src="../part-1/img/ubuntu-install-06.png" caption="Mirror testi geçti, yani VLAN 30'dan internet çalışıyor." >}}
  {{< slide src="../part-1/img/ubuntu-install-07.png" caption="Diskin tamamı, LVM açık." >}}
  {{< slide src="../part-1/img/ubuntu-install-08.png" caption="Root 31 GB, LVM içinde 31 GB boş." >}}
  {{< slide src="../part-1/img/ubuntu-install-09.png" caption="Diske yazma onayı." >}}
  {{< slide src="../part-1/img/ubuntu-install-10.png" caption="Hostname docker-host, kullanıcı plumy." >}}
  {{< slide src="../part-1/img/ubuntu-install-11.png" caption="Ubuntu Pro atlandı." >}}
  {{< slide src="../part-1/img/ubuntu-install-12.png" caption="OpenSSH seçildi." >}}
  {{< slide src="../part-1/img/ubuntu-install-13.png" caption="Snap listesi boş bırakıldı." >}}
  {{< slide src="../part-1/img/ubuntu-install-14-no-pkgs.png" caption="Kurulum bitti, reboot." >}}
{{< /slideshow >}}

Her seferinde jumpbox'ı elle yazmamak için laptop'taki `~/.ssh/config` dosyasına alias'ları ekledim:

```sshconfig
Host jumpbox
    HostName 10.10.1.50
    User admin

Host docker
    HostName 10.10.30.100
    User plumy
    ProxyJump jumpbox

Host pfsense
    HostName 10.10.1.1
    User admin
    ProxyJump jumpbox
    LocalForward 8080 10.10.1.1:80

Host portainer
    HostName 10.10.30.100
    User plumy
    ProxyJump jumpbox
    LocalForward 9443 10.10.30.100:9443
```

Artık `ssh docker` yetiyor. Jumpbox'ın adresi Part 11'de `10.10.10.50` oluyor, o zaman ilk satırı değiştirmek gerekiyor.

## Docker ve Portainer

[Docker'ın Ubuntu sayfasındaki](https://docs.docker.com/engine/install/ubuntu/) adımları izledim:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run hello-world
```

`sudo` yazmadan kullanmak için kullanıcıyı `docker` grubuna ekledim. Bu gruptaki bir kullanıcı host'ta fiilen root yetkisine sahip olur, çünkü istediği dizini container'a bağlayabilir.

```bash
sudo usermod -aG docker plumy
newgrp docker
docker ps
```

```bash
docker volume create portainer_data

docker run -d \
  -p 9443:9443 \
  --name portainer \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:latest
```

`ssh portainer` bağlantısı açıkken arayüz `https://localhost:9443` adresinde. İlk girişte admin kullanıcısını oluşturup local ortama bağlandım.

{{< slideshow >}}
  {{< slide src="../part-1/img/portainer-03-user.png" caption="Local ortam görünüyor, Live connect ile giriliyor." >}}
  {{< slide src="../part-1/img/portainer-04-live-connect.png" caption="Local ortamın özeti: iki container, iki image." >}}
{{< /slideshow >}}

## Macvlan

VLAN 30'un içinden container'lar için küçük bir blok ayırdım. DHCP havuzuyla çakışmıyor:

```text
10.10.30.0/26      -> container'lar (macvlan)
10.10.30.100       -> Docker host
10.10.30.100-200   -> pfSense DHCP havuzu
```

`/26` 62 host adresi veriyor. Biri pfSense'in (`.1`), geriye 61 kalıyor ve bana fazlasıyla yetiyor.

Önce container ağının hangi karta bağlanacağını bulmak gerekiyor. Docker host'ta `ip a` çıktısında `10.10.30.100` adresi `ens18` üzerindeydi.

Portainer'da macvlan iki adım. Önce ayarları tutan bir configuration nesnesi oluşturuluyor (`vlan30-config`), sonra ondan asıl ağ (`vlan30-dockerhosts`):

```text
Driver:           macvlan
Parent:           ens18
Subnet:           10.10.30.0/26
Gateway:          10.10.30.1
Manual attach:    enabled
```

İlk denemede iki değeri yanlış düşündüm. Gateway'e `10.10.30.255` yazmak olmaz, o `/24`'ün broadcast adresi, gateway pfSense'in `.1` adresi. IP range'e `10.10.30.63/26` yazmak da olmaz, `.63` bu bloğun broadcast adresi.

**Enable manual container attachment** açık olmalı ki container'a IP'yi ben verebileyim. Yoksa Docker sıradaki adresi dağıtıyor, container yeniden oluşunca IP değişebiliyor ve o IP'ye yazılmış firewall kuralı boşa düşüyor.

{{< slideshow >}}
  {{< slide src="../part-2/img/macvlan-01-ipa.png" caption="Docker host'ta ip a: 10.10.30.100, ens18 üzerinde." >}}
  {{< slide src="../part-2/img/macvlan-02.png" caption="vlan30-config: parent, subnet ve gateway." >}}
  {{< slide src="../part-2/img/macvlan-03.png" caption="vlan30-dockerhosts ağı bu config'ten oluşturuluyor, manual attach açık." >}}
{{< /slideshow >}}

Compose ile aynı ağa sabit IP'yle bağlanmak:

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n
    container_name: prod-n8n
    networks:
      vlan30-dockerhosts:
        ipv4_address: 10.10.30.10

networks:
  vlan30-dockerhosts:
    external: true
```

### Host kendi container'ına ulaşamıyor

İlk container'ı açınca garip bir şey oldu. Docker host'tan attığım istek takılı kaldı, jumpbox'tan aynı istek cevap aldı:

```bash
# Docker host (10.10.30.100)
curl -I http://10.10.30.2
# (hangs)

# Alpine jumpbox (10.10.1.50)
curl -I http://10.10.30.2
# HTTP/1.1 200 OK
```

İlk bakışta ayar hatası gibi duruyor ama macvlan böyle çalışıyor. Linux, bir ağ kartı ile onun üstündeki macvlan arayüzleri arasında trafik geçirmiyor. Host'a ek bir macvlan arayüzü açarak aşılabiliyor. Ben aşmadım, çünkü bu container'lara Kali'den ve laptop'tan ulaşıyorum, host'un onlarla konuşması gerekmiyor. Macvlan'ı test ederken isteği başka bir makineden at.

## Zafiyetli uygulamalar ve n8n

Üç hedefi Portainer'dan, hepsi `vlan30-dockerhosts` ağında olacak şekilde açtım:

| Container | Image |
| --- | --- |
| prod-bwapp | `raesene/bwapp` |
| prod-dvwapp | `vulnerables/web-dvwa` |
| prod-webgoat | `webgoat/webgoat` |

bWAPP ilk açılışta veritabanını kurmak için `install.php` sayfasına bir kez girmeni istiyor. Bu üçü bilerek delik uygulamalar, internete açılmamalı.

{{< slideshow >}}
  {{< slide src="../part-2/img/containers-01.png" caption="bWAPP container'ı, ağ olarak vlan30-dockerhosts." >}}
  {{< slide src="../part-2/img/containers-02.png" caption="DVWA." >}}
  {{< slide src="../part-2/img/containers-03.png" caption="WebGoat." >}}
  {{< slide src="../part-2/img/containers-04.png" caption="bWAPP install.php, tunnel üzerinden." >}}
  {{< slide src="../part-2/img/containers-05.png" caption="bWAPP giriş sayfası." >}}
  {{< slide src="../part-2/img/containers-06.png" caption="WebGoat giriş sayfası." >}}
{{< /slideshow >}}

n8n'e `10.10.30.10` verdim. Ona bağlı servisler geldikçe `.11`, `.12` diye devam edecek. Arayüze yine jumpbox üzerinden giriyorum:

```sh
ssh -L 5678:10.10.30.10:5678 admin@10.10.1.50
# http://localhost:5678
```

{{< slideshow >}}
  {{< slide src="../part-2/img/n8n-01.png" caption="n8n container'ı, IPv4 adresi 10.10.30.10." >}}
  {{< slide src="../part-2/img/n8n-02.png" caption="n8n ilk kurulum ekranı, henüz workflow yok." >}}
{{< /slideshow >}}

## Kontrol

```bash
# Docker host
docker ps
docker network ls
docker inspect prod-n8n | grep 10.10.30.10

# jumpbox
curl -I http://10.10.30.10:5678
```

[Part 5]({{< ref "/homelab/part-5" >}})'te PENTEST segmentine Kali ile Metasploitable'ı ekliyorum.
