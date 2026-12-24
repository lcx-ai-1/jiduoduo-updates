# 剧多多正式版更新仓库

本仓库仅用于公开发布剧多多正式版安装包和签名更新清单，不包含客户端源码。

固定更新清单入口：

`https://update.yukeshu.xyz/jiduoduo/stable.json`

最新 Release：

`https://github.com/lcx-ai-1/jiduoduo-updates/releases/latest`

## 发布文件

- Windows 安装包
- macOS 安装包
- Windows x64 和 macOS arm64 ZIP 及 `SHA256SUMS`
- `stable.json` 签名更新清单

客户端会验证清单 ECDSA 签名、安装包大小和 SHA-256，校验失败不会安装。
