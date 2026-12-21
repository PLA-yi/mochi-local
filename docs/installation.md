# 安装 Mochi Local

[返回首页](../README.md) · [所有版本](https://github.com/PLA-yi/mochi-local/releases)

## 选择下载方式 · v0.2.0

两种版本都在 Apple 芯片 Mac 上本地运行。GitHub 自动生成的 Source code 压缩包只含公开文档和展示素材。请使用下表中的下载链接。

| 使用方式 | 下载 | 系统要求 |
| --- | --- | --- |
| 在默认浏览器使用 | [网页版 ZIP，约 66 MB](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip) | macOS 13.5 及以上 |
| 在应用程序中打开 | [桌面版 DMG，约 148 MB](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg) | macOS 13 及以上 |

两个包均未经 Apple 公证。校验值可以检查文件完整性，无法确认开发者身份。遇到安全提示时，请先核实来源并阅读 [Apple 安全说明](https://support.apple.com/zh-cn/102445)。如果系统提示文件损坏或会损害电脑，请停止使用。

## 一键启动网页版

1. 将[网页版 ZIP](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip) 与[校验文件](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip.sha256)放在「下载」文件夹，打开终端运行下方命令。结果应显示 `OK`，校验失败请停止使用。
2. 解压整个 ZIP，保留「启动 Mochi.command」和 `runtime` 文件夹的相对位置。双击 **启动 Mochi.command**，默认浏览器会打开本机工作台。包内自带 Node.js。
3. 使用期间可以最小化终端窗口。若浏览器未打开，复制终端显示的地址到浏览器。重复双击也能重新打开页面。
4. 任务完成后，在启动窗口中按 **Control + C** 停止服务。只关闭网页时后台服务会继续运行。

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-Web-0.2.0-mac-arm64.zip.sha256
```

地址仅在本机可用。网页版与桌面版分别保存作品和设置。更新时先停止服务，再解压新版。需要 AI 时，点击左下角「配置 AI 模型」连接自己的账号或密钥。后台整理选题也可能使用模型额度。

## 安装桌面版

1. 下载 [DMG](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg) 和[同版本校验文件](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg.sha256)，将两者保存在「下载」文件夹中。
2. 打开「终端」运行下面的命令。文件名后应显示 `OK`。如果校验失败，请停止安装，重新从本仓库下载。
3. 双击 DMG，将 **Mochi Local** 拖到 **Applications**，推出磁盘映像，从「应用程序」打开。

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-0.2.0-mac-arm64.dmg.sha256
```

## 第一次使用

AI 创作和远程搜索需要连接相应的服务。部分封面、卡片和长文导出功能需要 Google Chrome。视频工具首次使用时单独下载。

1. **收集信息**　在「设置 → 爬虫」选择信息源和检查频率，在选题广场看更新。也可以在首页输入问题或链接，直接开始调研。
2. **决定做什么**　点「创作」，选择「小红书图文」「视频」或「文章」。已有文章也能从编辑器右上角转为小红书卡片或视频项目。
3. **准备工具**　手动编辑可直接开始。要用 AI 时，在「设置 → AI 模型」选择服务。第一次剪视频时点「安装视频工具」，等待下载结束，再打开剪辑台。首次导出 MP4 时还会下载渲染用的浏览器，请保持联网。

| 默认位置 | 保存内容 |
| --- | --- |
| `~/Documents/Mochi Web/` | 网页版作品及导出文件 |
| `~/Library/Application Support/Mochi Web/data/` | 网页版设置、密钥、素材和索引 |
| `~/Documents/Mochi Local/` | 作品、图片和导出文件 |
| `~/Library/Application Support/Mochi Local/` | 应用设置、本地索引、服务配置和缓存 |

从 v0.1.0 升级前请备份作品并退出旧版。桌面版可替换「应用程序」中的同名应用，网页版请将新版 ZIP 解压到单独的文件夹，避免混用两个版本的运行文件。如果你在桌面版的「文件」菜单中更改了目录，请以菜单里打开的文件夹为准。不要将数据目录、密钥、登录信息或私人草稿附在公开 Issue 中。

## 常见问题

**为什么没有自动生成正文？**<br>
手动编辑可以直接使用。对话创作需要连接自己的模型服务，模型费用由所选服务商收取。

**来源已更新，为什么推荐还是空的？**<br>
「Agent 推荐」只展示通过筛选的内容。可以切换到「最新」或「单篇原文」，放宽时间范围、清除筛选条件，再到「设置 → 爬虫」查看各个来源的更新状态。

**资讯为什么只有标题或简介？**<br>
订阅源可能只提供外链、视频或预览。可在「设置 → 爬虫」中查看最近检查状态，点击原链接阅读。AI 提炼需要先配置可用的模型。自动更新需要保持桌面应用或网页版的终端服务运行。

**支持 Windows 或 Intel Mac 吗？**<br>
目前两个版本都只支持搭载 Apple 芯片的 Mac。
