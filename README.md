# 小红书下载助手 · 更新配置

这个公开仓库只放更新清单及经批准发布的安装包，不含应用源码。

- 客户端读取 [version.json](version.json)，通过整数 build 比较版本。
- 先在 Releases 发布可公开下载的安装包，验证访客可以打开并下载，再更新 version.json。
- build 必须递增；force_update 默认 false。确认下载页及安装包可用后再考虑强制更新。
- 当前 1.0.0 / 100 是更新服务基线，不表示已发布新的安装包。示例版本不能直接写入线上清单。
- jsDelivr 有缓存；发布后分别验证 CDN 与 GitHub Raw，不要把 CDN 延迟当作客户端故障。
