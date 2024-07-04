## 配置与部署

Embykeeper 可以通过 `docker` 部署, 您需 [安装 docker](https://yeasy.gitbook.io/docker_practice/install), 然后执行:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper
```

(`--net=host` 用于连接主机上的代理, 若您不需要可以忽略)

命令将会在 `embykeeper` 目录下生成模板 `config.toml` 文件 (您也可以从[这里](https://github.com/embykeeper/embykeeper/blob/main/config.example.toml)下载).

请您根据模板文件中的注释 (以`#`开头), 配置您的账户信息.

您也可以使用最小配置, 例如:

```toml
[[telegram]]
phone = "+8612109347899"

[[telegram]]
phone = "+8618830448246"

[[emby]]
url = "https://weiss-griffin.com:443"
username = "carrie19"
password = "s*D7MMCpS$"

[[emby]]
url = "https://mcfarland.com:8069"
username = "lopezchristopher"
password = "@11aOs4lp7"
```

<details>
<summary>查看更多可用配置的简要介绍 (代理, 群组监控, 自动水群等)</summary>

### 更多可用配置

<details>
<summary>查看只进行机器人签到的配置</summary>

```toml
[[telegram]]
phone = "+8612109347899"
```

</details>

<details>
<summary>查看只进行 Emby 模拟观看的配置</summary>

```toml
[[emby]]
url = "https://weiss-griffin.com:443"
username = "carrie19"
password = "s*D7MMCpS$"
```

</details>

若您需要连接代理, 还需要在 `config.toml` 中追加代理配置:

```toml
[proxy]
hostname = "127.0.0.1"
port = 1080
scheme = "socks5"
```

<details>
<summary>查看带代理的完整配置</summary>

```toml
[proxy]
hostname = "127.0.0.1"
port = 1080
scheme = "socks5"

[[telegram]]
phone = "+8612109347899"

[[emby]]
url = "https://weiss-griffin.com:443"
username = "carrie19"
password = "s*D7MMCpS$"
```

</details>

若您是[高级用户](https://github.com/embykeeper/embykeeper/wiki/%E5%8A%9F%E8%83%BD%E8%AF%B4%E6%98%8E-%E2%80%90-%E9%AB%98%E7%BA%A7%E7%94%A8%E6%88%B7)并希望开启群组监控与自动水群功能, 请调节 `[[telegram]]` 账户设置内的 `monitor` 和 `send` 选项.

<details>
<summary>查看带群组监控与自动水群的完整配置</summary>

```toml
[[telegram]]
phone = "+8612109347899"
send = false # 启用该账号的自动水群功能 (需要高级账号, 谨慎使用)
monitor = false # 启用该账号的自动监控功能 (需要高级账号)

[[emby]]
url = "https://weiss-griffin.com:443"
username = "carrie19"
password = "s*D7MMCpS$"
time = [120, 240] # 模拟观看的时长范围 (秒)
```

</details>

更多配置项详见 [Wiki](https://github.com/embykeeper/embykeeper/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6).

</details>

随后, 在命令行下执行命令:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper
```

您将被询问设备验证码以登录, 登录成功后, Embykeeper 将首先执行一次签到和保活, 此后每日进行一次签到和保活.

恭喜您！您已经成功部署了 Embykeeper.

## 后台运行

为了让 Embykeeper 长期后台运行, 您可以通过 `Ctrl + C`停止, 然后运行:

```bash
tmux
```

这将启动一个 `tmux` 终端, 您可以在该终端中重新运行上述命令, 并按 `Ctrl + B`, 松开再按 `D`, 以脱离 `tmux` 终端.

您随时可以通过运行:

```bash
tmux a
```

以重新连接到 `tmux` 终端.

## 版本更新

当您需要更新版本时, 您需要执行:

```bash
docker pull embykeeper/embykeeper
```

然后重新运行:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper
```

## 使用其他版本

当您需要使用旧版本 (例如`v1.1.1`) 时, 您需要执行:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper:v1.1.1
```

我们也提供 GitHub Container Registry (ghcr.io) 的镜像:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host ghcr.io/embykeeper/embykeeper
```

## 命令行参数

Embykeeper 支持多样化的[命令行参数](https://github.com/embykeeper/embykeeper/wiki/%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%8F%82%E6%95%B0).

当通过 Docker 部署时, 末尾的所有参数将被传递给 Embykeeper, 例如:

```bash
docker run -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper -I
```

将执行 `embykeeper -I`, 即启动时不立即执行一次签到和保活, 只启用每日计划任务.

## 修改程序源码, 并用 Docker 运行

Embykeeper 提供 `dev` 系列镜像, 您可以运行:

```bash
docker run -v $(pwd)/embykeeper-src:/src -v $(pwd)/embykeeper:/app --rm -it --net=host embykeeper/embykeeper:main-dev -I
```

这将在 `./embykeeper-src` 目录挂载源码, `./embykeeper` 目录挂载数据. 您可以直接修改 `./embykeeper-src` 中的源码, 重启容器后程序将据此运行.

例如, 只要您有基本的编程能力, 您就可以在 `./embykeeper-src/embykeeper/telechecker/bots` 中按照 [WIKI](https://github.com/embykeeper/embykeeper/wiki/%E5%8F%82%E4%B8%8E%E5%BC%80%E5%8F%91#%E6%AF%8F%E6%97%A5%E7%AD%BE%E5%88%B0%E7%AB%99%E7%82%B9) 提供的方式非常容易地新建一个站点的签到.

**提示**: 如果您需要更新 `dev` 系列构象, 您需要直接在 `./embykeeper-src/` 目录中使用 `git pull`.

欢迎您在实现签到器后, 通过 [Pull requests](https://github.com/embykeeper/embykeeper/pulls) 向 Embykeeper 分享你的成果.