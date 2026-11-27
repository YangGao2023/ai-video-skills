# Expressions as muscle movements

Why: a video model does not reliably understand a label such as "wry smile" or "big laugh". It responds to what the face visibly does. In one test, the same face and the same line gave a wry, accepting smile when the prompt said "one mouth corner tugs sideways, back to flat in under half a second", and a toothy real smile when it said "the corners of the mouth lift a little, not wide". Writing the muscles beats writing the emotion label, and the label may still sit next to the muscles.

Status: the muscle facts come from the Facial Action Coding System (FACS; the action-unit numbers below match its public tables) and from Du, Tao and Martinez (2014) for compound expressions. Durations marked "inferred" are guesses. Footage results were observed on one video model in one test (a rueful smile worked; a pursed-lip smile with no "no teeth" statement came out toothy). Everything else is untested on current models.

## 1. How to use it

1. Use this for the one important beat only. Other beats get the single clip-wide acting sentence.
2. Find the expression by its everyday name, then pick **one to three** parts. Do not paste the whole row. The same person picking the same set every time becomes his recognisable look.
3. Emotion words and "smile" may be written next to visible parts. Avoid making the eyes glow, and replace very strong emotion words with a neutral notch unless it is the climax.
4. **Write these four things for expressions that otherwise look alike:**
   - **Which side.** Rueful smile, contempt, smirk differ mainly by being one-sided. Write left or right and keep it for the whole film. Other expressions need no side.
   - **How big.** Use four levels (a trace, slight, clear, strong; matches FACS intensity A to D). Make smiles one level smaller than you think. On one video model "a little" was enlarged by one or two levels ("barely frown" came out as a full crying face for 1.8 seconds).
   - **Lips parted or not, teeth shown or not.** A pursed-lip smile depends on this.
   - **How many seconds until it goes back.** "Back to flat in under half a second", "held for just over a second", "never lets go". The hold is part of the expression (spontaneous smiles last about 0.5 to 4 seconds; much shorter or over five seconds reads as fake, Ekman and Friesen 1982).
5. **Do the eye corners move?** The crow's-feet effect (AU6: cheeks lift, lower lids bulge, lines at the eye corners) is added automatically by a model when it draws a smile. For a mouth that smiles while eyes do not (polite, rueful, cold, bluffing), write "no lines at the eye corners, lower lids flat".
6. **Suppressed emotion is two beats:** it moves one way first, then is pressed back (suppressed laugh, held-back tears, shyness, awkwardness). Both beats need named parts.
7. For an expression not in the table take the nearest two and combine their muscles (compound expressions are two basic expressions' muscles combined).

## 2. Action unit (AU) key

| AU | What moves | AU | What moves |
|---|---|---|---|
| 1 | Inner brow raised (sad, worried brows; hardest to fake) | 20 | Lips stretched sideways, flattened |
| 2 | Outer brow raised | 21 | Neck tight, tendons visible |
| 4 | Brows pulled down and together (frown, vertical lines) | 22 | Lips funnelled |
| 5 | Upper lid raised, white above the iris | 23 | Lips tightened and thin |
| 6 | Cheek raised, lower lid bulges, eye-corner lines (marker of a real smile) | 24 | Lips pressed together |
| 7 | Lower lid tight, eyes narrowed | 25 | Lips parted |
| 9 | Nose wrinkled | 26 | Jaw dropped (mouth open) |
| 10 | Upper lip raised, upper teeth shown | 27 | Mouth stretched wide |
| 11 | Nasolabial fold deepened | 28 | Lips sucked in |
| 12 | Mouth corner pulled up and back | 31 | Jaw clenched (cheek bulge) |
| 13 | Mouth corner pointed up | 32 | Lip bite |
| 14 | Mouth corner tightened with a dimple | 37 | Lip lick |
| 15 | Mouth corner pulled down | 38 | Nostrils flared |
| 17 | Chin pushed up, chin wrinkled, lower lip pushed out | 40 | Sniff |
| 18 | Lips pursed forward | 41 | Upper lid droop (half open) |
| 43 / 45 / 46 | Eyes closed / blink / wink | 80 / 82 / 84 / 85 | Swallow / shrug / head shake / nod |
| 51 to 58 | Head: left, right, up, down, tilt left, tilt right, forward, back | 61 to 64 | Eyes: left, right, up, down |

Standard combinations (FACS tables): happiness 6+12; sadness 1+4+15; surprise 1+2+5B+26; fear 1+2+4+5+7+20+26; anger 4+5+7+23; disgust 9+15+17; contempt on one side 12A+14A.

## 3. Pairs that get confused: what separates them

| Group | What separates them | One-line writing difference |
|---|---|---|
| Rueful smile / contempt / cold smile / smirk | All four are one-sided AU12. Rueful: AU12 only, no 14, no 6, back in under half a second, chin not raised, eyes drop first. Contempt: 12+14 (corner up and tucked in with a dimple), held, chin up (53), lids half down looking down. Cold smile: contempt plus a short breath from the nose plus tight lower lid. Smirk: one corner slowly lifts and holds deeper, the eye on that side narrows, chin tucked, eyes looking up at someone | Rueful "tugs once and goes flat"; contempt "tucks in and holds, chin up"; cold "a breath from the nose and holds"; smirk "slowly curls, that eye narrows, head down looking up". Both sides moving together turns all of them into a real smile |
| Real smile / polite smile / closed-lip smile | Eye-corner lines (AU6), lips parted (25), speed: real smile builds in about one second and fades slowly; a fake one appears within half a second and drops at once | Real: "eye corners crease, fades slowly"; polite: "lower lids and eye corners stay flat, drops in one go after a second"; closed-lip: "lips stay closed and pressed" |
| Rueful / grimace smile / forced smile | Rueful is one-sided and short; a grimace smile has AU12 on both sides plus sad brows (1+4) all along; a forced smile has two-sided 12 plus lips pressed (24), stops half way, droops first | Grimace smile: write the brows first; forced: "slowly pulls open, stops before the end, drops back first" |
| Holding back tears / aggrieved / silent crying | Holding back: lips pressed (24) or lip bite, fast blinks, gaze up or aside (fighting the tears). Aggrieved: corners down (15), lower lip pushed out, chin trembling (17), shown to someone. Silent crying: the face barely moves, one eye releases a single drop | Holding back: "tears pool and do not fall"; aggrieved: "lower lip pushed out"; silent: "face does not move" |
| Shy / awkward laugh / shame | Shy: 12 with 6, flushed, smile held down by 24. Awkward: 12 without 6, lips stretched flat (20), hand on back of neck. Shame: no 12 at all, head down, shoulders sunk, chest caved | In shame write no upward mouth corner |
| Surprised / afraid / startled / stunned | Fear adds frown (4) and lip stretch (20) to surprise. A startle is a reflex first: hard blink plus shoulder jerk (half a second), then surprise. Stunned: nearly the whole face stops, just a little 1+2 and jaw drop, blinking stops | Fear: "pulled together plus stretched sideways"; startle: "hard blink, whole body jolts"; stunned: everything "a little" |
| Angry / seething / hate | Anger 4+7+24; seething adds clenched jaw (31, cheek bulge), flared nostrils (38), mouth pressed shut; hate adds upper lip raised (10) and a stare without blinking | |
| Sad / angry | Sad brows are inner-raised (1) plus 4; angry brows only lower (4). Writing only "frown" gives anger | For sad write "inner brows lift", not "frown" |
| Speechless / eye roll / contempt | Speechless: 41 lids half down, long breath, hand to forehead, mouth flat. Eye roll: eyes up and aside showing the white below, then back. Contempt: one-sided 12+14 and raised chin | An eye roll needs three steps: rolls over, shows the white underneath, comes back |
| Distracted / exhausted / blank | Distracted: eyes open, unfocused, few blinks, hands stop. Exhausted: lids drooping (41), slow blinks, slumped shoulders, slow moves. Blank: suddenly stopped by something | Distracted: "hand stops mid-air, eyes on something far away without focus"; exhausted: "closing the eyes takes a pause before they open" |
| Disappointed / sad / resigned | Disappointed: first a brief mouth part (25, "I did not expect that") then falls. Sad: constantly 1+4+15. Resigned: exhale, shrug (82) or head shake (84), the face almost still | |
| Bluffing "I'm fine" / polite smile | Both are two-sided 12 without 6; bluffing always leaks in one place: inner brow flicks, blinking increases, a hand clenches (suppressed expressions leak and blinking rises; Porter 2008) | A bluff must include one leak |

## 4. Entries (pasteable sentences, trim to one to three parts)

Format: name; muscles; what to write. Replace "he/she" as needed. These were assembled from FACS and published research and are untested on current models unless noted.

### Smiles

- **Real smile:** both 12 clear, both 6 slight to clear, lips parted showing upper teeth; rises in about one second, holds one to three, falls in about one second. "Both mouth corners pull up and out, lips parted showing the upper teeth, lower lids bulge, crow's feet appear at the eye corners."
- **Closed-lip smile:** 12 a little, 6 a trace, lips closed. "Lips stay together; both corners draw back a little, no teeth; lower lids rise slightly." Failure seen: without "no teeth" the model draws a toothy real smile.
- **Big laugh:** 6 and 12 strong, jaw dropped, comes in bursts of 2 to 5 seconds. "The mouth opens wide with upper and lower teeth showing, cheeks pushed up, eyes squeezed into slits, head tips back, shoulders shake."
- **Polite smile:** both 12, no 6, reaches its peak within half a second and drops at once. "Both mouth corners pull sideways briefly, lower lids and eye corners stay flat, one second later it drops."
- **Rueful smile:** see section 3. "His eyes dip for a moment, then the left mouth corner tugs sideways and is flat again in under half a second."
- **Grimace smile:** "Inner brows lift and a vertical line forms between them; both corners pull sideways a little, lips closed, no eye-corner lines."
- **Forced smile:** "Lips pressed; both corners pull open slowly and stop before the end; eye corners and lower lids do not move; after a second the corners sag first."
- **Cold smile:** "A short breath from the nose; the left corner lifts and tucks in; hold for one to two seconds; the eyes narrow a little, lids half down, looking down on the other person."
- **Smirk:** "Head low, eyes looking up at the other person, upper lids half down; the left corner slowly curls up and deepens while that eye narrows."
- **Suppressed laugh:** 12 pulling up against 24 lip press or 23; the eyes give it away first (lower lid rises); chest jerks; one corner leaks once, then is pressed back. "Lips pressed hard, the corners keep escaping upward and are pressed back; eyes crescent; chest jerks once." (A reported four-beat structure for 20 seconds: lips pressed, jaw tight, blinking faster, breath through the nose; lower lip trembles; eyes smile before the mouth; snort and hand over mouth; recover.)
- **Smile through tears:** inner brows raised, 12 and 6 together, tears, chin trembling. "Her eyes are red and one tear slides from the right eye, inner brows lift, both corners pull up, crow's feet appear, chin trembles, she sniffs."
- **Pride:** "Head tilts back a little, chest up, one hand on hip, both corners up slightly, lips closed, lids half down looking down at someone."
- **Gentle smile:** "She keeps looking at him; lower lids slowly bulge; both corners slowly lift a little, lips closed, head slightly tilted, slow blinks."
- **Relief smile:** "A long exhale first, shoulders drop, the line between the brows smooths; then both corners lift a little, eyes looking far away."
- **Ingratiating smile:** "Head forward and low, inner brows lifted, both corners pulled out showing teeth, eyes looking up at the other person, hands rubbing together twice."
- **Wink:** "His left eye closes once and opens, the left mouth corner lifts at the same time, head tilts a little to the left, the right eye stays open." Failure: both eyes blink; write which eye stays open.

### Crying and sadness

- **Holding back tears:** inner brow clearly raised; 17 chin pushed up, wrinkled, trembling; 24 lips pressed (or lip bite); tears pool on the lower lid without falling; two or three quick blinks; swallow. "Inner brows rise, chin pushes up and trembles, lips pressed, eyes red with a line of water on the lower lids, gaze goes up and aside, she blinks fast twice, her throat moves."
- **Silent tears:** "Her face does not move; eyes on the tabletop, eye rims red; she blinks once and a tear crosses the lower lid of the right eye and slowly runs down the cheek."
- **Sobbing:** inner brows raised and drawn; 15; 17; lips parted; breath breaks into pieces; sniffing. "Her breath breaks into three pieces, her shoulders rise at each one; brows pull together and up, mouth corners down, chin trembles; she sniffs."
- **Crying hard:** 1+4 strong; 6+7 eyes squeezed; 15+20; 25+26 or 27 mouth wide with teeth showing; 17. "She gulps a big breath, mouth wide open, corners pulled down and out, upper and lower teeth showing, eyes screwed shut, tears squeezed from the corners."
- **Aggrieved:** "Her lower lip pushes out, the chin wrinkles and trembles lightly, corners down, inner brows raised, wet eyes looking down, not looking at him." Failure: reads as anger; specify "inner brows rise".
- **Moved:** "He sniffs once, inner brows lift, the corners lift and are pulled down again, eyes wet, he blinks several times, his throat moves."
- **Sad:** "Inner brows lift and draw together, corners down, small wrinkles on the chin, gaze on the floor, shoulders curl forward." Do not write only "frown".
- **Breaking down:** "His lips were pressed; the lower lip suddenly trembles, the mouth opens a little, inner brows jump up, tears wobble in his eyes and have not fallen, his throat moves." Failure: crying outright; say "has not fallen".
- **After crying:** "Eyelids red and swollen, lashes still wet, the face is still; every so often she sniffs, her breath catches and her shoulders jerk." Say "the face is still" or it will cry again.
- **Fake crying:** "Brows in an inverted V, eyes squeezed, mouth stretched down, her face is dry, shoulders jerk, one eye peeks out in the middle." Failure: the model adds tears; write "her face is dry".
- **Longing:** "She looks at the old photograph in her hand, blinks only once in a long while, inner brows lift a little, the corners move up a trace, her thumb strokes the edge." Write both "a little".
- **Heartache:** "Her eyes rest on the wound on his hand, inner brows lift and draw together, corners move down a little, her hand rises and stops half way, then lowers."
- **Disappointment:** "He listens, mouth opens slightly, inner brows lift, a pause, mouth closes, corners move down a little, gaze falls from her face to the floor, he exhales and his shoulders drop."
- **Despair:** "The tension leaves his face, upper lids droop, mouth hangs slightly open, eyes unfocused; the phone slips from his hand and his hand stays where it was." Failure: looks asleep; say "eyes open and unfocused".
- **Guilt:** "His gaze rests on his own hands, inner brows lift, lips press together, fingers keep rubbing the hem."
- **Shame:** "Head down, eyes on the floor, shoulders curled forward, chest caved, hands hanging in front." No upward mouth corner.
- **Struck a nerve:** "He hears the line, his hand stops mid-air and his eyes lock, mouth opens a little and closes, breath stops, he swallows, then he straightens his sleeve." (Whole face stops for 0.3 to 0.5 seconds.)
- **Pretending to be fine:** "Both corners pull sideways a little, lower lids stay still, eyes open wider than usual and drift slightly, lips in a straight line, blinking increases, fingers clench the sleeve, the inner brow flicks once."

### Anger

- **Angry:** 4 strong, 7, 24, 17, face may flush. "Brows press down and together, lower lids tighten, eyes narrow on her, lips pressed, chin pushed up with a small wrinkle, face slightly flushed." Failure: raised inner brows read as sad; write "down and together".
- **Rage:** 4+5+7+23, 10, 25 or 26, 38, 21. "He takes a breath and holds it, brows press down, eyes wide with white above the iris, upper lip lifts showing teeth, nostrils flare, he leans in and shouts, the neck tendons stand out."
- **Seething:** "Lips pressed shut, both cheeks pulse as the jaw clenches, nostrils flare and breathe out, eyes fixed on him, fist clenched with tendons on the back of the hand raised." Failure: becomes an outburst; write "lips pressed shut".
- **Glare:** "Brows lowered, eyes wide on the other person, no blinking for a long time, head thrust slightly forward, chest rising and falling." Do not write "perfectly still" (freezes the picture); write that breathing moves.
- **Laughing from anger:** "Brows still pressed down, a short snort from the nose, the left mouth corner twitches up once, one head shake, hand on hip." Failure: a real smile; write "brows still pressed".
- **Impatient:** "Brows pressed, lips pressed, exhales, eyes to one side, fingers tapping the desk."
- **Hate:** "Brows low, upper lip lifted a little showing some teeth, narrowed eyes fixed on him without blinking, jaw clenched." Do not write the nose (it becomes disgust).
- **Cold face:** "Mouth corners withdraw, the lip line flattens, brow tightens a little, upper lids lower a little, gaze fixed on his face." Failure: blank face; write which parts tighten.
- **Sulking:** "Lips pushed forward, head turned away, arms crossed on her chest, after a while her eyes dart back to him and turn away again."
- **Stubborn:** "Chin raised, lips pressed, small wrinkle on the chin, eyes red and looking straight at him, fingers loosen and clench again."
- **Killing intent flash:** "The curve at his mouth vanishes at once, lower lids tighten, a half-second pause, then the curve returns." (Research on micro-expressions of 0.04 to 0.2 seconds is secondhand; use half a second.)

### Fear and surprise

- **Startle:** first a reflex: hard blink, mouth corners stretched sideways, head and shoulders shrink (within half a second); then surprise. "The door bangs; her eyes blink hard, her shoulders jump, her whole body jolts and she gasps; then her brows lift and her eyes widen toward the door." Failure: surprise face with no jolt; write the hard blink and the jolt and give a cause sound. Startle is a reflex, not an emotion; it happens even if the person knew a sound was coming.
- **Nervous:** "He swallows, tucks the lower lip in, eyes dart left and right, blinks fast, fingers rub the hem."
- **Worried:** "Inner brows lift and draw together, teeth lightly bite the lower lip, eyes always on the doorway, fingers rub each other."
- **Surprised:** 1+2 raised, 25+26, 5 often; arrives quickly and relaxes in about a second (inferred). "Brows shoot up, forehead lines, eyes wide, mouth open and jaw dropped, a second later the brows settle a little." Failure: held forever; write the return.
- **Stunned:** "Brows at the highest, eyes wide with white above the iris, mouth open and will not close, no blink for several seconds, the cup in his hand tilts." Failure: fear; do not write "squeezed" or "stretched".
- **Frozen:** "His hand stops mid-air, eyes fixed, brows move up a little, mouth slightly open, no blink for a long time." Write everything as "a little"; do not write "perfectly still".
- **Delighted surprise:** "Brows shoot up, eyes wide, both corners pull up and the mouth opens showing teeth, she leans in half a step."
- **Awe:** "He slowly tips his head back, brows lifted, eyes wide, lips slightly parted, no blinking for a long time."
- **Aftershock:** "He gasps for breath, eyes still wide, a hand on the wall shaking; seconds later his eyes begin to move, a mouth corner twitches up."
- **Guilty evasion:** "His eyes dart to the door then to the floor, fast blinks, he licks his lips and presses them, one mouth corner pulls sideways, shoulders shrink a little."

### Disdain, doubt, disgust

- **Disgust:** 9+10+17, head pulls back. "His nose wrinkles, upper lip lifts, chin pushed up, head pulls back, body turns away a little."
- **Contempt:** one-sided 12+14, chin slightly up, lids half down looking down, held. "His chin lifts a little, upper lids half down, he looks down at the other person, the left mouth corner tucks in and up a little, and holds." Failure: too short, it becomes rueful; write "holds".
- **Eye roll:** "His eyes roll up and aside, showing the white beneath, upper lids half down; a second later the eyes roll back; a breath from the nose; the left mouth corner tucks in once." Failure: only looks up; write "rolls over", "shows the white", "rolls back".
- **Speechless:** "He exhales a long breath, upper lids drop halfway, lips pressed into a line, right palm on his forehead, head a little lower."
- **Side glance:** "Head does not turn; her eyes move to the left corner toward the speaker, lower lid a little tight, held a second." Failure: head turns too; write "head does not turn".
- **Doubt:** "Right brow presses down, left brow lifts a little, eyes narrow and look sideways at her, chin tucks in, left mouth corner tucks in once."
- **Scrutiny:** "Upper lids half down, eyes sweep slowly from her face down to her shoes and back, lips a straight line, brows still."
- **Aloof:** "Chin lifted, lids half down, looking elsewhere, lips flat, arms crossed on the chest."
- **Jealous:** "The mouth is still stretched but the lips are tighter, eyes flick toward the other girl and return at once, the cup in her hand is gripped tighter."
- **Seen through:** "His eyes stop at once on the other person's clenched hand, the right brow slowly lifts, the left mouth corner moves up a little, no lines at the eye corners."

### Shyness, attraction, drifting

- Shy: smile (12 plus 6) held down by pressed lips, flushed, gaze drops. Awkward laugh: smile without 6, lips stretched flat, hand to the back of the neck. Both are in the pairs table above.
- Hesitating before speaking: from a published example, the other person finishes at 4.6 s, her mouth opens at 6.0 to 6.2 s, closes at 6.4 s, eyes drop, one inhale heard. (The mouth movement came about 1.4 seconds later than "immediately" in the prompt.)

## 5. Observations from successful public clips on a current model

- Skilled prompts wrote parts plus visible states, each with a trigger and subtext; eye order, blinks, swallowing and breathing were the main material. None used left/right or AU numbers.
- An eye-acting scene works as one person per shot of 4 to 5 seconds, with a gaze plan "left, then right, then fixed" (reported from a platform blog about a 30-second three-person castle dialogue).
- "Tears do not fall" was not reliable: four clips written with tears held back all dropped tears. To drop, write the second, which cheek, "rise, overflow, run down". To hold, write a whole-clip state of eyes filled with tears that do not fall, and compare afterwards. Put the drop at least 0.5 seconds away from a cut and in a shot that shows the face (a tear fell in a shot of the back and could not be seen).
- A suppressed anger can be written as jaw tight and white knuckles for the first 3 seconds, then the outburst.
- Laughter to tears worked in a 20-second fixed close-up: eyes crescent at 8.6 s, hand over mouth and head down at 9.4 s, tear tracks at 12.4 s, each window appearing as written.
- In one classroom crush clip what was visible was where the eyes went, a head bowed for about 3 seconds and ears flushing; pupils, the throat, fingertips and lip bite could not be seen. Brow movement can only be written as "inner ends pressed down, vertical lines on the forehead" with no millimetre value.
