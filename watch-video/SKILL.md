---
name: watch-video
description: Understand the content of a video (local file or URL) without watching it in a player. Tries subtitles first, then frame sampling plus local speech transcription, and uses a cloud multimodal service only with the user's consent. Use when asked to summarize a video, answer questions about a clip, or check whether subtitles exist.
---

# watch-video: how to understand a video cheaply

Pick the cheapest way to understand a video, stop as soon as you can answer, and give the user a short readable summary with timestamps where useful. Tools you may need: yt-dlp, ffmpeg (with ffprobe), and a speech-to-text tool.

## Steps (cheapest first)

1. **URL given: try subtitles first.** With yt-dlp (https://github.com/yt-dlp/yt-dlp) list and fetch subtitle tracks without downloading the video:
   `yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs "en.*" -o "subs.%(ext)s" <url>`
   If the track is good and the question can be answered from text, stop. No frames, no transcription, no cloud.
2. **No subtitles, or a local file: extract frames and transcribe locally, only as much as the question needs.**
   - Duration: `ffprobe -v error -show_entries format=duration -of csv=p=0 <file>`
   - Sample frames evenly by duration. A rough guide: up to 2 minutes, 4 frames; 2 to 10 minutes, 8 frames; over 10 minutes, 16 frames. For N frames over D seconds: `ffmpeg -i v.mp4 -vf "fps=N/D,scale=640:-1" frame_%02d.jpg`
   - Audio and transcript: `ffmpeg -i v.mp4 -ar 16000 -ac 1 a.wav`, then a local speech-to-text tool such as faster-whisper (https://github.com/SYSTRAN/faster-whisper) or whisper.cpp.
3. **Cloud multimodal service (last resort, ask first).** Consider it only if ffmpeg is not available, the file is too large to handle locally, or the question needs fine visual detail that sparse frames cannot answer. Uploading sends the video (or its frames) to a third party. Tell the user which service would receive it and why, and only proceed after they agree. Providers usually cap inline uploads (often around 20 MB; check the current limit) and offer a files API for bigger videos.

## What to say in the summary

- **Where text comes from.** Only an existing subtitle track or audio transcription. Text burned into the picture is not read automatically; if you read it by eye from a frame, say so.
- **Cost.** Only the cloud step can cost money. Local processing costs only compute.
- **Never invent.** If you could not get something (no subtitles, no audio), say so and why. Do not fabricate captions or quotes. Never return an empty answer silently.

## Good habits

- Do not open a video in a visible player or browser tab; pages often autoplay with sound. If you must load a page, mute and pause every media element first and close the tab after.
- Give each video its own new, empty working directory, and run only a few video jobs at once so the machine stays usable.
- If yt-dlp fails with a sign-in or cookies error, report that plainly instead of retrying in a loop.
- If the user wants to know how a video was made (colors, fonts, pacing, effects) rather than what it says, use `distill-video` if you also installed it.
