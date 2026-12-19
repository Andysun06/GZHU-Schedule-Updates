# 广大课表 · 官方更新仓库

这里是 [广大课表](https://gzhu-schedule.pages.dev) 的公开更新渠道，仅包含 Android 安装包、校验值与签名更新清单。

- 官网：https://gzhu-schedule.pages.dev
- 更新接口：https://gzhu-schedule.pages.dev/api/update?channel=stable
- 下载：请使用官网或右侧 Releases 中与清单版本一致的 APK。

## 校验与发布

- 源码、签名密钥和签名配置不在此仓库公开；APK 只从私有源码仓库的 GitHub Actions 发布。
- 每个清单使用 RSA-PSS (SHA-256) 签名，客户端内置公钥验签，并核对 APK 的 SHA-256、包名、版本码与签名证书。
- `channels.json` 指向当前 stable/beta 通道；每个版本清单发布后不再覆盖。
- 请勿从非官方镜像下载安装包。若系统提示签名不一致，请停止安装。
