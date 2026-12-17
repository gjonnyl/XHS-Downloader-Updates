<p align="center"><img src="docs/readme-banner.svg" width="100%" alt="XHS Downloader iOS · 下载与更新中心"></p>

<h1 align="center">小红书下载助手 · iOS</h1>
<p align="center">把想留住的内容，整理成自己的收藏。</p>
<p align="center"><a href="https://github.com/gjonnyl/XHS-Downloader-Updates/releases">查看公开发行版</a> · <a href="#安装指南">安装指南</a> · <a href="#更新怎么检查">检查更新</a></p>

## 从一条分享链接，到一份有条理的收藏

复制分享链接，打开助手解析。先看笔记内容和媒体预览，再勾选想保存的图片、视频或受支持的 Live 资源。支持批量解析与保存，也可以从下载记录回查原笔记，不必再挨个翻找链接。

| 页面 | 你可以做什么 |
| :--- | :--- |
| **解析** | 粘贴分享链接，预览笔记和媒体；查看作者主页，勾选要保存的资源。 |
| **下载** | 查找下载记录，长按滑动连续多选；查看笔记和本地媒体大小，点原链接即可复制。 |
| **浏览** | 在列表与图文模式间切换，在已支持的页面下拉刷新；浏览当前账号有权限查看的内容。 |
| **设置** | 管理主题、缓存和空间；在「关于」里查看当前版本并手动检查更新。 |

### 最新版：iOS 1.0.4 · Build 104

[下载 1.0.4 自签包与校验文件](https://github.com/gjonnyl/XHS-Downloader-Updates/releases/tag/ios-v1.0.4)

- **浏览与分页。** 改进关注、收藏、笔记和评论的分页处理；切换账号时取消旧任务，避免混入上一个账号的结果。
- **笔记详情收藏。** 可以在详情页发起收藏，操作后重新读取网页状态，未确认时不显示成功。
- **更醒目的导航。** 更新四项底栏的单马尾双态图标。

构建与离线回归已通过；长列表读取完整性和真机安装尚未验证。Android 不在本次公开发行范围。

### 1.0.3 的改进

- **下载记录更好找。** 选择模式下可连续多选，列表汇总本地媒体大小，详情页也能查看单个资源的本地大小。点原链接后，原位置会显示「✓ 已复制」。
- **浏览操作更顺手。** 列表模式支持长按多选；支持的页面从顶部下拉到阈值、松手后刷新，减少误触。关注页不使用这套刷新与多选行为。
- **可以选择网页显示方式。** 内置网页可切换浏览器标识和内容模式，实际网页内核仍是 WebKit。该设置不改变下载器的默认请求标识。

混搭图标工作台仍在试装和验收，不列入本页正式版功能。

## 安装指南

1. 打开 [Releases](https://github.com/gjonnyl/XHS-Downloader-Updates/releases)，选择已发布的 iOS 版本，下载最新标签页 **Assets** 区的 `.ipa`，并下载 `SHA256SUMS.txt`。GitHub 自动生成的 **Source code** ZIP 只是这个公开下载仓库的快照，不是 App 源码，也不是安装包。
2. 建议先核对 SHA-256。Windows PowerShell 可用 `Get-FileHash -Algorithm SHA256 .\你的安装包.ipa`；核对输出和校验文件中同名 IPA 的散列。
3. **这是未签名 IPA，不能直接点开安装，也不是 App Store 版本。** 请用你信任的自签工具签名后安装，目标为 iOS 16 及以上。需要系统分享入口或桌面小组件时，请在签名时保留并签署相应扩展。覆盖安装前建议备份，保持签名方式及 App 标识一致。
4. 首次启动后先试一条获授权的分享链接，确认能解析和预览，再尝试批量保存。

## 更新怎么检查

App 启动后会在后台检查；也可在「设置 → 关于」手动点「检查更新」。只有线上构建号高于本机才提示更新，下载仍需前往 Release 页面。未签名 IPA 不会在 App 内静默安装。

| 入口 | 用途 |
| :--- | :--- |
| [公开 Releases](https://github.com/gjonnyl/XHS-Downloader-Updates/releases) | 查看版本说明、IPA 与校验文件。 |
| [版本清单](version.json) | App 读取构建号、更新说明和下载地址。 |
| [jsDelivr](https://cdn.jsdelivr.net/gh/gjonnyl/XHS-Downloader-Updates@main/version.json) / [GitHub Raw](https://raw.githubusercontent.com/gjonnyl/XHS-Downloader-Updates/main/version.json) | 两个更新节点。CDN 有缓存，新包与提示可能不会同时出现。 |

> 这个公开仓库只做下载和更新，不包含应用源码。项目与小红书平台无官方隶属关系。只保存你自己拥有或已获授权的内容；请勿公开提交 Cookie、令牌、含个人资料的截图或网络抓包。关注、评论等页面的读取结果受登录权限和网页变化影响，不保证每一项都能获取。
