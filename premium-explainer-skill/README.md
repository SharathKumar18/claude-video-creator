# Premium Explainer Video Skill

This skill lets you create premium, fast-paced animated infographic explainers from a script and optional voice-over, then export an MP4.

## Contents

- `SKILL.md` — reusable workflow and creative rules
- `premium-explainer-generator.html` — interactive HTML prototype (style selector, 3D WebGL rendering, audio upload, timeline scrubbing, WebM/MP4 export)
- `assets/` — background images for each of the 5 visual styles

## Visual Styles & Backgrounds

| Style | Image |
|-------|-------|
| **Premium 3D Explainer** | `assets/premium-3d.png` |
| **Whiteboard Explainer** | `assets/whiteboard.png` |
| **Chalkboard Explainer** | `assets/chalkboard.png` |
| **Sketchnote Explainer** | `assets/sketchnote.png` |
| **Tablet Sketch Explainer** | `assets/tablet-sketch.png` |

All backgrounds use a **light background** rule (white, warm white, or very light grey) with dark text and strong accent colors, per the global style guide.

## Usage

### Interactive HTML Generator (no local rendering needed)

1. Open `premium-explainer-generator.html` in a modern browser (Chrome, Edge, Safari, or Firefox).
2. **Step 1 — Select Visual Style:** Click on any style card to choose your visual direction. The selected style governs scene rendering, materials, camera motion, and export.
3. **Step 2 — Upload Audio (optional):** Drag and drop an audio file (MP3, WAV, M4A, AAC, OGG), or skip to generate a voice-over from your script. If you have no audio, the video will be music-only/silent.
4. **Step 3 — Continue:** Click → to open the video studio workspace, where you'll see:
   - The stage canvas with your chosen style
   - Audio source readout with duration
   - Timeline scrubber (seek through the video)
   - Play/Pause, Restart, and Save Video controls
5. **Step 4 — Export:** Click **Save video** to render the MP4 (or WebM if MP4 encoding isn't supported). The export uses `MediaRecorder` at 30 fps with a 12 Mbps bitrate. Keep the tab open during rendering.

### Programmatic / Claude Code Integration

The skill follows a deterministic 6-step workflow documented in `SKILL.md`:

1. **Ask for script** — the exact text for the video narration
2. **Ask for title** — the video title
3. **Ask for optional audio** — upload or generate voice-over
4. **Ask for visual style last** — choose from the 5 styles or let the system infer from the script
5. **Create scene-specific animation** — each script beat gets its own visual metaphor
6. **Render/assemble MP4** — final output with optional background music and sound effects

### Files in this Skill

| File | Purpose |
|------|---------|
| `SKILL.md` | Full workflow, creative direction rules, and style definitions |
| `premium-explainer-generator.html` | Interactive browser-based video generator |
| `assets/background.png` | Global light-background reference image |
| `assets/premium-3d.png` | Premium 3D Explainer style background |
| `assets/whiteboard.png` | Whiteboard Explainer style background |
| `assets/chalkboard.png` | Chalkboard Explainer style background |
| `assets/sketchnote.png` | Sketchnote Explainer style background |
| `assets/tablet-sketch.png` | Tablet Sketch Explainer style background |

## Creative Direction (from SKILL.md)

- **Global background rule:** Light background in every scene (white, warm white, or very light grey)
- Build video around script meaning, not a fixed template — split script into short narration beats, each with its own visual idea
- Large, crisp, high-contrast typography (headline: 72–110 px on 1920×1080; supporting text: 36–52 px)
- Clean geometric sans-serif typography, deliberate hierarchy, generous whitespace, strong alignment, restrained palette
- Energetic, purposeful motion: typical visual beat 2–4 seconds, quick but readable entrances, spring/ease-out motion
- Distinct transitions per scene (match cut, directional wipe, scale-through, masked reveal, morph, split-screen, or brief light/dip bright wipe)
- Add charts, diagrams, maps, timelines, labels, exploded views, process flows, and comparisons whenever they clarify the script
- Add human figures when they clarify scale, emotion, or user impact — use polished 3D or editorial illustration
- Use 3D objects selectively for physical products, machines, architecture, and engineering
- Maintain visual continuity: consistent type system, color palette, object style, lighting, and camera language across the video
- Never put the entire script on screen — display concise phrases, numbers, labels, and key ideas only
- For every beat, identify the visual action and its timing relative to narration

## Rendering & Output

- Produce a finished MP4 (not just HTML, storyboard, or prompt)
- Prefer 1920×1080 at 30 fps for landscape, 1080×1920 at 30 fps for vertical
- Background music subtle under narration with ducking; restrained whooshes, impacts, and UI sounds only when they support visible motion
- Before delivery: check duration, aspect ratio, readability, spelling, audio sync, transitions, scene variety, and whether every visual supports the narration
- **Deliver the MP4 as the primary output.** Optionally include a thumbnail or source assets.

## Export Behavior

The HTML generator exports via the browser's `MediaRecorder`:

- **Preferred:** `video/mp4;codecs=avc1.42E01E,mp4a.40.2` → MP4 file
- **Fallback:** `video/webm;codecs=vp9,opus` → WebM file
- If the browser cannot produce MP4, the file is saved honestly as WebM with a clear note
- Exported filename: `explainer-video.mp4` or `explainer-video.webm`
- Exported size: ~1–5 MB depending on duration and complexity

## Need an MP4 renderer?

The included HTML file alone does not export a finished MP4 in all environments. If rendering or inspection fails, be transparent — do not claim it passed. A rendering-capable tool (local Three.js + FFmpeg pipeline or browser with MP4-supporting MediaRecorder) is required for actual MP4 output.