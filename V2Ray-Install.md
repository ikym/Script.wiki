---
title: V2Ray安裝
date: 2016-10-12
tags: V2Ray
---

`V2Ray` 是類似於 `Shadowsocks` 的代理軟件,可以實現科學的 `Internet` 訪問.通常稱為GFW.與 `SS` 和 `SSR` 相比,`V2Ray` 更強大,並且不太可能被 `GFW` 阻止.

<!-- more -->

## 安裝 `V2Ray`

```
bash <(curl -L -s https://install.direct/go.sh)
```

安裝完成提示如下：

```
Installing V2Ray v3.14 on x86_64
Downloading V2Ray.
% Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
Dload  Upload   Total   Spent    Left  Speed
100   608    0   608    0     0   2229      0 --:--:-- --:--:-- --:--:--  2235
100 8482k  100 8482k    0     0  2501k      0  0:00:03  0:00:03 --:--:-- 2813k
Extracting V2Ray package to /tmp/v2ray.
Archive:  /tmp/v2ray/v2ray.zip
  creating: /tmp/v2ray/v2ray-v3.14-linux-64/
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/geoip.dat  
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/geosite.dat  
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/readme.md  
  creating: /tmp/v2ray/v2ray-v3.14-linux-64/systemd/
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/systemd/v2ray.service  
  creating: /tmp/v2ray/v2ray-v3.14-linux-64/systemv/
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/systemv/v2ray  
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/v2ctl  
  extracting: /tmp/v2ray/v2ray-v3.14-linux-64/v2ctl.sig  
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/v2ray  
  extracting: /tmp/v2ray/v2ray-v3.14-linux-64/v2ray.sig  
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/vpoint_socks_vmess.json  
  inflating: /tmp/v2ray/v2ray-v3.14-linux-64/vpoint_vmess_freedom.json  
PORT:15875
UUID:e2edb465-a814-4124-bb33-1fb4991194df
Created symlink from /etc/systemd/system/multi-user.target.wants/v2ray.service to /etc/systemd/system/v2ray.service.
V2Ray v3.14 is installed.
```

> 正常情況：執行上述安裝命令後，將顯示該帳戶的密鑰信息 “Port” 和 “ UUID”

> 錯誤條件：可能會出現 `bash:cur: command not found` 的錯誤消息.解決方法是執行 `apt-get install curl` 最後執行 `V2Ray` 安裝命令 `bash <（curl -L -s https：//install.direct/go.sh）`

## 配置 `V2Ray`

安裝完成後,您需要配置服務器和客戶端以使用它.配置文件位於 `/etc/v2ray/config.json` 中：

```
{
  "inbounds": [{
    "port": 15875,
    "protocol": "vmess",
    "settings": {
      "clients": [
        {
          "id": "e2edb465-a814-4124-bb33-1fb4991194df",
          "level": 1,
          "alterId": 64
        }
      ]
    }
  }],
  "outbounds": [{
    "protocol": "freedom",
    "settings": {}
  },{
    "protocol": "blackhole",
    "settings": {},
    "tag": "blocked"
  }],
  "routing": {
    "rules": [
      {
        "type": "field",
        "ip": ["geoip:private"],
        "outboundTag": "blocked"
      }
    ]
  }
}
```

描述：

 - ID：需要與客戶端的配置一致

配置完成後，重新啟動 `V2ray`

## 相關命令

首次安裝完成後 `V2Ray` 不會自動啟動,您需要手動運行上述啟動命令.在已經運行 `V2Ray` 的 `VPS` 上再次執行安裝腳本.安裝腳本將自動停止 `V2Ray` 進程,升級 `V2Ray` 程序,然後自動運行 `V2Ray` .在升級過程中不會修改配置文件.

```
## start up

systemctl start v2ray

## stop

systemctl stop v2ray

## Restart

systemctl restart v2ray
```

Enjoy