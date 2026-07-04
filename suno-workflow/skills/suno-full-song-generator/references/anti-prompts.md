# Anti-Prompt Generation — Suno v5/v5.5

Anti-prompts block unwanted elements from appearing in generation. They are a filter on top of the positive Style prompt — never a replacement for it.

---

## Where Anti-Prompts Go

| Location | Method | Priority |
|---|---|---|
| **Style field** | Plain text: `no guitar, no piano` | Medium — costs chars from 120-char budget |
| **Lyrics field** (top, before structure) | Plain text block or `[no X]` bracket tags | Medium-High |
| **Lyrics field** `[no vocals]` bracket tag | Metatag format | High — processed as structural directive |

**Best practice:** Use bracket-format `[no X]` in the Lyrics field for elements you critically need excluded. Use plain `no X` in the Style field only when you have budget.

---

## How to Generate an Anti-Prompt

Given a Style prompt, identify elements that:
1. Frequently bleed in from adjacent genres
2. Conflict with the intended sound
3. Have appeared in previous generations of this prompt

Then construct exclusions using the formula: `no [element], no [element]`

**Example:**

*Style:* `dark pop, brooding, reverb guitar, synth pads, female vocals, haunting`

*Common unwanted bleed:* acoustic strumming, upbeat percussion, choir

*Anti-prompt:*
```
no acoustic guitar, no upbeat drums, no choir, no bright production, no major key
```

---

## Anti-Prompt Bank by Genre

### Rock / Hard Rock
```
no synth, no electronic drums, no autotune, no pop production, no clean guitar
```

### Dark Pop / Alt
```
no acoustic guitar, no upbeat tempo, no major key, no choir, no brass
```

### Progressive House / Electronic
```
no vocals, no guitar, no acoustic instruments, no drums-only (if wanting groove), no pop structure
```

### Cinematic Orchestral
```
no vocals, no electric guitar, no trap drums, no modern pop production, no digital artifacts
```

### Lo-Fi Hip-Hop
```
no harsh distortion, no bright EQ, no trap hi-hats, no 808 bass, no clean modern production
```

### R&B / Soul
```
no rock guitar, no heavy distortion, no trap influence, no harsh beats
```

### Ambient / Drone
```
no drums, no vocals, no rhythm section, no melody, no bright tones
```

---

## Anti-Prompt vs. Vocal Prevention

For blocking vocals specifically, the bracket metatag is most reliable:

```
[Instrumental]
[no vocals]
no singing, no humming, no spoken word, no choir
```

Place this at the very top of the Lyrics field before any section tags.

See `suno-instrumental-generator` skill for the full vocal prevention technique guide.

---

## Important Caveats

- **Anti-prompts are not 100% reliable** — Suno is stochastic; generate 3–4 versions if an element is critical to exclude
- **Overly long anti-prompt lists dilute positive signal** — keep to 3–5 exclusions max in Style field
- **Specificity helps:** `no acoustic guitar, no electric guitar` outperforms `no guitar of any kind`
- **Positive reinforcement pairs well:** after negatives, restate what you DO want — `piano only, no other instruments`


---

