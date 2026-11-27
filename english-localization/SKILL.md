---
name: english-localization
description: How to turn a video in another language (for example Chinese) into an English version for YouTube, TikTok and similar platforms - translation, English voice-over, voice change, English subtitles, multi-language audio tracks, lip sync, disclosure labels, free options first and typical costs. Use before dubbing or subtitling a video for English-speaking viewers.
---

# Making an English version of a video

Facts about prices and platform rules below were checked in November 2026 (marked "checked Nov 2026"). Prices and rules change; re-check anything older than about two weeks before relying on it. Facts without a source link are reported or observed and should be verified.

## Five things to know first

1. Voice conversion cannot translate. "Voice change" turns one voice into another voice in the same language. To get English you need an English script and an English reading: either a dubbing API that does everything in one pass, or speech-to-text (Whisper) -> translation -> English text-to-speech -> optionally voice conversion.
2. YouTube has a free automatic dubbing feature. In its language list, Chinese can only be dubbed into English, and there is no "expressive speech" option for it. After dubbing you cannot edit the result; you can only delete it or regenerate it. You can choose to review before publishing. Check YouTube Studio -> Settings -> Channel -> Feature eligibility for "Advanced features" and Channel -> Advanced settings for "Allow automatic dubbing". Advanced features may require ID or video verification by the account owner. (checked Nov 2026)
3. There is no clean effect data. No controlled comparison exists for subtitles-only vs dubbing, Chinese-to-English dubbing, or small channels. The only official numbers: creators using multiple audio tracks report more than 25 percent of watch time from other languages, and auto-dubbed versions average about 75 percent of the original's watch time. A dubbing vendor claims AI tracks are 4 to 10 times worse than professional dubbing, but it sells professional dubbing. (checked Nov 2026)
4. Dubbing does not rescue a weak opening. If viewers leave in the first ten-odd seconds of the original, they leave in the English version too.
5. Do not dub a screen recording whose on-screen interface is in the source language. The viewer still sees foreign text, and a dub plus subtitles cannot fix that. Dub only material without source-language on-screen text: English-interface recordings, live action, animation or drama, and fully English-staged material. Re-record with an English interface when it matters.

## Order of work for one video

1. Look only, change nothing: find out whether the channel has the YouTube features above.
2. Get the textless master (no burned-in subtitles) and the subtitle file from the editing project. Burned-in source subtitles stay on screen under an English audio track. Cropping, blurring or AI-filling the subtitle area have no independent quality comparisons; re-exporting a clean master from the edit is best and reusable for any language.
3. Clean the audio if it came from a phone or a screen recording with a voice. Measure the noise floor with `ffmpeg -af astats` and listen to 5 seconds where nobody speaks; the average alone can miss audible noise. Fix with a source-separation tool (keep only voice), or ffmpeg `afftdn` / `arnndn` plus `highpass`. Background tracks kept by a dubbing service carry the noise to the English version. Compare before and after so the voice is not thinned. Paid voice isolators exist but cost credits; use free methods first.
4. Try the free path first: turn on YouTube automatic dubbing for one video with "publish manually". Listen for names and terms, whether speakers are distinguishable, and speech that has been squeezed too fast.
5. In YouTube Studio's Languages area enter the English title and description by hand and add an English thumbnail; automatic dubbing does not do these.
6. Upload English subtitles as a subtitle track, not burned in: Whisper for the source transcript, then translate.
7. For a better dub, run a paid dubbing service on the same video and upload the audio track yourself: Studio -> Languages -> choose the video -> Add language -> Dubbing -> Add -> select the file -> Publish. The file should be audio only, about the same length as the video, with music and effects close to the original track. If that language already has an automatic dub, delete it first. A second track whose music and effects differ greatly from the original may be removed.
8. Disclose AI use before publishing: answer YouTube's altered or synthetic content question truthfully and use TikTok's AI label.
9. TikTok gets its own file: export a watermark-free English master and re-edit it for TikTok, with English subtitles burned in (no official subtitle upload found) and no audio track switching on TikTok.
10. After 28 days compare: share of English viewing, and average view duration of the English track against the original (the official 75 percent figure is the benchmark).

## Dubbing via an API (example)
Most dubbing services follow a similar flow; ElevenLabs is used here only as an example (no affiliation; follow its current API documentation). You upload a file with the source and target language, wait until the job finishes, then fetch the English audio and the English transcript (SRT). Note that this uploads your video to a third-party service; only do it with material you are willing to send. Read the transcript before shipping: check names, numbers and terms. Swap the English audio into the video with ffmpeg (`-map 0:v -map 1:a`). Loudness: dubbed tracks can come out quiet (sometimes much quieter than the original); measure first, then normalize with `loudnorm=I=-16:TP=-1.5:LRA=11`. Re-encoding the video with libx264 at a moderate CRF (about 22) and a capped bitrate can shrink the file a lot with little visible loss, which also makes web uploading easier.

## Costs (official price pages, checked Nov 2026; vendors named as examples only, no affiliation)

| What | Per minute | 12 minute video |
|---|---|---|
| YouTube automatic dubbing | 0 | 0 |
| ElevenLabs automatic dubbing v1 (API, no watermark) | $0.50 | about $6 |
| ElevenLabs automatic dubbing v1 (API, watermarked) | $0.33 | about $4 |
| ElevenLabs automatic dubbing v2 (trial period) | $2.20 | about $26 |
| ElevenLabs voice changer | $0.12 | about $1.4 |
| Sync lipsync-2 | $2.40 to $3.00 | about $29 to $36 |

- ElevenLabs bills in credits: dubbing without watermark is 3000 credits per minute. Plans: Starter $6 gives 30,000 credits (not enough for one 12-minute video at 36,000), Creator $22 gives 121,000 (about 3 videos), Pro $99 gives 600,000. Real consumption can differ from the official estimate. The two official pages disagree on minutes per plan; dub one short clip and read the credit change before buying.
- Free-tier dubs carry a watermark and cannot be published as is.
- Skip lip sync at first: no data shows English viewers mind mismatched mouths.

## Things platforms suppress
- TikTok: repackaged content with nothing new does not enter the recommendation feed (not a ban). Content carrying another platform's watermark or logo does not either. Never upload a watermarked download from another app.
- YouTube: putting an English version of the same video on a second channel was called duplicate content by a third party; the official page does not mention translation or dubbing. Adding an audio track in the same channel is a built-in feature. A third party says the consequence of duplicate content can be losing monetization for the entire channel (reported; not stated on the official page). The official "reused content" section says content that is not clearly yours may be treated as reused; write in the description that this is the English version of which video and that it is your own content.
- Both platforms require labeling realistic AI content. Repeated failure to label on YouTube can lead to removal or suspension of monetization eligibility; on TikTok, removal or limited reach.

## What real creators did (observed Nov 2026, from public channel pages)
- The large Chinese-language creators found that went international did the same thing: opened a separate new English channel and made content again for an English audience, rather than dubbing Chinese videos. Examples ranged from tens of thousands to a few million subscribers on the English channel.
- No public report was found of a small (under 100,000 subscribers) Chinese-native AI channel dubbing videos into English and posting them as new videos on the same channel, so doing so is an experiment.
- Reports from small channels testing YouTube auto-dubbing mostly show low numbers: for example one Vietnamese channel's English dub got only 0.5 percent of views with an average view of 1:12 vs 4:38 for the original (tested by a tool vendor). None concerned Chinese to English.
- The one numeric TikTok example was negative: an account with 300,000 followers on a Chinese platform that moved dozens of videos with English subtitles got mostly a few hundred views (reported by a tool vendor's blog).

## Undecided questions (do not state as facts)
- Add an audio track vs open a separate English channel: one very large creator merged a secondary channel back into the main one; localization vendors say small channels should open a separate one. Nobody addressed Chinese-language channels or channels with very few subscribers.
- Whether English viewers prefer dubs or subtitles: one study says dubs, one survey says subtitles; they measure different things.
- Who can use YouTube auto dubbing: an official blog (2026-02-04) says everyone; the help page says eligible creators.
- Real quality of YouTube's Chinese-to-English dub: no evaluation; listen yourself.
- Whether TikTok needs a separate label for an AI dub, and whether a translated dub counts as "something new": no official statement.
