# Filter Syntax

The filter box takes space-separated terms, and all of them must match. Put `-` in front of a term to exclude it. Clicking things on the dashboard writes these terms for you, so this page is mostly for when you want to type them.

## Packet fields

| Term | Examples |
|---|---|
| `src:` `dst:` `ip:` (either end) | `src:203.0.113.7`, `src:203.0.113.0/24`, `dst:2001:db8::/32`, `ip:192.168.1.*` |
| `spt:` `dpt:` `port:` (either) | `dpt:22`, `dpt:22,23,3389`, `dpt:1-1024` |
| `proto:` | `proto:tcp`, `proto:icmpv6` |
| `in:` `out:` `iface:` | `in:eth0`, `iface:wg*`, `in:lan` (with OPNsense names loaded) |
| `flag:` | `flag:syn`, `flag:rst` (SYN ACK FIN RST PSH URG ECE CWR DF) |
| `type:` `ttl:` `len:` | `type:8` (ICMP echo request), `ttl:1-10` |
| `act:` | `act:block`, `act:limit_block`, `act:audit_invalid`. Matches the exact action or its group (block, limit, allow, audit). Rate limits and challenges are in the limit group, so `-act:block` alone still keeps them |
| `rule:` | `rule:fae55933` (prefix of an OPNsense rule ID), `rule:sshd`, `rule:wan_in`, `rule:Default_deny*` |
| `host:` | `host:web1`, the machine that wrote the log |
| `app:` | `app:firefox.exe`, `app:svc*` (Windows Security log) |

## WAF fields

| Term | Examples |
|---|---|
| `attack:` | `attack:sqli`, `attack:sqli,xss`, `-attack:scanner` |
| `wrule:` | `wrule:942100`, `wrule:941000-941999`, `wrule:injection` (ID, range, or words from the message) |
| `site:` `path:` `uri:` | `site:shop.example.com`, `path:/wp-*`, `uri:passwd` (`uri:` matches anywhere, query included) |
| `status:` `method:` `sev:` | `status:403`, `status:400-499`, `method:post`, `sev:critical` |
| `ua:` | `ua:*sqlmap*` (write spaces in a user agent as `_`) |
| `score:` | `score:10-1000`: requests with an inbound anomaly score of 10 or more |

## Cross-checks and lookups

| Term | Examples |
|---|---|
| `seen:` | `seen:both` (in both firewall and WAF logs), `seen:fw`, `seen:waf`, `seen:f2b` (banned by fail2ban), `seen:ids` (Suricata alerted) |
| `listed:` | `listed:any` (on a loaded blocklist), `listed:drop` (one list by name, globs work) |
| `cc:` `country:` | `cc:CN`, `-cc:US` (needs a country database) |
| `asn:` `org:` | `asn:14061`, `org:digitalocean`, `org:*cloud*` (needs an ASN database) |
| `rdns:` | `rdns:googlebot.com`, `rdns:*.amazonaws.com`, `rdns:confirmed`, `rdns:unconfirmed`, `rdns:none` (only sources already looked up) |

## Bare words

A bare IP or CIDR matches either end, a bare number matches either port, and any other text is matched against protocol, interface, host, action and IP.

## Recipes

| I want … | Filter |
|---|---|
| SSH connections that got through | `dpt:22 act:allow` (needs allowed connections logged, e.g. `ufw logging medium`) |
| Attackers that hit both my firewall and my web app | `seen:both` |
| Scanners fail2ban never banned | `-seen:f2b` plus the Scans card |
| WAF hits from outside my country on login pages | `path:/wp-login* -cc:US` (sources with no country, like LAN addresses, are kept too) |
| What a detection-only WAF would have blocked | `wrule:949110` |
| Everything except my own LAN | `-src:192.168.0.0/16` (or tick **Public sources only**) |
| Sources on Spamhaus DROP that weren't stopped | `listed:drop -act:block -act:limit` (the list name must match: `listed:*drop*` for `spamhaus-drop.txt`) |

The filter bar also has time presets (counted back from the newest event in the logs, not from now), action toggles, **Hide broadcast/multicast** and **Public sources only**.
