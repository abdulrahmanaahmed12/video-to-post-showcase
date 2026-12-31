# Qassly · قصّلي

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.svg">
  <img src="brand/logo-light.svg" alt="Qassly" height="48">
</picture>

> Turn one recording into ready copies for short-video platforms, on your own computer.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-555555?style=flat-square&logo=javascript&logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white) ![whisper.cpp](https://img.shields.io/badge/whisper.cpp-555555?style=flat-square) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

## Overview

Preparing a short video means cutting pauses, typing captions, picking a cover and writing the same text for several platforms. This local web app does the preparation and leaves every decision to you. The video stays on your computer and nothing is published.

It also runs in the browser at [qassly.abdulrahmanbh.com](https://qassly.abdulrahmanbh.com): free, with the video processed on the visitor's own device. The folder watching with n8n is only in the desktop version.

## Features

- Silences are found and marked, and each cut can be heard, moved or undone
- Arabic captions that you can edit, split, merge and retime, saved as SRT or burned into the video
- Six caption fonts, any text and box colour, size and height, with the spoken word highlighted
- Cut by word, with suggestions for hesitations and repeats
- Opening title, your handle and logo, progress bar, gentle zoom and sound at cuts
- Wide video turned vertical, short clips suggested from long ones, and optional English lines made on your computer
- Cuts, captions and clips can be dragged on the timeline, with undo and redo
- Title, description, hashtags and cover, checked before approval
- A blurred box over a number or a name, and a beep that also hides the word in every text
- 4:5 and 1:1 sizes, and a picture shown at a chosen moment
- Choose what is done with each video, or everything at once
- A wide video turned tall can follow the face, on your own device
- Several recordings can be joined into one video
- The browser version can be installed and keeps working without internet after the first video
- Hesitations are found from the sound by a small model trained on Gulf Arabic speech, and each cut can be restored
- In the browser version captions are optional, and a short sample can be tried with nothing to download
- The recording before and after, at the same moment
- Copies for YouTube Shorts, TikTok, Instagram Reels and X
- Arabic and English interface, and an optional n8n workflow that watches the folder

## How it works

```mermaid
flowchart LR
    A[Recording] --> B[Silence cuts and captions]
    B --> C[Draft]
    C --> D{You review}
    D -- approve --> E[Copy per platform]
    D -- change --> C
```

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="images/video-to-post1.jpg" alt="Silences found and marked"><br><sub>Silences found and marked</sub></td>
<td width="50%" align="center"><img src="images/video-to-post2.jpg" alt="Arabic captions"><br><sub>Arabic captions</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/video-to-post3.jpg" alt="Title, description and hashtags"><br><sub>Title, description and hashtags</sub></td>
<td width="50%" align="center"><img src="images/video-to-post4.jpg" alt="Cover frame"><br><sub>Cover frame</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/video-to-post5.jpg" alt="Approved copies"><br><sub>Approved copies</sub></td>
<td width="50%" align="center"><img src="images/video-to-post6.jpg" alt="Arabic interface"><br><sub>Arabic interface</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/video-to-post7.jpg" alt="n8n run: a new video starts processing"><br><sub>n8n run: a new video starts processing</sub></td>
<td width="50%" align="center"><img src="images/video-to-post8.jpg" alt="n8n run: the ready notification"><br><sub>n8n run: the ready notification</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/video-to-post9.jpg" alt="Caption fonts and colours"><br><sub>Caption fonts and colours</sub></td>
<td width="50%" align="center"><img src="images/video-to-post10.jpg" alt="Title, handle, progress bar and zoom"><br><sub>Title, handle, progress bar and zoom</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/video-to-post11.jpg" alt="Hide a part and beep a word"><br><sub>Hide a part and beep a word</sub></td>
<td width="50%" align="center"><img src="images/video-to-post12.jpg" alt="Square and 4:5 sizes, picture on the video"><br><sub>Square and 4:5 sizes, picture on the video</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/video-to-post13.jpg" alt="Before and after at the same moment"><br><sub>Before and after at the same moment</sub></td>
<td width="50%"></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/video-to-post14.jpg" alt="Choose what to do with a video"><br><sub>Choose what to do with a video</sub></td>
</tr>
</table>

## Tech stack

- Python (standard library server)
- JavaScript, no framework
- FFmpeg
- whisper.cpp
- n8n

> [!NOTE]
> The pictures were taken from the running app and a temporary local n8n, using an approved short video. Speech recognition did not run while taking them: the caption text is from an earlier whisper.cpp run on the same narration. Title and hashtags were typed for the demo.
