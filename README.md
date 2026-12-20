<p align="center">
  <img src="assets/cover.png" width="100%" alt="Mochi Local · 从一个选题，到一篇好稿。AI Writing for Mac">
</p>

<p align="center">
  <strong>简体中文</strong>　·　<a href="README.en.md">English</a>
</p>

<h1 align="center">Mochi Local · Mac 上的 AI 写作助手</h1>

<p align="center">追踪选题，写 Markdown，把同一篇稿子做成公众号文章、X 长文、小红书图文和视频脚本。</p>

<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg"><img src="assets/download.png" width="238" alt="下载 Mac 安装包"></a>
</p>

<p align="center">
  <b>v0.1.0</b>　·　Apple 芯片　·　macOS 13+　·　139 MB<br>
  <a href="docs/installation.md">安装与校验</a>　 /　 <a href="https://github.com/PLA-yi/mochi-local/releases">全部版本</a>　 /　 <a href="https://github.com/PLA-yi/mochi-local/issues/new/choose">反馈问题</a>
</p>

> 本版使用本地签名，尚未经过 Apple 公证。首次打开前请阅读[安装说明](docs/installation.md)。手动写作无需配置 AI，部分导出功能依赖 Google Chrome。

## 先写一篇，再决定发到哪里

打开 **创作 → 文章**，试着写下一个具体的场景。比如《为什么我们还去书店？》的第一段。

> 周六下午，我走进街角那家书店，本来只想买一本地图。出来的时候，手里却多了一本关于海鸟的书。

![文章编辑器实拍，正文以公众号样式预览，右边可以与 AI 对话改稿](assets/writing.png)

在正文上方切换 **公众号、推特、源码**，检查标题、段落和引语。想给小红书读者讲这个故事，就点右上角的 **输出为小红书卡片**。想录一段口播，就从 **输出为视频** 开始。

<details>
<summary><b>还没有选题？看看首页助手和信息源设置</b></summary>

在首页输入一个问题或链接，或在选题广场跟踪 RSS 订阅、官方更新和社区讨论。全文搜索能找到本地已收录的内容。来源只提供预览或视频简介时，可以沿原链接继续阅读。

![首页助手支持从问题、话题或链接开始研究](assets/home.png)

打开 **设置 → 爬虫**，可以按来源开关抓取，分别设置官方动态、社区热点和媒体报道的检查周期。图中展示的是关闭自动抓取的状态。

![信息源管理实拍，可调整三类来源的更新频率](assets/crawler.png)

</details>

## Product Harness · 一次改稿怎样完成

![产品 Harness 流程图，资料和作者偏好进入本轮任务，助手调用工具，作者确认后按渠道输出，改稿反馈供下次参考](assets/harness.png)

选中一段，试试说 **“保留第一句，把后面的道理换成书店里的一个细节。”** Mochi 会结合当前稿件、项目约定和相关偏好，让模型调用读稿、改稿和检查工具。你可以继续手改、查看历史或撤销。

可以连接自己的模型服务，也可以使用本机已配置的 Claude Code 或 Codex。可用功能取决于所选服务和账号权限。

## Memory Tree · 让下一篇沿用你的写法

![记忆图，作者信息连接口味、文章类型、产品和公司、排版和配图、做法、口头说法六类记忆](assets/memory.png)

| 你希望保留什么 | 可以怎么说 |
| --- | --- |
| 跨作品的写作口味 | “记住，写随笔时先讲一件发生过的小事。” |
| 只适用于这一篇的约定 | “这篇写给第一次逛独立书店的人，别预设他们了解出版行业。” |
| 已经过时的偏好 | “忘掉以前那条每段最多三行的要求。” |

作者信息和本篇约定会随任务带入，具体偏好按需检索。到 **设置 → AI 记忆** 可以查看、修正或删除记忆。图中展示的是工作原理，未使用真实用户的记忆数据。

## 作品和数据

- **本地保存**　作品默认在 `~/Documents/Mochi Local/`，应用设置、索引和记忆默认在 `~/Library/Application Support/Mochi Local/`。
- **联网边界**　抓取、联网搜索和 AI 调用需要连接对应服务。使用模型时，当前任务所需的文本、素材及相关偏好可能会发给所选服务，费用按服务商规则计算。
- **发布范围**　本仓库提供安装包、使用说明和问题反馈。应用源码未公开。请从 [Releases](https://github.com/PLA-yi/mochi-local/releases/latest) 下载 DMG，GitHub 自动生成的 Source code 压缩包不含应用。

<p align="center"><a href="docs/installation.md">常见问题</a>　 ·　 <a href="https://github.com/PLA-yi/mochi-local/issues/new/choose">报告故障或提建议</a>　 ·　 <a href="README.en.md">English guide</a></p>
