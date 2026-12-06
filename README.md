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
- **Redstone repeaters** — craftable; right-click cycles the delay (1–4 redstone ticks, applied on
  the real 50 ms game-tick queue) and they re-amplify a dying signal back to a full 15. Input power
  is computed on a separate pass from output power, so a lit repeater can't back-feed itself and
  latch on. Honest simplification: no facing direction, all four sides act as I/O
- **The End & the Ender Dragon** — a third dimension: a round end-stone island in the void, a ring
  of obsidian pillars with glowing caps, and a 200-HP dragon boss with circling / swooping /
  perching phases and a health bar at the top of the screen. Reach it by crafting end portal frames
  (obsidian + glass + eyes), placing 12 in a ring around a 3x3 gap, and right-clicking each frame
  with an Eye of Ender — when all 12 are filled the portal opens. The void below the island deals
  damage and kills you. Kill the dragon for a 500-XP reward and an exit portal home
- **Endermen** — tall, neutral, and dangerous: look directly at one (crosshair on it, within 32
  blocks) and it aggros with a scream, chases fast, hits for 4 damage, and has a 50% chance to
  teleport away when struck. Drop ender pearls (rare night spawns; common in the End)
- **Blazes** — hovering nether mobs that keep their distance and shoot fireballs; drop blaze rods,
  which craft into blaze powder, which combines with an ender pearl into an Eye of Ender
- **The Wither boss** — build the soul-sand T, top it with 3 wither skulls (wither skeletons in
  nether fortresses drop them 1/3 of the time), place the last skull and the structure consumes
  itself as the boss erupts out of the explosion. 300 HP with a health bar, fires homing wither
  skulls (double fire rate below half health), melee slams up close, despawns if you run 110+
  blocks away. Drops a nether star and 300 XP
- **Villagers & trading** — villagers wander the Overworld; right-click one to open a trade menu:
  20 wheat, 8 wool or 10 raw beef buy emeralds, and emeralds buy iron ingots, arrows, an iron
  pickaxe, diamonds, or a golden apple
- **Nether fortresses** — dark nether-brick corridors generate in the Nether, guarded by wither
  skeletons (melee, drop coal and wither skulls) alongside the blazes
- **Emerald ore** — rare ore that needs an iron pick, drops emeralds (+5 XP) to feed the trade
  economy
- **Ocean life** — cod schools swim through the seas (and flop, then suffocate if beached), and at
  night **drowned** rise from the deep: they swim after you underwater, drag themselves ashore, and
  hit for 3. Both drop raw cod, which cooks into cooked cod
- **Fishing** — craft a fishing rod (3 sticks + 2 string, 64 durability), right-click to cast the
  bobber, and wait for the splash: reel in during the 2-second bite window for raw cod (sometimes
  doubled), the occasional stick, junk, and a little XP. The bobber dips under when something bites
- **Zombie sieges** — camp near a village at night in survival and every so often a pack of 4–6
  zombies spawns at the edge and closes in (they pick real walkable land, so coastal villages don't
  spawn sea zombies)
- **Ghasts** — huge white flying terrors of the Nether: they hover above you, wail, and lob
  explosive fireballs that crater the netherrack (and chain-ignite TNT). Kill one for gunpowder
  and ghast tears — tears brew into Regeneration potions
- **Splash potions** — combine any potion with gunpowder (creepers and ghasts drop it now, and
  TNT is crafted from it like Java) into a throwable splash bottle; the splash applies its effect
  to you and angers nearby hostiles within a 4.5-block radius. Right-click to throw
- **Item durability** — real Java values (wooden 59, stone 131, iron 250, diamond 1561, bow 384,
  shears 238). Every block mined, mob hit and arrow fired costs a use; a green→red bar under the
  hotbar icon shows what's left, and the tool shatters with a crack at zero
- **Swamp biome** — flat, waterlogged lowlands with water pools, thick tall grass, more oak trees,
  and slimes rising at night far more often than anywhere else
- **Badlands biome** — banded terracotta canyons capped with red sand, with extra gold ore in the
  shallows (below y=34)
- **Potions & brewing** — craft a brewing stand, fill glass bottles at water, and brew 4 potions
  (Sugar → Speed 1:30, Blaze Powder → Strength 1:30, Apple → Regeneration 0:45, Magma Cream → Fire
  Resistance 3:00); each brew burns 1 blaze powder, drinking returns the empty bottle. Live effect
  icons with mm:ss countdowns in the HUD
- **Enchanting** — craft an enchanting table (book + 2 diamonds + 4 obsidian); its power scales
  with nearby bookshelves (up to 15, counted in a 2-block radius), and the three options cost XP
  levels + 1–3 lapis. Sharpness boosts swords, Efficiency mines faster, Power strengthens bows,
  Protection reduces damage per armor piece — enchanted items get a gold ✦ badge in the hotbar
- **Slimes** — bouncy translucent hostiles in 3 sizes that hop at you at night; big and medium ones
  split into two smaller slimes when killed, small ones drop slimeballs (craft Magma Cream with
  blaze powder)
- **Upgraded villages** — generated villages are now flattened and laid out with two house sizes,
  bookshelves inside every house (harvest them with an axe for enchanting fuel), and gravel paths
  between buildings around the well and farm
- **Lapis ore & lapis** — new deep ore (below y=24) that drops 2–4 lapis, the currency of the
  enchanting table
- **Nether wart farming** — wart gardens grow on soul sand in fortress corridors; harvest fully
  grown warts for 2–3 nether wart, which you can replant on any soul sand
- **Shears** — craft from 2 iron ingots; right-click a sheep to shear it for 1–3 wool (the fleece
  regrows in 30 seconds); sheared sheep no longer drop wool when killed
- **Soul sand** — covers parts of the Nether floor and slows anything walking on it to 40% speed
  (it is also the base of the wither structure)
- **Animal breeding** — right-click two cows/sheep/pigs with wheat (chickens with seeds) and they
  enter love mode with floating hearts; a baby spawns at half size and grows up over 5 minutes,
  with a 5-minute breed cooldown (real values). Meat drops rebalanced: raw beef/porkchop/chicken
- **Food expansion** — cook the new raw meats in a furnace (steak / cooked porkchop / cooked
  chicken), oak leaves drop apples (5%), and a craftable golden apple (8 gold ingots) eats for 4
  hunger, heals 4 hearts instantly, and adds saturation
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
- Crafting menu with 55 recipes + 10 furnace smelting recipes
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
| Right click | Place block / eat / use (doors, levers, repeaters, chests, brewing stands, enchanting tables, throw splash potions, feed animals, fill end portal frames, ignite portals & TNT) |
| 1–9, mouse wheel | Select hotbar slot |
| E | Inventory |
| C | Crafting (survival) |
| G | Toggle creative / survival |
| F3 | Debug info |
| Esc | Pause menu (save world) |
