[English](README.md) | 繁體中文

# check_lnms_proc v1.0

檢查受監控設備上的程式是否在執行。它用 LibreNMS 自己的 `lnms snmp:walk` 指令透過 SNMP 讀取程序清單，沿用 LibreNMS 已有的 SNMP 設定：不必另外設定認證資料，主機上也不用安裝任何東西。

適合沒有網路連接埠可以測試的程式：記錄轉送、佇列工作程式、代理程式、本機 DNS 解析器。

安裝在 LibreNMS 伺服器的 `/usr/lib/nagios/plugins/check_lnms_proc`，LibreNMS 顯示的 Check Type 是 `lnms_proc`。

## 需求

Python 3.6 以上，只用標準函式庫；LibreNMS 的版本要有 `lnms snmp:walk` 指令。已在 LibreNMS 26.12 搭配 Linux 的 net-snmp 測試過。

設備的 SNMP view 要允許 `HOST-RESOURCES-MIB::hrSWRun`。在 LibreNMS 伺服器上測試：

```bash
sudo -u librenms /opt/librenms/lnms snmp:walk 192.0.2.40 HOST-RESOURCES-MIB::hrSWRunName
```

## 參數

| 參數 | 預設 | 說明 |
|---|---|---|
| `-H` | — | 設備。LibreNMS 會自動加上 |
| `-d`、`--device` | `-H` 的值 | 服務的遠端主機填了別的位址時，指定 LibreNMS 設備 ID 或主機名稱 |
| `-p`、`--process NAME` | — | 程式名稱，要完全相同，可重複指定 |
| `-a`、`--args TEXT` | — | 路徑或參數裡的文字，例如 Python 腳本，可重複指定 |
| `--min N` | 1 | 程序數少於 N 為 CRITICAL |
| `--max N` | — | 程序數多於 N 為 WARNING |
| `--librenms` | `/opt/librenms` | LibreNMS 目錄 |
| `-t`、`--timeout` | 45 | 逾時秒數 |
| `--lang` | `en` | 訊息語言：`en` 或 `zh-tw` |

至少要有一個 `-p` 或 `-a`，`--min` 和 `--max` 對每一個都有效。SNMP 的問題為 UNKNOWN。

## LibreNMS 設定

Check Type 選 `lnms_proc`：

```text
-p vector --lang zh-tw
-p nginx -p postgres -p redis-server --lang zh-tw
-a /opt/example/worker.py --min 2 --lang zh-tw
```

## 輸出範例

```text
OK - 執行中：postgres (17), /usr/bin/odoo (6) | postgres=17;;;0 odoo=6;;;0
CRITICAL - 沒有執行：unbound; 執行中：vector (1) | unbound=0;;;0 vector=1;;;0
UNKNOWN - SNMP 失敗：設備沒有回應
```

## 效能資料

先是每個 `-p`、再是每個 `-a` 的程序數，依指定的順序。之後要改這份清單時請建立新的服務，因為 LibreNMS 依位置儲存數值。

## 已知問題

- 程式在執行不代表功能正常。可以直接測試服務時，請優先測試服務
- Linux 的程序名稱最多 15 個字元，`-p` 較長時外掛會同樣截短
- 執行容器的虛擬化主機，清單會包含容器裡的程式
- 參數裡可能有密碼：外掛只搜尋，不會顯示。請不要在 `-a` 填入機密

## 版本紀錄

- v1.0 (2026-12-25)：第一版

## 作者

- Jason Cheng (Jason Tools)
- jason@jason.tools
- 部落格：https://blog.jason.tools
- GitHub：https://github.com/jasoncheng7115

## 授權

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later)，全文見 [LICENSE](../LICENSE)。
