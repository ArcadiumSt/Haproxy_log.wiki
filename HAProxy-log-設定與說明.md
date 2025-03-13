# HAProxy Logrotate 設定與說明

## 如何查看設定檔
```bash
sudo cat /etc/logrotate.d/haproxy
```
*此為haproxy服務建立時 自動建立的

## 如何查看執行時間
```bash
systemctl status logrotate.timer 
```
補充說明:/etc/logrotate.d/haproxy 這個檔案是haproxy建立後自動添加的

觸發時間到之後logrotate會執行/etc/logrotate.d 路徑 底下的檔案進行日誌處理

如果不確定 可以查看設定
```bash
/etc/logrotate.conf
```
裡面會看到
include /etc/logrotate.d
這行設定會讓 logrotate 讀取 /etc/logrotate.d/ 目錄下的所有配置檔

這代表設定檔的路徑
再來執行 ls -l /etc/logrotate.d/
會看到裡面有haproxy
打開ha設定檔cat /etc/logrotate.d/haproxy


## 設定檔內容
```bash
/var/log/haproxy.log {
  daily
  rotate 7
  missingok
  notifempty
  compress
  delaycompress
  postrotate
      [ ! -x /usr/lib/rsyslog/rsyslog-rotate ] || /usr/lib/rsyslog/rsyslog-rotate
  endscript
}
```
**而logrotate是linux內建的功能不需要額外安裝

## 執行時間
- logrotate 通過 cron 排程執行
- 預設在每天凌晨約 3:00 AM 執行
- 可通過以下指令查看具體執行時間：
```bash
ls -l /etc/cron.daily/logrotate
```

## 設定參數說明
| 參數 | 說明 |
|------|------|
| daily | 每天執行一次日誌輪替 |
| rotate 7 | 保留最近 7 個輪替檔案 |
| missingok | 如果日誌檔案不存在，不報錯 |
| notifempty | 如果日誌為空，不進行輪替 |
| compress | 使用 gzip 壓縮輪替後的日誌 |
| delaycompress | 延遲壓縮，新輪替的日誌會在下次輪替時才壓縮 |

## 檔案輪替流程
1. 第一天：
 - `haproxy.log` → `haproxy.log.1`（不壓縮）
 - 建立新的 `haproxy.log`

2. 第二天：
 - `haproxy.log` → `haproxy.log.1`（不壓縮）
 - `haproxy.log.1` → `haproxy.log.2.gz`（壓縮）

## 最終檔案結構
```plaintext
haproxy.log          # 當前日誌
haproxy.log.1        # 昨天的日誌（未壓縮）
haproxy.log.2.gz     # 前天的日誌（已壓縮）
haproxy.log.3.gz
haproxy.log.4.gz
haproxy.log.5.gz
haproxy.log.6.gz
haproxy.log.7.gz
```

## 手動執行指令
```bash
# 測試執行（不實際執行）
logrotate -d /etc/logrotate.d/haproxy

# 強制執行
logrotate -f /etc/logrotate.d/haproxy
```

##讀取日誌遇到I/O錯誤處理方式 (限定於該磁碟只有掛載/var/log的情形)

```bash
# 磁碟檢查掛載
mount | grep xvdc1

# 強制卸載
sudo umount -f /var/log

# 清理磁碟(清理步驟都y通過)
sudo fsck /dev/xvdc1

# 重新掛載為讀寫模式
sudo mount -o rw /dev/xvdc1 /var/log

# 如果需要時(日誌未輪替無法寫入)
sudo systemctl restart rsyslog

```


## 注意事項
- 超過 7 天的日誌會自動刪除
- 每個檔案包含約 24 小時的資料
- 最新的備份（haproxy.log.1）保持未壓縮狀態，方便查看
- 實際壓縮會在檔案產生後的第二天進行