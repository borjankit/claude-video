---
name: suno-full-song-generator
description: >
  Full-song Suno AI prompt and lyric generator using the GMIV formula (Genre, Mood, Instruments, Vocals).
  Use this skill whenever the user wants to create a complete Suno track WITH vocals — including style
  prompts, full structured lyrics with metatags, anti-prompts, Max Mode injection, and Suno Studio Mode
  solo prompts. Triggers on: "give me a Suno prompt for X", "write lyrics for Suno", "make a song about X
  in Suno", "anti-prompt", "Max Mode", "Studio Mode solo", any request to generate a vocal song in Suno,
  or any request to convert a song idea / artist reference / mood into a complete ready-to-paste Suno
  package. Works alongside suno-instrumental-generator (for no-vocals tracks) and suno-song-structure
  (for structural tag deep-dives). This skill handles the complete generation package — style prompt,
  lyrics, and advanced mode codes — for full vocal songs.
---

# Suno Full Song Generator

Complete workflow for generating Suno v5/v5.5 full vocal songs using the GMIV formula. Produces ready-to-paste Style field, structured lyrics, anti-prompts, and optional advanced mode codes.

## Quick Reference

| Topic | Reference File |
|---|---|
| GMIV formula + style field construction | [references/gmiv-formula.md](references/gmiv-formula.md) |
| Lyric writing + metatag structure | [references/lyric-engineering.md](references/lyric-engineering.md) |
| Anti-Prompt generation | [references/anti-prompts.md](references/anti-prompts.md) |
| Max Mode + Studio Mode codes | [references/advanced-modes.md](references/advanced-modes.md) |

---

## Core Concept

ChillPanic's Suno GPT centers on a single insight: **specificity wins**. Vague prompts ("sad song about rain") produce generic output. The GMIV formula forces you to specify four load-bearing dimensions, eliminating ambiguity. Combine that with structured lyrics using metatags, and the result approaches DAW-level control through text alone.

**The four deliverables of a complete Suno package:**

1. **Style Prompt** (GMIV formula → max 120 chars for Style field)
2. **Structured Lyrics** (metatag sections + emotional delivery notation)
3. **Anti-Prompt** (optional — blocks unwanted elements)
4. **Advanced Mode Code** (optional — Max Mode or Studio Mode)

---

## Workflow: Idea → Complete Suno Package

### Step 1 — Gather or Infer Intent

| Input | Example |
|---|---|
| Artist/sound reference | "Led Zeppelin type song" → convert to sonic descriptors, never use name in prompt |
| Mood/theme | "melancholic breakup song", "euphoric club anthem" |
| Genre | Can be specific ("minimal progressive house") or broad ("rock") |
| Vocal requirements | Gender, register, delivery style |
| Topic / lyrics concept | What the song is about |
| Advanced modes needed? | Max Mode, Studio Mode solo, Anti-Prompt |

**Never paste artist names into Suno prompts** — convert them to sonic descriptors. See [references/gmiv-formula.md](references/gmiv-formula.md) for artist → descriptor conversions.

### Step 2 — Build the GMIV Style Prompt

See [references/gmiv-formula.md](references/gmiv-formula.md) for the full formula and examples.

**Quick format:**
```
[Genre + subgenre], [BPM if relevant], [Mood], [Key instruments], [Vocal style]
```

Hard cap: **120 characters**. Front-load genre — first tokens carry most weight.

### Step 3 — Write Structured Lyrics

See [references/lyric-engineering.md](references/lyric-engineering.md) for the full system.

**Minimum viable structure:**
```
[Intro]

[Verse]
<4-8 lines, 6-10 syllables each>

[Chorus]
<4-6 lines, hooky, repeated emotion>

[Verse 2]
<4-8 lines, story progresses>

[Chorus]

[Bridge]
<tonal shift, new perspective>

[Outro Chorus]
<final emotional peak>

[Outro]
```

### Step 4 — Generate Anti-Prompt (if requested)

See [references/anti-prompts.md](references/anti-prompts.md).

Anti-prompts go in the **Lyrics field**, placed before the song structure, or in the Style field (character-constrained). They block specific instruments, vocal styles, or production elements that keep appearing unwanted.

### Step 5 — Apply Advanced Mode Codes (if requested)

See [references/advanced-modes.md](references/advanced-modes.md) for Max Mode and Studio Mode.

- **Max Mode** → inject code into Style field (uses ~60 chars of budget)
- **Studio Mode** → generate a single-instrument solo prompt instead of a full song

### Step 6 — Deliver the Package

Always output in this format:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STYLE FIELD [copy into Suno's Style field]:
<single line, max 120 chars>

CHAR COUNT: <N>/120

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
LYRICS FIELD [copy into Suno's Lyrics field]:
<full structured lyrics with metatags>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ANTI-PROMPT [optional, add to Lyrics field before structure]:
<negative directives if applicable>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
NOTES:
- <generation tips, slider recommendations>
- <variation suggestions>
```

Also offer a **variant** (e.g. darker version, different vocal gender, higher energy) unless user wants one specific result.

---

## Key Rules

- **Never use artist names** in Style or Lyrics fields — Suno may reject or ignore them; convert to sonic descriptors
- **Style field = 120 chars max** — count before delivering; genre must be front-loaded
- **Lyrics do more than tag modifiers** — expressive, specific writing beats over-engineered tags
- **One emotional anchor per song** — contradictory moods ("happy but sad") dilute output; pick one
- **2–4 instruments max** in Style field — more causes sonic dilution
- **Never over-tag** — fewer structural tags + better lyrics > heavily tagged + generic lyrics
- **Anti-prompts reinforce, not replace** — positive style prompt is always primary; anti-prompt is a filter
- **Max Mode is unverified** — community-discovered, not officially documented by Suno; results vary

---

## Borjan's Use Case Notes

Borjan produces instrumental electronic music — for his tracks, use `suno-instrumental-generator` instead. This skill (suno-full-song-generator) applies when he wants to generate full vocal tracks for reference, client work, or experimentation outside his core borjankit productions.


---
