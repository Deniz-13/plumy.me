---
title: "Homelab Part 4: Docker Host, Portainer, and Macvlan"
date: 2026-05-24
draft: false
build:
  list: local
description: "Docker and Portainer on Ubuntu in VLAN 30, macvlan so each container gets its own IP, then the vulnerable apps and n8n."
tags: ["homelab", "docker", "portainer", "macvlan", "ubuntu", "n8n", "networking"]
ShowToc: true
TocOpen: true
---

Most of the services in this lab are containers: n8n, the vulnerable web apps, and later the pieces of a phishing analysis pipeline. They all run on one Docker host in the CONTAINER segment from [Part 3]({{< ref "/homelab/part-3" >}}).

By default Docker hides every container behind the host's IP. From pfSense and Wazuh they would all look like `10.10.30.100`, and a rule such as "only n8n may reach the internet" couldn't be written. So I used macvlan: each container sits in VLAN 30 with its own IP, like a separate machine.

## The Docker host

| Setting | Value |
| --- | --- |
| VM ID / name | 103 / prod-docker |
| OS | Ubuntu Server 26.04 |
| CPU | 4 vCPU (2 sockets × 2 cores) |
| RAM | 6 GB |
| Disk | 64 GB, local-zfs |
| Network | vmbr1, VLAN 30 |
| IP | 10.10.30.100 (pfSense DHCP) |

{{< slideshow >}}
  {{< slide src="../part-1/img/ubuntu-vm-01-general.png" caption="VM ID 103, name prod-docker." >}}
  {{< slide src="../part-1/img/ubuntu-vm-02-os.png" caption="Ubuntu Server ISO." >}}
  {{< slide src="../part-1/img/ubuntu-vm-03-system.png" caption="System tab at its defaults." >}}
  {{< slide src="../part-1/img/ubuntu-vm-04-disks.png" caption="Disk: 64 GB." >}}
  {{< slide src="../part-1/img/ubuntu-vm-06-memory.png" caption="CPU: 2 sockets × 2 cores." >}}
  {{< slide src="../part-1/img/ubuntu-vm-05-cpu.png" caption="RAM: 6144 MB." >}}
  {{< slide src="../part-1/img/ubuntu-vm-07-network.png" caption="NIC on vmbr1 with VLAN tag 30." >}}
  {{< slide src="../part-1/img/ubuntu-vm-08-confirm.png" caption="Summary before creating the VM." >}}
{{< /slideshow >}}

Two choices in the Ubuntu installer mattered. I selected OpenSSH during install, because I manage the machine through the jumpbox. I picked nothing from the snap list, because Docker comes from its own APT repository.

The default LVM layout leaves half the disk unused: on a 64 GB disk, root gets 31 GB and another 31 GB sits unallocated in the volume group. If space runs out, that's the first place to grow.

{{< slideshow >}}
  {{< slide src="../part-1/img/ubuntu-install-01.png" caption="Language." >}}
  {{< slide src="../part-1/img/ubuntu-install-02.png" caption="Keyboard." >}}
  {{< slide src="../part-1/img/ubuntu-install-03.png" caption="Regular Ubuntu Server, not minimized." >}}
  {{< slide src="../part-1/img/ubuntu-install-04.png" caption="DHCP lease from VLAN 30: 10.10.30.100." >}}
  {{< slide src="../part-1/img/ubuntu-install-05.png" caption="No proxy." >}}
  {{< slide src="../part-1/img/ubuntu-install-06.png" caption="Mirror test passed, so internet works from VLAN 30." >}}
  {{< slide src="../part-1/img/ubuntu-install-07.png" caption="Whole disk, LVM on." >}}
  {{< slide src="../part-1/img/ubuntu-install-08.png" caption="Root 31 GB, another 31 GB free in LVM." >}}
  {{< slide src="../part-1/img/ubuntu-install-09.png" caption="Confirming the disk write." >}}
  {{< slide src="../part-1/img/ubuntu-install-10.png" caption="Hostname docker-host, user plumy." >}}
  {{< slide src="../part-1/img/ubuntu-install-11.png" caption="Skipping Ubuntu Pro." >}}
  {{< slide src="../part-1/img/ubuntu-install-12.png" caption="OpenSSH selected." >}}
  {{< slide src="../part-1/img/ubuntu-install-13.png" caption="Nothing selected in the snap list." >}}
  {{< slide src="../part-1/img/ubuntu-install-14-no-pkgs.png" caption="Installation done, reboot." >}}
{{< /slideshow >}}

To avoid typing the jumpbox every time, I added aliases to `~/.ssh/config` on the laptop:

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

Now `ssh docker` is enough. The jumpbox moves to `10.10.10.50` in Part 11, and the first entry has to change with it.

## Docker and Portainer

I followed [Docker's Ubuntu page](https://docs.docker.com/engine/install/ubuntu/):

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

To use it without `sudo` I added my user to the `docker` group. Anyone in that group effectively has root on the host, since they can mount any directory into a container.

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

While `ssh portainer` is connected, the UI is at `https://localhost:9443`. On first login I created the admin user and connected to the local environment.

{{< slideshow >}}
  {{< slide src="../part-1/img/portainer-03-user.png" caption="The local environment is listed, Live connect opens it." >}}
  {{< slide src="../part-1/img/portainer-04-live-connect.png" caption="Local environment overview: two containers, two images." >}}
{{< /slideshow >}}

## Macvlan

I set aside a small block inside VLAN 30 for containers. It doesn't overlap the DHCP pool:

```text
10.10.30.0/26      -> containers (macvlan)
10.10.30.100       -> Docker host
10.10.30.100-200   -> pfSense DHCP pool
```

A `/26` has 62 host addresses. One belongs to pfSense (`.1`), which leaves 61, more than I'll ever need here.

First I had to find which NIC the container network attaches to. On the Docker host, `ip a` showed `10.10.30.100` on `ens18`.

Macvlan is a two-step flow in Portainer. You create a configuration object that holds the settings (`vlan30-config`), then the actual network from it (`vlan30-dockerhosts`):

```text
Driver:           macvlan
Parent:           ens18
Subnet:           10.10.30.0/26
Gateway:          10.10.30.1
Manual attach:    enabled
```

I got two values wrong at first. `10.10.30.255` can't be the gateway, it's the broadcast address of the `/24`; the gateway is pfSense at `.1`. `10.10.30.63/26` doesn't work as an IP range either, because `.63` is the broadcast address of this block.

**Enable manual container attachment** has to be on so I can assign the IP myself. Without it Docker hands out the next free address, a recreated container can come back with a different IP, and any firewall rule written for the old one stops matching.

{{< slideshow >}}
  {{< slide src="../part-2/img/macvlan-01-ipa.png" caption="ip a on the Docker host: 10.10.30.100 is on ens18." >}}
  {{< slide src="../part-2/img/macvlan-02.png" caption="vlan30-config: parent, subnet and gateway." >}}
  {{< slide src="../part-2/img/macvlan-03.png" caption="Creating vlan30-dockerhosts from that config, manual attach on." >}}
{{< /slideshow >}}

Attaching to the same network with a fixed IP in Compose:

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

### The host can't reach its own containers

The first container behaved oddly. A request from the Docker host hung, and the same request from the jumpbox got an answer:

```bash
# Docker host (10.10.30.100)
curl -I http://10.10.30.2
# (hangs)

# Alpine jumpbox (10.10.1.50)
curl -I http://10.10.30.2
# HTTP/1.1 200 OK
```

It looks like a configuration mistake, but this is how macvlan works. Linux doesn't pass traffic between a NIC and the macvlan interfaces stacked on it. An extra macvlan interface on the host gets around it. I didn't add one, because I reach these containers from Kali and from the laptop, and the host has no reason to talk to them. When you test macvlan, send the request from another machine.

## Vulnerable apps and n8n

I created three targets in Portainer, all on the `vlan30-dockerhosts` network:

| Container | Image |
| --- | --- |
| prod-bwapp | `raesene/bwapp` |
| prod-dvwapp | `vulnerables/web-dvwa` |
| prod-webgoat | `webgoat/webgoat` |

bWAPP wants one visit to `install.php` on first start to create its database. All three are broken on purpose and should never face the internet.

{{< slideshow >}}
  {{< slide src="../part-2/img/containers-01.png" caption="The bWAPP container on the vlan30-dockerhosts network." >}}
  {{< slide src="../part-2/img/containers-02.png" caption="DVWA." >}}
  {{< slide src="../part-2/img/containers-03.png" caption="WebGoat." >}}
  {{< slide src="../part-2/img/containers-04.png" caption="bWAPP install.php through the tunnel." >}}
  {{< slide src="../part-2/img/containers-05.png" caption="bWAPP login page." >}}
  {{< slide src="../part-2/img/containers-06.png" caption="WebGoat login page." >}}
{{< /slideshow >}}

n8n gets `10.10.30.10`. Services that belong to it will continue from `.11`. I open its UI through the jumpbox as well:

```sh
ssh -L 5678:10.10.30.10:5678 admin@10.10.1.50
# http://localhost:5678
```

{{< slideshow >}}
  {{< slide src="../part-2/img/n8n-01.png" caption="The n8n container with IPv4 address 10.10.30.10." >}}
  {{< slide src="../part-2/img/n8n-02.png" caption="n8n first-run screen, no workflows yet." >}}
{{< /slideshow >}}

## Checks

```bash
# Docker host
docker ps
docker network ls
docker inspect prod-n8n | grep 10.10.30.10

# jumpbox
curl -I http://10.10.30.10:5678
```

In [Part 5]({{< ref "/homelab/part-5" >}}) Kali and Metasploitable join the PENTEST segment.
