[English](README.md) | 繁體中文

# check_graylog_db v1.0

檢查 Graylog 背後的搜尋資料庫：自行架設的 OpenSearch 叢集，或 Graylog Data Node。檢查的是真正會讓 Graylog 存不進日誌的項目：叢集狀態、各節點磁碟空間、被禁止寫入的索引、分片上限、JVM 堆積、被拒絕的請求。只送出 GET 請求，不會改動任何設定。

- **兩種連線方式**：直接連 OpenSearch 或 Data Node (`--via opensearch`，連接埠 9200)，或透過 Graylog API (`--via graylog`，連接埠 9000)
- **API 權杖、帳號密碼或用戶端憑證**，只從檔案讀取，不放在命令列。除非明確允許，否則不會用未加密的 HTTP 送出認證，也不跟隨重新導向
- **看個別節點，不看平均**：磁碟和堆積回報最差的節點。整個叢集的平均值會蓋掉快要滿的那一台
- **磁碟門檻取自叢集**：不指定 `-w` / `-c` 時，使用叢集本身的磁碟水位設定
- **忽略正常的寫入封鎖**：Graylog 會封鎖已輪替索引的寫入。只回報 Graylog 正在寫入的索引，以及磁碟空間不足造成的封鎖

安裝在 LibreNMS 伺服器的 `/usr/lib/nagios/plugins/check_graylog_db`，LibreNMS 顯示的 Check Type 是 `graylog_db`。

## 需求

Python 3.6 以上，只用標準函式庫。已在 OpenSearch 2.19，以及 Graylog 7.2 與其 Data Node 測試過。

## 選擇連線方式

| 環境 | 使用 | 認證 |
|---|---|---|
| 自行架設的 OpenSearch | `--via opensearch` | 帳號密碼、Bearer 權杖、用戶端憑證；OpenSearch 沒有啟用安全功能時不需要 |
| Graylog Data Node | `--via graylog` | Graylog API 權杖 (建議)，或帳號密碼 |
| 直接連 Data Node 的 9200 | `--via opensearch` | Graylog 簽發的用戶端憑證 |

Data Node 建議用 `--via graylog`。直接連線需要用戶端憑證；實測 `readall` 角色會被拒絕這支外掛的所有請求，`all_access` 才能用，但這個權限遠超過監控帳號該有的範圍。

自行架設的 OpenSearch 用 `--via graylog` 時只支援 `health` 模式，因為 Graylog 只會把其他請求轉送給 Data Node。

### Graylog 帳號

內建的 **Reader** 角色就能使用 `health` 和 `datanodes`。其他模式需要 `datanode:opensearchproxy` 權限。請用管理員建立一個角色，再建立同時具有 Reader 和這個角色的使用者，並為該使用者產生權杖：

```bash
curl -u admin -H 'X-Requested-By: cli' -H 'Content-Type: application/json' \
  https://graylog.example.com:9000/api/roles -d '{
    "name": "Monitoring DB", "description": "check_graylog_db",
    "permissions": ["indexercluster:read", "datanode:read", "datanode:opensearchproxy"]}'
```

`datanode:opensearchproxy` 不限於讀取：只要是 Graylog 允許清單內的請求都會轉送。權杖請比照密碼保管。

### 認證檔

預設 `/etc/librenms-checks/graylog_db.ini`，或用 `-f` 指定。檔案可被其他使用者讀取時，外掛會拒絕使用。OpenSearch 沒有啟用安全功能時不需要這個檔案。

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/graylog_db.ini
sudo editor /etc/librenms-checks/graylog_db.ini
```

```ini
[default]
# API 權杖 (Graylog)，或 Bearer 權杖 (OpenSearch)
token = your-token
# 或帳號與密碼
# user = monitoring
# password = your-password

# 針對單一主機 (-H 的值) 的設定，會覆蓋 [default]
[192.0.2.20]
ca = /etc/librenms-checks/opensearch-ca.pem
cert = /etc/librenms-checks/monitoring.crt
key = /etc/librenms-checks/monitoring.key
```

| 設定 | 說明 |
|---|---|
| `token` | 和 `user` / `password` 同時設定時，優先使用 `token` |
| `user`、`password` | HTTP 基本認證 |
| `cert`、`key` | 用戶端憑證與未加密的私密金鑰 (PEM) |
| `ca` | 簽發伺服器憑證的 CA 憑證 |
| `check_hostname` | 憑證沒有包含 `-H` 的位址時設為 `no`，仍會驗證 CA |
| `insecure` | `yes` 表示不驗證憑證。建議改用 `ca` |
| `scheme`、`port` | `http` 或 `https` (預設)；連接埠 |
| `allow_plaintext` | `yes` 表示允許用未加密的 HTTP 送出認證，網路路徑上的人都能看到 |
| `datanode` | `--via graylog` 時要詢問的 Data Node 主機名稱，預設 `any` |

## 模式

| 模式 | 檢查 | WARNING / CRITICAL |
|---|---|---|
| `health` | 叢集狀態、節點、分片 | yellow / red；節點數少於 `--nodes` 為 CRITICAL |
| `disk` | 最滿的節點 | 叢集的 low / high 水位 (85 / 90 %) |
| `memory` | JVM 堆積最高的節點 | 85 / 95 % |
| `cpu` | CPU 最高的節點 | 90 / 98 % |
| `queue` | 最長的寫入與搜尋佇列；上次檢查後被拒絕的請求 | 100 / 500 筆等待；有任何拒絕為 WARNING |
| `writable` | Graylog 正在寫入的索引 (`*_deflector` 別名)、磁碟空間不足的封鎖、整個叢集的封鎖 | 有封鎖或沒有寫入中的索引為 CRITICAL |
| `shards` | 分片數與 `cluster.max_shards_per_node` x 資料節點數比較 | 80 / 90 %。到上限後 Graylog 無法建立新索引 |
| `datanodes` | 每個 Data Node 的狀態、版本與憑證 (僅 `--via graylog`) | 有節點不可用為 CRITICAL；憑證剩 14 / 3 天 |

連不到資料庫為 CRITICAL。登入、權限、憑證、設定的問題為 UNKNOWN。

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-H` | — | 主機。LibreNMS 會自動加上 |
| `-m`、`--mode` | — | 必填，見上方 |
| `--via` | `opensearch` | `opensearch` 或 `graylog` |
| `-P`、`--port` | 9200 / 9000 | 連接埠 |
| `--http` | — | 用未加密的 HTTP，不用 HTTPS |
| `-k`、`--insecure` | — | 不驗證憑證 |
| `-f`、`--config` | 見上方 | 認證檔 |
| `-w` / `-c` | 見上方 | 警告 / 嚴重門檻 |
| `--node` | 全部 | 只看這個節點，填 OpenSearch 節點名稱 (`disk`、`memory`、`cpu`、`queue`)。不在叢集裡時為 CRITICAL |
| `--nodes` | — | 應有的節點數 (`--via opensearch` 的 `health`，以及 `datanodes`) |
| `--consecutive N` | 1 | 連續 N 次才回 WARNING / CRITICAL，適合 `memory` 和 `cpu`，不能用於 `queue` |
| `--max-gap SEC` | 900 | 上一次檢查距今超過這個秒數就不採用 |
| `-t`、`--timeout` | 15 | 每次請求的逾時秒數 |
| `--lang` | `en` | 訊息語言：`en` 或 `zh-tw` |

`queue` 和 `--consecutive` 會在 `/var/tmp/check_graylog_db` 存放小型狀態檔。

## LibreNMS 設定

Check Type 選 `graylog_db`。沒有啟用安全功能的 OpenSearch，兩個節點：

```text
-m health --http --nodes 2 --lang zh-tw
-m writable --http --lang zh-tw
-m shards --http --lang zh-tw
-m disk --http --lang zh-tw
-m memory --http --consecutive 3 --lang zh-tw
-m cpu --http --consecutive 3 --lang zh-tw
-m queue --http --lang zh-tw
```

透過 Graylog 檢查 Data Node：

```text
-m health --via graylog --lang zh-tw
-m datanodes --via graylog --nodes 3 --lang zh-tw
-m disk --via graylog --lang zh-tw
```

`health`、`writable`、`shards`、`datanodes` 檢查的是整個叢集，加在一台設備就夠了。要讓每個節點顯示在各自的設備上，其他模式請加上 `--node <節點名稱>`。

## 輸出範例

```text
OK - 叢集 graylog 狀態 green，2 個節點，851 個分片 | active_shards=851;;;0 relocating=0;;;0 initializing=0;;;0 unassigned=0;;;0 nodes=2;;;0 pending_tasks=0;;;0
OK - 最滿的節點 os2：已用 75.4%，剩 68 GB（警告 85%、嚴重 90%）；全部：os1 49%, os2 75% | disk_max=75.38%;85.0;90.0;0;100 disk_total_used=62.41%;;;0;100 disk_free_min=67.6GB;;;0
CRITICAL - 無法寫入：graylog_0: 磁碟空間不足而唯讀; 另有 4 個索引因磁碟空間不足而唯讀 | write_indices=3;;;0 blocked=2;;1;0
```

## 效能資料

名稱和順序固定，不受 `--lang` 影響。

| 模式 | 效能資料 |
|---|---|
| `health` | `active_shards`、`relocating`、`initializing`、`unassigned`；`--via opensearch` 另有 `nodes`、`pending_tasks` |
| `disk` | `disk_max` (%)、`disk_total_used` (%)、`disk_free_min` (GB) |
| `memory` | `heap_max` (%)、`heap_avg` (%) |
| `cpu` | `cpu_max` (%)、`cpu_avg` (%) |
| `queue` | `queue_write`、`queue_search`、`rejected_write`、`rejected_search` |
| `writable` | `write_indices`、`blocked` |
| `shards` | `shards_used` (%)、`shards` |
| `datanodes` | `datanodes`、`available`、`cert_days` |

## 已知問題

- `memory` 和 `cpu` 是檢查當下的數值。JVM 堆積會隨記憶體回收上下起伏，建議搭配 `--consecutive`
- Graylog 只列出仍在回報的 Data Node，停掉的節點會從清單消失，要設定 `--nodes` 才會告警
- `disk` 的算法和水位設定相同 (總量減可用量)，可能比 `df` 略高

## 版本紀錄

- v1.0 (2026-12-25)：第一版

## 作者

- Jason Cheng (Jason Tools)
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)，全文見 [LICENSE](../LICENSE)。
