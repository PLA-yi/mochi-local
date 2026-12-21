<p align="center">
  <img src="assets/hero-mark.svg" width="292" alt="Mochi Local">
</p>

<p align="center">Turn sources into articles, cards and short films on your Mac.</p>

<p align="center">
  <a href="docs/crawler.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/hero-crawler-en-small.svg"><img src="assets/hero-crawler-en.svg" width="49%" alt="Crawler Harness — check a quote against its source"></picture></a>
  <a href="docs/harness.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/hero-creative-en-small.svg"><img src="assets/hero-creative-en.svg" width="49%" alt="Creative Harness — write from notes and revise individual pages"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg"><img src="assets/desktop-en.svg" width="140" alt="Download desktop app · DMG · macOS 13+"></a>
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip"><img src="assets/browser-en.svg" width="140" alt="Download local web app · ZIP · macOS 13.5+"></a>
</p>

<p align="center">
  Apple silicon · <a href="https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0">v0.2.0</a> · <a href="#install-and-verify">Install</a> · <a href="README.md">简体中文</a>
</p>

---

<a id="crawler"></a>

## Crawler Harness

Did Apollo 8 really take the first photograph of Earth from lunar orbit?

- **1966**　[Lunar Orbiter 1](https://science.nasa.gov/resource/first-lunar-earthrise-old-and-new/) took the first photograph of Earth from lunar orbit.
- **1968**　[Apollo 8](https://science.nasa.gov/resource/apollo-8s-iconic-earthrise/) became the first crewed spacecraft to orbit the Moon. Bill Anders took the famous color photograph *Earthrise* on that flight.

Mochi decides what to look up in local notes and original sources. It can dig deeper or stop when results repeat or the evidence is sufficient. It saves quotes, sources and open questions together.

With model routing on, a lightweight model handles routine searches. Mochi can ask the main model to review a disagreement that could change the answer.

> We paired the 1966 quote with the 1968 page on purpose, and Mochi flagged the missing passage. It only checks text it has read, so the writer still verifies context.

[Crawler design](docs/crawler.md) · [Test data](examples/earthrise/checks.json) · [Feed checks](docs/validation.md#一次来源抽样)

<a id="harness"></a>

## Creative Harness

Saved source cards stay with the project for quick fact-checking. Long-term author preferences stay separate from notes meant only for the current piece.

> Shorten the opening on the second card. Keep the credit.

Select that card and send Mochi the request. Preview just that page, or undo the tracked local file changes. Undo cannot recall requests already sent to a model or image service.

<p align="center">
  <a href="examples/earthrise/01.jpg"><img width="32%" src="examples/earthrise/01.jpg" alt="Earthrise. Who took the first photograph from lunar orbit?"></a>
  <a href="examples/earthrise/02.jpg"><img width="32%" src="examples/earthrise/02.jpg" alt="The 1966 view from Lunar Orbiter 1."></a>
  <a href="examples/earthrise/03.jpg"><img width="32%" src="examples/earthrise/03.jpg" alt="The 1968 view from the first crewed flight around the Moon."></a>
</p>

We supplied the *Earthrise* URLs, quotes, copy, and layout ourselves. Mochi fetched the pages, checked the quotes, and rendered the cards without calling an external model. In a separate test, we marked the 1966 sentence as required. Mochi flagged its omission from a draft about Anders and passed the revision once we put it back.

[Editing tools](docs/harness.md) · [Test notes and image credits](examples/earthrise/README.md) · [Try it](examples/earthrise/README.md#自己试一次)

---

## A map and a book about seabirds

<p align="center">
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/studio-still.webp">
      <img src="assets/studio-demo.webp" width="100%" alt="Mochi video editor and exported clip. Open the 12-second video with sound.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4"><strong>Watch 12s film</strong></a> · <a href="docs/bookshop.md">Project</a> · <a href="docs/features.md">Features</a>
</p>

A Saturday bookshop trip for a map ends with a seabird book, a fictional story adapted into an article, cards, and a 12-second clip.

<p align="center">
  <a href="examples/bookshop/wechat.png"><img width="32%" src="assets/article-en.webp" alt="Open WeChat article"></a>
  <a href="docs/bookshop.md#一组图文每页给一个动作"><img width="32%" src="assets/carousel-en.webp" alt="View all four cards"></a>
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4"><img width="32%" src="assets/film-en.webp" alt="Play the vertical film"></a>
</p>

<p align="center"><a href="examples/bookshop/article.md">Draft</a> · <a href="examples/bookshop/">Gallery</a> · <a href="assets/timeline.png">Storyboard</a></p>

It uses pre-made assets laid out and exported in Mochi Local v0.1.0.

---

## Where to start

**A question or a link**　Start with the [assistant](assets/home.png), check an item in the [research feed](assets/research.png) or [track product and model updates](docs/features.md#信息聚合与选题).

**An existing draft**　Use the [editor](assets/writing.png) to preview WeChat and X layouts. Turn an article into a [carousel](assets/cards.png) and [refine a single card](assets/cards-tune.png).

**Screenshots or a reference clip**　Collect your files in the [media library](assets/materials.png). Arrange shots, voice and subtitles in the [video editor](assets/book-preview.png) and export an MP4.

## Install and verify

> **Before installing**　Both builds run on your Mac and keep separate libraries. The interface is in Simplified Chinese. Neither build has been notarized by Apple. Read the [installation steps](#install-and-verify) and [Apple’s guidance](https://support.apple.com/en-us/102445). Back up your projects and quit the old version before upgrading.

**[New in v0.2.0](https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0)**　Build a product video from screenshots and narration. Edit one line and Mochi retimes the following shots, captions and sound effects.

Both downloads require an Apple silicon Mac. Use the [desktop DMG](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg) for macOS 13 or later (148 MB), or the [local web ZIP](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip) for macOS 13.5 or later (66 MB).

### Local web version

1. Save the [web ZIP](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip) and its [checksum](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip.sha256) to Downloads. Run the commands below in Terminal. Stop if the result is not `OK`.
2. Unzip the entire folder. Keep **启动 Mochi.command** next to the **runtime** folder and double-click it. Node.js is included.
3. Leave Terminal open while using Mochi. To stop the service, press **Control + C** in that window. If the browser does not open, use the local address shown in Terminal.

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-Web-0.2.0-mac-arm64.zip.sha256
```

The web version runs only on your Mac. Projects are stored in `~/Documents/Mochi Web/` and settings in `~/Library/Application Support/Mochi Web/data/`, separate from the desktop app. Click **配置 AI 模型** to connect your own provider. Background tasks may use your quota.

### Desktop app

1. Download the [DMG](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg) and its [SHA-256 file](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg.sha256) into Downloads.
2. Run the commands below in Terminal. Stop if the check fails. A matching hash verifies the file contents alone.
3. Open the disk image and drag **Mochi Local** into **Applications**. Eject the image and launch the app from Applications.

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-0.2.0-mac-arm64.dmg.sha256
```

Projects default to `~/Documents/Mochi Local/`. Preferences, memory and indexes live under `~/Library/Application Support/Mochi Local/`. Fetching feeds and using online services require a network connection. Relevant text, files and preferences may be sent to the provider you choose. Provider charges may apply.

<details>
<summary><strong>Architecture, services and data</strong></summary>

Expand a section for an English overview. The diagrams and technical guides are in Simplified Chinese.

<details>
<summary><strong>How the assistant edits your work</strong></summary>

![The model receives the current project, calls editing and inspection tools, and uses the results to revise its work. The author reviews the outcome.](assets/agent-loop.png)

“Turn this essay into four cards and keep the bookseller’s quotes intact.” Mochi provides the current selection, project notes and relevant tools. The model can inspect the essay, edit a page, preview it and use the result to correct overflow. Independent reads can run together on supported providers. Writes wait for earlier reads to finish.

You can follow a running task after refreshing the window while the local service is alive. You can also add directions, stop the task or undo recorded file changes. External calls and charges cannot be reversed. [Explore the tool loop and review process](docs/harness.md).

</details>

<a id="memory"></a>
<details>
<summary><strong>How memory handles preferences</strong></summary>

![Explicit instructions and edits awaiting review follow separate paths into a local tree. Projects retrieve relevant preferences as needed.](assets/memory-flow.png)

“One idea per card” can apply across projects. “Four pages this time” belongs to this project. You can ask Mochi to save, revise or forget preferences. Suggestions inferred from edits wait for your review.

Local Markdown pages store your author profile, branch summaries, rules and examples. A task starts with the profile and project instructions, then retrieves relevant pages by topic and format. [See the six branches and memory controls](docs/memory.md).

</details>

<details>
<summary><strong>How the crawler finds and indexes articles</strong></summary>

![The scheduler stores feed entries and queues missing bodies by host. SQLite FTS5 powers text search. A separate worker groups stories for recommendations.](assets/crawler-engine.png)

Refreshes share active requests. Where supported, conditional HTTP requests skip unchanged feeds. Background workers fetch missing text from up to three sites at once, one page at a time per site. A rate-limited host can cool down while others continue. Local search covers titles, summaries and available text. Topic recommendations go through a separate grouping and ranking step.

In one six-feed check, 63 of 66 items were published within 14 days. Of those, 39 had text immediately and the background pass added 24. The count held through two normal restarts. This measures stored text in one sample. We did not verify every word against the original pages. [Crawler design](docs/crawler.md) · [Test procedure and limits](docs/validation.md).

</details>

<a id="system"></a>
<details>
<summary><strong>What stays on your Mac</strong></summary>

![The Electron interface and command line share a local workbench, project files, settings and indexes. External services provide feeds, AI tasks and downloads.](assets/system-map.png)

Manual editing needs no AI credentials. Online services may receive relevant text, preferences or media. Some exports require Chrome. Install the video tools on first use. [Explore storage and network access](docs/architecture.md).

</details>

</details>

---

This repository distributes release builds, documentation and examples. The application source code is private. GitHub’s automatic source archives contain the public repository files only.

[Release checks](docs/validation.md) · [All releases](https://github.com/PLA-yi/mochi-local/releases) · [Report a bug](https://github.com/PLA-yi/mochi-local/issues/new?template=bug.yml) · [Suggest a feature](https://github.com/PLA-yi/mochi-local/issues/new?template=feature.yml) · [简体中文](README.md)
