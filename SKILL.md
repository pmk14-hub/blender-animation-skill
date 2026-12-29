---
name: animate-blender-reels
description: Build, light, animate and render editable 3D scenes in Blender for Reels, Shorts and cinematic environment shots. Use for new Blender animations, camera fly-throughs, scene look development, or applying the user's seven preferred material, lighting and color techniques to existing Blender projects.
---

# Animate Blender Reels

## Set up the shot

- Honor the brief, references, duration, aspect ratio, visual style and existing project settings the user wants kept. For an unspecified Reel, start with a silent 6-second shot, 24 fps, 9:16, aiming for 1080 × 1920. Keep the key action clear of the lower caption area and right-hand controls. Adapt this for other formats.
- Locate the intended Blender installation and run a background probe for version, available render devices, view transforms and compositor sockets. Use the user's installed Blender when requested. Use a separate process, work on a copy and preserve original scenes, unsaved work, preferences and output files.
- Block a distinctive focal point, midground and foreground in real 3D. Compose in the final camera, check silhouettes on a small portrait preview and place fine detail where it will resolve. Set units before tuning lights and textures. Organize editable objects by role and instance repeated assets.
- Animate one motivated camera move with visible parallax. Keep the horizon stable. Add secondary movement with a cause, such as flags responding to wind or water rippling. Offset phases and check collisions. For a loop, match position, speed and all secondary animation across the seam. Render frames 1 through N with the matching endpoint at N+1.

## Apply the seven look preferences

Implement each compatible technique and check its effect in a rendered frame. Adapt intensity to the scene. Respect explicit style overrides. Identify substitutions if project constraints prevent an effect.

1. **Normal mapping.** Use a correctly oriented tangent-space RGB normal map set to Non-Color, a UV map with consistent scale, a Normal Map node and the Principled Normal input. Start subtly and check under raking light. Use actual geometry for silhouettes. Treat scalar height as bump or convert it to a normal map.
2. **Roughness mapping.** Drive Principled Roughness with a linear scalar map or procedural mask. Remap to plausible ranges, starting around 0.1–0.25 for wet patches and 0.6–0.9 for chalky walls. Inspect reflected highlights as the camera moves.
3. **Soft shadows.** Set key direction first. Tune Sun angle or area-light dimensions for a visible penumbra and tight contact at the base. Maintain enough sky fill for readable shadow detail.
4. **Ambient occlusion.** Use a short-range AO shader, supported engine setting or a masked AO pass. Mix lightly into crevices. Check corners and ground contacts for excessive darkening, especially with path-traced indirect light.
5. **Volumetric lighting.** Use bounded low-density scatter in a backlit region with an opening or occluder to shape the light. Start with optical depth around 0.05–0.2 along the intended path (density times path length in scene units). Check foreground contrast, noise and flicker.
6. **Emissive bloom.** Use emissive materials and matching practical lights where needed. Feed scene-linear render layers through a compositor Glare node in Fog Glow or Bloom mode, then connect to the active output. Set the threshold above diffuse whites. Keep visible lamp edges and prevent glow from washing out the sky.
7. **ACES tone mapping.** Select an available ACES view transform, preferring ACES 2.0 when compatible. Inspect skin tones, saturated hues, black levels and highlight roll-off. Set exposure using the brightest important frame. Apply the display transform once, retaining linear data for EXR. If ACES is unavailable, report the actual fallback by name.

Inspect sockets at runtime. In Blender 5.3, check scene.compositing_node_group, a compositor node tree with an Image output on NodeGroupOutput, and the Glare node's Type, Strength, Threshold and Size inputs. Older versions can use different properties.

## Render and verify

- Test first, middle and last frames at reduced resolution. Time a representative frame, check GPU memory and estimate the total. Prefer denoising, instancing, cheaper background assets and bounded volumes before reducing resolution or frame count. Avoid baking machine-specific GPU preferences into the user's settings.
- Render a numbered image sequence to a fresh folder. Check frame continuity, animated details, exposure consistency and any loop seam. Encode an H.264 MP4 in yuv420p with fast start for a Reel. Probe decoded dimensions, duration, frame rate and frame count. Inspect decoded frames at phone scale. Keep audio silent unless requested or provided.
- Pack external dependencies or use portable relative paths. Save the editable .blend with active camera, meaningful timeline markers and safe output paths. Reopen it in a clean background process and check for missing assets. Deliver requested files and state the actual settings, substantive creative assumptions and any missing or preview-only effects. Distinguish a render-ready scene from a rendered video.
