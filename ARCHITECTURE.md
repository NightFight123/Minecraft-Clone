# Minecraft Java Edition — Complete Backend Architecture (1:1 Mechanical Specification)

This document specifies the complete logical ruleset, algorithms, mathematical formulas, and data
structures for a 1:1 mechanical replica of Minecraft Java Edition (1.18+ world generation, 1.20+
mechanics where noted). It excludes rendering and UI; everything here is engine, state, and rules.

Conventions: coordinates are integers in block space. "tick" = 1 game tick = 50 ms = 20 TPS.
"redstone tick" = 2 game ticks. All integers are little... **big-endian on disk (NBT/network)**.

---

## 1. Core Engine & State Management

### 1.1 Deterministic tick loop (20 TPS)

```
TICK_MS = 50
lastTick (long) — wall clock of last executed tick
while (running):
    now = monotonicMillis()
    // catch-up: never simulate more than 10 ticks ahead (vanilla "Can't keep up" guard)
    ticksOwed = min(10, (now - lastTick) / TICK_MS)
    for i in 1..ticksOwed: tick(); lastTick += TICK_MS
    render(...)
```

Determinism rules:
- The tick order is fixed and documented below; anything using randomness draws from a
  `java.util.Random`-compatible LCG seeded per-system (world gen uses a SHA-256-derived seed
  pipeline, gameplay RNG uses `randomLevel = 4` split randoms, e.g. `new Random(chunkX*341873128712 + chunkZ*132897987541 ^ seed)`).
- `tick()` order (ServerLevel): 1) time/weather counters, 2) chunk tick selection, 3) scheduled
  ticks (fluids, block events), 4) entity ticks (passengers before vehicles reversed), 5) block
  entity ticks, 6) raid/boss logic, 7) random ticks, 8) portal/teleport queues, 9) light engine
  batching.

### 1.2 Chunk & section (sub-chunk) architecture

- **Chunk column**: 16×384×16 blocks, Y from -64 to 319. Keyed `(chunkX, chunkZ)` in a
  `Long2ObjectOpenHashMap<LevelChunk>`; key = `(chunkX & 0xFFFFFFFFL) << 32 | (chunkZ & 0xFFFFFFFFL)`.
- **24 sections** per column, each **16×16×16 = 4096 blocks**:
  ```java
  class LevelChunkSection {
      PalettedContainer<BlockState> states;   // 4096 entries, global/varint palette
      PalettedContainer<Biome>      biomes;   // 4x4x4 biomes per section (64 entries)
      short  nonEmptyCount;                   // fast "section is all air / all solid" skips
      NibbleArray blockLight;                 // 2048 bytes, 4 bits per block
      NibbleArray skyLight;                   // 2048 bytes
  }
  ```
- **PalettedContainer**: linear palette (single value → 0 bits), hashed palette (values ≤ 8 bits),
  else global palette (BlockState index as `BitStorage` with `Math.max(4, ceil(log2(registrySize)))`
  bits per entry). Biomes: 1-3 bits or global.
- **Heightmap**: 4 per chunk (`WORLD_SURFACE`, `OCEAN_FLOOR`, `MOTION_BLOCKING`,
  `MOTION_BLOCKING_NO_LEAVES`), each 9-bit values ×256 packed into a `long[37]`.
- **Chunk status pipeline** (generation): `empty → structure_starts → structure_references →
  biomes → noise → surface → carvers → features → initialize_light → light → spawn → full`.
  Each status is upgradeable independently so neighbour chunks generate on demand.
- **Chunk ticking**: each game tick, the server picks per player `ceil(128 / viewDistance)`
  chunks in radius 128 to be "entity ticking"; random ticks run only in sections inside ticking
  chunks. 19 random-tick chunks per player by default for growth mechanics.

### 1.3 NBT (Named Binary Tag)

Every save artifact (chunks `.mca`, entities, players, block entities) is a GZip-compressed NBT
tree. Binary format:

| ID | Tag          | Payload                                                              |
|----|--------------|----------------------------------------------------------------------|
| 0  | TAG_End      | —                                                                    |
| 1  | TAG_Byte     | 1 byte signed                                                        |
| 2  | TAG_Short    | 2 bytes big-endian                                                   |
| 3  | TAG_Int      | 4 bytes                                                              |
| 4  | TAG_Long     | 8 bytes                                                              |
| 5  | TAG_Float    | 4 bytes IEEE-754                                                     |
| 6  | TAG_Double   | 8 bytes IEEE-754                                                     |
| 7  | TAG_Byte_Array | Int length + bytes                                                 |
| 8  | TAG_String   | Unsigned short length + Modified-UTF-8                               |
| 9  | TAG_List     | Byte elementTagID + Int length + payloads (homogeneous)              |
| 10 | TAG_Compound | Sequence of (Byte tagID, UTF name, payload) terminated by TAG_End    |
| 11 | TAG_Int_Array  | Int length + Int[]                                                 |
| 12 | TAG_Long_Array | Int length + Long[]                                                |

Canonical structures (subsets):
```
Level chunk:  { DataVersion, xPos, zPos, yPos(-4), Status, sections:[{Y, block_states,
                biomes, BlockLight, SkyLight}], Heightmaps, block_entities:[...],
                block_ticks:[{x,y,z,t,p}], fluid_ticks:[...], InhabitedTime, LastUpdate }
Player:       { Pos:[x,y,z], Motion, Rotation, Health, foodLevel, foodSaturationLevel,
                foodExhaustionLevel, XpLevel, XpP, XpTotal, Inventory:[{Slot,id,Count,tag}],
                EnderItems, SpawnX/Y/Z, playerGameType, Attributes:[...] }
Entity:       { id, Pos, Motion, Rotation, Health, Air, Fire:-1, Invulnerable, PortalCooldown,
                Passengers, ...type-specific }
```
Storage: chunks packed into region files `region/r.<cx>>5>.<cz>>5>.mca`: 4 KiB header
(Int location + Byte sectorCount per chunk) then per-chunk: Int length, Byte compressionType
(1=GZip, 2=Zlib), payload padded to 4 KiB sectors.

### 1.4 Block State dictionary

Blocks are immutable `BlockState` singletons: `Block → ImmutableMap<Property, Comparable>`,
interned in a global registry where `globalPaletteIndex` is the packed ID used by palettes/NBT.

```
class BlockState {
    Block block;                       // e.g. minecraft:oak_stairs
    Map<Property, Comparable> values;  // e.g. {facing=east, half=top, shape=inner_left,
                                       //         waterlogged=false}
    int id;                            // index into global palette
}
Property types: BooleanProperty, IntegerProperty(0..n), EnumProperty<Direction|SlabType|...>
```
Rules:
- State lookup: `block.defaultBlockState().setValue(FACING, NORTH).setValue(WATERLOGGED, true)`.
- Every placement/update path computes a new state via `getStateForPlacement(ctx)` and
  `updateShape(state, direction, neighborState, world, pos)` — neighbour-changed cascades are
  enqueued with an update order of W→E, D→U, N→S (the vanilla "update order" that redstone and
  observers depend on).
- Fluids are states too: `waterlogged=true` states carry the `FlowingFluid` with `level` property
  `0..8` (8 = source, falling = `falling=true`).
- Block entity (`BlockEntity`) binds extra data (container contents, furnace progress) to a state
  position and is saved as NBT `block_entities`.

### 1.5 Random tick system

Per game tick, for every **entity-ticking chunk**, for each of its 24 sections with
`nonEmptyCount > 0`:

```
for i in 0..(randomTickSpeed-1):        // randomTickSpeed default = 3
    x = rand16(); y = rand16(); z = rand16()
    state = section.getBlock(x,y,z)
    state.randomTick(world, pos, rng)   // no-op unless the block implements it
```

Vanilla `randomTick` behaviours (exact rules):
- **Crops (wheat/carrots/potatoes/beetroot/nether wart)**: growth only if light ≥ 9 above
  (wheat); per tick, chance `1 / (floor(25/points) + 1)` where points = per-axis humidity term:
  `points = 1 + 2*(cold rows) + ...` simplified: dry farmland adds 2 points per missing water
  block within 4 (Chebyshev) on the same Y; wet farmland = 1 point. Growth increments `age 0..7`.
- **Stems**: same but produce fruit on a random adjacent block when `age == 7` again.
- **Grass block**: if above is opaque → dirt. Else if light ≥ 9 above, convert a random dirt in
  the 3×5×3 neighbourhood (y -3..+1) whose above-block light ≥ 4 and is not opaque.
- **Mycelium/podzol** analogous with light ≥ 7/9.
- **Leaf decay**: leaves with no log within distance 4 (BFS through leaves, 6-neighbour,
  `distance` property 1..7) decay with probability 1/7 per random tick and spawn drops.
- **Fire**: `age 0..15`; spread checks: up 1/3, sideways 1/3, down 1/4 probability scaled by
  flammability/encouragement of neighbours; burns out, converting to air; rain extinguishes.
- **Ice → water** under opaque block or light > 11; **snow layer melts** at light ≥ 12.
- **Farmland**: reverts to dirt only if trampled (entity fall) — hydration is checked on
  hydration-relevant events, not random ticks.
- **Sugar cane/cactus**: grow 1 if below is the base block and `age(0..15) == 15`, height < 3.
- **Vines, kelp (age 0..25, 14% chance +1 until age 25), twisting/weeping vines**, bamboo
  (grow 1 if height < 12/16 with 1/3 chance), **budding amethyst** grows crystals 20% chance.

---

## 2. World Generation Algorithms

### 2.1 Noise stack

Vanilla 1.18+ uses layered gradient noise, seeded through a SHA-256 "legacy/expanded" position
hash so every (x,y,z) query is deterministic:

```
seed pipeline: worldSeed → per-octave salts via SHA-256(seed || salt), octaves derived by
squaring amplitudes 2^-i. Core primitive: Perlin (improved) with fade
  fade(t) = t³(t(6t−15)+10),  grad = hashed 12-vector dot,  lerp chain on (u,v,w).
Multi-octave: OctavePerlin (sum of 2^(-i) · perlin(f·2^i, pos)),
ridged variant uses |n|, and "improved" simplex-like 3D noise for noodle caves.
```

**Noise router** (the density function graph) inputs, sampled in 4×8×4 cells then interpolated
bi-cubic in 3D and linear in Y to block resolution:

| Channel           | Purpose                                                  |
|-------------------|----------------------------------------------------------|
| temperature       | biome parameter (also frozen ocean variants)              |
| vegetation/humidity | biome parameter (jungle ↔ desert axis)                  |
| continentalness   | ocean ↔ inland ↔ far-inland (controls landmass)           |
| erosion           | mountainous ↔ flat (high erosion = flat, low = peaks)     |
| ridges/weirdness  | rivers + peak/valley (PV) transform                       |
| depth             | terrainY − actualY (0 at surface, grows downward)         |
| final_density     | solid-vs-air function (the terrain shape itself)          |

Peak/valley transform (exact):
```
PV(w) = −| |w − 2/3| − 1/3 |          // w = weirdness
ridged = lerp(lerp(-1, 1, PV), PV, 0.5)... vanilla applies:
  if w > 0: 1 - |1 - w| shaped through 3 symmetric folds
river check: |PV| < 0.01 → river biome (with erosion-scaled width offset)
```

### 2.2 Biome mapping (parameter ranges → biome)

Biomes are selected per 4×4×4 cell by matching the (T, H, C, E, PV) point against an ordered
parameter-range table (first match wins). Structure of the table (values = vanilla ranges):

- **Ocean line** (C < −0.455): deep ocean (C < −0.455, E > 0.55), ocean, warm ocean (T > 0.55),
  frozen (T < −0.45), lukewarm/cold between; mushroom_fields: C ∈ [−1.05, −0.355] ∧ E ∈ [−1, 1]
  ∧ T,H ∈ [−1,1] and PV ∈ [−1.2, −0.55] only.
- **Inland**: evaluated by the canonical 60+ biome grid on (T, H) with erosion splitting
  (e.g. badlands when E < −0.4 ∧ T > 0.55 ∧ H < −0.2; jungle H > 0.6 ∧ T > 0.4;
  snowy_taiga T < −0.45 ∧ H > −0.2; plains default; windswept_savanna for high PV ∧ low E).
- **Rivers**: |PV| ≈ 0 ∧ C > −0.455 → frozen_river if T < −0.45 else river.
- **Mountains**: PV extremes with low erosion → jagged_peaks / frozen_peaks / stony_peaks;
  meadow/grove/snowy_slopes on the flanks (E < −0.2).
- **Dripstone caves & lush caves** are 3D-biome overlay conditions (cheese-noise thresholds),
  not parameter rows.
- **Nether (5)**: nether_wastes, soul_sand_valley, crimson_forest, warped_forest, basalt_deltas —
  multi-noise (T, H, alt) sampled in 4×8×4 cells; no C/E.
- **End (5)**: the_end (center island), small_end_islands, end_midlands, end_highlands,
  end_barrens — assigned by radius/height from origin, not noise.

### 2.3 Terrain density & caves

`final_density` per column (simplified exact graph):
```
density = (depth·bias + sloped cheese)
sloped_cheese = cheeseNoise(fbm) + (continentalness-derived) base offset
caves:
  entrances  = max(spaghetti_2D(thickness noise), cheese_caves)   // "cheese" = large 3D caverns
  spaghetti  = (|n1(x/…,y/…,z/…)| < ε₁ ∧ |n2| < ε₂) → carve       // 2 winding fields multiplied
  noodle     = thickness < ε ∧ ridge < ε via simplex "noodle" fields (thin 1-2 block tunnels)
  aquifers   = local water level grid (aquiferBarrier noise): underground air below Y -54 that
               touches the aquifer noise level fills with water; lava below Y -54 replaces it
final: solid = density > 0 (with gradient smoothing over the 4×8×4 interpolation cell)
```
Surface rules (per-block top-down): bedrock (Y −64 + 0..4 hash noise), deepslate below Y 0,
stone, dirt/gravel/sand patches (surface builder noise), grass/snow layer by biome, water fill to
`seaLevel = 63`, badlands layered terracotta bands (fixed band pattern offset by noise).

Carvers (post-noise): cave carvers (Chebyshev-walking "worms", radius 1.5–3, water-gated below
Y 10 for aquifers), canyon carvers (mesa ravines), plus structure-generated voids.

### 2.4 Structures (Jigsaw / piece pipelines)

Every structure = `Structure` (placement: random spread, e.g. villages `spacing=34, separation=8`
on a salted grid) + generator that assembles **pieces**:

- **Villages**: Jigsaw pipeline. Start piece = town_center pool; recursively expand: for each
  open connection (Jigsaw block with `name` + `target` pools), pull a random template from the
  target pool, align by jigsaw rotation (0-3), place if the piece bounding box does not collide
  (except the start piece), depth ≤ 7. Terrain-aware: pieces use `rigid` (placed as-is) or
  `terrain_matching` (y adjusted to heightmap) projection.
- **Strongholds**: deterministic ring placement — 128 strongholds in 8 rings (3, 6, 10, 15, 21,
  28, 36, 9 pieces per ring) at radius 1408–2688 blocks, angle = ring index even distribution;
  generated as a fixed piece maze (portal room always ends the last corridor).
- **Ocean Monuments**: fixed 58-piece symmetric layout placed at ocean-biome grid points
  (`spacing=32, separation=5`); guardians spawn from a per-chunk spawn list; elder guardians:
  3 fixed positions (top/middle/wing).
- **Bastion remnants / Woodland Mansions**: piece lists with weighted random selection; mansions
  use a 3-floor grid planner with room templates (spawn `evoker`/`vindicator` in specific rooms);
  bastions use jigsaw pools per variant (bridge/hoglin_stable/treasure/units).
- **Ancient Cities**: jigsaw in deep dark (Y −54..−38), city_center ensured once per region
  (`spacing=24, separation=8`), warden summoning via sculk shrieker counters (4 warnings),
  sculk sensor bloom = vibration amplitude table.
- **Structure set placement** is uniform grid + salt: for cell (x,z):
  `rand = chunkRandom(seed ^ salt, cellX, cellZ)`, position = cellMin + rand(spacing − separation),
  biome-valid check before generation.

### 2.5 Ore distribution (1.18+)

All ores are configured "placed features" — per-chunk attempts with either uniform or triangular
Y distributions (chance per attempt, vein size = blob of that many blocks):

| Ore      | Distribution (Y range)                     | Vein size | Attempts/vein frequency |
|----------|--------------------------------------------|-----------|--------------------------|
| Coal     | uniform 0..192 + triangles peaking Y 96 and Y 136 (mountain-biased) | 17 | 20 tries/chunk region |
| Copper   | triangle −16..112, peak Y 48 (+dripstone extra 0..160) | 10 (dripstone 16) | 16 |
| Iron     | triangle −24..56 peak 16; triangle 80..384 peak 256; uniform −64..72 | 8 | 20/10/10 |
| Gold     | triangle −64..32 peak −16 (+badlands uniform 32..256) | 9 | 4 (+8 badlands) |
| Redstone | triangle −64..15 peak −59 and peak 15; uniform −64..−32 | 8 | 8/4 |
| Diamond  | triangle −64..16 peak −59 (+badlands 16..256 variant)   | 8 (4 large) | 7/2 |
| Lapis    | triangle −32..32 peak 0                                  | 7 | 2 |
| Emerald  | triangle −16..480 peak 224, mountain/windswept biomes only | 1 | 100 (per-event) |

Vein placement: pick chunk-local anchor, then a random-walk "blob" (mirrored offset per step,
replacing stone-family only), `discarded` if the anchor's biome forbids the ore.

---

## 3. Block Mechanics & Physics

### 3.1 Fluid dynamics

Fluids are block states with `level` 0..8 (0 = source/level-8, 1..7 = falling distance spread,
`falling=true` for vertical). Updates are **scheduled ticks** (`fluid_ticks` in chunk NBT):
water 5 game ticks, lava 30 game ticks (10 in the Nether).

```
updateFluid(pos):
  id, level = state
  // 1. interaction
  for each horizontal neighbor n (and above/below):
      if lava touching water (either direction):
          if the lava cell is a source (level 8): set obsidian
          else: set cobblestone
          stop (lava flowing DOWN into water makes stone instead)
  // 2. compute new level
  if below can be flowed into (air, or same fluid):
      place falling fluid below with level 8 falling=true; schedule below
  else if below blocks flow:
      spreadLevel = isLava ? (nether ? 7 : 4... vanilla: lava spreads 3 in Overworld, 7 in Nether)
                           : 7            // water spreads 7
      minNeighbor = min(level of 4 horizontal same-fluid neighbors)   // 8 if none
      if level > 0 and minNeighbor == 8 (no feed): remove this fluid (drain)
      newLevel = minNeighbor − 1
      if newLevel <= spreadLevel: for each horizontal dir with passable target:
          place fluid level = newLevel; schedule(target)
  // 3. infinite water source rule (water only)
  if water and ≥ 2 of the 4 horizontal neighbors are water sources → this cell becomes a source
```

Extinguishing: water adjacent to fire puts it out; lava sets fire (fire spread chance tables).
Boats/most entities take lava damage 4 per half-second; water puts out burning entities.

### 3.2 Redstone

Power levels 0–15. Two storage concepts:
- **Wire signal**: `RedstoneWireBlock.power` property 0..15, recomputed by BFS.
- **Neighbor signal** (`getSignal(dir)` / `getDirectSignal(dir)`): solid power sources emit into
  adjacent blocks.

Update order (critical for parity): block updates propagate in the fixed order **west, east,
down, up, north, south**; a block change notifies its 6 neighbours + itself ("shape updates" are
a separate flag so comparators/observers only fire on true state changes).

```
propagateWire(pos):
  strength = max over:
    - 15 if attached power source (lever on, button pressed, pressure plate, tripwire)
    - direct signal of adjacent solid power emitters (repeater into wire = its level)
    - neighbor wires − 1
  set power; enqueue all 6 neighbours + connected wires for re-evaluation (decrementing BFS)
Repeater:      input from back only; delay = (delayProperty 1..4) redstone ticks = 2..8 ticks;
               locked if side-powered by another repeater; outputs 15.
Torch:         inverts input (off if attached block is powered), 2-tick turn-off delay,
               1-tick turn-on delay; burns out if toggled > 8 times in 60 game ticks.
Comparator:    output = max(back signal − side signals if in subtract mode,
                               container fill signal, 15 if powered rail behind... )
               container signal = floor(1 + 14 * Σ(stackSize/maxStack) / slotCount), 0 if empty
               (hopper/chest double = two containers summed; item frames: 1 + rotation)
Observer:      emits a 1-tick (2 game-tick) 15 pulse 2 game ticks AFTER detecting a block shape
               update in front; outputs into the block behind it only.
Piston/Dispenser/Dropper quasi-connectivity (QC): a block is "powered" if it would be powered
               at its own position OR at the position directly above (implemented as: the
               update-check bounding box spans 2 blocks tall); QC blocks get a scheduled block
               event so they activate on the next tick even without a direct update.
Piston push:   A* over pushable blocks (max 12, no tile entities except chests? — vanilla: no
               block entities, no obsidian/bedrock/extended pistons), 2-tick extend, 2-tick
               retract (1 for sticky pulling head block), 0-tick via block events.
Note:           repeaters/comparators/torches wire through **block events** (queued
               `blockEvent`s processed at the start of the tick after delay), which is what makes
               1-tick pulses observable.
```

### 3.3 Falling blocks

`FallingBlockEntity`: on neighbor change, if below is air/fluid/ladder-replaceable, the block is
replaced by an entity with `blockState`, initial velocity 0, gravity 0.04 blocks/tick², terminal
32 b/t (drag 0.98). On landing: place state; if target occupied by a passable block (grass,
torch), it drops as an item unless `dropAfter 30 ticks` of floating → item. Anvils: damage
counter state 0..2 (intact/chipped/damaged), 5% → chipped, 10% → damaged, 12% → break; deal
damage 2×fall distance (max 40) to entities hit. Dragon egg teleports instead of falling.

### 3.4 Light propagation

Two channels per section, 0–15, stored in nibble arrays, propagated by BFS on demand:

```
Sky light:   column seed = 15 from the top of the world down through fully transparent blocks;
             horizontal/downward BFS where neighbourLight = max(0, myLight − (1 unless
             direction == down && myLight == 15 && blockOpacity == 0)) — the "no attenuation
             straight down at 15" rule.
Block light: sources: torch 14, soul torch 10, glowstone 15, lava 15, sea lantern 15, shroomlight 15,
             campfire 15, jack o'lantern 15, end rod 14, lantern 15, amethyst cluster 5, etc.
             BFS: neighbour = mine − max(1, opacity(block)); light stored in the AIR cell.
Opacity:     0 (glass, air, leaves... 1 for leaves), 1 water, 15 opaque solids.
Update:      incremental add/remove queues (light engine works on a vertical section graph with
             queued propagation across chunk borders; batched to ≤ 5 sections per tick side).
Mob spawn gating uses blockLight AND skyLight (see §6.2).
```

---

## 4. Entity AI & Pathfinding

### 4.1 A* pathfinding (vanilla-adapted)

```
class PathFinder:
  open = BinaryHeap by f = g + h   (h = manhattan × costScale; vanilla uses straight-line distance)
  start = entity.blockPosition(); target = goal.getBlockPos (Goal: RandomStroll/MoveToTarget/
          Panic/Beg/Mate/FollowParent/Attack/RangedAttack/...)
  neighbours(node) = 25 offsets: the 8 horizontal (dx,dz ∈ −1..1) × dy ∈ {−1(−maxFall), 0, +1(jump)}
      — each candidate is validated by NodeEvaluator:
          malus = pathMalus(blockType):  water −1 (unless aquatic), lava −1 (except strider),
          cactus/sweet_berry/magma −0.5... vanilla: WALKABLE 0, OPEN doored 0, DANGER_* 8..,
          BLOCKED −1
      door check: if closed door and mob canOpenDoors → cost 0 + "open door" flag on node
      jump check: standing block height diff == 1 && headroom free && jumpable → dy = +1
      fall: dy < 0 allowed up to maxFallDistance (3 for most, ∞ for goats/ravager)
  g = cumulative (cost + malus); node limit: 2000 (5000 for bosses), 100 fallback
  smoothing: post-process merges collinear nodes; entity follows waypoints at `speedModifier`,
      re-pathing every 1–4 ticks when target moves > 1 block or path invalid
```

### 4.2 Hostile mob state machines (Java)

All goals run through a priority-based goal selector (each goal has priority + mutex flags
MOVE/LOOK/JUMP/TARGET; lower priority number preempts).

| Mob | Aggro | States / behaviour (exact) |
|-----|-------|-----------------------------|
| Zombie | 35 blocks (target within FOLLOW_RANGE), revenge 100 ticks | wander → target player → chase (speed 0.23, 0.35 in hard); melee 1.0 attack every 20 ticks; reinforces: summons 0-4 zombies on hit by player in hard; converts villagers (50% normal / 100% hard) with 25-35s conversion + weakness cure; burns in daylight (head in sky light ≥ 15 AND not raining → fire 8 ticks/s) |
| Skeleton | 16 shoot range | wander → strafe: circle player at 10 blocks (approach if > 15, retreat if < 8), shoot every 60 ticks (20 when clear line, delay 20 aim ticks); arrows: 3.15 b/t launch, damage 1-5 by difficulty; burns in daylight like zombie |
| Creeper | 16 follow, 3 explode | wander → chase → swell (fuse 30 ticks, +swell radius 0.5..1.5, flash white) → explode (radius 3, damage 49 max normal / 97 hard) → unswell if player leaves 7 blocks; charged (lightning): explosion radius +1, drops 1-2 heads on charged kill; afraid of cats/ocelots (flee 6 blocks) |
| Spider | 16 (neutral in light > 11 unless provoked) | chase (climbs walls, jump 0.3 chance when wall-blocked); melee 2; in daylight outside 12-light reverts to wander; ridden by skeleton (spider jockey 1% spawn) |
| Enderman | 64 stare/provoked | neutral until stare (crosshair within 64, no helmet) or attack; teleport 16-32 random when hurt/water/projectile (arrow cannot hit: teleports before); teleports to player when stared (behind); picks up carryable blocks; aggro scream, chase speed 0.3; damaged by water |
| Witch | 16 | throw potions: harm/regen/speed/slowness every 100+ ticks, keeps 2.4-8 range; drinks healing/fire-resist/water-breathing/speed potions |
| Warden | vibration/smell, no vision | emerges; sniffs (attack from smell 24), sonic boom (ranged 15, 10 damage bypasses armor) every 40+ ticks, melee 30/45 (normal/hard) knockback 1.5; anger at nearest noise source (sculk propagation: vibration amplitude per action, anger +35 per hit), digging despawn after 60s calm |
| Slime/Magma cube | 16 | random hop → hop toward player when < 16, split into 2-4 smaller on death (1/2/4 size), damage by size 2/3/4 |
| Phantom | 64 | spawns on players with insomnia ≥ 3 days (no sleep), circle 20 above, swoop dive attack every 20 ticks, burns in daylight |

Spawn rules (hostile): light 0 (block light AND sky-light-blocked), solid top surface, no
collision box overlap, difficulty ≠ peaceful; caps: hostile 70, friendly 10, ambient 15, water
creature 5, water ambient 20, water ambient only in ocean biomes. Cap scaling: `cap × chunks/289`
per player, mob-category counted; spawn attempts: per eligible chunk per tick, 1 pack of up to 4
same-type entities in 41×1×41 area (spawn cycle: pick block → rules → pack spawn with cluster
offset ±4 x/z, ±1 y). Despawn: > 128 blocks instant, 32–128 → 1/800 chance per tick.

### 4.3 Passive & villager systems

- **Breeding**: mate goal (both in love mode via feed, 5-min breed cooldown (`loveTicks 600`),
  baby age −24000 ticks × growth speed, grows 10% faster per fed food item). Animals pick a
  partner within 8 blocks with the same mate cooldown expired; baby follows nearest parent ≤ 12
  blocks. Food list per species (cow/sheep: wheat, pig: carrot/potato/beetroot, chicken: seeds,
  horse: golden carrot/apple...).
- **Flocking/panic**: PanicGoal on damage (speed ×1.25-2, random direction 5 s); FollowParent
  goal; TemptGoal for held food (10-block radius, slow-look then path).
- **Villager schedules** (per-day, by job site): work 2000–9000 ticks, meet/gossip at bell
  9000–11000 (2.5% of villagers ring), wander/home after 11000; sleep at 11000 → bed (profession
  site reset if unreachable 60 s).
- **Gossip**: 5 types (major_positive 20, minor_positive 25, minor_negative 25, trading 20,
  major_negative 10); decay: minor_negative −1/20 min, others −1/25 min; major_negative halves
  every 20 min; spread: 1/10 of value to villagers within gossip range on `gossip` interaction.
  Reputation = Σ gossip per player → price multiplier: discount up to −30% (hero of the village
  and curing: major_positive 20 → permanent discount; zombie conversion discount decays).
- **Trading**: offers with `demand` (price += demand after 2 buys; demand decays 0.2/tick),
  stock resets 2×/day at work; XP orbs per trade (3-6, profession-scaled).
- **POI system**: bed/job-site/bell registered in a per-section POI map; villagers pathfind via
  §4.1 with poi target, 48-block search for jobs, 64 for beds at night.

### 4.4 Boss mechanics

**Ender Dragon (200 HP, 10 parts: head/body/tail1-3/wing1-2, hitboxes 8×8×8 max)**:
- 7 phases: `HoldingPattern` (circle at 65-75 Y radius 40-60 around 0,0), `StrafePlayer`
  (fly-by shoot fireball — dragon fireball entity, damage 6 + lingering cloud), `LandingApproach`
  → `Landing` → `SittingFlaming` (dragon breath: 3 s flame cloud + 2 s lingering) →
  `SittingScanning` → `TakingOff`; `ChargePlayer` (dash at 1.5× speed); `Dying` (ascend, beam
  explosion, 20,000 XP).
- Healing: 1 HP per tick per **ender crystal** on the 10 obsidian pillars (beam visual);
  crystals explode when hit, chain-explode with 3-tick delay; iron-cage crystals on 4 pillars.

**Wither (300 HP, 3 skulls)**:
- Summon: 4 soul sand T + 3 wither skulls → 10 s charge (shield phase: invulnerable, explosion
  power 7 at birth), health fills to 300 over 10 s.
- Armored phase (HP > 150): immune to arrows (all projectiles).
- Attacks: skull projectiles (blue = charged after 40-tick idle: breaks any block up to
  blast resistance 129; black = normal 1 resistance), volley every 40 ticks (3 skulls at
  1.6 b/t, homing 0.1 turn/tick), Wither II effect 10 s (40 ticks per damage tick 1).
- Block breaking: charged skulls destroy blocks in a 3-block radius if `mobGriefing` (whitelist
  of breakable resistances), dash-break charge at players on ground in 20 blocks.
- Regen: 1 HP per tick always.

---

## 5. Player Mechanics & Progression

### 5.1 Inventory

- 36 main slots (indices 0–8 = hotbar, 9–35 = storage), 4 armor slots (feet/legs/chest/head),
  1 offhand, plus craft 2×2 in inventory, crafting table 3×3, anvil/enchant/brewing GUIs open
  temporary containers.
- Stack sizes: **64** default, **16** (snowballs, eggs, signs, buckets... buckets = 1/16),
  **1** (tools, armor, potions, elytra, shulker boxes). Max stack per item id
  `Item.maxStackSize`.
- Shift-click transfer rules: hotbar ↔ storage, container → inventory first-fit reverse order;
  double-click "collect to cursor" merges matching stacks up to maxStack.
- Persistence: `Inventory` NBT list with `Slot` byte indices; cursor item as `-1` special.

### 5.2 Crafting / Smelting / Brewing / Enchanting

**Crafting matching (exact)**:
- Shaped recipes: pattern normalized to its minimal bounding box, then matched at all offsets
  where the pattern fits (no mirroring unless `mirror` allowed — vanilla mirrors for symmetric
  shape groups); each cell must be an exact item or a tag member (`#minecraft:planks`).
- Shapeless: multiset equality of ingredients.
- Result count, `category`, remaining containers (buckets) returned to the grid.

**Smelting**: `cookTimeTotal = 200 ticks` (10 s); `litTime` remaining per fuel: coal 1600
(8 items), charcoal 1600, coal block 16,000, dried kelp block 4,000, blaze rod 2400, planks/logs
300, sticks 100, lava bucket 20,000 (returns bucket), saplings 100. XP on take: `smeltedCount ×
recipe.experience` pooled randomly. Blast furnace 100 ticks, smoker 100, campfire 600 (auto).

**Brewing**: `brewTime = 400 ticks` (20 s), fuel = blaze powder (20 operations each).
Ingredient tree (exact): base = water bottle; nether wart → awkward; + sugar → speed,
+ rabbit foot → leap, + glistering melon → healing, + spider eye → poison, + pufferfish → water
breathing, + magma cream → fire resistance, + golden carrot → night vision, + blaze powder →
strength, + ghast tear → regen, + turtle helmet → turtle master, + phantom membrane → slow
falling; gunpowder → splash; dragon's breath → lingering; fermented eye → corrupt (invert:
healing↔harming, speed↔slowness...); redstone → extend 8:00 (duration ×8/3), glowstone →
enhance (II, duration ×1/2).

**Enchanting** (table algorithm, exact):
```
B = min(15, bookshelves)     // placed 1 away with 2 air gap
top    = max(base/3, 1)      where base = randInt(1,8) + floor(B/2) + randInt(0,B)
middle = (base*2)/3 + 1
bottom = max(base, B*2)
final level = slotLevel + randInt(0, E) + randInt(0, E)     // E = item enchantability
              then × 1 if randInt(0, top−1) condition ... (clamped ≥ 1)
pick enchantments: weighted list by item + level; treasure enchantments excluded from table;
"modified distance from spawn" removes low-tier picks near spawn ( villager "special" bonus)
Protection EPF: each armor piece EPF (Protection 3/level... FireProt 4, Blast 4, Projectile 4,
Feather Fall 6, etc.), capped 20 total; damage reduction = EPF × 4%.
Anvil: cost = prior work penalty 2^repairs + enchant levels + repair item cost; "Too expensive"
at 40 (survival).
```

### 5.3 Player state

- Health 20.0 (max `minecraft:generic.max_health`), absorption adds golden-apple hearts.
- Hunger: `foodLevel 0..20`, `foodSaturation 0..20 (≤ foodLevel)`, `foodExhaustion 0..4`.
- Exhaustion sources (exact vanilla values):
  ```
  sprinting 0.1 per meter | jump 0.05 | sprint-jump 0.2 | swim 0.01/m | break block 0.005 |
  attack 0.1 | take damage 0.1 | hunger-status effect 0.005/t | regen 6.0 per HP healed |
  living base 0.005? (idle: none)
  ```
  Each 4.0 exhaustion consumes 1 **saturation** point first, then 1 hunger point.
- Regen (1.9+): if hunger ≥ 18: heal 1 HP every 0.5 s when saturation > 0 (costs 6 exhaustion),
  else every 4 s (free); hunger == 0 → 1 damage every 4 s down to 1 HP (0 on hard).
- **XP**: orbs with values; level curve exact:
  ```
  xpToNext(L) = 2L + 7        (L 0..15)
              = 5L − 38       (L 16..30)
              = 9L − 158      (L 31+)
  XP sources: smelting 0.1/item avg, coal 0-2, diamond 3-7, mob kills (hostile 5, passive 1-3,
  breeding 1-7, breeding-orb split), trading 3-6, fishing 1-6, bottle o' enchanting 3-11,
  ender dragon 12,000 (first) / 500 (repeat), wither 50.
  Death: drop (level^?) — vanilla: 7×level XP capped... drops all XP up to 100 points per orb.
  ```

### 5.4 Damage math

```
final = rawDamage × armorFactor × EPFFactor × resistFactor × difficultyFactor
armorFactor = 1 − min(20, max(armor/5, armor − dmg/(2 + toughness/4)))/25
EPFFactor   = 1 − (min(20, ΣEPF) × 4%)                  [magic damage uses only matching EPF]
resistFactor = 1 − 0.2 × (Resistance amplifier + 1)     ( Resistance V+ = immune)
difficulty: normal ×1, hard ×1.5 (zombie 3 dmg → 4.5), easy ×0.5 for many sources
invulnerability frames: 10 ticks (0.5 s); only damage > previous accumulates in that window
knockback: 0.4 horizontal impulse + 0.4 vertical; sprint-knockback +1 extra
fall damage: (fallDistance − 3) hearts, halved... exact: floor(fallDistance − 3) HP
drowning: 2 HP/s after 15 s air (300 ticks); lava: 4 HP/0.5 s + fire 8 s; fire tick 1 HP/s;
  freezing: 1 HP/2 s below -0.5 powder snow; starving: 1 HP/4 s
i-frames order: armor → resistance → absorption → health
```

---

## 6. Environmental & Dimension Rules

### 6.1 Day/night cycle (24,000 ticks)

```
dayTime 0..23999 (0 = 06:00 sunrise). 20 min real time. dayFraction = dayTime/24000.
Phases: day 0–12000 (sun 0–12000), sunset 12000–13000 (sky ambient blend), night 13000–23000,
sunrise 23000–24000. Bed usable when dayTime ≥ 12542 (or during thunderstorm).
Mob hostile spawn window: outdoor sky-light < 8 (pre-1.18) / light 0 (1.18+).
Moon phases: 8, index = (dayTime/24000) % 8 → affects slime spawn (full moon 1/10 chunks...,
slime chunk = rand(seed, cx, cz) % 10 == 0 below Y 40) and skeleton/zombie equipment chance.
/gamerule doDaylightCycle off freezes; time set accepted values 0/day/noon/sunset/night/midnight.
```

Local difficulty (per chunk, `InhabitedTime`):
```
TF = clamp(inhabitedTime / (24000 × 63), 0, 1)     // caps at 63 in-game days
MF = moonPhase / 7                                  // 1.0 full moon, 0.0 new moon
R = (TF + MF) / 2          → region difficulty 0..1
effects: hard: armed zombie/skeleton chance = R × 1.5, spider potion chance = R × 0.1,
         zombie damage ×(1 + R × 1.5)... (scaled constants per wiki)
```

### 6.2 Weather (Clear / Rain / Thunder)

```
weather timers (ticks): clear 12000–180000, rain 12000–24000; thunder = rain × rainLevel 2.
rain only in biomes where rainLevel > 0 (deserts/savanna get none), snow where temperature < 0.15.
Effects:
 - lightning (thunder only): per chunk per tick chance 1/100,000 (3 attempts in thunder), hits
   the highest block; fire 8 s, damage 5 within 3×3, charges creeper in 3×6×3, transforms
   villagers → witches, pigs → zombified piglins, skeleton trap horses (4 skeleton horsemen).
 - cauldrons: 1 level fill per rain check (random tick under open sky), dripstone fill over time.
 - impaling trident: +2.5 damage/level vs entities in water/rain.
 - crops: no growth while raining? (no — rain waters farmland indirectly; fire dies, arrow spread,
   furnace no sky-light drying...). Zombies/skeletons don't burn while raining (sky light check).
 - snow golems take damage in warm biomes' rain; snowfall accumulates layers (random tick).
```

### 6.3 Dimensions & portals

```
Nether: 1:8 horizontal compression (x/8, z/8), Y 0..127 (1.18+: 0..255 with bedrock at 0 and
        lava sea at 31), no day cycle (sky light 0, ambient 0.1), bed explodes (power 5).
Portal linking: search destination ±128 blocks (Overworld→Nether ±16 in nether coords) for an
        existing portal within 1.125 width; else create: platform + frame (min 4×5) at safe Y
        (heightmap-based, nether: Y 70-100 scan for 4×4 air).
End: no coordinate scaling; stronghold portal frames (12 slots, 10% pre-filled eye chance
        each), activated by 12 eyes; exit portal at (0, ~64) after dragon death, spawns
        gateway blocks at ±(96..) to outer islands (teleport by end-pearl throw into it).
End islands: outer islands from Y 55 noise (island noise), chorus plants, end cities
        (grid spacing 20 chunks, ships with elytra 60% ... ship always with elytra).
Respawn anchors/beds per dimension rules (overworld bed, nether anchor).
```

---

## 7. System interaction map (single backend)

```
ServerTick
 ├─ worldTime++ → daylight → skyLight dirty queue → light BFS → mobSpawn rules (light 0)
 ├─ weatherTimer → rain/thunder → lightning → creeper charge / villager witch
 ├─ chunkTicks (random ticks) → crops/leaves/fire → block updates → neighbor updates → fluids
 ├─ scheduledTicks (fluids/redstone-delayed) → redstone network → pistons → block entities
 ├─ entity ticks → goals → pathfinder (A*) → combat (damage pipeline §5.4) → XP orbs → inventory
 ├─ player ticks → exhaustion → saturation/hunger → regen → death → respawn/dimension teleport
 └─ save: dirty chunks → NBT serialize → region files (every 6000 ticks autosave)
```

Every system above reads and writes the same shared state: the `BlockState` palette (chunks),
the entity registry, the light engine's dirty queues, and the scheduled-tick heaps — which is
what makes, e.g., a lightning strike (weather) charge a creeper (AI) whose explosion (physics)
breaks blocks (world) that update redstone (blocks) that toggles pistons that push an entity
into lava (fluid damage) that drops XP into a hopper (block entity) saved as NBT (persistence).

---

## 8. Implemented-parity addendum (as built in this engine)

The sections above are the Java Edition specification. The browser engine implements a growing
subset of it 1:1; this addendum pins down the systems added most recently.

```
Wither boss (state machine)
 summon: place 3 SKULL_BLOCK on a soulsand T (center soulsand at y-2, arms at y-1);
         pattern checked along both horizontal axes when the last skull is placed,
         structure blocks are consumed, spawn explosion r=3
 hp 300 (health bar), hover AI: approach player XZ to within 2, vertical converge capped 2.5 m/s
 skull volley: every 3 s within 48 blocks with line-of-sight; 2 s when hp <= 150 (phase 2)
 melee: 6 dmg / 1 s within 3.2 blocks; drop: 1 nether star + 300 XP on death

Villagers & trading
 spawn: overworld surface, day-weighted in the passive spawn table
 trades: sell-side (20 wheat | 8 wool | 10 raw beef -> 1 emerald),
         buy-side (1 emerald -> 3 iron | 2 -> 16 arrows | 2 -> iron pick |
                   3 -> diamond | 5 -> golden apple)
 trade UI validates inventory count, debits give-side before crediting get-side

Sheep shearing
 right-click with shears on adult unsheared sheep -> 1-3 wool, fleece hidden, regrow timer 30 s;
 sheared sheep drop no wool on death (matches Java loot rule)

Blocks added
 EMERALD_ORE: mountain-band rarity, iron-pick gate, drops emerald item + 5 XP
 SOULSAND: nether floor patches, movement multiplier 0.4 for entities standing on it
 SKULL_BLOCK: placeable; placement runs the wither-pattern check
 WITHER_SKELETON: nether-fortress mob, drops coal + 33% wither skull

Potions, effects & brewing
 GLASSBOTTLE: right-click aimed at water within reach fills to WATER_BOTTLE (camera-ray block scan)
 BREW list (direct brewing, a deliberate simplification of the 3-step awkward/potion base tree):
   sugar -> POTION_SPEED | blaze powder -> POTION_STRENGTH | apple -> POTION_REGEN
   magma cream -> POTION_FIRE
 brew cost: 1 blaze powder fuel per operation; drink consumes potion, returns GLASSBOTTLE
 effect durations (seconds): speed 90, strength 90, regen 45, fire 180
 addEffect(name, t) stacks onto player.effects {name: remaining}; tickEffects(dt) decrements each
   frame; regen heals 1 HP per 2.5 s; fire>0 gates lava damage; speed multiplies move speed 1.2;
   strength adds +3 melee damage inside meleeDamage()
 effects + durations render as live mm:ss icons in the HUD stats row

Enchanting
 storage: `enchants[itemId] = {type, lvl}` — per item id, not per instance (all copies share the
   enchant; documented simplification of Java's per-stack NBT)
 auto-type by item: sword -> Sharpness, pickaxe -> Efficiency, bow -> Power, armor -> Protection
 table power: count BOOKSHELF blocks with |dx|<=2, |dz|<=2, dy in 0..1, capped at 15 (Java rule)
 options: {lvls 5, lapis 1, needs 0 shelves} | {lvls 10, lapis 2, needs 7} | {lvls 15, lapis 3,
   needs 14}; the UI only enables options whose shelf requirement is met
 effects:
   Sharpness: meleeDamage() += lvl (flat, matching Java's simplified pre-1.9 bonus)
   Efficiency: mineTime denominator becomes tool.mult * (1 + 0.3 * lvl)
   Power: arrow damage *(1 + 0.25 * lvl)
   Protection: damageAfterArmor() subtracts lvl per equipped armor piece
 enchanted hotbar slots render a gold ✦ badge; selected-slot label reads "Iron Sword Sharpness III"

Slimes
 sizes 0..2 with radii [0.45, 0.75, 1.1] and hp [4, 8, 16]; hostiles that hop toward the player
   (hop timer, jump velocity 0.8x zombie jump) with squash-stretch scaling on landing
 split rule: on death, if slimeSize > 0 spawn 2 children of slimeSize-1 at the parent position
   (offset +0.3/-0.3 XZ) — Java's 2-4 roll collapsed to a deterministic 2 for testability
 drops: size 0 -> 1-2 slimeballs; sizes 1-2 -> 40% slimeball
 night spawn table entry at 6% weight (roll < 0.06)

Village generation upgrade
 terrain flattening pass over the village footprint before placement; second 5x5 two-story house
   variant via house(x, z, w, d, tall); one bookshelf per house interior; gravel path strips
   connecting well, farm and houses; well + wheat farm retained from the earlier layout

Worldgen additions
 LAPIS_ORE: overworld, y < 24, hash band r in (0.0265, 0.0285), drops 2-4 LAPIS + XP
 Wart gardens: on fortress corridor center lines, gated by ihash(wx>>3, 4245, cell) < 0.5;
   soul sand at floor+1 with WART2/WART1 stalks above (two of three columns planted)
 SOULSAND: extended into netherrack ore-patch bands (r > 0.985 && r <= 0.99)
 WART0-2 crop blocks: right-click NETHERWART onto SOULSAND plants WART0; breaking stage 2 drops
   2-3 NETHERWART, stages 0-1 drop 1

Ghasts
 model: 1.7 cube body + 9 hanging tentacles (sine-animated), mobHeight 2.7, hp 10
 AI: no gravity; hover at (player.y + 7), horizontal approach until 8-16 blocks out; returns early
   from updateMob before the ground-mob path and moves via entityTryMove (w=0.7) so it collides
 attack: every 3.5 s within 40 blocks with line-of-sight -> shootGhastBall (13 m/s, t=10)
 projectile: arrows[] entry with ghast: true; on ANY hit -> explode(x, y, z, 3) (direct-hit damage
   is skipped; all damage comes from the explosion, like Java's power-1 fireball)
 spawn: nether, non-fortress cells, roll < 0.12, at h + 9 + rand*7 with a 2-air-block check
 drops: 65% 1-2 gunpowder, 50% 1 ghast tear, 5 XP; ghast tear brews into Regeneration

Splash potions
 recipe: potion + 1 gunpowder -> matching splash potion (gunpowder is now the creeper drop and the
   TNT ingredient, matching Java); brewing directly with potion+gunpowder is a documented
   simplification of the Java blast-fungus (gunpowder modifier) step
 throw: right-click -> arrows[] entry {fromPlayer, splashPotion, dmg 0}, 15 m/s, arrow gravity
 impact: splashImpact(name, pos) applies the effect to the player within 4.5 blocks at 75%
   durations {speed 68, strength 68, regen 34, fire 135}; hostile mobs in radius are aggroed
   (mobs have no effect slots - documented simplification); no bottle is returned

Item durability
 storage: player.dur[slotIndex] = remaining uses; slotDur(i) falls back to MAX_DUR[itemId] so a
   fresh slot starts full. Per-slot (not per-id) because slots are the only per-instance state
   the id-counted inventory has
 values (Java): wooden 59, stone 131, iron 250, diamond 1561, bow 384, shears 238 (picks+swords
   share the tier values)
 cost: 1 use per block broken (any tool), 1 per melee hit, 1 per arrow fired; creative is free
 at 0: crack sound, invTake(id, 1), slot cleared when its count hits 0
 HUD: green/yellow/red bar under the hotbar icon, width = remaining fraction
 craft: crafting a tool into an empty hotbar slot initializes dur[slot] = MAX_DUR
 save/load: player.dur persisted in the world JSON

Biomes: swamp + badlands
 swampNoise(x, z) = fbm2(x*0.0025+321, z*0.0025+654, 2); swamp where noise > 0.67 (about 5% of
   the world for seed 1337)
 heightAt in swamp: h = 32 + (h-31)*0.3 clamped low, plus deterministic water pools where
   ihash(x, 631, z) < 0.18 -> h = WATER_Y - 2 (2-deep pools below sea level)
 swamp surface: GRASS at/above sea level, SAND under water; tall grass density 0.22 (vs 0.08),
   no flowers; oak tree probability 0.014; night spawn table rerolls to slime 25% of the time
 badlands where temp > 0.61 and humidity noise in (0.50, 0.56); subsurface is 2-block terracotta
   bands cycling TERRA2/3/4/1, surface is REDSAND; extra GOLD ore band for y < 34 at hash
   r in (0.0285, 0.031); tree probability 0
 blocks: TERRA1-4 (id 72-75, tiles 144-147, pick class, hard 1.25), REDSAND (id 76, tile 148,
   shovel class); atlas expanded to 19 rows (152 tiles)

Ocean life: cod + drowned
 cod: hp 3, mobHeight 0.4, tail-fin model; spawns in open water columns (2 stacked WATER blocks,
   scan from WATER_Y-1 down), 55% of day water rolls / 70% at night
 swim AI: wander yaw every 2-5 s at 1.2 m/s; vertical steer: above not water -> sink 0.8,
   below not water -> rise 0.3, else sine drift; moves via entityTryMove so it cannot leave water
 beached: gravity + flop hops (JUMP_V * 0.45, random yaw); suffT accumulates, damage 2/s after
   5 s out of water, death burst + drop
 drowned: hp 20, zombie-shaped with teal skin; spawns 30% of night water rolls
 in water: chases player within 30 at 2.0 m/s with clamped vertical (+/-1.5); melee 3 dmg
 on land: joins the chaser list at distP < 20, speed 1.1, melee 3; excluded from dawn burning
 drops: cod 1, drowned 1-2 raw cod, 5 XP

Fishing rod (durability 64, recipe 3 sticks + 2 string)
 cast: mousedown routes to useRod() (not doPlace, which auto-repeats every 0.25 s while held);
   bobber entity: 11 m/s^2 gravity, 9 m/s initial, lands when its block is WATER (baseY =
   blockY + 0.85) or any SOLID block
 idle bob: sin(t*3) * 0.03; bite: after biteT (2.5-7.5 s) the bobber dips 0.12 with a fast
   wiggle for a 2 s window; expired window re-arms biteT (fish may bite again)
 reel during bite: rodLoot() -> 70% raw cod (20% chance of 2), 20% stick, 10% nothing; costs
   1 durability, grants 1-2 XP; reel without bite: no loot, no durability cost
 bobber despawns after 20 s; loot roll extracted as rodLoot() for testability

Zombie sieges
 villageChunkAt(cx, cz) replicates the buildVillage trigger (plains at chunk center +
   ihash(cx, 909, cz) < 0.12) so sieges only trigger near real villages
 siegeTick(dt, isNight): accumulates siegeT; every 30 s of accumulated night-time in a survival
   overworld game it checks village chunks within 2 chunks of the player, then attempts up to
   3x the pack size (4-6) ring points at radius 18-28
 each attempt scans a +/-3 spiral column for a walkable top (GRASS/SAND/DIRT/SNOWGRASS with 2
   air above, descending from WATER_Y+12, stopping at the first solid) so coastal villages do
   not spawn zombies in the ocean and house roofs (planks) are rejected
