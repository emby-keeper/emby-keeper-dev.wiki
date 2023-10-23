## 配置与部署

您可以使用 [docker-compose](https://docs.docker.com/compose/install/standalone/) 部署 Embykeeper.

**注意**: 您需要先进行过 [通过 Docker 部署](https://github.com/embykeeper/embykeeper/wiki/Linux-Docker-%E9%83%A8%E7%BD%B2) 才能通过 Docker Compose 部署.

(这是由于首次登录会命令行请求两步验证码, 登录成功后会生成 `.session` 文件, 随后才能部署为 `docker-compose` 服务)

您应该已经运行了:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper
```

您需要新建一个文件 `docker-compose.yml`, 此时您的目录结构如下:

```bash
.
├── embykeeper
│   ├── config.toml
│   └── +xxxxx.session
└── docker-compose.yml
```

然后向 `docker-compose.yml` 写入:

```yaml
version: '3'
services:
  embykeeper:
    container_name: embykeeper
    image: embykeeper/embykeeper
    restart: unless-stopped
    volumes:
      - ./embykeeper:/app
    network_mode: host
  watchtower:
    container_name: watchtower
    image: containrrr/watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:rw
```

其中, [watchtower](https://github.com/containrrr/watchtower) 被用于自动更新版本.

然后运行以下命令以启动:

(**请注意**: `docker-compose` 命令会读取**当前路径**下的`docker-compose.yml`, 因此您需要先定位到 `docker-compose.yml` 所在的目录!)

```bash
docker-compose up -d
```

恭喜您！您已经通过 Docker Compose 成功部署了 Embykeeper.

您可以通过 `docker logs -f embykeeper` 或 `docker-compose logs -f embykeeper` 以查看最新日志.

## 版本更新

`watchtower` 将会自动更新版本镜像, 但您依然需要运行以下命令以完成更新:

```bash
docker-compose up -d
```

此时被 `watchtower` 更新的容器将自动重新创建并启动.

如果您没有使用 `watchtower`, 您需要执行:

```bash
docker pull embykeeper/embykeeper
docker-compose up -d
```

以拉取最新版本镜像, 并完成更新.

## 命令行参数

Embykeeper 支持多样化的[命令行参数](https://github.com/embykeeper/embykeeper/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%8F%82%E6%95%B0).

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
  watchtower:
    container_name: watchtower
    image: containrrr/watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:rw
```

以上配置将执行 `embykeeper -I`, 即启动时不立即执行一次签到和保活, 只启用每日计划任务.

## 与代理软件合用

若您需要与 `clash` 等代理软件合用, 参考 `docker-compose.yml` 为:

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
  watchtower:
    container_name: watchtower
    image: containrrr/watchtower
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:rw
  clash:
    container_name: clash
    image: dreamacro/clash-premium
    restart: unless-stopped
    volumes:
      - ./clash/config.yaml:/root/.config/clash/config.yaml
      - ./clash:/root/.config/clash/profiles
    network_mode: host
  yacd:
    container_name: yacd
    image: ghcr.io/haishanh/yacd:master
    restart: unless-stopped
    ports:
      - 8080:80
```
