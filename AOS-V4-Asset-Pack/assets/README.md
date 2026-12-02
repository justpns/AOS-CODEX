# AOS V4 · Hybrid elemental bolt assets

26 PNG textures: 16 source-derived static textures, eight 4×4 projectile/impact flipbooks, one smoke atlas and one radial glow. Each elemental flipbook has 16 frames (256×256 px), row-major order, 1024×1024 atlas. Smoke uses 128×128 frames in a 512×512 atlas. All PNGs are RGBA. See manifest.json.

## Runtime
- Projectile: loop at roughly 30 fps, interpolate adjacent frames. The demo launches from the player hand, follows an arcing path to the aimed hit point, then ends before the impact one-shot begins.
- Impact: one-shot, playback stretched to an element-specific duration; bottom-ish anchor (0.79 in demo). A short contact flash, element-specific ground ring, and different particle counts shape the follow-through.
- Ground: alpha decal; align with ground plane. Glow: additive, tint by element.
- Fire: quick sparks and smoke. Ice: a tighter shard burst and cold mist. Earth: a wider ground ring, heavier debris and dust. Lightning: a brief flash and branching arcs. These meshes and particle logic live in the HTML source, not separate mesh files. Timing in anticipation/travel/impact milliseconds is Fire 110/420/360, Ice 110/320/480, Lightning 50/100/180 and Earth 130/360/620.
- Source images were cropped and alpha-cleaned in V3; V4 adds procedural warping and temporal envelopes. These are prototype assets, not physically simulated or independently painted frames.
- Demo is self-contained: open the HTML in a WebGL-enabled browser, no CDN. Hybrid layers are always enabled in the preview. Actual FPS and appearance must be validated on target devices.
- Visual timings are not gameplay damage events. Integrate with authoritative hit events before production.


Bolt launch points are randomized over a 2.5-tile radius above the aimed enemy area. Every hit automatically emits a softer Echo 220 ms later along the same path; this has no user-facing toggle.

