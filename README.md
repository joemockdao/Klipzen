# Klipzen

<p align="center">
  <img src="screenshots/icon.png" alt="Klipzen Logo" width="128" height="128" style="border-radius: 28px; box-shadow: 0 4px 12px rgba(0,0,0,0.15);"/>
</p>

<h3 align="center">Klipzen</h3>

<p align="center">
  <b>A free, native video editor for Mac — trim, style, caption, and export in minutes.</b>
</p>

<p align="center">
  <a href="https://github.com/joemockdao/Klipzen/releases/latest">
    <img src="https://img.shields.io/github/v/release/joemockdao/Klipzen?style=flat-square&color=0066cc&label=Version" alt="Latest Version">
  </a>
  <img src="https://img.shields.io/badge/macOS-14.0%2B-brightgreen?style=flat-square&logo=apple" alt="macOS Support">
  <img src="https://img.shields.io/badge/SwiftUI-Native-orange?style=flat-square&logo=swift" alt="Built with SwiftUI">
  <img src="https://img.shields.io/badge/Apple-Notarized-success?style=flat-square&logo=apple" alt="Apple Notarized">
  <img src="https://img.shields.io/badge/License-Free-blue?style=flat-square" alt="100% Free">
  <a href="https://github.com/joemockdao/Klipzen/releases">
    <img src="https://img.shields.io/github/downloads/joemockdao/Klipzen/total?style=flat-square&color=brightgreen&label=Downloads" alt="Total Downloads">
  </a>
  <a href="https://github.com/joemockdao/Klipzen/stargazers">
    <img src="https://img.shields.io/github/stars/joemockdao/Klipzen?style=flat-square&color=yellow&label=Stars" alt="GitHub Stars">
  </a>
</p>

<p align="center">
  <a href="https://github.com/joemockdao/Klipzen/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest_Release-0066cc?style=for-the-badge&logo=apple&logoColor=white" alt="Download Klipzen">
  </a>
</p>

---

Klipzen is a fast, native SwiftUI video editor for Mac, made for people who want to cut, style, and share a video in minutes. Import multiple clips, trim and reorder them, add filters, transitions, captions, and music, then export in vertical, square, or widescreen formats ready for social media — all running locally on your Mac.

**Jump to:** [What's new](#-whats-new) · [How it works](#-how-it-works) · [Features](#-key-features) · [AI agents](#-edit-with-your-ai-agent-mac) · [Shortcuts](#️-keyboard-shortcuts) · [Install](#️-requirements--installation)

**Works with your AI agent:** ask Claude Code, Codex, OpenCode, or Antigravity for “a 30-second reel with subtitles” and watch the edit happen live in Klipzen. [Learn more ↓](#-edit-with-your-ai-agent-mac)

![Klipzen editor on the Mac: preview, Edit by Text panel with the video transcript, and full-width timeline](screenshots/editor.png)

> [!NOTE]
> **Free & ad-free:** Klipzen is a personal, independent project. No subscriptions, no watermarks, no ads, no account required.

<p align="center">
  ⭐ If Klipzen is useful to you, <a href="https://github.com/joemockdao/Klipzen/stargazers">starring the repo</a> helps other people find it.
</p>

---

## ✨ What's New

### 1.2.3: sound in sync, smarter tools
* **Sound stays in sync at any speed.** Clips sped up or slowed down no longer leave the sound behind the picture.
* **Transitions fit short clips.** A transition longer than the clips around it used to make the export fail; now it is shortened to fit.
* **Warm, Cold, and Sunset filters fixed.** They were swapped. Projects that already use them will look different.
* **Cleaner cuts in Edit by Text**, even when a sentence ends with a number.
* **Better translation and dubbing.** Whole sentences are translated instead of a few words at a time, and voices dubbed by an AI agent no longer overlap.
* **Cut to the beat is exact**, so the cuts stay on the music through the whole song.

Recommended for everyone. [Release notes →](https://github.com/joemockdao/Klipzen/releases/tag/v1.2.3)

### 1.2.2: exports you can trust
* Projects without sound can be exported, with no black flashes at the cuts and true colors under titles and images. [Release notes →](https://github.com/joemockdao/Klipzen/releases/tag/v1.2.2)

### 1.2: a new way to edit
* **Edit by Text**: cut the video by cutting its transcript.
* **Smart editing**: remove pauses and filler words, cut on the beat of the music, reframe for vertical formats.
* **Picture-in-picture**: place a second video on top of the main one.
* **A redesigned Mac editor** with a full-width timeline, menu bar commands, and keyboard shortcuts.
* **AI agents**: describe the edit you want and watch it happen on the timeline.

---

## 🎞️ How It Works

Klipzen has one main screen: the preview at the top, the timeline below it, and the tools along the bottom. Everything you change shows up in the preview right away. One exception: while a color filter is on, the preview leaves out transitions and picture-in-picture videos; the exported video includes them.

1. **Create a project.** Click **New** in the project list and give it a name, or just drop videos from Finder onto the list. Projects save themselves while you work, and **Resume last project** takes you back to where you left off.
2. **Import your clips.** Click **Import** and choose videos from your photo library or from Files, then click an imported video to add it to the timeline. Choose **Photo** to turn still pictures into clips. Your original files are never modified.
3. **Make the cut.** Drag the edges of a clip to trim it, press **⌘B** to split it at the playhead, and hold a clip, then drag it, to change the order. If people talk in the video, open the **Transcript** (⌥⌘T) and cut sentences instead of searching for them on the timeline. **Cut pauses** removes the silences for you.
4. **Give it a look.** Select a clip and add a color filter, adjust the colors by hand, add a transition to the next clip, change the speed from 0.25x to 4x (voices keep their natural pitch), or blur a face.
5. **Add words and sound.** Add titles, automatic subtitles, or animated captions. Import music, record a voiceover, or have a text read aloud. Music can lower itself while someone is speaking.
6. **Pick the format.** In **Canvas**, choose 16:9, 9:16, 1:1, or 4:3, and what fills the empty space around your clips: the clip itself, blurred, a gradient, or a color.
7. **Export.** Press ⌘E, choose the format and the quality, and save the video to your Mac or to Photos.

Changed your mind? **⌘Z** undoes each step, including the automatic edits. The built-in **Guide** explains each feature step by step and can be searched.

---

## 🔒 Trust & Security (Apple Notarized)

* **Signed & Notarized**: Every release is signed with a valid Apple **Developer ID** and notarized by Apple's automated notary service, so it opens without security warnings on macOS.
* **On-Device Processing**: Video composition and export run entirely through Apple's native AVFoundation — your video files are never uploaded anywhere. Translation also runs on-device via Apple's Translation framework (macOS 26+ on Mac). Speech recognition (subtitles, Edit by Text, filler words, voice translation) runs on-device whenever possible; if it isn't available, Klipzen may send the audio to Apple's speech recognition service, only after you allow Speech Recognition access.
* **AI Agents Stay Local**: The AI agent connection is off until you switch it on. It only accepts connections from your own Mac (never from the network) and every request needs a secret key that only you can copy. Keep in mind that your agent may send what it reads from the project (for example a transcript or a preview frame) to its own AI service, under that service's terms.
* **Closed-Source Notice**: This repository hosts precompiled releases only — the source code is private. Independent security audits are always welcome.

---

## 🤖 Edit with Your AI Agent (Mac)

Klipzen can be driven by the AI agent you already use. Describe the video you want, and the agent edits it inside the app while you watch: every change appears live on the timeline, can be undone with ⌘Z, and can be fine-tuned by hand afterwards.

<p align="center">
  <img src="screenshots/agents.png" alt="Klipzen AI Agents panel: three guided steps to turn on the connection, connect your agent, and try a request" width="60%"/>
</p>

**What you can ask for**
* *“Make a 30-second vertical reel from this project with animated subtitles.”*
* *“Remove the silences and the filler words, then add background music.”*
* *“Find where I talk about the price and keep only that part.”*
* *“Translate the subtitles into Spanish and dub the voice.”*
* *“Add my logo in the corner and export for Instagram.”*
* *“Review the project and tell me what to improve before exporting.”*

**Set up in three steps**
1. In the project list, click the ✨ button and switch on **Allow control from AI agents**.
2. Pick your agent, click **Copy command**, and paste it once in Terminal (for Codex, **Copy configuration** and paste it into its config file). The panel shows a green check when the agent connects.
3. Open your agent and ask for an edit. Keep Klipzen open while it works.

**What the agent can do**
* **Find the material**: search your Photos library and your music folder, look at the clips, and read the transcript to pick the best moments.
* **Edit**: cut, reorder, remove pauses, cut to the beat, reframe, blur faces and plates, and add titles, captions, music, voiceovers, images, and picture-in-picture videos.
* **Keep your style**: save your font, colors, and logo once in the **brand kit**, and the agent applies them to any project.
* **Try alternatives safely**: it can save a checkpoint before a big change and go back to it.
* **Check and deliver**: it reviews the project for problems such as unreadable texts or music that stops abruptly, exports several formats in one go, and creates a cover image.

**You stay in control:** a banner shows when the agent is working, with a **Stop** button. Deleting a project always asks for your confirmation.

**Supported agents:** [Claude Code](https://claude.com/product/claude-code), [Codex](https://github.com/openai/codex), [OpenCode](https://opencode.ai), and [Antigravity](https://antigravity.google). The agent itself (and any account or subscription it requires) is not part of Klipzen.

---

## 🚀 Key Features

### 🎬 Timeline Editing
Import multiple video clips from Photos, Files, or your library, arrange them on a multi-track timeline, and trim, split, reorder, or multi-select clips for batch actions (delete, mute, speed change). Full undo/redo history and autosave — pick up right where you left off.

### 📝 Edit by Text
Read your video as text: click a word to jump to it, select a sentence and cut it, or choose **Keep only this** to turn the best part into a highlight. The timeline updates to match, and a single undo brings everything back. Open it with ⌥⌘T, choose the spoken language, and click **Transcribe the speech**.

### ⚡ Smart Editing
* **Cut pauses**: find and remove silences, and optionally filler sounds (“um”, “uh”) and repeated words, in one step.
* **Cut to the beat**: Klipzen finds the exact tempo of your music and adjusts the clips so the cuts land on it.
* **Auto reframe**: switch to a cropped format such as 9:16 with each clip centered on its subject, then drag the frame to adjust it by hand.

### 🪟 Picture-in-Picture
Click **Overlay** to place a second video on top of the main one for reactions, webcam shots, or before/after comparisons. Set its position, size, opacity, and volume. It stays with its scene when you cut, move, or speed up clips, and your AI agent can add it for you.

### 🎨 Color Filters & Grading
Apply one of 11 built-in cinematic presets (Cinematic, Vintage, Atmospheric, B&W, Faded, Cold, Warm, Drama, Chrome, Sunset, Matte), or fine-tune brightness, contrast, saturation, and more with manual color grading sliders. On the Mac, the controls sit beside the preview and the picture changes as you drag.

### ✂️ Transitions
Add Fade, Cross Dissolve, Slide, Wipe, or Zoom transitions between clips, with adjustable duration — live preview included. On very short clips, the transition is shortened to fit. Backgrounds and color filters blend smoothly from one clip to the next in the exported video.

### 🔤 Titles & Animated Captions
Drop in quick-start title, lower-third, subtitle, and badge presets, or fully customize text style and animation. Generate word-by-word animated captions (karaoke, pop, spotlight styles) automatically from speech. Titles, subtitles, and images follow their scene when you cut, move, or speed up clips.

### 🗣️ Auto Subtitles, Translation & Voice Dubbing
Speech recognition generates subtitles automatically from your video's audio, on-device whenever possible. Translate subtitles into another language, sentence by sentence and with their timing kept, or go further with **Voice Translation**: recognize the spoken audio, translate it, and generate a dubbed voiceover with natural-sounding voices — all without leaving the app.

### 🖼️ Photos to Video
Turn still photos into video clips with a smooth Ken Burns pan-and-zoom effect and crossfade transitions.

### 🫥 Face & Plate Blurring
Automatically track and blur faces or license plates across a clip to protect privacy before sharing.

### 🔊 Audio Tools
Import background music, record a voiceover, generate text-to-speech narration, fine-tune fade in/out, and duck music automatically under dialogue. Waveform preview included.

### 📐 Canvas & Aspect Ratio
Choose your canvas aspect ratio and fill the empty space around a clip with its own blurred picture, a gradient, or a solid color. Then override it per export with one-tap presets for **TikTok/Reels (9:16)**, **Instagram (1:1)**, or **YouTube (16:9)** — without touching your original project.

### 🖥️ Built for the Mac
A full-width timeline with a resizable preview, fit-to-window and pinch zoom, and live scrubbing. Full menu bar commands and [keyboard shortcuts](#️-keyboard-shortcuts). Drag & drop works too: drop videos or audio from Finder onto the editor, or onto the project list to start a new project.

### 📤 Flexible Export

| Quality | Format | Best for |
|---|---|---|
| **Maximum Quality** | HEVC, MOV | Archiving, YouTube, further editing |
| **High Quality** | 1080p, MP4 | Most social platforms |
| **Standard Quality** | 720p, MP4 | Small files, quick sharing |

Save straight to your Mac or to your Photos library.

**About HDR:** Maximum Quality keeps the HDR of your clips. If the project uses titles, subtitles, images, color filters, color grading, or blur, the video is exported in standard range (SDR) instead, so the colors stay right.

---

## ⌨️ Keyboard Shortcuts

| Keys | Action |
|---|---|
| **Space** | Play or pause |
| **⌘B** | Split the clip at the playhead |
| **Q** / **W** | Trim the start / end of the clip to the playhead |
| **⌘D** | Duplicate the clip |
| **Delete** | Remove the selected clip |
| **M** | Mute or unmute the clip |
| **,** / **.** | One frame back / forward |
| **⇧←** / **⇧→** | One second back / forward |
| **⇧↑** / **⇧↓** | Previous / next cut |
| **⌥⌘T** | Show or hide Edit by Text |
| **⌘+** / **⌘−** | Zoom the timeline in / out |
| **⌘I** / **⇧⌘I** | Import video / audio |
| **⌘E** | Export |
| **⌘Z** / **⇧⌘Z** | Undo / redo |

---

## 📸 Screenshots

<p align="center">
  <img src="screenshots/export.png" alt="Klipzen export options" width="80%"/>
</p>
<p align="center">
  <img src="screenshots/toolbar.png" alt="Klipzen editing toolbar: import, voiceover, text to speech, split, canvas, text, subtitles, captions" width="80%"/>
</p>

---

## 🛠️ Requirements & Installation

### Requirements
* **macOS 14.0** or later (macOS Sonoma and newer)
* **macOS 26.0** or later is required for the automatic subtitle translation and voice translation features specifically — everything else in the app works from macOS 14.0 up.
* **AI agent editing** requires one of the supported agents installed on the same Mac (see [Edit with Your AI Agent](#-edit-with-your-ai-agent-mac)). It is optional: the app works fully without it.
* Klipzen will ask for **Photos** access to import and save videos, and for **Microphone** / **Speech Recognition** access only if you record a voiceover or use features that need them, such as automatic subtitles, Edit by Text, or filler word removal.

### Installation
1. Download the latest `.dmg` from the [Latest Releases](https://github.com/joemockdao/Klipzen/releases/latest) page.
2. Open the DMG file and drag **Klipzen** into your **Applications** folder.
3. Launch the app and grant permissions when prompted.

**Updating from an earlier version:** replace the app in your Applications folder. On first launch, Klipzen moves the media files of your projects from your Documents folder to its own folder (`~/Library/Application Support/JoeVideoEdit`), so they are no longer uploaded to iCloud Drive. Once they have moved, versions up to 1.2.0 can't find them, so going back to an older version is not recommended.

---

## 🌍 Languages

Klipzen automatically follows your macOS system language:
* 🇮🇹 Italian
* 🇬🇧 English

---

## 📬 Feedback & Support

Found a bug or have a feature idea? Your feedback shapes Klipzen.
* **Open an issue**: [github.com/joemockdao/Klipzen/issues](https://github.com/joemockdao/Klipzen/issues)
* **Start a discussion**: [github.com/joemockdao/Klipzen/discussions](https://github.com/joemockdao/Klipzen/discussions)

### Other Apps by the Developer
* 🧹 [CleanMacJoe](https://github.com/joemockdao/CleanMacJoe) — Free macOS disk cleaner, duplicate finder, and app uninstaller.
* 🛌 [SleepRec](https://apps.apple.com/it/app/sleeprec/id1528754113) — Advanced sleep analysis and rest tracker.
* 📝 [JoeNote](https://apps.apple.com/it/app/joenote/id6738133424) — Sleek notes and reminders organizer.
* 🔗 [Linktree](https://linktr.ee/joemockdevmobile) — All my projects in one place.

---

## 🧩 Other apps by Joe

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/joemockdao/ScreenShotJoe"><img src="https://raw.githubusercontent.com/joemockdao/ScreenShotJoe/main/icon.png" width="64" height="64" alt="ScreenShotJoe"><br><b>ScreenShotJoe</b></a><br>
      <sub>App Store &amp; Google Play screenshot maker for Mac</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/joemockdao/CleanMacJoe"><img src="https://raw.githubusercontent.com/joemockdao/CleanMacJoe/main/screenshots/icon.png" width="64" height="64" alt="CleanMacJoe"><br><b>CleanMacJoe</b></a><br>
      <sub>Disk cleaner, duplicate finder &amp; app uninstaller for Mac</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://apps.apple.com/app/sleeprec/id1528754113"><img src="https://raw.githubusercontent.com/joemockdao/ScreenShotJoe/main/screenshots/sleeprec-icon.png" width="64" height="64" alt="SleepRec"><br><b>SleepRec</b></a><br>
      <sub>Record and understand your sleep sounds — free for iPhone</sub>
    </td>
  </tr>
</table>

---

## 📄 License

Klipzen is free to download and use, for personal and commercial projects. The videos you create with it are yours.

You may not redistribute, sell or modify the app, or reverse engineer it. The source code is private; this repository hosts precompiled releases only.

Klipzen is provided "as is", without warranty of any kind. The author is not liable for any damage arising from its use.

© 2026 Giovanni Trenta
