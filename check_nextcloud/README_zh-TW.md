[English](README.md) | 繁體中文

# check_nextcloud v2.2

監測 Nextcloud 伺服器，一支外掛，每個服務用 `-C` 指定看哪一面：

| `-C` | 看什麼 | 何時告警 |
|---|---|---|
| `status` | `status.php`（不用登入） | 未安裝完成、維護模式、需要資料庫升級 → CRITICAL |
| `updates` | 核心與 app 更新 | 同一大版本的核心更新或 app 更新 → WARNING，列出每個 app 的新版本；新的大版本只寫在訊息裡，不告警（`--major warning` 可改成告警） |
| `storage` | 資料目錄剩餘空間、使用者、檔案數 | 剩餘空間 ≤ `-w` / `-c` GB（預設 50 / 20） |
| `shares` | 分享數、公開連結、沒有密碼的公開連結 | 無密碼公開連結 ≥ `-w` / `-c` 個（預設不告警） |
| `users` | 5 分鐘 / 1 小時 / 24 小時 / 7 天活躍使用者 | 只畫圖 |
| `php` | OPcache（啟用、記憶體與索引鍵、被迫重新啟動、命中率、interned strings）、APCu | OPcache 未啟用 → CRITICAL；已滿、剩餘記憶體 < `--opcache-free-warn`（5%）、索引鍵 > `--keys-warn`（95%）、`--restart-window`（24 小時）內因不足而重新啟動、命中率 < `--hit-warn`（95%）、interned strings > `--strings-warn`（95%）、APCu > `--apcu-warn`（95%）→ WARNING |
| `system` | Nextcloud 主機的負載與記憶體；在 LXC 容器裡見下方說明 | 每顆 CPU 的 5 分鐘負載 ≥ `-w` / `-c`（預設 2 / 4）；記憶體使用 ≥ `--mem-warn` / `--mem-crit`（90 / 95%） |
| `database` | 資料庫種類、版本、大小 | 大小 ≥ `-w` / `-c` GB（預設不告警） |
| `setup` | 管理設定「概覽」頁的設定檢查：背景工作（cron）多久沒跑、缺少的索引、安全性警告、紀錄檔錯誤…… | 有「錯誤」→ CRITICAL，有「警告」→ WARNING；結果快取 `--cache` 分鐘 |

**不需要管理員帳號：**

| 檢查 | 需要的認證 |
|---|---|
| `status` | 不用登入 |
| `setup` | 有「概覽」委派權限的一般帳號，用 `-a`，見[下方說明](#setup-的帳號)。不支援 serverinfo token，只給 token 時回 UNKNOWN |
| 其他 | serverinfo token，用 `--token-file`（也可以用管理員帳號，但不建議） |

取代 BornToBeRoot 的 `check_nextcloud.py`：那支的 `apps` 檢查在 Nextcloud 28 以後會直接崩潰（serverinfo 沒指定就不回傳 app 清單），而且看不到維護模式、核心更新、剩餘空間、OPcache 與設定檢查。

安裝在 LibreNMS 主機的 `/usr/lib/nagios/plugins/check_nextcloud`。

## 需求

- Python 3，只用標準函式庫
- Nextcloud 啟用 serverinfo app（預設就有）
- 一組 serverinfo token
- 要用 `setup` 時，一個專門給監控用的帳號，不用管理員

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-H` | — | Nextcloud 主機（LibreNMS 會自動帶） |
| `-C` | — | 要檢查的項目，見上表 |
| `-P` | 443 | 連接埠 |
| `--http` | — | 用 http |
| `-k` | — | 不驗證憑證 |
| `-u` | — | 帳號 |
| `--token-file` | — | serverinfo token 檔，一行 |
| `-a` | — | 認證檔，一行 `帳號:密碼` |
| `--password` | — | 密碼（會出現在 LibreNMS 畫面與行程清單，建議改用 `-a`） |
| `--nc-token` | — | 直接寫 serverinfo token（會出現在 LibreNMS 畫面與行程清單，建議改用 `--token-file`） |
| `-t` | 30，`setup` 90 | 逾時秒數 |
| `-w` / `-c` | 見上表 | 依檢查項目而定 |
| `--mem-warn` / `--mem-crit` | 90 / 95 | `system` 記憶體使用率 |
| `--hit-warn` | 95 | `php` OPcache 命中率下限 |
| `--opcache-free-warn` | 5 | `php` OPcache 剩餘記憶體下限 % |
| `--keys-warn` | 95 | `php` OPcache 索引鍵使用上限 % |
| `--restart-window` | 24 | `php` OPcache 因記憶體或索引鍵不足而重新啟動後，幾小時內持續告警 |
| `--strings-warn` / `--apcu-warn` | 95 / 95 | `php` interned strings、APCu 使用上限 % |
| `--wasted-warn` | 不告警 | `php` OPcache 浪費比例上限 % |
| `--container` | — | `system`：Nextcloud 在 LXC 容器裡，不用負載判斷 |
| `--pve-host` / `--pve-ctid` | — | `system`：從這台 PVE 讀這個容器編號的 CPU 使用率，兩個要一起用 |
| `--pve-config` | `/etc/librenms-checks/pve.ini` | PVE 認證檔，和 [check_pve](../check_pve/) 共用 |
| `--cpu-warn` / `--cpu-crit` | 90 / 98 | `system` 容器 CPU 使用率 % |
| `--major` | `ok` | `updates` 有新的大版本時：`ok` 或 `warning` |
| `--extra-perf` | — | 多輸出幾個效能資料欄位，**只能用在新建的服務**，見設計重點 |
| `--ignore` | — | 逗號分隔。`updates`：不看這些 app；`setup`：忽略名稱或類別名稱含這些字的項目 |
| `--ignore-core` | — | `updates` 不看核心更新（刻意停在某個大版本時） |
| `--cache` | 2，`setup` 60 | 結果快取幾分鐘，0 是不快取 |
| `-l`、`--language` | `en` | 輸出語言，`en` 或 `zh-tw` |

密碼的優先順序：`--password`、`-a` 認證檔、環境變數 `NEXTCLOUD_PASSWORD`。同時給 token 和帳號時，`setup` 用帳號，其他用 token。

認證檔不能讓其他使用者讀取，否則外掛會拒絕使用。

## Nextcloud 在 LXC 容器裡

容器裡讀到的負載（load average）通常是**宿主機**的，PVE 預設就是這樣。宿主機在備份時負載很高，容器其實很閒，`system` 也會告警。serverinfo 沒有資訊可以判斷是不是在容器裡，所以要自己指定：

- `--container`：負載只顯示並註明是宿主機的，不列入判斷，只看記憶體
- `--pve-host 192.0.2.20 --pve-ctid 101`：再從 PVE API 讀這個容器自己的 CPU 使用率來判斷。PVE 帳號要有 PVEAuditor 權限；讀不到時回 UNKNOWN

## `setup` 的帳號

`setup` 用一個專用帳號，不用管理員。把「概覽」這一頁的管理權限委派給它的群組就好（Nextcloud 30 以後）：

```bash
occ() { sudo -u www-data php occ "$@"; }
occ group:add monitoring
occ user:add monitor
occ group:adduser monitoring monitor
occ admin-delegation:add 'OCA\Settings\Settings\Admin\Overview' monitoring
```

這個帳號可以看「概覽」頁、執行設定檢查與程式碼完整性檢查；不能管理使用者，也不能開其他管理頁。用 app 密碼登入，要收回時用 `occ admin-delegation:remove`。

## 安裝

```bash
# Nextcloud 主機：產生 token 並顯示
sudo -u www-data php occ config:app:set serverinfo token --value "$(openssl rand -hex 32)"
sudo -u www-data php occ config:app:get serverinfo token

# LibreNMS 主機
install -o root -g root -m 0755 check_nextcloud /usr/lib/nagios/plugins/check_nextcloud
install -d -o root -g librenms -m 0750 /etc/librenms-checks
install -o librenms -g librenms -m 0600 /dev/null /etc/librenms-checks/nextcloud.token
install -o librenms -g librenms -m 0600 /dev/null /etc/librenms-checks/nextcloud.auth
editor /etc/librenms-checks/nextcloud.token   # 貼上 token
editor /etc/librenms-checks/nextcloud.auth    # 一行 帳號:app密碼，只有 setup 需要
```

快取放在 `/var/tmp/check_nextcloud/`（權限 700，由 LibreNMS 帳號自動建立）。

## LibreNMS 設定

Check Type 選 `nextcloud`，每一項建一個服務：

```text
--token-file /etc/librenms-checks/nextcloud.token -C status
--token-file /etc/librenms-checks/nextcloud.token -C updates
--token-file /etc/librenms-checks/nextcloud.token -C storage -w 50 -c 20
--token-file /etc/librenms-checks/nextcloud.token -C shares
--token-file /etc/librenms-checks/nextcloud.token -C users
--token-file /etc/librenms-checks/nextcloud.token -C php
--token-file /etc/librenms-checks/nextcloud.token -C system -w 2 -c 4
--token-file /etc/librenms-checks/nextcloud.token -C database
-a /etc/librenms-checks/nextcloud.auth -C setup --cache 30 --ignore whiteboard,HighPerformanceBackend
```

Nextcloud 不在 443 時加 `-P 8443`。

## 輸出範例

```text
NEXTCLOUD WARNING - Nextcloud 31.0.9.1 - 核心可更新到 31.0.10.1; 2 個 app 可更新
calendar -> 5.5.6
mail -> 5.5.12
已安裝 64 個 app
| app_updates=2;1;;0 core_update=1;1;;0;1
```

```text
NEXTCLOUD OK - PHP 8.3.6 - OPcache 命中率 99.87% · 使用 30% · 浪費 5.2%
APCu 使用 12% · 命中率 98.9%
memory_limit 1.0 GB · upload 10.0 GB
| opcache_hit=99.87%;95;;0;100 opcache_used=29.8%;;;0;100 opcache_wasted=5.22%;;;0;100 strings_used=63.9%;95;;0;100 apcu_used=11.7%;95;;0;100 apcu_hit=98.85%;;;0;100
```

```text
NEXTCLOUD WARNING - 0 個錯誤、1 個警告（已忽略 2 項）（快取 12 分鐘前）

[警告] 紀錄檔中的錯誤 (LogErrors)
從 2026年1月5日 凌晨3:59:07 開始，紀錄檔中有 9 個錯誤
| errors=0;;1;0 warnings=1;1;;0
```

連不到主機、HTTP 錯誤是 CRITICAL；認證錯誤或缺少認證、回傳不是 JSON 是 UNKNOWN。

## 設計重點

- **效能資料放在最後一行**：LibreNMS 把所有輸出合併後以第一個 `|` 切開，所以訊息裡的 `|`（包含 Nextcloud 回傳的文字）都會換成 `/`
- **效能資料的欄位名稱固定，而且不超過 19 個英數字**：LibreNMS 會去掉其他字元、截成 19 字，並在第一次輪詢就決定 RRD 欄位。所以 app 名稱只出現在訊息，不當成欄位
- **既有效能資料的欄位和順序不變**：LibreNMS 依順序把值寫進 RRD，欄位數一變就寫不進去。新的欄位（`core_major`、`opcache_keys`、`opcache_restarts`、`ct_cpu`）要加 `--extra-perf` 才輸出，而且只能用在新建的服務
- **快取**：serverinfo 的各項檢查共用同一份回應，一輪輪詢只問 Nextcloud 一次；`setup` 跑一次要數十秒，預設快取 60 分鐘
- **OPcache 浪費比例預設不告警**：它在 PHP 重新啟動前只會累積，記憶體還夠時沒有影響。PHP 的 `max_wasted_percentage` 不在 serverinfo 裡，所以改看剩餘記憶體，以及是否真的被迫重新啟動
- **不跟隨到其他主機的重新導向**，避免把認證送出去
- **不經過系統代理伺服器**，直接連 Nextcloud
- 從舊的 `check_nextcloud.py` 改過來時，效能資料欄位名稱不同，要建新服務，不能直接改舊服務的 Check Type

## 已知問題

- 更新資訊來自 Nextcloud 自己的更新檢查，一次只有一個版本。Nextcloud 提供新的大版本時，這裡看不到同一大版本有沒有修補版
- `setup` 的委派權限在 Nextcloud 34.0.7 實測過；30 和 32 只看過原始碼

## 版本紀錄

- **v2.2** (2026/12/25)：訊息預設改為英文（原本是繁體中文）。要維持中文訊息請加 `-l zh-tw`
- **v2.1** (2026/12/24)：`setup` 改用可以委派權限的端點。v2.0 寫一般帳號就能用是錯的，會得到 HTTP 403
- **v2.0** (2026/12/24)：
  - 所有檢查都不需要管理員帳號；新增 `--token-file`
  - `system` 新增 `--container`、`--pve-host`、`--pve-ctid`
  - `php` 不再因浪費比例告警，改看記憶體、索引鍵和被迫重新啟動；門檻都可以設定
  - `updates` 的新大版本預設不告警
  - serverinfo 檢查共用快取；`--cache`、`-t` 對所有檢查一致
  - 認證錯誤從 CRITICAL 改成 UNKNOWN；認證檔可被其他使用者讀取時拒絕使用
- **v1.0** (2026/11/01)

## 作者

- Jason Cheng（Jason Tools）
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 或更新版本（AGPL-3.0-or-later），全文見 [LICENSE](../LICENSE)。
