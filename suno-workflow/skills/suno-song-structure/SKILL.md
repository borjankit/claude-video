---
name: suno-song-structure
description: Deep structural guide for composing songs in Suno AI using the Chirp model's tag system. Automatically activate for any Suno prompt, song structure, or track arrangement request in this project.
---

# Suno Song Structure

A deep reference for building well-structured, expressive songs in Suno AI using the full power of the Chirp model's tag system. This skill focuses on **song architecture** — the structural skeleton, section sequencing, rhythm notation, and lyric engineering — rather than genre/style tag optimization (see music-prompt-engineering for that).

---

## Core Mental Model

Think of a Suno prompt in three independent but interacting layers:

1. **Style field** — the DNA (genre taxonomy + emotional modifiers, max 120 chars, entered separately from the song body)
2. **Structural tags** — the blueprint (section labels that tell Chirp how to arrange and deliver the music)
3. **Lyrics and notation** — the emotional signal (words and symbols that guide tone, pacing, and delivery)

Chirp was trained on real songs where most tags appear unmodified and lyrics do the heavy lifting. This means: **less structural complexity often produces better results.** A clean skeleton + well-crafted style field + expressive lyrics will outperform over-engineered tag combinations.

---

## Style Field

The style field is a separate input (not inside the song body), limited to **120 characters total**. It is the single most powerful lever for shaping the overall sound.

**Key principle:** List genres in taxonomic sequence — the first genre exerts the most influence, each subsequent one progressively less.

```
minimal techno, progressive house, hypnotic, driving groove, sub-bass, dark, atmospheric, slow build
```

**With commas** (distinct genres/modifiers, recommended for clarity):
```
space rock, stoner rock, slow build, epic crescendos, psychedelic riffing, soaring solos, shoegaze
```

**Without commas** (fluid genre blending, produces interesting hybrids):
```
stoner space rock shoegaze slow build epic crescendos psychedelic riffing soaring solos pensive interludes
```

**What works best in the style field (in order of impact):**
- Genre(s) — one or more genres in sequence
- Emotional/vibe modifiers — hypnotic, dark, euphoric, etc.
- Key instruments — if not obvious or guaranteed from the genre (e.g. sub-bass, hurdy-gurdy, sitar)
- Vocal style — opera, growling, ethereal female, etc.
- Structural feel — slow build, long intro, epic crescendos

---

## Base Tags — Complete Reference

All valid base tags. Each can be modified with adjectives. Modifier effectiveness varies by tag — details below.

| Tag | Type | Modifier Effectiveness |
|---|---|---|
| `[Intro]` | Instrumental | High — emotion + pace adjectives work well |
| `[Hook]` | Instrumental/transition | Low — rarely needs modification |
| `[Pre-Chorus]` | Vocal | High — singing style + emotion work well |
| `[Verse]` | Vocal | Medium — lyrics do more than modifiers |
| `[Chorus]` | Vocal | Low — Chirp largely decides; concrete modifiers only |
| `[Interlude]` | Instrumental | Medium — melodic/pace work; genre-specific don't |
| `[Break]` | Instrumental | Low for rhythm; High for instrument specification |
| `[Movement]` | Experimental | Low — often ignored, worth trying |
| `[Instrumental]` | Instrumental | General purpose, no modification needed |
| `[Solo]` | Instrumental | High — instrument + pace + energy works very well |
| `[Build]` | Instrumental | Low — use sparingly, treat like a break |
| `[Bridge]` | Vocal/Instrumental | Low — system often treats like verse; use once |
| `[Outro]` | Both | High — emotion + pace works well |
| `[End]` | Both | Medium — functional; some modifiers work |

---

## Tag-by-Tag Guidance

### [Intro]
Strictly instrumental. Generally used only once, at the start. Responds well to emotive and pacing adjectives.
```
[Long Mellow Intro]
[Short Exciting Intro]
[Dreamy Slow Intro]
```

### [Hook]
Treated similarly to an intro unless modified. Useful for transitioning from a different-sounding intro into the main song body. Generally not necessary to use if the intro leads naturally.

### [Pre-Chorus]
Strictly vocal. Used to introduce the narrative, often near the start. Can be sung, spoken, or whispered — specify explicitly. Use at most once or twice, before chorus tags.
```
[Haunting Whispered Pre-Chorus]
[Staticky Spoken Pre-Chorus]
[Primal Scream Pre-Chorus]
[Opera Female Pre-Chorus]
```

### [Verse] and [Chorus]
The two primary workhorses. Both respond to concrete modifiers, though the Chirp system makes many of its own judgments about delivery based on lyric content and song position.

Effective modifiers: `Angry`, `Mysterious`, `Whispered`, `Spoken`, `Opera`, `Ensemble`, `Slow`, `Eerie`

**Lyric content often matters more than tag modifiers.** See the Lyric Engineering section below.

### [Interlude]
Main instrumental workhorse. Reliable modifiers: `Melodic`, `Long Melancholy`, `Short Accelerating`. Genre-specific modifiers (e.g. `[Psychedelic Interlude]`) tend not to work. Use rhythm notation (`.` and `!`) to control energy instead — see Rhythm Notation below.

### [Break]
Strictly instrumental, defaults to one measure or phrase. Rhythm modifiers are ignored. **Best used by specifying the lead instrument:**
```
[Violin Break]
[Drum Break]
[Lead Guitar Break]
[Bass Guitar Break]
[Scream Break]
```

### [Solo]
Best results come from specifying instrument + pace + energy:
```
[Soaring Lead Guitar Solo]
[Fast and Intense Drum Solo]
[Dancing Fiddle Solo]
[Finger Style Guitar Solo]
```
Chaining `[Interlude]` and `[Solo]` is one of the most reliable ways to shift a song's movement or overall tone.

### [Build]
Often treated like a break. Use sparingly — only once, only when structurally meaningful (e.g. to build toward a soaring chorus). In most cases, prefer `[Interlude]` or `[Solo]`.

### [Bridge]
The system often treats bridges like a verse or chorus. Use at most once. `[Instrumental Bridge]` is the most reliable variant.

### [Outro]
Tells the system to begin winding down. Use exactly once, near the end. Responds to emotion + pace modifiers:
```
[Long Fading Outro]
[Urgent Loud Outro]
[Mournful Outro]
```

### [End]
Signals the song's conclusion. Can be modified, though often works fine unmodified:
```
[Fade to End]
[Lingering End]
[End Resolves to Whispers]
```

---

## Rhythm Notation

One of the most powerful and underutilized techniques. Use `.` (soft/space) and `!` (accent/energy) inside instrumental sections to control the energy curve without lyrics. This works particularly well in `[Interlude]`, `[Solo]`, `[Build]`, and `[Intro]` sections.

**Sparse = calm, hypnotic, breathing room:**
```
[Melodic Interlude]
. . ! . . !
. . . ! . .
. ! . . . .
```

**Dense = peak energy, crescendo:**
```
[Intense Build]
! ! . ! ! .
! ! ! . ! !
! ! ! ! ! !
```

**Gradual crescendo (use multiple consecutive sections):**
```
[Intro]
. . . ! . .
. . ! . . .

[Build]
. ! . . ! .
! . ! . ! !

[Interlude]
! ! . ! ! .
! ! ! ! ! !
```

---

## Lyric Engineering

Since lyric content often has more impact on vocal delivery than tag modifiers, treat your lyrics as an emotional instrument, not just words.

### Punctuation as Delivery Control

| Technique | Effect |
|---|---|
| `word...` | Slows delivery, creates space and hesitation |
| `word!` | Emphasizes the line (subtle) |
| `(parenthesis lyrics)` | Creates call-and-response or antiphonal layering |
| `Ooohhh / Ahhhhh!` | Energizes a chorus — vocalizations only render when explicitly written |
| `mmmmm oh...` | Dampens energy, creates intimacy |
| `Vocalizaaaaaaations` | Sustain and expressiveness on a specific syllable |

### Example — Atmospheric/Minimal Style

```
[Whispered Verse]
the signal fades...
(deeper still...)
the pulse remains...
(it never stops...)
```

### Example — Energized Chorus

```
[Ensemble Chorus]
Beyond the orion spur!
Where no one's gone before!
Ooohhh beyond the orion spur!
Ten thousand worlds explore!
```

### Example — Spoken Narrative

```
[Spoken Word Narration]
*static* ...final log... coordinates unknown...
...oxygen critical... systems failing...
...tell earth we made it... we saw such beautiful things...
...signing off... *static*
```

---

## Vocal Tags

Can be used in place of `[Verse]` or `[Chorus]` for dramatic effect. These appear in Chirp's training data and significantly modify delivery:

```
[Spoken Word Narration]
[Telephone Call]
[Female Opera Singer]
[Swanky Crooning Male]
[Ethereal Female Whisper]
```

---

## Instrument Tags

Used in place of or alongside `[Solo]` for a specific textural moment:

```
[Sad Trombone]
waah-Waaah-WAAH

[Chugging Guitar]
chuka-chuka-chuka-chuka

[Overblown Flute]

[Trilling Pennywhistle]
```

---

## Structural Templates

### Minimal (let Chirp fill the gaps)
Best when the style field is very well defined. Less is more.
```
[Verse]
<lyrics>

[Chorus]
<lyrics>

[Verse 2]
<lyrics>

[Chorus]
<lyrics>
```

### Standard (moderate control)
```
[Long Instrumental Intro]
[Verse]
<lyrics>
[Chorus]
<lyrics>
[Lead Guitar Solo]
[Verse 2]
<lyrics>
[Build]
[Ensemble Chorus]
<lyrics>
[Melancholy Outro]
[Fade to End]
```

### Progressive/Electronic (long build, hypnotic structure)
Ideal for Progressive House, Minimal Techno, and similar genres where the arc is the song:
```
[Long Atmospheric Intro]
. . . ! . .
. . ! . . .

[Melodic Interlude]
. ! . . . !
. . . ! . .

[Whispered Verse]
<sparse, atmospheric lyrics>

[Build]
. ! . . ! .
! . ! . ! !

[Chorus]
<lyrics>

[Intense Interlude]
! ! . ! ! .
! ! ! ! ! !

[Verse 2]
<lyrics>

[Soaring Lead Solo]
! . . ! . .
! . ! . ! !

[Ensemble Chorus]
<lyrics>

[Long Fading Outro]
[Fade to End]
```

### Complex / Multi-Movement
For narrative-driven or experimental tracks with significant tonal shifts. Chain `[Interlude]` and `[Solo]` to mark movement transitions. See the full complex example in the references section below.

---

## Album Art Prompts

When the user asks for album art or thumbnails, follow this structure:

1. Always start with `album art:` to give Chirp context
2. State the main style or genre
3. Describe the main subject and scene
4. Add details: colors, mood, effects, text (less text is better — 1–2 words max)

**Template:**
```
album art: <main subject/vibe>, <scene/background>, <visual style/technique>, <colors and mood>, text reads "TITLE" at the top
```

Generate 4–5 variations per song, mixing detailed concepts with simpler ones. Sometimes brevity works better than elaborate descriptions.

---

## Output Format

Always wrap song output in code blocks so the user can copy-paste directly into Suno:

```
[Verse]
<lyrics here>

[Chorus]
<lyrics here>
```

---

## Key Rules to Always Follow

- **Style field is separate** from the song body — never include it inside the tags
- **Style field max 120 characters** — front-load the most specific genre descriptor
- **Never over-engineer tags** — Chirp was trained on real songs with plain tags
- **Lyrics > tag modifiers** for vocal delivery — write expressively
- **[Build]** should be used at most once; prefer [Interlude] or [Solo]
- **[Bridge]** use at most once; [Instrumental Bridge] is most reliable
- **[Outro]** use exactly once near the end
- **Vocalizations only render when written** — include them explicitly if you want them
- **Rhythm notation works best** in [Interlude], [Solo], [Build], [Intro]
- **Instrument specification** is the most reliable modifier for [Break] and [Solo]

---

## Reference: Full Complex Example

```
[intro]
. . . ! . .
. . ! . . .

[build]
. ! . . ! .
! . ! . ! !
! ! . ! ! !

[verse]
engines burning bright and strong
breaking free from earthly bonds
through the atmosphere we climb
leaving all we knew behind

[break]

[chorus]
beyond the orion spur
where no one's gone before
beyond the orion spur
ten thousand worlds explore

[break]
. . . ! . .
. ! . . ! .

[verse]
hyperdrive ignition flows
new stars glowing as we go
ancient light guides us here
through the void without fear

[interlude]
. ! . . . !
. . . ! . .

[solo]
! . . ! . .
! . ! . ! !

[bridge]
warning lights begin to flash
systems failing coming crash
alien world draws us near
atmosphere of cosmic fear

[chorus]
beyond the orion spur...
where no return is sure...
beyond the orion spur...
forever we endure...

[spoken word narration]
*static* ...final log... coordinates unknown...
...oxygen critical... systems failing...
...tell earth we made it... we saw such beautiful things...
...orion spur expedition... signing off... *static*

[beeping carrier signal]
. . . !
. . !
. !
.

[fade to end]
```
