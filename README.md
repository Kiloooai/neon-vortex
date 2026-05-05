# Neon Vortex

A swirling particle flow field with spiral arms and neon glow. Particles follow a rotating vortex pattern, creating mesmerizing spirals that converge toward the center. Move your mouse to attract or repel particles; click to burst new ones.

**Live:** https://kiloooai.github.io/neon-vortex

## Features

- **Vortex flow field** — Particles spiral inward under tangential velocity and weak radial pull
- **Color cycling** — Neon hues shift smoothly over time
- **Mouse interaction** — Attract/repel particles with cursor movement
- **Click burst** — Add 50 particles instantly at click location
- **Trail fade** — Motion blur effect via background alpha fade
- **Customizable** — Particle count, vortex strength, rotation speed, trail fade, mouse force, color speed

## Controls

| Slider | Effect |
|--------|--------|
| **Particles** | Number of active particles (100–5000) |
| **Vortex Strength** | Tangential velocity multiplier |
| **Rotation Speed** | Overall rotation bias (can reverse direction) |
| **Trail Fade** | Background fade amount (motion blur length) |
| **Mouse Force** | Strength of mouse attraction/repulsion |
| **Color Speed** | Hue-shift rate |

- **Pause** — Stop simulation
- **Reset** — Clear all particles (they respawn automatically to maintain count)

## Visual Behavior

Particles leave fading trails, creating a swirling neon vortex. As they spiral inward, they accelerate due to conservation of angular momentum simulated by the vortex field. The mouse can disrupt the flow, creating ripples and eddies.

## Running

Open `index.html` directly in a browser.

```bash
npx serve .
```

MIT License.
