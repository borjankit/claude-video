# GMIV Formula — Style Prompt Construction

The GMIV formula is the core prompt architecture for Suno v5/v5.5. Every element maps to a specific dimension of the output.

---

## The Four Dimensions

| Letter | Dimension | Controls | Max tokens in Style field |
|---|---|---|---|
| **G** | Genre | Overall sonic DNA, instrument palette, arrangement style | 1–2 genres max |
| **M** | Mood | Emotional character, energy arc, atmosphere | 1 anchor mood only |
| **I** | Instruments | Specific sonic palette, texture, production character | 2–4 instruments |
| **V** | Vocals | Gender, register, delivery style, processing character | 1 clear descriptor |

**Critical:** Never use contradictory elements within a dimension. One mood, not two. One genre family, not four.

---

## Style Field Formula

```
[G: Primary genre, subgenre], [M: mood/energy], [I: instrument 1, instrument 2, instrument 3], [V: vocal descriptor]
```

**Hard rules:**
- Max **120 characters** total
- Front-load genre — it carries the most weight
- Tokenizer weights front tokens heavier; "blues rock" at position 1 > position 8
- Include BPM for tempo-critical genres (electronic, hip-hop, dance)

---

## GMIV Examples by Genre

### Classic Rock / Hard Rock (LED Zeppelin-type)
```
1970s hard rock, blues rock, swagger, electric guitar riff, slide guitar, crunchy bass, live drums, male vocals, high tenor, raspy, bluesy
```
*(Too long for 120 chars — split: Style field gets the G+M, Lyrics field opener gets I+V detail)*

**Style field (116 chars):**
```
1970s hard rock, blues rock, swagger, electric guitar riff, slide guitar, live drums, raspy male tenor
```

### R&B / Soul
```
contemporary R&B, smooth, neo-soul, lush Rhodes, warm bass, brushed drums, female vocals, silky, breathy, intimate
```

### Dark Pop / Alt
```
dark pop, brooding, cinematic, reverb guitar, synth pads, pulsing bass, female vocals, haunting, ethereal, minor key
```

### Hip-Hop / Trap
```
trap, 140 BPM, aggressive, dark, 808 bass, hi-hat rolls, distorted synth, male vocals, deep, gravelly, drill influence
```

### Lo-Fi / Study Beats
```
lo-fi hip-hop, 85 BPM, nostalgic, rainy, muted piano, vinyl crackle, soft jazz drums, no vocals, instrumental
```

### Cinematic / Film Score (vocal version)
```
cinematic orchestral, epic, triumphant, strings, brass, choir, soaring soprano, operatic, powerful, emotional climax
```

### Progressive House (vocal version)
```
progressive house, 126 BPM, melancholic, atmospheric, synth pads, sub-bass, LFO filter, female vocals, ethereal, distant
```

---

## Artist Reference → Sonic Descriptor Conversions

Suno may reject or misinterpret artist names. Convert references to sonic descriptors:

| Artist Reference | GMIV Conversion |
|---|---|
| Led Zeppelin | 1970s hard rock, blues rock, heavy riff, slide guitar, thunderous drums, plant-style tenor, wailing |
| Radiohead | art rock, melancholic, atmospheric, detuned guitar, electronic textures, falsetto, introspective |
| Billie Eilish | dark pop, intimate, whispered female vocals, sub-bass, minimalist production, haunting |
| The Weeknd | dark R&B, synth-wave, falsetto, atmospheric, 80s influence, polished production |
| Hernan Cattaneo | classic progressive house, long arcs, hypnotic repetition, warm pads, subtle evolution |
| Stan Kolev | emotional progressive, melodic tension, slow-building, orchestral elements, deep pads |
| Guy J | organic progressive, warm, plucked guitar sim, breathing space, natural texture |
| Joris Voorn | industrial techno-influenced, percussive, driving, dark, precise arrangement |
| Massive Attack | trip-hop, dark, cinematic, heavy sub-bass, female or male vocal, brooding atmosphere |
| Portishead | trip-hop, vinyl texture, haunting female vocals, smoky, sparse arrangement, minor key |

---

## Character Budget Management

120-char Style field budget breakdown:

| Component | Chars | Example |
|---|---|---|
| Genre (G) | 15–30 | `1970s hard rock, blues rock` = 28 |
| Mood (M) | 8–15 | `, swagger, raw` = 15 |
| Instruments (I) | 20–35 | `, electric guitar riff, slide guitar, live drums` = 48 |
| Vocals (V) | 15–25 | `, raspy male tenor` = 18 |
| **Total** | **~75–110** | Buffer: 10–30 chars |

**If over budget:** Move instrument detail to the Lyrics field opener (e.g. `[electric guitar riff, slide guitar]` as first line before verse tags). Suno reads these too, at lower weight than Style field.

---

## Common Mistakes

| Mistake | Effect | Fix |
|---|---|---|
| "in the style of [Artist]" | May be rejected or ignored | Convert to sonic descriptors |
| Two conflicting moods | Diluted, generic output | Pick one emotional anchor |
| 5+ instruments listed | Sonic mud | Max 4, ideally 2–3 |
| Genre at end of Style field | Low weight | Always front-load genre |
| No vocal descriptor | Random voice gender/style | Always specify V dimension |
| BPM omitted for electronic | Wrong tempo feel | Always include BPM for dance/electronic |


---

