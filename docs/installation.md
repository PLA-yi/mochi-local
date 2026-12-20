# 安装 Mochi Local

[返回首页](../README.md) · [所有版本](https://github.com/PLA-yi/mochi-local/releases)

## 下载前

- 适用机型为搭载 Apple 芯片的 Mac，应用声明的最低系统为 macOS 13。可在苹果菜单的「关于本机」中查看芯片和系统版本。
- [下载 v0.1.0 安装包](https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg)（约 139 MB）。在 Releases 页面选择以 **.dmg** 结尾的文件。GitHub 自动生成的 Source code 压缩包只有这个仓库里的文档和展示素材。
- 智能写作和远程搜索需要相应的模型或服务。部分封面、卡片和长文导出功能要用到 Google Chrome。视频工具在首次使用时单独安装。

## 安装与校验

1. 下载 DMG 和[同版本校验文件](https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg.sha256)，将两者保存在「下载」文件夹中。
2. 打开「终端」运行下面的命令。文件名后应显示 `OK`。如果校验失败，请停止安装，重新从本仓库下载。
3. 双击 DMG，将 **Mochi Local** 拖到 **Applications**，推出磁盘映像，从「应用程序」打开。

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-0.1.0-mac-arm64.dmg.sha256
```

这个版本使用本地签名，未经 Apple 开发者 ID 签名和公证。校验和可用来比对文件内容，无法认证开发者身份。macOS 可能提示无法验证开发者。请阅读 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)，确认来源可信后再决定是否打开。遇到“会损坏电脑”等警告，请停止安装。

## 第一次使用

点左侧「创作」新建文章。可以先写一段文字，试试公众号预览。想用 AI 时，再去「设置 → AI 模型」选择模型。「设置 → 爬虫」可管理信息源、自动抓取和检查频率。若不需要资讯更新，可在这里关闭自动抓取。

| 默认位置 | 保存内容 |
| --- | --- |
| `~/Documents/Mochi Local/` | 作品、图片和导出文件 |
| `~/Library/Application Support/Mochi Local/` | 应用设置、本地索引、服务配置和缓存 |

升级前请备份作品。如果你在「文件」菜单中更改了目录，请以菜单里打开的文件夹为准。不要将数据目录、密钥、登录信息或私人草稿附在公开 Issue 中。

## 常见问题

**为什么没有自动生成正文？**<br>
手动编辑可以直接使用。对话创作需要连接自己的模型服务，模型费用由所选服务商收取。

**资讯为什么只有标题或简介？**<br>
订阅源可能只提供外链、视频或预览。可在「设置 → 爬虫」中查看最近检查状态，点击原链接阅读。自动更新需要应用保持运行。

**支持 Windows 或 Intel Mac 吗？**<br>
v0.1.0 仅发布 Apple 芯片 Mac 的 arm64 安装包。
