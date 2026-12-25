English | [繁體中文](README_zh-TW.md)

# check_zimbra v1.0

Checks all Zimbra services with one request to the Zimbra admin API. No agent on the Zimbra server is needed. Apart from logging in, it only reads.

It replaces one process check per service through the NCPA agent.

Install it on the LibreNMS server as `/usr/lib/nagios/plugins/check_zimbra`. LibreNMS shows the Check Type as `zimbra`.

## Requirements

Python 3.6 or later, standard library only. Tested with one Zimbra 10.1 Network Edition server; installations with several servers were tested with simulated answers only.

The LibreNMS server must reach the admin port (7071), and the Zimbra `logger` service must be enabled: Zimbra's cron collects the status every 2 minutes and the logger stores it.

Create an account that can read the service status and nothing else. Run this as the `zimbra` user on the Zimbra server; `zmprov` without arguments opens a prompt, so the password does not appear in the process list:

```text
$ zmprov -l
prov> ca monitoring@example.com your-password zimbraIsDelegatedAdminAccount TRUE zimbraHideInGal TRUE
prov> grr server mail.example.com usr monitoring@example.com getServiceStatus
prov> exit
```

Repeat `grr` for each Zimbra server. This shows the rights of the account:

```bash
zmprov ger server mail.example.com monitoring@example.com
```

The credentials go in a file that other users cannot read; the plugin refuses it otherwise:

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/zimbra.ini
sudo editor /etc/librenms-checks/zimbra.ini
```

```ini
[default]
user = monitoring@example.com
password = your-password

# Settings for one host (the -H value) override [default]
[192.0.2.30]
ca = /etc/librenms-checks/zimbra-ca.pem
```

| Setting | Description |
|---|---|
| `user`, `password` | Required |
| `ca` | CA certificate, when the Zimbra certificate is not signed by a public CA |
| `insecure` | `yes` turns off certificate verification. Prefer `ca` |
| `port` | Admin port, default 7071 |

The certificate must contain the name in `-H`. If it does not contain the device address, enter the host name as the Remote Host of the LibreNMS service.

The login token is kept in `/var/tmp/check_zimbra`, readable only by the user that runs the check, and used again until it is close to expiring.

## States

| State | When |
|---|---|
| CRITICAL | An enabled service is not running, a service named with `--service` is not enabled, or the admin API does not answer |
| WARNING | The status is older than `--max-age` minutes |
| UNKNOWN | Login, permission, certificate or credentials file problem |

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-H` | — | Zimbra host. LibreNMS adds it |
| `--server NAME` | all | Only this Zimbra server, by its name in Zimbra |
| `--service NAME` | — | A service that must be enabled; repeat for more |
| `--ignore-service NAME` | — | Leave a service out; repeat for more |
| `--max-age MIN` | 15 | WARNING when the status is older |
| `-P`, `--port` | 7071 | Admin port |
| `-f`, `--config` | `/etc/librenms-checks/zimbra.ini` | Credentials file |
| `-k`, `--insecure` | — | Do not verify the certificate |
| `-t`, `--timeout` | 20 | Timeout in seconds per request |
| `--lang` | `en` | Message language: `en` or `zh-tw` |

## LibreNMS setup

Check Type `zimbra`. No parameters are needed; one service covers everything. Options, if you want them:

```text
--service antivirus --ignore-service stats
```

## Sample output

```text
OK - 18 services running: amavis, antispam, convertd, dnscache, ldap, license-daemon, logger, mailbox, memcached, mta, opendkim, proxy, service, stats, zimbra, zimbraAdmin, zimlet, zmconfigd | running=18;;;0 stopped=0;;1;0 age_min=1.3;15;;0
CRITICAL - not running: antivirus (not enabled); 18 services running: amavis, antispam, convertd, dnscache, ldap, license-daemon, logger, mailbox, memcached, mta, opendkim, proxy, service, stats, zimbra, zimbraAdmin, zimlet, zmconfigd | running=18;;;0 stopped=1;;1;0 age_min=1.4;15;;0
```

## Perfdata

`running`, `stopped`, `age_min`. Names and order are fixed and do not depend on `--lang`.

## Known issues

- Zimbra refreshes the status every 2 minutes, so a stopped service shows up with that delay
- MySQL/MariaDB is not a separate entry; Zimbra counts it as part of `mailbox`
- The admin API runs inside `mailbox`. When that is down, the check is CRITICAL but cannot list the other services
- The mail queue is not checked: the right it needs also allows changing the queue

## Version history

- v1.0 (2026-12-25): first release

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](../LICENSE).
