---
name: fix-with-evidence
description: Use when an AI video shot came out wrong (a wrong picture, a continuity break, a review found a defect) and before you change a prompt, an image or reshoot. Look up how people who got it working fixed it, write a source next to every change, and do not apply or recommend changes that have no source.
---

# Fix with evidence, not with guesses

The failure this prevents: a model guesses a fix, the next generation is wrong in a new way, and each guess costs a generation. A typical case: one shot needs several extra generations in a row (a stray extra object appears, the next fix puts it in the wrong place, the next one moves a person out of position), and every fix is the assistant's own idea. The rule that came out of it: before changing a prompt or image, find out how someone who made it work did it, and write the source down. If you find nothing, say so and do not suggest a change.

## 1. Record facts first (change nothing yet)

1. Capture the broken moment, plus the last frame of the previous shot and the first frame of the next. Write what you see: who is where, what is extra or missing, which second. Facts only, no causes.
2. Write down which reference images were attached to that shot and quote the relevant sentences of the prompt.

## 2. Look it up, in this order, and stop when you find it

1. Your own notes, if you keep any: a log of verified lessons from earlier reviews (only entries marked as verified count), and a search of your other notes with the words that describe the defect ("character teleports", "extra door", "reference image copied", "walks through the wall").
2. Outside: the video model's official prompt guide; prompts others published with results; then a web search, once in English and once in the language of the platform community, with the defect phrased plainly plus the model name and the word "fix". Copy the original sentence you found and record its URL or page name.
3. Nothing found: write "no source" for that item and do not propose a change. Tell the human "I could not find how others fixed this", not "I suggest".

## 3. Write the evidence file

Next to the prompt file, one line per change:

```
- Changed: <what, one sentence> | Evidence: external | <URL or page name> | <short quote>
- Changed: <what> | Evidence: our test | <log entry title> (verified)
- Wanted: <what> | Evidence: none | not adopted
```

- Only three evidence types exist: external quote, our own test that was verified, no source.
- "No source" lines stay in the file as "not adopted"; the prompt is not changed by them.
- An unverified test of your own counts as no source.
- If you run a pipeline check, make it refuse to build or submit a re-shoot prompt that has no evidence file, or that adopts a "no source" line.

## 4. Talking to the human

Asked "how do we fix it" or "why this fix": answer "per <source>, the method is ...". With no source: "I could not find any source, so I am not recommending a change." Do not write "I suggest" or "I think we could". Paid regeneration still waits for an explicit go.

## 5. After the fix

Regenerate, then put the new clip next to the previous and next shots and check. Write the facts into your lessons log with a verified flag; keep the evidence file. A defect becomes a standing rule only after it has appeared in two unrelated scenes.
