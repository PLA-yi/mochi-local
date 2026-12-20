<p align="center">
  <img src="assets/cover.png?v=ccf0629" width="100%" alt="Mochi Local · All-in-one creator platform for Mac">
</p>
<p align="center"><a href="README.md">简体中文</a>　·　<strong>English</strong></p>

<h1 align="center">Mochi Local · All-in-one creator platform for Mac</h1>
<p align="center">Follow feeds, research topics, design Xiaohongshu carousels, edit videos and prepare articles for WeChat and X in one Mac app.</p>
<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg"><img src="assets/english.png" width="238" alt="Download for Mac"></a>
</p>
<p align="center">
  <b>v0.1.0</b>　·　Apple silicon　·　macOS 13+　·　139 MB<br>
  <a href="https://github.com/PLA-yi/mochi-local/releases/latest">Release notes</a>　 /　 <a href="https://github.com/PLA-yi/mochi-local/issues/new/choose">Report an issue</a>
</p>

> The interface is in Simplified Chinese. This build is ad hoc signed and has not been notarized by Apple. Read [Apple’s guidance on opening apps](https://support.apple.com/en-us/102445) before installing.

## Product Harness · From feeds to finished work

![Mochi connects feeds, topic selection and creator preferences to long-form posts, image cards and video editing.](assets/harness.png?v=ccf0629)

### Find an angle

Browse RSS feeds, official announcements and community discussions in **选题广场**. Search the local text index or bring a question or link to the [research assistant](assets/home.png). Choose sources and refresh intervals in [feed settings](assets/crawler.png). If the recommended list is empty, check **最新** (Latest) or **单篇原文** (Articles). Some feeds provide excerpts and links only.

Choose **创作** to start a Xiaohongshu carousel, a video or an article. You can also start directly from an item in the feed using the buttons below its preview.

![The feed and its shortcuts to narration, image cards and long-form posts](assets/research.png)

### Xiaohongshu image cards

Design the cover, refine each page and review the sequence on the canvas. This bookstore example exported as four 1440 × 1920 JPEGs.

![A four-page Xiaohongshu carousel on the Mochi canvas](assets/cards.png)

### Video editing

Import media, edit narration and arrange clips, text and audio on the timeline. Preview your work, choose a quality setting and export an MP4. Install the video tools on first use. The first export also downloads a browser for rendering.

![The built-in PRISM project in the video editor with live preview, layers and timeline](assets/video.png)

### WeChat and X articles

Write in Markdown and preview the layout for each platform. You can also turn an existing article into a new card or video project.

![The editor showing a WeChat preview and the controls for adapting an article](assets/writing.png)

## Memory Tree · Keep your preferences across projects

![Six branches cover voice, formats, products, design, workflows and vocabulary.](assets/memory.png?v=ccf0629)

Ask Mochi to remember that you prefer one question on each cover, or give it instructions for a single video. The assistant uses your author profile and project instructions, then looks up relevant preferences as needed. Review or delete memories in **设置 → AI 记忆**.

Manual editing needs no AI credentials. Connect your preferred model provider or a locally configured Claude Code or Codex installation for AI features. Some exports require Google Chrome.

## Install and verify

1. Download the DMG and its [SHA-256 file](https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg.sha256) into Downloads.
2. Run the commands below in Terminal. Stop if the check fails. A matching hash verifies the file contents alone.
3. Open the disk image and drag **Mochi Local** into **Applications**. Eject the image and launch the app from Applications.

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-0.1.0-mac-arm64.dmg.sha256
```

Projects default to `~/Documents/Mochi Local/`. Preferences, memory and indexes live under `~/Library/Application Support/Mochi Local/`. Fetching feeds and using online services require a network connection. Relevant text, files and preferences may be sent to the provider you choose. Provider charges may apply.

This repository distributes desktop builds, documentation and feedback forms. Application source code is private. Use the DMG from [Releases](https://github.com/PLA-yi/mochi-local/releases) to install the app.
