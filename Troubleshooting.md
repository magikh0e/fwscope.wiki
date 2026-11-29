# Troubleshooting

## "No firewall, WAF or IDS log lines found"

fwscope skips lines it doesn't recognise, so a file with nothing it knows gives you this message. Usually that means one of these:

- **Logging isn't on.** Windows Firewall, firewalld, OpenWrt zones and ModSecurity's audit log are all off or quiet by default. The start screen's tab for your format says how to turn each one on, and so does [[Log Formats]].
- **It's the wrong file.** On Ubuntu, UFW writes to `ufw.log`, `kern.log` and `syslog`, but on systems without rsyslog it only goes to the journal. Use `journalctl -k -g 'UFW ' -o short-iso > ufw.log`.
- **UFW is logging at `low` and nothing was blocked**, or the log rotated. Check the `.1` and `.gz` copies too.
- **The file is a format fwscope doesn't read yet.** Open a [discussion](https://github.com/magikh0e/fwscope/discussions) with a couple of sample lines (documentation addresses, please).

## Times are off by hours

Some logs carry no timezone: classic syslog, `dmesg -T`, Windows Firewall, and ModSecurity v3 JSON and error-log lines. Set **Logs without a timezone are in**, under the header, to the zone the *logging machine* was in, then load the files again. The setting only applies to files you load after changing it. The dashboard always shows times in your browser's zone.

## Events land in the wrong year

Classic syslog lines have no year, so fwscope takes it from the file's modified date. A log copied with a tool that resets that date (some zip tools, or `cp` without `-p`) can land in the wrong year when the log spans New Year or the file was copied much later. Copy with `scp -p` or `cp -p`, or use `journalctl -o short-iso`, which carries the full date.

## Counts look doubled

They shouldn't. Duplicate lines across files are skipped, and each load tells you how many. If you loaded the same events in two *different* formats (say `ufw.log` and a `journalctl -o json` export), the lines don't match byte for byte, so both count. Remove one in the Files card.

## Lots of F2B REPEAT

**F2B REPEAT** is fail2ban's `already banned` warning: the address came back while it was banned, so the ban isn't keeping it out. The usual causes are:

- **The jail's port doesn't match the service.** If sshd listens on a non-default port, a `port = ssh` line in `jail.local` overrides the right value from your distro's defaults, and the ban blocks port 22 while the attacker keeps hitting the real one. Compare the port in `jail.local` (and `jail.d/`) with the one sshd really uses, and look at the port in the ban rule with `sudo nft list ruleset` or `sudo iptables -S`.
- **The ban action can't run.** For example, `banaction = nftables` on a box without the `nft` binary. Look for errors in `fail2ban.log` right after a `Ban` line.
- **An allow rule comes first,** so the ban rule is never reached.
- **The traffic comes through a proxy or CDN,** so a local ban on the visitor's address does nothing. Behind Cloudflare, use the `cloudflare-token` action ([[Block Suggestions]] can draft it).

Load the firewall log next to `fail2ban.log` and filter `seen:f2b` to see whether banned sources still reach you.

## The map is empty

Most likely you loaded only an ASN database. DB-IP's ASN file has no countries, so add the matching country file (the page says when this is the case). Private and LAN sources never have a location. The sample data uses documentation addresses, so it gets made-up countries.

## The page slows down or stops loading

See [[Big Logs]]. Turn on **Blocks only** and **Skip LAN chatter**, or load a week at a time. Loading stops on purpose at 20 million events.

## fwscope-pull

| Symptom | Fix |
|---|---|
| The helper page's pull hangs on "pulling" | SSH is waiting for a prompt the page can't answer. Connect once with `ssh` in a terminal to accept the host key, and use key login |
| `Permission denied (publickey)` | Pick the right key with `-i` (or the **SSH key file** field). PuTTY `.ppk` keys need exporting to OpenSSH format with PuTTYgen first |
| Some files are missing | Root-only logs need `--sudo` on servers, or `sudo` / an administrator prompt for `local` |
| **Open in fwscope** isn't offered | fwscope's `index.html` wasn't found next to the `scripts` folder. Pass `--fwscope PATH`, or drop the output folder on fwscope |

Still stuck? Ask in [Discussions](https://github.com/magikh0e/fwscope/discussions), or file an [issue](https://github.com/magikh0e/fwscope/issues).
