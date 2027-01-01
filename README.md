<p align="center">
  <img src="assets/logo.jpg" alt="YunoHost Admin Attack Blocklist Logo" width="260">
</p>


# yunohost-admin-attack-blocklist
Automated IPv4 and IPv6 threat intelligence feed protecting YunoHost administration interfaces (typically exposed at [https://domain.topleveldomain/yunohost/admin/](https://domain.topleveldomain/yunohost/admin/)).
This blocklist aggregates IP addresses detected and banned during unauthorized scans, brute-force attacks, and malicious probing across independently operated YunoHost servers. The list is regularly updated from automated intrusion-prevention events and ready for integration with firewalls, Fail2Ban, or CrowdSec.


## Files

| File | Content |
| --- | --- |
| `blocklist.txt` | One IPv4 or IPv6 address per line, nothing else |
| `blocklist-dates.csv` | The same addresses with the date each was last seen (`ip,last_seen`) |
| `blocklist-history.csv` | Every address ever observed, including expired ones (`ip,count,first_seen,last_seen`) |

Only valid, publicly routable addresses are listed.

## Expiry

An address stays on the list for 90 days after it was last seen attacking. Each new attack updates its `last_seen` date and restarts the 90 days. After that it is removed from `blocklist.txt` and `blocklist-dates.csv` automatically, and it is added again only if a new attack is observed.

Expiry matters because IP addresses often change owners. The fail2ban script below unbans expired addresses on its next run. With the CrowdSec command below, a ban ends at the latest 24 hours after the last import that contained the address.

## History

`blocklist-history.csv` keeps addresses after they expire, so that repeat offenders can be recognized. `count` is the number of recorded detections across all reporting systems. Counting started at the end of December 2026, so earlier detections may be missing.

Do not use this file for blocking. Many of its addresses may have changed owners since they were last seen. Use `blocklist.txt` instead.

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
