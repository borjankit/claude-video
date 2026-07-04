# Advanced Modes — Max Mode & Studio Mode

Two community-discovered and officially-supported advanced Suno features that ChillPanic's GPT integrates.

---

## Max Mode

### What It Is
A set of code strings injected into the **Style field** that community members claim unlocks higher-quality generation or unlocks a hidden processing mode in Suno's model. ChillPanic popularized this; it has spread widely across Suno communities.

**Important caveat:** Max Mode is **not officially documented by Suno**. It is community-discovered. Results vary — some users report noticeably better quality, others see no difference. Treat as an experimental enhancement, not a guaranteed feature.

### The Code

Copy this at the **start** of the Style field (before your GMIV prompt):

```
[Is_MAX_MODE: MAX](MAX)[QUALITY: MAX](MAX)
```

**Character cost:** ~38 characters — subtract from your 120-char budget.

### Full Style Field with Max Mode

```
[Is_MAX_MODE: MAX](MAX)[QUALITY: MAX](MAX) dark pop, brooding, reverb guitar, haunting female vocals
```
*(~96 chars ✓)*

### Usage Guidance

- Place Max Mode code at the **very start** of the Style field
- Remaining budget for GMIV prompt: ~80 characters
- Prioritize G (genre) and V (vocals) in the reduced budget; move I (instruments) to Lyrics field opener
- Generate 2–3 versions to compare with/without Max Mode
- Most useful for: cinematic, orchestral, dark pop, complex arrangements — genres where quality artifacts are most noticeable
- Less impactful for: simple lo-fi, basic pop, minimal genres

---

## Studio Mode (Suno Studio Solo Prompts)

### What It Is
Suno Studio (Premier plan) allows replacing individual stems — drums, bass, melody, guitar, etc. — with AI-regenerated alternatives. Studio Mode prompts are written to target a **single instrument solo** rather than a full song. This requires a different prompt approach.

### When to Use
User says: "I need a prompt for a [instrument] solo for Suno Studio" — the keyword "Studio" or "Suno Studio" triggers this mode.

### Studio Mode vs. Full Song Mode

| Aspect | Full Song | Studio Mode |
|---|---|---|
| Style field | Full GMIV (genre + mood + all instruments + vocals) | **Single instrument focus** only |
| Lyrics field | Full song structure | `[Instrumental]` + instrument-specific tags |
| Output | Complete song generation | Single stem for insertion into timeline |

### Studio Mode Style Field Formula

Focus entirely on the **one instrument** being generated:

```
[Instrument]: [playing style], [tone character], [genre context], [mood]
```

**Examples:**

*R&B Electric Guitar Solo:*
```
R&B electric guitar solo, smooth, clean tone, single-coil, jazz influence, soulful bends, 85 BPM, warm
```

*Progressive House Synth Lead:*
```
progressive house synth lead, 128 BPM, melodic, hypnotic, minor key, LFO modulation, long filter sweep
```

*Cinematic Strings:*
```
orchestral strings, cinematic, swelling, emotional, legato, C minor, slow build, no rhythm section
```

*Drum Fill / Pattern:*
```
live drum kit, hard rock, loose groove, punchy snare, ride cymbal, 120 BPM, organic feel, no overheads
```

### Studio Mode Lyrics Field

```
[Instrumental]
[no vocals]
[Single instrument focus: <instrument name>]
```

No structural section tags — just the three lines above.

### Complete Studio Mode Example

*User request:* "I need a prompt for an R&B electric guitar solo for Suno Studio"

**Style field:**
```
R&B electric guitar solo, smooth, clean single-coil tone, jazz influence, soulful bends, warm, 85 BPM
```

**Lyrics field:**
```
[Instrumental]
[no vocals]
[Single instrument focus: electric guitar]
```

---

## Random Mode (Bonus)

A third community mode — tells Suno to freely interpret the genre without strong constraints. Useful for creative exploration.

Add to Style field:
```
[RANDOM_MODE: ON]
```

Use when: the user wants surprise, variety, or is stuck in a creative rut. Not useful when genre accuracy is critical.
