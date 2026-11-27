---
name: veo-prompts
description: Prompting Google's Veo and the Omni Flash model in Flow or the Gemini API: prompt structure, dialogue and sound syntax, reference images, clip length and extension, vertical video, safety filter behaviour, and a pre-submit checklist. Use before writing a Veo or Omni prompt; it differs from the Seedance-style, image-tag-driven approach.
---

# Veo and Omni prompts

Model and pricing facts below were read from Google's own help and developer pages on **2026-11-20** and go stale quickly (Google swapped models on 2026-11-05 and announced two retirements for 2026-12-05). Treat every number as "as of 2026-11-20, verify before relying". After 2026-12-05 the retirement notes below are void; re-check the model list. Sources are listed in `references/sources.md`; community writing patterns are in `references/community-patterns.md`.

## 1. Models as of 2026-11-20 (Flow help pages)

| Model | Clip length | Reference images | First and last frame | Extend | Notes |
|---|---|---|---|---|---|
| Omni Flash 1.2 (launched 2026-11-05, the new main model) | 3 to 15 s (non-subscribers up to 10 s) | Yes; the API doc says up to 6 images | Yes | Yes, paid plans only, adds 3 to 10 s each time | Built-in sound; readable on-screen text can be requested |
| Veo 3.1 Lite | 4 / 6 / 8 s, 720p | Yes, 8 s clips only | Yes | No | Cheapest |
| Veo 3.1 Fast | 4 / 6 / 8 s | Yes, 8 s only | Yes | No | Retirement announced for 2026-12-05 |
| Veo 3.1 Quality | 4 / 6 / 8 s | No | Yes | No | Retirement announced for 2026-12-05; 100 credits per clip |

- Veo's own Extend feature was closed on 2026-11-05; only Omni 1.2 Extend remains.
- Aspect ratio: the Flow help page only says "both ratios". Google's blog says Flow supports native 9:16 (including with reference images). Where the control sits is not documented on the help page; look in the generation settings menu.
- Sound: Veo 3 onward produces sound with every clip; the help pages do not list sound per model, so listen to the first output.
- Unresolved: the Gemini API doc says Veo 3.1 Lite does not support reference images while the Flow help page says it does (8-second clips); trust the Flow page and test.

## 2. Credit costs (Flow help page, as of 2026-11-20)

| Mode | Non-Ultra | Ultra |
|---|---|---|
| Omni 1.2, 720p, up to 10 s | 3 per second | 3 per second (no discount) |
| Omni 1.2, 360p, up to 10 s | 1 per second | 1 per second |
| Omni 1.2, seconds 11 to 15 | 6 per extra second (720p) | same |
| Omni Extend | 3 per added second (720p) | same |
| Upscale to 1080p | free (clips up to 10 s) | free |
| Upscale to 4K | not available | 50 and up |
| Veo 3.1 Lite per clip | 10 | 5 |
| Veo 3.1 Fast per clip | 20 | 10 |
| Veo 3.1 Quality per clip | 100 | 100 |

Worked examples (from a secondary source, consistent with 3 per second): Omni 8 s at 720p = 24, 10 s = 30, 15 s = 60. Monthly allowances (help page): Plus 200, Pro 1,000, Ultra at the lower price tier 10,000, higher tier 25,000; without a subscription 50 per day; credits do not carry over. Safety-blocked Veo generations are not charged (stated in the Gemini API doc; not found on the Flow pages). 360p costs a third of 720p, so use it to test wording and action. Check the settings menu for the current cost before submitting.

## 3. Workflow

1. Decide how many seconds and shots. Veo clips are 8 s at most; Omni up to 15 s. One main action per clip; split longer scenes into several clips and cut them together.
2. Pick the model: to lock the look of a real object from a photo or to go past 10 seconds use Omni 1.2; to test wording cheaply use Veo 3.1 Lite or Omni at 360p.
3. Prepare reference images (section 5).
4. Write the prompt in English (Google says other languages are not fully tested) using the structure below.
5. Test at 360p or on Lite and check only the action and the locked object, not picture quality. Then render at 720p and upscale.
6. Download immediately. Gemini API videos are stored for only 2 days; Flow's retention was not found.
7. After rendering, compare: object shape, hands and weapons, stray subtitles, background sound.

## 4. Prompt structure (Google's own guidance)

Google Cloud's five parts: `[camera] + [subject] + [action] + [environment] + [style and mood]`. DeepMind's checklist: camera and movement, style, lighting, characters (specific appearance), location, action, dialogue. More detail gives more control; you need not use every element.

- State the style first (live action, animation, and so on).
- Reuse one character description word for word in every clip; changing one word can change the person (single-author experience).
- To get one continuous shot say `in a single continuous shot` or `no scene cuts`; otherwise Omni may cut by itself (Omni doc).
- To control cuts use time codes: `[00:00-00:02] ...` (Google Cloud example); the Omni doc uses `[0-5s]`.
- Official camera words include low angle, overhead, tracking, orbit, dolly, pan, handheld, whip pan; some advanced moves are "not officially supported, results vary".
- For exclusions: the Vertex guide says avoid `no` and `don't`, name the unwanted thing directly (`wall, frame`). The Omni doc, however, shows negatives written in the prompt (`No dialogue`). Both are published; test which works for your case.
- Image-to-video: do not re-describe what is in the image; write only the action, the camera move, how light changes and the sound. A line such as `Maintain the subject from the first frame.` can open the prompt.
- Do not use tags like `<FIRST_FRAME>` or `<IMAGE_REF_0>`; describe in natural language what each image is for (Omni doc).
- Start with only what you must say (shot size, subject, main action, one emotion word), look at the result, then add light, camera, one layer of sound, and at most one or two texture details. Delete any ingredient the model keeps ignoring. Too sparse gives high variance; too dense makes the model ignore parts and the action goes stiff (single secondary source).

## 5. Reference images

- Use the images for look; write state, action and what is held in the prompt. If the prompt describes something that conflicts with the image the output drifts.
- Name each image's role in plain language: "The first image shows the exact object that must appear in the shot. Keep it exactly as shown: same material, same pattern, same proportions, unchanged and not redesigned. The second image shows the character in ..."
- Reference images with a cluttered background drag the background in; use plain backgrounds.
- Veo allows up to 3 reference slots in the API; Omni 1.2 up to 6 images. Give the lead character a slot to himself and combine supporting characters on one board made from approved images (not from text descriptions).
- Give each important character, location and object a fixed name, and write a fixed-layout paragraph for each location (which wall has the door, where the table is, how many columns), copied into every prompt that uses it.
- No source offered a guarantee that an object stays unchanged. One reported test: a real photo of a decorated object was used as reference and still came back redrawn (an arched detail became a full circle). For an object that must match exactly, shoot it as its own clip with the real photo as the first frame in a frames-to-video mode, or lay the real photo over the footage in the edit.
- Uploading images of famous people or of minors is blocked (Omni doc). One tester reported realistic face references rejected as "well-known person" (2026-11-20) while fully original illustrated characters passed (2026-11-24); single tester, not reproduced, no guarantee. Writing "young" may be read as underage; "adult, late twenties" passed.

## 6. Dialogue, sound effects, ambience (Veo and Omni produce sound)

| You want | Write | Source |
|---|---|---|
| Dialogue | `A woman says, "We have to leave now."` or `The man in the red hat says: Where is the rabbit?` | Google Cloud blog, Vertex guide |
| Sound effect | `SFX: thunder cracks in the distance` | Google Cloud blog |
| Ambience | `Ambient noise: the quiet hum of a starship bridge` | Google Cloud blog |
| Music | Say it: `Include calm background music` | Omni doc |
| No sound | `No dialogue.` / `No extra sound effects.` | Omni doc |

- Official: write the audio description as separate sentences from the picture; state whether you want sound.
- Make sure the line can be spoken in the clip. Google's blog says dialogue that does not fit in 8 seconds is less likely to be voiced; Replicate's test found about 8 seconds of speech fits best, and too much rushes it, too little leaves dead air or garbled speech. Using a colon with no quote marks plus `(no subtitles)` reduced stray subtitles in that test.
- Keep sound lean: one line, one main effect and one ambient bed per clip; say what is not heard (`Not heard: no music, no traffic, no other voices.`); use concrete nouns (`roaring V8 engines, sloshing water, gravel impacts`) rather than `ambient sounds`; put ambience last so it does not mix into speech.
- Put the speaker's tone before the verb: `He says in a weary voice, "We are fine."`; for several speakers one line each with the tone: `Camper (cheerful): "..."`, `Bear (deadpan): "..."`.
- Footstep weight: `His boots firmly contact the rain-slicked asphalt with clear weight and friction` (secondary source, not checked).
- Same-looking characters can swap lines (Replicate).

### One tester's notes on Mandarin dialogue with Omni 1.2 Flash (2026-11-24, single tester, not reproduced; original illustrated characters, reference-image mode with a built-in voice preset)

- Use the mode that attaches the character image plus the voice preset for every shot with speech; use the first-frame mode with no voice for silent wide shots and title-style cards. Across several clips of one character face, outfit and voice stayed consistent in that test.
- Prompt order that worked for a single shot: (1) `Single continuous unbroken shot, no scene cuts.` plus the shot size and camera move; (2) the characters and their positions in frame; (3) the trigger and one main action plus one small action; (4) the dialogue and how it is performed; (5) light and style; (6) a clean-sound and no-subtitle lock.
- Spoken Chinese worked best at 5 to 8 seconds and 15 to 26 characters; longer monologues drifted in lip sync or sped up in the second half. Split long speech at natural breaks into two clips of 6 to 8 seconds in different shot sizes; speed of roughly 3.5 characters per second (about 3.2 to 4.6 depending on the line); leave 0.3 s before the mouth opens and 0.8 to 1.0 s after the end.
- To avoid a foreign accent write `speaks clearly in natural, fluent Mandarin Chinese`; do not put English words at the start of a Chinese line (a model name at the start triggered the accent; transliterate names in Chinese instead).
- For inner thoughts do not use a quoted line; write `Her lips remain naturally closed in silent thought, no spoken dialogue` and add the voice-over in post.
- End with a clean-frame line (`Clean pure cinema frame with zero text, no subtitles, no captions, no speech bubbles, no UI overlays.`) and an audio line (`Crisp isolated foreground dialogue with only subtle <ambience>, no background music.`) so the model does not add subtitles or cheap music.
- In a two-person frame say the listener `keeps lips naturally closed, listening silently with a subtle brow furrow or slight blink`.

## 7. Length and extension

- Veo 3.1: 4, 6 or 8 s. Omni 1.2: 3 to 15 s; with extension one video can reach 30 s (API doc).
- Omni Extend uses the last 10 seconds of the previous clip as context and can only add time, 3 to 10 s each. Characters who did not appear in the previous clip need to be named again or given reference images.
- The old Veo extend (closed, see section 1) used only the last second of the previous clip.
- Scenebuilder, Flow's assembly board, resets when you leave the project (help page); clips stay in the clip list. Its behaviour with Omni was not checked.
- Practical method: one clip per shot with one action each, link clips with first and last frames, and join them in an editor. Rewrite the characters' appearance and the location in every clip (Google's own tutorial says to repeat the key details).
- One tester's observation (2026-11-20, single tester, not reproduced): a 12-second Omni clip showed a hard visible jump at about 8.5 s in both samples, as if an 8-second clip and an extension were joined. So keep clips to 8 s or less and do not place the key action at 8 to 9 s.
- Extend accumulates small errors; split into separate clips with the previous last frame as the next start, and keep Extend for actions that cannot be split. Do insert or delete edits before extending. First and last frame images should have similar composition; big jumps in shot size and colour make the transition unstable.
- Storyboard still frames first (a community method): a 10-second clip with four actions is a 2x2 grid of four frames; 8 s three frames; 4 s two frames. Frames reveal wrong faces, geography and continuity cheaply. In Omni a storyboard image can be the reference: `Show me in this story. Follow the story exactly in order starting top left. Entire story in 10 seconds. Cinematic` (Google's Omni guide, via a community collection).
- Omni extension prompts say only what happens next: one line of dialogue, one camera move, one music cue.

## 8. Fights, fast action, hands and weapons

Google has no page for fights. What was found:

- DeepMind: fast action should be written as "exact play-by-plays"; its example is an 8-second rally race detailed shot by shot.
- A secondary review of Omni 1.2 (quoting Google's announcement) says drone fly-overs, orbits and pull-backs are stable, while fast sports action, fast scene changes and complex physics are still weak.
- One tutorial author (not official): one main action per clip; too much makes mess; split long sequences.
- Against deformed hands and weapons (third-party guide, no data): check hands, straps and reflections frame by frame; if an object deforms, remove orbits and fix the camera; list defects as `no warping, no morphing, no duplicate limbs`.
- General suggestions (judgement, untested): no more than two or three weapon contacts per clip; fixed camera or slow push, no orbit plus fast cutting; cover the instant of blade contact with medium shots, smoke and sparks; no more than two fighters per clip.
- Write events as place plus time plus visible result: `at 4s the second door on the left swings fully open, revealing pitch darkness`. Ask for what you want to see; prohibitions alone are often ignored. At most 3 to 5 beats in 10 seconds; if you ask for a number of shots write it (`8 hard-cut shots, total 20s`). Second numbers and `no slow motion` are often ignored, so do not spend words on them.
- Emotion as ordered beats (freeze, eyes well up, one tear drops, faint smile); to hold something back write the specific forbidden outcome: `tears stay in her eyes and never fall, no crying, no smiling`.
- Chases and chains of actions in one take: write one causal chain with the camera following and state the ban on cuts: `Never reset, jump, teleport, change scene, cut, hide cuts, montage, or transition. Camera accelerates with the skateboard, leans with turns, dips during dodges.` For a single character add `no duplicate child, no extra hands, no extra limbs` (community prompt; not a fight).

## 9. On-screen text

- Omni (official): can render clear text if you say so: `There is a street sign that says: "..."`; also `One word on the screen at a time.`
- Veo 3 era: no official page on text rendering. Replicate's test showed misspelled stray subtitles.
- Start every prompt with a text policy: `NO TEXT IN THE IMAGE: do not render words, labels, captions, or watermarks.` Where text is wanted: `INTENTIONAL TEXT IN THE IMAGE: "exact words", on <surface>; no other text.` Keep text short and check letter by letter.
- Colour temperatures (`3500K`), hex colour codes and bracketed scene names have been drawn into the picture; describe light in plain words (community report).

## 10. Vertical 9:16

- Official: Veo 3.1 added native 9:16 in 2026-01, including Ingredients; Omni 1.2 API `aspect_ratio` is `16:9` (default) or `9:16`.
- Shoot natively in vertical; cropping a horizontal clip crowds the subject. Put the action in a central strip. Adding `vertical 9:16 framing, subject centered` to the prompt is a judgement call, not documented.
- Vertical upscaling to 1080p or 4K is only in Flow, the Gemini API and Vertex AI (Google blog).
- Talking-head example from a community collection: `smartphone vertical video aesthetic`, `Static medium close-up shot, chest-up framing, vertical 9:16, centered on the speaker`.

## 11. Safety filters

- Prompts and outputs go through safety filtering; categories include violence. There is no public list of blocked words.
- A blocked prompt shows an error such as `The prompt couldn't be submitted`; blocked Veo generations are not charged (API doc).
- Whether sword fights are blocked: not documented. Third parties say weapon and violence words are often blocked even in fiction, and a cartoon anime duel was reported flagged as graphic violence (opinion piece, not Google). No test data found, so:
  - Prefer "sparring", "bout", "flash of steel", "parry". Avoid `kill`, `stab`, `blood`, `slash his throat`.
  - Do not show injury or blood.
  - If blocked, rewrite without weapon detail and retry; do not retry the same text.
- Uploading images of famous people or minors is blocked (Omni doc).

## 12. Differences from a Seedance-style approach

| Topic | Seedance-style prompting | Veo / Omni |
|---|---|---|
| Language | Any language; Chinese common | English; other languages "not tested" officially |
| Reference images | `@image` tags in the text | Describe each image's role in plain words; no tags |
| Sound | Dialogue and effects handled separately | Dialogue, SFX and ambient noise in the same prompt, generated together |
| Cuts | Shots written clip by clip | Several shots in one clip with time codes; say so if you do not want cuts |
| Negation | Positive statements preferred | Veo guide: name the unwanted thing without "no"; Omni: `No ...` is allowed |
| Length | Per clip | Veo 8 s, Omni 15 s, extend with Omni Extend |
| Cost | Varies by site | Flow credits; Omni per second, Veo per clip |

## 13. Example: two swordsmen fight and stop in front of a stone bridge (Omni 1.2, vertical, 12 s, 720p = 36 credits)

Wording only; not footage-verified. Reference images: a photo of a real stone bridge (as `stone bridge`), and a character image. A 12 s test at 360p costs 12 credits.

```
Vertical 9:16 cinematic live-action, shot on 35mm, warm late-afternoon light, shallow depth of field. One continuous take with no scene cuts apart from the timed beats below.

Reference images: the first image shows the exact stone bridge that must appear in the final shot. Keep this bridge exactly as shown in the reference image: same grey stone, same arch shape, same proportions, unchanged and not redesigned. The second image shows the swordsman in a dark robe with a straight sword.

[0-4s] Low-angle tracking shot. Two swordsmen, one in a dark robe, one in white, trade fast sword parries and sidesteps while retreating along a tree-lined path toward a river. Steel rings against steel, sparks fly. SFX: sharp metallic clashes, boots scraping gravel. Ambient noise: a distant city hum, wind in the leaves.

[4-8s] The two fighters burst out of the trees and stop dead in front of the stone bridge shown in the reference image. The camera slows to a gentle push-in. Both lower their swords. SFX: the last ring of steel fades into silence. Ambient noise: faint birdsong.

[8-12s] Medium shot. The swordsman in the dark robe lowers his sword, turns to face the bridge and looks at it for a moment. The bridge stays still and unchanged. He says: "We should have taken the other road." The swordsman in white nods in agreement. Soft orchestral strings swell quietly.

No subtitles, no on-screen text, no blood, no injuries. The bridge does not change shape or color.
```

Notes: the opening fixes aspect, style and one continuous take; the reference sentence locks the object; three timed beats (fight, stop, remark) have one action each; sound is split into SFX, ambient noise and dialogue with a colon and a subtitle ban; the fight only shows parries and retreats, no hits or blood, a conservative choice to reduce blocking (no official word list exists). Because no source guarantees an unchanged object, also shoot the bridge as its own clip with the real photo as the first frame, or overlay the real photo in the edit. To use cheaper Veo 3.1 Lite split into two clips of 8 s or less (fight plus stop; remark), noting Lite references only work on 8-second clips.

## 14. Looking real, not obviously AI (general, from a long practice; check for yourself)

1. Viewers recognise AI mostly from motion (a study is sometimes cited on this; not verified). For action, write the preparation, the force and the reaction at contact, in real time, with slow motion only at the moment of contact; generated clips often play slow, so speeding up 1.3 to 1.5 times in the edit helps.
2. Use real photographs as the first frame or reference when you can. Write one directional real light source, an exposure flaw (blown sky, murky shadows) and shallow depth of field; avoid `cinematic`, `beautiful`, `luxury`.
3. Make the scene ordinary and a little messy, with passers-by not looking at the camera; not a postcard.
4. Sound is half of it: an always-present ambient bed; footsteps and action sounds quieter than dialogue.
5. Add light grain and one grade across clips; do not let colour temperature jump between cuts.
6. Generate several and pick one: AI drama makers commonly report needing many takes for shots with two people and a prop (unverified).
7. Realistic live-action shots (community method): real lens parameters, a visible real light source, small business (swallowing, looking away, adjusting a collar), texture (skin, worn cloth, dust, sweat), only camera moves a real rig can do (dolly, handheld, steadicam, crane; impossible moves push toward a CGI look), background people pushed out of focus or distant or silhouetted; `fine skin texture, natural pores, no retouching`; `24fps motion with natural motion blur`.
8. A fixed-voice ending: a tester preferred having the closing lines spoken by a person in the generated clip instead of a text-to-speech voice laid on afterwards.

## 15. After the render, check

- The locked object, detail by detail against the real photo.
- Hands and swords: extra hands, a sword changing length.
- Sound: applause, music or subtitles that nobody asked for.
- Whether dialogue is complete within the clip and the lip movement fits.
- Record whether each wording choice worked or not, so the next person does not guess.
