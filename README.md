# <img src="assets/icon.svg" width="36" alt=""> Animate Blender Reels

A Codex skill for creating short, vertical 3D animations in Blender. Describe a scene, a camera move and a mood. The skill guides Codex through composition, lighting, animation, test renders and export.

**Default shot** · 9:16 portrait · 1080 × 1920 · 24 fps · 6 seconds · 144 frames · silent

## Quick start

1. Download or clone this repository. Name the folder containing [SKILL.md](SKILL.md) `animate-blender-reels`.
2. Copy that folder into **one** of the [Codex skill locations](https://developers.openai.com/codex/skills/). Use `.agents/skills/` in your project for that project alone, or `~/.agents/skills/` in your home directory for all your projects.
3. Open the project in Codex and type `$animate-blender-reels` followed by your shot description.

For a project installation, the instruction file should be at `.agents/skills/animate-blender-reels/SKILL.md`. Keep the `agents` and `assets` folders beside it.

**Do I need Blender?** You can plan a shot without it. To build, edit or render the 3D scene, Codex needs access to a computer that can run [Blender](https://www.blender.org/download/). For MP4 delivery, an encoder such as [FFmpeg](https://ffmpeg.org/) must also be available. The repository contains instructions for Codex. There is no Blender add-on to install.

## Try it with Marigold Lane

> Use $animate-blender-reels to create a six-second shot of a South Indian village just after a rain shower. Start beside a bicycle with a basket of marigolds. Move slowly toward the temple gateway as swifts cross the sky. Let the lanterns reflect in puddles and keep the gateway clear of the caption area. Render a vertical MP4 and save the editable Blender project with its textures packed.

To test the composition before committing to a full render, add **“Show me frames 1, 72 and 144 at quarter resolution first.”**

## Seven visual techniques

The skill adapts each effect to the scene and asks Codex to check the result in a rendered frame.

| Technique | What to look for in Marigold Lane |
| --- | --- |
| Normal mapping | Light catches fine plaster texture without adding geometry to the walls. |
| Roughness mapping | Lantern reflections stay sharp in puddles and spread across damp stone. |
| Soft shadows | The bicycle casts a shadow that softens away from its tyres. |
| Ambient occlusion | Subtle shading grounds the pots and brings out the joints in the steps. |
| Volumetric lighting | Backlight catches the mist between the palms while the foreground stays clear. |
| Emissive bloom | Lanterns glow without losing the outlines of their frames. |
| ACES tone mapping | Bright sky and warm lamps retain colour and detail. The skill prefers ACES 2.0 when available and asks Codex to name any fallback. |

## Working with an existing scene

Give Codex the path to your `.blend` file and name anything you want preserved. For example, try this prompt.

> Use $animate-blender-reels to make a five-second loop from my courtyard scene. Keep the buildings and materials unchanged. Animate the pennants and move the camera gently from side to side. Save a copy and check the loop seam before exporting.

At 24 fps, a five-second loop contains 120 frames. Match frame 121 to frame 1, then export frames 1–120 so the first frame plays only once per cycle.

## Delivery checks

- **Editable project** — Reopen the saved `.blend` and check the active camera, timeline markers and texture paths.
- **Video** — Check the decoded H.264 MP4 for the requested dimensions, frame rate, duration and frame count.
- **Phone preview** — Watch for flickering shadows or haze, clipped highlights and important action under captions or playback controls.

The [skill instructions](SKILL.md) define the workflow. [openai.yaml](agents/openai.yaml) supplies the display name and suggested prompt, and [icon.svg](assets/icon.svg) is the skill icon.
