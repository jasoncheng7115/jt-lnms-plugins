English | [繁體中文](README_zh-TW.md)

# check_pmg v1.0

Checks Proxmox Mail Gateway through its own API: services, mail queue, virus signatures, cluster, certificates and mail counts. No agent on the PMG is needed. Apart from logging in, it only reads.

It replaces a service check through the NCPA agent, and [check_pmg_queue](../check_pmg_queue/), which takes the password on the command line and does not verify the certificate.

Install it on the LibreNMS server as `/usr/lib/nagios/plugins/check_pmg`. LibreNMS shows the Check Type as `pmg`.

## Requirements

Python 3.6 or later, standard library only. Tested with Proxmox Mail Gateway 9.1; `cluster` with several nodes was tested with simulated answers only.

Create a user in the PMG web interface under Configuration → User Management, realm `pmg`, role **Auditor**. That role can only read. PMG has no API tokens, so the plugin logs in with the password on every check.

The credentials go in a file that other users cannot read; the plugin refuses it otherwise:

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/pmg.ini
sudo editor /etc/librenms-checks/pmg.ini
```

```ini
[default]
user = monitoring@pmg
password = your-password

# Settings for one host (the -H value) override [default]
[192.0.2.20]
ca = /etc/librenms-checks/pmg-ca.pem
```

| Setting | Description |
|---|---|
| `user`, `password` | Required. Without a realm, `@pmg` is added |
| `ca` | CA certificate, when the PMG certificate is not signed by a public CA |
| `insecure` | `yes` turns off certificate verification. Prefer `ca` |
| `port` | API port, default 8006 |

The certificate must contain the name in `-H`. If it does not contain the device address, enter the host name as the Remote Host of the LibreNMS service.

## Modes

| Mode | Checks | WARNING / CRITICAL |
|---|---|---|
| `services` | postfix, pmg-smtp-filter, pmgpolicy, pmgdaemon, pmgproxy, pmgmirror, pmgtunnel, clamav-daemon, clamav-freshclam, postgres, rsyslog and ssh are running | CRITICAL when one is not running. Any other service or timer that failed is WARNING |
| `queue` | Messages in a Postfix queue (`-q`, default `deferred`), with the recipient domains that have the most | 20 / 100 messages |
| `virusdb` | Age of the ClamAV daily signatures | 3 / 7 days; CRITICAL when there are none |
| `cluster` | Every node answers, databases are in sync | A node not in sync for 3 minutes is WARNING; one that does not answer is CRITICAL |
| `certificate` | API and SMTP certificates | 20 / 6 days left |
| `mail` | Last hour: received, sent, spam, viruses, average processing time | None unless `-w` / `-c` give seconds of processing time |

Thresholds apply from the given value on. A PMG that cannot be reached is CRITICAL; login, permission and certificate problems are UNKNOWN.

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-H` | — | PMG host. LibreNMS adds it |
| `-m`, `--mode` | — | Required, see above |
| `-w` / `-c` | see above | Warning / critical threshold |
| `-q`, `--queue` | `deferred` | `deferred`, `active`, `incoming`, `hold` |
| `--service NAME` | — | Another service that must be running, for example `fetchmail` or `chrony`; repeat for more |
| `--ignore-service NAME` | — | Leave a service out; repeat for more |
| `--nodes N` | — | `cluster`: CRITICAL with fewer nodes |
| `-n`, `--node` | the host itself | Ask about another node of the cluster |
| `-P`, `--port` | 8006 | API port |
| `-f`, `--config` | `/etc/librenms-checks/pmg.ini` | Credentials file |
| `-k`, `--insecure` | — | Do not verify the certificate |
| `-t`, `--timeout` | 20 | Timeout in seconds per request |
| `--lang` | `en` | Message language: `en` or `zh-tw` |

## LibreNMS setup

Check Type `pmg`:

```text
-m services
-m queue -w 10 -c 20
-m virusdb
-m mail
-m certificate
-m cluster --nodes 2
```

## Sample output

```text
OK - 12 services running: postfix, pmg-smtp-filter, pmgpolicy, pmgdaemon, pmgproxy, pmgmirror, pmgtunnel, clamav-daemon, clamav-freshclam, postgres, rsyslog, ssh | running=12;;;0 stopped=0;;1;0 failed=0;1;;0
CRITICAL - not running: postfix (dead); 11 services running: pmg-smtp-filter, pmgpolicy, pmgdaemon, pmgproxy, pmgmirror, pmgtunnel, clamav-daemon, clamav-freshclam, postgres, rsyslog, ssh | running=11;;;0 stopped=1;;1;0 failed=0;1;;0
WARNING - 20 messages in the deferred queue; most for: example.com 20 | queue=20;20;100;0
```

## Perfdata

Names and order are fixed and do not depend on `--lang`.

| Mode | Perfdata |
|---|---|
| `services` | `running`, `stopped`, `failed` |
| `queue` | `queue` |
| `virusdb` | `age_days`, `signatures` |
| `cluster` | `nodes`, `unreachable`, `not_synced` |
| `certificate` | `cert_days` |
| `mail` | `mail_in`, `mail_out`, `spam_in`, `virus_in`, `process_time` (s) |

## Known issues

- The PMG API reports a fixed list of services. Software you installed yourself, such as a local `unbound` resolver, is not on it
- A service that is not installed is skipped, unless you name it with `--service`

## Version history

- v1.0 (2026-12-25): first release

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](../LICENSE).
