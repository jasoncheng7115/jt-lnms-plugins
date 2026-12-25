English | [繁體中文](README_zh-TW.md)

# check_lnms_proc v1.0

Checks that programs are running on a monitored device. It reads the process list over SNMP with LibreNMS's own `lnms snmp:walk` command, so it uses the SNMP settings LibreNMS already has: no credentials to configure, nothing to install on the host.

Use it for programs without a network port to test: log forwarders, queue workers, agents, local resolvers.

Install it on the LibreNMS server as `/usr/lib/nagios/plugins/check_lnms_proc`. LibreNMS shows the Check Type as `lnms_proc`.

## Requirements

Python 3.6 or later, standard library only, and a LibreNMS version that has the `lnms snmp:walk` command. Tested with LibreNMS 26.12 and net-snmp on Linux.

The device must allow `HOST-RESOURCES-MIB::hrSWRun` in its SNMP view. Test it on the LibreNMS server:

```bash
sudo -u librenms /opt/librenms/lnms snmp:walk 192.0.2.40 HOST-RESOURCES-MIB::hrSWRunName
```

## Parameters

| Parameter | Default | Description |
|---|---|---|
| `-H` | — | Device. LibreNMS adds it |
| `-d`, `--device` | the `-H` value | LibreNMS device ID or host name, when the service uses another Remote Host |
| `-p`, `--process NAME` | — | Program name, exact; repeat for more |
| `-a`, `--args TEXT` | — | Text in the path or arguments, for example a Python script; repeat for more |
| `--min N` | 1 | CRITICAL with fewer processes |
| `--max N` | — | WARNING with more processes |
| `--librenms` | `/opt/librenms` | LibreNMS directory |
| `-t`, `--timeout` | 45 | Timeout in seconds |
| `--lang` | `en` | Message language: `en` or `zh-tw` |

At least one `-p` or `-a` is required. `--min` and `--max` apply to each of them. SNMP problems are UNKNOWN.

## LibreNMS setup

Check Type `lnms_proc`:

```text
-p vector
-p nginx -p postgres -p redis-server
-a /opt/example/worker.py --min 2
```

## Sample output

```text
OK - running: postgres (17), /usr/bin/odoo (6) | postgres=17;;;0 odoo=6;;;0
CRITICAL - not running: unbound; running: vector (1) | unbound=0;;;0 vector=1;;;0
UNKNOWN - SNMP failed: no response from the device
```

## Perfdata

One number of processes for each `-p`, then for each `-a`, in the order given. If you change that list later, create a new service: LibreNMS stores the values by position.

## Known issues

- A running program is not proof that it works. Test the service itself where you can
- Linux cuts process names to 15 characters; the plugin does the same with longer `-p` names
- On a hypervisor that runs containers, the list includes the programs inside them
- Arguments can contain passwords: the plugin searches them but never shows them. Do not put a secret in `-a`

## Version history

- v1.0 (2026-12-25): first release

## Author

- Jason Cheng (Jason Tools)
- jason@jason.tools
- Blog: https://blog.jason.tools
- GitHub: https://github.com/jasoncheng7115

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later). See [LICENSE](../LICENSE).
