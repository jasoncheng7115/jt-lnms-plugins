English | [繁體中文](README_zh-TW.md)

# check_pve v1.1

Checks Proxmox VE nodes and clusters through the PVE API: IO wait, CPU, memory, storage usage, disk SMART health, node services, cluster quorum, ZFS pool health and Ceph health. It only reads; it changes nothing on PVE.

- **Consecutive checks**: `--consecutive 3` reports WARNING or CRITICAL only after three checks in a row exceed the threshold. Until then the check stays OK and says how many it has seen (`1/3`, `2/3`). The measured value is always written to the perfdata, so the graph still shows every spike
- **Short service parameters**: the API host defaults to the address LibreNMS passes with `-H`, the node is found from the API, and the credentials are kept in a file, so a service needs only the mode and its thresholds
- **Drop-in for the older check_pve.py**: its parameters (`-e`, `-u`, `-p`, `-k`, `-n`, `--name`, `--ignore-service`, `--ignore-disk`, `-w`, `-c`) still work, so services can be moved one at a time
- One line of output and no `|` in messages, so long lists (failed disks, stopped services) do not spill into the LibreNMS perfdata

Install it on the LibreNMS server as `/usr/lib/nagios/plugins/check_pve`. LibreNMS shows the Check Type as `pve`.

## Requirements

Python 3.6 or later, standard library only.

A PVE user with read access, for example a user `monitoring@pve` with the **PVEAuditor** role on `/`. An API token is recommended over a password:

```bash
pveum user add monitoring@pve
pveum acl modify / --users monitoring@pve --roles PVEAuditor
pveum user token add monitoring@pve librenms --privsep 0
```

The credentials go in a file, never in the service parameters: LibreNMS stores the parameters in its database, shows them in the web UI and passes them on the command line, where every local user can see them in the process list. The plugin refuses a credentials file that is readable by its group or by other users:

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/pve.ini
sudo editor /etc/librenms-checks/pve.ini
```

```ini
[default]
# API token (recommended): user@realm!tokenid=secret
token = monitoring@pve!librenms=your-token-secret
# or a user and password
# user = monitoring@pve
# password = your-password
# the default PVE certificate is self-signed
insecure = yes

# Settings for one host override [default]
[192.0.2.20]
port = 8007
```

Files searched in order: `/etc/librenms-checks/pve.ini`, `/etc/librenms/pve.ini`, `~/.pve.ini`, or the one given with `-f`.

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-m`, `--mode` | — | Required. `io_wait`, `cpu`, `memory`, `storage`, `disk-health`, `services`, `cluster`, `zfs-health`, `ceph-health` |
| `-H` | — | PVE host. LibreNMS adds it; used as the API host |
| `-e`, `--api-endpoint` | `-H` | API host or URL, when it is not the device address |
| `-P`, `--api-port` | 8006 | API port |
| `-n`, `--node` | found from the API | Node name. The node that answers the API is the one checked |
| `--name` | — | Storage name for `storage` (required); ZFS pool for `zfs-health` (all pools when left out) |
| `-w` / `-c` | — | Warning / critical threshold in percent for `io_wait`, `cpu`, `memory`, `storage`; alerts when the value is above it |
| `--consecutive N` | 1 | Report WARNING / CRITICAL only after N checks in a row |
| `--max-gap SEC` | 900 | Start counting again when the previous check is older than this (a check that stopped running for a while does not count) |
| `--state-dir` | `/var/tmp/check_pve` | Where the counts for `--consecutive` are kept |
| `--ignore-service NAME` | — | Leave a service out of `services`; repeat for more |
| `--ignore-disk DEV` | — | Leave a disk out of `disk-health`, for example `sdc`; repeat for more |
| `--unknown-health-state` | `warning` | State when a disk's SMART health is UNKNOWN (often disks behind a RAID controller or USB): `ok`, `warning`, `critical` |
| `--failed-health-state` | `warning` | State when a disk failed the SMART test: `warning` or `critical` |
| `-f`, `--config` | see above | Credentials file |
| `-k`, `--insecure` | — | Do not verify the TLS certificate (same as `insecure = yes`) |
| `-t`, `--timeout` | 15 | Timeout in seconds per API call |
| `--lang` | `en` | Message language: `en` or `zh-tw` |

## What each mode checks

| Mode | OK | WARNING / CRITICAL |
|---|---|---|
| `io_wait` | IO wait of the node | above `-w` / `-c` |
| `cpu` | CPU usage of the node | above `-w` / `-c` |
| `memory` | Memory usage of the node | above `-w` / `-c` |
| `storage` | Usage of the storage given with `--name` | above `-w` / `-c`; CRITICAL when the storage does not exist or is not active |
| `disk-health` | SMART health of every disk | see `--unknown-health-state`, `--failed-health-state` |
| `services` | Every enabled PVE service is running | CRITICAL when one is not running or is failed. corosync is skipped on a node that is not in a cluster |
| `cluster` | Quorum and nodes online | WARNING when a node is offline; CRITICAL without quorum |
| `zfs-health` | Every ZFS pool is ONLINE | CRITICAL otherwise, or when the pool given with `--name` is missing |
| `ceph-health` | Ceph `HEALTH_OK` | WARNING for `HEALTH_WARN`, CRITICAL for `HEALTH_ERR`, with the Ceph health checks in the message |

## How `--consecutive` works

The plugin keeps a small count per host, node, mode, name and thresholds in `--state-dir`. A check above the threshold adds one; an OK check sets it back to zero. While the count is below N the plugin returns OK:

```text
OK - Node pve1: IO wait 12.54% (CRITICAL 1 of 3 in a row, held as OK until 3) | 'wait'=12.54%;5;10;0;100
OK - Node pve1: IO wait 14.10% (CRITICAL 2 of 3 in a row, held as OK until 3) | 'wait'=14.1%;5;10;0;100
CRITICAL - Node pve1: IO wait 13.02% | 'wait'=13.02%;5;10;0;100
```

UNKNOWN (API not reachable, login failed) is reported at once and leaves the count alone.

LibreNMS checks services every 5 minutes, so `--consecutive 3` holds a problem back for about 10 minutes. A delay on the LibreNMS alert rule comes on top of that: with a rule delay of 6 minutes the service must stay CRITICAL for one more check before a notification is sent.

## LibreNMS setup

Add the service to the PVE node's device and set Check Type to `pve`:

```text
-m io_wait -w 5 -c 10 --consecutive 3
-m storage --name ceph1 -w 65 -c 70
-m disk-health
-m services
-m cluster
-m zfs-health
-m ceph-health
```

`cluster` and `ceph-health` report on the whole cluster, so one node is enough for them.

## Output format

One line: the status, the node, the reading, then `| ` and the perfdata. Perfdata names are fixed and do not depend on `--lang`:

| Mode | Perfdata |
|---|---|
| `io_wait` | `wait` (%) |
| `cpu` | `cpu` (%) |
| `memory` | `memory` (%), `memory_used` (B) |
| `storage` | `usage` (%), `used` (MB) |
| `disk-health` | `wearout_<device>` (%) for SSDs that report it |
| `services` | `services_down` |
| `cluster` | `nodes_total`, `nodes_online` |
| `zfs-health` | `frag_<pool>` (%) |
| `ceph-health` | `osd_up`, `osd_in` |

## Moving from check_pve.py

The older plugin's service parameters work as they are; change only the Check Type from `pve.py` to `pve`. Then shorten them at your own pace: put the credentials in the file and drop `-e`, `-u`, `-p`, `-k` and `-n`.

Differences from check_pve.py:

- Ceph `HEALTH_ERR` is CRITICAL (check_pve.py reported it as UNKNOWN)
- `services` reports an enabled service that has stopped (check_pve.py only reported a service that was active but not running, which practically never happens)
- Lists of failed disks or services are kept on one line, so LibreNMS does not read them as perfdata
- Modes not carried over: `vm`, `replication`, `updates`, `subscription`, `version`, `zfs-fragmentation`

## Known issues

- `io_wait` and `cpu` are the values PVE shows at the moment of the check, not an average over the poll interval. Use `--consecutive` to ignore a single spike
- The count for `--consecutive` is kept per service; two services with the same host, mode, name and thresholds share one count

## Version history

- v1.1 (2026-12-25): messages are in English by default (was Traditional Chinese). Add `--lang zh-tw` to keep Chinese messages
- v1.0 (2026-12-21): first release. Rewrite of check_pve.py with `--consecutive`, credentials file, node found from the API, Traditional Chinese messages

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](../LICENSE).
