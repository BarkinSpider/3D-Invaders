# Nebula Invaders — 3D Space Invaders

Modern 3D space invaders built with Three.js — a single HTML file. Realistic lighting and soft shadows, voxel invaders, enemy spaceships (bonus mothership + fighter squadrons), destructible bunkers, and a double-shot power-up.

**[▶ Play online](https://barkinspider.github.io/NebulaInvaders/)**

Part of the [Chateau Lake game collection](http://oracle.inetd.com/games/) — coded by Qwen4 on a home PC using Basalt and Strata.

## Version

**v1.6.0** (2026-12-23)

- v1.6.0 — touch controls: on-screen ◀ ▶ / FIRE / BOMB buttons on touch devices, tap to launch/restart; FPS counter added.
- v1.5.5 — fix: wave-clear flash now names the wave you just finished.
- v1.5.4 — losing your last life now plays a firework celebration before the game over screen.
- v1.5.3 — last-life encouragement banner; firework celebration when a wave is cleared.
- v1.5.2 — enemy spaceships restyled: silver mothership, crimson fighters, rotating wobble animation.
- v1.5.1 — smart bomb also fires with ALT; arrow keys locked against page scroll.
- v1.5.0 — brighter ship with idle wobble; smaller invaders; wider marching field with animated step-down at the edges.
- v1.4.0 — spaceship kills now award a random bonus (5s double fire, extra life, or a homing multi-kill smart bomb fired with SHIFT); on-screen reward flash.
- v1.3.0 — nebula clouds, companion moon, and meteors enrich the backdrop.
- v1.2.0 — richer layered laser-fire sound; Saturn-like banded gas giant with rings as planet backdrop.
- v1.1.0 — brighter wings, flame exhaust, firing boom + pump recoil effect.
- v1.0.0 — first release: 3D scene with shadows/lighting, escalating waves, enemy spaceships with big-explosion + screen-shake kills, destructible defenses, 4-second double-shot reward.

## Play

- ← → or A / D to move, SPACE to fire, SHIFT / ALT for smart bomb
- Touch devices: on-screen ◀ ▶ move buttons plus FIRE and BOMB buttons; tap to launch/restart
- Shoot spaceships for bonus points and 4 seconds of double bullets
- R to restart after game over

## Run

Open `index.html` in any browser (needs internet access for the Three.js CDN), or serve the folder:

```
python3 -m http.server 8080
```

## Deploy

GitHub Pages serves this repo from the `main` branch root — or copy `index.html` to any web server subfolder.