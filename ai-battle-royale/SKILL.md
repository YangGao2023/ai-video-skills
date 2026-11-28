---
name: ai-battle-royale
description: Turn real multi-AI game logs (bluffing, survival, auctions, diplomacy, social deduction) into gripping animated episodes: 45% live tactical board + 3D prop cards, 45% character acting, 10% host commentary, 4-beat elimination breakdowns, pre-review script checks, and 4-role blind review.
---

# Multi-AI Arena & Survival Show Production (`ai-battle-royale`)

A complete production playbook for turning **real multi-model game matches** (bluffing arenas, survival auctions, diplomacy, poker, social deduction) into high-retention 6-to-10-minute animated episodes that any viewer can follow without technical background.

- **Works completely standalone**, and connects cleanly with optional companion skills from `ai-video-skills` (`character-reference-sheets`, `shot-prompts`, `acting-for-ai-video`, `script-blind-review`, `cover-specs`, `multi-platform-release`) if you also have them installed. If those companion skills are not installed, handle reference sheets, prompts, covers, and release copy directly using the rules below.
- **Built to fix the two biggest traps in AI arena videos**:
  1. *The "audiobook" trap*: eight minutes of static avatars reciting numbers so viewers cannot tell how anyone actually lost.
  2. *The mystery-mask trap*: hiding public scores behind `???` placeholders so newcomers swipe away in confusion.

## 0. Beginner-proof setup & three-stage role separation

1. **Install location**: place the entire `ai-battle-royale/` folder (including `SKILL.md` and `references/`) into your agent's active skills directory (`~/.claude/skills/`, `~/.codex/skills/`, `~/.gemini/config/skills/`, or `~/.agents/skills/`).
2. **Clean episode workspace**: organize each episode in `./arena-project/ep01/{match-logs,scripts,reviews,assets,out}/`.
3. **Separate match engine, script room, asset prep, and paid video rendering**:
   - **Match runner**: runs the actual multi-AI game first and exports the raw turn-by-turn log plus an automated post-elimination summary for each eliminated player.
   - **Script & directing pass**: adapts the verified match log into synchronized bilingual scripts, runs deterministic text checks, passes fresh-context blind review, and lists every required board/prop asset.
   - **Zero-credit visual prep**: prepares character turnarounds, empty arena angles, 3D prop emblems, and the tactical board base image *before* any paid video generation starts.
   - **Video & composite pass**: asks human approval on estimated video generation cost first, generates lip-synced character clips and animated tactical board overlays, mixes voice/SFX/music, and audits the finished cut.

## 1. Real match logs first — zero scripted outcomes, sharper dialogue

- **Never fake the match.** Run the real multi-agent game before writing a single line. Keep 100% of the real turn order, secret messages, bluffs, chip/HP arithmetic, and final winner intact. If an episode is restarted or scrapped, confirm immediately whether to use the existing match log or run a new match before rewriting.
- **Tighten raw prose without changing moves.** Raw LLM logs are often wordy or polite. Distill each spoken beat into distinct, in-character trash talk or cold strategy that passes the **cover-the-name test**:
  - Keep spoken on-camera competitor lines concise (**16–25 Chinese characters** or **10–22 English words**) so lip-sync stays natural inside a single short shot.
  - Strip all developer jargon (no API parameter names, JSON keys, prompt formatting tags, or system error strings).
  - Lock consistent pronouns and phonetic spellings for brand/model names across spoken voiceover scripts vs. on-screen captions.
- **Never invent unapproved sequel cliffhangers.** Do not add "a mystery newcomer drops in next episode" at the end unless that cast change is already confirmed in your season ledger.

## 2. Three-layer visual mix & the open-board rule

Aim for an episode visual mix of roughly:
- **~45% high-contrast live tactical board + 3D prop/move cards** (replaces crude stick-figure whiteboards with a crisp dark-metallic broadcast table that makes strategy crystal clear at a glance).
- **~45% animated character performance clips** (close-ups, two-shots, betrayals, and micro-expressions).
- **~10% brisk half-body host/commentator cut-ins** (6–8 short, punchy reactions across the episode — never long lecture monologues).

### Open-board transparency (ban walls of `???`)
- Keep all **public** game state permanently visible on the tactical board: who is alive, exact public chips/HP, turn order, and public move declarations.
- Mask **only** genuinely hidden information (face-down cards, sealed bids, private DMs) until the exact reveal beat.

### Mandatory 4-beat breakdown for every clash or elimination
Never rush past a rule trigger, point swing, or elimination in voiceover alone. Spell out all four visual beats in the script for at least 6 key clashes per episode:
1. **Beat 1 — 3D prop / move card pop-up**: center-screen emblem card contrasting what the player *claimed* vs. what they *actually played*.
2. **Beat 2 — Live tactical board**: draw a clear directional attack arrow ("who hit whom") and animate the exact chip/HP deduction in real time.
3. **Beat 3 — Character clash cut**: cut to a tight animated shot of the two competitors as the shield shatters or the bluff lands.
4. **Beat 4 — Elimination stamp + referee post-mortem card**: mark the eliminated player on the standings and stamp a concise, witty referee autopsy card citing the exact fatal miscalculation from the match log.

## 3. Cold-traffic 0–15 s hook & mid-episode retention

- **Ban generic openings**: never start with *"Today we put N AIs into a room to see what happens..."*
- **0–14.5 s four-shot cold open**:
  1. `0.0–3.5 s`: arena visual anchor + an immediate high-impact clash frame.
  2. `3.5–7.5 s`: purely visual demonstration of how players get eliminated (zero dense text).
  3. `7.5–12.0 s`: host half-body cut-in posing a **zero-jargon binary bet** (*"Who walks out alive — the loudest bluffer at the table or the quietest sniper?"*).
  4. `12.0–14.5 s`: crisp title card (`<= 3.0 s`, continuous sound design, zero dead silence).
- **Cap opening rule explanation**: keep initial rule narration under **100 Chinese characters** (**65 English words**) — cover starting chips/HP, core win condition, and elimination cost, then start Round 1 before `1:10`. Explain secondary edge-case rules in 3 seconds right when they trigger.
- **Mid-episode anti-drop beats**:
  - Hard-cut away from long internal monologues with a sharp sound stop.
  - Pair overconfident boasts with immediate next-cut reversals.
  - Pull background music out for **0.5 s of dead silence** right before the decisive reveal.
  - End with a **35–40 s high-speed tactical board rewind** revealing the hidden chain of moves from Round 1 to the finale.

## 4. Character sheets, voices, and AI-video reliability gates

- **One consistent voice per competitor + one expressive host voice**: lock a distinct voice profile for each recurring competitor and use one warm, high-energy host voice for both on-camera commentary and off-screen narration (zero robotic news-anchor delivery; keep host pacing `<= 4.2` Chinese chars/sec or `<= 165` English WPM).
- **Audio first, lip-sync second**: generate expressive voice lines first, then drive character/avatar lip-sync directly from those audio clips. For internal thoughts (OS), film closed-mouth micro-expressions and layer the voice track in post.
- **Zero baked-in text inside AI image/video prompts**:
  - Generate clean, text-free 3D prop icons, tactical board backgrounds, and at least **2 distinct camera angles** of the main arena plus a separate waiting/eliminated gallery.
  - Composite all typography, chip counters, private-message banners, and subtitles in post-production. Keep nameplates and DM pop-ups in the **left safe zone** so faces are never covered.
- **Prevent multi-character face drift**:
  - Cap animated shots at **at most 2 visible faces in frame** (stage group tension through rapid 1-shot and 2-shot cuts rather than 6-person wide shots).
  - Use left-front + headless-front-outfit + back turnaround reference sheets when your video model copies heads too rigidly from front standing poses.
  - Reuse any single listener reaction angle at most **4 times** per episode, and never cut an already-eliminated competitor back into an active-player seat.

## 5. One-pass bilingual scripts, deterministic audit, and parallel blind review

See [references/script-audit-and-board-blueprint.md](references/script-audit-and-board-blueprint.md) for the step-by-step 20-minute episode SOP, the self-contained pre-review check script, and the 4-role blind-review prompts:

1. **Write synchronized bilingual scripts in one pass**: produce both the primary script and its localized sister script (e.g., idiomatic US English sharing the exact shot timings and text-free video clips), plus single-line box-free subtitles (`<= 15` Chinese visual chars or `<= 44` English chars per line, matching spoken words verbatim, zero cross-language character leakage).
2. **Run deterministic checks before human/agent review**: catch subtitle line-width overflows, speaking-rate spikes, lip-sync window violations, timeline gaps, and pronoun mismatches in seconds.
3. **Dispatch 4 fresh-context reviewers in parallel**:
   - *Cold-Read Viewer* (answers 7 comprehension questions blind, scripts only).
   - *Match-Log & Continuity Auditor* (verifies every chip change, turn order, private message timestamp, and post-mortem quote against raw logs and the cross-episode ledger).
   - *Dialogue & Localization Doctor* (checks cover-the-name distinctiveness and rewrites stiff literal translations into natural idioms).
   - *AI-VFX Producer & Comment-Section Red Team* (flags unfilmable multi-face prompts, missing reference plates, and logical nitpicks viewers would roast in comments).
4. **Tamper-evident hash seal**: fix all findings in one consolidated pass, verify with fresh readers until `fatal = 0`, and record SHA-256 hashes of the scripts and ledger before generating assets or spending video credits. Any later text edit invalidates the seal and requires a quick repair verification.
