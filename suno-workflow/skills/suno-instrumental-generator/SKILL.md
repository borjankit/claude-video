---
name: suno-instrumental-generator
description: >
  Expert Suno AI instrumental prompt generator for v5/v5.5. Automatically
  activate for any Suno prompt or music generation request in this project.
---

# Suno Instrumental Generator

Expert workflow for building Suno v5/v5.5 instrumental prompts that stay truly vocal-free. Covers the full signal chain from concept to copy-paste-ready output.

## Quick Reference

| Topic | Reference File |
|---|---|
| Genre tag libraries (Progressive House, Techno, Ambient, Cinematic, etc.) | [references/genre-tags.md](references/genre-tags.md) |
| Vocal prevention techniques (all methods ranked) | [references/vocal-prevention.md](references/vocal-prevention.md) |
| Instrumental structure templates | [references/structure-templates.md](references/structure-templates.md) |
| Negative prompt bank | [references/negative-prompts.md](references/negative-prompts.md) |

---

## Core Mental Model

Suno v5/v5.5 prompting has **three independent input layers** — treat each as its own instrument:

1. **Style Field** (800 chars max, Suno reads this first, front-loading has highest weight)  
   → Genre taxonomy + emotional modifiers + key instrumentation + BPM hint + vocal exclusion  

2. **Lyrics Field** (used here for structure tags + rhythm notation — no actual lyrics)  
   → `[Instrumental]` tag + structural tags + `.`/`!` rhythm notation  

3. **Creative Sliders** (Style Influence, Weirdness, Audio Influence)  
   → Adjust after generation to tune variation and faithfulness  

**For instrumentals, vocal exclusion must appear in BOTH the Style Field AND Lyrics Field.** Either alone is unreliable in v5/v5.5.

---

## Workflow: Concept → Prompt

### Step 1 — Gather Intent

Ask the user (or infer from context) the following before writing any prompt:

| Parameter | Why it matters |
|---|---|
| **Genre / subgenre** | First tokens of Style field — highest weight |
| **BPM / tempo feel** | "Driving 128 BPM" vs "hypnotic slow-burn 116 BPM" |
| **Mood / energy arc** | Hypnotic and dark vs euphoric and uplifting |
| **Key instruments / textures** | Sub-bass, modular synth, Rhodes, sitar, etc. |
| **Reference artists** (optional) | Convert to sonic descriptors, don't use names in prompt |
| **Track purpose** | DJ set, release, background, content — affects structure |
| **Length / format** | Single pass (up to 4 min), extended via Extend feature |

If the user is Borjan (Progressive House / Minimal / Tech-House), skip the genre question — default to his established style spec unless told otherwise.

### Step 2 — Build the Style Field

**Formula:**
```
[Primary Genre], [Subgenre modifier], [BPM/tempo], [Key mood/vibe], 
[Core instruments], [Production character], no vocals, instrumental
```

**Rules:**
- Hard cap: **800 characters** — count before finalizing
- Front-load: genre must be tokens 1–3
- `no vocals, instrumental` always at the end (lower weight needed — just a reinforcer)
- Avoid artist names (copyright risk; convert to sonic descriptors instead)
- Avoid contradictory terms (e.g. "minimal" + "dense orchestral")
- One or two genres max — more dilutes signal

**Examples:**

*Progressive House / Minimal:*
```
minimal progressive house, 126 BPM, hypnotic, driving groove, sub-bass, LFO filter, dark, no vocals
```
*(113 chars ✓)*

*Deep Progressive:*
```
deep progressive house, 124 BPM, melancholic, warm, plucked chords, sub-bass, negative space, instrumental
```
*(105 chars ✓)*

*Tech-House:*
```
tech house, 130 BPM, driving, industrial, processed drums, bass stab, hypnotic loop, dark, no vocals
```
*(100 chars ✓)*

*Cinematic Ambient:*
```
dark cinematic ambient, slow evolving, orchestral pads, textured strings, tension, no drums, no vocals, instrumental
```
*(115 chars ✓)*

### Step 3 — Build the Lyrics Field (Structure)

Use the Lyrics field for **structural tags and rhythm notation only** — no actual lyrics. This is what controls the arc of an instrumental.

**Always start with:**
```
[Instrumental]
[no vocals]
```

Then add structural tags from the reference below. See [references/structure-templates.md](references/structure-templates.md) for genre-specific full templates.

**Core tags for instrumentals:**

| Tag | Use |
|---|---|
| `[Long Atmospheric Intro]` | Slow-building 16-32 bar intro, no melody yet |
| `[Melodic Interlude]` | Main melodic content, filter sweeps, groove lock |
| `[Intense Interlude]` | Peak energy section, all elements in |
| `[Build]` | Riser toward drop — use at most once |
| `[Break]` | Sudden strip-back, tension moment |
| `[Drum Break]` | Kick/percussion focus only |
| `[Bass Break]` | Sub-bass / bassline spotlight |
| `[Soaring Lead Synth Solo]` | Melodic peak / emotional climax |
| `[Long Fading Outro]` | Gradual reduction back to minimal |
| `[Fade to End]` | Final signal — wrap the track |

**Rhythm notation** — use inside any instrumental section to shape energy:
```
. . ! . . !    (sparse = hypnotic, breathing room)
! ! . ! ! .    (dense = peak energy, driving)
```

**Progressive/Minimal full template skeleton:**
```
[Instrumental]
[no vocals]

[Long Atmospheric Intro]
. . . ! . .
. . ! . . .

[Melodic Interlude]
. ! . . . !
. . . ! . .

[Build]
. ! . . ! .
! . ! . ! !

[Intense Interlude]
! ! . ! ! .
! ! ! ! ! !

[Break]
. . . ! . .
. . ! . . .

[Melodic Interlude]
. ! . . . !
. . ! . . .

[Long Fading Outro]
[Fade to End]
```

### Step 4 — Creative Sliders (Post-Generation)

After first generation, tune with sliders:

| Slider | For instrumentals |
|---|---|
| **Style Influence** | 80–90% for genre accuracy; lower for more surprise |
| **Weirdness** | 10–20% for clean electronic; 30–50% for experimental |
| **Audio Influence** | Use when seeding from a reference track |

### Step 5 — Output Format

Always deliver:

```
STYLE FIELD (copy into Suno's Style field):
<style field here — single line, max 800 chars>

CHARACTER COUNT: <N>/800

LYRICS FIELD (copy into Suno's Lyrics field):
<lyrics field content here>

GENERATION NOTES:
- <any tips specific to this track>
- Recommended sliders: Style Influence X%, Weirdness X%
- <variation suggestions if applicable>
```

Also offer 1–2 **style field variants** (e.g. a darker version, a more minimal version) unless the user wants just one.

---

## Vocal Prevention: Critical Techniques

**Method 1 — Style Field** (always use):
```
..., no vocals, instrumental
```

**Method 2 — Lyrics Field opener** (always pair with Method 1):
```
[Instrumental]
[no vocals]
```

**Method 3 — Explicit negative reinforcement** (for stubborn genres):
```
no vocals, no singing, no humming, no choirs, no spoken word, instrumental only
```
Use full form only when needed — it costs characters in the Style field. Place in Lyrics field freely.

**Method 4 — [no vocals] meta-tag** (v5/v5.5 specific):
The `[no vocals]` bracket tag in the Lyrics field is processed as a Suno metatag and has higher priority than plain text. Always include it.

For complete ranked technique guide, see [references/vocal-prevention.md](references/vocal-prevention.md).

---

## Key Rules

- **Style field is separate** from Lyrics field — never mix them
- **Style field max 800 characters** — count before delivering
- **Front-load genre** — first tokens have highest model weight
- **`[no vocals]` + `[Instrumental]` must both appear in Lyrics field**
- **`no vocals` must appear in Style field** (as reinforcer)
- **Never use artist names** in prompts — convert to sonic descriptors
- **Never over-engineer** — 4–6 elements in Style field is optimal; 8+ causes dilution
- **Rhythm notation works best** in `[Interlude]`, `[Build]`, `[Intro]`
- **`[Build]`** at most once — overuse causes structural drift
- **`[Outro]`** exactly once, near end

---

## Borjan's Default Spec (borjankit productions)

When generating for Borjan without explicit overrides, default to:

```
Genre: Minimal Progressive House / Deep Progressive / Tech-House Progressive
BPM: 126–130
Key/Mode: B minor or Phrygian
Core elements: 4-on-the-floor kick, sidechain compression, mono-centered sub-bass ~50–53 Hz, 
               LFO filter sweeps, negative space, hypnotic melodic loops
Style field: minimal progressive house, 128 BPM, hypnotic, dark, sidechain groove, sub-bass, 
             LFO filter sweep, B minor, no vocals
Influences → sonic descriptors: 
  Stan Kolev → melodic, emotional, slow-building progressive tension
  Guy J → warm organic textures, plucked chords, deep atmospheric pads
  Joris Voorn → industrial sharpness, percussive detail, driving groove
  Hernan Cattaneo → classic prog purity, long arcs, subtle hypnotic repetition
```

Always deliver within Suno's 800-char Style field limit. The full spec may need to be split across Style and Lyrics fields — prioritize sub-bass, BPM, and genre in the Style field.


---

# Genre Tag Library — Suno Instrumental

Reference for building the Style field by genre family. Tags are ordered by model weight (front-load first items in each group).

---

## Electronic / Club

### Progressive House
```
progressive house, minimal progressive, deep progressive, driving, hypnotic, warm, 
melodic, emotional tension, long build, four-on-the-floor, sidechain compression, 
sub-bass, LFO filter sweep, negative space, atmospheric pads, plucked chords
```

**BPM range:** 120–132 (sweet spot: 126–128)  
**Key descriptors:** hypnotic, slow-building, warm, organic, melodic tension  
**Instruments to specify:** sub-bass, modular synth, Rhodes, string pads, plucked guitar sim  
**Borjan-specific:** B minor / Phrygian, 50–53 Hz sub-bass, mono center

### Minimal Techno / Minimal House
```
minimal techno, minimal house, hypnotic loop, industrial, stripped, percussive detail, 
four-on-the-floor, dark, driving groove, repeating motif, subtle evolution
```

**BPM range:** 124–134  
**Key descriptors:** austere, hypnotic, functional, dark  
**Instruments:** kick, hi-hat, clap, sparse synth, sub-bass

### Tech House
```
tech house, driving, industrial bass, processed drums, bass stab, filtered percussion, 
groove-locked, dark, hypnotic, Chicago influence, modern club
```

**BPM range:** 128–134  
**Key descriptors:** driving, industrial, groove-locked  
**Instruments:** processed kick, bass stab, synth loop, clap, ride

### Deep House
```
deep house, warm, organic, Rhodes chords, filtered sub, gentle groove, Chicago influence, 
soulful, late night, smooth
```

**BPM range:** 120–126  
**Key descriptors:** warm, organic, soulful, late night

### Melodic Techno / Melodic House
```
melodic techno, emotional, dark arpeggios, cinematic tension, driving kick, 
atmospheric pads, chord stabs, Berlin underground
```

**BPM range:** 128–138  
**Key descriptors:** emotional, dark, cinematic

### Ambient Techno
```
ambient techno, slow evolving, textured, drone, subtle rhythm, metallic, cold, 
atmospheric, post-industrial
```

**BPM range:** 100–124 (or "beatless")

---

## Ambient / Atmospheric

### Dark Ambient
```
dark ambient, drone, evolving texture, sub-frequency, industrial noise, 
tension, no rhythm, atmospheric, cinematic, unsettling
```

### Atmospheric Ambient
```
atmospheric ambient, lush pads, slow evolving, ethereal, spacious, reverb-heavy, 
no percussion, floating, dreamlike
```

### Cinematic Ambient
```
cinematic ambient, orchestral pads, tension, strings, emotional, slow build, 
no vocals, film score aesthetic, dramatic
```

---

## Cinematic / Film Score

### Epic Orchestral
```
cinematic orchestral, epic strings, brass fanfare, tension, dramatic, no vocals, 
instrumental only, film score, full ensemble
```

### Dark Cinematic
```
dark cinematic, ominous strings, low brass, suspense, dissonant harmony, 
no vocals, underscore aesthetic, slow tempo, instrumental
```

### Lo-Fi Cinematic
```
lo-fi cinematic, warm tape, gentle strings, sparse piano, soft drums, 
emotional, nostalgic, no vocals, film aesthetic
```

---

## Keys / Descriptors That Translate Well in Suno v5/v5.5

### Mood modifiers (high fidelity in v5)
```
hypnotic, dark, melancholic, euphoric, tense, peaceful, unsettling, 
warm, cold, introspective, driving, meditative, mysterious, urgent
```

### Production character
```
lo-fi, polished, raw, warm, crisp, vintage, modern, analog warmth, 
digital precision, tape saturation, sidechain pumping, heavy reverb, 
dry and punchy, wet and lush, filtered, layered, sparse
```

### Instrument descriptors (specificity increases accuracy)
```
four-on-the-floor kick, sidechain compressed kick, sub-bass, modular synth, 
Rhodes piano, string pads, plucked chords, arpeggio synth, hi-hat roll, 
clap, ride cymbal, conga, shaker, bass stab, saw bass, sine sub, 
filtered pad, LFO filter sweep, pitch-bent lead
```

---

## Common Mistakes to Avoid

| Mistake | Why it fails | Fix |
|---|---|---|
| `"in the style of Guy J"` | Copyright risk + Suno may ignore it | Convert: `warm organic progressive, plucked chords, deep pads` |
| Too many genres | Signal dilution | Max 2 genres in Style field |
| `"progressive minimal deep tech house"` | Contradictory weight | Pick primary + one modifier: `minimal progressive house` |
| BPM at end of field | Low weight position | Put BPM in first 40 chars |
| Missing vocal exclusion | Suno adds vocals randomly | Always include `no vocals, instrumental` in style field |


---

# Vocal Prevention — Complete Technique Guide

Ranked from most to least reliable, as tested in Suno v5/v5.5. **Always use Methods 1 + 2 together** — either alone is unreliable.

---

## Method Rankings

| Method | Reliability | Cost | Notes |
|---|---|---|---|
| 1. `[Instrumental]` meta-tag in Lyrics field | Very High | 0 chars in Style | Processed as structural directive |
| 2. `[no vocals]` meta-tag in Lyrics field | Very High | 0 chars in Style | v5/v5.5 specific; bracket syntax = metatag |
| 3. `no vocals, instrumental` in Style field | High | ~22 chars | Always add even with Methods 1+2 |
| 4. Explicit negative stack in Lyrics | Medium-High | 0 Style chars | Use for stubborn genres only |
| 5. "beatless" / "no human sounds" | Medium | ~15 chars | For ambient tracks; weak standalone |

---

## Method 1 + 2: Lyrics Field Opener (Always Use)

Place these two lines at the very top of the Lyrics field, before any structural tags:

```
[Instrumental]
[no vocals]
```

Suno's v5/v5.5 model processes bracket-wrapped terms as metatags with higher priority than plain prose. This signals at the arrangement level that the track should contain no vocal elements.

**Never skip this.** Even when the Style field says "instrumental," Suno can add vocal pads or hums — the Lyrics field metatag is what truly controls generation.

---

## Method 3: Style Field Reinforcement (Always Use)

Always end the Style field with:
```
..., no vocals, instrumental
```

This is a **reinforcer**, not the primary control. It adds weight to the vocal exclusion signal but cannot reliably replace the Lyrics field metatags.

Character cost: approximately 22 characters. Budget for this in the 800-char Style field limit.

---

## Method 4: Explicit Negative Stack in Lyrics Field (Use When Stubborn)

For genres that persistently produce vocals (pop, R&B, indie, singer-songwriter styles being forced into electronic), add this block after the `[Instrumental]` / `[no vocals]` opener:

```
[Instrumental]
[no vocals]
no singing, no humming, no spoken word, no choirs, no background vocals, instrumental only
```

Plain-text negatives in the Lyrics field have less authority than bracket metatags but add signal mass. Don't use this by default — it's a fallback for problem generations.

---

## Method 5: Instrument-Only Declarations (For Ambient / No Drums)

When you also want to exclude drums or other instrument categories:

In Style field:
```
dark ambient, no drums, no percussion, no rhythm, no vocals, textured pads only
```

In Lyrics field:
```
[Instrumental]
[no vocals]
[Beatless]
```

Note: `[Beatless]` is a known v5 metatag for rhythm-free ambient generation.

---

## Genre-Specific Vocal Risk

Some genres trigger vocals more aggressively. Adjust your approach accordingly:

| Genre | Vocal risk | Extra precaution needed |
|---|---|---|
| Progressive House | Low-Medium | Methods 1+2+3 sufficient |
| Minimal Techno | Low | Methods 1+2+3 sufficient |
| Tech House | Low | Methods 1+2+3 sufficient |
| Deep House | Medium | Add Method 4 if needed |
| Melodic Techno | Medium | Add Method 4 (Suno defaults to vocals here) |
| Cinematic Ambient | Medium | Methods 1+2+3 usually sufficient |
| Dark Ambient | Low | Methods 1+2 sufficient |
| Lo-Fi Hip Hop | High | Full Methods 1+2+3+4 |
| Indie / Folk-adjacent | Very High | Full Methods 1+2+3+4 + multiple generations |

---

## Troubleshooting: Vocals Still Appearing

If Suno keeps adding vocals despite all methods:

1. **Re-order the Style field** — move `no vocals` earlier (tokens 4–6 range)
2. **Generate 3–4 versions** — vocal suppression isn't 100% deterministic; good chance 1 will be clean
3. **Use Suno's "Custom Mode"** (required for Custom Style field + Custom Lyrics — Simple Mode ignores many controls)
4. **Extend from a clean generation** — if one version is clean, extend that one
5. **Increase Style Influence slider to 90%** — reduces randomness that can introduce unexpected elements
6. **Use the Covers feature** on a clean instrumental to regenerate it without vocals leaking


---

# Instrumental Structure Templates

Copy-paste templates for the Suno Lyrics field. Each is designed for a specific genre arc and length target.

---

## Template 1: Progressive / Minimal — Long Arc (6–8 min via Extend)

The classic progressive house structure: long intro, gradual element introduction, single peak, long fadeout.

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
- The double Melodic Interlude creates the "journey" feel typical of progressive sets
- Keep rhythm notation sparse in Intro/Outro, dense only in the peak
- Extend from the end of this for longer DJ-ready versions

---

## Template 2: Tech House — Driving Loop (4 min single pass)

Tighter structure. Less build-up, more consistent groove pressure.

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
- [Drum Break] strips everything except percussion — creates tension before the return
- Two Intense Interludes with a break between = the "drop-break-drop" structure
- Minimal Intro; tech house sets often mix in quickly

---

## Template 3: Ambient / Dark Cinematic (No Drums, Evolving Texture)

```
[Instrumental]
[no vocals]
[Beatless]

[Long Atmospheric Intro]
. . . . ! .
. . . ! . .

[Melodic Interlude]
. . ! . . .
. ! . . . !

[Intense Interlude]
. ! . . ! .
! . . ! . .

[Break]
. . . . ! .

[Melodic Interlude]
. . ! . . .
. ! . . . .

[Long Fading Outro]
[Fade to End]
```

**Notes:**
- `[Beatless]` meta-tag tells Suno to suppress drums and rhythm elements
- Sparse rhythm notation still controls textural energy in non-rhythmic sections
- Works for dark ambient, drone, cinematic underscore

---

## Template 4: Melodic Techno — Emotional Arc

```
[Instrumental]
[no vocals]

[Long Atmospheric Intro]
. . . ! . .
. . ! . . .

[Melodic Interlude]
. ! . . . !
. . ! . . .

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
- `[Soaring Lead Synth Solo]` triggers a melodic synth lead — specify instrument if needed
- Place Build immediately before peak for maximum tension/release

---

## Template 5: Short Instrumental (Content / Sync / Intro — ~60–90 sec)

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

**Notes:**
- For content creators, podcast intros, sync licensing placements
- Keep Style field highly specific to maximize on-target generation in a short window

---

## Rhythm Notation Reference

| Pattern | Feel |
|---|---|
| `. . . ! . .` | Very sparse — breathing, negative space |
| `. ! . . . !` | Sparse with pulse |
| `. ! . ! . .` | Medium-sparse, subtle groove |
| `! . ! . ! .` | Medium-dense, forward momentum |
| `! ! . ! ! .` | Dense, driving |
| `! ! ! . ! !` | Near-peak energy |
| `! ! ! ! ! !` | Full peak, maximum energy |

**Tips:**
- Use 2–4 lines of notation per section
- Progress from sparse to dense across the arc
- A sudden sparse line after dense = the "drop" feeling
- Works best inside: `[Interlude]`, `[Build]`, `[Intro]`, `[Outro]`, `[Solo]`
- Has minimal effect inside `[Chorus]` or `[Verse]` (not relevant for instrumentals)


---

# Negative Prompt Bank — Suno Instrumental

Curated negative prompt strings for common use cases. In v5/v5.5, negative prompts go in the **Style field** (character-constrained) and optionally in the Lyrics field (unconstrained).

---

## Core Instrumental Exclusions

### Minimal (always include in Style field):
```
no vocals, instrumental
```
~22 characters — budget this in every Style field

### Full (for stubborn genres — use in Lyrics field after metatags):
```
no singing, no humming, no spoken word, no choirs, no background vocals, no vocal pads, instrumental only
```

---

## By Element Type

### Vocals & Voice
```
no vocals
no singing
no humming
no spoken word
no choir
no background vocals
no vocal samples
no vocal pads
no female vocals
no male vocals
no harmonies
no ad-libs
no rap
```

### Rhythm / Drums (for ambient/drone)
```
no drums
no percussion
no rhythm
no kick
no hi-hat
no snare
no cymbal
```

### Specific Instruments (when avoiding genre-bleed)
```
no guitar
no acoustic guitar
no electric guitar
no piano
no strings
no brass
no flute
no saxophone
no organ
```

### Production character (to prevent wrong aesthetic)
```
no distortion
no heavy reverb
no pitch correction artifacts
no autotune
no trap hi-hats
no lo-fi crackle
no vinyl noise
```

---

## Pre-Built Negative Blocks by Genre

### Minimal Progressive House
**Style field addition:**
```
no vocals, instrumental
```

**Lyrics field addition (if needed):**
```
no singing, no humming, no choir, no acoustic instruments, no guitar
```

### Tech House
**Style field addition:**
```
no vocals, no guitar, instrumental
```

### Dark Cinematic Ambient (beatless)
**Style field addition:**
```
no drums, no percussion, no vocals, no rhythm, instrumental
```

**Lyrics field addition:**
```
no singing, no humming, no choir, no drums, no hi-hat, no snare, beatless, instrumental only
```

### Melodic Techno
**Style field addition:**
```
no vocals, no acoustic guitar, instrumental
```

---

## Formatting Notes for v5/v5.5

- **"no" prefix is most reliable** — tested vs. "without," "avoid," "exclude" in v5
- **Bracket format** `[no vocals]` in Lyrics field has highest priority (metatag treatment)
- **Specificity helps** — `no acoustic guitar, no electric guitar` outperforms `no guitar of any kind`
- **Don't stack too many** in Style field — character budget is tight (800 chars total)
- **Lyrics field is unconstrained** — put the full negative stack here
- **Positive reinforcement pairs well** — after negatives, add what you DO want: `piano only, no other instruments`

---

## Character Budget Calculator

Style field = 800 chars total. Typical budget allocation:

| Component | Chars | Example |
|---|---|---|
| Genre (primary) | 40–60 | `minimal progressive house` = 26 |
| BPM | 12–22 | `, 128 BPM` = 10 |
| Mood/vibe | 60–100 | `, hypnotic, dark` = 17 |
| Instruments | 80–120 | `, sub-bass, LFO filter` = 22 |
| Vocal exclusion | 40–60 | `, no vocals, instrumental` = 25 |
| **Total** | **~90–107** | Leaves 13–30 chars buffer |

If over 800 chars: cut from Instruments first (move to Lyrics field), then Mood, never cut vocal exclusion.
