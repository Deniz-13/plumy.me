---
title: "Homelab Bölüm 8: CGNAT Arkasında Tailscale Remote Access"
date: 2026-05-29T00:00:00+03:00
draft: false
build:
  list: local
description: "Ev internetim CGNAT arkasında olduğu için port açamadım. Tailscale ile pfSense'i subnet router yaptım, Proxmox'a da pfSense'e bağlı olmayan ikinci bir yol bıraktım."
tags: ["homelab", "tailscale", "vpn", "cgnat", "pfsense", "proxmox", "remote-access"]
ShowToc: true
TocOpen: true
---

Malware analiz segmentine geçmeden önce bir şeyi çözmem gerekiyordu. Sunucu evde kalacaktı, ben şehir dışında olacaktım ve lab'e telefonun internetinden bağlanmak istiyordum.

pfSense'in arayüzünü ya da SSH'ını internete açmak seçenek değildi. Açık bir yönetim portunu botlar çok geçmeden buluyor. Geriye VPN kalıyordu: önce lab'in içine gir, sonra her şeye oradan ulaş.

```text
Remote Mac / phone
       |
   Tailscale
       |
pfSense tailscale0 (subnet router)      Proxmox (own Tailscale node)
       |
10.10.0.0/16 lab VLANs
```

## Neden WireGuard değil

İlk aklımdaki, pfSense üzerinde kendi WireGuard sunucumu kurmaktı. Bunun için router'da port açmam, port açmak için de bana ait bir public IP gerekiyor. IP gösteren siteler normal bir public adres gösteriyordu. Router'ın WAN sayfasında ise başka bir şey yazıyordu:

```text
Router WAN:  100.71.x.x
CGNAT:       100.64.0.0/10
```

`100.64.0.0/10`, operatörlerin CGNAT için kullandığı aralık. Sitelerin gösterdiği adres operatörün ortak çıkışı, birçok aboneyle paylaşıyorum. Router'da hangi portu açarsam açayım dışarıdan gelen bağlantı bana ulaşmıyor. Kendi bağlantında kontrol edeceğin yer router'ın WAN adresi: `100.64` ile `100.127` arasında başlıyorsa durum aynı.

Tailscale'de iki uç da dışarıya doğru bağlantı kuruyor, port açmak gerekmiyor. Kişisel kullanım ücretsiz.

## pfSense'i subnet router yapmak

Her VM'e ayrı ayrı Tailscale kurmak yerine yalnız pfSense'e kurdum ve bütün lab ağını onun üzerinden duyurdum.

```text
System -> Package Manager -> Available Packages -> Tailscale -> Install
VPN -> Tailscale -> Settings
  Enable Tailscale:   checked
  Advertised Routes:  10.10.0.0/16
```

**Giriş ekranı asılı kaldı.** pfSense "a browser should open" deyip bekliyordu, ama üzerinde tarayıcı yok. Çözüm auth key: Tailscale admin console'da **Settings → Keys → Generate auth key** ile bir anahtar üretip pfSense'te **VPN → Tailscale → Authentication** alanına yapıştırdım. Mac'e ve telefona aynı hesapla uygulamayı kurdum.

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-public-ip-check.png" caption="pfSense Package Manager'da Tailscale." >}}
  {{< slide src="../part-4/img/tailscale-router-wan-cgnat.png" caption="VPN → Tailscale → Settings, Enable Tailscale işaretli." >}}
  {{< slide src="../part-4/img/tailscale-package-search.png" caption="Aynı sayfanın altında Advertised Routes: 10.10.0.0/16." >}}
  {{< slide src="../part-4/img/tailscale-pfsense-auth.png" caption="Tailscale admin console'da tek kullanımlık auth key." >}}
  {{< slide src="../part-4/img/tailscale-auth-key.png" caption="Anahtarın girildiği pfSense sayfası, bağlantı henüz yok." >}}
{{< /slideshow >}}

**Mac pfSense'i göremedi.** `tailscale ping 10.10.1.1` komutu `no matching peer` döndürüyordu. Route'u pfSense'te duyurmak yetmiyor, admin console'da **Machines → pfsense → Edit route settings** altından onaylamak da gerekiyor. Onaylayınca yol geldi.

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-approve-route.png" caption="10.10.0.0/16 route'u onaylanıyor." >}}
{{< /slideshow >}}

**Eski route araya girdi.** Part 2 ve Part 5'te Mac'e `10.10` adresleri için `192.168.1.87`'yi gateway olarak yazmıştım. Evin dışında o adres yok, trafik boşluğa gidiyordu. Önce tabloya baktım:

```bash
netstat -rn | grep 10.10
route -n get 10.10.10.99
```

Part 5'teki LaunchDaemon'ı kurduysan önce onu kaldırmak gerekiyor, yoksa eski yol her açılışta geri gelir. Silmek yerine kenara taşıyorum:

```bash
sudo launchctl unload /Library/LaunchDaemons/com.homelab.route.plist
sudo mv -i /Library/LaunchDaemons/com.homelab.route.plist /Library/com.homelab.route.plist.disabled
```

Sonra tabloda gerçekten duran eski kayıtları silip Tailscale'i yeniden bağladım. `utun` üzerinden giden satır Tailscale'in kendi yolu, ona dokunma:

```bash
sudo route -n delete -net 10.10.1.0/24 192.168.1.87
sudo route -n delete -net 10.10.0.0/16 192.168.1.87
sudo tailscale set --accept-routes
sudo tailscale down && sudo tailscale up
netstat -rn | grep 10.10
# 10.10/16 -> utun...
```

**pfSense açılıyor, arkasındaki makineler açılmıyordu.** `10.10.1.1` cevap veriyordu, Wazuh (`10.10.10.99`) vermiyordu. Tünel çalışıyor demek ki. Ama tailnet'ten gelen paketler pfSense'e `tailscale0` interface'inden giriyor ve orada izin kuralı yok. **Firewall → Rules → Tailscale** altına ekledim:

```text
Action:       Pass
Protocol:     Any
Source:       100.64.0.0/10
Destination:  10.10.0.0/16
```

Bu kural tailnet'teki her cihaza bütün lab'i açıyor. [Part 11]({{< ref "/homelab/part-11" >}})'de yalnız MacBook'a ve birkaç hedefe indiriyorum.

## Gerçekten dışarıdan denemek

Evdeki Wi-Fi'dayken yapılan test bir şey göstermiyor. Mac'i telefonun hotspot'una bağlayıp öyle denedim:

```bash
tailscale ping 10.10.1.1
ping -c 3 10.10.10.99
nc -vz 10.10.10.99 443
```

`tailscale ping` hangi lab adresini yazarsan yaz pfSense'ten cevap alıyor (`pong from pfsense`), yani arkadaki makinenin açık olduğunu göstermiyor. Onun için normal `ping` ve `nc` kullanıyorum. Hiç port açmadan pfSense, Wazuh, T-Pot arayüzleri ve jumpbox'a SSH çalıştı.

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-pfsense-rule.png" caption="Hotspot'tan pfSense giriş sayfası." >}}
  {{< slide src="../part-4/img/tailscale-wazuh-mobile-test.png" caption="Hotspot'tan Wazuh giriş sayfası." >}}
{{< /slideshow >}}

## Proxmox'a ayrı bir yol

Bu düzende bütün erişim pfSense'ten geçiyor ve pfSense bir VM. Yanlış bir firewall kuralı yazarsam ya da VM kapanırsa lab'e giremem. Onu düzeltmek için gereken Proxmox'a da giremem, çünkü Proxmox ev ağında (`192.168.1.10`) ve duyurduğum `10.10.0.0/16` onu kapsamıyor.

Bu yüzden Tailscale'i Proxmox host'un kendisine de kurdum:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

`tailscale up` bir giriş adresi yazıyor, onu laptop'ta açıp onayladım. Proxmox artık kendi `100.x.y.z` adresiyle tailnet'te ve pfSense kapalıyken de açılıyor:

```text
https://100.x.y.z:8006
ssh root@100.x.y.z
```

{{< slideshow >}}
  {{< slide src="../part-4/img/tailscale-route-table.png" caption="Proxmox arayüzü kendi tailnet adresinden." >}}
  {{< slide src="../part-4/img/tailscale-machines-subnet.png" caption="Tailnet'teki dört cihaz: pfSense, Mac, Proxmox ve telefon." >}}
{{< /slideshow >}}

Web arayüzü hemen açıldı, SSH bağlanmadı. İki hatam vardı. `~/.ssh/config` içindeki `proxmox` alias'ı hâlâ eski ev IP'sine bakıyordu. Onu fark etmeden önce de adresi jumpbox üzerinden denemiştim (`ssh -J`), o da takıldı, çünkü jumpbox'ta Tailscale yok ve `100.x` adresini tanımıyor. Tailnet adresine doğrudan gidiliyor:

```sshconfig
Host proxmox
    HostName 100.x.y.z
    User root
    ProxyJump none
```

## Süresi dolan anahtarlar

Tailscale'de iki ayrı süre var. pfSense'e yapıştırdığım auth key yalnız ilk kayıtta kullanılıyor, dolması bağlı cihazı düşürmüyor. Asıl bakılacak olan node key: varsayılan olarak [180 günde doluyor](https://tailscale.com/kb/1028/key-expiry) ve dolunca cihaz yeniden giriş yapılana kadar tailnet'ten kopuyor. Uzaktayken pfSense ile Proxmox'un aynı anda düşmesi lab'in kapanması demek.

Admin console'da **Machines** altında bu iki cihazın menüsünden **Disable key expiry** seçilebiliyor. Tailscale de bunu subnet router'lar için öneriyor.

Artık evde olmadan da çalışabiliyorum. [Part 9]({{< ref "/homelab/part-9" >}})'da hiçbir yere çıkamaması gereken segmenti kuruyorum.
