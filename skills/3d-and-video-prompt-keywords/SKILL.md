---
name: 3D and video prompt keywords
description: Use when building or prompting Three.js/WebGL 3D scenes, or writing AI video generation prompts with technical rendering, lighting, camera, and shader keywords.
---

# 3D and video prompt keywords

Use these technical rendering and cinematography keywords to turn flat AI-generated 3D scenes (Three.js/WebGL) and video prompts into polished, filmic visuals.

## 10 Three.js / WebGL rendering keywords
Apply one layer at a time or stack them in a single prompt:

1. **Displacement mapping + triplanar texturing** — Adds real geometric bumps and crevices without stretching textures on steep rock or vertical faces.
2. **Instanced foliage + wind** — Replaces blocky placeholders with dense branching trees, grass, and organic forms swaying in wind.
3. **Image-based lighting (IBL) + tone mapping** — Lets the sky/environment light every surface with filmic color response (usually the biggest visual leap).
4. **Soft shadows (PCSS)** — Contact-hardening shadows that blur naturally the farther they fall from the caster.
5. **Ambient occlusion (GTAO)** — Subtle dark shading inside corners, crevices, and contact seams where surfaces crowd together.
6. **Flow-map water** — Animates directional flowing water across waterfalls, rivers, and streams instead of flat static planes.
7. **Soft particles** — Depth-faded mist, spray, smoke, and sparks without hard intersection lines.
8. **Height fog** — Atmospheric haze that thickens at lower altitudes to create depth and scale.
9. **Volumetric god rays** — Visible light shafts cutting through trees, arches, smoke, or floating dust.
10. **Emissive + bloom** — Makes lanterns, embers, neon, and bright light sources emit a genuine soft halo.

## Additional cinema & texture keywords
- **Optics & camera:** `35mm anamorphic lens`, `shallow depth of field`, `handheld dynamic camera movement`, `slow-motion impact beats`, `low-angle push-in`.
- **Lighting & shaders:** `golden-hour rim lighting`, `subsurface scattering` (wings, skin, leaves, translucent edges), `wet specular reflections`, `firelight flicker`.
- **Finishing & audio:** `rich 35mm film grain`, `theatrical color grading`, `natural foley sound design`.

## Choosing the prompt mode
- **Keyword-stacked mode (no shot list):** Use when the user wants atmosphere/quality without micromanaging frames. Write one tight paragraph: subject + action + lens/optics + lighting/shaders + texture/particles + audio + film grading.
- **Storyboarded mode:** Use when pacing and specific story beats matter. Open with one style/camera/audio line, then break into timestamped beats (`Setup`, `Confrontation`, `Action`, `Climax`, `Resolution`) with concrete camera movement and sound cues.
- Do not mix timestamped frame direction into a prompt when the user asked for keyword-only prompting.
