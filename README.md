<p align="center">
  <img src="assets/cover.png?v=ccf0629" width="100%" alt="Mochi Local · 一站式自媒体创作平台，信息聚合、选题策划、小红书图文、视频剪辑">
</p>

<p align="center">
  <strong>简体中文</strong>　·　<a href="README.en.md">English</a>
</p>

<h1 align="center">Mochi Local · 一站式自媒体创作平台</h1>

<p align="center">在 Mac 上聚合信息、策划选题，制作小红书图文、剪辑视频，排版微信公众号和 X 长文。</p>

<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg"><img src="assets/download.png" width="238" alt="下载 Mac 安装包"></a>
</p>

<p align="center">
  <b>v0.1.0</b>　·　Apple 芯片　·　macOS 13+　·　139 MB<br>
  <a href="docs/installation.md">安装与校验</a>　 /　 <a href="https://github.com/PLA-yi/mochi-local/releases">全部版本</a>　 /　 <a href="https://github.com/PLA-yi/mochi-local/issues/new/choose">反馈问题</a>
</p>

> 本版使用本地签名，尚未经过 Apple 公证。首次打开前请阅读[安装说明](docs/installation.md)。部分图文导出需要 Chrome，视频工具在首次使用时另行安装。

## Product Harness · 从信息聚合到多平台创作

![Mochi 聚合信息、辅助选题，结合项目资料和作者记忆调用工具，制作公众号与 X 长文、小红书图文或视频](assets/harness.png?v=ccf0629)

### 聚合信息，找到值得做的选题

在**选题广场**看 RSS 订阅、官方动态和社区热点。遇到想跟进的话题，可以检索本地收录的正文，也可以把问题或链接交给[首页助手](assets/home.png)继续研究。在[信息源设置](assets/crawler.png)里选择关注的来源和更新频率。若「Agent 推荐」暂时为空，切到**最新**或**单篇原文**查看已收录的线索。来源只提供预览时，可沿原链接阅读。

在一条资讯下方，可以直接选**写视频口播稿**、**做小红书卡片**或**以此单篇写长文**。也可以点侧栏的**创作**，从自己的想法开始。

![选题广场的单篇原文视图，左侧为信息流，右侧为原文和三种创作入口](assets/research.png)

### 小红书图文 · 从封面到整组卡片

以「周末逛书店的三种新玩法」为例，封面点明主题，后面每页介绍一种玩法。在**精修**里调整文案和配图，到**画布**检查整组节奏，点**渲染成图**即可逐页导出。这组书店示例导出了 4 张 1440 × 1920 的 JPG。

![Mochi 小红书画布，四页图文展示周末逛书店的三种玩法](assets/cards.png)

### 视频剪辑 · 从口播到成片

在剪辑台导入素材、编辑口播、添加配音，沿时间线调整镜头和字幕。预览后选择画质，导出 MP4。第一次使用需要安装视频工具，首次导出还会下载渲染用的浏览器。

![Mochi 视频剪辑台，内置示例工程的画面预览、图层和时间线](assets/video.png)

### 微信公众号与 X · 同一份内容，两种排版

同样是逛书店，长文可以从「想买地图，最后却买了海鸟图鉴」这个细节写起。在 Markdown 编辑器里展开故事，分别预览公众号和 X 长文的排版，再导出对应版本。已有文章也可以从右上角的**输出为小红书卡片**或**输出为视频**开始改编。

![Mochi 文章编辑器，书店随笔的公众号预览和图文、视频改编入口](assets/writing.png)

## Memory Tree · 跨作品复用你的创作偏好

![作者信息连接口味、文章类型、产品和公司、排版和配图、做法、口头说法六类记忆](assets/memory.png?v=ccf0629)

| 适用范围 | 可以这样告诉 Mochi |
| --- | --- |
| 多次创作都要用 | “记住，我的小红书封面只放一个问题，每张内页只讲一件事。” |
| 只用于当前作品 | “这条视频给第一次逛独立书店的人看，开头直接拍门口的手写卡片。” |
| 需要更新的偏好 | “忘掉以前那条每段最多三行的要求。” |

Mochi 在当前任务中带入作者信息和项目约定，再按需查找相关偏好。可以在**设置 → AI 记忆**里查看、修正或删除。图中内容为示例。

可以接入自己的模型服务，也可以使用本机已配置的 Claude Code 或 Codex。具体功能取决于所选服务和账号权限。

## 作品和数据

- **本地保存**　作品默认在 `~/Documents/Mochi Local/`，应用设置、索引和记忆默认在 `~/Library/Application Support/Mochi Local/`。
- **联网边界**　抓取、联网搜索和 AI 调用需要连接对应服务。使用模型时，当前任务所需的文本、素材及相关偏好可能会发给所选服务，费用按服务商规则计算。
- **发布范围**　本仓库提供安装包、使用说明和问题反馈。应用源码未公开。请从 [Releases](https://github.com/PLA-yi/mochi-local/releases/latest) 下载 DMG，GitHub 自动生成的 Source code 压缩包不含应用。

<p align="center"><a href="docs/installation.md">常见问题</a>　 ·　 <a href="https://github.com/PLA-yi/mochi-local/issues/new/choose">报告故障或提建议</a>　 ·　 <a href="README.en.md">English guide</a></p>
