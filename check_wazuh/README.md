English | [繁體中文](README_zh-TW.md)

# check_wazuh v1.0

Checks Wazuh through the manager API: agents that lost their connection, cluster nodes and manager daemons. Apart from logging in, it only reads.

Install it on the LibreNMS server as `/usr/lib/nagios/plugins/check_wazuh`. LibreNMS shows the Check Type as `wazuh`.

## Requirements

Python 3.6 or later, standard library only. Tested with a two-node Wazuh 4.14 cluster; disconnected agents were tested with simulated answers.

Create an API user that can only read agents and cluster status. In the Wazuh dashboard under Server management → Security:

1. Policy: actions `agent:read`, `cluster:read` and `cluster:status`; resources `agent:id:*`, `node:id:*` and `*:*:*`; effect allow
2. Role with that policy
3. User with that role

The credentials go in a file that other users cannot read; the plugin refuses it otherwise:

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/wazuh.ini
sudo editor /etc/librenms-checks/wazuh.ini
```

```ini
[default]
user = monitoring
password = your-password

# Settings for one host (the -H value) override [default]
[192.0.2.60]
ca = /etc/librenms-checks/wazuh-ca.pem
```

| Setting | Description |
|---|---|
| `user`, `password` | Required |
| `ca` | CA certificate, when the server certificate is not signed by a public CA |
| `insecure` | `yes` turns off certificate verification. Prefer `ca` |
| `port` | API port, default 55000 |

The certificate must contain the name in `-H`. If it does not contain the device address, enter the host name as the Remote Host of the LibreNMS service.

## Modes

| Mode | Checks | WARNING / CRITICAL |
|---|---|---|
| `agents` | Agents disconnected for at least `--hours` | 1 / 10 agents; CRITICAL when an `--agent` is not connected |
| `cluster` | Nodes in the cluster | CRITICAL with fewer than `--nodes`; WARNING when the versions differ |
| `services` | wazuh-analysisd, remoted, db, modulesd, monitord, authd, execd and apid run on every node, and clusterd in a cluster | CRITICAL when one is not running |

A manager that cannot be reached is CRITICAL; login, permission and certificate problems are UNKNOWN. A user without rights is UNKNOWN too, although the Wazuh API itself would report 0 agents.

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-H` | — | Wazuh manager (the master node). LibreNMS adds it |
| `-m`, `--mode` | — | Required, see above |
| `-w` / `-c` | 1 / 10 | `agents`: number of disconnected agents |
| `--hours` | 1 | `agents`: count an agent after it was disconnected this long |
| `--agent NAME` | — | `agents`: must be connected; repeat for more |
| `--ignore PATTERN` | — | `agents`: leave out, for example `nb-*`; repeat for more |
| `--nodes N` | — | `cluster`: expected number of nodes |
| `--service NAME` | — | `services`: another daemon that must run, for example `wazuh-maild`; repeat for more |
| `-P`, `--port` | 55000 | API port |
| `-f`, `--config` | `/etc/librenms-checks/wazuh.ini` | Credentials file |
| `-k`, `--insecure` | — | Do not verify the certificate |
| `-t`, `--timeout` | 20 | Timeout in seconds per request |
| `--lang` | `en` | Message language: `en` or `zh-tw` |

## LibreNMS setup

Check Type `wazuh`:

```text
-m agents --ignore "nb-*" --agent db1
-m cluster --nodes 2
-m services
```

## Sample output

```text
WARNING - 2 agents disconnected: web2 (30 hours), nb-01 (9 days); 45 agents connected | active=45;;;0 disconnected=2;1;10;0 never_connected=0;;;0 pending=0;;;0
CRITICAL - only 1 of 2 nodes connected; 1 nodes: node-a (master, 45 agents) | nodes=1;;;0
OK - 18 daemons running on 2 nodes | running=18;;;0 stopped=0;;1;0
```

## Perfdata

Names and order are fixed and do not depend on `--lang`.

| Mode | Perfdata |
|---|---|
| `agents` | `active`, `disconnected`, `never_connected`, `pending` |
| `cluster` | `nodes` |
| `services` | `running`, `stopped` |

## Known issues

- `services` checks only nodes that are connected. Use `cluster --nodes` to notice a missing node
- The indexer and the dashboard are not part of this API. Check them with `check_http`

## Version history

- v1.0 (2026-12-25): first release

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](../LICENSE).
