---
title: "Homelab Part 6: Wazuh SIEM Foundation"
date: 2026-05-28
draft: false
build:
  list: local
description: "Wazuh in the DEFENCE segment, an agent on the Docker host, a fix for Docker events that silently never arrived, and pfSense logs over syslog."
tags: ["homelab", "wazuh", "siem", "pfsense", "syslog", "docker", "monitoring"]
ShowToc: true
TocOpen: true
---

At the end of [Part 5]({{< ref "/homelab/part-5" >}}) the attacker and the target were ready, but nothing recorded what happened between them. In this part I install Wazuh and connect two sources: the Docker host through an agent, and pfSense through syslog.

Kali and Metasploitable get no agent. They are the attacker and the target, and I want to see their traces from the network and from the logs of other machines.

```text
Docker host 10.10.30.100 -- Wazuh agent ----> Wazuh 10.10.10.99
pfSense -------------------- syslog UDP 514 -> Wazuh 10.10.10.99
```

## The Wazuh VM

| Setting | Value |
| --- | --- |
| VM ID / name | 106 / prod-wazuh |
| OS | Ubuntu Server 26.04 |
| CPU | 4 vCPU (2 sockets × 2 cores) |
| RAM | 8 GB |
| Disk | 128 GB, local-zfs |
| Network | vmbr1, VLAN 10 |
| IP | 10.10.10.99 (static) |

I went with 8 GB of RAM because with 4 GB the machine fell into swap whenever I searched for anything in the dashboard.

The install is the same as the Docker host, except that I set the IP by hand. The default LVM layout uses only half the disk here too: 63 GB for root, 63 GB unallocated. On a machine that collects logs, that space will be needed.

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-vm-specs.png" caption="VM summary: 4 vCPU, 8 GB RAM, 128 GB disk, VLAN 10." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-01.png" caption="Regular Ubuntu Server." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-02.png" caption="DHCP handed out .100, switching to Manual." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-03.png" caption="Static address 10.10.10.99, gateway 10.10.10.1." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-04.png" caption="The whole 128 GB disk, LVM on." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-05.png" caption="Root 63 GB, another 63 GB free in LVM." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-06.png" caption="Hostname wazuh, user plumy." >}}
  {{< slide src="../part-3/img/wazuh-ubuntu-install-07.png" caption="OpenSSH selected." >}}
{{< /slideshow >}}

I used the all-in-one script, which puts the server, indexer and dashboard on one machine:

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

The admin password is printed in this summary. Save it before you close the terminal.

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-first-login.png" caption="First login: no agents yet, the alerts come from the Wazuh machine itself." >}}
{{< /slideshow >}}

## An agent on the Docker host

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

The agent collects the host's own logs. To see containers starting and stopping as well, I added docker-listener to `/var/ossec/etc/ossec.conf` on the Docker host:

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

### Events that never arrived, without an error

The agent showed as active and `ossec.log` said "Starting to listening Docker events". In Discover, though, `data.docker.Action:*` returned nothing. All I got were error lines from `dockerd` itself (`rule.id: 86003`).

docker-listener reads container events through Python's `docker` module. When the module is missing it still logs that it started listening, and then produces nothing. I checked on the Docker host:

```bash
python3 -c "import docker; print(docker.__version__)"
# ModuleNotFoundError: No module named 'docker'
```

`pip install` stops here with `externally-managed-environment`, because Ubuntu leaves the system Python to `apt`. The agent uses the system Python, so that's the right place for the module anyway:

```bash
sudo apt update && sudo apt install -y python3-docker
sudo systemctl restart wazuh-agent
docker restart portainer
```

The last line is the test. After restarting a container, `data.docker.Action`, `data.docker.Type` and the container name showed up filled in Discover.

```text
agent.name:docker-host and rule.groups:docker
```

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-docker-events-dockerhost.png" caption="183 Docker events. The top ones are the WebGoat container's healthcheck." >}}
  {{< slide src="../part-3/img/wazuh-agents-dashboard.png" caption="Agent list. honeypot is the T-Pot machine from Part 7." >}}
{{< /slideshow >}}

## pfSense: syslog, no agent

I considered an agent on pfSense too, and got as far as enabling the FreeBSD package repository and running `pkg update`. Then I dropped it. pfSense can already send its logs to a remote syslog server.

First the listener on the Wazuh side, in `/var/ossec/etc/ossec.conf`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.10.0.0/16</allowed-ips>
  <local_ip>10.10.10.99</local_ip>
</remote>
```

To see logs that match no rule as well, I turned on the archives in the existing `<global>` block of the same file:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

These two lines write every incoming event under `/var/ossec/logs/archives/`, they don't add anything to the dashboard. They help during setup but fill the disk quickly, so it makes sense to switch them off once the problem is found. Details are on [Wazuh's global settings page](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/global.html).

```bash
sudo systemctl restart wazuh-manager
sudo grep "Remote syslog allowed" /var/ossec/logs/ossec.log
# Remote syslog allowed from: '10.10.0.0/16'
```

Then on pfSense, under **Status → System Logs → Settings → Remote Logging**, I entered `10.10.10.99` as the server and selected system, firewall, DNS, DHCP and authentication logs.

The order matters here. If pfSense's `syslogd` gets "Connection refused" while Wazuh isn't listening, it stops sending and doesn't come back by itself. Every time I restart the Wazuh manager, I restart `syslogd` on pfSense afterwards, under **Status → Services**.

I checked on the Wazuh machine whether packets were arriving:

```bash
sudo tcpdump -i any udp port 514 -nn
sudo tail -f /var/ossec/logs/archives/archives.log
```

{{< slideshow >}}
  {{< slide src="../part-3/img/pfsense-remote-logging.png" caption="pfSense sends logs to 10.10.10.99 with five categories selected." >}}
  {{< slide src="../part-3/img/wazuh-archives-tail.png" caption="tcpdump: syslog packets from 10.10.10.1 to Wazuh." >}}
{{< /slideshow >}}

If `tcpdump` shows packets but the archive stays empty, look at the `<remote>` block. If both are empty, look at pfSense.

[Part 7]({{< ref "/homelab/part-7" >}}) adds two more sources to this pipeline: Snort on pfSense, and T-Pot in the HONEYPOT segment.
