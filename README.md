# Sentinel Morphogen

**Shape a living organism with your bare hands.**

A real-time, hand-tracked, raymarched organism wrapped in a GPU particle swarm. Your fingertips turn into liquid light that fuses with the creature. Push it, pinch it, grab it, stretch it, and watch space bend around your hands.

**Live:** https://jameskeithharwood.com/sentinel-morphogen/

![Sentinel Morphogen](screenshot.png)

## Gestures

| Gesture | What happens |
|---|---|
| **Open palm** | Pushes a pressure wave through the swarm and bends space like a refracting bubble |
| **Fist** | Gravity well: the swarm falls into orbit and light lenses around your hand |
| **Pinch** | Spins up a vortex and births new particles at your fingertips |
| **Pinch the organism** | Grab it and drag it around, or throw it |
| **Pinch with both hands** | Stretch or shrink the organism |
| **Two open hands** | A plasma bridge streams between your palms |
| **Swipe** | Throws the swarm |

No camera? Mouse and touch work too: hover to stir, click (or touch) to pinch and grab, right-click or Shift-click for a fist. Leave it alone for a few seconds and a phantom hand keeps the organism alive.

**Keys:** `Q` quality · `S` shards / glow · `P` palette · `G` camera ghost · `F` fullscreen · `H` hide/show interface · `L` gesture legend

## How it works

Everything is one `index.html`, no build step.

- **Organism:** a signed-distance field sphere-traced every frame. Four orbiting lobes plus your hand blobs are blended with smooth unions; gyroid displacement gives it folded, tissue-like skin. Shading includes subsurface translucency from a thickness probe, thin-film iridescence, refraction, ambient occlusion and bioluminescent veins with travelling pulses.
- **Particles:** 65k to 1M particles simulated on the GPU (float textures, ping-pong, multiple render targets): curl-noise flow, cling-to-skin forces derived from the same distance field, and per-gesture force fields. They are drawn as tiny tumbling 3D triangles ("shards") whose flat faces catch the light and flash, or as soft glowing points (`S` switches), and depth-tested against the organism so they disappear behind it.
- **Post:** hue-drifting feedback trails, physically styled mip-chain bloom, hand-driven screen-space lensing, chromatic aberration, ACES tone mapping and grain.
- **Hands:** MediaPipe Hand Landmarker (runs locally in your browser; camera frames never leave your device). Depth is estimated from apparent hand size.
- **Adaptive quality:** the raymarch resolution scales itself to hold the frame rate. Quality presets go from 65k (Low) to 1M particles (Ultra).

Requires WebGL2 with float render targets (any recent desktop browser and most modern phones). A desktop GPU is recommended for High and Ultra.

## Credits

Conceived and directed by **James Keith Harwood II**.
Built with **Claude** (Anthropic) as partner and collaborator.

Part of the Sentinel family of apps at [jameskeithharwood.com](https://www.jameskeithharwood.com).
