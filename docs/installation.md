# 安装 Mochi Local

[返回首页](../README.md) · [所有版本](https://github.com/PLA-yi/mochi-local/releases)

## 选择下载方式 · 0.3.0

Mochi 在默认浏览器里使用，服务只在自己的电脑上运行。GitHub 自动生成的 Source code 压缩包只含公开文档和展示素材。请使用下表中的下载链接。

| 电脑 | 下载 | 能做什么 |
| --- | --- | --- |
| Mac，Apple 芯片，macOS 13.5 及以上 | [Mac 版 ZIP，约 775 MB](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip) | 全部功能，做视频要用的工具都在包里 |
| Windows 10 / 11，64 位 | [Windows 版 ZIP，约 69 MB](https://github.com/PLA-yi/mochi-local/releases/download/web-win-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip) | 写文章、做图文、看选题，还不能做视频 |

从 0.3.0 起只提供上面两个版本。桌面版（DMG）最后一版是 [v0.2.0](https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0)。

安装包没有 Apple 公证，也没有微软签名。校验值可以检查文件完整性，无法确认开发者身份。遇到安全提示时，请先核实来源。如果系统提示文件损坏或会损害电脑，请停止使用。

## 在 Mac 上启动

1. 将 [Mac 版 ZIP](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip) 与[校验文件](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip.sha256)放在「下载」文件夹，打开终端运行下方命令。结果应显示 `OK`，校验失败请停止使用。
2. 解压整个 ZIP，保留「启动 Mochi.command」和 `runtime` 文件夹的相对位置。双击 **启动 Mochi.command**。若提示无法验证开发者，确认来源后按 [Apple 安全说明](https://support.apple.com/zh-cn/102445)放行。
3. 第一次启动会先在本机准备视频工具，约占 1.7 GB，不联网，一般一分钟内。之后默认浏览器会打开工作台。
4. 使用期间可以最小化终端窗口。若浏览器未打开，复制终端显示的地址到浏览器。重复双击也能重新打开页面。
5. 任务完成后，在启动窗口中按 **Control + C** 停止服务。只关闭网页时后台服务会继续运行。

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-Web-0.3.0-mac-arm64.zip.sha256
```

## 在 Windows 上启动

1. 下载 [Windows 版 ZIP](https://github.com/PLA-yi/mochi-local/releases/download/web-win-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip)，在 PowerShell 里运行下方命令，结果应与[校验文件](https://github.com/PLA-yi/mochi-local/releases/download/web-win-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip.sha256)里的一致（不分大小写）。
2. 在 ZIP 上点右键，选「全部解压缩」，把整个「Mochi Local 网页版」文件夹放到方便找到的位置。不要在压缩包里直接双击启动。
3. 双击 **启动 Mochi.cmd**，让它和 `runtime` 文件夹保持在一起。若出现「Windows 已保护你的电脑」，核实来源和校验值后点「更多信息 → 仍要运行」。
4. 会出现一个黑色窗口，几秒后默认浏览器自动打开 Mochi。使用期间保留这个窗口，可以最小化；用完关掉它就停止了。

```powershell
Get-FileHash .\Mochi-Local-Web-0.3.0-win-x64.zip -Algorithm SHA256
```

出图和截网页用电脑上的 Microsoft Edge 或 Google Chrome。Windows 自带 Edge，一般不用再装。

## 第一次使用

AI 创作和远程搜索需要连接相应的服务。地址仅在本机可用。

1. **连接模型**　点左下角「配置 AI 模型」，选择本机已登录的 Claude Code、Codex 等，或填入自己的 API 密钥。手动编辑不需要这一步。后台整理选题也可能使用模型额度。
2. **收集信息**　在「设置 → 爬虫」选择信息源和检查频率，在选题广场看更新。也可以在首页输入问题或链接，直接开始调研。
3. **决定做什么**　点「创作」，选择「视频」「文章」或「小红书图文」。已有文章也能从编辑器右上角转为小红书卡片或视频项目。
4. **做视频（Mac）**　写清楚想讲什么、给谁看，再选配音方式：电脑自带语音、音频接口，或者不配音。做一条通常要十几分钟到半小时，期间请接通电源，不要合上电脑。

| 默认位置 | 保存内容 |
| --- | --- |
| Mac　`~/Documents/Mochi Web/` | 作品及导出文件 |
| Mac　`~/Library/Application Support/Mochi Web/data/` | 设置、密钥、素材和索引 |
| Mac　`~/Library/Application Support/Mochi Web/tools/` | 视频工具，删掉后下次启动会重新准备 |
| Windows　`文档\Mochi Web\` | 作品及导出文件 |
| Windows　`%APPDATA%\Mochi Web\data\` | 设置、密钥、素材和索引 |

不要将数据目录、密钥、登录信息或私人草稿附在公开 Issue 中。

## 换新版

升级前请备份作品。解压新版，双击启动，作品、设置和密钥都会保留。

- **Mac**　旧版开着且没有任务时会自动退出，正在做任务时不会打断。新版启动后，会把它旁边、「下载」和「桌面」里的旧版程序和旧安装包移到废纸篓，不会直接删除。旧程序文件夹里放了自己的文件时不会动它。
- **Windows**　先关掉旧版的黑色窗口，再启动新版。旧版文件夹和旧安装包可以自己删掉。

## 常见问题

**桌面版的作品怎么搬过来？**<br>
两个版本分开存放，不会自动搬。把 `~/Documents/Mochi Local/` 里的作品文件夹复制到 `~/Documents/Mochi Web/`，刷新页面就能看到。设置和密钥需要重新填写。

**为什么没有自动生成正文？**<br>
手动编辑可以直接使用。对话创作需要连接自己的模型服务，模型费用由所选服务商收取。

**来源已更新，为什么推荐还是空的？**<br>
「推荐」只展示通过筛选的内容，需要先配置可用的模型。可以切换到「最新」或「原文」，放宽时间范围、清除筛选条件，再到「设置 → 爬虫」查看各个来源的更新状态。

**资讯为什么只有标题或简介？**<br>
订阅源可能只提供外链、视频或预览。可在「设置 → 爬虫」中查看最近检查状态，点击原链接阅读。自动更新需要保持启动窗口运行。

**支持 Intel 芯片的 Mac 吗？**<br>
目前 Mac 版只支持搭载 Apple 芯片的电脑。

**包里的第三方工具是什么许可？**<br>
Mac 包的 `runtime/随包工具许可.txt` 列出了来源和许可。其中 Remotion 对个人、3 人及以下的公司和非营利组织免费，更大的公司需要向 [Remotion](https://remotion.dev/license) 购买许可。
