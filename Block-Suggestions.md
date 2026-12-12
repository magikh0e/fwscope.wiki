# Block Suggestions

This card shows up when WAF logs are loaded. It lists attackers worth blocking at the firewall and writes a script for the ones you tick. **Nothing is applied from the page:** you get a script to read and run yourself.

## Who gets suggested

A source is suggested when the WAF caught it attacking **and its requests still reached the web app**, as they do in detection-only mode. "Attacking" means a web scan, web hammering, attack-rule hits or a fake crawler.

Traffic your firewall already drops isn't a reason to block anything, so firewall logs only add supporting evidence. The same goes for a port scan, "firewall + WAF", a Suricata alert, a blocklist hit, or fail2ban's verdict. Sources whose requests were all intercepted are hidden (**Also show intercepted sources** brings them back).

**Never suggested:**

- your own and LAN addresses
- the servers your WAF and allow rules protect
- Cloudflare's ranges (blocking those takes your own proxied site down)
- verified crawlers
- anything on the **Never block** list under the table (addresses and CIDR ranges, kept in your browser)

When three or more strong attackers share a /24 (or /64), the whole range is offered as an extra row, unticked. The strongest 15 are listed first, and **Show all** opens the rest. It also tells you how many of the hidden ones are ticked.

## Script formats

| Format | What it does | Undo |
|---|---|---|
| UFW | `ufw insert 1 deny from … comment '…'` above your allow rules | `ufw delete deny from …` |
| iptables + ipset | v4 / v6 sets with a 7-day timeout, one DROP rule each | removes the rules and sets |
| nftables | its own `inet fwscope` table with sets that expire after 7 days | `nft delete table inet fwscope` |
| OPNsense alias list | a list to paste into an alias used by a WAN block rule | empty the alias |
| OPNsense API script | adds the entries with `curl` through `/api/firewall/alias_util/add` | same, with `/delete` |
| Windows Firewall | one inbound rule, `fwscope block` | `Remove-NetFirewallRule -DisplayName 'fwscope block'` |
| ModSecurity | one `@ipMatch … deny` rule (checks `CF-Connecting-IP` behind Cloudflare) | remove rule 1000200 |
| Cloudflare IP access rules | blocks at Cloudflare's edge through its API | the undo script deletes what it added (needs `jq`) |

Every script starts with the date and the number of entries, and has its undo at the bottom, commented out.

## Behind Cloudflare

A firewall rule on your server can't stop a visitor who comes through Cloudflare, because those connections arrive from Cloudflare's addresses. Those sources are marked **via Cloudflare**, the firewall scripts warn when they include any, and the default format switches to Cloudflare when most requests came through it.

## Draft fail2ban

**Draft fail2ban** writes jails for the patterns in *your* logs, so bans happen on their own from then on. It measures each jail first by replaying every source's events through it (maxretry within findtime):

- **ModSecurity:** bans on rule 949110 (anomaly score reached). That works in detection-only mode too, with an Apache or nginx error-log filter to match your logs.
- **WordPress:** POSTs to `wp-login.php` / `xmlrpc.php`, if your logs had any.
- **SSH:** the stock `sshd` jail, only if port 22 connections got through.
- **recidive:** a week's ban for repeat offenders.

Behind Cloudflare the jails use fail2ban's `cloudflare-token` action, since a local ban wouldn't stop proxied requests.

## Before you run anything

Read the list, and the script. Only addresses and CIDR ranges can get into a script: each entry is checked again where the script is written. That check was added in 1.5.1, after a review found that a crafted `X-Forwarded-For` header could put other text into one. If you made a block script from WAF logs with an older version, read it through before you run it.

Blocking a shared address (a VPN exit, a carrier NAT, a cloud range) can shut real people out. The 7-day expiry on the ipset and nftables formats is there so a mistake undoes itself.
