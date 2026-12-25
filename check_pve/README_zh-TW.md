[English](README.md) | 繁體中文

# check_pve v1.1

透過 PVE API 檢查 Proxmox VE 節點與叢集：IO wait、CPU、記憶體、儲存使用率、磁碟 SMART 健康、節點服務、叢集仲裁、ZFS 集區健康與 Ceph 健康。只讀取，不會改動 PVE 上的任何設定。

- **連續次數**：`--consecutive 3` 要連續 3 次超過門檻才回 WARNING 或 CRITICAL，次數未到前回 OK，並在訊息寫出目前第幾次 (`1/3`、`2/3`)。量到的數值一律寫進效能資料，圖表上仍看得到每一次突波
- **服務參數變短**：API 主機預設用 LibreNMS 以 `-H` 帶入的位址，節點從 API 自動找出，認證資料放在檔案裡，服務參數只要寫模式和門檻
- **相容舊版 check_pve.py**：舊參數 (`-e`、`-u`、`-p`、`-k`、`-n`、`--name`、`--ignore-service`、`--ignore-disk`、`-w`、`-c`) 照樣能用，服務可以一筆一筆換
- 輸出只有一行，訊息裡不會有 `|`，故障磁碟或停止服務的清單不會被 LibreNMS 當成效能資料

安裝在 LibreNMS 伺服器的 `/usr/lib/nagios/plugins/check_pve`，LibreNMS 顯示的 Check Type 是 `pve`。

## 需求

Python 3.6 以上，只用標準函式庫。

一個有讀取權限的 PVE 使用者，例如在 `/` 給 `monitoring@pve` **PVEAuditor** 角色。建議用 API 權杖，不用密碼：

```bash
pveum user add monitoring@pve
pveum acl modify / --users monitoring@pve --roles PVEAuditor
pveum user token add monitoring@pve librenms --privsep 0
```

認證資料放在檔案裡，不要寫在服務參數：LibreNMS 會把參數存在資料庫、顯示在網頁上，並放在命令列執行，本機任何使用者都能從程序清單看到。認證檔可被群組或其他使用者讀取時，外掛會拒絕使用：

```bash
sudo install -d -m 750 -o root -g librenms /etc/librenms-checks
sudo install -m 600 -o librenms -g librenms /dev/null /etc/librenms-checks/pve.ini
sudo editor /etc/librenms-checks/pve.ini
```

```ini
[default]
# API 權杖 (建議)：user@realm!tokenid=secret
token = monitoring@pve!librenms=your-token-secret
# 或使用者與密碼
# user = monitoring@pve
# password = your-password
# PVE 預設憑證是自我簽署
insecure = yes

# 針對單一主機的設定，會覆蓋 [default]
[192.0.2.20]
port = 8007
```

依序尋找：`/etc/librenms-checks/pve.ini`、`/etc/librenms/pve.ini`、`~/.pve.ini`，或用 `-f` 指定。

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-m`、`--mode` | — | 必填。`io_wait`、`cpu`、`memory`、`storage`、`disk-health`、`services`、`cluster`、`zfs-health`、`ceph-health` |
| `-H` | — | PVE 主機。LibreNMS 會自動加上，當作 API 主機 |
| `-e`、`--api-endpoint` | `-H` | API 主機或網址，和設備位址不同時才需要 |
| `-P`、`--api-port` | 8006 | API 連接埠 |
| `-n`、`--node` | 從 API 找出 | 節點名稱。回應 API 的那個節點就是要檢查的節點 |
| `--name` | — | `storage` 的儲存名稱 (必填)；`zfs-health` 的 ZFS 集區 (不填就檢查全部) |
| `-w` / `-c` | — | `io_wait`、`cpu`、`memory`、`storage` 的警告 / 嚴重門檻 (%)，大於門檻就告警 |
| `--consecutive N` | 1 | 連續 N 次超過門檻才回 WARNING / CRITICAL |
| `--max-gap SEC` | 900 | 上一次檢查距今超過這個秒數就重新計數 (檢查停了一段時間，不能接著算) |
| `--state-dir` | `/var/tmp/check_pve` | `--consecutive` 計數存放的位置 |
| `--ignore-service NAME` | — | `services` 不檢查這個服務，可重複指定 |
| `--ignore-disk DEV` | — | `disk-health` 不檢查這顆磁碟，例如 `sdc`，可重複指定 |
| `--unknown-health-state` | `warning` | 磁碟 SMART 健康狀態不明 (常見於接在 RAID 卡或 USB 的磁碟) 時回報的狀態：`ok`、`warning`、`critical` |
| `--failed-health-state` | `warning` | 磁碟 SMART 檢查未通過時回報的狀態：`warning` 或 `critical` |
| `-f`、`--config` | 見上方 | 認證檔 |
| `-k`、`--insecure` | — | 不驗證 TLS 憑證 (等同 `insecure = yes`) |
| `-t`、`--timeout` | 15 | 每次 API 呼叫的逾時秒數 |
| `--lang` | `en` | 訊息語言：`en` 或 `zh-tw` |

## 各模式檢查內容

| 模式 | 檢查 | WARNING / CRITICAL |
|---|---|---|
| `io_wait` | 節點的 IO wait | 大於 `-w` / `-c` |
| `cpu` | 節點的 CPU 使用率 | 大於 `-w` / `-c` |
| `memory` | 節點的記憶體使用率 | 大於 `-w` / `-c` |
| `storage` | `--name` 指定儲存的使用率 | 大於 `-w` / `-c`；儲存不存在或未啟用時 CRITICAL |
| `disk-health` | 每顆磁碟的 SMART 健康 | 見 `--unknown-health-state`、`--failed-health-state` |
| `services` | 已啟用的 PVE 服務都在執行 | 有服務沒在執行或失敗時 CRITICAL。節點不在叢集裡時不檢查 corosync |
| `cluster` | 仲裁與節點是否在線上 | 有節點離線 WARNING；失去仲裁 CRITICAL |
| `zfs-health` | 每個 ZFS 集區都是 ONLINE | 否則 CRITICAL；`--name` 指定的集區不存在也是 CRITICAL |
| `ceph-health` | Ceph `HEALTH_OK` | `HEALTH_WARN` 為 WARNING，`HEALTH_ERR` 為 CRITICAL，訊息列出 Ceph 的健康檢查項目 |

## `--consecutive` 怎麼運作

外掛依主機、節點、模式、名稱和門檻，在 `--state-dir` 各記一個計數。超過門檻加一，回到 OK 就歸零。計數還沒到 N 時回 OK：

```text
OK - 節點 pve1：IO wait 12.54% (連續第 1/3 次 CRITICAL，未達 3 次先回 OK) | 'wait'=12.54%;5;10;0;100
OK - 節點 pve1：IO wait 14.10% (連續第 2/3 次 CRITICAL，未達 3 次先回 OK) | 'wait'=14.1%;5;10;0;100
CRITICAL - 節點 pve1：IO wait 13.02% | 'wait'=13.02%;5;10;0;100
```

UNKNOWN (連不到 API、登入失敗) 會立即回報，不影響計數。

LibreNMS 每 5 分鐘檢查一次服務，`--consecutive 3` 大約會把問題延後 10 分鐘才回報。LibreNMS 警報規則的延遲是另外加上去的：規則延遲 6 分鐘時，服務要再維持一次 CRITICAL 才會發出通知。

## LibreNMS 設定

在 PVE 節點的設備新增服務，Check Type 選 `pve`：

```text
-m io_wait -w 5 -c 10 --consecutive 3 --lang zh-tw
-m storage --name ceph1 -w 65 -c 70 --lang zh-tw
-m disk-health --lang zh-tw
-m services --lang zh-tw
-m cluster --lang zh-tw
-m zfs-health --lang zh-tw
-m ceph-health --lang zh-tw
```

`cluster` 和 `ceph-health` 檢查的是整個叢集，放在一個節點就夠了。

## 輸出格式

一行：狀態、節點、數值，接著 `| ` 和效能資料。效能資料名稱固定，不受 `--lang` 影響：

| 模式 | 效能資料 |
|---|---|
| `io_wait` | `wait` (%) |
| `cpu` | `cpu` (%) |
| `memory` | `memory` (%)、`memory_used` (B) |
| `storage` | `usage` (%)、`used` (MB) |
| `disk-health` | `wearout_<裝置>` (%)，有回報耗損的 SSD 才有 |
| `services` | `services_down` |
| `cluster` | `nodes_total`、`nodes_online` |
| `zfs-health` | `frag_<集區>` (%) |
| `ceph-health` | `osd_up`、`osd_in` |

## 從 check_pve.py 換過來

舊外掛的服務參數可以直接沿用，只要把 Check Type 從 `pve.py` 改成 `pve`。之後再慢慢縮短：認證資料放進檔案，拿掉 `-e`、`-u`、`-p`、`-k`、`-n`。

和 check_pve.py 的差異：

- Ceph `HEALTH_ERR` 回 CRITICAL (check_pve.py 回 UNKNOWN)
- `services` 會回報已啟用但停掉的服務 (check_pve.py 只回報「active 但沒在執行」的服務，實際上幾乎不會發生)
- 故障磁碟或服務的清單寫在同一行，LibreNMS 不會當成效能資料
- 沒有帶過來的模式：`vm`、`replication`、`updates`、`subscription`、`version`、`zfs-fragmentation`

## 已知問題

- `io_wait` 和 `cpu` 是 PVE 在檢查當下顯示的數值，不是整個輪詢間隔的平均。要忽略單次突波請用 `--consecutive`
- `--consecutive` 的計數以服務為單位；主機、模式、名稱和門檻都相同的兩個服務會共用一個計數

## 版本紀錄

- v1.1 (2026-12-25)：訊息預設改為英文 (原本是繁體中文)。要維持中文訊息請加 `--lang zh-tw`
- v1.0 (2026-12-21)：第一版。改寫 check_pve.py，新增 `--consecutive`、認證檔、從 API 找出節點、繁體中文訊息

## 作者

- Jason Cheng (Jason Tools)
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)，全文見 [LICENSE](../LICENSE)。
