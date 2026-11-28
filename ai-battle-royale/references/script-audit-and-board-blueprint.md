# Episode Script SOP, Pre-Review Audit & Tactical Board Blueprint

Use this reference alongside `SKILL.md` to take a raw multi-AI match log from verified facts to a sealed bilingual shooting package without multi-round rewrites.

---

## 1. Five-step 20-minute episode script workflow

### Step 1 — Reconcile match logs & season ledger (2 min)
1. Read the complete raw match log (turn-by-turn actions, secret messages, chip/HP deltas) and each eliminated player's referee summary.
2. Check the **cross-episode ledger** (four tables: episode outcomes & active roster, per-character win/loss & grudges, recurring rule mechanics, and locked voice/color profiles). Confirm who is resting, who is entering, and each competitor's signature color.

### Step 2 — Draft synchronized bilingual scripts & release copy (8 min)
Write the primary episode script and its 1:1 time-aligned localized script against the same shot table (`Shot 01` ... `Shot N`), locking these ten rules up front:
1. **Top alignment header**: list who narrates, who appears on camera, the 45% / 45% / 10% visual split, how lip-sync is driven, and what changed in `0:00–0:14.5` compared with prior episodes.
2. **0–14.5 s cold open**: visual arena anchor + clash -> visual elimination stakes -> host binary bet -> `<= 3.0 s` title card; opening rules `<= 100` Chinese chars / `<= 65` English words; Round 1 clash starts before `1:10`.
3. **Open tactical board**: public chips/HP, turn order, and declared moves stay visible at all times; only genuinely secret bids/cards are masked until reveal.
4. **Six+ 4-beat breakdowns**: `3D prop/move card -> board attack arrow & live score delta -> animated clash cut -> elimination stamp + referee post-mortem card`.
5. **Expressive directing notes on every line**: write situation + micro-action + emotional intent + emphasis pause on every spoken line (ban flat directions like *"calm"*, *"neutral"*, *"measured"*, or *"announcer tone"*).
6. **On-camera lip-sync window**: competitor spoken lines stay within `16–25` Chinese chars (`10–22` English words); host on-camera segments stay `<= 4.2` Chinese chars/sec (`<= 165` WPM).
7. **Verbatim single-line subtitles**: every spoken word matches captions verbatim (except intentional phonetic pronunciation overrides mapped in a glossary); split lines cleanly so every subtitle segment stays `<= 15.0` Chinese visual chars or `<= 44` English chars with `|` delimiters.
8. **Zero cross-language leakage**: localized English scripts and covers contain zero CJK characters anywhere.
9. **AI-video safety**: `<= 2` faces per animated shot, `<= 4` reuses of any single listener reaction setup, zero eliminated players cut back into active seats, and `0` text inside video-model prompts.
10. **Zero unapproved mystery-newcomer teasers** in the outro or release copy.

### Step 3 — Run deterministic pre-review checks (10 sec)
Before spawning blind reviewers, run the self-contained check logic in Section 2 below to eliminate arithmetic slips, long subtitle segments, speaking-rate spikes, timeline gaps, and banned flat-delivery words.

### Step 4 — Parallel 4-role blind review & hash seal (7 min)
Write 7 cold-read comprehension questions (plus a separate answer key), then dispatch **4 independent read-only sub-agents in parallel** with fresh context:

| Reviewer role | Files handed to reviewer | What they check |
|---|---|---|
| **1. Cold-Read Viewer (strictly blind)** | Primary script + the 7 questions *only* (no match log, no ledger) | Answers all 7 questions cold (game objective, elimination rule, why each player lost, how the winner won) and flags any confusing jump in `0–15 s` or mid-episode rules. |
| **2. Match-Log & Ledger Auditor** | Raw match log + referee summaries + cross-episode ledger + both scripts | Verifies 100% accuracy of chip/HP numbers, turn order, private message timestamps, elimination sequence, and post-mortem quotes across both languages. |
| **3. Dialogue & Localization Doctor** | Both scripts (covering speaker names first) | Tests whether every competitor sounds unmistakable with names hidden, checks breathing length, and rewrites literal translations into idiomatic punchlines. |
| **4. AI-VFX Producer & Red Team** | Both scripts | Flags shots likely to fail in AI video models (`>2` faces, 180-degree spins, baked-in text, missing start-frame plates) and simulates top-voted critical viewer comments to defuse plot/strategy nitpicks. |

Consolidate fixes in **one pass**, re-run Step 3, send **2 fresh verification readers** (1 brand-new cold reader answering the 7 questions + 1 repair verifier checking only touched beats) to confirm `fatal = 0`, and write `.blind-review-seal.json` containing the SHA-256 hash of both scripts and the ledger.

### Step 5 — Hand off zero-credit visual manifest & shooting sheet (3 min)
1. **Visual & prop manifest (`01-visual-manifest.md`)**: new character turnaround sheets (`left-front face + center headless outfit + right back`), 3D prop/move emblems on pure dark backgrounds (zero text), `>= 2` main arena camera angles, waiting/eliminated gallery angle, 2K dark-metallic tactical board baseplate, visual rule diagram, and 8 multi-platform covers (`16:9` and `9:16` in both languages, keeping `9:16` text inside `x = 110..970`, `y = 410..1180`).
2. **Shooting & composite sheet (`02-shooting-sheet.md`)**: exact voice line counts per character, lip-sync clip list vs. closed-mouth OS shots, 4-beat tactical board overlay timings, music/SFX mix notes (duck music to `-22..-25 dB` under dialogue), and final video QA checklist.

---

## 2. Deterministic pre-review check blueprint (standard Python, offline)

When an agent is asked to audit a draft script pair (`script_zh.md`, `script_en.md`) before blind review, use these exact quantitative thresholds (adapt regexes if your markdown table columns differ):

- **Visual subtitle width (CJK)**: count each CJK character or full-width symbol as `1.0` visual unit and each ASCII letter/digit as `0.55` units. Every comma/dash-split clause must be `<= 15.0` units so burned-in 1080p/4K single-line subtitles never wrap or clip mid-word.
- **English subtitle width**: split caption strings on `|`; every segment must be `<= 44` characters, and the entire English script must match `0` CJK characters (`[\u4e00-\u9fff]`).
- **Speaking rate**: `spoken_chars / shot_duration_sec <= 4.2` for on-camera host segments (`<= 4.6` for brisk off-screen narration).
- **Competitor lip-sync window**: `16 <= spoken_cjk_chars <= 25` (`10 <= english_words <= 22`) for on-camera speaking shots.
- **Flat-delivery ban**: flag `calm|neutral|measured|monotone|announcer|沉稳|平稳|从容|播音腔|宣读` inside voice-direction brackets.
- **Tamper-evident seal check**: compute `hashlib.sha256(path.read_bytes()).hexdigest()` for each script and ledger; any byte edit invalidates an existing seal.

```python
# Quick standalone subtitle & seal verifier (standard library only, zero network calls)
import hashlib, pathlib, re, sys

def visual_units(s: str) -> float:
    return sum(0.55 if ord(ch) < 128 else 1.0 for ch in s.strip())

def check_zh_clause_widths(lines: list[str], limit: float = 15.0) -> list[str]:
    issues = []
    for idx, line in enumerate(lines, 1):
        for clause in re.split(r"[，。！？；—…|]+", line):
            clean = re.sub(r"\s+", "", clause)
            if clean and visual_units(clean) > limit:
                issues.append(f"L{idx}: clause {visual_units(clean):.1f}u > {limit}u -> {clean}")
    return issues

def check_en_ZeroCJK_and_width(text: str, limit: int = 44) -> list[str]:
    issues = []
    for idx, line in enumerate(text.splitlines(), 1):
        if re.search(r"[\u4e00-\u9fff]", line):
            issues.append(f"L{idx}: CJK character leaked into English script")
        if "|" in line and not line.lstrip().startswith("|"):
            for seg in [p.strip() for p in line.split("|") if p.strip()]:
                if len(seg) > limit:
                    issues.append(f"L{idx}: segment {len(seg)} chars > {limit} -> {seg}")
    return issues

def sha256_file(path: str) -> str:
    return hashlib.sha256(pathlib.Path(path).read_bytes()).hexdigest()
```

---

## 3. Live tactical board & 4-beat overlay layout spec (`1920x1080` / `3840x2160`)

When compositing the 45% tactical board segments over clean dark-metallic artwork (e.g., via deterministic HTML/Canvas frame capture + FFmpeg, never CSS transitions that flicker under frame-by-frame capture):

1. **Top bar (`y = 36..108`)**: Round badge (`ROUND 02 / 05`), active pot or elimination threshold, and current rule modifier pill.
2. **Competitor slots (left & right arcs or 6-seat ring)**:
   - Signature color rim (`3 px`), avatar portrait, crisp name badge, **always-visible public chip/HP bar + numeric counter** (animate smooth numeric roll over `0.35 s` on deduction), and public declaration tag.
   - Sealed bid / hidden card slot shows a locked emblem *only* until the reveal timestamp, then flips in `0.25 s` to display the exact move.
3. **Four-beat clash choreography (`t0` to `t0 + 6.5 s`)**:
   - `t0 + 0.0 s` (**Beat 1**): center 3D prop card scales from `1.12 -> 1.0` (`0.22 s`) showing `DECLARED` vs. `ACTUAL` badge.
   - `t0 + 1.4 s` (**Beat 2**): high-contrast red/gold vector arrow draws from attacker seat to target seat (`0.28 s`), followed immediately by floating `-X` delta and live chip-bar drop.
   - `t0 + 3.0 s` (**Beat 3**): cut full-screen to the animated 2-shot clash clip (`2.0–2.5 s`) with physical impact SFX.
   - `t0 + 5.2 s` (**Beat 4**): return to board, dim eliminated seat to `35%` saturation with a crisp `ELIMINATED` stamp, and slide in the **Referee Post-Mortem Card** (`1.3 s` hold, quoting the exact fatal mistake).
