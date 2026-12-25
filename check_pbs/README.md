English | [繁體中文](README_zh-TW.md)

# check_pbs v1.0

Checks Proxmox Backup Server through its API: datastore space, age of the newest backup of every guest, failed verifications and failed tasks. It uses an API token and only reads.

Install it on the LibreNMS server as `/usr/lib/nagios/plugins/check_pbs`. LibreNMS shows the Check Type as `pbs`.

## Requirements

Python 3.6 or later, standard library only. Tested with Proxmox Backup Server 4.2.

Create a user and an API token that can only read. Both need the role, because a token never has more rights than its user. On the backup server:

```bash
proxmox-backup-manager user create monitoring@pbs
proxmox-backup-manager user generate-token monitoring@pbs librenms
proxmox-backup-manager acl update / Audit --auth-id 'monitoring@pbs'
proxmox-backup-manager acl update / Audit --auth-id 'monitoring@pbs!librenms'
```

The token secret is shown only once. The credentials go in a file that other users cannot read; the plugin refuses it otherwise:

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/pbs.ini
sudo editor /etc/librenms-checks/pbs.ini
```

```ini
[default]
token_id = monitoring@pbs!librenms
token_secret = your-token-secret

# Settings for one host (the -H value) override [default]
[192.0.2.50]
ca = /etc/librenms-checks/pbs-ca.pem
```

| Setting | Description |
|---|---|
| `token_id`, `token_secret` | Required |
| `ca` | CA certificate, when the server certificate is not signed by a public CA |
| `insecure` | `yes` turns off certificate verification. Prefer `ca` |
| `port` | API port, default 8007 |

The certificate must contain the name in `-H`. If it does not contain the device address, enter the host name as the Remote Host of the LibreNMS service.

## Modes

| Mode | Checks | WARNING / CRITICAL |
|---|---|---|
| `datastore` | Space used on each datastore | 80 / 90 %; CRITICAL when a datastore cannot be read |
| `backup` | Age of the newest backup of every guest and host, in all namespaces | 26 / 50 hours; CRITICAL when a `--group` has no backup |
| `verify` | Backups whose last verification failed | CRITICAL for any |
| `tasks` | Failed tasks of the last 24 hours: backup, garbage collection, prune, sync, verify | 1 / 10 tasks |

Thresholds apply from the given value on. A server that cannot be reached is CRITICAL; login, permission and certificate problems are UNKNOWN. A token without enough rights is UNKNOWN too, although the PBS API itself would just return less data.

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-H` | — | Backup server. LibreNMS adds it |
| `-m`, `--mode` | — | Required, see above |
| `-w` / `-c` | see above | Warning / critical threshold |
| `--name DATASTORE` | all | Only this datastore; repeat for more |
| `--group TYPE/ID` | — | `backup`: must have a backup, for example `vm/100`; repeat for more |
| `--ignore PATTERN` | — | Leave out a group (`vm/100`, `ct/9*`) or, for `tasks`, a task type (`verify*`); repeat for more |
| `--retired DAYS` | off | `backup`: leave out groups without a backup for this many days, such as deleted guests. The message still counts them |
| `--hours` | 24 | `tasks`: period |
| `-P`, `--port` | 8007 | API port |
| `-f`, `--config` | `/etc/librenms-checks/pbs.ini` | Credentials file |
| `-k`, `--insecure` | — | Do not verify the certificate |
| `-t`, `--timeout` | 20 | Timeout in seconds per request |
| `--lang` | `en` | Message language: `en` or `zh-tw` |

## LibreNMS setup

Check Type `pbs`:

```text
-m datastore -w 85 -c 92
-m backup --retired 30
-m verify
-m tasks
```

## Sample output

```text
OK - store1 78.4% used, 84.6 GiB free | usage=78.38%;80;90;0;100 unreadable=0;;1;0
CRITICAL - no recent backup: store1/vm/101 (73 hours); 2 of 3 have a recent backup | groups=3;;;0 late=1;;;0 oldest_hours=73.2;26;50;0
WARNING - 1 tasks failed in 24 hours: verify store1: verification failed - please check the log for details | failed=1;1;10;0 warnings=0;;;0
```

## Perfdata

Names and order are fixed and do not depend on `--lang`.

| Mode | Perfdata |
|---|---|
| `datastore` | `usage` (the fullest datastore), `unreadable` |
| `backup` | `groups`, `late`, `oldest_hours` |
| `verify` | `snapshots`, `failed`, `unverified` |
| `tasks` | `failed`, `warnings` |

## Known issues

- `backup` knows only guests that were backed up at least once. Use `--group` for guests that must have a backup
- `--retired` also hides a guest whose backup has been failing for that long. Name important guests with `--group`: those are never left out
- Used space counts what is not available, so it includes blocks the file system reserves

## Version history

- v1.0 (2026-12-25): first release

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](../LICENSE).
