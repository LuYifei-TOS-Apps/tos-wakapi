# Wakapi for TOS 7

Wakapi 在 NAS 上接收兼容 WakaTime 的编辑器插件发送的活动记录，并生成个人编程统计。此版本使用 SQLite，面向 x86_64 和 aarch64 TNAS。

1. 安装 TOS 的 Docker Engine 并启动 Wakapi。从 TOS 桌面打开 Wakapi，或在可信网络访问 `http://<NAS-IP>:18792/`。
2. 注册账号，在个人设置中复制 API 密钥。
3. 在编辑器的 WakaTime 插件设置中，将 API 地址设为 `http://<NAS-IP>:18792/api`，填入刚创建账号的 API 密钥。插件发送活动后，可在 Wakapi 仪表板查看统计。

部署到可公开访问的网络时，先以 HTTPS 反向代理提供服务，在容器设置中关闭 HTTP Cookie 和开放注册，再开放访问。

## 数据与备份

Docker 数据卷保存 SQLite 数据库和首次启动生成的密码加密用密钥。停止服务后备份整个数据卷，并限制备份的读取权限。恢复时保留数据库和密钥的对应关系，否则已有密码可能无法验证。

[上游项目](https://github.com/muety/wakapi) · [客户端配置](https://github.com/muety/wakapi#client-setup) · [TOS 安装包](https://github.com/LuYifei-TOS-Apps/tos-wakapi/releases)

[隐私政策](PRIVACY.md)
