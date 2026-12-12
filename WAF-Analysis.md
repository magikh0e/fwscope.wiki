# WAF Analysis

This is the part of fwscope I use most. My own web server runs ModSecurity with the OWASP Core Rule Set, and I wanted to know what it was really catching before I trusted it in blocking mode.

## ModSecurity and Coraza

fwscope reads all the usual forms, and Coraza writes the same ones:

- the **JSON audit log** (libmodsecurity v3, or mod_security2 with `SecAuditLogFormat JSON`)
- the **native audit log** (`--abcd1234-A--` … `--abcd1234-Z--`)
- **`ModSecurity:` lines** from Apache's or nginx's error log, grouped by `unique_id`

```bash
scp 'you@web:/var/log/modsec_audit.log*' .
grep 'ModSecurity:' /var/log/nginx/error.log > modsec-errors.log
```

Each request becomes one event: **WAF BLOCK** if it was intercepted, **WAF DETECT** if rules matched but it went through. You get Site, Request, Status, the rules it tripped, attack types and the anomaly score as columns, and new Top lists for attack types, WAF rules, sites, paths, status codes, methods, severity and user agents.

**Attack types** come from the CRS rule numbers: 942xxx is SQLi, 941xxx XSS, 930xxx LFI, 931xxx RFI, 932xxx RCE, 933xxx PHP and 913xxx scanner. Other rule sets usually carry `attack-*` tags, which are used instead.

**Behind Cloudflare,** the WAF sees Cloudflare as the client. When a request comes from Cloudflare's published ranges and has `CF-Connecting-IP`, that address is used, so the real visitor shows up. The header is ignored from anywhere else, because anyone can send it. Behind your own reverse proxy (a private source address), the first `X-Forwarded-For` address is used. Either header has to hold a real address; anything else is ignored and the proxy's own address stays. This needs the audit logs, since error-log lines carry no headers.

**A log is written by whoever is knocking.** Request bodies, user agents, referers and URLs are the visitor's to choose, so fwscope doesn't take their word for anything structural. A request body can't start a record of its own in the native audit log, and in error logs the client is the one the server wrote, not one quoted from the request.

## If blocking were on

This card is for anyone running `SecRuleEngine DetectionOnly` and wondering whether to switch it on. For every inbound anomaly threshold (3, 5, 7, 10, 15, 20, 25, 50, plus your own), it shows how many requests would be blocked, from how many sources, and how many of those look **possibly legitimate**:

- your own or LAN addresses
- sources that mostly send a verified crawler's user agent
- requests that only tripped protocol-policy rules (911xxx, 920xxx), like a bare IP as the Host header

Pick a threshold to see who'd be caught and which rules would do it. CRS 4 logs every request's score in rule 980170, and fwscope uses that. Otherwise it falls back to the anomaly-exceeded rules, or adds up severities the way CRS does, and it tells you how many scores it estimated.

## Tuning suggestions

This is a false-positive finder. For each rule, by first path segment (`/exploits/`, `/wp-login.php`) and for your own addresses, it finds the pairs where at least 70% of hits come from verified crawlers or you. It then re-scores those requests without that rule and counts:

- **Possibly legitimate requests unblocked:** what the exclusion is for
- **Other requests unblocked:** what it costs
- **Verdict:** clean, mostly clean (under 10% cost), or trade-off

**Draft exclusions** writes them as `ctl:ruleRemoveById` rules scoped by `REQUEST_FILENAME` (or `REMOTE_ADDR`), each with its numbers in a comment, for your "before CRS" file. A path with a quote, backslash or space in it is left out, with a comment saying so, because it couldn't be written into a rule safely. They're drafts, so read what each one lets through before you use it.

## Fake crawlers

A user agent claiming to be a big crawler is checked against that crawler's real networks, once an ASN database is loaded. The crawlers checked are Googlebot, bingbot, YandexBot, Baiduspider, Applebot, PetalBot, Bytespider, GPTBot and CCBot. A claim from any other network, or a source cycling through three or more crawler names, is marked **fake crawler**. That's a scanner in disguise, and it's never counted as legitimate.

## Cloudflare firewall events

Cloudflare's security events (managed rules, custom rules, rate limiting, bot fight mode, IP access rules …) load as WAF events, from the GraphQL API (`firewallEventsAdaptive`) or a Logpush `firewall_events` job. [[fwscope-pull]] handles the API paging for you. The other route is the `curl` command in the [README](https://github.com/magikh0e/fwscope#cloudflare-firewall-events).

Block becomes **WAF BLOCK**, any challenge **WAF CHALLENGE**, log **WAF DETECT**, and skip / allow **WAF ALLOW**. Cloudflare has no anomaly scores, so these events stay out of the what-if and tuning numbers.

## Firewall + WAF together

Load firewall and WAF logs together and every source is checked against both. `seen:both` filters to the ones in both, and in my logs that's usually where the interesting attackers are: the scanner that swept my ports also went for my web apps.
