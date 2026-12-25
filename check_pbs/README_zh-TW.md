[English](README.md) | 繁體中文

# check_pbs v1.0

透過 API 檢查 Proxmox Backup Server：儲存區空間、每台客體最近一次備份的時間、驗證失敗的備份、失敗的工作。使用 API 權杖，只讀取資料。

安裝在 LibreNMS 伺服器的 `/usr/lib/nagios/plugins/check_pbs`，LibreNMS 顯示的 Check Type 是 `pbs`。

## 需求

Python 3.6 以上，只用標準函式庫。已在 Proxmox Backup Server 4.2 測試過。

請建立只能讀取的使用者和 API 權杖。兩者都要給角色，因為權杖的權限不會超過它的使用者。在備份伺服器上執行：

```bash
proxmox-backup-manager user create monitoring@pbs
proxmox-backup-manager user generate-token monitoring@pbs librenms
proxmox-backup-manager acl update / Audit --auth-id 'monitoring@pbs'
proxmox-backup-manager acl update / Audit --auth-id 'monitoring@pbs!librenms'
```

權杖密碼只會顯示一次。認證資料放在其他使用者讀不到的檔案，否則外掛會拒絕使用：

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/pbs.ini
sudo editor /etc/librenms-checks/pbs.ini
```

```ini
[default]
token_id = monitoring@pbs!librenms
token_secret = your-token-secret

# 針對單一主機 (-H 的值) 的設定，會覆蓋 [default]
[192.0.2.50]
ca = /etc/librenms-checks/pbs-ca.pem
```

| 設定 | 說明 |
|---|---|
| `token_id`、`token_secret` | 必填 |
| `ca` | 伺服器憑證不是由公開 CA 簽發時，指定 CA 憑證 |
| `insecure` | `yes` 表示不驗證憑證。建議改用 `ca` |
| `port` | API 連接埠，預設 8007 |

憑證必須包含 `-H` 的名稱。憑證沒有包含設備位址時，請在 LibreNMS 服務的遠端主機填主機名稱。

## 模式

| 模式 | 檢查 | WARNING / CRITICAL |
|---|---|---|
| `datastore` | 每個儲存區的已用空間 | 80 / 90 %；儲存區無法讀取為 CRITICAL |
| `backup` | 所有命名空間裡，每台客體和主機最近一次備份的時間 | 26 / 50 小時；`--group` 指定的對象沒有備份為 CRITICAL |
| `verify` | 最近一次驗證失敗的備份 | 有任何一份就是 CRITICAL |
| `tasks` | 最近 24 小時失敗的工作：備份、垃圾回收、修剪、同步、驗證 | 1 / 10 個 |

到達門檻值就會告警。連不到伺服器為 CRITICAL；登入、權限、憑證的問題為 UNKNOWN。權杖的權限不足時，PBS API 只會少回傳資料而不報錯，外掛會判為 UNKNOWN。

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-H` | — | 備份伺服器。LibreNMS 會自動加上 |
| `-m`、`--mode` | — | 必填，見上方 |
| `-w` / `-c` | 見上方 | 警告 / 嚴重門檻 |
| `--name DATASTORE` | 全部 | 只檢查這個儲存區，可重複指定 |
| `--group TYPE/ID` | — | `backup`：必須有備份的對象，例如 `vm/100`，可重複指定 |
| `--ignore PATTERN` | — | 不檢查的對象 (`vm/100`、`ct/9*`)；`tasks` 模式則是工作類型 (`verify*`)，可重複指定 |
| `--retired DAYS` | 關閉 | `backup`：超過這個天數沒有備份的對象不列入，例如已刪除的客體。訊息仍會顯示數量 |
| `--hours` | 24 | `tasks`：檢查的期間 |
| `-P`、`--port` | 8007 | API 連接埠 |
| `-f`、`--config` | `/etc/librenms-checks/pbs.ini` | 認證檔 |
| `-k`、`--insecure` | — | 不驗證憑證 |
| `-t`、`--timeout` | 20 | 每次請求的逾時秒數 |
| `--lang` | `en` | 訊息語言：`en` 或 `zh-tw` |

## LibreNMS 設定

Check Type 選 `pbs`：

```text
-m datastore -w 85 -c 92 --lang zh-tw
-m backup --retired 30 --lang zh-tw
-m verify --lang zh-tw
-m tasks --lang zh-tw
```

## 輸出範例

```text
OK - store1 已用 78.4%，剩 84.6 GiB | usage=78.38%;80;90;0;100 unreadable=0;;1;0
CRITICAL - 太久沒有備份：store1/vm/101（73 小時）; 2/3 個有近期備份 | groups=3;;;0 late=1;;;0 oldest_hours=73.2;26;50;0
WARNING - 1 個工作失敗（24 小時內）：verify store1: verification failed - please check the log for details | failed=1;1;10;0 warnings=0;;;0
```

## 效能資料

名稱和順序固定，不受 `--lang` 影響。

| 模式 | 效能資料 |
|---|---|
| `datastore` | `usage` (最滿的儲存區)、`unreadable` |
| `backup` | `groups`、`late`、`oldest_hours` |
| `verify` | `snapshots`、`failed`、`unverified` |
| `tasks` | `failed`、`warnings` |

## 已知問題

- `backup` 只知道至少備份過一次的客體。一定要有備份的客體請用 `--group` 指定
- `--retired` 也會略過備份已經失敗那麼久的客體。重要的客體請用 `--group` 指定，就不會被略過
- 已用空間是以「不能使用的空間」計算，所以包含檔案系統保留的區塊

## 版本紀錄

- v1.0 (2026-12-25)：第一版

## 作者

- Jason Cheng (Jason Tools)
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)，全文見 [LICENSE](../LICENSE)。
