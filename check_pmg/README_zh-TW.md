[English](README.md) | 繁體中文

# check_pmg v1.0

透過 Proxmox Mail Gateway 自己的 API 檢查：服務、郵件佇列、病毒碼、叢集、憑證與郵件量。PMG 上不需要安裝代理程式。除了登入以外只讀取資料。

用來取代透過 NCPA 代理程式的服務檢查，以及 [check_pmg_queue](../check_pmg_queue/) (密碼放在命令列，也不驗證憑證)。

安裝在 LibreNMS 伺服器的 `/usr/lib/nagios/plugins/check_pmg`，LibreNMS 顯示的 Check Type 是 `pmg`。

## 需求

Python 3.6 以上，只用標準函式庫。已在 Proxmox Mail Gateway 9.1 測試過；多節點的 `cluster` 只用模擬的回應測試過。

在 PMG 網頁介面的使用者管理建立一個使用者，領域 `pmg`，角色 **Auditor**，這個角色只能讀取。PMG 沒有 API 權杖，所以每次檢查都用密碼登入。

認證資料放在其他使用者讀不到的檔案，否則外掛會拒絕使用：

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/pmg.ini
sudo editor /etc/librenms-checks/pmg.ini
```

```ini
[default]
user = monitoring@pmg
password = your-password

# 針對單一主機 (-H 的值) 的設定，會覆蓋 [default]
[192.0.2.20]
ca = /etc/librenms-checks/pmg-ca.pem
```

| 設定 | 說明 |
|---|---|
| `user`、`password` | 必填。沒寫領域時會補上 `@pmg` |
| `ca` | PMG 憑證不是由公開 CA 簽發時，指定 CA 憑證 |
| `insecure` | `yes` 表示不驗證憑證。建議改用 `ca` |
| `port` | API 連接埠，預設 8006 |

憑證必須包含 `-H` 的名稱。憑證沒有包含設備位址時，請在 LibreNMS 服務的遠端主機填主機名稱。

## 模式

| 模式 | 檢查 | WARNING / CRITICAL |
|---|---|---|
| `services` | postfix、pmg-smtp-filter、pmgpolicy、pmgdaemon、pmgproxy、pmgmirror、pmgtunnel、clamav-daemon、clamav-freshclam、postgres、rsyslog、ssh 都在執行 | 有服務沒在執行為 CRITICAL。其他服務或排程執行失敗為 WARNING |
| `queue` | Postfix 佇列的郵件數 (`-q`，預設 `deferred`)，並列出最多的收件網域 | 20 / 100 封 |
| `virusdb` | ClamAV 每日病毒碼的新舊 | 3 / 7 天；沒有病毒碼為 CRITICAL |
| `cluster` | 每個節點都有回應、資料庫已同步 | 超過 3 分鐘未同步為 WARNING；沒有回應為 CRITICAL |
| `certificate` | API 與 SMTP 憑證 | 剩 20 / 6 天 |
| `mail` | 最近一小時：收件、寄件、垃圾郵件、病毒、平均處理時間 | 不告警，除非用 `-w` / `-c` 指定處理秒數 |

到達門檻值就會告警。連不到 PMG 為 CRITICAL；登入、權限、憑證的問題為 UNKNOWN。

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-H` | — | PMG 主機。LibreNMS 會自動加上 |
| `-m`、`--mode` | — | 必填，見上方 |
| `-w` / `-c` | 見上方 | 警告 / 嚴重門檻 |
| `-q`、`--queue` | `deferred` | `deferred`、`active`、`incoming`、`hold` |
| `--service NAME` | — | 另外一個必須在執行的服務，例如 `fetchmail` 或 `chrony`，可重複指定 |
| `--ignore-service NAME` | — | 不檢查這個服務，可重複指定 |
| `--nodes N` | — | `cluster`：節點數少於 N 為 CRITICAL |
| `-n`、`--node` | 主機本身 | 查詢叢集裡的其他節點 |
| `-P`、`--port` | 8006 | API 連接埠 |
| `-f`、`--config` | `/etc/librenms-checks/pmg.ini` | 認證檔 |
| `-k`、`--insecure` | — | 不驗證憑證 |
| `-t`、`--timeout` | 20 | 每次請求的逾時秒數 |
| `--lang` | `en` | 訊息語言：`en` 或 `zh-tw` |

## LibreNMS 設定

Check Type 選 `pmg`：

```text
-m services --lang zh-tw
-m queue -w 10 -c 20 --lang zh-tw
-m virusdb --lang zh-tw
-m mail --lang zh-tw
-m certificate --lang zh-tw
-m cluster --nodes 2 --lang zh-tw
```

## 輸出範例

```text
OK - 12 個服務執行中：postfix, pmg-smtp-filter, pmgpolicy, pmgdaemon, pmgproxy, pmgmirror, pmgtunnel, clamav-daemon, clamav-freshclam, postgres, rsyslog, ssh | running=12;;;0 stopped=0;;1;0 failed=0;1;;0
CRITICAL - 沒有執行：postfix (dead); 11 個服務執行中：pmg-smtp-filter, pmgpolicy, pmgdaemon, pmgproxy, pmgmirror, pmgtunnel, clamav-daemon, clamav-freshclam, postgres, rsyslog, ssh | running=11;;;0 stopped=1;;1;0 failed=0;1;;0
WARNING - 20 封郵件在 deferred 佇列；最多的收件網域：example.com 20 | queue=20;20;100;0
```

## 效能資料

名稱和順序固定，不受 `--lang` 影響。

| 模式 | 效能資料 |
|---|---|
| `services` | `running`、`stopped`、`failed` |
| `queue` | `queue` |
| `virusdb` | `age_days`、`signatures` |
| `cluster` | `nodes`、`unreachable`、`not_synced` |
| `certificate` | `cert_days` |
| `mail` | `mail_in`、`mail_out`、`spam_in`、`virus_in`、`process_time` (秒) |

## 已知問題

- PMG API 只回報固定清單內的服務。自行安裝的軟體 (例如本機的 `unbound` 解析器) 不在清單上
- 沒有安裝的服務會略過，除非用 `--service` 指定

## 版本紀錄

- v1.0 (2026-12-25)：第一版

## 作者

- Jason Cheng (Jason Tools)
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)，全文見 [LICENSE](../LICENSE)。
