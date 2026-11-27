# Real human behaviour: numbers, craft advice, and why AI acting looks fake

These are rules of thumb for the person writing the prompt, from research and acting teachers (mostly secondhand; see section 7). They are not numbers to paste into prompts ("17 blinks per minute" is useless in a prompt). They calibrate your sense of how much a real person does in a 15-second clip.

## 1. What the provider's guidance says (as reported from a current model's official prompting guides)

| Statement | What to write |
|---|---|
| Expressions can change gradually | "slowly" and "gradually" are fine for faces |
| In emotional scenes give the speaker of each of two lines a separate close-up of over 4 seconds, cut apart | A single face close-up of 4 to 6 seconds; do not hold it longer |
| Characters make subtle natural movements; performance is delicate and real, never exaggerated; when editing a clip change only the expression or only the action | Write expressions and actions small, with an amplitude; if a returned clip needs a fix, change one thing |

## 2. Acting teachers' habits that translate into one sentence

| Who | Idea | In the prompt |
|---|---|---|
| Sanford Meisner | If nothing makes you move, do not move; movement is caused by the other person or the surroundings | Write a cause before each small event (a sound, a word, a beam of light) |
| Uta Hagen | Nine questions: who am I, where, what time, what is around me, what do I want, what is in the way, what do I do to get it, why now | State what time it is and what was just done: a person slumped on a desk at 3 a.m. differs from one at 3 p.m. |
| Ivana Chubbuck | The moment before; inner monologue; prior circumstances | At the start of each shot, decide what just happened and carry it in the body (a nose that just cried, breathlessness from just running) |
| Michael Caine (film acting lessons) | Screen acting is relaxation, small is enough; in close-ups look at one of the other's eyes; not blinking reads as strong but is really "still" | "Looking at his left eye" is more concrete than "looking at him"; a strong person blinks less and slowly |

(All attributions are secondhand paraphrases; originals not checked.)

## 3. What a real body is doing (research numbers, in a 15-second clip)

| State | Research figure | About how many in 15 s |
|---|---|---|
| Calm, sitting, daydreaming | About 17 blinks per minute (people vary from 4 to 48) | About 4 |
| Talking, chatting | About 26 per minute | 6 to 7 |
| Focusing on something (text, screen, fine work) | About 4.5 per minute | 1 |
| Where blinks fall | The speaker blinks at ends of sentences and pauses; the listener follows 0.25 to 0.5 s after | Put blinks at the sentence end and pause, not evenly spread |
| Thinking hard | Gaze leaves the other person's face | Put on the spot: look elsewhere first, then answer |
| Turn-taking | The speaker looks away at the start of a sentence and back at the end; the listener looks at the speaker for long stretches and glances away now and then | "Starts the sentence looking away, ends looking at them" |
| Real smile | Mouth corners up plus eye-corner tightening; 0.5 to 4 s; a fake one starts fast, ends fast, and is large | Write "eye corners crease first, the smile rises, it never fully widens" |
| Flash expression | 1/25 to 1/5 s (Ekman: 0.5 s or less) | Write a "leak" as under half a second |
| Breathing | About 16 to 17 breaths per minute awake, about 15 asleep, deep sleep most regular | About 4 breaths; sleeping breath is even |
| Sighing | About once per 5 minutes regardless of mood | At most once per clip, as an accent |
| Touching the face | About 23 times per hour; linked to nervousness or discomfort (evidence mixed) | None in an ordinary 15 s; once when nervous or put on the spot |
| Sleep | Posture changes about 1.6 times per hour overnight; a sleep-onset jerk sometimes (weak source) | Only breathing, loose mouth, loose hands, at most one small twitch |
| Sitting at work | Everyone slumps after a long time | A person who has sat long is slumped, not upright |
| Left and right face | Early research said the left half of the face is more expressive (later studies disagree) | Write one brow a little higher and one mouth corner dropping first; do not write symmetry |
| Gaze | Random eye movement is no better than none | Do not write "eyes move randomly"; write who or what they look at |

## 4. Why AI performances look fake, and what to write

| Where it looks fake | Research or reasoning | What to write |
|---|---|---|
| The upper face does not move | When talking with no movement of eyelids, brows and forehead, the uncanny effect increases, strongest for fear, sadness, disgust and surprise (Tinwell 2010) | On stressed words write one small movement of brow or eyelid |
| More movement looks worse | Motion amplifies the uncanny valley (Mori 1970) | Write small expressions and actions, by part |
| The whole body starts at once | Fake expressions start fast and large; order matters in real versus fake brow movements | Eyes first, head next, body last |
| Frozen | Generated segment by segment, the model drops the continuous small changes real people have, leaving a hollow stare | Write breathing and eye-level small changes continuously from start to end |

## 5. Cultural note for East Asian characters (research summaries; write as tendencies, not rules)

| Finding | What to write |
|---|---|
| Viewing a frightening film, Japanese and American students showed the same faces alone; in front of a high-status person Japanese students masked negative expressions with a smile (Friesen 1972) | In front of elders, bosses, strangers: first a polite small smile covers it, and the feeling leaks from eyes, breath, hands; alone it shows. "The corners of the mouth try to lift into a polite smile and do not make it" (what you want is the look of an attempt, not forbidding the word smile) |
| 32 countries: people show more to their own group than to outsiders, with cultures differing on when to show (Matsumoto 2008) | Write the same person differently in front of family and in front of strangers |
| East Asian observers read mostly from the eyes and express intensity more by eye dynamics (Jack 2009, 2012) | Put the emotion in the eyelids, gaze and wet eyes, not the mouth shape |
| East Asian cultures tend to favour calm (low arousal) positive expressions (cultural-psychology research on ideal affect; a tendency, not a rule) | A middle-aged man's happiness = a calm smile with the mouth not open wide; a wide grin is for the young, the drunk, or a lapse |
| Suppressing emotion: Americans who suppressed did worse psychologically, Hong Kong Chinese showed no such link (Soto 2011) | Restraint is the norm, not coldness; do not write "finally breaks down" in every scene |
| Observing real life | "Reserved" is not "no expression", it is a small expression that lands in the hands' work and the eyes |

No study was found comparing the amplitude of expressions of Chinese and American people directly; this table is inferred from Japanese, Hong Kong and Taiwan samples.

## 6. A worked example (assembled, untested)

Scene: a middle-aged man sits across a desk, hearing that the money cannot be paid (the lines come from the script; only the listener is written here).

"At the key word his eyes drop first to the teacup on the desk, the lids blink twice quickly, his throat bobs once; the corners of his mouth try to lift into a polite smile and do not make it, his lips flatten. His right thumb rubs twice across the base of his left thumb, then stops. When he looks up he looks at the other man's left eye and nods once, then speaks in a voice lower and slower than before: '(the line goes here)'. After speaking his mouth closes, his eyes drop back to the cup, his shoulders rise and fall with breath that is shallower and faster than before, until the end of the shot."

Checks against research: polite smile that fails in front of an outsider (Friesen), one self-touch when put on the spot, looking at one eye (Caine), eyes first and head after.

## 7. Confidence

- Behaviour numbers come from abstracts and secondhand summaries; the sleep-twitch figure is weak; two studies disagree on whether breathing speeds or slows during sleep.
- Meisner, Caine and other quoted statements are secondhand and the original wording was not verified.
- None of this was tested on a current video model.
