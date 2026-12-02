# AOS V4 · Hybrid elemental bolt assets

26 PNG textures: 16 source-derived static textures, eight 4×4 projectile/impact flipbooks, one smoke atlas and one radial glow. Each elemental flipbook has 16 frames (256×256 px), row-major order, 1024×1024 atlas. Smoke uses 128×128 frames in a 512×512 atlas. All PNGs are RGBA. See manifest.json.

## Runtime
- Projectile: loop at roughly 30 fps, interpolate adjacent frames.
- Impact: one-shot, playback stretched to the chosen impact duration; bottom-ish anchor (0.79 in demo).
- Ground: alpha decal; align with ground plane. Glow: additive, tint by element.
- Fire: animated texture + independent trail and sparks. Ice and earth: generated faceted mesh + debris. Lightning: dynamic branch lines. These meshes and particle logic live in the HTML source, not separate mesh files.
- Source images were cropped and alpha-cleaned in V3; V4 adds procedural warping and temporal envelopes. These are prototype assets, not physically simulated or independently painted frames.
- Demo is self-contained: open the HTML in a WebGL-enabled browser, no CDN. Use the Hybrid layers checkbox to compare against static textures. Actual FPS and appearance must be validated on target devices.
- Visual timings are not gameplay damage events. Integrate with authoritative hit events before production.
