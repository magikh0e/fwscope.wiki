<p align="center"><img src="https://raw.githubusercontent.com/magikh0e/fwscope/main/assets/fwscope-pull-badge.webp" alt="fwscope-pull: logs from servers, routers and clouds flowing into one folder" width="200"></p>

# fwscope-pull

I got tired of remembering where every box keeps its logs, so I wrote `fwscope-pull.py`. It gathers them all into one folder on the computer you run fwscope on. It's one Python 3.10+ file with no dependencies, and it runs on Windows, macOS and Linux.

It **only reads**: it never changes a firewall, server or cloud setting. Remote machines are reached with the `ssh` client you already have (Windows 10 and later ship one), so nothing gets installed on your servers or routers, and they don't need Python.

**Get it:** it's attached to each [release](https://github.com/magikh0e/fwscope/releases/latest) since 1.4.0, and it's also at [`scripts/fwscope-pull.py`](https://github.com/magikh0e/fwscope/blob/main/scripts/fwscope-pull.py). Read it before you run it, rather than piping it from the internet into a shell.

## Commands

| Command | What it pulls |
|---|---|
| `python3 fwscope-pull.py local` | This machine. Linux (with `sudo`): UFW / netfilter, fail2ban, Suricata, ModSecurity. Windows (as administrator): `pfirewall.log`, plus Security-log program events with `--programs` |
| `python3 fwscope-pull.py ssh you@server --sudo` | The same from a Linux server |
| `python3 fwscope-pull.py opnsense root@192.168.1.1 --days 2` | OPNsense or pfSense filter logs (`--suricata` adds `eve.json`) |
| `python3 fwscope-pull.py openwrt root@192.168.1.1` | OpenWrt's `logread`, named after the router |
| `python3 fwscope-pull.py cloudflare --zone ZONE_ID --since 2026-11-01` | Cloudflare firewall events, paging past the API's 10,000-per-request limit |
| `python3 fwscope-pull.py aws --bucket B --account A --region R` | AWS VPC Flow Logs, through the `aws` tool |
| `python3 fwscope-pull.py azure --storage-account NAME` | Azure VNet flow logs (`--container insights-logs-networksecuritygroupflowevent` for NSG), through the `az` tool |

Every pull command takes `--days N` and `-o FOLDER`, and it prints what it collected and anything it couldn't read. Server and firewall files are named `<host>-<log>` and OpenWrt's is named after the router, so fwscope shows the right **Host** for each. Cloud pulls keep their own names. Two logs with the same name in different folders (`modsec_audit.log` under both apache2 and nginx) get the folder added, so neither overwrites the other. When it's done, drop the folder on fwscope.

**Exit codes:** 0 means everything arrived. 2 means some files did, but something is missing or incomplete (a transfer cut short, a day `aws` or `az` couldn't fetch); the notes at the end say what. 1 means nothing was collected.

### A few details

- **sudo:** `--sudo` asks for the password once and sends it to sudo on the server over stdin. It never goes on a command line.
- **SSH keys:** `-i ~/.ssh/my_key` uses only that key. Your `~/.ssh/config` host aliases work too.
- **Cloudflare token:** comes from the `CF_API_TOKEN` environment variable and needs read access to the zone's Analytics.
- **Cloudflare bursts:** the API filters by whole seconds and returns 10,000 events at most per request. If one second holds more than that, the first 10,000 of that second are kept, a note says so, and the pull carries on from the next second.
- **OPNsense, pfSense and OpenWrt:** remote commands run through `sh`, so root's login shell doesn't matter.
- **PuTTY `.ppk` keys** don't work with OpenSSH. Convert one with PuTTYgen (Conversions → Export OpenSSH key) first.

## The helper page

Rather fill in a form than type commands? Run:

```bash
python3 fwscope-pull.py gui
```

It opens a page in your browser with a tab for each source. Fill in the host (or zone, bucket, storage account), press **Pull logs**, and watch the output. Then press **Open in fwscope**, and fwscope opens with the logs already loaded, with no folder to drag.

<p align="center">
  <img src="https://raw.githubusercontent.com/magikh0e/fwscope/main/assets/pull-gui-form.webp" alt="The helper page with the Linux server form filled in" width="49%">
  <img src="https://raw.githubusercontent.com/magikh0e/fwscope/main/assets/pull-gui-done.webp" alt="After a pull: the files fetched and the Open in fwscope button" width="49%">
</p>

- **Only on your computer.** It listens on `127.0.0.1`, port 8765 by default (`--port` changes it, and it moves to the next free port if that one's taken). The address it opens carries a random key that becomes a cookie, and requests for any other host name are refused, so no website you visit can drive it. Starting or stopping a pull also needs a second key that only the page's own tab holds, because browsers send cookies to every port on your computer. If a tab says it has lost its key, open the address from the terminal again.
- **No prompts.** It can't answer an SSH prompt, so use key login, and connect once with `ssh` in a terminal first so the host is known. A key with a passphrase needs loading into `ssh-agent` first.
- **Secrets aren't saved.** Passwords and tokens go to that one run through its environment. The other fields are remembered in your browser for next time.
- **Open in fwscope** needs fwscope's `index.html` beside the script (as when you download both from a release), next to the `scripts` folder (as in a clone of the repo), or `--fwscope PATH`. Without it, drop the folder on fwscope as usual.
- **Stopping it:** Ctrl+C in its terminal, or **quit it here** on the page.

Because the port stays the same between runs, fwscope's saved GeoIP databases and settings carry over.
