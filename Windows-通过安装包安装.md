## 说明

该安装方式适用于不需要频繁更新的情况, 例如稳定版本.

若您需要更新版本, 推荐使用[自动安装脚本](https://github.com/embykeeper/embykeeper/wiki/Windows-%E9%80%9A%E8%BF%87%E8%84%9A%E6%9C%AC%E5%AE%89%E8%A3%85)方式安装, 方便后续更新.

## 安装教程

您需要转到 [Release](https://github.com/embykeeper/embykeeper/releases) 界面, 选择最新版本 (`Latest`), 然后展开 `Assets`, 点击下载 `windows-installer-script.exe` 文件.

![image](https://github.com/embykeeper/embykeeper/assets/17276599/4b89f75c-3e8f-4664-97cc-331d681f37bc)

运行 `windows-installer-script.exe`, 跟随安装向导安装, 安装后 Embykeeper 将会启动, 并提示修改配置.

您需要跟随打开的模板 `config.toml` 文件 (您也可以从[这里](https://github.com/embykeeper/embykeeper/blob/main/config.example.toml)下载) 中的注释 (以`#`开头), 

您也可以使用最小配置, 例如:

```toml
[[telegram]]
phone = "+8612109347899"

[[emby]]
url = "https://weiss-griffin.com:443"
username = "carrie19"
password = "s*D7MMCpS$"
```

更多配置详见 [Wiki](https://github.com/embykeeper/embykeeper/wiki/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6).

保存配置文件后, 按任意键继续, 即可启动程序.

您将被询问设备验证码以登录, 登录成功后, Embykeeper 将首先执行一次签到和保活, 此后每日进行一次签到和保活.

恭喜您！您已经成功部署了 Embykeeper.

若您后续需要修改 `config.toml` 文件, 您可以从 `开始菜单` > `Embykeeper` > `配置文件` 快捷方式访问此文件.

## 后台运行

您可以使用多种工具实现后台运行, 包括 [NSSM](https://nssm.cc/), [AHK](https://superuser.com/a/1106399) 等.

您可以自行探索, 但推荐新手用户前台运行, 以观察输出日志.

## 版本更新

当您需要更新版本时, 您需要重新下载并安装版本对应的安装包.
