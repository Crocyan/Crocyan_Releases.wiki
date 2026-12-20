# 快速开始

这条路径适合第一次部署 Crocyan，或者想先把已有本地视频接入播放器。先完成基础链路，再配置外部服务。

## 1. 准备环境

- Docker 和 Docker Compose。
- 一个持久化的 /config 目录。
- 一个 PostgreSQL 数据卷。
- Crocyan 容器能够读取的媒体目录。
- TMDb API Key（建议配置，用于元数据与图片补全）。

媒体目录要映射进容器；后续在 Crocyan 表单中填写的是容器路径，例如 /media/movies，不是宿主机路径。

## 2. 启动 Crocyan

创建 `docker-compose.yml`，最小结构如下，镜像版本和媒体路径按自己的环境替换：

    services:
      crocyan:
        image: crocyan/crocyan:latest
        ports:
          - "10000:10000"
        volumes:
          - ./config:/config
          - /path/to/media:/media
        environment:
          DB_HOST: db
          DB_PORT: "5432"
          DB_USER: crocyan
          DB_PASSWORD: crocyan
          DB_NAME: crocyan
          TZ: Asia/Shanghai
          # 可选：指定管理员账号和密码，以下两项需成对启用
          # CROCYAN_ADMIN_USERNAME: admin
          # CROCYAN_ADMIN_PASSWORD: "替换为自己的强密码"
        depends_on:
          db:
            condition: service_healthy

      db:
        image: postgres:18
        environment:
          POSTGRES_USER: crocyan
          POSTGRES_PASSWORD: crocyan
          POSTGRES_DB: crocyan
        volumes:
          - postgres_data:/var/lib/postgresql
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -U crocyan -d crocyan"]
          interval: 10s
          timeout: 5s
          retries: 5

    volumes:
      postgres_data:

    networks:
      default:
        driver: bridge

网页媒体库、管理 API 与媒体服务在容器内共用 `10000` 端口。如需使用其他外部端口，只改映射左侧的宿主机端口。例如，使用 `"18080:10000"` 时，浏览器和播放器均连接 `http://服务器地址:18080`。

在同一目录启动：

    docker compose up -d

## 3. 完成首次登录

打开 http://服务器地址:10000。首次启动没有管理员时，初始化口令会写入：

    /config/media_server_init_password.txt

也可以在启动容器时成对设置 CROCYAN_ADMIN_USERNAME 和 CROCYAN_ADMIN_PASSWORD。登录后立即修改或确认管理员凭据，再创建给播放器使用的本地用户。

## 4. 建立第一座媒体库

1. 打开媒体服务设置，新增电影或剧集媒体库。
2. 填写容器内路径，例如 /media/movies。
3. 保存后执行扫描。
4. 在任务中心确认扫描、识别和图片任务完成。
5. 登录后根路径打开网页媒体库；浏览器直接播放 MP4 / WebM。按示例部署时，Emby 播放器连接 http://服务器地址:10000/emby。若调整了端口映射，请使用对应的宿主机端口。

播放器账号由 Crocyan 管理，不需要 Emby Server 的账号同步。

## 5. 基础链路通过后再配置

- TMDb：用于影片资料及图片补全。
- MoviePilot：用于订阅和缺失资源处理。
- Telegram：用于通知和管理命令。
- Trakt：用于播放状态和已看记录同步。
- AI：仅在需要相应的识别、翻译或助手功能时配置。

遇到问题时，先看任务中心的失败日志，再按[常见问题](FAQ)排查路径、权限和端口。
