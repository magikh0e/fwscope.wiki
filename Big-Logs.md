# Big Logs

My OPNsense box logs about 850,000 events (200 MB) a day, so fwscope has to cope with a lot. Here's what helps.

## What it does on its own

- **Background parsing:** files are read in a background worker, so the page stays responsive and **Stop** works at once. A 245 MB, million-event day loads in about 3 seconds here. If a browser won't start the worker, parsing falls back to the page itself.
- **Compact storage:** events live in columns of typed arrays, about 55 bytes each, so filtering a few million stays well under a tenth of a second.
- **Oldest first:** files load in name order, so stopping early still leaves an unbroken stretch of time.
- **Low-memory duplicate check:** overlapping files (OPNsense's `latest.log` and that day's `filter_*.log`) are still de-duplicated without a giant lookup table.
- **Safety cap:** loading stops cleanly at 20 million events, about what a tab can hold, and tells you what to change.

## What you can turn on

The load options (the **When loading:** row under the header) apply to the files you load next. Skipped events never take up memory:

- **Skip LAN chatter** drops multicast, broadcast, IGMP and IPv6 neighbor discovery.
- **Blocks only** drops ALLOW / PASS events, which are usually most of a router's log.

**Remember last load** keeps the parsed events in this browser, so a million events reopen in under half a second instead of being parsed again. See [[Getting Started]].

## Numbers from my firewall (Chrome)

| Loaded | Events kept | Load time | Memory | Filter |
|---|---|---|---|---|
| 1 day | 835K | 2.5 s | ~150 MB | 27 ms |
| 7 days + `latest.log` | 5.7M (694K duplicates skipped) | 16 s | ~670 MB | 71 ms |
| 31 days, both load options on | 3.0M of 26M | about a minute | ~250 MB | 51 ms |

For more than a week of a busy firewall, turn on the load options or load a week at a time.
