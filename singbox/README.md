nginx 占用 443 端口

stream {
    # 根据 TLS 握手的 SNI 域名决定转发去向
    map $ssl_preread_server_name $backend_name {
        # 1. 如果是你的 Reality 伪装域名，直接透传给 sing-box
        example.com    singbox_reality;

        # 2. 如果是你的真实网站域名，转发给本地的 Nginx 网站
        your-domain.com  nginx_web;

        # 3. 兜底规则：其他未知域名或直接扫 IP 的流量，转给真实网站更自然
        default          nginx_web;
    }

    upstream singbox_reality {
        server 127.0.0.1:10443;
    }

    upstream nginx_web {
        server 127.0.0.1:18443;
    }

    server {
        listen 443 reuseport;
        listen [::]:443 reuseport;

        # 开启 SNI 预读（不解密流量，只读取明文域名）
        ssl_preread on;
        proxy_pass $backend_name;

        # 防止长连接空闲断开
        proxy_connect_timeout 5s;
        proxy_timeout 1h;
    }
}

```
Ubuntu / Debian
apt install -y libnginx-mod-stream
CentOS / RHEL / Rocky / AlmaLinux
dnf install -y nginx-mod-stream


./sing-box check -c config.json
./sing-box run -c config.json
```

config.json
```
{
  "inbounds": [
    {
      "type": "vless",
      "listen": "127.0.0.1",
      "listen_port": 10443,
      "users": [
        {
          "uuid": "YOUR_UUID",
          "flow": "xtls-rprx-vision"
        }
      ],
      "tls": {
        "enabled": true,
        "server_name": "apple.com",
        "reality": {
          "enabled": true,
          "handshake": {
            "server": "apple.com",
            "server_port": 443
          },
          "private_key": "YOUR_PRIVATE_KEY",
          "short_id": ["YOUR_SHORT_ID"]
        }
      }
    }
  ],
  "outbounds": [
    {
      "type": "direct",
      "tag": "direct"
    }
  ]
}
```

# 0. 用户
sing-box generate uuid

# 1. 生成密钥对（会输出 PrivateKey 和 PublicKey 两行）
sing-box generate reality-keypair

# 2. 生成 short_id（随机生成 8 位十六进制字符，例如 a1b2c3d4）
sing-box generate rand --hex 4

