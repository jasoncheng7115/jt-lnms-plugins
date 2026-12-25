[English](README.md) | 繁體中文

# check_zimbra v1.0

向 Zimbra 管理 API 送一次請求，就檢查所有 Zimbra 服務。Zimbra 伺服器上不需要安裝代理程式。除了登入以外只讀取資料。

用來取代透過 NCPA 代理程式逐一檢查各服務處理程序的做法。

安裝在 LibreNMS 伺服器的 `/usr/lib/nagios/plugins/check_zimbra`，LibreNMS 顯示的 Check Type 是 `zimbra`。

## 需求

Python 3.6 以上，只用標準函式庫。已在單台 Zimbra 10.1 Network Edition 測試過；多台伺服器的環境只用模擬的回應測試過。

LibreNMS 伺服器要連得到管理連接埠 (7071)，Zimbra 也要啟用 `logger` 服務：Zimbra 的 cron 每 2 分鐘收集一次狀態，由 logger 儲存。

請建立一個只能讀取服務狀態的帳號。在 Zimbra 伺服器用 `zimbra` 使用者執行；`zmprov` 不加指令會進入提示字元，密碼就不會出現在處理程序清單：

```text
$ zmprov -l
prov> ca monitoring@example.com your-password zimbraIsDelegatedAdminAccount TRUE zimbraHideInGal TRUE
prov> grr server mail.example.com usr monitoring@example.com getServiceStatus
prov> exit
```

有多台 Zimbra 伺服器時，每台都要執行一次 `grr`。用這個指令查看帳號的權限：

```bash
zmprov ger server mail.example.com monitoring@example.com
```

認證資料放在其他使用者讀不到的檔案，否則外掛會拒絕使用：

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/zimbra.ini
sudo editor /etc/librenms-checks/zimbra.ini
```

```ini
[default]
user = monitoring@example.com
password = your-password

# 針對單一主機 (-H 的值) 的設定，會覆蓋 [default]
[192.0.2.30]
ca = /etc/librenms-checks/zimbra-ca.pem
```

| 設定 | 說明 |
|---|---|
| `user`、`password` | 必填 |
| `ca` | Zimbra 憑證不是由公開 CA 簽發時，指定 CA 憑證 |
| `insecure` | `yes` 表示不驗證憑證。建議改用 `ca` |
| `port` | 管理連接埠，預設 7071 |

憑證必須包含 `-H` 的名稱。憑證沒有包含設備位址時，請在 LibreNMS 服務的遠端主機填主機名稱。

登入權杖存放在 `/var/tmp/check_zimbra`，只有執行檢查的使用者能讀取，快到期之前會重複使用。

## 狀態

| 狀態 | 時機 |
|---|---|
| CRITICAL | 已啟用的服務沒有執行、`--service` 指定的服務沒有啟用，或管理 API 沒有回應 |
| WARNING | 狀態資料超過 `--max-age` 分鐘沒有更新 |
| UNKNOWN | 登入、權限、憑證或認證檔的問題 |

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-H` | — | Zimbra 主機。LibreNMS 會自動加上 |
| `--server NAME` | 全部 | 只檢查這台 Zimbra 伺服器，填它在 Zimbra 裡的名稱 |
| `--service NAME` | — | 必須啟用的服務，可重複指定 |
| `--ignore-service NAME` | — | 不檢查這個服務，可重複指定 |
| `--max-age MIN` | 15 | 狀態資料超過這個分鐘數為 WARNING |
| `-P`、`--port` | 7071 | 管理連接埠 |
| `-f`、`--config` | `/etc/librenms-checks/zimbra.ini` | 認證檔 |
| `-k`、`--insecure` | — | 不驗證憑證 |
| `-t`、`--timeout` | 20 | 每次請求的逾時秒數 |
| `--lang` | `en` | 訊息語言：`en` 或 `zh-tw` |

## LibreNMS 設定

Check Type 選 `zimbra`，一個服務就涵蓋全部。要顯示中文訊息時加上：

```text
--lang zh-tw
```

需要時可以再加其他參數：

```text
--service antivirus --ignore-service stats --lang zh-tw
```

## 輸出範例

```text
OK - 18 個服務執行中：amavis, antispam, convertd, dnscache, ldap, license-daemon, logger, mailbox, memcached, mta, opendkim, proxy, service, stats, zimbra, zimbraAdmin, zimlet, zmconfigd | running=18;;;0 stopped=0;;1;0 age_min=1.3;15;;0
CRITICAL - 沒有執行：antivirus（未啟用）; 18 個服務執行中：amavis, antispam, convertd, dnscache, ldap, license-daemon, logger, mailbox, memcached, mta, opendkim, proxy, service, stats, zimbra, zimbraAdmin, zimlet, zmconfigd | running=18;;;0 stopped=1;;1;0 age_min=1.4;15;;0
```

## 效能資料

`running`、`stopped`、`age_min`。名稱和順序固定，不受 `--lang` 影響。

## 已知問題

- Zimbra 每 2 分鐘更新一次狀態，服務停止後會延遲這段時間才顯示
- MySQL/MariaDB 不會單獨列出，Zimbra 把它算在 `mailbox` 裡
- 管理 API 在 `mailbox` 裡執行。`mailbox` 停止時檢查結果是 CRITICAL，但列不出其他服務
- 不檢查郵件佇列，因為需要的權限同時可以變更佇列

## 版本紀錄

- v1.0 (2026-12-25)：第一版

## 作者

- Jason Cheng (Jason Tools)
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)，全文見 [LICENSE](../LICENSE)。
