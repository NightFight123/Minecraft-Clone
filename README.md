# Minecraft Clone (browser)

A single-file voxel sandbox game in the spirit of Minecraft Java Edition, built with
[three.js](https://threejs.org/) and plain JavaScript. No build step, no dependencies to install.

## Play

Open `index.html` in any modern desktop browser (Chrome, Edge, Firefox). That's it.

It loads three.js from a CDN, so you need an internet connection the first time.
You can also serve it locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Features

- Infinite procedural terrain (chunks, hills, mountains, oceans)
- Biomes: plains, forest, desert, snow, mountains
- Caves, ores (coal, iron, gold, diamond), bedrock
- Trees, cacti, flowers, tall grass
- Day/night cycle with sun, moon, stars, dusk colors, drifting clouds
- Break & place blocks with block outline, hold-to-mine timing in survival
- 37 block types + items, procedural pixel-art texture atlas (60+ tiles)
- Tool progression: stick → wooden/stone/iron/diamond pickaxes and swords; ore mining is gated by pick tier (need iron pick for diamonds, etc.)
- Furnace block with smelting UI (raw iron/gold → ingots, cobble → stone, sand → glass, logs → charcoal)
- Torches that actually light up caves (dynamic point lights, 8 nearest glow)
- Beds: right-click to sleep through the night and set your respawn point
- Falling sand and gravel
- Drowning with an air meter
- Held-item viewmodel with swing animation, block break particles
- Passive mobs flee when hit; sneak (Shift) won't let you walk off edges
- Birch trees mixed into forests; mountains get snow caps above y=58
- Creative mode (flight, instant break, infinite blocks) and Survival mode
  (health, hunger, fall damage, mining drops, eating)
- Mobs: pigs (drop apples), sheep (drop wool), cows (drop steaks), chickens (drop feathers, glide), zombies (chase at night, burn at dawn) and creepers (chase, hiss, flash and explode up close)
- Crafting menu with 24 recipes + 6 furnace smelting recipes
- TNT: punch it to ignite — chain explosions
- Water with swimming and underwater fog
- Hotbar, inventory screen, sounds, F3 debug screen
- World saving to browser localStorage (Continue Saved World)

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Look |
| Space | Jump (double-tap: toggle flight in creative) |
| Shift | Sneak / fly down |
| W double-tap | Sprint |
| Left click | Break block / attack mob |
| Right click | Place block / eat apple |
| 1–9, mouse wheel | Select hotbar slot |
| E | Inventory |
| C | Crafting (survival) |
| G | Toggle creative / survival |
| F3 | Debug info |
| Esc | Pause menu (save world) |
