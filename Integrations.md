# 外部服务

Crocyan 的外部服务都是按需启用的。建议先完成媒体库扫描和播放器登录，再逐项保存并测试连接。

网络代理在高级设置中按用途控制；GitHub 更新、TMDb 元数据、Telegram、AI 模型列表、Studio 模板和时间轴接口可以分别决定是否走代理。

## 服务总览

| 服务 | 主要用途 | 是否必须 |
| --- | --- | --- |
| TMDb | 电影、剧集、合集元数据和图片 | 建议配置 |
| MoviePilot | 缺失合集、追剧、演员订阅 | 按需 |
| Telegram | 任务、入库和升级通知 | 按需 |
| Trakt | 播放进度、实时状态和已看同步 | 按需 |
| AI | 识别、翻译、助手等功能 | 按功能启用 |

## TMDb

在元数据设置中填写 TMDb API Key，并选择需要下载的图片类型。TMDb 主要用于：

- 电影、剧集、季和分集资料；
- 海报、背景、剧照、演员图片和 Logo；
- 合集成员和缺失合集判断。

图片抓取可以分别选择缩略图和原图。修改后先保存设置，再运行媒体资源同步任务补齐已有条目。

## MoviePilot

在「智能服务 → MoviePilot」中填写容器可以访问的 MoviePilot v3 地址和 API_TOKEN。地址保留反向代理的路径前缀，不要额外拼接 /api/v1。

连接测试只读取接口，不创建订阅、不删除文件。连接成功后，可以按功能启用：

- 合集缺失检查和订阅；
- 剧集追更和缺集订阅；
- 演员订阅；
- 资源搜索与后续入库。

## Telegram

配置机器人 Token 和管理员身份后，Telegram 可以接收任务、入库、失败和升级通知。Token 属于敏感凭据，不要写入公开 Compose 文件或提交到 Git。

升级相关命令由 Telegram 管理员执行：/update 检查或发起更新，/update_status 查看更新状态。

## Trakt

> Crocyan uses Trakt but is not endorsed or certified by Trakt

Crocyan 使用 Trakt，但未获得 Trakt 的认可或认证。

授权前可阅读 [Crocyan 隐私政策](https://waynenet.github.io/Crocyan_Releases/privacy.html)，了解 Trakt 数据范围、授权中转、保存期限及解绑和删除方式。

每位用户在「用户中心 → 我的 Trakt」绑定自己的账号。默认使用内置公共应用和共享中转进行浏览器授权，无需配置环境变量；绑定后启用个人上传或回写并保存，管理员不再选择多个用户共用授权。

- 播放进度同步 start、pause、stop 和完成状态；
- 已看同步处理手动或自动标记；
- 播放不足 1% 时只保留本地状态，不发送 scrobble；
- 需要持续回写或重试失败事件时，在任务中心配置 Trakt 同步任务；
- 不同本地用户分别使用自己的 Trakt 令牌和观看记录；同一用户在多个设备播放时，Trakt 当前状态以该账号最近一次同步为准。

访问令牌、刷新令牌和授权状态仅保存在本实例数据库；中转只转交一次性授权码，不接触个人令牌或播放记录。令牌兑换、刷新和观看同步由本机直接请求 Trakt。

默认使用 `relay` 和内置共享中转，无需设置环境变量。需要替换应用或授权方式时，在容器环境变量中覆盖：

| 变量 | 用途 |
| --- | --- |
| `TRAKT_CLIENT_ID` | 自建 Trakt 应用的 Client ID |
| `TRAKT_AUTH_MODE` | 默认 `relay`；`device` 使用官方设备码，`pkce` 使用自建直连回调 |
| `TRAKT_RELAY_URL` | 自建中转的 HTTPS 根地址；其 `/trakt/callback` 需登记在同一应用中 |
| `TRAKT_REDIRECT_URI` | 仅 pkce：`https://实例域名/api/trakt/auth/callback`，需与应用登记地址完全一致 |

更换应用、模式或回调后需重新绑定；旧共享授权不迁移，已有观看记录保留。无需填写或分发 Client Secret。

## AI

AI 只初始化实际选择的提供商。需要识别、翻译或助手功能时，填写对应凭据并打开该功能；不使用 AI 时无需配置。

## 接入顺序建议

TMDb → 媒体库扫描 → MoviePilot → Telegram → Trakt / AI

每接入一个服务就执行一次连接测试和最小任务，便于从任务日志中定位问题。
