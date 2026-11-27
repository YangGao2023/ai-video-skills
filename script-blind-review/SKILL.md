---
name: script-blind-review
description: A layered manual review process for serialized scripts, short dramas, AI films or novels: blind readers, expert roles, a fresh re-read, and a sign-off that any later edit invalidates. Use after finishing or heavily revising a script, before calling it final or handing it downstream.
---

# Layered blind review for scripts and stories

Run each reviewer as a separate fresh sub-agent or a fresh pass with no memory of the others (a new conversation with only the files you hand it). Reviewers are read-only. Use your strongest available model for taste-heavy roles.

## 0. Principles
1. **The author's blind spot cannot be cured by the author.** Someone holding the bible, backstory and character cards in their head will fill in causes that were never shown and overlook self-contradicting rules on a re-read.
2. **A machine check is not proof the story is sound.** Format and word-list checks cannot find a story the audience cannot follow, a protagonist turned into a tool, voices that blur together, a segment people swipe away from, or a shot that will fail. Never treat "checks passed" as "story passed".
3. **Two layers, both needed.** Layer 1 answers "can it be understood, is anything contradictory" (the passing line). Layer 2 uses real-world professional practice to answer "is it good, does it grip, can it be filmed reliably, will it be attacked in comments" (the polish line).
4. **Different roles beat more heads.** Five readers with the same viewpoint find 90 percent of the problems with the first two and repeat afterwards. Split by non-overlapping profession, each staring at one blind spot.
5. **One find means sweep for the class.** When you find one fault, do not fix only that spot. Immediately send fresh independent reviewers to sweep the whole script or season for the same class.
6. **Huge context for cross-episode checks.** If you need the whole season's bible, scripts and ledger loaded at once to find timeline, injury or prop contradictions, use a long-context model for that pass.

## 1. Layer 1: three independent blind passes (understandable, consistent)
Hand reviewers only what is listed. Forbid reading the series bible, character cards, setting tables and behind-the-scenes notes.

### Pass A: first-time viewer of the episode scripts (2 to 4 episodes per reader, 2 to 4 readers in parallel)
- Give only the target script plus a very short "what earlier episodes showed" summary (about 5 lines). Tell the reader to treat every in-script annotation like "(checked against...)" as nonexistent, since the audience cannot see it.
- Five kinds of hard blind spots to catch:
  1. Unexplained phenomena, tremors or glows: a door unlocking by itself, an object lighting up, a sudden transformation, with no visible trigger on the beat before.
  2. Knowledge from nowhere, teleporting, motivation jumps: a character suddenly knows information never shown, appears to rescue someone, switches sides or goes to die.
  3. Props, jargon or obscure allusions only the author understands: a prop with no shown purpose, an allusion never explained, rules that live only in parenthetical notes.
  4. Physics and common sense: ordinary people meeting the supernatural or watching someone vanish with no reaction, actions that break physics, props changing hands or teleporting.
  5. Rule double standards and self-contradiction: the same iron rule (invisibility, recall, body double, poison, no resurrection) overturned between episodes.

### Pass B: zero-guidance whole-season reader (2 to 3 readers in parallel, different personalities)
- Give the whole season of scripts (and the novel text if the project has one). Do not tell them what kinds of problems to look for. Say only to skip episodes already produced and final. They report every first reaction honestly: frowning, stuck, wanting to swipe away, episodes that do not match, style that pulls them out.
- Personalities: (a) an ordinary binge viewer (does emotion flow, do people feel alive); (b) an impatient phone scroller (where is it slow, repetitive or cringe; did power levels or the ending collapse); (c) a nitpicking logic fan (timeline, season, month; backstory conflicts; hair color, props and injuries; setups left dangling; vanished characters).

### Pass C: storyboard artist and cinematographer who is also a viewer (2 to 4 episodes per reader, 2 to 3 in parallel)
- They judge whether it is gripping and also shoot the script in their head, frame by frame, as if it were a theatrical film.
- Four required outputs: (1) a list of strong points and poison points; (2) a visual and sound concept for the key set pieces (sound dropping out to silence, close-ups of small hand objects, architectural geometry, hard cuts with the same composition, warm and cool clashing, small against large framing); (3) text faults that must change, such as long speeches delivered standing still, spatial blockages and overused slow motion; (4) a triage list: must change in the script versus can be saved by camera work.

## 2. Layer 2: expert roles (good, gripping, filmable, safe from attack)
After layer 1 is cleared, send these non-overlapping roles in parallel, one independent sub-agent each. Write each role's brief (the bullet points below, pasted into the sub-agent's instructions) without naming any specific project; tell them at dispatch which files to review. Blind roles get scripts only.

### Role 1: table-read dialogue doctor
- Cover all action description and look only at spoken lines and voiced thoughts, as a voice actor would read them aloud.
- Three faults: (1) voices blur together: with names covered, do several characters sound like one writer; (2) on-the-nose speech: characters state the theme, grievance, wound or world rule like an essay, with no subtext; (3) awkward, breathless, bookish lines that read fine but, said aloud in a crisis or a crying scene, run too long, sound memorized, and cannot carry the emotion.
- Output: the 10 to 15 worst lines, each with a rewrite at professional-writer level.

### Role 2: protagonist and core-character arc editor
- Pull each core character's scenes out and read them straight through, not episode by episode. Do not let this reviewer read the bible.
- Four faults: (1) passive protagonist (tool risk): at the season's key points, how often does the protagonist choose and push the plot, versus take hits, wait for a god to rescue, or awaken by destiny; (2) relationship lines that read as ambiguous, cold or hurtful, or sacrificed people who read as sacrificial tools; (3) the core villain splitting: is the villain's humanity plus world-ending ruthlessness a standing tragedy, or is the motive vague and the person inconsistent; (4) ensemble imbalance and emotional jumps: who is established, who became scenery, whether reunions and thaws lack setup.

### Role 3: retention and information-overload editor
- Review in the actual release shape (for example each short-video part of about 2.5 to 3 minutes, or each novel chapter), assuming thumbs can swipe away at any time.
- Three life-or-death lines: (1) the golden hook in the first 3 seconds: can someone who landed on this part alone grasp the conflict in 3 to 10 seconds and know why to stay; (2) dead spots: where setup runs long or two peaks are too far apart, so completion collapses around seconds 40 to 90; (3) proper-noun overload that drives scrollers away: too many invented names, martial-arts move names and setting jargon at once. Mark which names can simply be deleted and replaced with plain words plus picture.

### Role 4: line producer and AI-VFX feasibility
- Review the script against the real limits and costs of the production tools (for example an AI video model that gives short clips of limited length (check your model's current limit), no budget for reshoots, a per-episode budget cap). Defuse bits that look exciting on paper but will fail and burn money.
- Five failure zones: (1) more than three named faces in a brawl, or large-crowd scenes that blend faces; (2) very dark, pitch black or heavy-rain and fog scenes with complex fast multi-target fights (they turn into gray noise); (3) fine continuous micro-physics or multiple optical reflections in one shot; (4) giant scale contrast with several translucent dissolves or very short rapid multi-scene flashes; (5) numerous pointless cross-episode states and props that explode the number of reference images.
- Output: the 10 to 12 highest-risk spots, each with a replacement staging that keeps the cinematic feeling but can be filmed reliably in one go.

### Role 5: acid-tongue negative-review simulator (red team)
- No politeness, no praise. Write the top-voted one-star long reviews the finished piece would get on a video or review site. Forbid reading any behind-the-scenes setting.
- Four comment-section triggers: (1) value and emotion landmines (everything revolves around the male lead, women sacrificed again, tool characters, cartoonish bad parents); (2) cringe, melodrama, forced sentiment, forced morals, quoting poems again; (3) logic stretched or a god-from-the-machine that viewers see through at once; (4) tone splits between realistic drama, fantasy battle, sweet romance and slapstick.
- Output: 8 to 12 simulated top reviews, each marked **fatal, must fix** or **pure taste disagreement, soften a little**, with a way to defuse it.

### Role 6: production designer
- Look only at each scene's place, where the light comes from, weather and time of day, and where things sit; treat the script as a set design drawing.
- Catch: (1) light with no source, and reference images that lock a wrong effect; (2) places that look different between episodes, or window and door directions that do not match; (3) a scene with no memorable place feature (for example daytime exteriors lit by the sun as key light with characters placed in ordinary, generic locations); (4) things that appear once but get dedicated images.
- Output: per episode, the scenes and lights most in need of change, each with a rewrite using a real place and a sourced light.

### Role 7: director of photography
- Shoot each scene in your head shot by shot; look only at whether it can be filmed, whether it looks good, and whether it has something to look at.
- Catch: (1) a whole stretch of medium-shot dialogue with no fast motion, fight or big camera move; (2) too much in one beat for a clip of ten-odd seconds; (3) adjacent cuts with the same shot size, or wide shots used again and again; (4) a character with strong presence given no camera position or reactions around her that can carry it.
- Output: per episode, the 2 to 3 spots most in need of a set piece with a filming approach, and the few most likely to fail with a way to split them.

### Role 8: story-logic continuity expert (not blind)
- Unlike the others, this reviewer reads the bible, the produced episodes and the ledger in full. Look for self-contradiction, overturning what is already filmed, rules changed on the fly, knowledge crossing boundaries, setups and payoffs. Send at the outline stage and for every script round.

## 3. Pre-writing red lines for any new script or novel
1. Core world rules hold throughout; never tear up an earlier iron rule or exploit a loophole to reach the ending.
2. Every anomaly and power trigger has a visible, immediate cause, not guesswork or a parenthetical note.
3. A mortal protagonist has real human reactions and drives the plot; not inhumanly calm, not a passive tool waiting for rescue.
4. Dialogue passes the cover-the-name test and hides subtext; no characters lined up reciting a census, no world encyclopedia, no 200-word recap in the finale.
5. No cheap short-lived internet jokes or dumb slapstick tearing the tone; pure prose never contains shot jargon, outfit lists or proofreading notes.
6. Never repeat the same workplace or family comeuppance scene more than twice; give an important sacrifice 3 to 5 seconds of silent space and something left behind in the ending.
7. The final villain and core supporting characters all have a beginning and end; the villain does not stand idle in the finale and a character set up for many episodes does not vanish.
8. Zero slips on timeline, season, day and night, which hand holds a prop, backstory and headcount.
9. Protect the first-3-second hook and the information bandwidth of each part in its release shape; do not cram overloaded proper nouns into one part.
10. Stage for filmability: fewer brawls with more than 3 people in frame and single-shot micro-physics stunts; more close-ups, sound before picture, small-to-large implication and editing to build the sense of a big scene.

## 4. How to run the whole process (refined over many review rounds; reuse on any new script)
1. **Compare outlines first.** Before writing episodes, have two writers each produce a full-season outline independently (without seeing each other). Each episode states the protagonist's own decision and the price paid, each important character's own concern and choice, what the villain does, the closing hook, what each of three parts offers, and roughly how many seconds each scene takes. Then have the continuity expert plus a screenwriter, negative-review reader and audience reader compare the two blind, and pick or merge. If the outline is wrong, many rounds of dialogue fixes will still draw the same negative reviews.
2. **Put the season-wide fixed wording in one separate file** (where the light comes from, how recurring places look, accent, punctuation, prop names), defined once, copied by all episodes. If experts find fault with the fixed wording itself, fix that file first, then the episodes.
3. **Ledger:** besides the four hard ledgers (see the `script-writing` skill, if you also installed it), keep a "places that changed" table. After each revision round, have the person who built the ledger reconcile it, fixing one-word or two-word slips on the spot, before dispatching experts.
4. **Experts are outside observers.** Write each role brief without naming a specific project. Tell them at dispatch which drafts to review. Blind roles get scripts only. The continuity expert also gets paths to the bible, produced episodes and ledger. If you have viewer feedback on finished footage or a list of known video-model failures, give those paths too.
5. **Grade every finding in four levels, and fatal findings need evidence.** (1) A hard error a program can find (numbering, time arithmetic, naming that changes, an explicitly written state contradiction) is fatal. (2) A semantic hard rule judged with evidence (contradicts the bible, produced footage or ledger; audience cannot follow cause; knowledge from nowhere; the model will fail or look fake) is fatal. (3) A craft suggestion (a technique that was not used) is at most a minor, and never alone grounds for sending a draft back. (4) Taste is a note only and counts in no total. Every fatal finding must give the evidence: which line of the original, which rule or produced picture it was checked against, and why the audience will notice or why the model will fail. If no evidence can be written, downgrade it to minor. This scheme follows the public short-drama review skill in the repository zenstory-ai/drama-skills (reported, verify against the repository). If you do not do this, fatal counts mix advice and taste, the reviser cannot catch up, and real faults drown.
6. **Round one reads everything; rounds two and three only verify repairs.**
   - Round one: dispatch a fresh full set of experts (roles 1-8 in section 2: table-read dialogue doctor, arc editor, retention editor, line producer, red team, production designer, director of photography, continuity expert, plus a fresh audience reader) who do not read each other's reports, reading the whole script from the start.
   - Rounds two and three: dispatch only the roles that reported fatal findings, and say "this is review round N". Give them the previous report, the revision log and the new script. They do three things only: judge each previous fatal finding as fixed, not fixed, or fixed with a new problem; check whether the edits deleted good hooks or good lines (list "good things removed" separately); and report new level-1 or level-2 hard errors the edits introduced. Untouched passages were already passed; do not reopen them. Use a brand-new audience reader each round, because anyone who has answered before remembers the answers.
   - Reviewers save their own reports next to the script in a review folder; the reviser saves revision logs there too, so clearing the conversation loses nothing.
   - If you skip this, every round of new readers re-reads everything and always has fresh suggestions, and revisions break passages that were already good. (In one reported case, many rounds of full fresh re-reads kept the fatal count high and never converged.)
7. **Audience experts use the answer-key method.** Before dispatching the audience reader, the coordinator writes 5 to 10 questions a viewer of this episode should be able to answer (who is who, why this happens, where it is going next). The reference answers are saved separately and only the questions go to the reader. The reader reads the script, answers, then writes impressions. The coordinator checks answers against the key and records the result. Wrong answers or "cannot tell" are the faults (a level-2 fatal); the reader's own frowning or wish to swipe away counts at most as minor. This follows the reader test in Anthropic's public doc-coauthoring skill (anthropics/skills) and the cold-read question used in screenwriting books (reported; verify). If you do not do this, an audience that only reports feelings has no answer key, each person's taste differs, and every round reports something different.
8. **Split the red team's opinions in two.** What a change of lines, actions or filming approach can fix, fix. What requires changing the whole season's direction is collected and decided by the project owner as to whether to tear down and rewrite. Pure taste is a note only (see item 5).
9. **At most three rounds; after that the coordinator decides.** If fatal findings remain after round three, do not dispatch a fourth. The reviser lists each remaining one: what it is, how each of the three rounds tried to fix it, and why it is still not fixed (cannot be changed, two experts disagree, root is in the outline). The coordinator decides per item: release with it (the sign-off summary says which items were released with and why), try one more different rewrite and verify only those items, or return to item 1 and redo the outline. Bring it to the owner only if it touches product direction or overturns what the owner already settled.
10. **Compute running time from spoken word count and shot seconds**, not from what the script claims ("about eight and a half minutes"). Episodes written as "about eight and a half minutes" often come to much less when computed. Use roughly 3.5 to 4.6 spoken Chinese characters per second (adjust for your language and voice tool) plus the stated shot seconds.
11. **Write lessons back to the writing skill, but only when two unrelated scenes show the same problem.** After each round, have a helper read all the reports and record fault types in the pre-writing self-check of your writing skill (such as `script-writing`, if installed) (general wording, not tied to one project). The bar: the same problem must appear in two unrelated scenes (different episodes, or two scenes in the same episode that are not consequences of one edit). A one-off goes into the revision log under "observations" and waits for a second occurrence. Each rule written into a skill carries its source (which production, which episode and scene, which round and report); new evidence that overturns an old rule marks it "downgraded" with a date rather than deleting it. This pattern follows the leos-six-department-directing-team-skill in the repository MasterLeos (reported; verify). Why: a skill stuffed with one-off cases makes the writer check line by line and write worse; several public short-drama skills lost blind tests against a no-skill control group when they grew long. Keep a note of how many rounds each production needed to pass, to see whether the process is improving.
12. **Close out.** Level-1 and level-2 fatal findings at zero (or released by the coordinator under item 9), the ledger reconciles, then sign off (section 5).

## 5. Execution loop and the sign-off that edits invalidate
Never announce "no problems" or "final". A format or word-list check alone proves nothing about plot holes. Before declaring a script final or handing it to the next stage (images, prompts, filming), complete all six steps:

1. **Reconcile the cross-episode ledger** before writing or revising. A multi-episode project without a novel must keep a light ledger with four tables: timeline and season; who knows what per episode; prop and injury continuity; setups, payoffs, where characters end up, and the protagonist's active choice per episode. Confirm all four exist and are filled in.
2. **Layer 1:** three independent blind passes for causal blind spots, logic slips, cross-episode timeline and storyboard problems.
3. **Layer 2:** the expert roles for dialogue, arcs, retention, filming and AI feasibility, and negative-review risk (may be run in batches or merged with layer 1 once the draft is stable).
4. **Cross-check and revise centrally,** with the script as the master text. Drop pure taste bias; put the hard faults several reviewers agree on and high-value upgrades into one revision list. Anything touching product direction or overturning an agreed outline goes to the owner; details are fixed directly in the script, with the ledger updated.
5. **Re-check by fresh reviewers, then sign off.** After the last edit, send 2 to 3 fresh-context readers to confirm fatal findings are zero. This step is the repair-verification round of item 6 in section 4: roles that reported fatals only verify repairs, and the audience readers are brand new; do not start another full re-read. Items released by the coordinator after round three are written in the recheck summary. Why: repeated full fresh re-reads keep finding new things and never converge.
   Then record the sign-off. The simplest manual method: store a record file next to the script listing, for each script and the ledger, a hash of its exact bytes (for example `sha256sum script.md` in a shell), the date, the layer 1 and layer 2 summaries, the recheck summary, the number of reviewers and the fatal count (0).
   **Any edit voids the sign-off.** Before handing off, recompute the hashes. If even one character or punctuation mark changed, the old review is void: have fresh reviewers recheck and record a new sign-off. Never claim "no problems" after an edit without that recheck.
6. **Feed the lessons back.** If a new general trap appeared, update your writing skill (for example `script-writing`, if you installed it) and this one in the same round. Only write it as a rule if it meets the bar in item 11 above; otherwise log it as an observation.
