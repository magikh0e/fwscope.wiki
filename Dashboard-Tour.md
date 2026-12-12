# Dashboard Tour

## Getting around

- **Jump bar:** it stays at the top, with a link to each part of the dashboard that's showing. Greyed links are cards with nothing to show for the current filter.
- **Fold a card:** click its heading or the ▾ arrow. Folded cards stay folded next time, so if you never look at the map, it stays out of the way.
- **Quiet cards:** a card with nothing to show (no tuning candidates, no scans in this filter) shrinks to its heading. Scans and Compare also say why.

## Clicking filters

Almost everything is clickable. Click a row, a table cell or a country on the map to filter on it. Clicking another value of the same kind (another address, another port) replaces the first one, and **Shift-click** excludes a value instead, so you can stack exclusions. The filter box shows the terms as you go, and you can type them too: see [[Filter Syntax]].

Everything that filters on click works from the keyboard too. Tab to it, Enter filters, Shift+Enter excludes.

## The cards

| Card | What it tells you |
|---|---|
| **Stat tiles** | Events by action, unique sources, destination ports, the busiest source, the time span |
| **Since your last visit** | What's new compared with every earlier visit: new sources, newly targeted ports, attack types, rules, countries, and a button to show only events you haven't seen. It keeps hashed addresses, not the addresses |
| **Events over time** | Stacked by BLOCK / LIMIT / ALLOW / AUDIT. Drag to zoom, double-click to reset. With firewall and WAF logs both loaded it splits into two charts on one time axis, each with its own scale |
| **Where sources come from** (the map) | Events per source country, plus a Top list of networks. Needs a GeoIP database: see [[GeoIP and Hostnames]] |
| **If blocking were on** and **Tuning suggestions** | WAF only: see [[WAF Analysis]] |
| **New in the last** hour / 24 hours / 7 days | Sources, networks, countries and ports first seen in that window and never earlier in the loaded logs. `dpt:22` plus this card shows you new SSH sources |
| **Compare the last** hour / day / week | That window against the one before, grouped by any dimension, sorted by how much it changed. Handy after you block something, to check it worked |
| Two **Top** lists | Each switchable: sources, /24 and /64 subnets, destinations, ports, protocols, interfaces, hosts, rules, attack types, programs, countries, networks … |
| **When it happens** | A weekday × hour heatmap |
| **Scans and hammering** | Blocked sources that swept ports or kept hitting one: fast sweep, slow scan, port scan, host sweep, hammering, plus web scan, web hammering and crawler with WAF logs |
| **Block suggestions** | WAF only: see [[Block Suggestions]] |
| **Events** | The table. 25 rows by default (100 or 500 from the picker), click a header to sort, ⧉ copies a row as one readable line |
| **Loaded files** | Every loaded file, with Remove |

**Starting views:** until you pick something yourself, the Top lists and the New card's window are chosen to fit what you loaded. OPNsense logs open on Firewall rules, logs from several machines open on Logging hosts, and under two days of history starts the New card at the last hour.

## Getting things out

- **Export CSV** writes the current filter, and **Source IP list** a plain list of addresses. A CSV cell that starts like a formula (`=`, `+`, `-`, `@`) gets a leading apostrophe, so a spreadsheet shows it as text.
- **Save report** (header): writes the current view to one standalone HTML file with the summary, timeline, map, Top lists, the New and Compare cards, heatmap and scans (plus the what-if and tuning cards with WAF logs). It has no script and no individual log lines, so you can send it to someone without sending your logs. It does include addresses, ports and any names you loaded.
- **Abuse report** (Events card): narrow the filter to one outside source and it drafts a plain-text report for that network's abuse desk. It covers what happened (for example "a fast port scan: 1,027 ports probed within 3 minutes"), the times in UTC, the ports, and up to 15 sample lines. Your interface and rule names are left out. Nothing is sent: you read it, then copy or save it. The RDAP and AbuseIPDB links only open if you click them.
