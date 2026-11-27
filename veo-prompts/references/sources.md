# Sources for Veo and Omni facts

Checked on 2026-11-20; treat as stale after about 30 days. "Official" means a Google page; "third party" means someone else's report or test. Quoted English lines were transcribed through a fetch tool, not read verbatim from the pages; check the original before quoting.

## Official pages

| Page | Link | What it was used for |
|---|---|---|
| Flow credits help page | https://support.google.com/flow/answer/16526234?hl=en | Monthly credits: Plus 200, Pro 1,000, Ultra lower-price tier 10,000, higher tier 25,000; 50 per day; no carry-over; Lite 10 / 5, Fast 20 / 10, Quality 100 / 100; Omni 1.2 per second 1 at 360p and 3 at 720p, 6 for seconds 11 to 15; extension 3 per second; 1080p free; 4K 50; Fast, Quality and Omni 1.1 retire on 2026-12-05; current cost is shown in the settings menu |
| Flow models and features table | https://support.google.com/flow/answer/16352836 | Clip length per model; reference images (Lite and Fast only on 8-second clips, Quality none); first and last frame (web only); Extend (paid only, Omni 1.2 only, 3 to 10 s); Veo Extend closed 2026-11-05; aspect ratio listed only as "Both" |
| Gemini Omni Flash guide | https://aistudio.google.com/docs/omni.md | 1.2 specs: 3 to 15 s, 16:9 and 9:16, up to 6 reference images, extension uses the last 10 s; prompt advice (single shot, time codes, no tags, negatives written in the prompt, text can be rendered, how to write sound) |
| Veo guide (Gemini API) | https://aistudio.google.com/docs/veo.md | 4 / 6 / 8 s, 24 fps, up to 3 reference images, first and last frame, old extension of 7 s using the last second, three kinds of sound prompts, storage 2 days, blocked prompts not charged; Veo 3.1 Preview shut in the API on 2026-10-22 |
| Google Cloud Veo 3.1 prompting guide | https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 | Five-part formula, time-code format, `SFX:`, `Ambient noise:`, quoted dialogue, ingredients examples, first and last frame examples |
| Vertex Veo prompt guide | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide | Prompt elements, camera and lens vocabulary, sound as separate sentences, how to phrase negatives, safety filter |
| DeepMind Veo prompt guide | https://deepmind.google/models/veo/prompt-guide/ | Element checklist; fast action in exact play-by-plays; 8-second rally example |
| Flow starter tips | https://blog.google/technology/ai/flow-video-tips/ | Dialogue that does not fit in 8 s is less likely to be voiced; repeat key details across scenes (written in the Veo 2 and 3 era; some limits mentioned are out of date) |
| Veo 3.1 Ingredients update | https://blog.google/innovation-and-ai/technology/ai/veo-3-1-ingredients-to-video/ | Native 9:16 for Ingredients; "maintain the integrity of your setting and the objects within it" is marketing, not a guarantee; 1080p and 4K only in Flow, API and Vertex; Nano Banana Pro for reference images |
| Vertex responsible AI and usage | https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/responsible-ai-and-usage-guidelines | Filter categories include violence; error text and codes; no word list |
| Veo 3.1 Lite model card | https://deepmind.google/models/model-cards/veo-3-1-lite/ | Released 2026-04-08; output has sound (from a search snippet, not read in full) |

## Third party

| Page | Link | Used for |
|---|---|---|
| creativeainews on Omni 1.2 and Flow credits | https://www.creativeainews.com/articles/gemini-omni-1-2-flash-flow-credits-2026/ | Worked examples 8 s = 24, 15 s = 60; Ultra plan prices; 1.2 still weak on fast sports action, fast scene changes, complex physics; Lite retained |
| Replicate on prompting Veo 3 | https://replicate.com/blog/using-and-prompting-veo-3 | Colon instead of quotes plus `(no subtitles)`; about 8 seconds of speech; adding audience sound yourself; similar faces swap lines |
| Dinsmore, spending 400 dollars testing Veo 3 | https://alejandrodinsmore.substack.com/p/deep-dive-veo-3-i-spent-400-testing | State style first; reuse character descriptions word for word; high randomness |
| TechCrunch on vertical | https://www.techcrunch.com/2026/01/13/googles-update-for-veo-3-1-lets-users-create-vertical-videos-through-reference-images/ | 2026-01: Veo 3.1 adds vertical output from reference images |
| Third-party 9:16 settings note | https://www.veo3ai.io/fr/blog/veo-3-vertical-video-9-16-aspect-ratio | Says the ratio is switched in the Flow generation settings (secondary; interface not seen) |
| Hackernoon: anime duel flagged as graphic violence | https://hackernoon.com/ai-video-generators-flagged-my-anime-duel-as-graphic-violence-it-was-a-cartoon | Opinion piece, not a Google statement |
| Synthesia help: why content is blocked | https://help.synthesia.io/en/articles/14839574-why-was-my-ai-generated-asset-blocked | Another product; violent weapon words often blocked |
| Veed: five steps for Veo 3.1 prompts | https://www.veed.io/learn/veo-3-1-prompts | One shot per clip; check hands and reflections frame by frame; `no warping` style negatives |

## Not found

- A Google page about fights or sword play.
- A list of words the safety filter blocks; any test data on whether sword fights are blocked.
- Veo 3 or 3.1 creator clips with view counts and fully published prompts. "Viral prompt" articles were mostly marketing and were not used.
- Where the 9:16 control sits in Flow (the help page does not say).
- Any guarantee that an object or door from a reference image stays unchanged.
- Which price tier a given account is on.
- Whether Veo 3.1 Lite produces sound inside Flow (the Gemini API model page says it does; the Flow help page does not say).
- The latest behaviour of Scenebuilder with Omni 1.2.
- How long Flow keeps generated clips (the API keeps them 2 days).

## Quoted lines (check against the originals)

- Flow help page: "On December 5, 2026, Veo 3.1 Fast, Veo 3.1 Quality, and Omni Flash 1.1 will be retired."
- Omni doc: "By default, the model may create several shots. For one scene, state it: 'In a single unbroken scene,' ... or 'No scene cuts.'"
- Omni doc: do not use `<FIRST_FRAME>` or `<IMAGE_REF_0>`; describe each image's purpose in natural language.
- Vertex guide: avoid "no" or "don't"; describe what you do not want directly.
- Google Veo 3.1 Ingredients blog: "Control the scene by maintaining the integrity of your setting and the objects within it."
