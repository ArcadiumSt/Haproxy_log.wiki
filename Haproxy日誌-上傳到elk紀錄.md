# Filebeat 與 Logstash 配置指南

以下是整理後的配置步驟，適合上傳至 GitHub：

## Logstash 配置 (ELK 伺服器)

### 1. 添加 Load Balancer 的 Redis Key

編輯 Logstash 配置文件：

```bash
nano /root/elk00/logstash/conf.d/logstash.conf
```

添加以下 Redis 輸入配置：

```ruby
redis {
    host => "10.116.175.172"
    port => 6379
    data_type => "list"
    key => "lb"
}
```

### 2. 添加 HAProxy 配置文件

```bash
nano /root/elk00/logstash/conf.d/haproxy.conf
```

配置內容：
```ini

filter {
  if [type] == "haproxy" {
    grok {
      match => { "message" => "%{TIMESTAMP_ISO8601:timestamp} %{HOSTNAME:hostname} %{WORD:program}\[%{NUMBER:pid}\]: \[%{WORD:logLevel}\]%{GREEDYDATA:log_content}" }   
    }
    date {
      match => [ "timestamp", "ISO8601" ]
      target => "@timestamp"
    }
    
    # 添加 [@metadata][env] 欄位
    # 如果您有 fields.env 欄位，可以使用以下方式
    if [fields][env] {
      mutate {
        add_field => { "[@metadata][env]" => "%{[fields][env]}" }
      }
    } else {
      # 如果沒有 fields.env，可以設置一個默認值
      mutate {
        add_field => { "[@metadata][env]" => "default" }  # 將 "default" 替換為您想要的默認環境名稱
      }
    }
    
    # 如果需要，可以添加其他欄位處理邏輯
    # 例如從被註解配置中提取的 hostname 和 category 處理
    if [fields][category] {
      mutate {
        add_field => { "category" => "%{[fields][category]}" }
      }
    } else {
      mutate {
        add_field => { "category" => "-" }
      }
    }
    
    # 可選：移除不需要的欄位
    mutate {
      remove_field => ["beat", "fields"]
    }
  }
}
```

### 3. 構建並更新 Logstash Docker 映像

```bash
cd /root/elk00/logstash
docker build -t logstash:03041000 .
# 然後在 Rancher 中更新服務
```

## Filebeat 配置 (Load Balancer 伺服器)

### 前置作業：DNS 配置 (若 DNS 不通)

```bash
sudo bash -c 'echo "DNS=8.8.8.8 8.8.4.4" >> /etc/systemd/resolved.conf'
sudo cat /etc/systemd/resolved.conf
sudo systemctl restart systemd-resolved
```

### 1. 安裝 Filebeat 5.2.1

```bash
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-5.2.1-linux-x86_64.tar.gz
tar xzvf filebeat-5.2.1-linux-x86_64.tar.gz
```

### 2. 修改 Filebeat 配置文件

```bash
sudo nano /root/filebeat-5.2.1-linux-x86_64/filebeat.yml
```

配置內容：
```ini
###################### Filebeat Configuration Example #########################

# This file is an example configuration file highlighting only the most common
# options. The filebeat.full.yml file from the same directory contains all the
# supported options with more comments. You can use it as a reference.
#
# You can find the full configuration reference here:
# https://www.elastic.co/guide/en/beats/filebeat/index.html

#=========================== Filebeat prospectors =============================

# Each - is a prospector. Most options can be set at the prospector level, so
# you can use different prospectors for various configurations.
# Below are the prospector specific configurations.

filebeat.prospectors:

#要趴送的日誌路徑
- input_type: log
  paths:   
    - /var/log/haproxy.log
  document_type: haproxy
  fields:
        category: "test"
  include_lines: ["\\[(NOTICE|WARNING|ALERT|ERROR|CRIT|CRITICAL|EMERG|EMERGENCY)\\]"]

#================================ General =====================================

# Optional fields that you can specify to add additional information to the
# output.
#把env改成專案名稱，用來區分測試站(t)前測(p)正式(f)
fields:
  env: f

#================================ Outputs =====================================

# Configure what outputs to use when sending the data collected by the beat.
# Multiple outputs may be used.

#----------------------------- Logstash output --------------------------------
#把locaalhost改成要打的redis機器的IP
#Redis的Port官方預設為6379
output.redis:
  enable: true
  hosts: ["10.116.55.66:6379"]
  key: ha

output.console:
  # Boolean flag to enable or disable the output module.
  enabled: false

  # Pretty print json event
  pretty: true

#================================ Logging =====================================
# 添加日誌配置
logging.level: debug
logging.to_files: true
logging.files:
  path: /root/filebeat-5.2.1-linux-x86_64/logs
  name: filebeat
  keepfiles: 7
  permissions: 0644

```

### 3. 創建 Filebeat 系統服務

```bash
sudo nano /etc/systemd/system/filebeat.service
```

服務配置內容：

```ini
[Unit]
Description=Filebeat sends log files to Logstash or directly to Elasticsearch.
Documentation=https://www.elastic.co/products/beats/filebeat

[Service]
ExecStart=/root/filebeat-5.2.1-linux-x86_64/filebeat -c /root/filebeat-5.2.1-linux-x86_64/filebeat.yml
Restart=always
User=root
WorkingDirectory=/root/filebeat-5.2.1-linux-x86_64
StandardOutput=journal
StandardError=journal
# 給予一些啟動時間，避免過快重啟
RestartSec=5
# 限制重啟次數，避免無限重啟
StartLimitInterval=0

[Install]
WantedBy=multi-user.target
```

### 4. 啟動 Filebeat 服務

```bash
sudo service filebeat start
sudo systemctl enable filebeat #重啟後自動啟動服務
```

## Filebeat 管理命令

### 修改配置文件

```bash
sudo nano /root/filebeat-5.2.1-linux-x86_64/filebeat.yml
```

### 服務管理

```bash
sudo systemctl daemon-reload  # 重載服務配置
sudo service filebeat restart # 重啟服務
sudo service filebeat status  # 查看服務狀態
sudo service filebeat stop    # 停止服務
```

### 日誌查看

```bash
sudo cat /root/filebeat-5.2.1-linux-x86_64/logs/filebeat
```

## 檔案大小查看

```bash
ls -lhS /root/filebeat-5.2.1-linux-x86_64/logs/filebeat
```

## 查看磁碟使用情況

```bash
df -h /root/filebeat-5.2.1-linux-x86_64/logs/filebeat
```

---
## 調整安裝位置 (非 root 使用者安裝)

### 調整檔案位置 (從其他使用者移到 root)

```bash
sudo cp -r /home/User66/filebeat-5.2.1-linux-x86_64 /root/
sudo chown -R root:root /root/filebeat-5.2.1-linux-x86_64
sudo chmod +x /root/filebeat-5.2.1-linux-x86_64/filebeat
```

### 重新載入並啟動服務

```bash
sudo systemctl daemon-reload
sudo systemctl start filebeat
```

### 查看服務狀態

```bash
sudo systemctl status filebeat
```

### 清理多餘檔案

如果服務狀態顯示為 active，可以刪除原始位置的檔案：

```bash
rm -rf /home/User66/filebeat-5.2.1-linux-x86_64
```