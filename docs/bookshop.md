[Mochi 首页](../README.md)　/　[爬虫 Harness](crawler.md) · [创作 Harness](harness.md) · [特效剪辑 Harness](film.md) · [记忆](memory.md) · [系统](architecture.md) · [功能](features.md) · **案例** · [实测](validation.md) · [安装](installation.md)

# 制作手记 · 一个人逛书店，可以怎么玩？

同一组素材可以回答三个问题。长文回答「为什么还去书店」，图文回答「到了书店做什么」，短片则让人看完就记住一个动作。

[![公众号文章、小红书封面与视频片段，点击打开原片](../assets/case-story.png)](https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4)

**素材说明**　书店故事和引语是为演示创作的虚构内容。文字、卡片版式、矢量动画和配乐预先准备，使用 Mochi Local v0.1.0 构建文章、渲染卡片、保存时间线并导出成片。本次没有调用付费生成服务。

## 一篇随笔，用偶遇打开故事

> 周六下午，我走进街角那家书店，本来只想买一本地图。出来的时候，手里却多了一本关于海鸟的书。

开头保留两件具体的物品。地图说明来意，海鸟图鉴让读者想知道中间发生了什么。原稿的三个段落分别写绕路、手写卡和留给自己的半小时。

[读完整原稿](../examples/bookshop/article.md) · [看公众号排版长图](../examples/bookshop/wechat.png)

![在 Mochi 编辑随笔与预览公众号版](../assets/writing.png)

## 一组图文，每页给一个动作

把叙述改成读者可以当场尝试的动作。第一张承诺三个玩法，后面三张按走进书店、找到推荐、留出时间的顺序展开。每一张都可以点开查看 1440 × 1920 原图。

| 封面 | 绕路 | 推荐卡 | 半小时 |
| --- | --- | --- | --- |
| [![封面](../examples/bookshop/page-01.jpg)](../examples/bookshop/page-01.jpg) | [![陌生书架](../examples/bookshop/page-02.jpg)](../examples/bookshop/page-02.jpg) | [![手写卡片](../examples/bookshop/page-03.jpg)](../examples/bookshop/page-03.jpg) | [![空出半小时](../examples/bookshop/page-04.jpg)](../examples/bookshop/page-04.jpg) |

![编辑小红书图文时可以只改一页，改了哪些字列在右侧](../assets/cards-live.png)

## 一条竖屏短片，四个三秒段落

[观看或下载 12 秒 MP4](https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4) · [核对样例文件摘要](../examples/bookshop/SHA256SUMS)

![从导出的 MP4 实际抽取四帧，下方波形取自解码音轨](../assets/timeline.png)

| 时间 | 画面 | 剪辑决定 |
| --- | --- | --- |
| 00–03 秒 | Mochi 翻书 | 第一个镜头交代主题和数量 |
| 03–06 秒 | 地图展开，海鸟飞过 | 用一条运动路线连接地图和图鉴 |
| 06–09 秒 | 手写卡片出现 | 让观众有时间读完一句短引语 |
| 09–12 秒 | 指针转过半圈 | 用动作表现半小时，最后留一句邀请 |

在工程时间线上放置第 90、180、270 帧三个标记。成片使用原创器乐短句和画面文字，不含真人配音。导出后完整解码视频和音轨，检查首尾、切点和关键文字。

![书店短片在 Mochi 的竖屏工程，包含原始音轨、时间标记与预览](../assets/book-preview.png)

## 用自己的题目再做一次

先写下一个亲身经历的细节，再从中找出三个读者能做的动作。把原文留作核对依据。图文检查每一页能否独立读懂，视频则静音播放一次，看看观众能否跟上每个动作。想看动作更多的一条，见[《地出》短片](film.md)。

[Mochi 首页](../README.md)　/　[爬虫 Harness](crawler.md) · [创作 Harness](harness.md) · [特效剪辑 Harness](film.md) · [记忆](memory.md) · [系统](architecture.md) · [功能](features.md) · **案例** · [实测](validation.md) · [安装](installation.md)
