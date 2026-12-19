# 前端部署

## Web／PWA

1. 准备你有权使用的前端静态文件，放入一个目录（网页入口应为 `index.html`；保留对应的静态资源、Web Manifest 和 Service Worker）。模板不会下载或生成这些文件。
2. 将后端接入专用容器网络；若尚无网络，可用 `docker network create hongguo-internal` 创建，再将后端容器加入并配置网络别名。网络已存在则复用，不要重复创建。
3. 从仓库根目录运行：

   ```sh
   cp deploy/.env.example deploy/.env
   # 修改 WEB_ROOT、BACKEND_NETWORK、BACKEND_ORIGIN
   cd deploy
   docker compose config --quiet
   docker compose up -d
   ```

4. NAS 本机默认打开 `http://127.0.0.1:9588/`。如需局域网访问，把 `WEB_BIND` 改为 NAS 的 LAN IP，并在防火墙上只允许家庭网段。**不要做路由器公网端口转发。** 生产或跨设备登录优先使用可信 HTTPS，终止 TLS 的网关应安全处理转发头，后端应启用安全 Cookie。局域网 HTTP 下 Service Worker 可能不可用。

验证：`curl -i http://127.0.0.1:9588/` 应看到网页，未登录访问 `curl -i http://127.0.0.1:9588/api/family/auth` 应返回 `401`。若返回 `502`，先检查容器网络、别名及端口；如果根路径返回 `403`，检查挂载目录是否存在 `index.html` 且容器可读。网页 `200` 不能替代登录和播放验证。

## Android TV

TV 端独立于静态网页。请从有权分发的渠道取得可配置服务地址的 Android TV 安装包；这里不附 APK。连接同一局域网，在应用「设置」填写 **Web 入口的完整源站地址**（不要追加 `/api/`），使用后端家庭账号登录。原地更新需同包名、同签名、版本号不回退；不要为绕过签名错误卸载现有应用。

用遥控器验收：登录 → 选集 → 自然播完 → 下一集起播，核对片尾与开头不弹菜单；方向键或确定键仍可主动唤出控制栏。缓存预取与媒体格式、客户端版本和后端能力有关。
