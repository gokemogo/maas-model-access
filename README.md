# Paratera 模型权限绑定助手

面向 Paratera 平台的 Windows 桌面工具，用于批量绑定、解绑、查询和验证大模型权限。

## 下载与安装

请从 [Releases](https://github.com/gokemogo/maas-model-access/releases) 下载最新版本。

1. 在目标版本的 Assets 中下载 `*-setup.exe` 安装包。
2. 运行安装程序并完成安装。
3. 启动“Paratera 模型绑定助手”。

当前发布包面向 Windows x64。正式版本使用 `vX.Y.Z` 标签，测试版本使用
`vX.Y.Z-beta.N` 标签。

## 自动更新

应用内置 OTA 更新中心，可选择稳定版或测试版通道。更新包在安装前会校验
Tauri 更新签名，校验失败时不会安装。

- 稳定版更新清单：
  `https://github.com/gokemogo/maas-model-access/releases/latest/download/latest.json`
- 测试版更新清单：
  `https://github.com/gokemogo/maas-model-access/releases/download/beta/latest.json`

测试版清单指向对应的测试版本 Release；单独的 `beta` Release 只用于维护测试通道
清单，不一定是完整安装包发布页。

## 仓库用途

本仓库是应用的公开分发仓库，只发布编译后的安装包、更新签名和 OTA 清单。

- 不提供源码。
- 不提供源码压缩包。
- 不接受通过 Issue 或 Pull Request 提交源码。
- 应用源码保留在私有开发仓库中，不随 Release 公开。

## 发布完整性

每个可自动更新的版本都应同时提供安装包、`.sig` 签名文件和 `latest.json`。
`latest.json` 中的版本、下载地址和签名必须与对应 Release 完全一致。

请勿修改、重新打包或替换 Release 中的安装包与签名文件；否则客户端会拒绝更新。
