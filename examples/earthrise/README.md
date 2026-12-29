[Mochi 首页](../../README.md)　/　[爬虫 Harness](../../docs/crawler.md) · [创作 Harness](../../docs/harness.md) · [特效剪辑 Harness](../../docs/film.md) · **地出** · [书店](../../docs/bookshop.md) · [English](#english)

# 《地出》之前，谁先拍到了地球？

1968 年，比尔·安德斯从阿波罗 8 号拍下蓝色的地球。把这张照片写成「人类第一次从月球轨道拍到地球」，会让一台早到两年的相机从故事里消失。

<p align="center">
  <a href="01.jpg"><img src="01.jpg" width="32%" alt="封面。谁按下了第一次快门？"></a>
  <a href="02.jpg"><img src="02.jpg" width="32%" alt="1966 年的无人探测任务。"></a>
  <a href="03.jpg"><img src="03.jpg" width="32%" alt="1968 年的首次载人绕月。"></a>
</p>

<p align="center"><a href="01.jpg">封面</a>　·　<a href="02.jpg">1966</a>　·　<a href="03.jpg">1968</a>　·　<a href="checks.json">资料卡与检查记录</a></p>

## 两份档案，两个「首次」

| 拍摄日期 | NASA 档案原句节选 | 这句话能支持什么 |
| --- | --- | --- |
| [1966.08.23](https://science.nasa.gov/resource/first-lunar-earthrise-old-and-new/) | the first **photo** of Earth as seen from lunar orbit | 月球轨道器 1 号首次从月球轨道拍下地球。 |
| [1968.12.24](https://science.nasa.gov/resource/apollo-8s-iconic-earthrise/) | the first **crewed spacecraft** circumnavigated the Moon | 阿波罗 8 号首次载人绕月。安德斯在飞船上拍下了这张彩色照片。 |

两份档案由同一家机构发布，分别记录两次任务。页面上的发布日期晚于拍摄时间。资料卡使用档案标注的历史日期，保留原文链接和各自的摘录。另可查阅 NASA 的[月球轨道器 1 号任务记录](https://science.nasa.gov/mission/lunar-orbiter-1/)和[两次拍摄的历史回顾](https://www.nasa.gov/history/55-years-ago-lunar-orbiter-1-launches-to-survey-the-moon/)。

## 让检查遇到两个错误

**错引。** 用 Mochi 的网页读取工具直接抓取上述两个地址，在各页正文中定位摘录，取出包含原句的片段，分别记入两张资料卡。两条摘录在各自的出处都能找到。把第一条摘录的链接换成第二个地址，再查一次，程序给出这条提示。

> 对应原文的已读部分没有这句原话

这条提示只说明已读片段和引文对不上。可能还需要翻页，也可能是链接贴错了。原文语境和中文概括仍需读者核对。

**漏句。** 在一份文章草稿中，把下面这句指定为重写时要保留的文字。

> 1966 年，月球轨道器 1 号首次从月球轨道拍下地球。

给改写检查器一版只讲安德斯的短稿，返回 **1 处遗漏**。恢复指定句再检查，返回 **0 处遗漏**。这是对文章的保留句检查。图文成品另行排版和导出，第二张保留了这句话。

[查看两次检查的输入和返回值](checks.json) · [了解整段重写时如何保留原稿](../../docs/harness.md#改写时保留关键句)

## 做成短片

同样两张照片，又做成了一条 21 秒的短片。没有配音，静音也看得懂。

<p align="center">
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="../../assets/earthrise-still-zh.webp">
      <img src="../../assets/earthrise-zh.webp" width="100%" alt="《地出》短片。点击打开 21 秒有声原片。">
    </picture>
  </a>
</p>

<p align="center"><a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise.mp4">有声原片</a> · <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise-en.mp4">英文版</a> · <a href="../../assets/film-studio.webp">剪辑台里的工程</a></p>

| 时间 | 画面 | 为什么这么剪 |
| --- | --- | --- |
| 0:00–0:04 | 地球从月面后面升起，标题压在黑色天空里 | 月面和地球从同一张照片里分成两层，才有先后 |
| 0:04–0:06 | 胶片往回倒，颜色一路褪掉，1968 滚回 1966 | 不用读字，也知道时间在往回走 |
| 0:06–0:10 | 1966 年的照片按竖条一条条扫出来 | 月球轨道器 1 号[在天上冲洗胶片、扫描，再传回地面](https://science.nasa.gov/mission/lunar-orbiter-1/)，照片就是一条条接起来的 |
| 0:10–0:15 | 两句档案原文上下排开，荧光笔划过两个词 | 两句话很像，只有 first photo 和 first crewed 不同 |
| 0:15–0:18 | 两张照片并排，右边那张慢慢有了颜色 | 先一样，再不一样，差别自己就看出来了 |
| 0:18–0:21 | 切到纯黑，两个地球走到一起 | 前后两镜里地球的位置一致，切过去不跳 |

**怎么做的。** 素材是上面三张图里的照片局部。分镜和六个镜头的画面代码由 Claude 事先写好，经本机测试接口交给 Mochi 0.3.0。排时间、混配乐和音效、量版面、审片和导出都由 Mochi 完成，运行时没有调用外部模型。[量到了什么](../../docs/validation.md#地出短片走完一整轮) · [这套机制怎么运转](../../docs/film.md)

第一版把 1966 年写成「第一次拍到地球」。这不对，在那之前，火箭和卫星已经从太空拍过地球。成片里改成了「第一次从月球轨道拍到地球」。

## 自己试一次

把下面的问题连同两份档案链接发给首页助手。使用联网和模型服务时，先检查你的服务设置与费用。

```text
《地出》能不能写成第一张从月球轨道拍到地球的照片？
请保留支持判断的英文原句、拍摄日期和各自的出处。
https://science.nasa.gov/resource/apollo-8s-iconic-earthrise/
https://science.nasa.gov/resource/first-lunar-earthrise-old-and-new/
```

然后带着资料创建图文项目。可以先用自己的要求，也可以试试这份简报。

```text
为第一次听说《地出》的读者做三张小红书卡片。
封面用彩色照片提问，后两张各讲一次拍摄。
第二张保留这句原话「1966 年，月球轨道器 1 号首次从月球轨道拍下地球。」
拍摄日期要和档案相符，每张照片保留署名。先让我看三页预览。
```

**实测范围**　上述对照使用 Mochi 本地工作台的网页读取、引文检查、文章保留句检查和卡片渲染功能。测试时指定网址、摘录、中文文案、保留句和页面布局。三个成品由 Mochi 图文项目导出，每张为 1440 × 1920 的 JPEG。没有调用外部模型，未测试模型能否自行找到这两份档案。上面的对话是供读者尝试的示例。

## 影像署名

- 封面及第三张采用 [NASA / Bill Anders，Apollo 8’s Iconic Earthrise](https://science.nasa.gov/resource/apollo-8s-iconic-earthrise/)，第三张为局部。
- 第二张采用 [NASA / Ames Research Center / Lunar Orbiter Image Recovery Project，First Lunar Earthrise, Old and New](https://science.nasa.gov/resource/first-lunar-earthrise-old-and-new/) 的修复图局部。
- 短片用的是同样两张照片的局部。
- 影像用于说明两次任务，版式、动画和中文说明由本案例制作。NASA 未参与制作或推荐 Mochi。

## English

**Two different firsts.** [Lunar Orbiter 1](https://science.nasa.gov/resource/first-lunar-earthrise-old-and-new/) photographed Earth from lunar orbit in 1966. [Bill Anders](https://science.nasa.gov/resource/apollo-8s-iconic-earthrise/) took the famous color photograph two years later on the first crewed mission to orbit the Moon.

We supplied the URLs, excerpts, copy and layout. Mochi retrieved both pages. A deliberately swapped source failed the passage check. In a separate article test, the rewrite checker detected a missing sentence about 1966 and cleared the warning when it was restored. Mochi rendered three 1440 × 1920 JPEGs. The exercise did not test autonomous discovery or use an external model.

**The film.** The same two photographs became a [21-second film](https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise-en.mp4) with no voice-over. Claude wrote the storyboard and the code for all six shots in advance. Mochi 0.3.0 timed the shots, mixed the music and effects, measured the layout, reviewed the cut and exported it, without calling an external model. The strip-by-strip reveal follows how Lunar Orbiter 1 [developed, scanned and sent back](https://science.nasa.gov/mission/lunar-orbiter-1/) its film.

[Check data](checks.json) · [English home](../../README.en.md)

Images courtesy of NASA / Bill Anders and NASA / Ames Research Center / Lunar Orbiter Image Recovery Project. The detail views use crops. NASA has no affiliation with this example.
