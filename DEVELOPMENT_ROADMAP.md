# MIASMA — Development Roadmap

Each milestone is a **vertical slice**: a shippable, playable chunk of the game with a clear "feel" test. Build to the success criteria, stabilise, then move on.

Time estimates assume solo development. Treat them as calibration targets, not commitments.

---

## M1: Core Loop *(~8 weeks)*

**Theme:** *Can I survive? Do I feel the air is the enemy?*

**Shippable as:** A single small outdoor Miasma zone with one sealed starter bunker. The player can craft filters, manage exposure, and die meaningfully.

### Deliverables
- [ ] Player character — movement, health, stamina (UCharacterMovementComponent)
- [ ] Filter & Mask system — one mask type, two filter quality tiers
- [ ] Breath-hold mechanic (GAS GameplayAbility)
- [ ] Miasma simulation — Surface Haze and Pooled states only (UWorldSubsystem grid, basic diffusion)
- [ ] Exposure damage via GAS AttributeSet (HP drain rate based on local Miasma density)
- [ ] One sealed starter room (no airlock — just a door that blocks Miasma)
- [ ] Basic crafting — filter crafting only, one workbench
- [ ] Wrist HUD — filter level gauge, exposure level gauge (diegetic)
- [ ] One small outdoor zone, hand-authored
- [ ] Death and respawn from sealed bunker
- [ ] Audio — breathing loop, filter drain clicks, Miasma ambient drone

### Success Criteria
- Player feels genuine tension when filter drops below 30%
- Miasma zones are visually readable and feel dangerous
- Crafting loop is clear: find materials → craft filter → survive longer

---

## M2: First Biome + Base Building + Airlock System *(~10 weeks)*

**Theme:** *Can I make a home here? Can I push back the fog?*

**Shippable as:** A full first biome (the Greenhouse District) with a fully buildable, sealable base and the opening of the investigation trail.

### Deliverables
- [ ] First biome: **Greenhouse District** (surface haze + pooled zones, ruined glass structures)
- [ ] Full building system — walls, floors, roofs, doors; structural sealing integrity value
- [ ] Airlock room mechanic — two-door sequence, air flush animation
- [ ] Air filtration structure — power consumption, filter media maintenance
- [ ] Expanded crafting — building materials, filter tier 3, basic tools
- [ ] First investigation pickups — 3 audio logs, 2 written logs (The Architect's early notes)
- [ ] In-world journal UI — physical notebook, page-turn interaction
- [ ] Two additional mask types (Bio-filter, one placeholder)
- [ ] Day/night cycle affecting Miasma density (denser at night)
- [ ] Basic enemy AI — Miasma-adapted wildlife (patrol, alert, attack)
- [ ] Blender → UE5 pipeline validated with first modular building set
- [ ] Save system (checkpoint-based)

### Success Criteria
- Base building feels purposeful: sealing a room and removing your mask inside is a genuine reward
- The first audio log makes the player want to find the next one
- The biome has a distinct visual identity (greens, glass, overgrowth)

---

## M3: First Boss + Investigation Mechanic *(~8 weeks)*

**Theme:** *Who is The Gardener? What is The Architect's trail?*

**Shippable as:** Complete Gardener boss encounter with a full pre-boss investigation chain leading to it.

### Deliverables
- [ ] **The Gardener** (Marcus Thale) — full three-dome arena with distinct phases
  - [ ] Phase 1: Pollen cloud — Miasma variant, visual differentiation
  - [ ] Phase 2: Plant hazard vines, spore burst obstacles
  - [ ] Phase 3: Mid-fight branching dialogue — player chooses to negotiate or fight on
- [ ] Living Miasma state — sound-attracted behaviour (UWorldSubsystem extension)
- [ ] Sound stealth mechanic — footstep noise level, crouching, equipment noise
- [ ] Bio-filter Mask reward — unique properties (wider spectrum, long life, narrow FOV)
- [ ] Full pre-boss investigation chain — 5+ artifacts leading to the dome
- [ ] Audio recording playback — diegetic device, waveform visualisation
- [ ] Journal auto-sorts entries by region and character
- [ ] Boss health UI — diegetic structural integrity readout on the dome walls
- [ ] Boss encounter save point

### Success Criteria
- Boss is readable and fair on a first attempt (no cheap deaths)
- Mid-fight dialogue moment is felt as a genuine choice, not a cutscene
- The investigation chain makes the Gardener emotionally resonant before the fight starts

---

## M4: Second Region + Progression Systems *(~10 weeks)*

**Theme:** *I am growing powerful. The world can heal.*

**Shippable as:** Second full biome (the Sunken City) with Purifier Tower system, vehicle traversal, and The Choirmaster's investigation chain.

### Deliverables
- [ ] Second biome: **The Sunken City** (flooded streets, high Miasma density, poor visibility)
- [ ] Miasma Crystallized state — harvesting mechanic, resource use in crafting
- [ ] **Purifier Tower** — clears Miasma from a defined radius permanently
- [ ] World healing visual — region colour/tone shifts after purification (grey → vivid)
- [ ] Basic land vehicle — mobile base, inventory storage, filter-sealed cab
- [ ] Crafting expanded — vehicle parts, Purifier components, advanced filter tiers
- [ ] The Choirmaster's pre-boss investigation chain (5+ artifacts, flooded cathedral region)
- [ ] Rain and wind simulation — affects Miasma dispersion and drift direction
- [ ] Player progression system — upgrade filter efficiency, hold-breath duration, build speed
- [ ] Co-op design review spike — audit all M1–M3 systems for replication readiness, document gaps

### Success Criteria
- Activating a Purifier Tower is a visually and emotionally satisfying moment
- The vehicle meaningfully changes traversal strategy
- The Sunken City feels mechanically and visually distinct from the Greenhouse District

---

## M5: Mid-Game Bosses + Living Miasma *(~12 weeks)*

**Theme:** *The Miasma is alive. Something is watching.*

**Shippable as:** Three more boss encounters, full Living Miasma behaviour, and the first sighting of The Bloom.

### Deliverables
- [ ] **The Choirmaster** (Ilona Vetka) — flooded cathedral, full sound mechanic
  - [ ] Sound detection system — footstep volume, equipment, spoken audio triggers Living Miasma
  - [ ] Stealth phase → forced combat escalation
  - [ ] Resonance Lance reward — clears Living Miasma in a forward cone
- [ ] **The Iron Lung** — puzzle-dungeon
  - [ ] Five distinct subsystem puzzles (power grid, valve system, pressure controls, filtration core, exhaust suppression)
  - [ ] 90-second escape sequence — facility implosion, dynamic obstacle sequence
  - [ ] Industrial Rebreather reward
- [ ] **Castor Vey** (Sky Twin) — rooftop duel
  - [ ] Clean-air arena above fog line (unique: no filter pressure during fight)
  - [ ] Gravity manipulation mechanics — Gravity Anchor gadget reward
  - [ ] Exoskeleton combat phases
- [ ] **Lyra Vey** (Deep Twin) — stalker horror
  - [ ] Partially incorporeal — only solid in clear-air pockets; player must manage air to make her hittable
  - [ ] Stalker AI — pursuit, retreat, ambush from walls/floor
  - [ ] Phase Sight Mask Mod reward
  - [ ] Scripted Bloom sighting — mid-fight sequence, first clear look at The Bloom
- [ ] Living Miasma — full behaviour tree (sound patrol, swarm approach, dispersal on Resonance Lance)
- [ ] **The Hollow Choir** (optional boss) — drowned harbour, audio puzzle encounter
  - [ ] Bloom-fused human swarm; communing mechanic
  - [ ] Gates the hidden ending (Become The Bridge) — flags a save variable
- [ ] Mid-game narrative payoff — The Architect's full motive revealed via collected artifacts
- [ ] Full Miasma simulation — all four states active simultaneously

### Success Criteria
- Each boss is mechanically and narratively distinct; no two fights feel the same
- Living Miasma in M5 content is terrifying and clearly readable
- The Bloom sighting in the Lyra fight lands as an emotional shock

---

## M6: Endgame + Three Endings + The Bloom *(~12 weeks)*

**Theme:** *What will you choose?*

**Shippable as:** Complete game, start to finish, all three endings playable.

### Deliverables
- [ ] High-altitude observatory region — above the fog, clean air, The Architect's last stand
- [ ] Vera Solven dying monologue — full VO, Censer device handoff
- [ ] **The Bloom — final boss**
  - [ ] Phase 1: Physical — destroy the body (environmental, large-scale)
  - [ ] Phase 2: Psychological — altered-state sequence, internal landscape, memory echoes
  - [ ] Phase 3: Choice branch — Burn It / Let It Live / Become The Bridge
- [ ] **Ending A — Burn It:** Censer destruction sequence, epilogue cinematics, world state: Miasma dissipating
- [ ] **Ending B — Let It Live:** Negotiation gameplay segment, zoned world epilogue
- [ ] **Ending C — Become The Bridge (hidden):** Merge sequence, unique gameplay as translator entity, unique epilogue
- [ ] Full audio pass — final score, all ambient layers, VO for all journals
- [ ] Full VFX pass — all four Miasma states polished, Purifier Tower effect, Bloom phases
- [ ] Performance optimisation pass — target 60fps on mid-range PC
- [ ] Accessibility — subtitles, colourblind modes (Miasma colourisation), fully remappable input
- [ ] Co-op implementation (if scope permits) — or co-op design specification document for post-launch
- [ ] Final playtesting pass — all critical paths, all endings, edge cases

### Success Criteria
- All three endings feel earned, distinct, and consistent with the player's choices throughout
- The Bloom fight is the undisputed emotional and mechanical climax of the game
- A player who collected all hidden journals has a meaningfully richer understanding of the ending

---

## Completed Milestones

*(Move milestones here as they are finished)*

---

## Post-Launch / Stretch Goals

- Full co-op implementation (if deferred from M6)
- New Game+ — altered Living Miasma behaviour, NG+ filter degradation curve
- **The Architect's Chapter** — prequel DLC from Vera Solven's perspective before the release
- Steam Workshop support for community-authored biomes
- Additional language localisation
