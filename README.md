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

## Usage with fail2ban

The [`fail2ban`](fail2ban) directory contains a jail and a small sync script. The script bans new addresses on all TCP ports and unbans addresses that have left the list. It skips everything covered by `ignoreip`, and if the download fails, existing bans stay in place.

Run as root:

```bash
base=https://raw.githubusercontent.com/feloxxx/yunohost-admin-attack-blocklist/main/fail2ban
curl -fsSL "$base/yunohost-blocklist.local" -o /etc/fail2ban/jail.d/yunohost-blocklist.local
curl -fsSL "$base/yunohost-blocklist-fail2ban" -o /usr/local/sbin/yunohost-blocklist-fail2ban
chmod 755 /usr/local/sbin/yunohost-blocklist-fail2ban

fail2ban-client reload
yunohost-blocklist-fail2ban
ln -s /usr/local/sbin/yunohost-blocklist-fail2ban /etc/cron.daily/yunohost-blocklist-fail2ban
```

Show the banned addresses with `fail2ban-client status yunohost-blocklist`. fail2ban logs `No filter set for jail yunohost-blocklist` on start. This is expected, because the jail does not watch a log file.

To remove it again:

```bash
rm /etc/cron.daily/yunohost-blocklist-fail2ban /usr/local/sbin/yunohost-blocklist-fail2ban /etc/fail2ban/jail.d/yunohost-blocklist.local
fail2ban-client reload
```
