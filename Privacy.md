# Privacy

Firewall logs are full of addresses, yours included, so I built fwscope to keep them on your machine.

## What never leaves your browser

- **Your logs.** They're parsed in the tab, by a worker built from the page's own code. That holds for the hosted copy on GitHub Pages too: the page is served from there, but your files are never uploaded.
- **GeoIP and blocklist lookups.** The databases are loaded into the page and checked there.
- **Everything it remembers**, kept in this browser's own storage:

| Kept | Where | Cleared by |
|---|---|---|
| Last load (parsed events, not files) | IndexedDB | **Forget it**, or untick **Remember last load** |
| GeoIP databases, blocklists | IndexedDB | **Forget databases**, the remove buttons |
| OPNsense interface and rule *names* (not the rest of `config.xml`) | local storage | **Forget names** |
| Since-last-visit fingerprint: short *hashes* of the source addresses (enough to keep them from a casual look, though someone with access to this browser's storage could work out which addresses fit), plus the ports, attack types, rule names and countries seen (not hashed) | local storage | **Forget history** |
| Your view (filter, time range, toggles, Top-list choices) | page address, local storage | **Reset view** |
| Load options, timezone, theme, rows per page | local storage | change them back |
| Hostname lookups (address and name, for a week) and the DNS service you picked. Only if you turned Hostnames on | local storage | they expire after a week; clear the site's data to remove them sooner |
| Folded cards, the Never-block list | this browser | unfold, or edit the list |

The page makes no CDN calls and has no analytics. Since 1.5.1 its Content-Security-Policy enforces that: the browser won't let the page reach anything but itself and the two DNS services below. Saved reports carry a policy of their own, with no network access at all.

## What can leave it, and only if you ask

- **Hostnames** (off by default): public source addresses on screen go to the DNS-over-HTTPS service you pick, Cloudflare or Google, and so does each name that comes back, to confirm it. With Google, the lookup asks it not to pass your network's address range on to the name servers it queries. It asks before the first lookup. See [[GeoIP and Hostnames]].
- **Links you click:** the ↗ AbuseIPDB lookup next to a source in the Top lists and the abuse report's RDAP and AbuseIPDB links (these carry that one address), and the links to the GeoIP providers.

## What you share yourself

- **Save report** writes a standalone HTML file with no script and no individual log lines. It does contain addresses, ports and any rule or interface names you loaded, so read it before you send it.
- **Abuse reports** include 15 sample lines and leave out your interface and rule names.
- **Bug reports:** please swap real addresses for documentation ones (192.0.2.x, 198.51.100.x, 203.0.113.x, 2001:db8::) before you paste lines into an issue.

## fwscope-pull

The helper only reads, and only listens on `127.0.0.1` behind a random key. Passwords and tokens go to the one run that needs them and are never written to disk. See [[fwscope-pull]].

Found a security problem? Please report it [privately](https://github.com/magikh0e/fwscope/security/advisories/new).
