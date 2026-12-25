English | [繁體中文](README_zh-TW.md)

# check_nextcloud v2.2

Monitors a Nextcloud server. One plugin; each service picks one aspect with `-C`:

| `-C` | What it checks | Alerts when |
|---|---|---|
| `status` | `status.php` (no login) | not installed, maintenance mode, database upgrade pending → CRITICAL |
| `updates` | core and app updates | a core update within the same major version, or an app update → WARNING, listing each app's new version; a new major version is only mentioned (`--major warning` makes it alert) |
| `storage` | free space of the data directory, users, files | free space ≤ `-w` / `-c` GB (default 50 / 20) |
| `shares` | shares, public links, public links without a password | links without a password ≥ `-w` / `-c` (no alert by default) |
| `users` | active users in 5 min / 1 h / 24 h / 7 days | graphs only |
| `php` | OPcache (enabled, memory and keys, forced restarts, hit rate, interned strings), APCu | OPcache disabled → CRITICAL; full, free memory < `--opcache-free-warn` (5%), keys > `--keys-warn` (95%), restarted for lack of either within `--restart-window` (24 h), hit rate < `--hit-warn` (95%), interned strings > `--strings-warn` (95%), APCu > `--apcu-warn` (95%) → WARNING |
| `system` | load and memory of the Nextcloud host; for LXC containers see below | 5-min load per CPU ≥ `-w` / `-c` (default 2 / 4); memory used ≥ `--mem-warn` / `--mem-crit` (90 / 95%) |
| `database` | database type, version, size | size ≥ `-w` / `-c` GB (no alert by default) |
| `setup` | the setup checks of Administration settings > Overview: background jobs (cron) last run, missing indices, security warnings, log errors ... | any error → CRITICAL, any warning → WARNING; cached for `--cache` minutes |

**No admin account is needed:**

| Check | Credentials |
|---|---|
| `status` | none |
| `setup` | an ordinary account delegated the overview settings, with `-a`, see [below](#the-account-for-setup). The serverinfo token does not work here: UNKNOWN when only a token is given |
| the others | a serverinfo token, with `--token-file` (an admin account also works, but is not recommended) |

Replaces BornToBeRoot's `check_nextcloud.py`, whose `apps` check crashes on Nextcloud 28+ (serverinfo omits the app list unless asked for it) and which cannot see maintenance mode, core updates, free space, OPcache or the setup checks.

Installed on the LibreNMS server as `/usr/lib/nagios/plugins/check_nextcloud`.

## Requirements

- Python 3, standard library only
- The Nextcloud serverinfo app (enabled by default)
- A serverinfo token
- For `setup`, an account dedicated to monitoring, not an admin

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-H` | — | Nextcloud host (LibreNMS passes it) |
| `-C` | — | What to check, see above |
| `-P` | 443 | Port |
| `--http` | — | Use http |
| `-k` | — | Do not verify the certificate |
| `-u` | — | User |
| `--token-file` | — | File with the serverinfo token, one line |
| `-a` | — | Auth file, one line `user:password` |
| `--password` | — | Password (shown in the LibreNMS UI and the process list; prefer `-a`) |
| `--nc-token` | — | The serverinfo token itself (shown in the LibreNMS UI and the process list; prefer `--token-file`) |
| `-t` | 30, `setup` 90 | Timeout in seconds |
| `-w` / `-c` | see above | Depends on the check |
| `--mem-warn` / `--mem-crit` | 90 / 95 | `system` memory used % |
| `--hit-warn` | 95 | `php` minimum OPcache hit rate |
| `--opcache-free-warn` | 5 | `php` minimum free OPcache memory % |
| `--keys-warn` | 95 | `php` maximum OPcache keys used % |
| `--restart-window` | 24 | `php` hours to keep warning after OPcache restarted for lack of memory or keys |
| `--strings-warn` / `--apcu-warn` | 95 / 95 | `php` maximum interned strings / APCu used % |
| `--wasted-warn` | no alert | `php` maximum OPcache wasted % |
| `--container` | — | `system`: Nextcloud runs in an LXC container, do not judge by load |
| `--pve-host` / `--pve-ctid` | — | `system`: read the CPU usage of this container ID from this PVE host; use both together |
| `--pve-config` | `/etc/librenms-checks/pve.ini` | PVE credentials file, shared with [check_pve](../check_pve/) |
| `--cpu-warn` / `--cpu-crit` | 90 / 98 | `system` container CPU used % |
| `--major` | `ok` | `updates` state for a new major version: `ok` or `warning` |
| `--extra-perf` | — | Output a few more perfdata fields, **for newly created services only**, see Design notes |
| `--ignore` | — | Comma separated. `updates`: apps to skip; `setup`: skip items whose name or class name contains these words |
| `--ignore-core` | — | `updates` ignores core updates (when staying on a major version on purpose) |
| `--cache` | 2, `setup` 60 | Minutes to cache the result, 0 to disable |
| `-l`, `--language` | `en` | Output language, `en` or `zh-tw` |

Password precedence: `--password`, the `-a` auth file, the `NEXTCLOUD_PASSWORD` environment variable. When both a token and an account are given, `setup` uses the account and the other checks use the token.

The plugin refuses credentials files that other users can read.

## Nextcloud in an LXC container

The load average seen inside a container is usually the **host's**; on PVE that is the default. When the host is busy with a backup, `system` alerts although the container is idle. serverinfo gives no hint that it runs in a container, so say so:

- `--container`: the load is shown and labelled as the host's but not evaluated; only memory is
- `--pve-host 192.0.2.20 --pve-ctid 101`: also evaluate the container's own CPU usage, read from the PVE API. The PVE user needs PVEAuditor; UNKNOWN when it cannot be read

## The account for `setup`

`setup` uses a dedicated account, not an admin. Delegate the administration of the overview page to its group (Nextcloud 30 or later):

```bash
occ() { sudo -u www-data php occ "$@"; }
occ group:add monitoring
occ user:add monitor
occ group:adduser monitoring monitor
occ admin-delegation:add 'OCA\Settings\Settings\Admin\Overview' monitoring
```

The account can open the overview page and run the setup and code integrity checks; it cannot manage users or open other administration pages. Use an app password. `occ admin-delegation:remove` takes the permission back.

## Install

```bash
# Nextcloud server: create the token and show it
sudo -u www-data php occ config:app:set serverinfo token --value "$(openssl rand -hex 32)"
sudo -u www-data php occ config:app:get serverinfo token

# LibreNMS server
install -o root -g root -m 0755 check_nextcloud /usr/lib/nagios/plugins/check_nextcloud
install -d -o root -g librenms -m 0750 /etc/librenms-checks
install -o librenms -g librenms -m 0600 /dev/null /etc/librenms-checks/nextcloud.token
install -o librenms -g librenms -m 0600 /dev/null /etc/librenms-checks/nextcloud.auth
editor /etc/librenms-checks/nextcloud.token   # paste the token
editor /etc/librenms-checks/nextcloud.auth    # one line user:app-password, only needed for setup
```

The cache lives in `/var/tmp/check_nextcloud/` (mode 700, created by the LibreNMS user).

## LibreNMS setup

Check Type `nextcloud`, one service per aspect:

```text
--token-file /etc/librenms-checks/nextcloud.token -C status -l en
--token-file /etc/librenms-checks/nextcloud.token -C updates -l en
--token-file /etc/librenms-checks/nextcloud.token -C storage -w 50 -c 20 -l en
--token-file /etc/librenms-checks/nextcloud.token -C shares -l en
--token-file /etc/librenms-checks/nextcloud.token -C users -l en
--token-file /etc/librenms-checks/nextcloud.token -C php -l en
--token-file /etc/librenms-checks/nextcloud.token -C system -w 2 -c 4 -l en
--token-file /etc/librenms-checks/nextcloud.token -C database -l en
-a /etc/librenms-checks/nextcloud.auth -C setup --cache 30 --ignore whiteboard,HighPerformanceBackend -l en
```

Add `-P 8443` when Nextcloud is not on port 443.

## Sample output

```text
NEXTCLOUD WARNING - Nextcloud 31.0.9.1 - core update to 31.0.10.1 available; 2 app updates available
calendar -> 5.5.6
mail -> 5.5.12
64 apps installed
| app_updates=2;1;;0 core_update=1;1;;0;1
```

```text
NEXTCLOUD OK - PHP 8.3.6 - OPcache hit 99.87% · used 30% · wasted 5.2%
APCu used 12% · hit 98.9%
memory_limit 1.0 GB · upload 10.0 GB
| opcache_hit=99.87%;95;;0;100 opcache_used=29.8%;;;0;100 opcache_wasted=5.22%;;;0;100 strings_used=63.9%;95;;0;100 apcu_used=11.7%;95;;0;100 apcu_hit=98.85%;;;0;100
```

An unreachable host and HTTP errors are CRITICAL; wrong or missing credentials and non-JSON responses are UNKNOWN.

## Design notes

- **Perfdata goes last**: LibreNMS joins all output and splits on the first `|`, so any `|` in the message (including text returned by Nextcloud) is replaced with `/`
- **Perfdata labels are fixed and at most 19 alphanumerics**: LibreNMS strips other characters, truncates to 19 and fixes the RRD's data sources on the first poll, so app names appear only in the message, never as labels
- **The existing perfdata fields and their order do not change**: LibreNMS writes values to the RRD by position, and a different number of fields cannot be written. The new fields (`core_major`, `opcache_keys`, `opcache_restarts`, `ct_cpu`) need `--extra-perf`, for newly created services only
- **Caching**: the serverinfo checks share one response, so a poll asks Nextcloud once; `setup` takes tens of seconds and is cached for 60 minutes by default
- **OPcache waste does not alert by default**: it only builds up until PHP restarts and does no harm while memory is free. PHP's `max_wasted_percentage` is not in serverinfo, so the plugin looks at free memory and at restarts that were actually forced
- **Redirects to another host are not followed**, so credentials are not sent elsewhere
- **No system proxy**: the plugin always connects to Nextcloud directly
- Moving from the old `check_nextcloud.py`: the perfdata labels differ, so create new services instead of changing the Check Type of the old ones

## Known issues

- Update information comes from Nextcloud's own update check, which offers one version at a time. While it offers a new major version, a patch release within the current one is not visible here
- The delegated account for `setup` was tested on Nextcloud 34.0.7; for 30 and 32 only the source was checked

## Changelog

- **v2.2** (2026/12/25): messages are in English by default (was Traditional Chinese). Add `-l zh-tw` to keep Chinese messages
- **v2.1** (2026/12/24): `setup` uses the endpoint that accepts delegated accounts. v2.0 claimed any ordinary account would do, which is wrong: it gets HTTP 403
- **v2.0** (2026/12/24):
  - no check needs an admin account; new `--token-file`
  - `system`: new `--container`, `--pve-host`, `--pve-ctid`
  - `php` no longer alerts on waste but on memory, keys and forced restarts; every threshold can be set
  - `updates`: a new major version does not alert by default
  - the serverinfo checks share a cache; `--cache` and `-t` work the same for every check
  - wrong credentials are UNKNOWN instead of CRITICAL; credentials files readable by other users are refused
- **v1.0** (2026/11/01)

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later), see [LICENSE](../LICENSE).
