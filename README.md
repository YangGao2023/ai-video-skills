[English](README.md) | [简体中文](README.zh-CN.md)

# AI Video Skills

Twenty-five plain-text skills for Claude Code and Codex that cover the whole workflow of making a video with AI: writing and reviewing the script, storyboarding and prompting video models, performance and post-production, titles and covers, publishing to several platforms, reviewing results, and studying other people's hits. They are written as Agent Skills: each folder holds a `SKILL.md` with a name and description that your agent loads when the task matches. Everything is readable text. There are no scripts to execute, and nothing sends data anywhere. A video series will walk through one skill per episode.

## Skills, in workflow order

| Stage | Skill | What it does |
|---|---|---|
| 0. Plan the production | [ai-drama-production](ai-drama-production/) | Map of a whole AI-generated drama or short film pipeline, from script to release: step order, gates before spending money, a shot ledger, and a blind-audience review of the finished cut. |
| 0. Plan the production | [faceless-tech-explainer](faceless-tech-explainer/) | Production method for faceless 2-5 minute tech tutorials, tool tests and product films: topic choice, real footage and screen recordings instead of generated UI, a locked visual style, pacing, voice and subtitles. |
| 1. Write the script | [script-writing](script-writing/) | A method for writing serialized series, short dramas and AI-generated films: series bible plus cross-episode ledger, per-episode scripts, spoken-language dialogue, pacing for roughly 8-minute episodes, and a pre-writing and post-writing self-check list. |
| 2. Review the script | [script-blind-review](script-blind-review/) | A layered manual review process for serialized scripts, short dramas, AI films or novels: blind readers, expert roles, a fresh re-read, and a sign-off that any later edit invalidates. |
| 3. Storyboard and video prompts | [shot-prompts](shot-prompts/) | Storyboard a scene into shots and write the text prompt for an AI video model (reference-image driven models such as Seedance-class tools). |
| 3. Storyboard and video prompts | [veo-prompts](veo-prompts/) | Prompting Google's Veo and the Omni Flash model in Flow or the Gemini API: prompt structure, dialogue and sound syntax, reference images, clip length and extension, vertical video, safety filter behaviour, and a pre-submit checklist. |
| 3. Storyboard and video prompts | [character-reference-sheets](character-reference-sheets/) | Make the reference images that keep people, props and places consistent in AI video: neutral-light character sheets, isolated props, scene masters with a fixed lighting sentence, reverse shots, first/last frame pairs, QA checklist. |
| 3. Storyboard and video prompts | [blockout-previs](blockout-previs/) | Grey-box 3D previs in Blender for shots with several people or tight continuity: place cameras and blocking first, render a small reference clip, and know what it does and does not control. |
| 3. Storyboard and video prompts | [fix-with-evidence](fix-with-evidence/) | When an AI video shot comes out wrong: record the facts, find how others fixed it, write a source beside every change, and refuse changes that have no source. |
| 4. Performance | [acting-for-ai-video](acting-for-ai-video/) | Write expressions, gaze, tears, dialogue delivery and body action into AI video prompts so people look like real people instead of masks or cartoons. |
| 5. Post-production and localization | [post-production](post-production/) | What to do after footage is shot or generated - the order of steps for assembling an episode, color, voice and sound mixing, burned-in subtitles, title and caption cards, export, and publish-ready assets, with ffmpeg-level methods. |
| 5. Post-production and localization | [english-localization](english-localization/) | How to turn a video in another language (for example Chinese) into an English version for YouTube, TikTok and similar platforms - translation, English voice-over, voice change, English subtitles, multi-language audio tracks, lip sync, disclosure labels, free options first and typical costs. |
| 6. Title, cover, release copy | [video-packaging](video-packaging/) | How to package a video: title, thumbnail, first seconds, and which numbers to check after publishing. |
| 6. Title, cover, release copy | [cover-specs](cover-specs/) | Use before making a cover or thumbnail for any video (YouTube long-form and Shorts, TikTok, Instagram Reels, Facebook, Douyin, Xiaohongshu, Bilibili, X). |
| 6. Title, cover, release copy | [series-release-copy](series-release-copy/) | Use before writing publish copy for a series, short drama, trailer or episode split - titles, descriptions, hashtags and pinned comments for Douyin, YouTube and TikTok - based on what has worked for others, with small-sample counts, instead of improvising titles. |
| 7. Publish to platforms | [multi-platform-release](multi-platform-release/) | Planning one video for several overseas platforms (YouTube, TikTok, Instagram, Shorts) - which platform is primary, what version each needs, how to design a long video that splits into three or four parts and rejoins, per-platform length lines, watermark pitfalls, and a horizontal versus vertical decision table. |
| 7. Publish to platforms | [tiktok-account-setup](tiktok-account-setup/) | Start a US-facing TikTok account and get the key switches right - personal versus business account, AI-generated content label, commercial content disclosure, feature thresholds, web upload and scheduling, automation rules. |
| 7. Publish to platforms | [youtube-small-channel](youtube-small-channel/) | Use when a new or small YouTube channel's videos get almost no impressions, when planning what to publish to grow subscribers, or when you want realistic numbers from other small channels. |
| 7. Publish to platforms | [posting-schedule](posting-schedule/) | What is known about when to publish and how often: official YouTube and TikTok statements, why most best-time charts are unreliable, and how to test a schedule with your own numbers. |
| 7. Publish to platforms | [promotion-link-rules](promotion-link-rules/) | Before mentioning your own product or placing a link: what Douyin's convention forbids, where YouTube and TikTok allow links, AI-content labelling, and the grey areas with no evidence either way. |
| 8. Review after publishing | [video-performance-review](video-performance-review/) | Use after publishing short or long videos to review them: where to read each metric on YouTube and Douyin dashboards, how to separate paid views from organic ones, the order to read metrics in, how to triage comments, and how to write a testable hypothesis for the next video. |
| 8. Review after publishing | [comment-demand-mining](comment-demand-mining/) | Turn comments into a demand signal: a classification and ledger, each platform's comment tools, what platforms say about replying, and a ladder for checking that people would pay. |
| 8. Review after publishing | [audience-fit-and-paid-promotion](audience-fit-and-paid-promotion/) | Tell whether a video reaches the right people and what to check before paying for promotion: six numbers per video, where topics come from, what paid views do not buy, a test protocol. |
| 9. Study other people's hits | [distill-video](distill-video/) | Break down someone else's video into a reproducible recipe. |
| 9. Study other people's hits | [watch-video](watch-video/) | Understand the content of a video (local file or URL) without watching it in a player. |

Skills mention each other by name where they hand off (for example `video-packaging` points to `cover-specs`), so installing all of them is the simplest choice.

## Install

Claude Code:

```
for d in ai-video-skills/*/; do [ -f "$d/SKILL.md" ] && cp -r "$d" ~/.claude/skills/; done
```

Codex: the same command with `~/.codex/skills/` as the destination. On Windows, copy each skill folder into the `.claude\skills` or `.codex\skills` folder inside your user directory. Restart the agent session afterwards. Then ask for a task in plain words, for example "break down this video for me" or "review how my last three videos did".

## What to expect

- Facts about platforms (sizes, thresholds, rules) were checked in November 2026 and are labelled with how solid they are: official, second-hand, or our own observation. Platforms change; re-verify before you rely on a number.
- Counts from small samples are labelled as small samples. Where a source could not be verified, the skill says so rather than guessing.
- Each skill folder has a short README with an example-output placeholder and a link slot for its video.

## Run these skills from your phone: YAAH

YAAH is an iPhone app that lets you direct the Claude Code and Codex agents already running on your own Mac or Windows PC, by voice or by typing. When an agent needs permission, the request appears on your phone and you tap Allow or Deny. You can follow what it is doing step by step while you are away from your desk, as long as your computer is on and online.

- App Store: https://apps.apple.com/us/app/yaah-ai-agents/id6780028804
- Website: https://yaah.ai

<p>
<img src="assets/yaah-01-home.jpg" alt="YAAH home screen" width="220">
<img src="assets/yaah-02-assistant-chat.jpg" alt="Chatting with an assistant" width="220">
<img src="assets/yaah-04-agent-task.jpg" alt="An agent working on a task" width="220">
</p>

## License

MIT, see [LICENSE](LICENSE). You may modify and use these skills commercially. The names are not licensed; see [TRADEMARK.md](TRADEMARK.md).
