# 版本与升级

Crocyan 有两种升级路径：应用内增量升级和 Docker 镜像升级。它们解决的问题不同。

## 应用内增量升级

管理端的版本管理页面会从 Crocyan_Releases 检查正式版本，显示发布说明并下载应用包。下载后会校验清单和 SHA-256，再切换版本、重启后端并执行健康检查；失败时恢复原版本。

应用内升级不替换 Docker 基础镜像，也不需要把 Docker Socket 暴露给容器。

Telegram 管理员可以使用：

    /update
    /update_status

## Docker 镜像升级

当发布说明要求更新基础镜像、Python 运行时或系统组件时，在部署目录执行：

    docker compose pull
    docker compose up -d

升级后确认管理端和媒体服务都能访问，再检查任务中心和播放器登录。

## 升级前检查

正式镜像与在线更新包 `bootstrap.tar.gz` 使用同一份 Linux amd64、CPython 3.14 编译产物；编译只发生在构建时。Python 或系统架构不匹配时应先更新基础镜像。

- 备份 /config 持久化目录；
- 备份 PostgreSQL 数据卷；
- 阅读 [Crocyan_Releases](https://github.com/Waynenet/Crocyan_Releases) 的发布说明；
- 确认容器内路径和资源目录仍然可写；
- 生产环境保留可回滚的 Compose 文件和镜像标签。

## 升级后检查

1. 管理端版本页显示目标版本。
2. 媒体库列表和用户权限正常。
3. 播放器可以登录并打开一部影片。
4. 任务中心没有持续失败的启动任务。
5. 应用内升级失败时，查看升级日志并保留原版本目录。
