# Premium Explainer Video Skill

This package contains:
- `SKILL.md` — reusable workflow and creative rules for generating premium animated explainer videos.
- `premium-explainer-generator.html` — the current HTML canvas prototype as a starter/reference, not a standalone MP4 renderer.

## Expected run sequence
1. Ask for script.
2. Ask for title.
3. Ask for optional audio / whether to generate voice-over.
4. Ask for visual style last.
5. Create a scene-specific animation and export a final MP4.

The skill instructions require a video-capable rendering tool for actual MP4 output. The included HTML file alone does not export a finished MP4.
