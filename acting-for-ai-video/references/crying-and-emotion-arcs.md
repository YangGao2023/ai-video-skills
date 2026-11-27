# Emotion arcs and crying scenes

Sources: a short-video creator's breakdown of "micro-expression prompts" for an AI tool, a platform's official prompting guidance for emotion, and frame-by-frame viewing of two published AI dramas and a comedy. This is other people's method, not tested on current models. Use it by writing it into real footage and comparing afterwards.

## 1. Four elements of an emotion change

Reported from a creator's explanation: the elements are **starting emotion, trigger of change, full range of the emotion, and micro-expression changes through the facial features.**

- **Start:** write a static initial emotion (controlled anger, calm smile, cold stare) and hold it still for the first 1 to 1.5 seconds.
- **Trigger:** which line, which thought, whose gaze begins to loosen it. Write "from what to what", never "the emotion changes".
- **Range:** start, trigger, development, turn, landing; one emotion keyword rules each stage ("controlled anger", "hurt spreading"), joined by transition words (gradually, begins to, slightly), no sudden jumps.
- **Features:** each stage names one to three visible ones (do not write all of them).

This matches the common provider guidance: overall emotion from A to B, a trigger, visible acting, and camera, light and sound following the change. If the emotion changes only once do not split into stages; if it changes several times split by trigger.

## 2. Nine facial rows to choose from (one to three per stage)

| Part | What it tells | How to write |
|---|---|---|
| Gaze / pupils | The most direct window | Sharp, soft, scattered, focused; pupils tightening, trembling, widening |
| Brows | Direction of the emotion | Inner raise = sadness or grievance; lowered ridge = anger; lowered tails = loss |
| Eyelids | The tension switch | Tight = restraint; slack = defences down; flutter = on the brink |
| Mouth corners | Where it gathers | Pressed = enduring; down = grievance; up = bluff; trembling = collapse |
| Lower lip | Boundary between holding and losing control | Tucked in = restraint; turned out = grievance; trembling = about to break |
| Chin | Body's anchor of emotion | Tight and raised = stubborn; tucked and shaking = collapse |
| Gaze direction | Avoiding or facing | Direct = confrontation or restraint; darting = uneasy or hurt; downward = given up |
| Blinking | Measure of control | **Not blinking = holding on; slow blinks = defences loosening; fast blinks = near collapse** |
| Tears | Physical outlet | Dry, wet, pooling, overflow, running; each stage written |

Realistic amplitude: brows raised only until visible, eyes opened until a little white shows.

## 3. Crying scenes

- **Tears should not fall at the start.** Order: reddening around the eyes and wet shine, then a thin line of water pooling on the lower lid and a tear wobbling, then one short blink that squeezes the tear film, then **one** tear from **one** eye crossing the lower lid, the other eye only wet; the tear track follows the curve of the cheek with a reflection.
- **Blinks have jobs:** "the first blink ends and she looks up at the other person and away fast; the second is harder and squeezes the tear to the lower lid edge"; while speaking only short half-blinks.
- **Speaking through tears:** put face changes before the line opens or after it ends; do not give a single word its own expression or tone (it invites subtitles). If several lines need different delivery put one per row: "Name's line (choked / voice shaking): '...'". After the line the mouth corners can drop, the lower lip tremble once, the chin tighten then relax.
- **Sound in three layers:** dialogue (word by word, speed, emotion); ambience (very light sniffling and breathing after the mouth closes, on its own line, quiet); things not wanted (music, extra dialogue).
- **Writing the tear into the prompt:** provider guidance puts the held state and one tear in a single sentence: whole-clip tears held, how many drops, whose, which second, which eye, and how it hangs and runs in the physics part. The creator's step-by-step list above is for understanding how real people cry; do not write every step.
- **Tears do not obey "do not fall"** (see the expression page); write the second and cheek you want. A tear should fall at least 0.5 s from a cut, in a shot that shows the face.
- **Crying scenes: write them suppressed, with the face half hidden** (tested): "crying with a held-in voice", "lips pressed, parting a little only on the in-breath", "tears run by themselves"; do not write "the whole face crumples" or "mouth opens" or "strains". Hide half the face (bury it in something held, profile, head down, hair falling over the eyes). Put the emotion in the body: shoulders jerk, hands holding an object tighten, back bows.

## 4. A long tearful speech escalates in steps

Reported from watching a published AI drama's one-minute scene of a woman shouting at a man on a deck, second by second:

| Step | Her face (visible only) | Him (listener) |
|---|---|---|
| Start | Eyes wet and reflective, inner brows raised, mouth flat, voice steady | Still, brows slightly drawn |
| Speaking while suppressed | Chin begins to shake, lower lip turns out once, blinks increase, one tear slides from one side | Inner brows lift, mouth slightly open |
| Peak (the shouted line) | Brows drawn tight, eyes squinting, mouth wide to the maximum showing the upper teeth, neck tendons taut | One reaction shot: eyes red, tears hanging, silent |
| Collapse | Mouth corners pulled down, chin crumpled, both eyes streaming, breath comes in jerks | Lips tremble |
| Close | Back of hand or palm covers half the face wiping tears, head lowered | Head lowered |

- Rise one step at a time; do not start at maximum crying. The shouted line is the only time in the scene the mouth opens fully.
- The listener hardly moves: only brows, eye rims and lips change; put the reaction shot after each of her steps up.
- When writing, divide into time blocks "start / suppressed speech / peak / collapse / close" and write only those parts in each block.

## 5. Comedy: each line collapses more

Reported from a short comedy (a job interviewer reacting): four levels, one change per line: (1) eyes narrow, lips press, head turns away; (2) right fist trembles once in front of the chest; (3) palm slaps over the forehead; (4) heel of the hand presses the brow centre, head drops and stops. The escalating part is the hand; the face keeps the same frown throughout. The last level not moving is what is funny (stopping at the biggest). The camera stays on him in a single medium close-up with a slow push, no reaction cut; the next shot then cuts to the offender (who looks oblivious).

## 6. Exaggerated expressions (from stylised 3D clips; only the skeleton is useful for live action)

Five skeleton points from a collection of stylised expression prompts:

1. **Split an emotion into five to seven parts, one verb per part** ("eyes widen, brow tails droop, lips purse, cheeks puff, head tilts, body sways, hands grip the sleeve"). The model does not understand "acting cute"; it understands "brow tails down, lips pursed forward". For our use choose one to three.
2. **Three-stage shape: lead-in (0 to 1 s), peak (1 to 3 s), landing (3 to 5 s).** Lead-in = a sound before the line plus a body move; peak = line plus the largest expression; landing = the expression subsides and leaves a small tail (a one-eye wink, pressed lips hiding a smile, a light sigh). The small tail is what viewers remember. For an emotion that changes once, write the four sentences instead.
3. **A sound before the line** (a soft snort "heh", a soft "oh", a comfortable sigh) sets the tone better than "in a playful tone".
4. **Hands and face as a pair** (hands on head = shock; hand over mouth = a stifled laugh; one hand on forehead = speechless; hands on hips = anger; hands together = pleading; pointing = a retort; hands cupping cheeks = flutter; arms crossed = aloof). Hands in a medium shot are bigger than the face.
5. **The camera moves a little on the peak:** push 5 to 10 percent at the peak and return at the landing (an assumed number, untested).

Do not use cartoon stretch, comic symbols (question marks, hearts, speed lines), golden glow in the pupils, or a plain grey background in live action. Live-action amplitude: brows lifted to just visible, eyes opened until a little white shows, head tilt 10 to 20 degrees, shoulders moving an inch; more looks fake.

Template for a single important emotion point:

```
The overall emotion moves from <A> to <B>.
When <trigger, already visible in frame>, she first <one visible reaction>.
Then <1-3 cues: eyes / brows / mouth / breath / gaze / hands> gradually <change>.
She settles into <B>, shown by <one visible cue>.
```

Example (playful, live-action amplitude, three parts): "The overall emotion moves from mock-serious to playful. When he finally looks up, she first lets out a short breathy 'heh' through her nose. Then her right mouth corner lifts while the left stays level, and her head tips a little to the left. She settles into a teasing grin and gives one quick wink with her right eye."

## 7. Emotion to parts, quick table

| Emotion | Eyes | Brows | Mouth | Head / shoulders | Hands | Sound before | Closing tail |
|---|---|---|---|---|---|---|---|
| Playful provocation | One eye a slit, the other sideways | One brow high | One corner up | Head tilted, chin jabs forward then back | One hand behind back, other fingertip on chin or pointing | A nose "heh" | A quick one-eye wink, lips hiding a smile, shrug |
| Coy appeal | Wide, watery (looking up) | Tails drooping | Lips pushed forward | Slight tilt, body swaying | Both hands gripping sleeves at chest | A soft drawn-out "hm" | Leans in blinking twice, sleeves swing |
| Fear, shrinking | Suddenly wide then narrowed to slits | Brows arched and drawn together | Moves with the line then shrinks to a small circle | Head sinks between shoulders, body jerks back | Arms hug the chest, gripping sleeves | A shaky "oh" | Opens one eye to peek, a light breath, shoulders lowered |
| Relaxed | Half closed, comfortable | Fully relaxed | Corners lightly up | Head slightly up, shoulders slowly drop | Arms open naturally | A sigh "ahh" | A slight head tilt, chest rising evenly |
| Resolve | Wide, direct | Drawn firmly together | After the line lips pressed in a line | Lowered head rises, shoulders open back, leans forward | One hand in a fist at the chest | A deep breath before speaking | A solemn nod, the fist lowered steadily |
| Shock | Wide | Raised | Wide open | Shoulders hunched | Both hands on head | A gasp | Mouth slowly closes, hands slide off |
| Stifled laugh | Crescents | | Behind the hand, corners still up | Shoulders tremble | Both hands over mouth | A "pff" | The hands come down and she is still holding it |
| Speechless | Half closed, one roll | | Corners down | Head slightly turned, hand on forehead | One hand to forehead | A light "sigh" | The hand slides off the forehead |
| Angry | Glare | Furrowed | Open, corners down | Leans forward | Hands on hips | A "hmph" | Nostrils flaring |
| Begging | Teary, looking up | Inverted V | Slightly pouting | Head low, neck shrunk | Hands together at chest | "Please, please" | Hands held out together |
| Retort | Sidelong | One lifted | Mouth crooked | Head tilted | One hand points, other on hip | A "tch" | Finger withdrawn, eye roll |
| Heart flutter | Sparkle, wide | Slightly lifted | Slightly open | Head slightly shrunk | Hands cupping cheeks | A short in-breath | Cheeks puff once |
| Eavesdropping | Looks left then right, pupils sliding | Brows slightly drawn | Pressed into a small line, first a "shh" | One ear toward off-screen, shoulders tight, leaning in | Finger upright at lips, other hand cupped at ear | A low "shh" and a whisper | Freezes as if hearing a noise, eyes snap to one side, finger still up |
| Aloof | Lids lowered, looking down | One brow slightly raised | Corners pressed down a little | Chin raised | Arms crossed | A breath before "that's it?" | Looks away |

Pick the amplitude by character: a cool person gets the small versions (lids lowered, one brow slightly raised), a playful person the large ones (one eye a slit, chin forward). Decide the temperament in the character notes, not in the prompt.
