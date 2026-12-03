# Sentinel Morphogen

**Feed, light and shape living cells with your bare hands. Watch them grow a nervous system, divide, and spread into a colony across the whole map over about an hour.**

A real-time, hand-tracked, raymarched creature with a glass body you can see inside. It eats drifting crystal shards, digests them only in the light of your open hand, pumps the energy through its vessels to a beating heart, and breathes out glowing spores that slowly turn back into food. A closed, living loop you can play with.

**Live:** https://jameskeithharwood.com/sentinel-morphogen/

![Sentinel Morphogen](screenshot.png)

## The life cycle

1. **Food:** tiny crystal triangles drift in the current. A hungry cell draws them toward itself.
2. **Eating:** shards that touch the skin are swallowed into the **stomach**, a vacuole of glowing green acid where they churn.
3. **Light:** your open palm is the cell's sun. Its **chloroplasts** turn to face you and glow; only in light does digestion happen. In the dark it can still eat, but the food just piles up.
4. **Metabolism:** digested food becomes golden sparks that pulse along a **vessel** to the **heart** (a mitochondrion), which beats faster the harder it works.
5. **Waste:** the spent energy leaves through a pore as soft glowing **spores**, which drift away and slowly recrystallize into new food. Nothing is ever lost.

6. **The mycelial web:** hundreds of thousands of explorer agents sprout from the membrane, follow each other's trails and the scent of food, and grow a glowing slime-mold network around the cell. Food that drifts onto a strong vein rides it home, like nutrients streaming through mycelium. Sow food somewhere with a pinch and the web grows a road to it; move the cell and new roads grow from where you put it.

7. **Lineage:** a cell full of energy divides. Its body pinches into an hourglass, its organs duplicate, and two daughters drift apart, each inheriting its parent's colour, metabolic rate and size with small mutations. Each cell has its own stomach, heart and energy, and food it swallows goes to its own stomach, so you tend a family. A cell left starving in the dark too long dissolves back into spores (the last one never does). The panel shows each living cell as a coloured dot and the generation count.

8. **Spread:** everything you see zoomed all the way out is living space. Particles float freely across it, the web reaches further as the colony ages (new explorers also branch off existing veins), and cells migrate across the map, giving their relatives room. Each cell matures while it is well fed and lit (the Growth bar), grows as it matures and divides when mature: about 20 minutes per generation, the first division around minute 12, and a full colony in roughly an hour of good care. Neglected cells barely mature.

Energy makes a cell grow, its veins glow, its heart race and its web flourish. Starve it of light and it dims and waits. The panel at the bottom left shows Light, Stomach, Energy and Metabolism live.

## Gestures

| Gesture | What happens |
|---|---|
| **Open palm** | Becomes the cell's sun: lights its chloroplasts so it can digest; light pressure pushes the swarm and bends space |
| **Fist** | Gravity well: herd food toward the cell; light lenses around your hand |
| **Pinch** | Spins up a vortex and sows new food at your fingertips |
| **Pinch a cell** | Grab it and drag it around, or throw it |
| **Pinch with both hands** | Stretch or shrink the nearest cell |
| **Two open hands** | A plasma bridge streams between your palms |
| **Swipe** | Throws the swarm |

No camera? **Mouse:** hover to shine light (and stir), click to pinch and grab, right-click or Shift-click for a fist. **Touch:** drag one finger to be the sun, double-tap and hold to pinch (grab or sow food), two fingers for two suns and a plasma bridge. Leave it alone for a few seconds and a phantom hand keeps the organism alive.

**Zoom:** scroll wheel, the − / + buttons, or `+` / `−` keys (`0` resets). Back way off to see the whole swarm like a living galaxy, or push in close to watch the organs work.

**Keys:** `Q` quality · `[` / `]` particle brightness · `C` plankton cloud on/off · `N` mycelial web on/off · `P` palette · `G` camera ghost · `F` fullscreen · `H` hide/show interface · `L` gesture legend

## How it works

Everything is one `index.html`, no build step.

- **The cell:** sphere-traced signed-distance fields every frame. The membrane is a glass shell (smooth-union lobes plus your hand blobs, gyroid ripples, thin-film iridescence, bioluminescent veins). Each ray refracts through it and marches the interior: opaque organs (beating heart with folded cristae, swirling nucleus, six sun-tracking chloroplasts) plus volumetric stomach acid and vessels with peristaltic pulses.
- **Particles:** 65k to 1M particles simulated on the GPU (float textures, ping-pong, multiple render targets), each carrying a metabolic state: food, swallowed, energy in transit, spore. Colour is arranged by place in slowly turning bands, so overlapping particles keep their hue instead of adding up to white, and a sparse plankton layer of soft, vivid, twinkling glows rides the same currents. Food is drawn as tiny tumbling 3D triangles whose flat faces flash in the light; energy and spores are glowing points. Particle-state counts are read back asynchronously from the GPU to drive the cell's hunger, energy, growth and heartbeat.
- **Anti-aliasing:** coverage-blended silhouettes in the ray tracer, jittered temporal supersampling of the ray-traced scene, analytic edge smoothing on every shard, and a final FXAA pass that leaves lone bright pixels (particles) untouched so the swarm stays crisp.
- **Clarity:** particles passing in front of any cell fade to a whisper (a clear view that follows each cell), distant particles recede with atmospheric depth, and bloom uses a soft threshold so only bright things glow.
- **Goo:** space itself is a low-resolution displacement field with mass, viscosity and a soft spring home. Moving hands drag it, an open palm inflates it, a fist sucks it in, a pinch twists it; on release it oozes back over a couple of seconds with a slight wobble, and the light trails are carried along by it.
- **Hand smoothing:** a one-euro style filter smooths camera jitter when hands move slowly while staying responsive when they move fast.
- **Post:** hue-drifting feedback trails, physically styled mip-chain bloom, hand-driven screen-space lensing, chromatic aberration, ACES tone mapping and grain.
- **Mycelial web:** a physarum (slime-mold) agent simulation: each agent senses a trail field with three sensors, steers toward the strongest signal of trail and food scent, and deposits; the field diffuses and decays. Rendered on a plane behind the cell, so it is seen directly and refracted through the membrane, and it feeds back into the particle simulation as streaming currents.
- **Hands:** MediaPipe Hand Landmarker (runs locally in your browser; camera frames never leave your device). Depth is estimated from apparent hand size.
- **Runs on phones and big GPUs alike:** the population cap follows the mode (2 cells on Lite, 3 on Low, 5 on Med, 6 on High, 8 on Ultra). Five modes, from Lite (37k particles, for phones) through Low, Med and High to Ultra (1M particles, 590k web agents, 2048² web field). The starting mode is picked from the device, the ray-traced resolution adapts every second, and if a device still can't keep up it steps down a mode on its own. Tap the quality button to choose.

Requires WebGL2 with float render targets (any recent desktop browser and most modern phones). A desktop GPU is recommended for High and Ultra.

## Versions

The newest version is always the live one. Earlier versions are archived and still playable:

- [v1 · first light](https://jameskeithharwood.com/sentinel-morphogen/v1/): the original glowing organism and plasma swarm
- [v2 · crystal shards](https://jameskeithharwood.com/sentinel-morphogen/v2/): the swarm as tumbling 3D triangles
- [v3 · metabolism](https://jameskeithharwood.com/sentinel-morphogen/v3/): the glass-bodied cell that eats, digests in your light and breathes out spores
- [v3.1 · smooth & zoom](https://jameskeithharwood.com/sentinel-morphogen/v3-1/): anti-aliased edges throughout and a camera you can pull back or push in
- [v4 · mycelial web](https://jameskeithharwood.com/sentinel-morphogen/v4/): the cell grows a slime-mold nervous system that farms food for it; Lite mode and touch controls for phones
- [v5 · lineage](https://jameskeithharwood.com/sentinel-morphogen/v5/): cells divide and pass on mutated traits; tend a family of up to four
- [v5.1 · brilliance](https://jameskeithharwood.com/sentinel-morphogen/v5-1/): the particle swarm restored to full sparkle (anti-aliasing no longer blurs particles)
- [v5.2 · plankton colour](https://jameskeithharwood.com/sentinel-morphogen/v5-2/): a vivid glowing plankton cloud, colour arranged in slowly turning bands so the swarm reads as coloured streams instead of white, and colour-preserving tone mapping
- [v5.3 · clear view](https://jameskeithharwood.com/sentinel-morphogen/v5-3/): no more fog: bloom lifts only bright things, particles passing in front of a cell fade so you see it clearly, distant particles recede with depth, shorter trails
- [v6 · spread](https://jameskeithharwood.com/sentinel-morphogen/v6/): the whole zoomed-out view is living space; particles float freely; the web spreads map-wide; cells migrate; a colony of up to eight grows over about an hour
- **v6.1 · goo** (current): space is a viscous, springy goo your hands push around; it oozes back instead of snapping; smoother hand tracking

## Roadmap

Ideas we are exploring next, roughly in order:

- ~~**Lineage:** cells divide and inherit mutated traits~~ (shipped in v5). Next for it: a lineage tree you can open, and saving a favourite cell to come back to.
- **WebGPU engine:** move the simulation to compute shaders (with a WebGL fallback for phones and older devices) to unlock particles that interact through shared grids.
- **Jelly body:** an MLS-MPM soft-body simulation so the cell wobbles, ripples and sloshes when you poke it.
- **Image digestion:** drop in a photo, it dissolves into shards, the cell eats it, and its spores slowly drift back to re-form the picture. Zoom in to move individual pixels.
- **Habitats:** float the cell inside a real place scanned with a phone (Gaussian splatting), refracting the scene through its body.
- **Sound:** a heartbeat, digestion and the web's pulses as an ambient soundscape.

## Credits

Conceived and directed by **James Keith Harwood II**.
Built with **Claude** (Anthropic) as partner and collaborator.

Part of the Sentinel family of apps at [jameskeithharwood.com](https://www.jameskeithharwood.com).
