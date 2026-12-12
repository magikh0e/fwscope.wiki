# Troubleshooting

## "No firewall, WAF or IDS log lines found"

fwscope skips lines it doesn't recognise, so a file with nothing it knows gives you this message. Usually that means one of these:

- **Logging isn't on.** Windows Firewall, firewalld and OpenWrt zones don't log until you turn it on, and ModSecurity only writes an audit log when `SecAuditEngine` is on. The start screen's tab for your format says how to turn each one on, and so does [[Log Formats]].
- **It's the wrong file.** On Ubuntu, UFW writes to `ufw.log`, `kern.log` and `syslog`, but a system without rsyslog usually has it only in the journal. Use `journalctl -k -g 'UFW ' -o short-iso > ufw.log`.
- **UFW is logging at `low` and nothing was blocked**, or the log rotated. Check the `.1` and `.gz` copies too.
- **The lines aren't from the kernel.** Without `kernel:` in the line (or a `dmesg -T` timestamp in front), a line with a program tag like `sshd[123]:` isn't read as a packet log.
- **The file is a format fwscope doesn't read yet.** Open a [discussion](https://github.com/magikh0e/fwscope/discussions) with a couple of sample lines (documentation addresses, please).

## Times are off by hours

Some logs carry no timezone: classic syslog, `dmesg -T`, Windows Firewall, ModSecurity v3 JSON and error-log lines, and any timestamp with a date but no offset (`2026-11-07 10:00:00`). Set **Logs without a timezone are in**, under the header, to the zone the *logging machine* was in, then load the files again. The setting only applies to files you load after changing it. The dashboard always shows times in your browser's zone.

## Events land in the wrong year

Classic syslog lines have no year. fwscope takes it from the file's modified date, and treats lines dated after that as the year before, so a log that spans New Year is fine. It only goes wrong when the modified date was reset long after the log was written, about a year or more (some zip tools, or `cp` without `-p`, do that). Copy with `scp -p` or `cp -p`, or use `journalctl -o short-iso`, which carries the full date.

## Counts look doubled

They shouldn't. Duplicates are matched on the event's time (to the second) and its packet details, so the same UFW lines from `ufw.log`, `kern.log`, `syslog` or a journal export are skipped, and each load tells you how many. If counts still double, the two copies were probably read with different times: check **Logs without a timezone are in**. The same OPNsense events loaded as both log text and Live View JSON also count twice. Remove one copy in the **Loaded files** card.

## Lots of F2B REPEAT

**F2B REPEAT** is fail2ban's `already banned` warning: the address came back while it was banned, so the ban isn't keeping it out. The usual causes are:

- **The jail's port doesn't match the service.** If sshd listens on a non-default port and the jail still says `port = ssh`, the ban blocks port 22 while the attacker keeps hitting the real one. This bit me: a `port = ssh` line in my `jail.local` overrode the right port set in `jail.d/`. Compare the port in `jail.local` (and `jail.d/`) with the one sshd really uses, and look at the port in the ban rule with `sudo nft list ruleset` or `sudo iptables -S`.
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
| The helper page's pull ends with **Nothing collected** and an `ssh: Permission denied` or `Host key verification failed` line | The page can't answer SSH prompts, so it fails straight away. Connect once with `ssh` in a terminal to accept the host key, and use key login |
| `Permission denied (publickey)` | Pick the right key with `-i` (or the **SSH key file** field). PuTTY `.ppk` keys need exporting to OpenSSH format with PuTTYgen first |
| Some files are missing | Root-only logs need `--sudo` on servers, or `sudo` / an administrator prompt for `local` |
| "N file(s), but something is missing or incomplete", or exit code 2 | A transfer was cut short, or a cloud tool couldn't fetch a day. The notes at the end of the output name the file or day. Run the pull again |
| "this tab has lost its key" | The helper page's tab no longer holds its key (a new tab, or cleared site data). Open the address the terminal printed again |
| `azure` or `aws` failed to start on Windows | Fixed in fwscope-pull 1.1.0: download the script again from the latest release |
| **Open in fwscope** isn't offered | fwscope's `index.html` wasn't found beside the script, next to the `scripts` folder, or in the folder you ran it from. Pass `--fwscope PATH`, or drop the output folder on fwscope |

Still stuck? Ask in [Discussions](https://github.com/magikh0e/fwscope/discussions), or file an [issue](https://github.com/magikh0e/fwscope/issues).
