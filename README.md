# 来人快 App 服务器地址配置

`config.json` 是「来人快」安卓 App 与网页版的服务器地址配置源。

- `api`：当前主服务器地址（必须带 https://，不带结尾斜杠）
- `fallbacks`：备用地址数组，主地址探活失败时依次尝试
- `notice`：备注，仅人看
- `updatedAt`：更新时间

App 启动顺序：本地缓存地址 → 本仓库远程配置 → 内置默认地址，逐个请求 `/api/health` 探活，第一个能通的即采用并缓存。

**以后若 Railway 等平台更换了服务域名，只需修改本文件里的 `api` 字段并提交，所有已安装的 1.72.172 及以上版本会自动跟随，无需重新打包、无需用户手动安装。**

镜像地址（App 内置的三个读取入口）：

1. `https://cdn.jsdelivr.net/gh/caverzhai/lairenkuai-config@main/config.json`
2. `https://fastly.jsdelivr.net/gh/caverzhai/lairenkuai-config@main/config.json`
3. `https://raw.githubusercontent.com/caverzhai/lairenkuai-config/main/config.json`
