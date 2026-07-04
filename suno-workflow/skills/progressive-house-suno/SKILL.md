---
name: progressive-house-suno
description: >
  Generates professional Progressive House prompts for Suno AI, tuned to the
  sonic signature of a real reference track ("You Feel Me"). Automatically
  activate for any Suno prompt or music generation request in this project.
metadata:
  audio_reference: You_Feel_Me.mp3
  analyzed_bpm: 129
  analyzed_key: G major
  version: 1.0.0
---

# Progressive House Suno Prompt Engineer

Generates precise Suno AI prompts for Progressive House music, calibrated from acoustic analysis of a reference Progressive House track.

---

## Reference Track DNA

Extracted from audio analysis of *You Feel Me* (Suno-generated, 2026):

| Property | Value | Implication |
|---|---|---|
| BPM | ~129 | Classic prog house tempo — steady, hypnotic |
| Key | G major | Bright, uplifting harmonic space |
| Top chord tones | G, G#, F# | Slightly ambiguous — tension/release potential |
| Sub-bass weight | 70% of spectrum | Deep, floor-shaking kick and rumble |
| Dynamic arc | Builds to peak at ~116s | Classic 2-min build structure |
| Onset density | 5.35 transients/sec | High rhythmic detail — lots of hats/percussion layers |
| H/P ratio | 2.36 | Harmonic-dominant — synths carry the track, not just drums |
| Spectral peak (drop) | 2622 Hz | Bright, cutting synth leads in the drop |
| Spectral intro | 1691 Hz | Warmer, darker texture at the start |

**Genre fingerprint:** Deep sub-bass foundation + evolving harmonic synths + high transient density + long brightness arc from dark intro to bright climax.

---

## Progressive House Anatomy

### The 5-Phase Structure (4-6 min track)

```
[Intro] → [Build] → [Drop/Peak] → [Breakdown] → [Second Drop / Outro]
```

| Phase | Timing | Character | Suno Tags |
|---|---|---|---|
| Intro | 0–45s | Dark, minimal, establish groove | `[Intro]` |
| Build | 45–90s | Rising synths, filter opens, tension | `[Build-Up]` |
| Drop | 90–150s | Full energy, lead synth unleashed | `[Drop]` or `[Chorus]` |
| Breakdown | 150–210s | Strip back, emotional, melodic | `[Breakdown]` or `[Bridge]` |
| Second Drop / Outro | 210s+ | Return to peak, then fade | `[Drop]` `[Outro]` `[End]` |

---

## The Prompt Formula

### Style Box Structure (max ~200 chars for best results)

```
Progressive house, [BPM] BPM, [key/mode]. [Lead synth descriptor]. [Bass/kick descriptor]. [Atmosphere]. [Energy arc]. [Production quality].
```

### Core Vocabulary Bank

**Genre tags (use 1–2):**
- `progressive house` — the foundation
- `melodic progressive house` — more emotional, chord-driven
- `melodic techno` — darker, deeper groove
- `deep progressive house` — hypnotic, long builds
- `festival progressive house` — big drops, crowd energy

**BPM range:** 124–132 (sweet spot: 128–129)

**Lead synth descriptors:**
- `soaring supersaw lead` — classic prog house
- `lush pluck synth melody` — more melodic, emotional
- `evolving saw wave lead with filter sweep` — cinematic build
- `warm analog lead with vibrato` — organic, soulful
- `stacked chord synths with slow attack` — euphoric pads
- `glassy bell-like synth lead` — ethereal, bright

**Bass/kick descriptors:**
- `punching four-on-the-floor kick` — essential backbone
- `deep sub bass with rolling groove` — floor-shaking
- `sidechain pumping bass` — signature prog house breathing
- `driving kick and tight snare` — precise, energetic
- `filtered bass line that opens through the track` — dynamic

**Atmospheric layers:**
- `evolving synth pads` — texture and depth
- `long reverb tails` — spacious, emotional
- `atmospheric risers and sweeps` — tension building
- `lush string-like synth pads` — orchestral warmth
- `subtle vocal chops` — human element
- `arpeggiated synth patterns` — hypnotic detail
- `white noise sweeps` — classic DJ build
- `reversed cymbal swells` — anticipation

**Energy arc phrases:**
- `building from dark and minimal to euphoric climax`
- `slow filter open over 4 bars leading to drop`
- `tension and release structure with breakdown at midpoint`
- `gradual energy ascent with dramatic peak`
- `intro to peak to emotional breakdown`

**Production quality:**
- `studio quality, wide stereo, punchy mix`
- `festival-ready mastering, deep sub, crisp highs`
- `warm analog warmth with modern clarity`
- `club-ready mix, strong low end, detailed highs`

---

## Ready-to-Use Prompt Templates

### Template 1: Classic Festival Progressive House
```
Progressive house, 128 BPM, G major. Soaring supersaw lead synth with long reverb. Punching four-on-the-floor kick with sidechain pumping bass. Evolving synth pads, atmospheric risers, white noise sweeps. Builds dark and minimal to euphoric climax. Festival-ready mastering, wide stereo, powerful low end. Instrumental.
```

### Template 2: Deep Melodic Progressive House
```
Deep progressive house, 126 BPM, minor key. Lush pluck synth melody with warm analog pads. Deep rolling sub bass, tight kick and snare. Long reverb tails, arpeggiated synth patterns, atmospheric textures. Slow filter opening over long build, emotional breakdown at midpoint. Studio quality, spacious mix, deep sub.
```

### Template 3: Emotional / Melodic Drop
```
Melodic progressive house, 128 BPM. Glassy bell-like lead synth over stacked chord pads. Sidechain pumping groove with punchy kick. Subtle vocal chops, lush string synths, evolving arpeggio. Builds from intimate to euphoric, breakdown reveals emotional chord progression. Warm production, club-ready mix.
```

### Template 4: Dark Driving Prog
```
Progressive house meets melodic techno, 130 BPM. Evolving saw wave lead with slow filter sweep. Four-on-the-floor kick, rolling bass groove, hi-hat patterns. Dark atmospheric pads, reversed cymbal swells, hypnotic arpeggio. Minimal and tense intro expanding to full drop energy. Tight punchy mix, deep sub-bass.
```

### Template 5: Euphoric Summer Build
```
Festival progressive house, 129 BPM, major key. Warm analog supersaw lead with vibrato. Punching sidechain bass, four-on-the-floor kick. White noise risers, atmospheric sweeps, uplifting chord stabs. Builds steadily from stripped groove to euphoric release. Radio-ready production, bright highs, powerful kick.
```

---

## Lyrics Box Structure (Instrumental)

Progressive house is almost always instrumental. Use structural section tags only:

```
[Intro]

[Build-Up]

[Drop]

[Breakdown]

[Drop]

[Outro]

[End]
```

Never add words, descriptions, or stage directions — Suno will sing them.

---

## Exclude Styles (Negative Prompting)

Use sparingly — max 2–4 items:

| Situation | Exclude |
|---|---|
| Avoid vocals | `no vocals, no singing` |
| Keep it pure prog | `no trap, no hip hop` |
| No cheesy synths | `no plonky MIDI sounds` |
| Keep the energy clean | `no distortion, no metal` |
| Pure electronic | `no acoustic instruments` |

---

## Common Pitfalls for Progressive House

❌ **Over-specifying synth patches** — Suno interprets genre vocabulary, not DAW settings  
❌ **Forgetting sidechain** — "sidechain pumping" is a key texture, always include it  
❌ **Setting BPM outside 124–132** — takes you out of genre  
❌ **Not naming the arc** — prog house is *about* the journey; describe the build  
❌ **Using artist names** — blocked by Suno (describe the sound instead)  
❌ **Putting anything in the lyrics box except tags** — Suno will sing it  

---

## Generating a Prompt (Workflow)

1. **Ask the user:** What vibe? (Dark & hypnotic / Bright & uplifting / Deep & emotional / Festival energy)
2. **Ask:** BPM preference? (default: 128–129 if unspecified)
3. **Ask:** Vocal element? (almost always: Instrumental)
4. **Select template** or build custom from vocabulary bank
5. **Output:**
   - Style Box prompt (under 200 chars recommended)
   - Lyrics Box (section tags only)
   - Exclude Styles (if needed)
   - Suno settings note: Instrumental ON

---

## Quick Reference Card

```
Genre:       progressive house / melodic progressive house
BPM:         124–132 (sweet spot 128–129)  
Key:         G major, A minor, F major all work well
Lead:        supersaw / pluck / analog / glassy bell
Bass:        sub bass + sidechain pump + four-on-the-floor
Atmosphere:  pads + risers + arps + reverb tails
Arc:         dark intro → building tension → euphoric drop → breakdown → second drop
Structure:   [Intro] [Build-Up] [Drop] [Breakdown] [Drop] [Outro] [End]
Mode:        Instrumental ON
Exclude:     no vocals (if needed)
```
