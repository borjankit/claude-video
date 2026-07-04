# Suno Prompt Workflow (Claude Code)

A Claude Code project that generates Suno AI prompts using a curated set of skills
and saves every result into a browsable, genre-organized library.

## Setup

1. Copy this whole folder to your machine, `cd` into it, and run `claude`.
2. Claude Code reads `CLAUDE.md` automatically — that's the routing brain.

## Usage

```
/suno-prompt deep progressive house, moody, instrumental
/suno-prompt full vocal song, breakup theme, indie folk, female vocal
/suno-prompt cinematic instrumental in the style of a dystopian sci-fi score
```

Or just describe what you want in plain language — the routing logic in
`CLAUDE.md` applies whether or not you use the slash command.

Every run:
- Reads the right skill(s) for the genre/type requested
- Builds the Style field, Lyrics field (if vocal), and Anti-Prompt (if useful)
- Saves it to `prompts/<genre>/<title>.md`
- Updates `prompts/INDEX.md` with a catalog entry

## Structure

```
CLAUDE.md                        Routing logic — read this first
.claude/commands/suno-prompt.md  Slash command
skills/                          Active skills, one per subfolder
  suno-progressive-house-master/ Primary: progressive/deep/tech house
  progressive-house-suno/        Secondary reference for house edge cases
  suno-instrumental-generator/   Non-house instrumental genres
  suno-full-song-generator/      Full vocal songs (GMIV, anti-prompts, Max/Studio Mode)
  songwriting-and-ai-music/      Lyric craft (rhyme, meter, structure)
  suno-song-structure/           Meta-tags and arrangement structure
references/
  suno-mechanics/                Shared mechanical reference (mode limits, cliché
                                  lists, meta-tag dictionary) — pulled by all skills
  prompt-file-template.md        Template every saved prompt follows
prompts/                         Generated library, organized by genre
  INDEX.md                       Auto-updated catalog
```

## Why some skills were left out

Several other Suno-related skills/GPT exports were reviewed and intentionally
excluded to avoid conflicting routing:
- `suno-engineer`, `suno-ai-mastery`, `suno-prompt-architect`,
  `suno-prompt-specialist`, `music-prompt-engineering` — overlapping generalists
  that duplicate what the active skills already cover.
- Duplicate "Suno 5.0 Prompt Generator" files and an incomplete `ai-audio-production`
  skill (referenced missing files, scoped too broadly beyond Suno) were dropped.
- A couple of narrower GPT-derived files (instrumental prompt, lyric/style combo,
  V4 pro) were folded into the active skills' reasoning rather than kept standalone,
  since `suno-instrumental-generator` and `suno-full-song-generator` cover the same
  ground more thoroughly.
