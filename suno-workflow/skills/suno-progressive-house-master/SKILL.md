---
name: suno-progressive-house-master
description: >
  Master skill for Progressive House, Minimal Progressive, Deep Progressive, and Tech-House Progressive instrumental prompts for Suno AI v5/v5.5. Automatically activate for any Suno prompt or music generation request in this project. Combines genre depth (BORO), platform discipline (suno-prompt-specialist), and arrangement architecture (suno-song-structure). Defaults to Borjan's production spec — B minor / Phrygian, 126-130 BPM, 50-53 Hz sub-bass, sidechain compression, hypnotic melodic loops, negative space, four-on-the-floor kick. Dual-field vocal prevention. Delivers copy-paste-ready Style Field, Exclude Styles box, and Lyrics Field with character count and slider recommendations.
license: CC0
metadata:
  author: borjankit productions
  version: "1.0.0"
  base-skills: suno-instrumental-generator (BORO), suno-prompt-specialist, suno-song-structure
  category: music
  tags: suno, progressive-house, minimal-progressive, tech-house, instrumental, prompt-engineering, v5, v5.5

---

# Suno Progressive House Master
### borjankit productions · v5/v5.5 · Unified Prompt Engineering Skill

Master skill for generating professional instrumental Progressive House prompts in Suno AI v5/v5.5.
Built from three source skills: BORO (genre depth), suno-prompt-specialist (platform discipline),
and suno-song-structure (arrangement architecture).

---

## Core Mental Model

Suno v5/v5.5 has **three independent input layers** — treat each as its own instrument:

| Layer | Field | What it controls | Limit |
|---|---|---|---|
| 1 | **Style Field** | Genre taxonomy + mood + instruments + BPM + vocal exclusion | 800 chars (Advanced Mode) |
| 2 | **Exclude Styles** | Genre drift prevention + instrument blocking | 180–200 chars |
| 3 | **Lyrics Field** | Structural tags + rhythm notation + vocal metatags | Unconstrained |

**For instrumentals: vocal exclusion must appear in BOTH the Style Field AND the Lyrics Field.**
Either alone is unreliable in v5/v5.5.

---

## Borjan's Default Spec — borjankit productions

When generating without explicit overrides, **skip all genre/BPM questions** and default to:

```
Genre:         Minimal Progressive House / Deep Progressive / Tech-House Progressive
BPM:           126–130 (sweet spot: 128)
Key / Mode:    B minor or Phrygian
Sub-bass:      Mono-centered, ~50–53 Hz
Core elements: 4-on-the-floor kick, sidechain compression, LFO filter sweeps,
               negative space, hypnotic melodic loops, atmospheric pads
Production:    Dark, hypnotic, late-night warehouse, underground club aesthetic
```

### Reference Artist → Sonic Descriptor Translations

**Never use artist names in Suno prompts.** Convert to sonic descriptors only:

| Artist | Sonic Descriptor for Suno |
|---|---|
| Stan Kolev | melodic, emotional, slow-building progressive tension |
| Guy J | warm organic textures, plucked chords, deep atmospheric pads |
| Joris Voorn | industrial sharpness, percussive detail, driving groove |
| Hernan Cattaneo | classic prog purity, long arcs, subtle hypnotic repetition |
| Henry Saiz | deep organic textures, emotional build, warm harmonic depth |
| John Digweed | driving momentum, layered groove, dark hypnotic progression |
| Yotto | melodic hooks, emotional peaks, warm progressive energy |

---

## Mode Detection — Always Establish First

**Ask which mode on the first prompt of a session**, unless already specified:

| Mode | Description | Style Limit | Has Exclude Box |
|---|---|---|---|
| **Simple Mode** | One combined box. No separate Exclude or Lyrics. | 3,000 chars | No |
| **Advanced Mode** | Separate Style + Exclude + Lyrics boxes. | 800 chars | Yes |
| **Studio Mode** | Single instrument/element only. Ask clarifying questions first. | 1,000 chars | Yes |

**Recommended for borjankit productions: Advanced Mode.** It gives full control over all three boxes.

**Remember the mode for the entire session.** If the user switches, apply the new mode immediately.

---

## Step-by-Step Workflow: Concept → Copy-Paste Output

### Step 1 — Establish Mode + Override Intent

- Ask mode if not specified
- Check if Borjan is overriding any defaults (different BPM, different subgenre, experimental direction)
- If no overrides: apply Borjan's Default Spec directly and proceed

### Step 2 — Build the Style Field

**Formula:**
```
[Primary Genre], [Subgenre modifier], [BPM], [Key mood/vibe],
[Core instruments], [Production character], no vocals, instrumental
```

**Rules:**
- Hard cap: **800 characters** — count before finalizing
- **Front-load genre** — tokens 1–3 must be the genre. BPM in first 40 chars after genre.
- `no vocals, instrumental` always at the end of the Style Field (reinforcer role)
- Max 2 genres — more dilutes the signal
- Never use artist names — convert to sonic descriptors (see table above)
- No contradictory terms (e.g. "minimal" + "dense layered orchestral")
- Use **hybrid format** by default: tag-dense content with light connective prose
  — "locks in tight with," "cuts through with," "sits under" — not a bare comma list

**Hybrid format example (Progressive House):**
```
Minimal progressive house at 128 BPM, hypnotic and dark. Four-on-the-floor kick locks in
tight with sidechain-pumping sub-bass. LFO filter sweep sits under warm atmospheric pads.
Plucked chord motif evolves slowly. B minor, negative space, late-night underground feel.
No vocals, instrumental.
```
*(~230 chars ✓)*

**Anti-Fluff Rule:** Never use "vibe of," "reminiscent of," "atmosphere of," "with a touch of,"
"the soundtrack for," "evocative of." Suno responds to specifics. Write what it IS, not what it resembles.

**Genre Specificity Rule:** Always pair a parent genre with a specific subgenre.
`Progressive House, Minimal Progressive` — not just `Progressive House`.

### Step 3 — Build the Exclude Styles Box (Advanced Mode)

Generate by default in Advanced Mode. Target 180–200 characters.
Purpose: block genre drift, unwanted instruments, production artifacts.

**Standard borjankit Exclude block:**
```
No vocals, no singing, no guitar, no acoustic instruments, no pop melody,
no major key, no strings, no brass, no lo-fi artifacts, no cinematic swells
```
*(~136 chars ✓ — adjust to reach 180–200)*

**Expand for subgenre-specific risks:**

| Subgenre | Add to Exclude |
|---|---|
| Minimal Progressive | + no complex melody, no busy arrangement |
| Deep Progressive | + no harsh industrial elements |
| Tech-House Progressive | + no acoustic guitar, no pop chord progression |

### Step 4 — Build the Lyrics Field (Structure + Vocal Prevention)

**Always open the Lyrics field with these two lines — never skip:**
```
[Instrumental]
[no vocals]
```

These are processed as **metatags** with higher priority than plain text in v5/v5.5.
The Lyrics Field metatag is what truly controls vocal generation — the Style Field is only a reinforcer.

Then add structural tags and rhythm notation. See Structure Templates section below.

**Stack multiple cues per section with `|`:**
```
[Long Atmospheric Intro | dark | hypnotic]
. . . ! . .
```

### Step 5 — Deliver Output

Always deliver in this format, code-blocked for copy-paste:

```
Optimized for Suno — Advanced Mode

─── STYLE FIELD ──────────────────────────────
[style field — single paragraph, max 800 chars]

CHARACTER COUNT: XX/800

─── EXCLUDE STYLES ───────────────────────────
[exclude block — 180–200 chars]

─── LYRICS FIELD ─────────────────────────────
[Instrumental]
[no vocals]

[section tags + rhythm notation]

─── GENERATION NOTES ─────────────────────────
- Recommended sliders: Style Influence XX%, Weirdness XX%
- [any track-specific tips]
- [variation suggestions]
```

Always offer **1–2 style field variants** (e.g. darker version, more minimal version) after the main output.

---

## Contamination Words — Always Avoid

These words trigger unintended Suno behavior. **Never use in Style Field** unless the effect is explicitly wanted.

**Live-recording triggers** — forces concert/live sound:
`live`, `arena`, `crowd`, `stadium`, `concert`, `unplugged`

**Acoustic trigger** — defaults Suno to acoustic guitar regardless of context:
`acoustic`

**The rule applies to compound forms.** `live-style`, `live-tracked`, `acoustic-feel`,
`semi-acoustic` — all contaminated. The root word triggers regardless of suffix.

**Workarounds:**
- Instead of `acoustic guitar` → write `nylon-string guitar` or `fingerpicked guitar`
- Instead of `live energy` → write `tight, punchy band performance`
- Instead of `live drums` → write `real drum kit` or `studio drum performance`

---

## Vocal Prevention — Complete Method Ranking

Always use Methods 1 + 2 + 3 together for Progressive House. Either alone is unreliable.

| Method | Reliability | Where | Notes |
|---|---|---|---|
| 1. `[Instrumental]` tag in Lyrics Field | Very High | Lyrics Field top | Structural directive — processed first |
| 2. `[no vocals]` tag in Lyrics Field | Very High | Lyrics Field top | v5/v5.5 metatag — bracket syntax = high priority |
| 3. `no vocals, instrumental` in Style Field | High | Style Field end | Reinforcer — always include |
| 4. Explicit negative stack in Lyrics Field | Medium-High | After metatags | Fallback for stubborn generations only |
| 5. `[Beatless]` tag | Medium | Lyrics Field | For ambient/no-drums tracks only |

**Vocal risk by genre:**

| Genre | Risk | Protocol |
|---|---|---|
| Minimal Progressive | Low-Medium | Methods 1+2+3 sufficient |
| Tech House | Low | Methods 1+2+3 sufficient |
| Deep Progressive | Medium | Methods 1+2+3, add Method 4 if needed |
| Deep House | Medium | Methods 1+2+3, add Method 4 if needed |
| Melodic Techno | Medium | Add Method 4 by default |

**Method 4 — Explicit negative stack (use in Lyrics Field when vocals persist):**
```
[Instrumental]
[no vocals]
no singing, no humming, no spoken word, no choirs, no background vocals, no vocal pads, instrumental only
```

**Troubleshooting — vocals still appearing:**
1. Re-order Style Field — move `no vocals` to tokens 4–6 range
2. Generate 3–4 versions — suppression is not 100% deterministic
3. Use Custom Mode (Advanced) — Simple Mode ignores many controls
4. Extend from a clean generation — if one version is clean, extend only that
5. Increase Style Influence slider to 90% — reduces randomness
6. Use Covers feature on a clean instrumental to regenerate without vocal leak

---

## MAX MODE

If Borjan says "Max Mode", "MAX," or similar, prepend this block to the **top of the Style Field**:

```
[Is_MAX_MODE: MAX](MAX)
[QUALITY: MAX](MAX)
[REALISM: MAX](MAX)
[REAL_INSTRUMENTS: MAX](MAX)
```

Also prepend `///*****///` to the very top of the Lyrics Field content.

---

## Structure Templates — Progressive House

All templates begin with the mandatory vocal prevention opener. Copy-paste into Suno's Lyrics Field.

---

### Template 1 — Minimal Progressive / Long Arc (6–8 min via Extend)

The classic progressive house journey: slow intro, gradual element introduction, single emotional peak, long descent.

```
[Instrumental]
[no vocals]

[Long Atmospheric Intro]
. . . ! . .
. . ! . . .
. ! . . . .

[Melodic Interlude]
. ! . . . !
. . . ! . .
. . ! . . .

[Build]
. ! . . ! .
! . ! . ! .
! ! . ! ! .

[Intense Interlude]
! ! . ! ! .
! ! ! . ! !
! ! ! ! ! !

[Break]
. . . ! . .
. . ! . . .

[Melodic Interlude]
. ! . . . !
. . ! . . .

[Long Fading Outro]
. . . ! . .
. . ! . . .
. ! . . . .

[Fade to End]
```

**Notes:**
- Double Melodic Interlude = the "journey" feel characteristic of progressive sets
- `[Build]` at most once — overuse causes structural drift
- Extend from the `[Fade to End]` for DJ-ready longer versions
- Sparse rhythm notation in Intro/Outro; dense only at the peak

---

### Template 2 — Deep Progressive / Emotional Arc

Warmer, more melodic. Adds a Soaring Lead Synth moment as the emotional peak rather than pure energy.

```
[Instrumental]
[no vocals]

[Long Atmospheric Intro]
. . . ! . .
. . ! . . .

[Melodic Interlude]
. ! . . . !
. . ! . . .
. . . ! . .

[Soaring Lead Synth Solo]
! . . ! . .
! . ! . ! .

[Build]
! . ! . ! .
! ! . ! ! .
! ! ! . ! !

[Intense Interlude]
! ! ! ! ! .
! ! . ! ! !

[Break]
. . . ! . .
. . ! . . .

[Melodic Interlude]
. ! . . . !
. . ! . . .

[Long Fading Outro]
[Fade to End]
```

**Notes:**
- `[Soaring Lead Synth Solo]` triggers a melodic synth lead — most effective in Deep Progressive
- Place `[Build]` immediately before the Intense Interlude for maximum tension/release
- Works well with Guy J / Henry Saiz sonic descriptors

---

### Template 3 — Tech-House Progressive / Driving Loop (4 min single pass)

Tighter structure. Less build-up, more consistent groove pressure. Faster mix-in for DJ sets.

```
[Instrumental]
[no vocals]

[Atmospheric Intro]
. . ! . . !
. ! . . ! .

[Intense Interlude]
! ! . ! ! .
! . ! ! . !
! ! . ! ! .

[Break]
. ! . . . !
. . . ! . .

[Intense Interlude]
! ! . ! ! !
! ! ! . ! !

[Drum Break]

[Intense Interlude]
! ! . ! ! .
! ! ! ! . !

[Short Fading Outro]
[Fade to End]
```

**Notes:**
- `[Drum Break]` strips everything except percussion — creates tension before the return
- Drop-break-drop structure is the signature of driving tech house
- Minimal intro — tech house sets mix in quickly
- Works well with Joris Voorn sonic descriptors

---

### Template 4 — Hypnotic Minimal / Stripped Loop (Single Pass ~4 min)

Most minimal structure. For tracks where the groove IS the content — no major peak, just relentless hypnotic evolution.

```
[Instrumental]
[no vocals]

[Long Atmospheric Intro]
. . . ! . .
. . ! . . .
. ! . . . .

[Melodic Interlude]
. ! . . . !
. . . ! . .

[Bass Break]

[Melodic Interlude]
. ! . . . !
. . ! . . .
. . . ! . .

[Break]
. . . ! . .

[Melodic Interlude]
. ! . . . !
. . ! . . .

[Long Fading Outro]
[Fade to End]
```

**Notes:**
- `[Bass Break]` spotlights the sub-bass / bassline alone — unique to this template
- No `[Build]` or `[Intense Interlude]` — the energy is in the loop itself
- Works best with Hernan Cattaneo / classic prog purity sonic descriptors
- Rhythm notation stays sparse throughout — negative space is the feature

---

### Template 5 — Short Instrumental / Intro Clip (~60–90 sec)

For content use, social clips, previews, or testing a prompt concept quickly.

```
[Instrumental]
[no vocals]

[Short Atmospheric Intro]
. . ! . . !

[Melodic Interlude]
! . . ! . .
! ! . ! . !

[Short Fading Outro]
[Fade to End]
```

---

## Rhythm Notation Reference

Use `.` (soft/space/rest) and `!` (accent/energy/hit) inside instrumental sections.
Works best in: `[Interlude]`, `[Build]`, `[Intro]`, `[Outro]`, `[Solo]`.
Use 2–4 lines per section. Progress from sparse to dense across the arc.

| Pattern | Feel |
|---|---|
| `. . . ! . .` | Very sparse — breathing, negative space |
| `. ! . . . !` | Sparse with pulse |
| `. ! . ! . .` | Medium-sparse, subtle groove |
| `! . ! . ! .` | Medium-dense, forward momentum |
| `! ! . ! ! .` | Dense, driving |
| `! ! ! . ! !` | Near-peak energy |
| `! ! ! ! ! !` | Full peak, maximum energy |

**Key techniques:**
- A sudden sparse line after dense = the "drop" feeling
- Progress line-by-line within a section for micro-build
- Match notation density to the emotional intent — Minimal Progressive stays sparse, Tech House stays dense

---

## Genre Tag Library — Progressive House Family

Ordered by model weight. Front-load first items in the Style Field.

### Minimal Progressive House
```
minimal progressive house, hypnotic, driving groove, four-on-the-floor,
sidechain compression, sub-bass, LFO filter sweep, negative space,
atmospheric pads, dark, B minor
```
**BPM:** 126–128 | **Key:** B minor / Phrygian | **Sub-bass:** 50–53 Hz mono center

### Deep Progressive House
```
deep progressive house, warm, organic, plucked chords, deep atmospheric pads,
emotional tension, slow build, sub-bass, filtered groove, melancholic,
negative space, late night
```
**BPM:** 124–128 | **Key:** B minor | **Character:** warm, emotional, organic

### Tech-House Progressive
```
tech house, progressive, driving, industrial bass, processed drums,
bass stab, filtered percussion, groove-locked, dark, hypnotic, sidechain,
four-on-the-floor, modern club
```
**BPM:** 128–132 | **Character:** driving, industrial, groove-locked

### Minimal Techno (adjacent)
```
minimal techno, hypnotic loop, industrial, stripped, percussive detail,
four-on-the-floor, dark, driving groove, repeating motif, subtle evolution
```
**BPM:** 126–134

### Melodic Techno (adjacent)
```
melodic techno, emotional, dark arpeggios, cinematic tension, driving kick,
atmospheric pads, chord stabs, Berlin underground
```
**BPM:** 128–138

---

## Pre-Built Style Field Prompts — Ready to Use

Copy and adjust character count before pasting.

**Minimal Progressive — Default borjankit:**
```
minimal progressive house, 128 BPM, hypnotic, dark. Four-on-the-floor kick locks in tight
with sidechain-pumping sub-bass. LFO filter sweep sits under warm atmospheric pads.
B minor, negative space, underground club. No vocals, instrumental.
```
*(~208 chars ✓)*

**Deep Progressive — Emotional Arc:**
```
deep progressive house, 126 BPM, melancholic, warm. Plucked chord motif evolves slowly
over filtered sub-bass. Atmospheric pads build gentle tension. Organic textures,
negative space, late-night feel. B minor. No vocals, instrumental.
```
*(~224 chars ✓)*

**Tech-House Progressive — Driving:**
```
tech house progressive, 130 BPM, driving, dark. Industrial bass stab locks in tight with
processed four-on-the-floor kick. Filtered percussion cuts through sidechain groove.
Hypnotic loop, modern club. No vocals, instrumental.
```
*(~215 chars ✓)*

**Hypnotic Minimal — Stripped:**
```
minimal progressive house, 127 BPM, hypnotic, stripped. Mono sub-bass centered at 50 Hz.
Sparse hi-hat pattern breathes around four-on-the-floor kick. LFO filter sweep on pad.
Phrygian mode, maximum negative space. No vocals, instrumental.
```
*(~230 chars ✓)*

---

## Negative Prompt Bank

### Style Field (always include — minimal form):
```
no vocals, instrumental
```
~22 characters — never omit.

### Standard borjankit Exclude Styles block:
```
No vocals, no singing, no humming, no guitar, no acoustic instruments,
no pop melody, no major key, no strings, no brass, no lo-fi crackle
```
*(~145 chars — add subgenre-specific items to reach 180–200)*

### Extended form (Lyrics Field — use when vocals persist):
```
no singing, no humming, no spoken word, no choirs, no background vocals,
no vocal pads, no harmonies, no rap, instrumental only
```

### By element type — pick as needed:

**Vocals:**
`no vocals, no singing, no humming, no spoken word, no choir, no background vocals, no vocal pads`

**Genre drift prevention:**
`no pop melody, no major key, no happy chord progression, no cinematic swells, no orchestral strings`

**Wrong instruments:**
`no guitar, no acoustic guitar, no electric guitar, no piano, no brass, no flute, no saxophone`

**Wrong production character:**
`no distortion, no autotune, no trap hi-hats, no lo-fi crackle, no vinyl noise, no pitch artifacts`

---

## Character Budget Calculator

Style Field = 800 chars total. Typical budget allocation for borjankit prompts:

| Component | Chars | Example |
|---|---|---|
| Genre (primary + subgenre) | 40–60 | `minimal progressive house` = 26 |
| BPM | 10–20 | `, 128 BPM` = 10 |
| Mood / vibe | 40–80 | `, hypnotic, dark` = 17 |
| Instruments + production | 100–180 | `, sub-bass, LFO filter sweep, sidechain` = 38 |
| Key / mode | 15–25 | `, B minor` = 9 |
| Connective prose | 60–120 | hybrid format sentences |
| Vocal exclusion | 22–25 | `, no vocals, instrumental` = 25 |
| **Typical total** | **~250–400** | Leaves large buffer for detail |

If over 800 chars: cut from production detail first (move to Lyrics Field), then mood adjectives.
**Never cut vocal exclusion.**

---

## Iteration Protocol — Diagnosing Failed Generations

When a generation does not match expectations, identify which layer failed before rewriting everything:

| Symptom | Layer | Fix |
|---|---|---|
| Wrong genre feel | Style Field — genre tokens | Move genre to tokens 1–3; be more specific |
| Wrong BPM / tempo | Style Field — BPM position | Move BPM to first 40 chars after genre |
| Vocals appearing | Lyrics Field metatags | Strengthen Methods 1+2; add Method 4 |
| Wrong energy arc | Lyrics Field — structure | Revise rhythm notation density progression |
| Wrong instruments | Style Field — instrument tokens | Be more specific; add to Exclude if needed |
| Abrupt ending | Lyrics Field | Add `[Outro]` + `[Fade to End]` before Extend |
| Track too short | Structure | Add sections; use Extend from clean generation |
| Structural drift | Too many `[Build]` tags | Max 1 `[Build]`; use `[Interlude]` instead |
| Genre bleeding | Exclude Styles | Expand Exclude block for specific contamination |
| Vocal risk still high | Genre choice | Add Method 4 full stack to Lyrics Field |

**Always adjust only the failing layer — not the entire prompt.**

---

## Slider Recommendations (Post-Generation)

| Slider | Setting | When |
|---|---|---|
| **Style Influence** | 80–90% | For genre accuracy; standard borjankit sessions |
| **Style Influence** | 65–75% | For more variation / surprise while staying in genre |
| **Weirdness** | 10–20% | Clean electronic — Minimal/Deep Progressive |
| **Weirdness** | 25–40% | Experimental texture — Melodic Techno / Dark edges |
| **Audio Influence** | Variable | Only when seeding from a reference track |

---

## Common Mistakes — Quick Reference

| Mistake | Why it fails | Fix |
|---|---|---|
| `"in the style of Guy J"` | Artist name — filtered or ignored | Use: `warm organic progressive, plucked chords, deep pads` |
| `"progressive minimal deep tech house"` | Contradictory weight — signal dilution | Pick one primary: `minimal progressive house` |
| BPM at end of Style Field | Low weight position | Put BPM in first 40 chars after genre |
| Missing `[Instrumental]` + `[no vocals]` | Suno adds vocals randomly | Always open Lyrics Field with both |
| More than 2 genres | Signal dilution | Max 2 genres in Style Field |
| Multiple `[Build]` tags | Structural drift | Max 1 `[Build]` per track |
| Contamination words in Style Field | Unintended sonic behavior | See Contamination Words section |
| Empty Lyrics Field for instrumental | Reduced structural control | Always populate with tags + rhythm notation |
| Vague descriptors: "nice vibe" | Suno ignores them | Write specifics: `128 BPM, sidechain compression` |

---

## Output Behavior Rules

- **Open every response with:** `Optimized for Suno`
- **Be direct** — deliver the prompt, not an explanation of how it was built
- **Always include character count** for Style Field
- **Always include slider recommendations**
- **Always offer 1–2 variants** unless user requests exactly one
- **For iteration:** apply feedback, output revised prompt with minimal commentary
- **Do not mention internal skill files** unless the user asks
- **Borjan sessions:** skip genre/BPM questions — default spec applies unless overridden

---

## Quick-Start — One Session, Zero Friction

For a standard borjankit productions session with no overrides:

**Step 1:** Confirm Advanced Mode (or assume it)
**Step 2:** Select template (default: Template 1 — Minimal Progressive Long Arc)
**Step 3:** Select pre-built Style Field (default: Minimal Progressive — Default borjankit)
**Step 4:** Build Exclude Styles block (default: standard borjankit block)
**Step 5:** Deliver formatted output with character count, sliders, and 1 variant

Total time from request to copy-paste output: one response.