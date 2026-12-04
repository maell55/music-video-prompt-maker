---
name: music-video-prompt-maker
description: "Generate detailed AI video prompts for music videos with lyrics sync, scene breakdowns, visual styles, and camera directions. Use when the user wants music video concepts, timed scene prompts for video gen tools, storyboards synced to lyrics, or short-form music video prompts in genres like J-pop, K-pop, anime, or cinematic."
type: workflow
lifecycle: active
---

# Music Video Prompt Maker — AI Video Prompt Generation for Music Videos

Generate production-ready, timed AI video prompts that sync visuals to lyrics, genre aesthetics, and performance energy. Ideal for J-pop, K-pop, anime, cinematic, horror, and hybrid styles.

## Core Workflow

1. **Gather inputs** (ask only if missing):
   - Song title / concept
   - Genre + visual style (e.g. Neon J-Pop Girl Group, Cinematic Korean Hip-Hop, Anime Rooftop)
   - Lyrics (full, chorus, or key lines) — if none, generate based on concept
   - Duration target (default 14s short-form, or full song structure)
   - Mood / key visual motifs (optional)

2. **Build structure**:
   - Break into timed segments (Intro / Verse / Pre-Chorus / Chorus / Bridge / Outro)
   - Assign 1–3 scenes per major lyric block
   - Note BPM feel, energy rise/fall, and lyric-visual sync points

3. **Generate prompt**:
   - Use the scene template below
   - Include: visual style, camera, lighting, character action, lyric overlay or performance, atmosphere
   - End with a compact "Master Prompt" suitable for video gen tools

4. **Offer refinements**:
   - Style variations (day/night, live performance vs narrative, etc.)
   - Shorter cuts (14s / 30s)
   - Shot-list or storyboard bullets

## Scene Prompt Template

For each scene:

```
[00:00–00:XX] Scene Title
Style: [genre aesthetic + lighting + color grade]
Camera: [shot type, movement, lens feel]
Action: [character/performance + environment]
Sync: "[exact lyric line or phrase]"
Atmosphere: [particles, weather, effects]
```

## Master Prompt Format

End every response with:

**Master Video Prompt**
A single dense paragraph (or 2–3 short paragraphs) combining all scenes, optimized for copy-paste into video generation tools. Include overall style, pacing, and key visual motifs.

## Style References

Load `references/style-guides.md` when the genre is specified or when the user wants a particular aesthetic (J-pop idol, K-pop, anime, tokusatsu, horror, cyberpunk, etc.).

Load `references/prompt-examples.md` for high-quality completed examples across lengths and genres.

## Common Requests

| User says | Do this |
|-----------|---------|
| "14-second anime music video" | Short-form, high-energy, 3–5 tightly synced scenes |
| "Full J-pop MV concept" | Full structure with verse/chorus breakdown + Master Prompt |
| "Sync these lyrics" | Map every major line to a visual beat |
| "K-pop rooftop / arcade / night city" | Apply corresponding style guide section |

## Output Rules

- Always time scenes when lyrics or duration are given
- Prefer concrete visual language over abstract ("neon pink rim light on wet asphalt" not "cool vibe")
- Keep character descriptions consistent across scenes
- Offer 1–2 optional variations at the end if the concept is open
