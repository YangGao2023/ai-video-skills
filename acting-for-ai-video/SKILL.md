---
name: acting-for-ai-video
description: Write expressions, gaze, tears, dialogue delivery and body action into AI video prompts so people look like real people instead of masks or cartoons. Use when drafting the performance lines of any shot with a human on screen.
---

# Acting for AI video: make people look like people

This skill covers the performance lines inside a video prompt. For the overall prompt structure (stakes, segments, camera, reference images) use the companion skill `shot-prompts` (if you also installed it). These notes were developed on reference-image video models (Seedance-class). Nothing here is a guarantee: models differ and the same prompt gives different results on each run. Items marked "untested" come from other people's methods or from research, not from controlled tests.

Why this skill exists: the model gives expressions as strong as the words are strong. If a prompt has no intent, the face goes blank. If it stacks several expression words, the face turns into a grimace. Real emotion shows first in the body, and the face moves in one place.

Detail pages:

| Need | Read |
|---|---|
| Which facial muscles make which expression; how to tell near-identical expressions apart | `references/expression-muscles.md` |
| Crying, an emotion that changes from A to B, escalating monologue | `references/crying-and-emotion-arcs.md` |
| Body actions broken into steps (walk, turn, sit, reach, flinch, fight moves) | `references/body-actions.md` |
| Real-human numbers (blink rates, breath, timing) and why AI performances look fake | `references/real-human-behavior.md` |

## 1. Foundations

1. **Dialogue words come from the script.** Do not invent lines inside the prompt. If the script gives only the speaking intent, show it with mouth movement, pauses, posture and the other person's reaction.
2. **Try untested wording in real footage and compare afterwards;** if you must test on its own, use a cheap low-resolution trial. Record only facts: how many seconds it froze, whether the eyes moved, whether extra sound appeared, whether the reaction came early or late. Whether the acting is good is a human judgement.
3. **Record dialogue with a separate voice tool and attach it as an audio reference** when your model supports audio input, rather than relying on the model's own voice.

## 2. One acting sentence for the whole clip

One sentence covers everyone: how to play it, which way the emotion goes, and where the eyes land (all in positive statements).

- **Quiet drama:** "Performance: understated, restrained and natural, close to real everyday behaviour; a small pause before each reaction; natural blinking; each person's gaze always lands on the person they are talking to, an object in their hand or a clear target in frame; breathing and chest movement visible; everyone is moving from the first frame."
- **Fights, emotional peaks, trailers: do not write "understated".** Write whose emotion goes how far instead: "Performance: A is knocked back two steps, barely holding in rage, and roars with her head thrown back when the counter-strike lands; B shields her from behind, teeth gritted against the force; everyone is moving from the first frame." Reason: a prompt that began every clip with "understated ... mouth closed while fighting" produced flat faces (a calm face with the mouth shut; a recognition beat with almost no change on the face). Some popular community prompts used no emotion-suppressing sentence at all, or a single "no overacting" at the very end. A sentence placed first is treated as the most important one.
- For people you only give a direction to, let the model act; you need not detail every face.

## 3. The one important beat: which parts of the face to write

1. **When to go detailed:** only when this beat is the point of the scene. Other beats and other people get the single clip sentence above.
2. **Template:** overall emotion from A to B in one sentence; let the cause be seen first (include it in frame if possible; do not just push in on the face); after the trigger, one visible reaction first; then pick **one to three** of eyes, brows, mouth, breath, gaze, hands, posture and let them change slowly; finally land on B with something visible.

   "The overall emotion moves from <A> to <B>. When <cause, already visible in frame>, she first <one visible reaction>. Then <one to three cues> gradually <change>. She settles into <B>, shown by <one visible cue>."
3. **Emotion words and "smile" are allowed,** next to one or two visible cues; a metaphor may follow a visible cue; gradual change can say "slowly", "little by little". Only two cautions: change a very strong emotion word to a neutral notch for ordinary beats (avoid "fanatical", "extremely shocked"), and never let effects replace emotion. **At the climax strong words are fine,** written as body action plus contact (grabbing a wrist, holding on tight, cupping a face, trembling fingers), but still avoid stacking wide eyes, open mouth and raised brows (this caused real failures twice). A popular community prompt wrote "pupils quaking", "defences collapsing", "holding tight as if to knead her into his bones"; an overly polite "turn it down a notch" rule flattened a trailer.
4. **Look up the muscles** in `references/expression-muscles.md` and take one to three parts from the pasteable sentence, not the whole row. The same person picking the same set every time becomes his recognisable look.
5. **Expressions that differ only by side need the side written** (rueful smile, contempt, smirk): write left or right, and keep it the same for the whole film. In one test, "one mouth corner tugs sideways, back to flat in under half a second" gave the wry smile that was wanted, while both corners moving gave a toothy real smile. Other expressions need no side.
6. **A sound before speaking** (a snort, an in-breath) once or twice per scene.
7. **Write the process of a micro-expression, not its peak.** "Eyes snap wide open" stayed wide for 1.3 seconds. In another test a surprise written as wide eyes plus raised brows plus open mouth looked "weird and ugly". What worked in successful prompts (paraphrased from English originals):
   - Start calm: "At the start the expression is calm and natural; the emotion rises slowly with what happens in front of them."
   - Suppress, then leak in one place, then spread: "Her lips are pressed a little too tight, her chin firm, blinking quickens... then her lower lip trembles once, her eyes smile before her mouth does."
   - Drive it by attention, breath and thought: "At the recognition: breath stops, the chin loosens, the eyes rest on empty space."
   - Avoid the cartoon trio of wide eyes, wide mouth and hands on face. A surprise can be big, but write the recovery; do not park on wide eyes.
   - Give it time and room: a micro-expression needs 4 to 6 seconds, one change per clip, the camera almost still, no gestures and background actions at the same time. A one or two second quick cut has no room; in fight scenes put it in a 3 to 4 second pause.

## 4. Gaze

- Write a positive gaze plan: this shot she looks first at A, then B, last at C; every person's gaze always lands on a clear target in or out of frame. Background people each look at the road, a phone, or their own work.
- The speaker starts looking away and lands on the listener at the end of the sentence. In close-ups look at one eye of the other person ("looking at his left eye" is more concrete than "looking at him"). Strong people blink less and slower.
- A listener who only responds with eyes and shoulders still counts as a visible action. A character standing like a stone with no reaction is a common failure.
- Thinking about something hard: gaze leaves the other person's face; when put on the spot: look away, then answer.

## 5. Locks, tears, and emotion without effects

1. **Locks:** write what must hold for the whole clip as its current state: "She sits against the leg of the water tank for the whole clip, both hands on her knees." A person who must be still is "like a statue, no sway". Only write what truly must hold in this clip, not a whole bundle.
2. **Tears:** write the state plus how many drops, whose, which second, which eye; put how the tear hangs and runs in the physics part: "Her eyes are wet through the whole clip; exactly one tear, from the right eye, falls at second 6." Physics: "the tear trembles on the lower lashes, then runs down the cheek." Do not write every step (reddening, wetness, pooling, overflow, fall). To have it not fall, write "tears fill her eyes for the whole clip and do not fall". In four test clips the tear fell even when the prompt said it did not; compare after. Place the fall at least 0.5 s away from a cut and in a shot that shows the face.
3. **Emotion is shown with face and body, not effects.** Intense rage or terror: write what face and body do; do not make the eyes glow or add coloured light.

## 6. Dialogue

1. **Format:** "At 9 seconds <Name>, panting, says in a halting voice, lips matching @Audio1: '<line>'". Mark the language of each speaker. In the sound part state positively that @Audio1 is that character's dialogue voice, play only its dialogue voice as is, and keep continuous ambience, footsteps and action foley clearly audible in the gaps.
2. **Several lines with different delivery:** one line per row, with how it is said before the colon. Do not repeat the words of the line after it, and do not give a single word its own tone, expression or action (it invites subtitles). Put face changes before the line opens or after it ends.
3. **A listener keeps lips naturally closed** and responds with eyes and expression. For a shot without dialogue write that lips are naturally closed and the audio carries only continuous ambience and action foley; for off-screen voice keep the on-screen person's lips closed.
4. **Lip sync:** for shots with dialogue write one sentence that the mouth matches; for dubbing added later write that the mouth moves to the rhythm without matching specific words.
5. Each line is complete and finishes before the end second; leave about 1 second after. A line may be followed by a sound note or the next action. "Closes her mouth" is optional.
6. **Emotional scenes:** two lines can each get a 4-second-plus close-up of the speaker, cut apart, one person one shot one line (a provider's example had one line per 3 to 4 second shot). **At the peak, put both in the same frame with bodies in contact** (wrist grab, hug, hands on face); do not split it into two single faces. Reason: in a popular community rain-scene prompt two people were in contact in every segment and always in frame or over the shoulder; in another, her cupping his face was the warmest part of the whole clip. Emotion is between two people; splitting leaves two separate faces.
7. Punctuation guides tone (untested): "!" a shout, "?" a challenge, "." flat. Keep the script's punctuation.
8. A pause is written as lips closed for a beat or an in-breath. Speed: for Chinese about 3.5 to 4.6 characters or syllables per second (fast lines at the top of the range), plus time to open and a reaction after.
9. Avoid robot-like dialogue that counts words, times or seconds aloud ("it has been ten seconds"). Real speech moves the story.

## 7. Action

1. **Summarise actions, detail only this shot's key action:** which hand, where gripped, from where to where, where it stops. Example: "Her right hand grips the teapot handle and lifts it, the spout tilts toward the cup, tea fills the cup to two thirds; she puts the pot back beside the tray." When an object changes hands, say who has it at the end.
2. **Several actions in one shot:** state positively that they happen one after another in order, and list the order again in the consistency part. Do not split a clip just to change a grip.
3. **Put mechanics, hair and cloth in the physics part in one sentence,** not in every action sentence.
4. **A hand touching a face:** "her fingertips land on his cheek; his eyes, nose and mouth stay visible; his features and face shape are unchanged; each hand has five fingers."
5. **Action scenes:** set one fixed action rule for the whole film (how a strike is thrown, how many parts each time), list how many times and at which second; slow motion only on named beats. Every contact has a visible reaction in the same shot or the next cut; jumps get push-off, arc and landing weight; on landing at least two of centre of mass, breath, gaze, next intent appear; do not stand frozen after a move.
6. **Faking an injury or near miss:** keep visible proof of no injury (skin, clothes, props intact).
7. **Write a small habit once.** Put a character's habit in the performance sentence once, mention it again in a segment only when it changes, with a small amplitude ("light, small, once"). The same word more than three times in one prompt becomes the main action: seven mentions of "heel bouncing" made the foot shake the whole clip and looked very strange.
8. **Same limb for the whole film:** use the same hand and foot for a character throughout.
9. **When swapping hand actions write the hand coming away first, then raising one hand:** after resting the chin on a hand and before waving, write "both hands lower gently away from the cheeks, leaving the cheeks clear", wait about 0.4 s, then raise a single hand to wave. Jumping straight from chin-prop to wave grew a third hand.

## 8. People sharing the frame

- Every person the script puts in the scene stays; make background people alive: each on their own rhythm, looking at the road, at a phone, or doing their own work.
- **In a two-shot of more than two or three seconds of speech, never write "both stare hard at each other"** (the silent one freezes into wood). Give the listener timed micro-actions (blink, turn the head, take something, pull an arm, protect an object) or switch to over-the-shoulder shot/reverse-shot.
- **Before writing, decide for each person: what do they want now and what is their attitude to what is in front of them.** Actions and expressions follow. Do not write a long inner state; at most one opening sentence, then attitude word plus concrete action, and reactions from others. Attitude into the body: indifference or cool = slow and few moves, does not look back at what it broke, chin slightly tucked, eyelids half down looking down at people, mouth closed, one hand hanging idle, weight on one leg, does not turn its head for others' noise; scared but dares not move = shoulders hunched, hands clutching the hem, rapid breath, eyes darting aside and back; curious = head tilted, slowly leans in, hand reaches out and stops mid-air. "Cool" is not no reaction but "saw it, could not be bothered": first write the eyes sweep over, then it turns back to its own business (untested). Patterns in popular community prompts: attitude word plus one concrete action ("speaks arrogantly, rolls her eyes, long nails point"); disdain as "does nothing plus one posture" ("arms folded, blank face", "turns her face away as if the matter dirties her eyes"); presence shown through others (guests laughing turn to kneeling, the other side backs a step, subordinates shout in unison); one line per person in a group, each different; a cause chain (a document slams down, her tears stop).
- Opponents, protectors and the protected go in the same frame, with reactions written into the shot.
- Anyone beyond the lead and opponent needs a job in the scene: **witness** (we see the event on their face), **interrupter** (enters just as it is about to be said), **revealer** (says, takes out, or points at what the lead hides), **pusher** (forces the lead to choose, urges, answers for them). Without one, the extra person is furniture (a rule taken from an external template; untested).

## 9. Inner thoughts and changing an expression after the fact

- Convert inner thoughts into visible actions, expressions and lines; do not add story.
- To fix only an expression on returned footage, say what to change, what to keep, what effect you want and what must not change; change only expression or only action at a time; write from A to B.
- If a reference video fixes the action and expression, say which part of it to take and do not describe each raise-hand and turn again.
- A five-step chain for love scenes: trigger, hold, leak, release, aftermath (experience, not a rule).
