[English](README.md) | 繁體中文

# check_wazuh v1.0

透過 manager 的 API 檢查 Wazuh：斷線的 agent、叢集節點、manager 的服務。除了登入以外只讀取資料。

安裝在 LibreNMS 伺服器的 `/usr/lib/nagios/plugins/check_wazuh`，LibreNMS 顯示的 Check Type 是 `wazuh`。

## 需求

Python 3.6 以上，只用標準函式庫。已在雙節點的 Wazuh 4.14 叢集測試過；agent 斷線只用模擬的回應測試過。

請建立只能讀取 agent 和叢集狀態的 API 使用者。在 Wazuh Dashboard 的 Server management → Security：

1. Policy：action 為 `agent:read`、`cluster:read`、`cluster:status`；resource 為 `agent:id:*`、`node:id:*`、`*:*:*`；effect 為 allow
2. 建立 role，套用這個 policy
3. 建立 user，套用這個 role

認證資料放在其他使用者讀不到的檔案，否則外掛會拒絕使用：

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/wazuh.ini
sudo editor /etc/librenms-checks/wazuh.ini
```

```ini
[default]
user = monitoring
password = your-password

# 針對單一主機 (-H 的值) 的設定，會覆蓋 [default]
[192.0.2.60]
ca = /etc/librenms-checks/wazuh-ca.pem
```

| 設定 | 說明 |
|---|---|
| `user`、`password` | 必填 |
| `ca` | 伺服器憑證不是由公開 CA 簽發時，指定 CA 憑證 |
| `insecure` | `yes` 表示不驗證憑證。建議改用 `ca` |
| `port` | API 連接埠，預設 55000 |

憑證必須包含 `-H` 的名稱。憑證沒有包含設備位址時，請在 LibreNMS 服務的遠端主機填主機名稱。

## 模式

| 模式 | 檢查 | WARNING / CRITICAL |
|---|---|---|
| `agents` | 斷線達 `--hours` 小時的 agent | 1 / 10 台；`--agent` 指定的 agent 沒有連線為 CRITICAL |
| `cluster` | 叢集裡的節點 | 少於 `--nodes` 為 CRITICAL；版本不一致為 WARNING |
| `services` | 每個節點的 wazuh-analysisd、remoted、db、modulesd、monitord、authd、execd、apid 都在執行，有叢集時再加 clusterd | 有服務沒在執行為 CRITICAL |

連不到 manager 為 CRITICAL；登入、權限、憑證的問題為 UNKNOWN。使用者權限不足時，Wazuh API 會回報 0 台 agent 而不報錯，外掛會判為 UNKNOWN。

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-H` | — | Wazuh manager (master 節點)。LibreNMS 會自動加上 |
| `-m`、`--mode` | — | 必填，見上方 |
| `-w` / `-c` | 1 / 10 | `agents`：斷線的 agent 數 |
| `--hours` | 1 | `agents`：斷線超過這個時數才計算 |
| `--agent NAME` | — | `agents`：必須連線的 agent，可重複指定 |
| `--ignore PATTERN` | — | `agents`：不檢查的 agent，例如 `nb-*`，可重複指定 |
| `--nodes N` | — | `cluster`：應有的節點數 |
| `--service NAME` | — | `services`：另外一個必須執行的服務，例如 `wazuh-maild`，可重複指定 |
| `-P`、`--port` | 55000 | API 連接埠 |
| `-f`、`--config` | `/etc/librenms-checks/wazuh.ini` | 認證檔 |
| `-k`、`--insecure` | — | 不驗證憑證 |
| `-t`、`--timeout` | 20 | 每次請求的逾時秒數 |
| `--lang` | `en` | 訊息語言：`en` 或 `zh-tw` |

## LibreNMS 設定

Check Type 選 `wazuh`：

```text
-m agents --ignore "nb-*" --agent db1 --lang zh-tw
-m cluster --nodes 2 --lang zh-tw
-m services --lang zh-tw
```

## 輸出範例

```text
WARNING - 2 台 agent 斷線：web2（30 小時）, nb-01（9 天）; 45 台 agent 連線中 | active=45;;;0 disconnected=2;1;10;0 never_connected=0;;;0 pending=0;;;0
CRITICAL - 只有 1/2 個節點連線; 1 個節點：node-a（master，45 台 agent） | nodes=1;;;0
OK - 18 個服務執行中，共 2 個節點 | running=18;;;0 stopped=0;;1;0
```

## 效能資料

名稱和順序固定，不受 `--lang` 影響。

| 模式 | 效能資料 |
|---|---|
| `agents` | `active`、`disconnected`、`never_connected`、`pending` |
| `cluster` | `nodes` |
| `services` | `running`、`stopped` |

## 已知問題

- `services` 只檢查有連線的節點。要發現少了節點，請用 `cluster --nodes`
- indexer 和 dashboard 不在這個 API 裡，請用 `check_http` 檢查

## 版本紀錄

- v1.0 (2026-12-25)：第一版

## 作者

- Jason Cheng (Jason Tools)
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)，全文見 [LICENSE](../LICENSE)。
