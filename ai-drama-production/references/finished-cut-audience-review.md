# Finished-cut audience review

Purpose: after an episode is fully assembled (music, cards, subtitles), have an observer who has never seen the script watch the cut and report facts. Script readers read words; only someone watching the cut can notice seams, confusion and glitches that appear after assembly.

Origin: the idea of "after the cut, open a separate agent to watch it like a viewer and summarize the mistakes" comes from a third-party multi-agent filmmaking workflow shown in a short video (second-hand; that video did not show evidence that the step caught real problems). The details below are our own additions. Treat the whole method as a trial.

## Layers it sits beside

| Layer | Looks at | Given | Returns |
|---|---|---|---|
| Script review | Script text | Script and audience questions | Answers, "did not understand", "wanted to leave" |
| Rough assembly check | One assembled scene | Frames, dialogue, a checklist of what should be seen | Matches or mismatches against the list |
| Finished cut (this page) | Whole episode with music, cards, subtitles | Frames, cut-point frames, dialogue; no checklist | What it understood, what it did not, what looked wrong, per second |

## What to prepare (an empty folder, nothing else in it)

1. Contact sheets of the whole episode: one frame per second, 5 by 5 per image, each cell stamped with minute and second.
2. Cut-point images: for every shot change, three frames before and three after (for example 0.5, 0.25 and 0.05 seconds before; 0.04, 0.25 and 0.5 seconds after), joined with a visible seam. Looking only at the first frame after a cut misses fades that take half a second.
3. A dialogue file: start second and text of each subtitle line, without saying who speaks.
4. A list of cut-point seconds.

Name files without the title, episode number or character names.

## What not to give

Script, bible, character sheets, prompts, handoff notes, the checklist of what should appear, your own findings, the human's comments, earlier episodes, the title. Giving any of these makes the observer search for them and agree.

## How to run it

Start a brand-new non-interactive model session in that empty folder with read-only tools. A helper that starts with your project memory loaded is not a blind observer. Ask for the viewing report first; ask the quiz in a second message so the questions do not steer the first pass.

Viewing prompt (fill the brackets): "You are an ordinary viewer who has just scrolled onto this episode. You have not seen the show and know nothing about it. This is the finished cut; this is your first viewing and I am not telling you any conclusions. Open only the files in this folder: the contact sheets, the cut-point images, the dialogue file and the cut list. Do not search or browse. 1) Write the story as you understood it. 2) List everything you did not understand. 3) Mark the seconds where you would have left. 4) For each cut point, list problems you can see: repeated action, changed prop count, continuity breaks, sudden jumps, colour jumps, deformed faces, text errors. 5) State plainly what you cannot judge from stills (motion feel, sound)."

Quiz: write 5 to 10 questions with answers before the review (who is who, why this event happened, where the story goes next). Ask the observer the same questions the script readers answered, and require an answer plus a timestamp, or "not visible in the cut".

## Using the result

1. Verify each reported item by pulling dense frames around that second yourself. The observer sees small stills and will miss and misread. What it did not list is not thereby fine.
2. Compare quiz answers: script readers right and cut observer wrong means the filming or editing lost the information; both wrong means the script is at fault.
3. Report verified facts to the human with seconds ("at 2:13 she jumps from left to right"), without verdicts. Reshoots are the human's decision.
4. Record changes the human approves in the relevant skill, through `fix-with-evidence`. Promote a problem to a rule only after it appears in two unrelated scenes.
5. Trial log: per episode, items flagged, items verified, problems the human found that it did not flag, items it flagged that the human never mentioned. After three episodes, decide whether it earns its cost.
