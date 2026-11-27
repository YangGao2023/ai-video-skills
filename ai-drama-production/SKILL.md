---
name: ai-drama-production
description: Use at the start of any multi-episode AI-generated drama, short film or series, and whenever you are unsure which step or which skill comes next. Gives the step order from script to release, the gates between steps (asset completeness, cost approval, fresh-context review), a shot ledger, and a blind-audience review of the finished cut.
---

# AI drama production: the whole pipeline in one page

This skill does not replace the others. It tells you the order, what must be true before moving on, and which skill to open. Open only the skills for the step you are on.

## Step order

| Step | Do | Output | Skill |
|---|---|---|---|
| 1 | Series bible, cross-episode ledger, episode script | Script file | `script-writing` |
| 2 | Review with readers who have fresh context; sign off | Signed script | `script-blind-review` |
| 3 | Make reference images for every person, prop and place the script needs | Reference set | `character-reference-sheets` |
| 4 | Decide how people act: face, gaze, delivery | Per-character notes | `acting-for-ai-video` |
| 5 | Break scenes into shots and write prompts (one shot, one job) | Prompt per shot | `shot-prompts`, `veo-prompts` |
| 6 | Optional: grey-box previs for multi-person shots | Reference clip | `blockout-previs` |
| 7 | Cost gate: list shots, model, resolution, estimated cost, and get an explicit go | Approved budget | this page |
| 8 | Generate each shot once, then look at it | Raw clips + ledger | this page |
| 9 | Fix what is wrong, with sources | Revised prompts | `fix-with-evidence` |
| 10 | Assemble, sound, subtitles, export | Episode cut | `post-production` |
| 11 | Blind audience review of the finished cut | Fact list | [references/finished-cut-audience-review.md](references/finished-cut-audience-review.md) |
| 12 | Title, cover, release copy, platforms | Release pack | `video-packaging`, `cover-specs`, `series-release-copy`, `multi-platform-release` |

## Gates that save money

1. **Separate roles, separate contexts.** The writer, the image maker, the prompt writer and each reviewer work from files, not from one long shared chat. A reviewer that has read the whole conversation agrees with it. Start reviewers fresh and give them only the artifact.
2. **Asset completeness gate before shooting.** Walk the shot list and, for every shot, name each reference image it needs. Anything missing goes back to step 3. Having the "base" assets does not mean this episode's assets exist. Stable assets (approved character sheets, main props, clean empty scene masters) can be made for the whole season. Episode-bound assets (damage states, a specific camera angle, a phone screen with specific text) are made when that episode is next, because script changes make them obsolete.
3. **Cost gate.** Do not start paid generation until the human has said go. A yes to the images or the story is not a yes to the spend. Show: number of shots, seconds, model, resolution, and the estimated total. Image work that your tools offer at no credit cost should not use video credits.
4. **One attempt per shot, then review.** Rerolling the same prompt hoping for luck burns budget. If a shot is wrong, go to `fix-with-evidence`, change one thing, record it.
5. **People come from sheets, not from scene images that contain faces.** Our observation: when a scene image with a person in it is attached, the video model tends to copy that person and pose. Attach character sheets for people and empty scene images for places.
6. **Do not continue a shot from the last frame of the previous generated clip.** Our observation: the seam shows (a visible stall or a mismatch). Prepare each shot's own start state instead.
7. **The human decides taste.** Which face, whether a picture is good, whether to reshoot: report verified facts (resolution, source images, what you see at which second) and let the human choose. Do not declare a result good or bad.

## Shot ledger

Keep one line per shot in a plain file next to the prompts: shot id, prompt file, reference images, model and settings, cost, result facts (what is on screen, second by second where relevant), human verdict, and a link to the fix source if revised. Without it, a second session cannot tell which attempt was used.

## Per-episode routine

1. Read the signed script and the previous episode's ledger.
2. Run the asset completeness gate; fill gaps.
3. Write and self-review prompts; get a fresh-context prompt review (check image orientation against the script, size of the space, continuity with neighboring shots, too much action in one shot).
4. Cost gate, generate, look at every clip, update the ledger.
5. Fix list with sources; regenerate only what the human approves.
6. Assemble, then run the finished-cut audience review.
7. Write down anything new that went wrong, in the skill it belongs to, in the same session.

## Limits

Everything here comes from one team's production runs plus third-party posts. The review technique in step 11 is untested at scale: keep a small trial log (items it flagged, how many were real, what the human found that it missed) before you trust it.

## When the brief is "make it like that video"
Before anyone starts, turn "like that video" into a written checklist that can be compared item by item: who speaks and how many distinct voices there are; who appears on camera and in what framing; how mouth and voice are kept in sync; the pacing; the minimum picture quality. Things the reference does implicitly, such as the on-screen host also being the narrator, are exactly the ones that get lost if not written down.
