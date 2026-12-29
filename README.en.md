<p align="center">
  <img src="assets/hero-mark.svg" width="292" alt="Mochi Local">
</p>

<p align="center">Turn sources into articles, cards and short films on your own computer.</p>

<p align="center">
  <a href="docs/crawler.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/card-crawler-en-small.svg"><img src="assets/card-crawler-en.svg" width="32.9%" alt="Crawler Harness. Finds the original and checks every quote word for word."></picture></a>
  <a href="docs/harness.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/card-creative-en-small.svg"><img src="assets/card-creative-en.svg" width="32.9%" alt="Creative Harness. Works from your own words and shows each edit as it lands."></picture></a>
  <a href="docs/film.md"><picture><source media="(max-width: 600px)" width="408" srcset="assets/card-film-en-small.svg"><img src="assets/card-film-en.svg" width="32.9%" alt="Motion Harness. Motion written as code, every frame checked on export."></picture></a>
</p>

<p align="center">
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip"><img src="assets/mac-en.svg" width="140" alt="Download for Mac · ZIP · Apple silicon, macOS 13.5+"></a>
  <a href="https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip"><img src="assets/windows-en.svg" width="140" alt="Download for Windows · ZIP · Windows 10 / 11"></a>
</p>

<p align="center">
  Mac (Apple silicon) · Windows 10 / 11 · <a href="https://github.com/PLA-yi/mochi-local/releases/tag/web-v0.3.0">0.3.0</a> · <a href="#install-and-verify">Install</a> · <a href="README.md">简体中文</a>
</p>

---

## The model decides. The workbench measures.

Three harnesses do three different jobs on one shared frame. Where to look, what to say and how to shoot it are the model’s call. The workbench runs each step and hands back measurements. When the model stops, the workbench looks only at the facts to decide what happens next. It never grades taste.

<p align="center"><picture><source media="(max-width: 600px)" srcset="assets/harness-loop-en-small.svg"><img src="assets/harness-loop-en.svg" width="100%" alt="You say what you want. The model decides how, the workbench runs it and returns measured facts. When the model stops there are six outcomes: continue, fix and review go back to the model; wait, finish and report come back to you."></picture></p>

| | Crawler | Creative | Motion |
| --- | --- | --- | --- |
| **Model decides** | where to look, when to stop | story, page count, layout | telling, shots, pace |
| **Workbench measures** | new links, re-read text | does text fit, are images there | text off frame, small, too brief |
| **Floor** | quotes match word for word | protected sentences stay | no black, silent or frozen stretches |
| **Outside eyes** | a reviewer who never sees the reasoning | a reader who sees only the pages | a viewer who sees only stills and captions |

The six outcomes apply to carousels and films. For research, the reviewer decides whether to look again. For articles, the next step is yours once the draft lands.

---

## One question, three harnesses

> Who took the first photograph of Earth from lunar orbit?

Many people would say Apollo 8, with *Earthrise* in 1968. It is the famous one, but Lunar Orbiter 1 got there two years earlier. The sources, cards and film below all start from that question.

<a id="crawler"></a>

### Crawler Harness: get the facts straight

<p align="center"><a href="docs/crawler.md"><picture><source media="(max-width: 600px)" srcset="assets/harness-crawler-en-small.svg"><img src="assets/harness-crawler-en.svg" width="100%" alt="Nineteen tools grouped into find, read, check and keep. Each group hands measured facts back. Below, one quote passes against the right archive page, fails against a swapped page, and a clipped quote fails for cutting off its negation."></picture></a></p>

- **It decides when it has enough.** After every batch the workbench reports back: how many links are new, how much text was re-read, which pages failed to open.
- **Quotes are checked letter by letter.** An excerpt must appear exactly in text read during this round. We paired the 1966 quote with the 1968 page on purpose, and Mochi answered that the passage was not in the text it had read.
- **Hard calls go to the main model.** A lighter model handles routine searching and can pass one disagreement up when it would change the answer. This depends on how your model is connected.
- **The background never stops reading.** 85 sources refresh on their own schedules and fill a local full-text library that the model can search too.

A match only proves the sentence was there. Whether a summary is fair is still your call.

**[Inside the Crawler Harness](docs/crawler.md)**　·　[Both archive pages and the test data](examples/earthrise/README.md#english)

<a id="harness"></a>

### Creative Harness: watch every edit land

> Make the title on card two more direct. Keep the sentence about 1966.

<p align="center"><a href="docs/harness.md"><img src="assets/cards-live-earthrise.webp" width="100%" alt="Live editing. The preview shows the second card with its new title while the panel lists each phrase before and after. The sentence about 1966 is untouched."></a></p>

Send the request and the preview turns to the card being edited. The new layout appears before the model has finished writing, with every changed phrase listed beside it. Compare it with the original, or undo the round.

<p align="center"><a href="docs/harness.md"><picture><source media="(max-width: 600px)" srcset="assets/harness-creative-en-small.svg"><img src="assets/harness-creative-en.svg" width="100%" alt="Five steps for a carousel, from keeping your words to matching each request. A table shows that the AI reader sees only the finished pages, never your words, the sources, the last version or the chat."></picture></a></p>

- **Your words are kept apart.** Long chats push old messages out. What you asked for is stored separately, sent first in every round, and used to check the result line by line.
- **The reader does not know your intent.** It sees only the finished pages and says what it understood and whether it would open them. If it disagrees with you, you win.
- **Protected sentences stay.** Mark a sentence before rewriting an article. If the new draft drops it, the current draft is left alone.
- **Memory waits for your approval.** "Remember this" takes effect at once. Anything Mochi infers waits in a review list.

<p align="center">
  <a href="examples/earthrise/01.jpg"><img width="32%" src="examples/earthrise/01.jpg" alt="Earthrise. Who took the first photograph from lunar orbit?"></a>
  <a href="examples/earthrise/02.jpg"><img width="32%" src="examples/earthrise/02.jpg" alt="The 1966 view from Lunar Orbiter 1."></a>
  <a href="examples/earthrise/03.jpg"><img width="32%" src="examples/earthrise/03.jpg" alt="The 1968 view from the first crewed flight around the Moon."></a>
</p>

**[Inside the Creative Harness](docs/harness.md)**　·　[How memory is layered](docs/memory.md)　·　[51 carousel templates](assets/cards-templates.png)

<a id="film"></a>

### Motion Harness: motion as code, measured before it ships

<p align="center">
  <a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise-en.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/earthrise-still-en.webp">
      <img src="assets/earthrise-en.webp" width="100%" alt="The Earthrise film. Earth rises behind the Moon, the film rewinds to 1966, the older photograph is scanned in strip by strip, and two Earths become one. Click for the 21-second version with sound.">
    </picture>
  </a>
</p>

<p align="center"><a href="https://raw.githubusercontent.com/PLA-yi/mochi-local/main/examples/earthrise/earthrise-en.mp4"><strong>Watch with sound, 21 seconds</strong></a> · <a href="examples/earthrise/README.md#english">How it was made</a></p>

Earth rises from behind the Moon, the film rewinds two years, and the 1966 photograph is scanned in strip by strip. There are no formats or shot libraries to pick from. Every shot is its own piece of code, so motion is exact to the frame and one shot can change without touching the rest.

<p align="center"><a href="docs/film.md"><picture><source media="(max-width: 600px)" srcset="assets/harness-film-en-small.svg"><img src="assets/harness-film-en.svg" width="100%" alt="The real timeline of the film. The model writes 6 shots, 11 cues and 10 sound effects. The workbench measures 46 frames for layout, shows 24 stills to a viewer and checks all 639 frames on export."></picture></a></p>

- **Motion hangs on words.** The model names the word that triggers a move and the program works out the time. Change the line, and picture and sound move with it.
- **Every piece of text is measured.** About every half second, the workbench checks for ten kinds of trouble, such as text that is off frame, covered, overlapping, too small or gone too soon. We broke the two shots below on purpose. The boxes are where the workbench found the problems.
- **If it cannot export, it is not done.** Black frames, missing sound or five seconds without movement go back for fixing before the film is called finished.
- **Someone new watches it.** A separate model call gets only stills and captions, then says what stuck and where it would leave. If a point you asked for disappears along the way, the workbench flags it.
- **Learn from other films.** Paste a link. The workbench measures every cut frame by frame, and the model writes down the techniques for you to reuse.

<p align="center"><a href="docs/film.md#每块字都量"><picture><source media="(max-width: 600px)" srcset="assets/film-measured-en-small.webp"><img src="assets/film-measured-en.webp" width="100%" alt="Two shots broken on purpose. On the left, two lines overlap and one is only 24 pixels tall. On the right, text has a contrast of 1.32 and two lines run 299 and 230 pixels off frame."></picture></a></p>

**[Inside the Motion Harness](docs/film.md)**　·　[The editor](assets/film-studio.webp)　·　[A film study](assets/film-study.webp)

---

The *Earthrise* links, quotes, copy, layouts and scene code were prepared in advance, and no external model was called. Mochi did the fetching, checking, layout, measuring, review and export. The detailed guides are in Simplified Chinese. [What we tested](docs/validation.md)

## Install and verify

> **Before installing**　Both builds run only on your own computer. The interface is in Simplified Chinese. They are not notarized by Apple or signed for Windows. Read the steps below and [Apple’s guidance](https://support.apple.com/en-us/102445). Back up your projects before upgrading.

The [Mac ZIP](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip) (775 MB) needs Apple silicon and macOS 13.5 or later, and includes everything for making video. The [Windows ZIP](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip) (69 MB) runs on 64-bit Windows 10 or 11. It handles articles, cards and topic research, but cannot make or study video yet. The last desktop app is [v0.2.0](https://github.com/PLA-yi/mochi-local/releases/tag/v0.2.0).

### On a Mac

1. Save the [Mac ZIP](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip) and its [checksum](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-mac-arm64.zip.sha256) to Downloads. Run the commands below in Terminal. Stop if the result is not `OK`.
2. Unzip the entire folder. Keep **启动 Mochi.command** next to the **runtime** folder and double-click it. The first launch unpacks the video tools (about 1.7 GB, no download, usually under a minute).
3. Leave Terminal open while using Mochi. To stop the service, press **Control + C** in that window. If the browser does not open, use the local address shown in Terminal.

```sh
cd ~/Downloads
shasum -a 256 -c Mochi-Local-Web-0.3.0-mac-arm64.zip.sha256
```

Projects are stored in `~/Documents/Mochi Web/` and settings in `~/Library/Application Support/Mochi Web/data/`, separate from the old desktop app. Click **配置 AI 模型** to connect your own provider. Background tasks may use your quota.

### On Windows

1. Download the [Windows ZIP](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip) and compare its hash with the [checksum](https://github.com/PLA-yi/mochi-local/releases/download/web-v0.3.0/Mochi-Local-Web-0.3.0-win-x64.zip.sha256) using the command below.
2. Right-click the ZIP and choose **Extract All**. Do not start it from inside the ZIP.
3. Double-click **启动 Mochi.cmd**. If SmartScreen appears, check the source and hash first, then choose **More info → Run anyway**. A console window opens, followed by your browser. Closing the console window stops Mochi.

```powershell
Get-FileHash .\Mochi-Local-Web-0.3.0-win-x64.zip -Algorithm SHA256
```

Projects are stored in `Mochi Web` inside your Documents folder and settings in `%APPDATA%\Mochi Web\data`. Images and page captures use Edge or Chrome.

## Keep reading

| If you want to know | Read |
| --- | --- |
| How each harness runs and where its floor is | [Crawler](docs/crawler.md) · [Creative](docs/harness.md) · [Motion](docs/film.md) |
| How a preference is saved or forgotten | [Memory](docs/memory.md) |
| What stays local and what goes to a provider | [Architecture](docs/architecture.md) |
| Where a feature lives | [Feature map](docs/features.md) |
| What was tested and what was not | [Release checks](docs/validation.md) |
| Another complete example | [One bookshop essay, three formats](docs/bookshop.md) |

Projects, media and settings are stored on your computer. Fetching, web search and remote models connect to their own services, and relevant text, media and preferences may be sent to the provider you choose. Provider charges may apply.

---

This repository distributes release builds, documentation and examples. The application source code is private. GitHub’s automatic source archives contain the public repository files only.

[All releases](https://github.com/PLA-yi/mochi-local/releases)　·　[Report a bug](https://github.com/PLA-yi/mochi-local/issues/new?template=bug.yml)　·　[Suggest a feature](https://github.com/PLA-yi/mochi-local/issues/new?template=feature.yml)　·　[简体中文](README.md)
