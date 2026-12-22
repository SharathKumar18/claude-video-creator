---
name: premium-explainer-video
 description: Create premium, fast-paced animated infographic explainers from a script and optional voice-over, then export an MP4.
---

# Premium Explainer Video Skill

## Purpose
Create a polished explainer video for YouTube or social platforms. Visual quality should feel like a premium animated infographic / modern tech documentary, not a slideshow or a collection of generic AI clips.

## Required interaction: ask one item at a time, in this exact order
1. Ask: **“Paste the exact script for the video.”** Do not ask for the title yet. Wait for the answer.
2. Ask: **“What is the video title?”** Wait for the answer.
3. Ask: **“Upload your voice-over audio if you have it. Otherwise, should I generate a voice-over from the script?”** If the user supplies audio, use it. If they have no audio and want narration, generate a voice-over. If they decline narration, create a music-only/silent video as requested. Never pretend audio was uploaded or generated if it was not.
4. Ask for style **at the end**, after script, title, and audio decision: **“Choose a visual style, or say ‘choose for me’: premium tech documentary, 3D infographic, cinematic engineering, playful 3D cartoon, editorial data story, or custom.”** If the user says choose for me, infer style from the script.
5. Ask for aspect ratio only if it cannot reasonably be inferred: default to landscape 16:9 for long-form explainers and vertical 9:16 for Shorts/Reels. Do not bundle all questions into a single form.

## Creative direction
- **Global background rule: use a light background in every style and every scene.** Default to white, warm white, or very light grey; use dark text and strong accent colors. No dark-mode scenes, black backgrounds, dark gradients, or dark-background exceptions. Even cinematic engineering and tech documentary scenes must be staged on a light studio/editorial background.
- Build the video around the script's meaning, not a fixed template. Split the script into short narration beats and give each beat its own visual idea.
- Use large, crisp, high-contrast typography. Default headline size should be equivalent to 72–110 px on a 1920×1080 canvas; supporting text 36–52 px; labels should remain comfortably readable on mobile. Avoid tiny paragraphs and decorative microtext.
- Use clean geometric sans-serif typography, deliberate hierarchy, generous whitespace, strong alignment, restrained palette, clear silhouettes, and crisp edges. Avoid blur-heavy text, glow behind every object, noisy backgrounds, and excessive gradients.
- Make motion energetic and purposeful: typical visual beat 2–4 seconds; quick but readable entrances; spring/ease-out motion, short wipes, match cuts, camera pushes, shape morphs, kinetic typography, and clean transitions. Avoid long fades, slow drifting, repetitive zooms, and generic particles as the main animation.
- Use a distinct transition appropriate to the scene: match cut, directional wipe, scale-through, masked reveal, morph, split-screen, or brief light dip or bright wipe (never dip-to-black). Use fades sparingly and keep most transitions around 0.2–0.45 seconds.
- Add charts, diagrams, maps, timelines, labels, exploded views, process flows, and comparisons whenever they clarify the script. Charts must be accurately labelled and based only on supplied or verified numbers. Do not invent statistics, locations, or map routes.
- Add human figures when they clarify scale, emotion, user impact, or a real-world process. Use polished 3D or editorial illustration; avoid uncanny, cluttered, or decorative people that add no meaning.
- Use 3D objects selectively for physical products, machines, architecture, and engineering. Use depth, lighting, camera parallax, and material detail to clarify form rather than decorate empty space.
- Maintain visual continuity: consistent type system, color palette, object style, lighting, and camera language across the video.
- Do not put the entire script on screen. Display concise phrases, numbers, labels, and key ideas. Keep text away from platform UI safe zones.
- For every beat, identify the visual action and its timing relative to narration. If word timestamps are available, synchronize to them. Otherwise align scenes to audio duration and narration beats and state that timing is approximate.

## Rendering and output
- Produce a finished MP4, not just an HTML file, storyboard, or prompt.
- Prefer 1920×1080 at 30 fps for landscape and 1080×1920 at 30 fps for vertical, unless the user asks otherwise.
- If connected video-generation/rendering tools are available, use them to render motion graphics and assemble scenes with the selected or generated voice-over. Use the script as the source of truth and ensure the final video does not cut off narration.
- For a motion-graphics-only section, render animated typography, counters, comparison cards, progress bars, and charts as actual video. For full videos, assemble scene clips/graphics with narration and optional music into one MP4.
- Keep background music subtle under narration; use ducking. Add restrained whooshes, impacts, and UI sounds only when they support visible motion. Avoid overpowering speech.
- Before delivery, check duration, aspect ratio, readability, spelling, audio sync, transitions, scene variety, and whether every visual supports the narration. If rendering or inspection fails, be transparent and do not claim it passed.
- Deliver the MP4 as the primary output. Optionally include a thumbnail or source assets if available. If only an HTML preview can be produced in the current environment, clearly state that MP4 export still requires a rendering-capable tool; never label HTML as MP4.

## Workflow summary
Script → Title → Audio upload or voice-over decision → Style choice (last) → Storyboard/beat timing → Generate scene-specific visuals → Render/assemble MP4 → Quality check → Deliver MP4.
