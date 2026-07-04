# Lyric Engineering — Suno v5/v5.5

Structured lyrics with metatags give Suno v5 DAW-level control over song delivery. The lyrics field is where emotion, pacing, and section architecture live.

---

## Core Principle

**Lyrics > tag modifiers.** Expressive, specific lyric writing outperforms heavily tagged but generic text. Write as if directing a singer: the words signal tempo, emotion, and phrasing to the model.

---

## Section Tag Reference

| Tag | Function | Modifier Effectiveness |
|---|---|---|
| `[Intro]` | Instrumental opener | High — emotion + pace adjectives work |
| `[Verse]` | Story/narrative section | Medium — lyrics carry more weight than modifiers |
| `[Pre-Chorus]` | Build toward chorus, often more intimate | High — delivery style modifiers work well |
| `[Chorus]` | Hook / emotional peak | Low — Suno largely decides; write powerful lyrics |
| `[Bridge]` | Tonal shift, new angle | Use once max; `[Instrumental Bridge]` most reliable |
| `[Solo]` | Instrument spotlight | High — specify instrument: `[Guitar Solo]`, `[Synth Solo]` |
| `[Outro]` | Winds down | High — emotion + pace: `[Long Fading Outro]` |
| `[End]` / `[Fade to End]` | Final signal | Functional — place once at end |

---

## Metatag Modifiers

Modifiers go inside the brackets before the tag name:

```
[Whispered Verse]
[Powerful Chorus]
[Melancholy Bridge]
[Soaring Guitar Solo]
[Long Fading Outro]
```

**High-reliability modifiers:** `Whispered`, `Spoken`, `Powerful`, `Intense`, `Soft`, `Angry`, `Haunting`, `Dreamy`, `Ensemble`, `Long`, `Short`, `Fading`

**Genre-specific modifiers (unreliable — avoid):** `[Psychedelic Chorus]`, `[Blues Verse]` — Suno tends to ignore abstract genre modifiers on section tags

---

## Energy Annotations (v5.5 feature)

Inline energy tags can follow section tags to control intensity:

```
[Verse][Energy: Low]
[Chorus][Energy: High]
[Bridge][Energy: Medium]
```

Particularly useful for guiding dynamics when the lyric content alone doesn't convey the intended energy shift.

---

## Delivery Control via Punctuation

| Technique | Effect |
|---|---|
| `word...` | Slows delivery, creates space and hesitation |
| `word!` | Subtle emphasis on that word/line |
| `(parenthesis)` | Call-and-response or antiphonal layering |
| `Ooohhh / Ahhhhh!` | Vocalizations — only render if explicitly written |
| `mmmmm oh...` | Dampens energy, intimacy |
| Extended vowels `soooo` | Sustain on that syllable |

---

## Syllable Guidance

- **6–10 syllables per line** is the sweet spot for natural phrasing
- Longer lines cause rushed delivery or chopped syllables
- Shorter lines feel punchy — useful for chorus hooks
- Rhyme scheme matters: AABB and ABAB both work; ABCB (common ballad meter) is very reliable

---

## Full Structure Templates

### Standard Pop/Rock Song
```
[Intro]

[Verse]
<4–8 lines, establishes story, restrained emotion>

[Pre-Chorus]
<2–4 lines, builds tension toward chorus>

[Chorus]
<4–6 lines, hooky, peak emotion, repeatable>

[Verse 2]
<4–8 lines, story develops, new detail>

[Pre-Chorus]

[Chorus]

[Bridge]
<4–6 lines, tonal or emotional shift>

[Chorus]

[Outro]
[Fade to End]
```

### Dark/Intimate Ballad
```
[Whispered Intro]

[Whispered Verse]
<sparse, intimate, 4–6 lines>

[Chorus]
<emotional release — contrast with whispered verse>

[Verse 2]
<grows slightly in intensity>

[Chorus]

[Instrumental Bridge]

[Powerful Chorus]
<full vocal + ensemble feel>

[Long Fading Outro]
[Fade to End]
```

### Anthemic / Uplifting
```
[Short Intro]

[Verse][Energy: Low]
<grounded, builds anticipation>

[Pre-Chorus][Energy: Medium]

[Chorus][Energy: High]
<big hook, multiple repetitions OK>

[Verse 2][Energy: Low]

[Pre-Chorus][Energy: Medium]

[Chorus][Energy: High]

[Bridge][Energy: Medium]
<introspective, contrast>

[Ensemble Chorus][Energy: High]
<biggest version of chorus>

[Outro]
[Fade to End]
```

### Hip-Hop / Trap (with rap sections)
```
[Intro]

[Verse]
<rap bars — internal rhyme, flow notation in syllables>

[Hook]
<catchy repeated hook, sung or half-sung>

[Verse 2]
<rap bars>

[Hook]

[Bridge]
<switch flow or mood>

[Outro Hook]
```

---

## Vocal Style Tags (place in Lyrics field as standalone section tags)

```
[Spoken Word Narration]
[Telephone Filter Vocals]
[Female Opera Singer]
[Swanky Crooning Male]
[Ethereal Female Whisper]
[Aggressive Rap Flow]
[Gospel Choir]
```

These can replace standard `[Verse]` / `[Chorus]` tags for specific sections needing a distinct voice treatment.

---

## Example: Emotional Dark Pop Verse

```
[Whispered Verse]
The lights are off, the mirror's cracked...
I left your messages unread
(Somewhere between what could have been)
And everything you never said...
```

The `...` creates space. The `(parenthesis)` adds a ghosted secondary voice. Whispered delivery keeps it intimate.

---

## What NOT to Do

- **Don't write placeholder text** like `<lyrics here>` — write actual words
- **Don't over-metatag** — one structural tag per section is enough
- **Don't repeat the same verse word-for-word** — Suno detects repetition and may produce monotone delivery
- **Don't ignore syllable count** — 15-syllable lines will get rushed or clipped
- **Don't skip [Outro]** — tracks without it can end abruptly mid-phrase


---

