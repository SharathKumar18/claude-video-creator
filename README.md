# claude-video-creator

A collection of video creation skills and tools for Claude Code — build professional animated explainer videos, faceless shorts, and more, entirely in code.

---

## 🎬 Available Skills

### 1. Premium Explainer Video Skill
**Location:** `premium-explainer-skill/`

Create premium, fast-paced animated infographic explainers from a script and optional voice-over, then export an MP4.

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

#### Visual Styles (5 Total)

| Style | Best For | Background |
|-------|----------|------------|
| **Premium 3D Explainer** | Tech products, AI/ML concepts, dimensional storytelling | `assets/premium-3d.png` |
| **Whiteboard Explainer** | Educational content, process diagrams, step-by-step tutorials | `assets/whiteboard.png` |
| **Chalkboard Explainer** | Academic topics, math/science, nostalgic classroom feel | `assets/chalkboard.png` |
| **Sketchnote Explainer** | Creative concepts, personal stories, visual metaphors | `assets/sketchnote.png` |
| **Tablet Sketch Explainer** | Digital art, design process, modern hand-drawn aesthetic | `assets/tablet-sketch.png` |

All backgrounds follow a **light background rule** (white, warm white, or very light grey) with dark text and strong accent colors.

#### Quick Start — Interactive HTML Generator

1. Open `premium-explainer-skill/premium-explainer-generator.html` in a modern browser (Chrome, Edge, Safari, Firefox)
2. **Step 1 — Select Visual Style:** Click any style card (5 options). The style governs rendering, materials, camera motion, and export.
3. **Step 2 — Upload Audio (optional):** Drag/drop MP3, WAV, M4A, AAC, or OGG. If skipped, video renders with estimated pacing.
4. **Step 3 — Continue →** Opens the video studio workspace with:
   - Stage canvas (9:16 portrait, 1080×1920)
   - Audio source readout with duration
   - Timeline scrubber (seek through video)
   - Play/Pause, Restart, Save Video controls
5. **Step 4 — Save Video:** Renders at 30 fps, 12 Mbps. Keep tab open during export.
   - **Preferred:** MP4 (H.264 + AAC)
   - **Fallback:** WebM (VP9 + Opus) — saved honestly with a note if MP4 unavailable

#### Programmatic / Claude Code Integration (6-Step Workflow)

Follow the deterministic workflow in `SKILL.md`:

1. **Ask for script** — exact narration text
2. **Ask for title** — video title
3. **Ask for optional audio** — upload or generate voice-over
4. **Ask for visual style last** — choose from 5 styles or infer from script
5. **Create scene-specific animation** — each beat gets unique visual metaphor
6. **Render/assemble MP4** — final output with background music + sound effects

---

### 2. Faceless Shorts Skill
**Location:** `faceless-shorts-skill/` (separate download)

Make narrated faceless YouTube Shorts / TikToks / Reels fully in code with free local AI voice and word-synced captions, $0.

**Six Styles:**
- **Deep Dive 3D** — Zack D. Films-style 3D "what happens if" body/science explainers
- **Night File 3D** — Unsolved mysteries, true crime
- **Inside Out** — Flat 2D x-ray explainers
- **Stick Story** — Stick-figure survival scenarios
- **Paper Atlas** — History in cut paper with maps
- **Tall Tale 3D** — Funny true stories with flat 2D cartoon people in sunny 3D world

---

## 🎨 Creative Direction (Global Rules)

All skills share these principles from `SKILL.md`:

- **Light backgrounds everywhere** — white, warm white, or very light grey
- **Script-first** — build around meaning, not templates; split into short narration beats
- **Large, crisp typography** — headlines 72–110px on 1920×1080; supporting 36–52px
- **Clean geometric sans-serif** — deliberate hierarchy, generous whitespace, strong alignment
- **Energetic motion** — 2–4s visual beats, spring/ease-out entrances
- **Distinct transitions per scene** — match cut, directional wipe, scale-through, masked reveal, morph, split-screen, light/dip bright wipe
- **Data-rich visuals** — charts, diagrams, maps, timelines, labels, exploded views, process flows
- **Human figures when relevant** — for scale, emotion, user impact (polished 3D or editorial illustration)
- **Selective 3D** — physical products, machines, architecture, engineering
- **Visual continuity** — consistent type, palette, object style, lighting, camera language
- **Concise on-screen text** — phrases, numbers, labels, key ideas only (never full script)

---

## 📦 Rendering & Output Standards

| Spec | Value |
|------|-------|
| **Primary output** | MP4 (not HTML, storyboard, or prompt) |
| **Landscape** | 1920×1080 @ 30 fps |
| **Vertical** | 1080×1920 @ 30 fps |
| **Bitrate** | 12 Mbps (configurable) |
| **Audio** | Subtle background music with ducking; restrained SFX only when supporting motion |
| **QA checklist** | Duration ✓, Aspect ratio ✓, Readability ✓, Spelling ✓, Audio sync ✓, Transitions ✓, Scene variety ✓, Visual-narration alignment ✓ |

---

## 🚀 Getting Started

### Clone the Repository
```bash
git clone https://github.com/SharathKumar18/claude-video-creator.git
cd claude-video-creator
```

### Use the Premium Explainer Skill

**Option A: Interactive (no code)**
```bash
# Open in browser
open premium-explainer-skill/premium-explainer-generator.html
```

**Option B: With Claude Code**
```bash
# In your project, reference the skill
/skill premium-explainer-skill
# Follow the 6-step workflow prompts
```

---

## 📁 Repository Structure

```
claude-video-creator/
├── README.md                          # This file — main documentation
├── premium-explainer-skill/
│   ├── SKILL.md                       # Workflow + creative rules (source of truth)
│   ├── premium-explainer-generator.html  # Interactive video generator
│   ├── README.md                      # Skill-specific documentation
│   └── assets/
│       ├── background.png             # Global reference
│       ├── premium-3d.png
│       ├── whiteboard.png
│       ├── chalkboard.png
│       ├── sketchnote.png
│       └── tablet-sketch.png
└── faceless-shorts-skill/             # Separate download
    ├── SKILL.md
    ├── generator.html
    └── assets/
```

---

## 🔧 Technical Details

### Premium Explainer Generator Architecture

- **Canvas:** 1080×1920 (9:16 portrait), 30 fps target
- **Rendering:** Three.js WebGL (Premium 3D) + 2D Canvas fallback (all styles)
- **Audio:** Web Audio API for SFX scheduling + MediaRecorder for export
- **Export:** `MediaRecorder` with codec preference chain:
  1. `video/mp4;codecs=avc1.42E01E,mp4a.40.2` → MP4
  2. `video/mp4` → MP4
  3. `video/webm;codecs=vp9,opus` → WebM
  4. `video/webm;codecs=vp8,opus` → WebM
  5. `video/webm` → WebM
- **Deterministic:** `window.renderAt(t)` renders any timestamp independently
- **SFX System:** 12 synthesized events tied to 6 script beats (assembly clink, whoosh, chime, pulse, impact, shift, warning, glass, riser, snap, chord, cadence)

### Browser Requirements
- Chrome 80+, Edge 80+, Safari 14+, Firefox 75+
- `MediaRecorder` API support
- WebGL 2 (for Premium 3D style; falls back gracefully)

---

## 🤝 Contributing

1. Fork the repo
2. Create a new skill folder: `your-skill-name/`
3. Add:
   - `SKILL.md` — workflow, creative rules, style definitions
   - `generator.html` — interactive prototype (optional but recommended)
   - `assets/` — backgrounds, textures, reference images
   - `README.md` — skill documentation
4. Update root `README.md` with your skill
5. Submit PR

---

## 📄 License

MIT — free to use, modify, and distribute.

---

## 🙏 Credits

- **Three.js** — WebGL 3D rendering
- **Web Audio API** — Sound effect synthesis
- **MediaRecorder API** — Browser video encoding
- **Claude Code** — AI-assisted development workflow

---

**Repository:** https://github.com/SharathKumar18/claude-video-creator