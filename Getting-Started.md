# Getting Started

## Open it

Either open the [hosted copy](https://magikh0e.github.io/fwscope/) or download `index.html` from the [latest release](https://github.com/magikh0e/fwscope/releases/latest) and double-click it. Both are the same file. The hosted one just saves you the download, and your logs are read in the tab either way.

Not sure what it does yet? Press **Try it on sample data**, or open [`?demo`](https://magikh0e.github.io/fwscope/?demo). That's a made-up week of firewall and WAF logs on documentation addresses (192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24, 2001:db8::/32), so you can click around without your own logs.

## The start screen

The start screen has a tab for each kind of log. Pick yours and it shows two things: how to turn logging on, and how to copy the log off the machine. The tab you pick is remembered. **Optional extras** covers the things you can drop alongside logs: GeoIP databases, OPNsense rule names, blocklists.

## Loading logs

- **Drop** files on the page, or use **Open logs**.
- **Folders:** drop a whole folder (subfolders too), or use **Open logs ▾ → Open a folder…**. Hidden files, images, archives other than `.gz` and binaries are skipped.
- **Paste:** **Open logs ▾ → Paste log lines…** takes log lines straight from the clipboard.
- **Rotated logs:** `.gz` files are fine. fwscope detects gzip by its magic bytes, not the name.
- **Mixed logs:** drop a router's log, a server's UFW log and a WAF log together. They're merged into one timeline, and each source address is cross-checked across all of them.

Lines that aren't log lines are skipped, so you can feed it a whole `syslog`.

## Adding and removing files

Once logs are loaded, **Open logs** turns into **Add logs**, and dropping on the dashboard adds files too. Each addition tells you how many new events it brought and how many duplicates it skipped. UFW's default rsyslog setup writes every line to `ufw.log`, `kern.log` *and* `syslog`, so duplicates are normal.

The **Loaded files** card at the bottom lists every file with its events, its duplicates, and the events your load options skipped. **Remove** takes one out by re-reading the rest, so the numbers come out as if it had never been loaded. Your filter and view stay put. **Clear** starts over.

## Reopening your last session

After real logs load, the parsed events (not the files) are kept in this browser. Next time, the start screen offers **Reopen**, and a full day of my OPNsense logs (about a million events) comes back in under half a second. Untick **Remember last load** if you'd rather not keep them, or press **Forget it** on the start screen.

A reopened session can't remove single files, because the files themselves weren't kept.

## Your view follows you

Everything you set lives in the page address, for example `index.html#q=dpt:22&t=7d`: the filter, time range, toggles and which lists the Top cards show. Bookmark it and the same view opens on whatever logs you load next. **Reset view** clears it.

Some address options are handy for demos and screenshots: `?demo`, `?theme=dark` / `?theme=light`, and `?tz=UTC` (reads zone-less logs as UTC for that visit). None of them are saved.

Next: [[Log Formats]] for the details on your firewall, or [[Dashboard Tour]] for what you're looking at.
