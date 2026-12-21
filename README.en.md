<p align="center">
  <img src="assets/creator-cover.png" width="100%" alt="Mochi Local · All-in-one creator platform for Mac">
</p>
<p align="center"><a href="README.md">简体中文</a>　·　<strong>English</strong></p>

<h1 align="center">Mochi Local · All-in-one creator platform for Mac</h1>
<p align="center">Follow feeds, research topics, design Xiaohongshu carousels, edit videos and prepare articles for WeChat and X on your Mac.</p>
<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip"><strong>Download the local web version v0.2.0 (ZIP)</strong></a>　·　66 MB　·　Apple silicon　·　macOS 13.5+<br>
  Unzip the folder and double-click <b>启动 Mochi.command</b> to open Mochi in your browser.<br>
  <a href="#install-and-verify">Instructions</a>　·　<a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-Web-0.2.0-mac-arm64.zip.sha256">SHA-256 checksum</a>
</p>
<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg"><img src="assets/english.png" width="238" alt="Download for Mac"></a>
</p>
<p align="center">
  <b>Desktop v0.2.0</b>　·　Apple silicon　·　macOS 13+　·　148 MB<br>
  <a href="https://github.com/PLA-yi/mochi-local/releases/latest">Release notes</a>　 /　 <a href="https://github.com/PLA-yi/mochi-local/issues/new/choose">Report an issue</a>
</p>

> The interface is in Simplified Chinese. Neither download has been notarized by Apple. Read [Apple’s guidance on opening apps](https://support.apple.com/en-us/102445) before installing.

**[New in v0.2.0](https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0)**　Turn screenshots and narration into a product video. Edit one line and Mochi retimes the following shots, captions and sound effects.

## How Mochi works

[01 Agent Harness](#harness) · [02 Memory](#memory) · [03 Crawler](#crawler) · [04 System](#system)

The diagrams and linked technical notes are in Simplified Chinese. Each section below summarizes the design in English.

<a id="harness"></a>

### 01 Agent Harness · A task you can inspect

![The model receives the current project, calls editing and inspection tools, and uses the results to revise its work. The author reviews the outcome.](assets/agent-loop.png)

“Turn this essay into four cards and keep the bookseller’s quotes intact.” Mochi provides the current selection, project notes and relevant tools. The model can inspect the essay, edit a page, preview it and use the result to correct overflow. Independent reads can run together on supported providers. Writes wait for earlier reads to finish.

You can follow a running task after refreshing the window while the local service is alive. You can also add directions, stop the task or undo recorded file changes. External calls and charges cannot be reversed. [Explore the tool loop and review process](docs/harness.md).

<a id="memory"></a>

### 02 Memory · What carries over to the next project

![Explicit instructions and edits awaiting review follow separate paths into a local tree. Projects retrieve relevant preferences as needed.](assets/memory-flow.png)

“One idea per card” can apply across projects. “Four pages this time” belongs to this project. You can ask Mochi to save, revise or forget preferences. Suggestions inferred from edits wait for your review.

Local Markdown pages store your author profile, branch summaries, rules and examples. A task starts with the profile and project instructions, then retrieves relevant pages by topic and format. [See the six branches and memory controls](docs/memory.md).

<a id="crawler"></a>

### 03 Crawler · From a headline to a searchable article

![The scheduler stores feed entries and queues missing bodies by host. SQLite FTS5 powers text search. A separate worker groups stories for recommendations.](assets/crawler-engine.png)

Refreshes share active requests. Where supported, conditional HTTP requests skip unchanged feeds. Background workers fetch missing text from up to three sites at once, one page at a time per site. A rate-limited host can cool down while others continue. Local search covers titles, summaries and available text. Topic recommendations go through a separate grouping and ranking step.

In one six-feed check, 63 of 66 items were published within 14 days. Of those, 39 had text immediately and the background pass added 24. The count held through two normal restarts. This measures stored text in one sample. We did not verify every word against the original pages. [Crawler design](docs/crawler.md) · [Test procedure and limits](docs/validation.md).

<a id="system"></a>

### 04 System · Local work and network access

![The Electron interface and command line share a local workbench, project files, settings and indexes. External services provide feeds, AI tasks and downloads.](assets/system-map.png)

Manual editing needs no AI credentials. Online services may receive relevant text, preferences or media. Some exports require Chrome. Install the video tools on first use. [Explore storage and network access](docs/architecture.md).

## One story, three formats

The same fictional bookshop visit became a [WeChat article](examples/bookshop/wechat.png), [four Xiaohongshu cards](examples/bookshop/) and a [12-second vertical MP4](https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4). We prepared the template, animation and soundtrack, then used the desktop release for rendering and export.

[![An article, a carousel cover and a still from the 1080 × 1920 video. Open the MP4.](assets/case-story.png)](https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/bookshop/bookshop.mp4)

[Walk through the project](docs/bookshop.md) · [Feature guide](docs/features.md) · [Research](assets/research.png) · [Cards](assets/cards.png) · [Video editor](assets/book-preview.png) · [Writing](assets/writing.png)

## Install and verify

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

1. Download the DMG and its [SHA-256 file](https://github.com/PLA-yi/mochi-local/releases/download/v0.2.0/Mochi-Local-0.2.0-mac-arm64.dmg.sha256) into Downloads.
2. Run the commands below in Terminal. Stop if the check fails. A matching hash verifies the file contents alone.
3. Open the disk image and drag **Mochi Local** into **Applications**. Eject the image and launch the app from Applications.

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-0.2.0-mac-arm64.dmg.sha256
```

Projects default to `~/Documents/Mochi Local/`. Preferences, memory and indexes live under `~/Library/Application Support/Mochi Local/`. Fetching feeds and using online services require a network connection. Relevant text, files and preferences may be sent to the provider you choose. Provider charges may apply.

This repository distributes web and desktop builds, documentation and feedback forms. Application source code is private. GitHub’s automatic source archives contain only the public repository files.
