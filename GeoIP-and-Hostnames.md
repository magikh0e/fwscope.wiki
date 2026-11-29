# GeoIP and Hostnames

fwscope ships with no IP data of its own. You can add three kinds, and two of them never leave your machine.

## GeoIP databases (offline)

Drop a `.mmdb` file (`.mmdb.gz` is fine, as downloaded) on the page, or use **Add GeoIP database** on the map card. You get the world map, a networks / countries Top list, country and network columns, and the `cc:`, `asn:` and `org:` filters.

Free databases:

| Database | Account | Notes |
|---|---|---|
| [DB-IP Lite](https://db-ip.com/db/lite.php) | none | "IP to Country Lite" + "IP to ASN Lite", MMDB, CC BY 4.0, monthly. The page shows the attribution DB-IP asks for |
| [IPinfo Lite](https://ipinfo.io/lite) | free sign-up | country and ASN in one file |
| [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) | free account + license key | Country and ASN |

Load a country file and an ASN file together and they're combined. DB-IP's ASN file has no countries, so on its own the map stays empty (the page tells you). The databases are kept in the browser's IndexedDB, so you add them once. A newer copy replaces the old one, and **Forget databases** clears them. Lookups happen in the page.

In my logs the network says more than the flag: scanners mostly live on cloud and hosting networks, so "DigitalOcean" or "Censys" tells you more than a country does. The ASN database also powers the [fake crawler check](WAF-Analysis#fake-crawlers).

## Blocklists (offline)

Drop a plain list of addresses and ranges, one per line: Spamhaus DROP, a FireHOL `.netset` / `.ipset`, or your own. Comments after `#` or `;` are ignored, and fwscope recognises the file by its contents.

```bash
curl -sO https://www.spamhaus.org/drop/drop.txt
```

- Listed sources show **on &lt;list&gt;** in the Sources list.
- `listed:any`, `listed:drop` and `-listed:any` filter on them.
- [[Block Suggestions]] count a listing as supporting evidence, never as a reason on its own.
- Up to 8 lists at once, kept in the browser until you remove them.

## Hostnames / reverse DNS (online, off by default)

**Hostnames**, in the filter bar, shows each address's reverse DNS name, like `crawl-66-249-66-1.googlebot.com`. It's the one feature that sends data off your machine, so it's off until you turn it on, and it asks first.

- A browser can't send DNS queries itself, so the lookups go through a DNS-over-HTTPS service you pick: **Cloudflare** or **Google**.
- Only public *source* addresses on screen are looked up: the Top lists, the cards, and the visible page of the table. Destinations (your own servers) and private addresses are never sent. **Look up all N sources** resolves the whole view, up to 2,000.
- Every name is **forward-confirmed** (its A/AAAA records must include the address). Anyone can set a reverse name that *looks* like `googlebot.com`, so an unconfirmed one shows in italics with a `?`.
- Results are cached in your browser for a week.

Once names are known, `rdns:` filters on them and they go into the abuse report and CSV (`src_rdns`).
