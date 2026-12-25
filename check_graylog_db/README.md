English | [繁體中文](README_zh-TW.md)

# check_graylog_db v1.0

Checks the search database behind Graylog: a self-managed OpenSearch cluster, or the Graylog Data Node. It looks at what actually stops Graylog from storing logs: cluster state, disk space per node, write-blocked indices, the shard limit, JVM heap, and rejected requests. It only sends GET requests and changes nothing.

- **Two ways to connect**: directly to OpenSearch or the Data Node (`--via opensearch`, port 9200), or through the Graylog API (`--via graylog`, port 9000)
- **API token, user and password, or client certificate**, read from a file only and never from the command line. The plugin does not send credentials over plain HTTP unless you allow it, and does not follow redirects
- **Per node, not the average**: the disk and heap checks report the worst node. A cluster-wide average hides the one node that is about to fill up
- **Disk thresholds come from the cluster**: without `-w` / `-c` the plugin uses the cluster's own disk watermarks
- **Ordinary write blocks are ignored**: Graylog blocks writes on rotated indices. Only the indices Graylog writes to now, and blocks caused by a full disk, are reported

Install it on the LibreNMS server as `/usr/lib/nagios/plugins/check_graylog_db`. LibreNMS shows the Check Type as `graylog_db`.

## Requirements

Python 3.6 or later, standard library only. Tested with OpenSearch 2.19 and with Graylog 7.2 and its Data Node.

## Which connection to use

| Your setup | Use | Credentials |
|---|---|---|
| Self-managed OpenSearch | `--via opensearch` | User and password, bearer token, client certificate, or none if OpenSearch has no security |
| Graylog Data Node | `--via graylog` | Graylog API token (recommended), or user and password |
| Data Node, directly on port 9200 | `--via opensearch` | Client certificate issued by Graylog |

For a Data Node, `--via graylog` is the better choice. A direct connection needs a client certificate; in our test the `readall` role was refused every request this plugin makes, and `all_access` worked, which is far more than a monitoring account should have.

With a self-managed OpenSearch, `--via graylog` supports only the `health` mode, because Graylog passes other requests on to Data Nodes only.

### Graylog account

The built-in **Reader** role is enough for `health` and `datanodes`. The other modes need the permission `datanode:opensearchproxy`. Create a role for it as an administrator, then a user with the roles Reader and this one, and a token for that user:

```bash
curl -u admin -H 'X-Requested-By: cli' -H 'Content-Type: application/json' \
  https://graylog.example.com:9000/api/roles -d '{
    "name": "Monitoring DB", "description": "check_graylog_db",
    "permissions": ["indexercluster:read", "datanode:read", "datanode:opensearchproxy"]}'
```

`datanode:opensearchproxy` is not limited to reading: Graylog passes on whatever requests its allowlist permits. Keep the token as safe as a password.

### Credentials file

Default `/etc/librenms-checks/graylog_db.ini`, or the file given with `-f`. The plugin refuses a file that other users can read. No file is needed for an OpenSearch without security.

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/graylog_db.ini
sudo editor /etc/librenms-checks/graylog_db.ini
```

```ini
[default]
# API token (Graylog), or bearer token (OpenSearch)
token = your-token
# or a user and password
# user = monitoring
# password = your-password

# Settings for one host (the -H value) override [default]
[192.0.2.20]
ca = /etc/librenms-checks/opensearch-ca.pem
cert = /etc/librenms-checks/monitoring.crt
key = /etc/librenms-checks/monitoring.key
```

| Setting | Description |
|---|---|
| `token` | Used before `user` / `password` when both are set |
| `user`, `password` | HTTP basic authentication |
| `cert`, `key` | Client certificate and unencrypted private key (PEM) |
| `ca` | CA certificate that signed the server's certificate |
| `check_hostname` | `no` when the certificate does not contain the address in `-H`; the CA is still verified |
| `insecure` | `yes` turns off certificate verification. Prefer `ca` |
| `scheme`, `port` | `http` or `https` (default); port |
| `allow_plaintext` | `yes` allows sending credentials over plain HTTP. Anyone on the network path can read them |
| `datanode` | Data Node host name to ask with `--via graylog`; default `any` |

## Modes

| Mode | Checks | WARNING / CRITICAL |
|---|---|---|
| `health` | Cluster status, nodes, shards | yellow / red; fewer nodes than `--nodes` is CRITICAL |
| `disk` | Fullest node | The cluster's low / high watermark (85 / 90 %) |
| `memory` | JVM heap of the busiest node | 85 / 95 % |
| `cpu` | CPU of the busiest node | 90 / 98 % |
| `queue` | Longest write and search queue; requests rejected since the last check | 100 / 500 waiting; any rejection is WARNING |
| `writable` | Indices Graylog writes to now (`*_deflector` aliases), disk flood-stage blocks, cluster-wide blocks | CRITICAL when anything is blocked or no write index exists |
| `shards` | Shards compared with `cluster.max_shards_per_node` x data nodes | 80 / 90 %. At the limit Graylog cannot create new indices |
| `datanodes` | State, version and certificate of each Data Node (`--via graylog` only) | CRITICAL when one is not available; certificate 14 / 3 days |

A database that cannot be reached is CRITICAL. Login, permission, certificate and configuration problems are UNKNOWN.

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-H` | — | Host. LibreNMS adds it |
| `-m`, `--mode` | — | Required, see above |
| `--via` | `opensearch` | `opensearch` or `graylog` |
| `-P`, `--port` | 9200 / 9000 | Port |
| `--http` | — | Plain HTTP instead of HTTPS |
| `-k`, `--insecure` | — | Do not verify the certificate |
| `-f`, `--config` | see above | Credentials file |
| `-w` / `-c` | see above | Warning / critical threshold |
| `--node` | all | Only this node, by its OpenSearch node name (`disk`, `memory`, `cpu`, `queue`). CRITICAL when it is not in the cluster |
| `--nodes` | — | Expected number of nodes (`health` with `--via opensearch`, `datanodes`) |
| `--consecutive N` | 1 | Report WARNING / CRITICAL only after N checks in a row; useful for `memory` and `cpu`. Not for `queue` |
| `--max-gap SEC` | 900 | Forget the previous check when it is older than this |
| `-t`, `--timeout` | 15 | Timeout in seconds per request |
| `--lang` | `en` | Message language: `en` or `zh-tw` |

`queue` and `--consecutive` keep a small state file in `/var/tmp/check_graylog_db`.

## LibreNMS setup

Set Check Type to `graylog_db`. OpenSearch without security, two nodes:

```text
-m health --http --nodes 2
-m writable --http
-m shards --http
-m disk --http
-m memory --http --consecutive 3
-m cpu --http --consecutive 3
-m queue --http
```

Data Node through Graylog:

```text
-m health --via graylog
-m datanodes --via graylog --nodes 3
-m disk --via graylog
```

`health`, `writable`, `shards` and `datanodes` describe the whole cluster, so adding them to one device is enough. To show each node on its own device, add `--node <node name>` to the others.

## Sample output

```text
OK - cluster graylog is green, 2 nodes, 851 shards | active_shards=851;;;0 relocating=0;;;0 initializing=0;;;0 unassigned=0;;;0 nodes=2;;;0 pending_tasks=0;;;0
OK - fullest node os2: 75.4% used, 68 GB free (warning 85%, critical 90%); all: os1 49%, os2 75% | disk_max=75.38%;85.0;90.0;0;100 disk_total_used=62.41%;;;0;100 disk_free_min=67.6GB;;;0
CRITICAL - not writable: graylog_0: read-only, disk flood stage; 4 other indices are read-only because a disk is full | write_indices=3;;;0 blocked=2;;1;0
```

## Perfdata

Names and order are fixed and do not depend on `--lang`.

| Mode | Perfdata |
|---|---|
| `health` | `active_shards`, `relocating`, `initializing`, `unassigned`; with `--via opensearch` also `nodes`, `pending_tasks` |
| `disk` | `disk_max` (%), `disk_total_used` (%), `disk_free_min` (GB) |
| `memory` | `heap_max` (%), `heap_avg` (%) |
| `cpu` | `cpu_max` (%), `cpu_avg` (%) |
| `queue` | `queue_write`, `queue_search`, `rejected_write`, `rejected_search` |
| `writable` | `write_indices`, `blocked` |
| `shards` | `shards_used` (%), `shards` |
| `datanodes` | `datanodes`, `available`, `cert_days` |

## Known issues

- `memory` and `cpu` are the values at the moment of the check. JVM heap rises and falls with garbage collection, so use `--consecutive`
- Graylog lists only Data Nodes that still report in. A stopped node disappears from the list, so set `--nodes` to be told about it
- `disk` compares space the way the watermarks do (total minus available), so it can be slightly higher than `df`

## Version history

- v1.0 (2026-12-25): first release

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](../LICENSE).
