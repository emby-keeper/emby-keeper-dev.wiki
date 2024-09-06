## 配置与部署

您可以使用 [docker-compose](https://docs.docker.com/compose/install/standalone/) 部署 Embykeeper.

**注意**: 您需要先进行过 [通过 Docker 部署](https://github.com/zetxtech/embykeeper/wiki/Linux-Docker-%E9%83%A8%E7%BD%B2) 才能通过 Docker Compose 部署.

(这是由于首次登录会命令行请求两步验证码, 登录成功后会生成 `.login` 文件, 随后才能部署为 `docker-compose` 服务)

您应该已经运行了:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper
```

您需要新建一个文件 `docker-compose.yml`, 此时您的目录结构如下:

```bash
.
├── embykeeper
│   ├── config.toml
│   └── +xxxxx.login
└── docker-compose.yml
```

然后向 `docker-compose.yml` 写入:

```yaml
version: '3'
services:
  embykeeper:
    container_name: embykeeper
    image: embykeeper/embykeeper
    command: '-I'
    restart: unless-stopped
    volumes:
      - ./embykeeper:/app
    network_mode: host
```
(`network_mode: host` 用于连接主机上的代理, 若您不需要可以忽略)

然后运行以下命令以启动:

(**请注意**: `docker-compose` 命令会读取**当前路径**下的`docker-compose.yml`, 因此您需要先定位到 `docker-compose.yml` 所在的目录!)

```bash
docker-compose up -d
```

恭喜您！您已经通过 Docker Compose 成功部署了 Embykeeper.

您可以通过 `docker logs -f embykeeper` 或 `docker-compose logs -f embykeeper` 以查看最新日志.

## 版本更新

您需要在 `docker-compose.yml` 所在目录执行:

```bash
docker pull embykeeper/embykeeper
docker-compose up -d
```

以拉取最新版本镜像, 并完成更新.

## 使用其他版本

当您需要使用旧版本 (例如`v1.1.1`) 时, 您需要使用:

```yaml
version: '3'
services:
  embykeeper:
    container_name: embykeeper
    image: embykeeper/embykeeper:v1.1.1
    ....
```

我们也提供 GitHub Container Registry (ghcr.io) 的镜像:

```yaml
version: '3'
services:
  embykeeper:
    container_name: embykeeper
    image: ghcr.io/embykeeper/embykeeper
    ...
```

## 命令行参数

Embykeeper 支持多样化的[命令行参数](https://github.com/zetxtech/embykeeper/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%8F%82%E6%95%B0).

当通过 Docker Compose 部署时, 您需要通过修改 `docker-compose.yml` 中的 `command` 项, 从而调整命令行参数, 例如:

```yaml
version: '3'
services:
  embykeeper:
    container_name: embykeeper
    image: embykeeper/embykeeper
    command: '-I'
    restart: unless-stopped
    volumes:
      - ./embykeeper:/app
    network_mode: host
```

以上配置将执行 `embykeeper -I`, 即启动时不立即执行一次签到和保活, 只启用每日计划任务.

## 修改程序源码, 并用 Docker Compose 运行

Embykeeper 提供 `dev` 系列镜像, 您需要新建一个文件 `docker-compose.yml`:

```yaml
version: '3'
services:
  embykeeper:
    container_name: embykeeper
    image: embykeeper/embykeeper:main-dev
    command: '-I'
    restart: unless-stopped
    volumes:
      - ./embykeeper:/app
      - ./embykeeper-src:/src
    network_mode: host
```
(`network_mode: host` 用于连接主机上的代理, 若您不需要可以忽略)

然后运行:

```bash
docker-compose up -d
```

这将在 `./embykeeper-src` 目录挂载源码, `./embykeeper/app` 目录挂载数据. 您可以直接修改 `./embykeeper-src` 中的源码, 重启容器后程序将据此运行.

例如, 只要您有基本的编程能力, 您就可以在 `./embykeeper-src/embykeeper/telechecker/bots` 中按照 [WIKI](https://github.com/zetxtech/embykeeper/wiki/%E5%8F%82%E4%B8%8E%E5%BC%80%E5%8F%91#%E6%AF%8F%E6%97%A5%E7%AD%BE%E5%88%B0%E7%AB%99%E7%82%B9) 提供的方式非常容易地新建一个站点的签到.

**提示**: 如果您需要更新 `dev` 系列构象, 您需要直接在 `./embykeeper-src/` 目录中使用 `git pull`.

欢迎您在实现签到器后, 通过 [Pull requests](https://github.com/zetxtech/embykeeper/pulls) 向 Embykeeper 分享你的成果.