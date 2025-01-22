
# HAProxy 日誌格式配置指南

## 日誌格式類型

HAProxy 提供兩種主要的日誌格式配置，分別適用於不同場景：

### 1. 基礎格式（適用於 TCP 模式）

```haproxy
log-format "%ci:%cp [%t] %ft %b/%s %T %ST %B %ts %ac/%fc/%bc/%sc/%rc %sq/%bq"
```


### 2. 詳細格式（適用於 HTTP 模式）

```haproxy
log-format "%ci:%cp [%tr] %ft %b/%s %Tq/%Tw/%Tc/%Tr/%Tt %ST %B %CC %CS %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %hr %hs %{+Q}r %sslv %sslc %{+Q}H %{+Q}CC %{+Q}CS"
```


### 3. 更詳細格式（適用於 HTTP 模式更詳細紀錄）
```haproxy
# 定義要捕獲的 headers
capture request header Host len 64
capture request header User-Agent len 128
capture request header Referer len 128
capture request header X-Forwarded-For len 64
```

### 日誌格式設定
```haproxy
# 完整的日誌格式設定
log-format "%ci:%cp [%t] %ft %b/%s %T/%Tw/%Tc/%Tr/%Ta %ST %B %CC %CS %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %hr %hs %{+Q}r %[ssl_fc_protocol] %[ssl_fc_cipher] %[ssl_fc_alpn] %sslv %sslc %{+Q}H %{+Q}CC %{+Q}CS %{+Q}HQ %[capture.req.hdr(1)] %[capture.req.hdr(2)] %[capture.req.hdr(3)] %[capture.req.hdr(4)]"
```

## 日誌範例

### 基礎格式日誌
```
10.0.1.2:43125 [06/Feb/2024:12:12:09.123] tcp-in backend1/server1 1234 CD 1435 -- 1/2/1/1/0 0/0
```

### 詳細格式日誌
```
192.168.1.10:52365 [06/Feb/2024:12:12:09.123] http-in web-backend/web1 0/12/1/23/36 CD 2048 1/1 200 1/2/1/1/0 0/0 1/2 "GET /index.html HTTP/1.1" TLSv1.2/ECDHE-RSA-AES256 "Host: example.com" "session=123" "server=node1"
```
### 詳細格式日誌 (更詳細的版本)
```
11.11.84.167:9820 [22/Jan/2025:19:14:31.050] web_frontend mtpre/web1 22/Jan/2025:11:14:31 +0000/0/1/18/461 200 956568 - - ---- 40/40/0/0/0 0/0 {mm19t.qiabbkj.com|Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36|https://xxxxx.xxxxx.com/xxx/aspx/MainMenu.aspx|100.206.203.240} "GET /video/happy/KK/520.mp4 HTTP/1.1" - - - - - "Self-1" "" "" "" Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36 https://xxxxx.xxxxx.com/xxx/aspx/MainMenu.aspx 100.206.203.240 -
```

## 參數說明

### tcp基礎格式參數
| 參數 | 說明 | 範例值 |
|------|------|--------|
| %ci:%cp | 客戶端 IP 和端口 | 192.168.1.10:52365 |
| %t | 日期時間 | Feb  6 12:12:09 |
| %ft | 前端名稱 | tcp-frontend |
| %b/%s | 後端/伺服器名稱 | backend1/server1 |
| %T | 總會話持續時間（毫秒） | 1234 |
| %ST | 會話狀態 | CD (連接完成) |
| %B | 傳輸的總位元組數 | 1435 |
| %ts | 終止狀態 | -- |
| %ac/%fc/%bc/%sc/%rc | 連接計數 | 1/2/1/1/0 |
| %sq/%bq | 伺服器/後端隊列 | 0/0 |

### http詳細格式額外參數
| 參數 | 說明 | 範例值 |
|------|------|--------|
| %tr | 請求接收時間 | [06/Feb/2024:12:12:09.123] |
| %Tq/%Tw/%Tc/%Tr/%Tt | 詳細時間分解 | 0/12/1/23/36 |
| %CC/%CS | 客戶端/伺服器連接狀態 | 1/1 |
| %tsc | 終止狀態碼 | 200 |
| %hr/%hs | HTTP 請求/響應速率 | 1/2 |
| %{+Q}r | HTTP 請求行 | "GET /index.html HTTP/1.1" |
| %sslv/%sslc | SSL 版本/加密套件 | TLSv1.2/ECDHE-RSA-AES256 |
| %{+Q}H | HTTP 請求頭 | "Host: example.com" |
| %{+Q}CC/%{+Q}CS | 捕獲的請求/響應 Cookie | "session=123"/"server=node1" |


### HAProxy 日誌格式參數說明 (更詳細版本)
| 參數 | 說明 | 範例值 |
|------|------|--------|
| %ci:%cp | 客戶端 IP 和端口 | 11.11.84.167:9820 |
| %tr | 請求接收時間 | [22/Jan/2025:19:14:31.050] |
| %ft | 前端名稱 | web_frontend |
| %b/%s | 後端名稱/伺服器名稱 | mtpre/web1 |
| %T/%Tw/%Tc/%Tr/%Ta | 詳細時間分解 | 22/Jan/2025:11:14:31 +0000/0/1/18/461 |
| %ST | HTTP 狀態碼 | 200 |
| %B | 傳輸位元組數 | 956568 |
| %ac/%fc/%bc/%sc/%rc | 連接計數器 | 40/40/0/0/0 |
| %sq/%bq | 隊列狀態 | 0/0 |
| %{+Q}H | 捕獲的 Host header | mm19t.qiabbkj.com |
| %{+Q}UA | User-Agent | Mozilla/5.0... |
| %{+Q}RU | Referer URL | https://xxxxx.xxxxx.com/xxx/aspx/MainMenu.aspx |
| %{+Q}XFF | X-Forwarded-For | 100.206.203.240 |
| %r | HTTP 請求行 | GET /video/happy/KK/520.mp4 HTTP/1.1 |
| %sslv | SSL 版本 | - |
| %sslc | SSL 伺服器名稱 | Self-1 |

## 時間參數詳解
- %Tq：請求在隊列中的時間
- %Tw：等待後端連接的時間
- %Tc：連接建立時間
- %Tr：後端響應時間
- %Tt：總處理時間

## 配置範例

```haproxy
defaults
    log global
    # 使用基礎格式
    log-format "%ci:%cp [%t] %ft %b/%s %T %ST %B %ts %ac/%fc/%bc/%sc/%rc %sq/%bq"

frontend http_front
    mode http
    # 使用詳細格式
    log-format "%ci:%cp [%tr] %ft %b/%s %Tq/%Tw/%Tc/%Tr/%Tt %ST %B %CC %CS %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %hr %hs %{+Q}r %sslv %sslc %{+Q}H %{+Q}CC %{+Q}CS"

frontend http_fromt_443
    mode http
    # 使用更詳細格式
    capture request header Host len 64
    capture request header User-Agent len 128
    capture request header Referer len 128
    capture request header X-Forwarded-For len 64

    log-format "%ci:%cp [%t] %ft %b/%s %T/%Tw/%Tc/%Tr/%Ta %ST %B %CC %CS %tsc %ac/%fc/%bc/%sc/%rc %sq/%bq %hr %hs %{+Q}r %[ssl_fc_protocol] %[ssl_fc_cipher] %[ssl_fc_alpn] %sslv %sslc %{+Q}H %{+Q}CC %{+Q}CS %{+Q}HQ %[capture.req.hdr(1)] %[capture.req.hdr(2)] %[capture.req.hdr(3)] %[capture.req.hdr(4)]"


```

## 使用建議

### TCP 模式適用場景
- 簡單的 TCP 代理服務
- 需要基本連接信息的場景
- 資源受限的環境

### HTTP 模式適用場景
- Web 應用負載均衡
- 需要詳細請求分析
- 性能監控和故障排查
- 安全審計需求

## 注意事項
1. 日誌格式的選擇會影響系統性能
2. 詳細格式會產生更大的日誌文件
3. 建議根據實際需求選擇合適的格式
4. 定期進行日誌輪替以管理磁盤空間

---
*註：基於 HAProxy 2.8.5 版本*




































































































