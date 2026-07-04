---
description: Generate a Suno AI prompt and save it to the prompt library
argument-hint: <genre/mood/idea, e.g. "deep progressive house, moody, instrumental">
---

Generate a Suno prompt for: $ARGUMENTS

Follow the routing logic and output rules in `CLAUDE.md` exactly:

1. Identify which skill(s) apply (progressive house / other instrumental / vocal song
   / structure) and read the relevant SKILL.md file(s) before writing anything.
2. Pull character limits and lyric-craft principles from `references/suno-mechanics/`
   rather than assuming them.
3. Build the prompt (Style field, Exclude/Anti-prompt if relevant, Lyrics field if
   vocal, Notes).
4. Save it to `prompts/<genre>/<slug-title>.md` using `references/prompt-file-template.md`.
5. Update `prompts/INDEX.md` with the new entry.
6. Reply with the file path and a 2-3 line summary — do not repaste the full prompt
   unless the user asks for it inline.

If the request is ambiguous, make the most reasonable assumption per CLAUDE.md's
"General rules" and state it in one line rather than asking a clarifying question.
