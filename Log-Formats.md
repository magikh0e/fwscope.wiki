# Log Formats

Every format below is detected from the file's contents, so file names don't matter, except where they give a host name (see [Host names](#host-names) at the bottom). [[fwscope-pull]] can fetch most of these for you.

| Source | Files | Shows as |
|---|---|---|
| UFW, nftables, iptables, firewalld | `ufw.log`, `kern.log`, `syslog`, `journalctl`, `dmesg -T` | the log prefix (BLOCK, nft-drop …) |
| OpenWrt | `logread` or a remote syslog file | DROP / REJECT / ACCEPT, rule = zone |
| OPNsense / pfSense | `filter_*.log`, remote syslog, Live View API JSON | PASS / BLOCK, with rules and interfaces |
| Windows Firewall | `pfirewall.log`, Security-log JSON | DROP / ALLOW, with program names |
| AWS VPC Flow Logs | S3 `.log.gz`, CloudWatch exports | ACCEPT / REJECT |
| Azure flow logs | NSG and VNet `PT1H.json` | ALLOW / DENY, rule = NSG rule |
| fail2ban | `fail2ban.log` | F2B BAN / FOUND / REPEAT / UNBAN |
| Suricata | `eve.json`, `fast.log` | IDS ALERT / IDS DROP |
| ModSecurity / Coraza | JSON or native audit log, error-log lines | WAF BLOCK / WAF DETECT |
| Cloudflare | GraphQL `firewallEventsAdaptive` JSON, Logpush | WAF BLOCK / CHALLENGE / DETECT / ALLOW |

Every action falls into one of four groups for the charts and toggles: **BLOCK**, **LIMIT** (rate limits, challenges), **ALLOW** and **AUDIT** (logged only).

## UFW, nftables, iptables, firewalld

Any kernel log line with `SRC=`, `DST=` and `PROTO=` is read, whatever its prefix. Prefixes that say drop, reject, deny or block count as blocks. Accept, allow or pass count as allowed, limit counts as rate limited, and anything else goes to AUDIT.

```bash
sudo cp /var/log/ufw.log* ~/ && sudo chown $USER ~/ufw.log*
journalctl -k -g 'SRC=' -o short-iso --since '-7d' > netfilter.log
```

- `sudo ufw logging medium` also logs allowed new connections. At `low` you only see blocks and rate limits.
- firewalld only logs refusals after `firewall-cmd --set-log-denied=all`.
- `journalctl -o json` works too. So does `dmesg -T`. Plain `dmesg` lines have no wall-clock time, so they stay out of the time charts.
- Only kernel lines count. A line another program wrote, like `sshd[123]: …`, isn't read as a packet log, whatever it quotes.
- An IPv4 address written as IPv6 (`::ffff:203.0.113.5`, as dual-stack listeners log it) is treated as the IPv4 address.

## OpenWrt

Turn logging on per zone: in LuCI, Network → Firewall → edit the zone → Advanced settings → **Enable logging on this zone** (or `option log '1'`), then `service firewall restart`. Both fw4 (nftables, `drop wan in:`) and fw3 (iptables, `DROP(src wan)`) are read. The zone and direction become the rule, so `rule:wan_in` works.

```bash
ssh root@openwrt 'logread' > gl-ax1800.log
```

`logread` keeps only a small in-memory buffer and its lines carry no hostname, so name the file after the router. For longer history, send the log to a syslog server and load that file instead.

## OPNsense / pfSense

The local files (`/var/log/filter/filter_YYYYMMDD.log`), remote BSD syslog, and the JSON behind Firewall → Log Files → Live View all work.

```bash
scp 'root@opnsense:/var/log/filter/filter_*.log' .
```

Plain `filterlog` lines only carry IDs (`vtnet0`, rule UUIDs or hashes). Drop one or both of these to see names:

- **Config backup** (System → Configuration → Backups → Download) for interface names and your own rules' descriptions. pfSense backups work too.
- **Rule ID list** for the built-in rules: while logged in, save `https://<firewall>/api/diagnostics/firewall/list_rule_ids` as `rule_ids.json`.

Only the names are kept, in the browser. Password hashes, keys and certificates in `config.xml` are never stored. **Forget names** clears them.

## Windows Firewall

Logging is off by default. In an admin PowerShell:

```powershell
Set-NetFirewallProfile -All -LogBlocked True -LogMaxSizeKilobytes 32767
Copy-Item C:\Windows\System32\LogFiles\Firewall\pfirewall.log* $HOME\Desktop\
```

`pfirewall.log` has no interface, rule, hostname or timezone, so **Host** comes from the file name (rename each copy after its PC). Times follow the **Logs without a timezone are in** setting.

**Program names:** turn on *Filtering Platform Connection* auditing and export events 5152, 5156 and 5157 as JSON (the full command is in the [README](https://github.com/magikh0e/fwscope#program-names-security-log)). Each event then carries its program (`firefox.exe`, `svchost.exe`), and you get a Programs list and the `app:` filter. The Security log fills fast, so only leave that auditing on while you need it.

## AWS VPC and Azure flow logs

- **AWS:** text records from S3 (with the header line) or CloudWatch exports. Default and custom formats both work, because the header names the fields. `pkt-srcaddr` is used as the source when it's there, so the client behind a NAT gateway shows up.
- **Azure:** hourly `PT1H.json` blobs from `insights-logs-networksecuritygroupflowevent` (NSG) or `insights-logs-flowlogflowevent` (VNet). Each flow counts once.

```bash
aws s3 sync s3://YOUR-BUCKET/AWSLogs/ACCOUNT/vpcflowlogs/REGION/2026/11/07/ ./vpc/
```

## fail2ban

`/var/log/fail2ban.log`. The jail becomes the rule (`rule:sshd`). Load it next to your firewall or WAF logs and fwscope shows which attackers fail2ban caught and which it missed: the Scans card marks each one **fail2ban banned** or **not banned**, and `seen:f2b` filters to the banned ones.

**F2B REPEAT** is the one to watch. It's fail2ban's `already banned` warning, meaning the address came back while banned. Lots of them on one jail usually mean the ban isn't actually blocking anything. See [[Troubleshooting]].

## Suricata

`eve.json` (alerts only; syslog-forwarded lines work too) or `fast.log`. The signature is the rule (`rule:sid:2001219`). Alerts are **IDS ALERT**, and IPS drops are **IDS DROP**. `seen:ids` filters to sources Suricata alerted on, and those sources also count as evidence in [[Block Suggestions]].

## ModSecurity / Coraza and Cloudflare

These are the WAF formats, with their own page: [[WAF Analysis]].

## Host names

When several machines write the same kind of log, **Host** tells them apart. Where the log carries a hostname (syslog, OPNsense, eve `host`), that's used. Otherwise it comes from the file name: `web1-modsec_audit.log` shows as `web1`, `office-pc.log` as `office-pc`. Generic names fall back to a plain label: `modsec_audit.log` shows as `waf` and `pfirewall.log` as `windows`. [[fwscope-pull]] names its files `<host>-<log>` for exactly this reason.

## Timezones

Classic syslog, `dmesg -T`, Windows Firewall and some WAF logs have no timezone, and syslog has no year either (it's taken from the file's modified date). Set **Logs without a timezone are in**, under the header, to the zone the logging machine was in. Times that carry their own offset (journal, RFC 5424, OPNsense's log files) aren't affected. A timestamp with a date but no offset, like `2026-11-07 10:00:00` or OPNsense's Live View JSON, follows the setting too (since 1.5.1).
