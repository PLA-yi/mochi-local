<p align="center">
  <img src="assets/cover.png" width="100%" alt="Mochi Local · AI writing for Mac">
</p>
<p align="center"><a href="README.md">简体中文</a>　·　<strong>English</strong></p>

<h1 align="center">Mochi Local · AI writing assistant for macOS</h1>
<p align="center">A local-first Markdown editor for creators who publish on WeChat, X and Xiaohongshu.</p>
<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/v0.1.0/Mochi-Local-0.1.0-mac-arm64.dmg"><img src="assets/english.png" width="238" alt="Download for Mac"></a>
</p>
<p align="center">
  <b>v0.1.0</b>　·　Apple silicon　·　macOS 13+　·　139 MB<br>
  <a href="https://github.com/PLA-yi/mochi-local/releases/latest">Release notes</a>　 /　 <a href="https://github.com/PLA-yi/mochi-local/issues/new/choose">Report an issue</a>
</p>

> The interface is in Simplified Chinese. This build is ad hoc signed and has not been notarized by Apple. Read [Apple’s guidance on opening apps](https://support.apple.com/en-us/102445) before installing.

## From research to a finished piece

Use the [research assistant](assets/home.png) to explore a question, follow RSS feeds and product updates, or search the local text index. [Source settings](assets/crawler.png) let you choose which feeds to check and how often.

![The Markdown editor with a WeChat article preview and writing assistant](assets/writing.png)

Choose **创作 → 文章** to start writing. Switch between WeChat, X and Markdown views. Adapt the same draft into Xiaohongshu image cards or a video script. Manual writing needs no AI credentials. Some exports require Google Chrome, and video tools install separately.

## Product Harness

![Research and author preferences feed the writing assistant. The author reviews changes and chooses an output format.](assets/harness.png)

When you request an edit, Mochi brings the current draft, project instructions and relevant preferences together. The model can call tools to look up sources, edit text and check its work. Review the changes, revise the result or undo an edit. Connect your preferred model provider or a locally configured Claude Code or Codex installation.

## Memory Tree

![Six branches cover voice, formats, products, layout, workflows and vocabulary.](assets/memory.png)

Author information and project instructions stay in context. The assistant retrieves more specific preferences as needed. A reusable note such as “Open essays with a scene” can carry into the next piece. An instruction about the audience for one draft belongs to that project. Manage or delete memories under **设置 → AI 记忆**.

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
