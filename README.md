# yunohost-admin-attack-blocklist
Community-driven IPv4 and IPv6 threat intelligence blocklist containing IP addresses observed and automatically blocked during suspicious or malicious access attempts against YunoHost administration interfaces.  The list is regularly updated based on security events collected from independently operated YunoHost systems.


## Files

| File | Content |
| --- | --- |
| `blocklist.txt` | One IPv4 or IPv6 address per line, nothing else |
| `blocklist-dates.csv` | The same addresses with the date each was last seen (`ip,last_seen`) |

Only valid, publicly routable addresses are listed. Entries are currently not removed automatically, so use `last_seen` if you want to skip older ones.

## Usage with CrowdSec

```bash
curl -fsSL https://raw.githubusercontent.com/feloxxx/yunohost-admin-attack-blocklist/main/blocklist.txt \
  | sudo cscli decisions import -i - --format values --duration 24h --reason yunohost-admin-attack-blocklist
```

This bans the listed addresses for 24 hours. Run it daily, for example with cron, to keep the bans up to date.
