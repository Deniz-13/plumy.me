---
title: "Homelab Bölüm 7: Snort IDS ve T-Pot Honeypot Telemetry"
date: 2026-05-28T12:00:00+03:00
draft: false
build:
  list: local
description: "pfSense'e Snort, HONEYPOT segmentine T-Pot kurdum. Wazuh'ta görünmeyen Snort alert'lerinin üç ayrı sebebi ve boş kalan saldırı haritası."
tags: ["homelab", "snort", "ids", "tpot", "honeypot", "wazuh", "suricata", "pfsense"]
ShowToc: true
TocOpen: true
---

[Part 6]({{< ref "/homelab/part-6" >}})'da Wazuh log toplamaya başlamıştı. Şimdi ona saldırı gören iki kaynak ekliyorum: pfSense üzerinde Snort ve HONEYPOT segmentinde T-Pot.

İkisini kurmak kolaydı. Vaktin çoğu, Snort'un ürettiği alert'in neden Wazuh'ta görünmediğini bulmaya gitti.

```text
Kali 10.10.40.102  ->  T-Pot 10.10.50.50

pfSense Snort -> pfSense system log -> syslog -> Wazuh 10.10.10.99
T-Pot Suricata eve.json -> Wazuh agent -------> Wazuh 10.10.10.99
```

## Snort

```text
System -> Package Manager -> Available Packages -> snort -> Install
Services -> Snort
```

**Global Settings** altında Snort GPLv2 Community ve ET Open kurallarını açıp **Updates** sekmesinden indirdim. Sonra WAN ve LAN için birer interface ekledim ve ikisinde de **Send Alerts to System Log**'u işaretledim. Blocking kapalı, yani Snort trafiği yalnız izliyor, kesmiyor.

ET Open kategorilerinin hepsini seçince 2 GB RAM'li pfSense'e fazla geliyor. Şu dördüyle yetindim:

```text
snort-community.rules
emerging-scan.rules
emerging-exploit.rules
emerging-malware.rules
```

{{< slideshow >}}
  {{< slide src="../part-3/img/snort-01-search.png" caption="Package Manager'da snort." >}}
  {{< slide src="../part-3/img/snort-02-installed.png" caption="Paket kuruldu." >}}
  {{< slide src="../part-3/img/snort-06-global-rules.png" caption="Kural kaynakları: GPLv2 Community, ET Open ve OpenAppID." >}}
  {{< slide src="../part-3/img/snort-07-update.png" caption="Kurallar indirildi." >}}
  {{< slide src="../part-3/img/snort-03-wan-iface.png" caption="WAN interface'i, Send Alerts to System Log açık." >}}
  {{< slide src="../part-3/img/snort-04-lan-iface.png" caption="LAN interface'i aynı ayarlarla." >}}
  {{< slide src="../part-3/img/snort-08-categories.png" caption="Kategori ekranı. Burada hepsi seçili, sonra dörde indirdim." >}}
  {{< slide src="../part-3/img/snort-05-iface-overview.png" caption="Snort iki interface'te çalışıyor, blocking kapalı." >}}
  {{< slide src="../part-3/img/snort-09-service-running.png" caption="Status → Services altında snort çalışıyor." >}}
{{< /slideshow >}}

Denemek için zararsız bir test adresi var. Döndürdüğü metin, root yetkisi almış bir komutun çıktısına benziyor ve Snort'un 498 numaralı kuralını tetikliyor:

```bash
curl http://testmynids.org/uid/index.html
```

{{< slideshow >}}
  {{< slide src="../part-3/img/snort-10-alerts.png" caption="İlk alert: INDICATOR-COMPROMISE id check returned root." >}}
{{< /slideshow >}}

## Alert pfSense'te var, Wazuh'ta yok

Snort'un kendi sayfasında alert duruyordu. Wazuh'ta `snort` diye aradığımda çıkan üç kayıt ise benim az önce çalıştırdığım `sudo grep -i snort ...` komutlarıydı.

{{< slideshow >}}
  {{< slide src="../part-3/img/snort-11-wazuh-discover.png" caption="snort araması: üç kayıt, üçü de benim sudo komutlarım." >}}
{{< /slideshow >}}

Arka arkaya üç sorun çıktı.

**Alert system log'a yazılmıyordu.** Snort alert'leri `/var/log/snort/<iface>/alert` dosyasında tutuyor, pfSense o dosyayı syslog ile göndermiyor. **Send Alerts to System Log** kutusu bunun için. İşaretledikten sonra Snort'u yeniden başlatmak gerekiyor.

**Wazuh satırı tanımıyordu.** pfSense'teki Snort, alert'i CSV olarak yazıyor. Wazuh'un hazır `snort-full` ve `snort-fast` decoder'ları bu biçime uymuyor:

```text
05/26/26-13:28:52.312298 ,1,498,11,"...",TCP,src,sport,dst,dport,...
```

Wazuh manager'da kendi decoder'ımı yazdım, `/var/ossec/etc/decoders/local_decoder.xml`:

```xml
<decoder name="snort-csv">
  <prematch>^\d\d/\d\d/\d\d-\d\d:\d\d:\d\d.\d+ ,</prematch>
</decoder>
<decoder name="snort-csv-fields">
  <parent>snort-csv</parent>
  <regex>"([^"]+)",(\w+),([\d.]+),(\d*),([\d.]+),(\d*),\d+,([^,]+),(\d+)</regex>
  <order>id,protocol,srcip,srcport,dstip,dstport,extra_data,severity</order>
</decoder>
```

Ve `/var/ossec/etc/rules/local_rules.xml` içine bir kural:

```xml
<group name="snort,">
  <rule id="100100" level="5">
    <decoded_as>snort-csv</decoded_as>
    <description>Snort alert</description>
  </rule>
</group>
```

```bash
sudo systemctl restart wazuh-manager
```

`sudo /var/ossec/bin/wazuh-logtest` aracına pfSense'ten gelen gerçek bir satırı yapıştırınca `decoder: snort-csv` ve `id: 100100` çıkıyor.

Bu testte decoder adını ve kural numarasını doğruladım, IP ve port alanlarının dolduğunu ayrıca kontrol etmedim. İkinci decoder'ın regex'inden şüpheliyim: Wazuh'un varsayılan regex motorunun [desteklediği ifadeler](https://www.ossec.net/docs/docs/syntax/regex.html) arasında `[^"]+` ve `[\d.]+` gibi köşeli parantezli sınıflar yok. `srcip` boş geliyorsa etiketi `<regex type="pcre2">` yapıp yeniden dene. `id` alanına da dikkat et: ilk grup alert metnini yakaladığı için oraya numara değil açıklama yazılıyor.

**Aramam yanlıştı.** Alert artık geliyordu ama `snort` araması hâlâ boştu. Alert metninde "snort" kelimesi geçmiyor. İşe yarayan aramalar:

```text
rule.id:100100
decoder.name:snort-csv
```

## T-Pot

T-Pot, birçok honeypot'u Docker container'ları olarak tek makinede çalıştıran hazır bir paket.

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 107 / vuln-honeypot |
| İşletim sistemi | Ubuntu Server 26.04 |
| CPU | 4 vCPU (2 socket × 2 çekirdek) |
| RAM | 8 GB |
| Disk | 64 GB |
| Network | vmbr1, VLAN 50 |
| IP | 10.10.50.50 (statik) |

Kurulumda mini profili seçtim:

```bash
env bash -c "$(curl -sL https://github.com/telekom-security/tpotce/raw/master/install.sh)"
```

{{< slideshow >}}
  {{< slide src="../part-3/img/tpot-vm-specs.png" caption="VM özeti: 4 vCPU, 8 GB RAM, VLAN 50." >}}
  {{< slide src="../part-3/img/tpot-ip-config.png" caption="Statik adres 10.10.50.50." >}}
{{< /slideshow >}}

Ardından Docker host'taki agent adımlarını burada da uyguladım, `python3-docker` dahil.

### Suricata loglarını Wazuh'a almak

Agent makinenin kendi loglarını görüyor, asıl saldırı kayıtları ise T-Pot'un veri dizininde. `.env` dosyasında `TPOT_DATA_PATH=./data` yazıyor, bu kurulumda karşılığı `/home/honeypot/tpotce/data`:

```bash
sudo find /home/honeypot/tpotce/data -name "*.json"
```

Honeypot makinesindeki agent'ın `/var/ossec/etc/ossec.conf` dosyasına (manager'dakine değil) Suricata'yı ekledim:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/home/honeypot/tpotce/data/suricata/log/eve.json</location>
</localfile>
```

```bash
sudo systemctl restart wazuh-agent
```

Wildcard ile bütün honeypot loglarını almadım. `eve.json` trafik altında tek başına hızla büyüyor. Önce işe yarayanları seçip sırayla eklemek daha iyi.

### Beş saniyede bir gelen healthcheck

Docker event'leri çalışmaya başlayınca bu sefer fazlası geldi. T-Pot'un `tpotinit` container'ı kendini beş saniyede bir kontrol ediyor ve her kontrol Wazuh'a bir kayıt olarak düşüyor:

```text
exec_start: /bin/sh -c test -f /tmp/success || exit 1
```

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-docker-events-honeypot.png" caption="Honeypot'tan gelen Docker kayıtları, üsttekiler tpotinit healthcheck'i." >}}
{{< /slideshow >}}

Manager'daki `local_rules.xml` dosyasına seviyesi 0 olan bir kural yazdım, seviye 0 alert üretmiyor:

```xml
<group name="docker,">
  <rule id="100200" level="0">
    <if_group>docker</if_group>
    <field name="docker.Action">^exec_start</field>
    <description>Docker healthcheck exec_start</description>
  </rule>
</group>
```

Bu kural gereğinden geniş. `docker exec` ile bir container'a girildiğinde oluşan event de `exec_start` ile başlıyor ve o da susuyor. Bir saldırgan container içinde komut çalıştırırsa görmek istediğim şey tam olarak bu. Filtreyi `tpotinit`'e daraltmak yapılacaklar listemde.

Part 6'daki `logall` açıksa susturulan kayıtlar arşive yazılmaya devam ediyor. Seviye 0 yalnız alert'i kesiyor.

## Kali'den deneme

T-Pot internete açık değil, kendiliğinden saldırı gelmiyor. Saldıran ben oluyorum. Kurulum sürecindeki geniş izin kuralı dururken trafik geçiyor. Kurallar [Part 11]({{< ref "/homelab/part-11" >}})'de sıkılaştıktan sonra denemek için **Firewall → Rules → PENTEST** sekmesine, kapanış kuralının üstüne geçici bir izin gerekiyor: kaynak `10.10.40.102`, hedef `10.10.50.50`. pfSense kuralı trafiğin girdiği interface'te değerlendiriyor, HONEYPOT sekmesine yazılan kural bu trafiğe etki etmez.

```bash
nmap -sV --top-ports 50 10.10.50.50
ssh root@10.10.50.50
```

SSH denemesini karşılayan gerçek bir sunucu değil, Cowrie adlı SSH honeypot'u.

Taramadan sonra T-Pot'un Attack Map'ini açtım, bomboştu. Harita kaynak IP'yi bir ülkeye yerleştirmeye çalışıyor, `10.10.40.102` gibi private adreslerin konumu olmadığı için onları hiç göstermiyor. Kayıtlar yerindeydi: Kibana'da `src_ip:10.10.40.102` araması 25 saldırı, Wazuh aynı IP için 10 Suricata kaydı gösterdi.

```text
agent.name:honeypot and data.src_ip:10.10.40.102
```

{{< slideshow >}}
  {{< slide src="img/tpot-home-dashboard.png" caption="T-Pot'un ana sayfası, jumpbox tunnel'ı ile 64297 portunda." >}}
  {{< slide src="img/tpot-kibana-kali-events.png" caption="Kibana: Kali'den 25 kayıt, harita boş." >}}
  {{< slide src="../part-3/img/wazuh-suricata-events.png" caption="Aynı saldırıdan Wazuh'a gelen Suricata kayıtları." >}}
{{< /slideshow >}}

Docker host'un loglarında tekrar eden `[resolver] failed to query external DNS server` uyarısını bu bölümde çözmedim, hâlâ açık.

Bu sırada başka bir ihtiyaç çıktı: lab evde duracak, ben dışarıda olacaktım. [Part 8]({{< ref "/homelab/part-8" >}}) uzaktan erişimle ilgili.
