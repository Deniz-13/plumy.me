---
title: "Homelab Bölüm 6: Wazuh SIEM Temeli"
date: 2026-05-28
draft: false
build:
  list: local
description: "DEFENCE segmentine Wazuh kurdum, Docker host'a agent ekledim, sessizce boş dönen Docker event'lerini düzelttim ve pfSense loglarını syslog ile aldım."
tags: ["homelab", "wazuh", "siem", "pfsense", "syslog", "docker", "monitoring"]
ShowToc: true
TocOpen: true
---

[Part 5]({{< ref "/homelab/part-5" >}}) sonunda saldıran ve hedef hazırdı ama aralarındaki trafiği kaydeden bir şey yoktu. Bu bölümde Wazuh'u kurup iki kaynak bağlıyorum: agent ile Docker host, syslog ile pfSense.

Kali ve Metasploitable'a agent kurmadım. Onlar saldıran ve hedef, bıraktıkları izi ağdan ve diğer makinelerin loglarından görmek istiyorum.

```text
Docker host 10.10.30.100 -- Wazuh agent ----> Wazuh 10.10.10.99
pfSense -------------------- syslog UDP 514 -> Wazuh 10.10.10.99
```

## Wazuh VM

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 106 / prod-wazuh |
| İşletim sistemi | Ubuntu Server 26.04 |
| CPU | 4 vCPU (2 socket × 2 çekirdek) |
| RAM | 8 GB |
| Disk | 128 GB, local-zfs |
| Network | vmbr1, VLAN 10 |
| IP | 10.10.10.99 (statik) |

RAM'i 8 GB yaptım, çünkü 4 GB ile dashboard'da bir şey aradığım anda makine swap'e düşüyordu.

Kurulum Docker host'la aynı, tek fark IP'yi elle vermem. Installer'daki varsayılan LVM düzeni burada da diskin yarısını kullanıyor: root 63 GB, 63 GB boşta. Log biriktiren bir makinede bu alan lazım olacak.

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-vm-specs.png" caption="VM özeti: 4 vCPU, 8 GB RAM, 128 GB disk, VLAN 10." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-01.png" caption="Normal Ubuntu Server." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-02.png" caption="DHCP'den .100 gelmiş, Manual'a çeviriyorum." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-03.png" caption="Statik adres 10.10.10.99, gateway 10.10.10.1." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-04.png" caption="128 GB diskin tamamı, LVM açık." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-05.png" caption="Root 63 GB, LVM içinde 63 GB boş." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-06.png" caption="Hostname wazuh, kullanıcı plumy." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-07.png" caption="OpenSSH seçildi." >}}
{{< /slideshow >}}

Server, indexer ve dashboard'ı tek makineye kuran all-in-one betiğini kullandım:

```bash
ssh -J admin@10.10.1.50 plumy@10.10.10.99
sudo apt update && sudo apt upgrade -y
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

```text
INFO: --- Summary ---
INFO: You can access the web interface https://<wazuh-dashboard-ip>:443
    User: admin
    Password: ...
INFO: Installation finished.
```

Admin parolası bu özette bir kez yazılıyor, not almadan terminali kapatma.

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-first-login.png" caption="İlk giriş: henüz agent yok, alert'ler Wazuh makinesinin kendisinden." >}}
{{< /slideshow >}}

## Docker host'a agent

```bash
sudo su
apt-get install -y gnupg apt-transport-https
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  | tee -a /etc/apt/sources.list.d/wazuh.list
apt-get update
WAZUH_MANAGER="10.10.10.99" apt-get install -y wazuh-agent
systemctl daemon-reload
systemctl enable --now wazuh-agent
```

Agent host'un kendi loglarını topluyor. Container'ların başlayıp durmasını da görmek için Docker host'taki `/var/ossec/etc/ossec.conf` dosyasına docker-listener'ı ekledim:

```xml
<wodle name="docker-listener">
  <disabled>no</disabled>
  <attempts>5</attempts>
  <run_on_start>yes</run_on_start>
  <interval>10m</interval>
</wodle>
```

```bash
sudo usermod -aG docker wazuh
sudo systemctl restart wazuh-agent
```

### Hata vermeden boş dönen event'ler

Agent aktif görünüyordu, `ossec.log` "Starting to listening Docker events" diyordu. Discover'da ise `data.docker.Action:*` araması boştu. Gelen tek şey `dockerd`'nin kendi hata satırlarıydı (`rule.id: 86003`).

docker-listener container event'lerini Python'un `docker` modülüyle okuyor. Modül kurulu değilse dinlemeye başladığını yazıyor ama event üretmiyor. Docker host'ta baktım:

```bash
python3 -c "import docker; print(docker.__version__)"
# ModuleNotFoundError: No module named 'docker'
```

`pip install` burada `externally-managed-environment` hatasıyla duruyor, çünkü Ubuntu sistem Python'unu `apt`'e bırakıyor. Agent de sistem Python'unu kullandığı için doğru yer zaten orası:

```bash
sudo apt update && sudo apt install -y python3-docker
sudo systemctl restart wazuh-agent
docker restart portainer
```

Son satır deneme için. Bir container'ı yeniden başlatınca Discover'da `data.docker.Action`, `data.docker.Type` ve container adı dolu geldi.

```text
agent.name:docker-host and rule.groups:docker
```

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-docker-events-dockerhost.png" caption="183 Docker event'i. Üsttekiler WebGoat container'ının healthcheck'i." >}}
  {{< slide src="../part-3/img/wazuh-agents-dashboard.png" caption="Agent listesi. honeypot, Part 7'de kurulan T-Pot makinesi." >}}
{{< /slideshow >}}

## pfSense: agent yerine syslog

pfSense'e de agent kurmayı düşündüm, FreeBSD paket repo'sunu açıp `pkg update` bile çalıştırdım. Sonra vazgeçtim, pfSense zaten loglarını uzak bir syslog sunucusuna gönderebiliyor.

Önce Wazuh tarafında dinleyiciyi açtım, `/var/ossec/etc/ossec.conf`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.10.0.0/16</allowed-ips>
  <local_ip>10.10.10.99</local_ip>
</remote>
```

Hiçbir kurala uymayan logları da görebilmek için aynı dosyadaki mevcut `<global>` bloğunda arşivi açtım:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

Bu iki satır gelen her event'i `/var/ossec/logs/archives/` altına yazıyor, dashboard'a eklemiyor. Kurulumda işe yarıyor ama disk hızlı doluyor. Sorunu bulduktan sonra kapatmak mantıklı. Ayrıntısı [Wazuh'un global ayarlar sayfasında](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/global.html).

```bash
sudo systemctl restart wazuh-manager
sudo grep "Remote syslog allowed" /var/ossec/logs/ossec.log
# Remote syslog allowed from: '10.10.0.0/16'
```

Sonra pfSense'te **Status → System Logs → Settings → Remote Logging** altında sunucu olarak `10.10.10.99` yazdım ve system, firewall, DNS, DHCP ve authentication loglarını seçtim.

Sıra burada fark ediyor. pfSense'in `syslogd` servisi, Wazuh dinlemiyorken "Connection refused" alırsa göndermeyi bırakıyor ve kendiliğinden yeniden denemiyor. Wazuh manager'ı her yeniden başlattığımda ardından pfSense'te **Status → Services → syslogd**'yi de yeniden başlatıyorum.

Paketlerin gelip gelmediğine Wazuh makinesinde baktım:

```bash
sudo tcpdump -i any udp port 514 -nn
sudo tail -f /var/ossec/logs/archives/archives.log
```

{{< slideshow >}}
  {{< slide src="../part-3/img/pfsense-remote-logging.png" caption="pfSense logları 10.10.10.99'a gönderiyor, beş kategori seçili." >}}
  {{< slide src="../part-3/img/wazuh-archives-tail.png" caption="tcpdump: 10.10.10.1'den Wazuh'a syslog paketleri." >}}
{{< /slideshow >}}

`tcpdump` paketi gösteriyor ama arşivde satır yoksa sorun `<remote>` bloğunda. İkisi de boşsa pfSense tarafında.

[Part 7]({{< ref "/homelab/part-7" >}})'de bu hatta iki kaynak daha ekliyorum: pfSense üzerinde Snort ve HONEYPOT segmentinde T-Pot.
