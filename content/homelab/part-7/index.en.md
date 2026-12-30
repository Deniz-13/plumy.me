---
title: "Homelab Part 7: Snort IDS and T-Pot Honeypot Telemetry"
date: 2026-05-28T12:00:00+03:00
draft: false
build:
  list: local
description: "Snort on pfSense and T-Pot in the HONEYPOT segment. Three separate reasons why Snort alerts didn't show up in Wazuh, and an attack map that stayed empty."
tags: ["homelab", "snort", "ids", "tpot", "honeypot", "wazuh", "suricata", "pfsense"]
ShowToc: true
TocOpen: true
---

Wazuh started collecting logs in [Part 6]({{< ref "/homelab/part-6" >}}). Now I add two sources that actually see attacks: Snort on pfSense, and T-Pot in the HONEYPOT segment.

Installing them was easy. Most of the time went into finding out why alerts that Snort had raised didn't show up in Wazuh.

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

Under **Global Settings** I enabled the Snort GPLv2 Community and ET Open rules and downloaded them from the **Updates** tab. Then I added an interface for WAN and one for LAN, with **Send Alerts to System Log** checked on both. Blocking is off, so Snort only watches the traffic.

Selecting every ET Open category is too much for a pfSense with 2 GB of RAM. I settled on these four:

```text
snort-community.rules
emerging-scan.rules
emerging-exploit.rules
emerging-malware.rules
```

{{< slideshow >}}
  {{< slide src="../part-3/img/snort-01-search.png" caption="snort in the Package Manager." >}}
  {{< slide src="../part-3/img/snort-02-installed.png" caption="Package installed." >}}
  {{< slide src="../part-3/img/snort-06-global-rules.png" caption="Rule sources: GPLv2 Community, ET Open and OpenAppID." >}}
  {{< slide src="../part-3/img/snort-07-update.png" caption="Rules downloaded." >}}
  {{< slide src="../part-3/img/snort-03-wan-iface.png" caption="WAN interface with Send Alerts to System Log on." >}}
  {{< slide src="../part-3/img/snort-04-lan-iface.png" caption="LAN interface with the same settings." >}}
  {{< slide src="../part-3/img/snort-08-categories.png" caption="The categories page. Everything is selected here, I cut it down to four later." >}}
  {{< slide src="../part-3/img/snort-05-iface-overview.png" caption="Snort running on both interfaces, blocking disabled." >}}
  {{< slide src="../part-3/img/snort-09-service-running.png" caption="snort running under Status → Services." >}}
{{< /slideshow >}}

There's a harmless test address for this. The text it returns looks like the output of a command run as root, and it trips Snort rule 498:

```bash
curl http://testmynids.org/uid/index.html
```

{{< slideshow >}}
  {{< slide src="../part-3/img/snort-10-alerts.png" caption="First alert: INDICATOR-COMPROMISE id check returned root." >}}
{{< /slideshow >}}

## The alert is on pfSense but not in Wazuh

The alert was sitting on Snort's own page. When I searched for `snort` in Wazuh I got three hits, and all three were the `sudo` commands I had just run to look for it.

{{< slideshow >}}
  {{< slide src="../part-3/img/snort-11-wazuh-discover.png" caption="Searching for snort: three hits, all of them my own sudo commands." >}}
{{< /slideshow >}}

Three problems turned up, one behind the other.

**The alert never reached the system log.** Snort keeps alerts in `/var/log/snort/<iface>/alert`, and pfSense doesn't send that file over syslog. The **Send Alerts to System Log** box is there for this. Snort needs a restart after you check it.

**Wazuh didn't recognize the line.** Snort on pfSense writes alerts as CSV, and Wazuh's built-in `snort-full` and `snort-fast` decoders don't match that format:

```text
05/26/26-13:28:52.312298 ,1,498,11,"...",TCP,src,sport,dst,dport,...
```

I wrote my own decoder on the Wazuh manager, `/var/ossec/etc/decoders/local_decoder.xml`:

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

And a rule in `/var/ossec/etc/rules/local_rules.xml`:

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

Pasting a real line from pfSense into `sudo /var/ossec/bin/wazuh-logtest` gives `decoder: snort-csv` and `id: 100100`.

That test confirmed the decoder name and the rule number. I didn't separately check that the IP and port fields get filled. I'm suspicious of the regex in the second decoder: bracket classes such as `[^"]+` and `[\d.]+` aren't among the [expressions supported](https://www.ossec.net/docs/docs/syntax/regex.html) by Wazuh's default regex engine. If `srcip` comes back empty, change the tag to `<regex type="pcre2">` and try again. Watch the `id` field too: the first group captures the alert text, so it holds the description and not a number.

**I was searching for the wrong thing.** Alerts were arriving by now, but `snort` still returned nothing, because the word doesn't appear in the alert text. These work:

```text
rule.id:100100
decoder.name:snort-csv
```

## T-Pot

T-Pot is a ready-made bundle that runs many honeypots as Docker containers on one machine.

| Setting | Value |
| --- | --- |
| VM ID / name | 107 / vuln-honeypot |
| OS | Ubuntu Server 26.04 |
| CPU | 4 vCPU (2 sockets × 2 cores) |
| RAM | 8 GB |
| Disk | 64 GB |
| Network | vmbr1, VLAN 50 |
| IP | 10.10.50.50 (static) |

I picked the mini profile in the installer:

```bash
env bash -c "$(curl -sL https://github.com/telekom-security/tpotce/raw/master/install.sh)"
```

{{< slideshow >}}
  {{< slide src="../part-3/img/tpot-vm-specs.png" caption="VM summary: 4 vCPU, 8 GB RAM, VLAN 50." >}}
  {{< slide src="../part-3/img/tpot-ip-config.png" caption="Static address 10.10.50.50." >}}
{{< /slideshow >}}

Then I repeated the agent steps from the Docker host here, `python3-docker` included.

### Getting Suricata logs into Wazuh

The agent sees the machine's own logs, but the attack records are in T-Pot's data directory. The `.env` file says `TPOT_DATA_PATH=./data`, which on this install means `/home/honeypot/tpotce/data`:

```bash
sudo find /home/honeypot/tpotce/data -name "*.json"
```

I added Suricata to the agent's `/var/ossec/etc/ossec.conf` on the honeypot machine, not on the manager:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/home/honeypot/tpotce/data/suricata/log/eve.json</location>
</localfile>
```

```bash
sudo systemctl restart wazuh-agent
```

I didn't pull in every honeypot log with a wildcard. `eve.json` alone grows fast under traffic, and it's easier to add the useful ones one at a time.

### A healthcheck every five seconds

Once Docker events worked, there were too many of them. T-Pot's `tpotinit` container checks itself every five seconds, and each check lands in Wazuh as a record:

```text
exec_start: /bin/sh -c test -f /tmp/success || exit 1
```

{{< slideshow >}}
  {{< slide src="../part-3/img/wazuh-docker-events-honeypot.png" caption="Docker records from the honeypot, the top ones are tpotinit healthchecks." >}}
{{< /slideshow >}}

I added a level 0 rule to `local_rules.xml` on the manager. Level 0 raises no alert:

```xml
<group name="docker,">
  <rule id="100200" level="0">
    <if_group>docker</if_group>
    <field name="docker.Action">^exec_start</field>
    <description>Docker healthcheck exec_start</description>
  </rule>
</group>
```

This rule is broader than it should be. Entering a container with `docker exec` also produces an event that starts with `exec_start`, and that goes quiet too. If an attacker runs a command inside a container, that's exactly the event I want to see. Narrowing the filter to `tpotinit` is on my list.

If `logall` from Part 6 is on, the silenced records still go to the archives. Level 0 only stops the alert.

## Testing from Kali

T-Pot isn't exposed to the internet, so no attacks arrive on their own. I have to be the attacker. While the wide-open build rule is in place, the traffic passes. After the rules are tightened in [Part 11]({{< ref "/homelab/part-11" >}}), this test needs a temporary pass rule under **Firewall → Rules → PENTEST**, above the closing block: source `10.10.40.102`, destination `10.10.50.50`. pfSense evaluates a rule on the interface where the traffic enters, so a rule on the HONEYPOT tab wouldn't affect it.

```bash
nmap -sV --top-ports 50 10.10.50.50
ssh root@10.10.50.50
```

What answers the SSH attempt isn't a real server but Cowrie, an SSH honeypot.

After the scan I opened T-Pot's Attack Map and it was completely empty. The map tries to place each source IP in a country, and private addresses like `10.10.40.102` have no location, so it leaves them out. The records were there: Kibana showed 25 attacks for `src_ip:10.10.40.102`, and Wazuh had 10 Suricata records for the same IP.

```text
agent.name:honeypot and data.src_ip:10.10.40.102
```

{{< slideshow >}}
  {{< slide src="img/tpot-home-dashboard.png" caption="T-Pot home page on port 64297, through the jumpbox tunnel." >}}
  {{< slide src="img/tpot-kibana-kali-events.png" caption="Kibana: 25 records from Kali, empty map." >}}
  {{< slide src="../part-3/img/wazuh-suricata-events.png" caption="Suricata records from the same attack in Wazuh." >}}
{{< /slideshow >}}

The `[resolver] failed to query external DNS server` warning that keeps repeating in the Docker host logs is still open, I didn't solve it here.

Meanwhile another need came up: the lab would stay at home and I would be away. [Part 8]({{< ref "/homelab/part-8" >}}) is about remote access.
