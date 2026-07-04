# Suno Prompt Workflow

This project generates Suno AI prompts and saves them as a structured, browsable
library under `prompts/`. Read this file fully before generating any prompt.

## Routing logic

Determine which skill(s) apply based on the request, in this order:

1. **Progressive / deep / minimal / tech-house instrumental** (Borjan's core genre)
   → `skills/suno-progressive-house-master/SKILL.md`
   → Use `skills/progressive-house-suno/SKILL.md` only as a secondary check if
     the master skill doesn't cover something (e.g. a specific reference-track detail).

2. **Any other instrumental genre** (ambient, cinematic, lo-fi, score, non-house electronic, etc.)
   → `skills/suno-instrumental-generator/SKILL.md`

3. **Full vocal song** (has lyrics, a singer, a "song about X")
   → `skills/suno-full-song-generator/SKILL.md` (GMIV formula, anti-prompts, Max/Studio Mode)
   → `skills/songwriting-and-ai-music/SKILL.md` (lyric craft: rhyme, meter, structure)

4. **Structural / arrangement questions** (meta-tags, section flow, build/drop timing)
   → `skills/suno-song-structure/SKILL.md` — consult regardless of genre when the
     request is specifically about structure.

5. **Always available as shared reference** (not standalone skills — pull from these
   as needed regardless of which skill above is active):
   - `references/suno-mechanics/suno-tag-mechanics.md` — Simple/Advanced/Studio mode
     differences and their actual character limits. Check this before asserting any
     character limit; the mode-specific limits here are more precise than shortcuts
     used elsewhere.
   - `references/suno-mechanics/lyric-craft.md` — syllable/structure principles,
     applied silently whenever writing lyrics.
   - `references/suno-mechanics/meta-tag-dictionary.md` — specialty meta-tags for
     the Lyrics box.
   - `references/suno-mechanics/overused-words.md` and `ai-cliches.md` — avoid
     these words/phrases in any generated lyrics or style descriptors.

If a request spans categories (e.g. "progressive house track but with vocals"),
combine the relevant skills — e.g. `suno-progressive-house-master` for the sonic
identity + `songwriting-and-ai-music` for the lyrics + `suno-full-song-generator`
for anti-prompts/structure if needed.

## Output: always save to the prompt library

Every generated prompt is a file, not just a chat reply. After generating:

1. Determine the genre folder under `prompts/` (create if it doesn't exist):
   - `prompts/progressive-house/`
   - `prompts/instrumental-other/`
   - `prompts/vocal-songs/`
   - Use lowercase, hyphenated genre names for anything not listed above.

2. Save the prompt as `prompts/<genre>/<slug-title>.md` using the template in
   `references/prompt-file-template.md`.

3. Update `prompts/INDEX.md` — add a row for the new prompt (title, genre, date,
   one-line description, filename link). Create the index if it doesn't exist,
   using the header format already in that file.

4. Tell the user the file path and a 1-2 line summary. Do not paste the entire
   prompt content back into chat if it's already saved to a file — point to it.

## General rules across all skills

- Never name a living, protected artist in a Style field or Lyrics field. Decompose
  references into sonic descriptors instead (this logic lives in each skill).
- Always report the character count against the correct mode limit (see
  `suno-tag-mechanics.md` — Simple: 3,000 / Advanced: 1,000 / Studio: 1,000).
- Flag any technique that is community-discovered/unofficial (e.g. "Max Mode") as
  such — don't present it with unwarranted certainty.
- When a request is ambiguous (genre unclear, vocals unclear), make a reasonable
  assumption based on Borjan's typical output (instrumental progressive house) and
  state the assumption, rather than blocking on a clarifying question.
