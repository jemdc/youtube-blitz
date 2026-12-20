# Narration and visuals

## Narration
Follow the profile's narration setup. If it gives formatting rules, they win over everything here.

**General rules for any narrator**
- Write for the ear: short sentences, one idea per sentence, active voice.
- Read numbers and dates the way the narrator should say them when the narrator is a TTS voice (for example "twenty twenty-five", "forty percent"), because TTS tools often misread figures.
- Keep fact IDs, source notes and production notes out of the VO line. Put them on a separate "Facts:" line.
- Mark any name or word with an uncertain pronunciation and give a fallback.

**Text-to-speech voices (when the profile uses one)**
- Many TTS tools read bracketed text as stage directions or audio tags, and some read it aloud. Use brackets only if the tool supports them, and only for directions.
- If the tool supports audio tags, use about one per scene, describing voice quality (for example `[warm, curious]`, `[hushed, building tension]`).
- Use the pause and emphasis conventions the tool supports. Common ones are ellipses (...) for pauses and CAPITALS on a key word for stress. Avoid markup the tool doesn't support (for example SSML break tags in tools that ignore SSML).
- Don't claim specific model settings (stability, style, speed values) that you can't verify. Suggest what to test instead.

**Human narrators**
- Add light delivery notes in brackets on their own line, not inside the read.

## Visuals
- Begin every scene prompt with the profile's style-lock line, then the host or mascot line if the channel has one, so the look stays consistent.
- Default rules (unless the profile says otherwise): no logos, real people or real brands in generated visuals; on-screen text is added in the edit, not generated in the image.
- Describe one clear action per scene. Name the camera framing when it matters (close-up, wide, cutaway).
- For diagrams and maps, describe the shapes and labels; leave the exact text for the edit.
