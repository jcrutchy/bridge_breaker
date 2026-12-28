Here is a complete, single-file pure HTML5/CSS3/Vanilla JS game (BRIDGE BREAKER) inspired by those mobile track-shooter ads—built to actually be fun, fast, and playable both locally (just double-click index.html) and on GitHub Pages.
Highlights & Architecture
Zero Dependencies: 100% self-contained in one index.html file (works over file:// and HTTPS/GitHub Pages with no CORS or build steps).
Smooth 60+ FPS Performance: Uses hardware-accelerated HTML5 Canvas with exact 3D flat-plane perspective projection, devicePixelRatio capping, object pooling (no GC stutters), and zero expensive shadowBlur calls (glows use layered alpha shapes). Squad visuals cap at 36 rendered units while scaling bullet power seamlessly even at 1,000+ squad size.
Core Mechanics:
Shootable Gates: Shoot red negative gates (-10, ÷2) to flip them blue (+5, x2), or pick the better lane (+8, x2, x3).
Weapons & Crates: Grab Shotgun, Hyper SMG, Pierce Laser, and Rocket Launcher upgrades from weapon gates and supply crates.
Explosive Barrels: Blow up red hazard barrels to chain-wipe surrounding swarms.
Wave Bosses & Meta Shop: Defeat wave bosses to advance color biomes and spend earned coins on permanent upgrades (saved in localStorage).
Procedural Web Audio: Built-in retro/arcade synth SFX for shots, gate upgrades, explosions, and boss sirens (with a mute toggle).
