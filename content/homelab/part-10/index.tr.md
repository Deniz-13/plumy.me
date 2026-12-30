---
title: "Homelab Bölüm 10: Active Directory, DNS, DHCP ve Domain Join"
date: 2026-05-31T00:00:00+03:00
draft: false
build:
  list: local
description: "Windows Server 2022 ile ad.plumy.lab domain'ini kurdum, DHCP'yi pfSense'ten Windows'a taşıdım, ilk client'ı domain'e aldım ve iki Windows makineye Wazuh agent ekledim."
tags: ["homelab", "active-directory", "windows-server", "dns", "dhcp", "pfsense", "vlan"]
ShowToc: true
TocOpen: true
---

Şu ana kadar lab'de Windows tarafı yoktu. Şirket ağlarında ise kullanıcılar, parolalar ve yetkiler çoğunlukla Active Directory'de duruyor. Saldırı ve tespit denemelerinin gerçeğe benzemesi için bir domain lazım.

Bu bölümde bir domain controller kuruyorum, DNS ve DHCP'yi ona veriyorum ve bir Windows client'ı domain'e alıyorum.

```text
VLAN 20 MANAGEMENT   prod-winserver 10.10.20.20  (AD DS, DNS, DHCP)
VLAN 60 CLIENT       client1        10.10.60.100 (DHCP)
pfSense              routing + DHCP relay -> 10.10.20.20
```

## Windows Server

| Özellik | Değer |
| --- | --- |
| VM ID / ad | 108 / prod-winserver |
| İşletim sistemi | Windows Server 2022 Standard Evaluation |
| CPU | 2 vCPU (2 socket × 1 çekirdek) |
| RAM | 4 GB |
| Disk | 128 GB |
| Firmware | UEFI, q35 |
| Network | vmbr1, VLAN 20 |
| IP | 10.10.20.20 (statik) |

Kurulumda **Desktop Experience** seçeneğini aldım. Server Core daha az yer kaplıyor ama her şeyi komutla yaptırıyor. AD'yi ilk kez öğrenirken Server Manager'ı ve DNS, DHCP pencerelerini görmek istedim.

Disk sürücüsü için VirtIO ISO'sundan `amd64\2k22\viostor.inf` dosyasını gösterdim.

{{< slideshow >}}
  {{< slide src="img/winserver-vm-confirm-upper.png" caption="VM özeti, üst yarı: 2 vCPU, UEFI." >}}
  {{< slide src="../part-6/img/winserver-vm-confirm.png" caption="VM özeti, alt yarı: 4 GB RAM, VLAN 20." >}}
  {{< slide src="../part-6/img/windows-server-desktop-experience.png" caption="Standard Evaluation, Desktop Experience." >}}
  {{< slide src="img/winserver-virtio-driver.png" caption="Windows Server 2022 için VirtIO disk sürücüsü." >}}
  {{< slide src="img/winserver-disk-partitions.png" caption="128 GB diskteki bölümler." >}}
  {{< slide src="img/winserver-first-logon.png" caption="İlk giriş, Administrator." >}}
{{< /slideshow >}}

Rolleri kurmadan önce statik IP verip makineyi yeniden başlattım. Domain'deki herkes bu adrese bakacak, sonradan değişmesi dert olur.

DNS alanı iki aşamalı. Sunucuda daha DNS rolü yokken internete çıkabilmesi için `1.1.1.1` ve `8.8.8.8` yazdım. Rol kurulduktan sonra kendi adresine bakması gerekiyor:

```text
IP address: 10.10.20.20
Subnet:     255.255.255.0
Gateway:    10.10.20.1
DNS:        10.10.20.20
```

{{< slideshow >}}
  {{< slide src="img/winserver-static-ip-before-ad.png" caption="Statik IP. DNS bu aşamada hâlâ 1.1.1.1 ve 8.8.8.8." >}}
{{< /slideshow >}}

## Active Directory ve DNS

Server Manager'da **Add Roles and Features** ile AD DS ve DNS Server rollerini kurdum, sunucuyu yeniden başlattım. Rol kurulunca domain oluşmuyor, bunun için bildirimlerdeki **Promote this server to a domain controller** bağlantısından geçmek gerekiyor.

```text
Add a new forest
Root domain name:  ad.plumy.lab
NetBIOS name:      AD
Options:           DNS server, Global Catalog
```

Sihirbaz DNS delegation uyarısı veriyor. `plumy.lab` internette kayıtlı bir alan adı olmadığı için üst bölgede kayıt bulamıyor, bu lab'de sorun değil. Yükseltme bitince bir kez daha yeniden başlattım.

{{< slideshow >}}
  {{< slide src="../part-6/img/add-roles-installation-type.png" caption="Role-based installation." >}}
  {{< slide src="img/ad-destination-server.png" caption="Hedef sunucu 10.10.20.20." >}}
  {{< slide src="img/ad-role-selection.png" caption="AD DS ve DNS Server seçiliyor." >}}
  {{< slide src="../part-6/img/promote-domain-controller.png" caption="Domain controller'a yükseltme bağlantısı." >}}
  {{< slide src="../part-6/img/ad-new-forest.png" caption="Yeni forest: ad.plumy.lab." >}}
  {{< slide src="../part-6/img/ad-dc-options.png" caption="DNS ve Global Catalog işaretli." >}}
  {{< slide src="img/ad-netbios-name.png" caption="NetBIOS adı AD." >}}
  {{< slide src="img/ad-role-online.png" caption="Yeniden başlatmadan sonra AD DS online." >}}
  {{< slide src="../part-6/img/dns-role-online.png" caption="DNS online." >}}
{{< /slideshow >}}

### Kullanıcılar

**Active Directory Users and Computers**'ta iki hesap açtım. `plumy` normal kullanıcı, client'ta onunla oturum açıyorum. `pAdmin` Domain Admins grubunda, domain'de bir şey değiştirirken onu kullanıyorum. Sonradan Wazuh'ta bir kayda baktığımda, işi hangi hesapla yaptığım belli olacak.

`plumy` için "Password never expires" seçtim. Lab'de parola yenilemekle uğraşmak istemedim, gerçek bir ortamda yapılacak şey değil.

{{< slideshow >}}
  {{< slide src="img/ad-user-new.png" caption="New → User." >}}
  {{< slide src="img/ad-user-plumy.png" caption="Normal kullanıcı plumy." >}}
  {{< slide src="img/ad-user-password-never-expires.png" caption="Password never expires işaretli." >}}
  {{< slide src="img/ad-user-padmin.png" caption="Yönetim hesabı pAdmin." >}}
  {{< slide src="img/ad-user-domain-admins.png" caption="pAdmin, Domain Admins grubuna ekleniyor." >}}
{{< /slideshow >}}

## DHCP'yi pfSense'ten almak

[Part 3]({{< ref "/homelab/part-3" >}})'ten beri adresleri pfSense dağıtıyordu. Domain'deki client'ların DNS olarak DC'yi kullanması gerekiyor. Adresi ve DNS'i aynı yerden vermek için DHCP'yi de Windows Server'a taşıdım.

DHCP Server rolünü kurduktan sonra **Complete DHCP configuration** adımıyla sunucuyu AD'de yetkilendirdim. Domain'e üye bir Windows DHCP sunucusu bu yetki olmadan adres dağıtmıyor.

Sonra 10, 20, 30, 40, 50 ve 60 için birer scope oluşturdum. VLAN 99'da DHCP yok, oradaki iki makine statik.

```text
Scope name:     vlanXX
Pool:           10.10.XX.100 - 10.10.XX.200
Subnet:         255.255.255.0
Router option:  10.10.XX.1
DNS server:     10.10.20.20
DNS domain:     ad.plumy.lab
```

{{< slideshow >}}
  {{< slide src="img/dhcp-role-installation-type.png" caption="DHCP rolü için aynı sihirbaz." >}}
  {{< slide src="img/dhcp-destination-server.png" caption="Rol, domain controller'ın kendisine kuruluyor." >}}
  {{< slide src="img/dhcp-role-selection.png" caption="DHCP Server seçiliyor, AD DS ve DNS zaten kurulu." >}}
  {{< slide src="../part-6/img/dhcp-post-deploy-config.png" caption="Complete DHCP configuration: AD'de yetkilendirme." >}}
  {{< slide src="img/dhcp-scope-name.png" caption="İlk scope: vlan20." >}}
  {{< slide src="../part-6/img/dhcp-scope-range.png" caption="Havuz .100–.200." >}}
  {{< slide src="../part-6/img/dhcp-scope-gateway.png" caption="Gateway 10.10.20.1." >}}
  {{< slide src="../part-6/img/dhcp-scopes-active.png" caption="Altı scope da aktif." >}}
{{< /slideshow >}}

Aynı scope'u PowerShell ile açmak istersen karşılığı şu, ben arayüzden yaptım:

```powershell
Add-DhcpServerv4Scope `
  -Name "vlan60" `
  -StartRange 10.10.60.100 `
  -EndRange 10.10.60.200 `
  -SubnetMask 255.255.255.0

Set-DhcpServerv4OptionValue `
  -ScopeId 10.10.60.0 `
  -Router 10.10.60.1 `
  -DnsServer 10.10.20.20 `
  -DnsDomain "ad.plumy.lab"
```

### DHCP Relay

Client'ın adres isteği broadcast olduğu için kendi VLAN'ından çıkmıyor. VLAN 60'taki makinenin isteğini VLAN 20'deki sunucuya pfSense'in taşıması gerekiyor. Buna DHCP Relay deniyor ve pfSense'in kendi DHCP sunucusu herhangi bir interface'te açıkken etkinleşmiyor. Bu yüzden sırayla gittim:

1. Windows'ta scope'ları oluştur.
2. Adresi değişmemesi gereken makineleri statik yap ya da reservation ver.
3. pfSense'te bütün interface'lerde DHCP Server'ı kapat.
4. **Services → DHCP Relay**'i aç, upstream server olarak `10.10.20.20` yaz.

{{< slideshow >}}
  {{< slide src="../part-6/img/pfsense-dhcp-relay.png" caption="DHCP Relay açık, upstream 10.10.20.20. ISOLATED seçili değil." >}}
{{< /slideshow >}}

## Client'ı domain'e almak

VLAN 60'a bir Windows 10 Pro VM koydum. Sürüm fark ediyor, Windows Home domain'e katılamıyor.

Client ilk anda adres almadı. Kısa bir bekleme ve `ipconfig /renew` sonrası `10.10.60.100` geldi. DHCP ve DNS satırlarında `10.10.20.20` yazması relay'in çalıştığını gösteriyor:

```cmd
ipconfig /renew
ipconfig /all
nslookup ad.plumy.lab
```

`nslookup` cevap vermiyorsa domain'e katılma da çalışmaz, çünkü client DC'yi DNS'ten buluyor. Cevap gelince:

```text
sysdm.cpl -> Computer Name -> Change -> Domain -> ad.plumy.lab
```

{{< slideshow >}}
  {{< slide src="img/client-dhcp-lease.png" caption="Lease 10.10.60.100, DHCP ve DNS 10.10.20.20." >}}
  {{< slide src="../part-6/img/client-domain-join.png" caption="client1, ad.plumy.lab domain'ine katılıyor." >}}
  {{< slide src="../part-6/img/client-domain-whoami.png" caption="Domain kullanıcısıyla oturum: ad\plumy." >}}
{{< /slideshow >}}

Client'ta bakılacak iki şey daha var. İlk komut DC'yi bulup bulmadığını, ikincisi group policy'nin gelip gelmediğini gösteriyor:

```cmd
nltest /dsgetdc:ad.plumy.lab
gpresult /r
```

## Windows'a Wazuh agent

DC'ye agent kurmayı unutmuştum. Bir sonraki bölümde firewall kurallarını yazarken fark ettim, adımı ait olduğu yere, buraya koyuyorum.

Agent'ın MSI paketini iki makineye de kurup manager adresi olarak `10.10.10.99` girdim. Kurulumun hatasız bitmesi agent'ın bağlandığı anlamına gelmiyor, servise ve dashboard'a ayrıca bakmak gerekiyor:

```powershell
Get-Service WazuhSvc
```

{{< slideshow >}}
  {{< slide src="../part-6/img/wazuh-agent-dc-running.png" caption="DC'deki agent (003) çalışıyor." >}}
  {{< slide src="../part-6/img/wazuh-agent-client-running.png" caption="client1'deki agent (004) çalışıyor." >}}
  {{< slide src="img/wazuh-windows-agents-dashboard.png" caption="İki Windows agent aktif. Docker host ve honeypot o sırada bağlı değil." >}}
{{< /slideshow >}}

Lab'de artık bütün makineler yerinde. Aralarındaki trafik ise hâlâ [Part 3]({{< ref "/homelab/part-3" >}})'ten kalma "her yere izin ver" kurallarıyla geçiyor. [Part 11]({{< ref "/homelab/part-11" >}}) bunlarla ilgili.
