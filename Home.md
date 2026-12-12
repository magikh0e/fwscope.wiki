<p align="center"><img src="https://raw.githubusercontent.com/magikh0e/fwscope/main/assets/fwscope-badge.webp" alt="fwscope: firewall, WAF and IDS log visualizer" width="280"></p>

# fwscope

fwscope is a single HTML file that turns firewall, WAF and IDS logs into a dashboard. You open it in a browser, drop your logs on it, and it shows you who's knocking, on which ports, from where, and what got through. It parses everything in the browser tab: nothing is uploaded, and it makes no CDN calls, so it works on an air-gapped box too.

I wrote it because I was tired of grepping my own UFW, OPNsense and ModSecurity logs to answer simple questions like "is that the same scanner that hit my web app?" This wiki is the longer guide. The [README](https://github.com/magikh0e/fwscope#readme) is the reference.

![fwscope dashboard on the built-in sample data](https://raw.githubusercontent.com/magikh0e/fwscope/main/assets/screenshot.png)

## Try it

- **In your browser:** [magikh0e.github.io/fwscope](https://magikh0e.github.io/fwscope/), or [`?demo`](https://magikh0e.github.io/fwscope/?demo) to open it on made-up sample data. Logs you drop there stay in your browser.
- **Offline:** download `index.html` from the [latest release](https://github.com/magikh0e/fwscope/releases/latest) and open it from disk.

## Guide

| Page | What's in it |
|---|---|
| [[Getting Started]] | Opening logs, adding and removing files, folders, reopening your last session |
| [[Log Formats]] | Every log fwscope reads, how to turn logging on, and how to grab the files |
| [[fwscope-pull]] | The companion script and helper page that gather logs from servers, routers and clouds |
| [[Dashboard Tour]] | What each card shows and how clicking filters |
| [[Filter Syntax]] | Every filter term, with examples |
| [[WAF Analysis]] | ModSecurity / Coraza / Cloudflare: attack types, "if blocking were on", tuning, fake crawlers |
| [[Block Suggestions]] | Who's worth blocking, and the UFW / nftables / OPNsense / Cloudflare / fail2ban scripts it writes |
| [[GeoIP and Hostnames]] | The world map, network owners, reverse DNS, blocklists |
| [[Big Logs]] | Millions of events: load options, memory, reopening |
| [[Privacy]] | What stays on your machine, and the few things that can leave it |
| [[Troubleshooting]] | When nothing shows up, times look wrong, or fail2ban isn't banning |

## Formats at a glance

UFW · nftables · iptables · firewalld · OPNsense / pfSense · Windows Firewall (plus Security-log program names) · OpenWrt · AWS VPC Flow Logs · Azure NSG / VNet flow logs · fail2ban · Suricata · ModSecurity / Coraza · Cloudflare firewall events

## Elsewhere

- **Questions and ideas:** [Discussions](https://github.com/magikh0e/fwscope/discussions)
- **Bugs:** [Issues](https://github.com/magikh0e/fwscope/issues). Please swap real addresses for documentation ones before you paste log lines.
- **What changed:** [CHANGELOG](https://github.com/magikh0e/fwscope/blob/main/CHANGELOG.md). The current release is 1.5.1, a security release: if you downloaded an older `index.html`, grab the new one.
- **Like it?** [Buy me a coffee](https://buymeacoffee.com/magikh0e). Mahalo!
