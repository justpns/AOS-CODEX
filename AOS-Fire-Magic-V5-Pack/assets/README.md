# AOS Fire Magic Lab V5

Standalone HTML preview with a WebGL ray-marched procedural fire volume and a Canvas fallback. The preview covers Ring of Fire (5-tile radius, 7 seconds, 3 hits) and Firewall (7-tile length, 5 seconds, 10 hits), using the source handoff values at rank 5. Projectile textures are excluded from this V5 preview. Other included textures remain available for reuse; the optional noise PNG is not bound in the renderer, which uses analytical noise.

The recommended preview profile is height 2, density 0.75, turbulence 0.7, smoke 0.3, glow 0.75 and speed 0.9, with Medium quality for a balanced visual and performance baseline. Wall width, flame height, fixed world-space positioning and hit spacing are visual assumptions. No actual damage or hit-event simulation is performed; Ignite and Knockback are not implemented. Open the HTML locally in Chrome or another modern browser. Drag to orbit; wheel to zoom.
