# Crocyan

> 把本地媒体文件整理成可检索、可播放、可持续维护的私人媒体库。

Crocyan 自带管理端和 Emby 协议兼容媒体服务。它负责媒体库、元数据、封面、用户权限与后台任务；电视、手机和桌面播放器通过媒体服务端口连接。

<div align="center">

<strong>文件进入库，客户端直接播</strong>

媒体文件 / STRM → 扫描与识别 → 元数据与图片 → 实体库 / 虚拟库 / 合集库 → Emby 客户端

</div>

## 先从这里开始

| 你的目标 | 推荐入口 | 你会完成什么 |
| --- | --- | --- |
| 第一次部署 | [快速开始](Quick-Start) | 启动容器、创建管理员、连接播放器 |
| 已有媒体目录 | [媒体库与播放](Library-Setup) | 挂载路径、扫描媒体、设置库权限 |
| 想要更好看的首页 | [封面生成](Cover-Generator) | 选择全局风格、生成静态或动态库封面 |
| 需要自动化 | [外部服务](Integrations) | 接入 TMDb、MoviePilot、Telegram、Trakt 或 AI |
| 准备升级 | [版本与升级](Upgrade) | 备份数据、更新应用包或 Docker 镜像 |

## Crocyan 负责什么

<table>
<tr>
<td width="33%"><strong>整理</strong><br>扫描实体媒体库，识别电影、剧集、季和分集，补齐元数据与图片。</td>
<td width="33%"><strong>组织</strong><br>用规则虚拟库、合集库和排序把内容整理成适合家人使用的入口。</td>
<td width="33%"><strong>播放</strong><br>通过独立的 Emby 协议服务提供浏览、搜索、详情、播放和进度。</td>
</tr>
<tr>
<td><strong>自动化</strong><br>用监控、任务中心、缺失合集订阅、追剧和演员订阅持续维护片库。</td>
<td><strong>个性化</strong><br>统一设置库封面风格、标题、字体、背景、角标和素材来源。</td>
<td><strong>可恢复</strong><br>任务日志、播放进度和应用内升级都保留可恢复的状态。</td>
</tr>
</table>

## 一条完整流程

1. 用 Docker Compose 启动 Crocyan 与 PostgreSQL。
2. 在管理端添加实体媒体库，填写容器内路径并执行扫描。
3. 等待识别和元数据补全；需要时启用实时监控。
4. 创建本地用户并分配媒体库可见范围。
5. 将播放器连接到媒体服务端口，浏览海报墙并开始播放。
6. 再按需要启用虚拟库、合集、通知、订阅、Trakt 或封面任务。

## 两个地址

| 用途 | 默认地址 | 说明 |
| --- | --- | --- |
| 管理端 | http://服务器地址:1000 | 设置、任务、用户和媒体库管理 |
| 媒体服务 | http://服务器地址:10000 | Emby 客户端登录、浏览和播放 |

媒体服务同时提供根路径和 /emby 前缀，客户端按自身要求选择。Crocyan 的媒体服务独立运行，不需要再部署 Emby Server。

## 继续阅读

- [常见问题](FAQ)
- [项目发布与升级说明](Upgrade)
- [Crocyan Releases](https://github.com/Crocyan/Crocyan_Releases)
