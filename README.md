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
- **20 TPS tick loop** — a real game-tick accumulator driving fluids, random ticks and weather,
  exactly like the Java server's 50 ms tick
- **Block-light flood fill** — torches/glowstone/lava propagate light 0–15 into cave meshes with
  smooth per-face lighting (no more point-light hack)
- **Fluid dynamics** — water and lava spread, level, drain, and mix: lava + water → obsidian or
  cobblestone, flowing updates scheduled on tick boundaries
- **Weather** — clear / rain / thunderstorm with rain particles, storm-darkened sky, and
  lightning strikes that flash the screen and **charge creepers** (bigger explosion)
- **Farming** — hoe grass/dirt into farmland, plant seeds, watch 4-stage wheat grow via random
  ticks (needs nearby water or the farmland dries out), harvest into wheat + seeds
- **Bread** (3 wheat) and iron armor (helmet/chestplate/leggings/boots, craftable and equippable)
- **XP and levels** — the real Java formula (2L+7 / 5L−38 / 9L−158), gained from mining coal and
  diamond, killing mobs, and smelting
- **Hunger/exhaustion simulation** — sprinting, jumping and healing burn saturation exactly like
  vanilla; starving stops at half a heart
- **Lava damage** — swim in it and it hurts (and slows you)
- **Skeletons** — shoot arrows with line-of-sight, strafe and keep their distance, burn at dawn,
  spawn at night alongside zombies and creepers
- **Redstone** — levers, redstone wire with real 0–15 power that decays 1 per block and dies
  after 15, redstone torches (power sources), redstone lamps that light up, and doors that open
  when powered. Recompute is event-driven (a simplification: Java schedules these on 2-tick delays,
  so no repeater timing yet), and wire renders without per-level brightness
- **The Nether** — a full second dimension: netherrack caverns, a real lava sea (about 80% of the
  floor below y=27 is molten), quartz ore, glowstone ceilings, piglins and nether zombies. Build an
  obsidian frame (2×3 interior minimum), light it with flint & steel, and step through. Coordinates
  compress 1:8 exactly like Java, portals come back linked, and dying in the Nether respawns you
  in the Overworld
- **Bows & arrows** — hold left-click to charge, release to fire; damage scales 2–8 with charge.
  Skeletons drop arrows, spiders drop string, gravel sometimes drops flint (craft a bow from
  3 sticks + 3 string, arrows from flint + stick + feather)
- **Spiders** — 8-legged, red-eyed, hostile at night, and they climb walls when chasing
- **Piglins** — neutral until you hit one; then every piglin within 20 blocks joins the fight
- **Chests** — craftable 27-slot storage with a deposit/withdraw UI; contents persist in saves
- **Ladders** — climb up with Space, down with Shift
- **Quartz ore & redstone ore** — new nether/underground ores; redstone ore drops dust + XP
- Day/night cycle on the 24,000-tick clock with sun, moon, stars, dusk colors, drifting clouds
- Break & place blocks with block outline, hold-to-mine timing in survival
- 40+ block types + items, procedural pixel-art texture atlas (70+ tiles)
- Tool progression: stick → wooden/stone/iron/diamond pickaxes and swords; ore mining is gated by pick tier (need iron pick for diamonds, etc.)
- Furnace block with smelting UI (raw iron/gold → ingots, cobble → stone, sand → glass, logs →
  charcoal; smelting grants XP)
- Torches that actually light up caves (flood-fill block light baked into chunk meshes)
- Beds: right-click to sleep through the night and set your respawn point
- Falling sand and gravel
- Drowning with an air meter
- Held-item viewmodel with swing animation, block break particles
- Passive mobs flee when hit; sneak (Shift) won't let you walk off edges
- Birch trees mixed into forests; mountains get snow caps above y=58
- Creative mode (flight, instant break, infinite blocks) and Survival mode
  (health, hunger, fall damage, mining drops, eating)
- Mobs: pigs (drop apples), sheep (drop wool), cows (drop steaks), chickens (drop feathers,
  glide), zombies (chase at night, burn at dawn), creepers (chase, hiss, flash and explode up
  close — bigger when lightning-charged), skeletons (ranged archers), spiders (night hunters that
  climb) and piglins (group-aggro guardians of the Nether)
- Crafting menu with 38 recipes + 6 furnace smelting recipes
- Armor bar and XP level readout in the HUD; armor reduces incoming damage using the real
  Java damage formula (armor points + toughness)
- TNT: punch it to ignite — chain explosions
- Water with swimming and underwater fog
- Hotbar, inventory screen, sounds, F3 debug screen
- World saving to browser localStorage (Continue Saved World)

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) — a complete mechanical specification of Minecraft Java
Edition's backend: the 20 TPS tick loop, chunk/section/NBT formats, block states, random ticks,
world-generation noise and ore distributions, fluid and redstone rules, light propagation,
mob AI and pathfinding, crafting/enchanting/hunger/XP math, weather and dimension logic.

## Controls

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Look |
| Space | Jump (double-tap: toggle flight in creative) |
| Shift | Sneak / fly down |
| W double-tap | Sprint |
| Left click | Break block / attack mob / charge bow (hold, release to fire) |
| Right click | Place block / eat / use (doors, levers, chests, ignite portals & TNT with flint & steel) |
| 1–9, mouse wheel | Select hotbar slot |
| E | Inventory |
| C | Crafting (survival) |
| G | Toggle creative / survival |
| F3 | Debug info |
| Esc | Pause menu (save world) |
