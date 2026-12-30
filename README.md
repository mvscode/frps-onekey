
## Frp服务端一键配置脚本，脚本默認获取Frp最新版本  
## Frp server one-click configuration script. The script obtains the latest Frp version by default

[![GitHub Repo][repo-shield]][repo-url]
[![Stars][stars-shield]][stars-url]
[![Forks][forks-shield]][forks-url]

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/mvscode)

[repo-shield]: https://img.shields.io/badge/GitHub-mvscode%2Ffrps--onekey-brightgreen?style=flat-square&logo=github
[repo-url]: https://github.com/mvscode/frps-onekey
[stars-shield]: https://img.shields.io/github/stars/mvscode/frps-onekey.svg?style=flat-square&logo=github&color=yellow
[stars-url]: https://github.com/mvscode/frps-onekey/stargazers
[forks-shield]: https://img.shields.io/github/forks/mvscode/frps-onekey.svg?style=flat-square&logo=github&color=green
[forks-url]: https://github.com/mvscode/frps-onekey/network/members


*Frp 是一个高性能的反向代理应用，可以帮助您轻松地进行内网穿透，对外网提供服务，支持 tcp, http, https 等协议类型，并且 web 服务支持根据域名进行路由转发。*

* Detail(详情)：fatedier[<img alt="github" src="https://img.shields.io/badge/github/fatedier/frp-8da0cb?style=for-the-badge&labelColor=555555&logo=github" height="16">](https://github.com/fatedier/frp)
* Script author（脚本原作者）：clangcn [<img alt="github" src="https://img.shields.io/badge/github/clangcn/onekey_install_shell-8da0cb?style=for-the-badge&labelColor=555555&logo=github" height="16">](https://github.com/clangcn/onekey-install-shell)

## Frps-Onekey-Install-Shell For CentOS/Debian/Ubuntu/Fedora (32bit/64bit)

### Install（安装）

#### Gitee
```Bash
wget https://gitee.com/mvscode/frps-onekey/raw/master/install-frps.sh -O ./install-frps.sh
chmod 700 ./install-frps.sh
./install-frps.sh install
```
#### Github
```Bash
wget https://raw.githubusercontent.com/mvscode/frps-onekey/master/install-frps.sh -O ./install-frps.sh
chmod 700 ./install-frps.sh
./install-frps.sh install
```


### Uninstall（卸载）
```Bash
./install-frps.sh uninstall
```
### Update（更新）
```Bash
./install-frps.sh update
```
### Server management（服务管理器）
```Bash
Usage: /etc/init.d/frps {start|stop|restart|status|config|info|version}
```

常用管理命令：

```Bash
/etc/init.d/frps start
/etc/init.d/frps stop
/etc/init.d/frps restart
/etc/init.d/frps status
/etc/init.d/frps info
/etc/init.d/frps config
/etc/init.d/frps version
```

服务配置文件位于 `/usr/local/frps/frps.toml`；修改后需重启服务：

```Bash
/etc/init.d/frps config
/etc/init.d/frps restart
```

### Interactive configuration（交互式配置）

安装脚本会提供以下可选配置：

- **SSH Tunnel Gateway**：默认关闭，可设置监听端口（默认 `2200`）、私钥文件及授权密钥文件。私钥路径留空时由 frps 自动生成。
- **Dashboard HTTPS**：默认关闭。可填写证书和私钥路径；证书或私钥不存在时，可选择自动生成有效期为 10 年的自签名证书。
- **服务启动检查**：启动前会验证 Dashboard TLS 证书和私钥是否存在，启动失败时会输出启动日志。
- **配置面板**：使用 `info` 命令查看端口、令牌、日志、传输协议、Dashboard 地址及登录信息。
- **日志选项**：支持 `info`、`warn`、`error`、`debug`、`trace` 日志级别，以及启用或禁用日志文件。

启用 Dashboard HTTPS 后，脚本和配置面板会显示 `https://` 地址。

### GitHub Actions release sync

- Workflow: `.github/workflows/sync-frp-releases.yml`
- Purpose: automatically sync the latest `fatedier/frp` release assets into `frp-releases/<tag>/` and publish the same version as a GitHub Release in this repository
- Triggers: manual `workflow_dispatch` and a daily scheduled run

## Script ChangeLog
---------------------------------------

### [2.0.1] - 2026-08-08

#### Changed
* Version bump to 2.0.1

### [2.0.0] - 2026-08-04

#### Added
* Add SSH Tunnel Gateway interactive configuration support.

* Add webServer TLS (Dashboard HTTPS) interactive configuration support, including certificate/key file validation and auto-generation.

#### Fixed
* Fix frps service failed to start: propagate errors and capture startup logs.

* Fix webServer TLS: validate cert/key files and offer auto-generation when files are missing.

* Fix dashboard URL showing `http://` when TLS is enabled — now correctly shows `https://`.

* Fix download progress: replace curl fake progress bar with wget real-time progress display (speed + percentage).

* Fix `info` command: show `enable`/`disable` label for log file status.

#### Added (2026-07-31)
* Add `info` command to display frps configuration panel. Usage: `/etc/init.d/frps info`

### [1.0.8] - 2026-07-17

#### Fixed
* Fix GitHub download URL to fetch frp release assets directly from `fatedier/frp` releases instead of the mirror repository.

### [1.0.7] - 2024-07-24

#### Added
* Add progress bar for download frps tar file 
[Issue 101](https://github.com/mvscode/frps-onekey/issues/101)

#### Fixed
* fix typo

### [1.0.6] - 2024-06-25

#### Added
* Add new server os to support, RHEL,Rocky,AlmaLinux OS.

* Add new server os on frps.init file

#### Fixed
* fix check server os version script bug

### [1.0.5] - 2024-06-19

#### Added
* Add quic of transport protocol support,server port default same as https port.

* Add user-defined functions for the kcp bind port,server port default same as bind port.

#### Fixed
* Fix the script under frps server start faild still install complete bug.

### [1.0.4] - 2024-06-18

#### Updated
* Add trace option at log level, default is info

* Update shell update function, ask the user if they want to update

#### New
* frps support transport heartbeatTimeout = 90, default is enable

### [1.0.3] - 2024-06-16

#### Amendment
* Amend function name to frps

#### Changed
* Change curl command to get server ip from wget command [Issue 117](https://github.com/mvscode/frps-onekey/issues/117)

### [1.0.2] - 2024-06-13

#### Update
* Update frp server config format to follow up the latest version.
  ```
  bind_addr --> bindAddr
  bind_port --> bindPort
  kcp_bind_port --> kcpBindPort
  etc..
  ```

### [1.0.1] - 2024-06-07

#### Changed
* frps program config file change to frps.toml from frps.int







 

 
  
