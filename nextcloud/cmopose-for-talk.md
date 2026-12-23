services:
  nextcloud-talk-hpb:
    image: ghcr.io/nextcloud-releases/aio-talk:latest
    container_name: nextcloud-talk-hpb
    restart: unless-stopped
    network_mode: host
    environment:
      - NC_DOMAIN=${NC_DOMAIN}
      - TALK_HOST=${TALK_HOST}
      - TALK_PORT=${TALK_PORT:-3478}
      - TURN_SECRET=${TURN_SECRET}
      - SIGNALING_SECRET=${SIGNALING_SECRET}
      - INTERNAL_SECRET=${INTERNAL_SECRET}
      # 如果你的服务器在云厂商 NAT 网关后（如阿里云/腾讯云内网 IP 绑定公网 EIP），取消下面这行注释并填入公网 IP：
      # - PUBLIC_IP=${PUBLIC_IP}
      # - MIN_PORT=${MIN_PORT}
      # - MAX_PORT=${MAX_PORT}

### .env
```
# 填入你的 Nextcloud 域名（不要带 https:// 和末尾斜杠）
NC_DOMAIN=app.example.com
TALK_HOST=talk.example.com
TALK_PORT=3478

# 请用 openssl rand -hex 32 生成三个不同的 64 位随机字符串替换下方占位符
TURN_SECRET=请替换为随机生成的64位密钥1
SIGNALING_SECRET=请替换为随机生成的64位密钥2
INTERNAL_SECRET=请替换为随机生成的64位密钥3

# 如果取消了 compose.yml 中 PUBLIC_IP 的注释，在这里填入服务器公网 IP
# PUBLIC_IP=1.2.3.4
# MIN_PORT=49152
# MAX_PORT=49252
```

```
• TCP 8081：供本机反向代理（Nginx / Caddy / Traefik）转发 /standalone-signaling/ 流量（若反代与 HPB 在同一台机器，无需对外网开放 8081）。
• TCP & UDP 3478：STUN / TURN 核心信令与中继端口。
• UDP 49152–65535：WebRTC 媒体流动态中继端口段（确保多人语音不卡顿、不单通）。
```


```
# 1. HTTP 自动跳转到 HTTPS
server {
    listen 80;
    listen [::]:80;
    server_name https://talk.example.com;

    return 301 https://$host$request_uri;
}

# 2. HTTPS 反向代理到 Talk HPB (8081端口)
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name https://yourdomain.com;

    # 替换为你的独立域名 SSL 证书路径（如 Let's Encrypt / Certbot 生成的路径）
    ssl_certificate /etc/letsencrypt/live/yourdomain.com;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com;

    # 基础 SSL 安全参数
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    # 反向代理核心规则（支持 WebSocket 长连接）
    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_http_version 1.1;

        # 关键：必须保留 Upgrade 和 Connection 头，否则信令 WebSocket 握手会失败
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";

        # 传递真实客户端信息
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # 延长超时时间，防止语音通话期间长连接被 Nginx 主动断开
        proxy_read_timeout 86400s;
        proxy_send_timeout 86400s;
    }
}

```


登录 Nextcloud 管理员账号，进入右上角头像 → 管理设置（Administration settings）→ 左侧菜单找到 Talk，按下面三组参数依次填入并保存即可。
假设你为 Talk HPB 分配的独立域名为 https://yourdomain.com（请替换为你的实际域名，注意区分哪些框需要带 https://，哪些不带）：

一、STUN 服务器（STUN servers）

• 服务器地址：talk.example.com
  • 注意：纯域名加端口，不要加 http:// 或 https://。

二、TURN 服务器（TURN servers）

点击添加 TURN 服务器，按以下四项填写：
• 协议选择（下拉框）：选 turn:（不要选 turns:，因为容器里的 coturn 默认走 3478 端口非 TLS 加密，而 WebRTC 媒体流本身已通过 DTLS/SRTP 加密）。
• 服务器地址：https://talk.example.com
• 密钥（Secret）：填入你 .env 文件中生成的 TURN_SECRET 的值。
• 传输协议（Protocols）：勾选 UDP 和 TCP（UDP and TCP）。
• 自检操作：填完后点击输入框右侧的测试图标（双向箭头/刷新图标），出现绿色对勾 ✅ 即表示 STUN/TURN 穿透已通。

三、高性能后端 / 信令服务器（High-performance backend）

点击添加高性能后端，按以下两项填写：
• 信令服务器 URL：https://talk.example.com
  • 注意：这里必须带 https://；因为前面 Nginx 配置里是直接用根路径 location / 反代到 8081 端口，所以末尾不要加 /standalone-signaling。
• 共享密钥（Shared secret）：填入你 .env 文件中生成的 SIGNALING_SECRET 的值。
• 验证 TLS 证书：保持勾选（因为你已在 Nginx 配好了正式 HTTPS 证书）。
• 自检操作：填完后同样点击右侧的测试图标，提示版本号并出现绿色对勾 ✅ 即代表信令服务对接成功。



