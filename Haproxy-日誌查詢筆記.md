# HAProxy 日誌查看指南

本文檔整理了查看和分析 HAProxy 日誌檔案的常用指令和方法。

## 基本查看指令

### 完整查看日誌
```bash
# 直接查看整個日誌檔
sudo cat /var/log/haproxy.log

# 使用 less 分頁查看（推薦用於大型日誌文件）
sudo less /var/log/haproxy.log
```

### 即時監控
```bash
# 即時查看日誌更新
sudo tail -f /var/log/haproxy.log
```

## 搜尋和過濾

### 關鍵字搜尋
```bash
# 基本搜尋
sudo grep "error" /var/log/haproxy.log

# 忽略大小寫搜尋
sudo grep -i "error" /var/log/haproxy.log

# 顯示關鍵字上下文
# A: 後2行，B: 前2行
sudo grep -A 2 -B 2 "error" /var/log/haproxy.log
```

### IP 地址搜尋
```bash
# 搜尋特定 IP
sudo grep "192.168.1.100" /var/log/haproxy.log
```

### URL 請求過濾
```bash
# 過濾特定 URL 請求
sudo grep -E "GET /api/v1/" /var/log/haproxy.log
```

## 時間相關過濾

### 按日期過濾
```bash
# 查看今天的日誌
sudo grep "$(date '+%b %d')" /var/log/haproxy.log

# 查看最近一小時的日誌
sudo tail -n 1000 /var/log/haproxy.log | grep "$(date -d '1 hour ago' '+%H:')"

# 查看特定時間段的日誌
sudo awk '$1 >= "2025-01-23T03:13" && $1 <= "2025-01-23T03:16"' /var/log/haproxy.log

```

## 壓縮日誌處理

### 查看壓縮日誌
```bash
# 查看壓縮的歷史日誌
zcat /var/log/haproxy.log.1.gz | less

# 搜尋壓縮檔中的內容
zgrep "error" /var/log/haproxy.log.*.gz

# 合併查看當前日誌和壓縮日誌
zcat /var/log/haproxy.log.*.gz | cat - /var/log/haproxy.log | grep "error"
```

# HAProxy 日誌層級搜尋指南

## HAProxy 日誌層級（從低到高）
1. debug
2. info
3. notice
4. warning
5. err/error
6. crit/critical
7. alert
8. emerg/emergency

## 搜尋 notice 以上層級的日誌

### # 使用 grep -E 搜尋多個關鍵字
```bash
sudo grep -E "\[(WARNING|ALERT|NOTICE|ERROR|CRIT|CRITICAL|EMERG|EMERGENCY)\]" /var/log/haproxy.log
```



### 特定時間範圍內的高層級日誌
```bash
# 今天的高層級日誌
sudo grep "$(date '+%b %d')" /var/log/haproxy.log |sudo grep -E "\[(WARNING|ALERT|NOTICE|ERROR|CRIT|CRITICAL|EMERG|EMERGENCY)\]" /var/log/haproxy.log
```

## 實用選項

### 顯示上下文
```bash
# 顯示匹配行的前後各2行
sudo grep -A 2 -B 2 -E "notice|warning|error|crit|critical|alert|emerg|emergency" /var/log/haproxy.log
```
### 限定查看幾筆(用查看壓縮檔語法舉例)
```bash
# 只看前 10 筆
zcat /var/log/haproxy.log.*.gz | cat - /var/log/haproxy.log | grep "error" | head -n 10

# 只看最後 10 筆
zcat /var/log/haproxy.log.*.gz | cat - /var/log/haproxy.log | grep "error" | tail -n 10

# 使用 head 指定任意筆數（例如 50 筆）
zcat /var/log/haproxy.log.*.gz | cat - /var/log/haproxy.log | grep "error" | head -n 50

# 使用 tail 指定任意筆數（例如最後 100 筆）
zcat /var/log/haproxy.log.*.gz | cat - /var/log/haproxy.log | grep "error" | tail -n 100

# 使用 sed 指定範圍（例如第 10-20 筆）
zcat /var/log/haproxy.log.*.gz | cat - /var/log/haproxy.log | grep "error" | sed -n '10,20p'
```
### 限定查看幾筆(用查看壓縮檔語法舉例)
```bash
# 針對特定時間 轉發到特定後端的筆數紀錄
sudo grep "\[20/Feb/2025:15:40:38" /var/log/haproxy.log | grep "qq_File_th/88Q00-W001:16007" | wc -l
```

## 實用技巧

1. 使用 `less` 的一些快捷鍵：
   - `f` - 向前滾動（類似 tail -f）
   - `g` - 跳到文件開頭
   - `G` - 跳到文件結尾
   - `/pattern` - 向下搜尋
   - `?pattern` - 向上搜尋
   - `n` - 下一個搜尋結果
   - `N` - 上一個搜尋結果
   - `q` - 退出

2. 使用 `grep` 的進階選項：
   - `-v` - 反向匹配（排除）
   - `-c` - 只顯示匹配行數
   - `-n` - 顯示行號
   - `-E` - 使用擴展正則表達式

## 注意事項

1. 確保有足夠的權限訪問日誌文件
2. 大型日誌文件建議使用 `less` 而不是 `cat`
3. 使用 `tail -f` 時記得適時終止（Ctrl+C）
4. 處理大量日誌時注意系統資源使用

---
