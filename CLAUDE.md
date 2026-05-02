# MIASMA — Claude Code Project Context

> **How to use this file:** Read *Context Priority* first to find the sections most relevant to your current task. Update this file after every significant design decision, architecture change, or completed milestone. Never let it go more than one session out of date.

---

## Context Priority

| Task type | Sections to read first |
|---|---|
| Starting a new session | Active Tasks → Current Phase → Architecture |
| Adding a new system | Architecture → Coding Conventions → relevant GDD section |
| Bug fixing | Coding Conventions → Active Tasks |
| Working on a boss | GDD: The Six Bosses → Milestones → Coding Conventions |
| Miasma simulation work | GDD: Miasma Simulation → Architecture: Plugin Stack |
| Co-op / networking work | Architecture: Networking → Coding Conventions: Replication |
| Narrative / journal work | GDD: Investigation System → GDD: Bosses |

---

## Game Design Document

### Core Concept
Post-apocalyptic survival game. A poisonous fog called the **Miasma** was deliberately released six months ago by a scientist called **The Architect (Vera Solven)**. The player wakes in a sealed lab, must investigate, survive, and ultimately confront the cause.

**The twist:** The Architect had a reason — her Miasma was meant to *prevent* something worse. The real final boss is **The Bloom**, a planetary-scale atmospheric organism her plan accidentally awakened.

### Core Pillars
1. **The air is the enemy.** Filter management is the central survival tension — more important than hunger/thirst.
2. **Investigation is progression.** The player follows The Architect's trail; each region reveals more truth.
3. **The world heals.** Late-game Purifier Towers permanently clear regions, reversing the apocalypse visually and mechanically.
4. **Choices are real.** Three coherent worldview-based endings, each with distinct final-act gameplay.

---

### Key Systems

#### Miasma Simulation
Four states — each a distinct hazard class:
| State | Behaviour | Danger |
|---|---|---|
| `Surface Haze` | Thin, ambient, drifts with wind | Low |
| `Pooled` | Settles in low ground, higher density | Medium |
| `Living` | Sentient — attracted to sound and movement | High |
| `Crystallized` | Solid, harvestable resource | Passive |

Simulation factors: wind direction/speed, rain (disperses), heat (rises), time of day (denser at night).
Implemented as a **UWorldSubsystem** grid — all actors query the subsystem, not each other.

#### Filter & Mask System (Central Economic Loop)
- Filters degrade with use; four quality tiers requiring progressively rarer materials
- Mask types trade off: **filter life** vs. **visibility** vs. **audio clarity**
- Player can hold breath (GAS ability) — removing mask in sealed clean air saves filter life
- This is the primary resource sink and the game's core tactical decision driver

Mask types:
| Mask | Strength | Weakness |
|---|---|---|
| Basic Rebreather | Cheap, craftable | Short filter life |
| Bio-filter Mask | Long life, wide spectrum | Limited peripheral vision |
| Industrial Rebreather | Extreme durability | Muffled audio, slow movement |
| Phase Sight Mod (upgrade) | Sees Living Miasma through walls | Power drain |

#### Building System
- Bases must be sealed; walls have integrity values
- **Airlock rooms** required between exterior and interior zones
- Air filtration structures need power and maintenance loop
- Late-game: mobile vehicles as roving bases
- Late-game: **Purifier Towers** permanently clear Miasma from a region (visual + mechanical world healing)

#### Investigation / Journal System
- Collect logs, audio recordings, artifacts in each region
- Fills in The Architect's backstory — some required, some hidden (hidden ones unlock 3rd ending)
- **Diegetic UI:** physical in-world notebook; audio recordings play through an in-world device
- Journal auto-organises entries by region and character

---

### The Six Bosses

| # | Name | Location | Mechanic Hook | Reward |
|---|---|---|---|---|
| 1 | **The Gardener** (Marcus Thale) | Three connected glass biodomes | Pollen-cloud arena; plant hazards; mid-fight branching dialogue (he offers player a job) | Bio-filter Mask |
| 2 | **The Choirmaster** (Ilona Vetka) | Flooded cathedral | Sound triggers Living Miasma; stealth-into-combat; every footstep summons fog | Resonance Lance |
| 3 | **The Iron Lung** | Automated Miasma generator complex | Puzzle-dungeon, 5 subsystems to disable; 90-second escape sequence as facility implodes | Industrial Rebreather |
| 4 | **Castor Vey** (Sky Twin) | Clean-air rooftop above the fog line | Duel; gravity manipulation tech; exoskeleton; edge-of-tower spatial threat | Gravity Anchor |
| 5 | **Lyra Vey** (Deep Twin) | Flooded research station, deepest trench | Stalker horror; partially incorporeal (only solid in clear-air pockets); reveals Bloom | Phase Sight Mod |
| 6 | **The Hollow Choir** (optional) | Drowned harbor | Audio puzzle, not combat; communing with Bloom-fused humans | Gates hidden ending |

### The Final Act

**Vera Solven (The Architect):** Found dying in a high-altitude observatory. Exposition + Censer device. Not a combat encounter.

**The Bloom — Final Boss (three phases):**
1. **Physical** — destroy its body
2. **Psychological** — altered-state sequence inside the player's mind
3. **Choice** — the ending branch

**Three Endings:**
| Ending | How | Epilogue |
|---|---|---|
| **Burn It** | Destroy the Bloom using the Censer | Miasma dissipates over months; humanity survives, reduced |
| **Let It Live** | Negotiate using the Censer | World permanently zoned between human and Bloom regions |
| **Become The Bridge** (hidden) | Merge with the Bloom | Player becomes inter-species translator; unique gameplay sequence |

### Art & Audio Direction
- **Visual:** Greys, sickly greens, bruised purples in Miasma zones; sudden vivid colour in clean/purified regions for emotional contrast
- **Audio:** Filtered, muffled, breath-forward sound design; player's own breathing always audible; Miasma has its own ambient voice
- **UI:** Diegetic — wrist-mounted filter gauge, physical journal, mask HUD overlays

---

## Technical Architecture

### Stack
| Component | Choice | Notes |
|---|---|---|
| Engine | **Unreal Engine 5.7** | PC / Windows only |
| Language | **C++ (primary)** + Blueprints for iteration | Developer is beginner C++; prototype in Blueprints, migrate hot paths to C++ |
| Editor | VS Code + UE5 IntelliSense extension | |
| Version Control | **Git + GitHub** | `.gitignore` for UE5; Git LFS for binary assets |
| Art Pipeline | **Blender → UE5** | FBX/glTF export; Blender source files in `Art/Blender/` |
| Multiplayer | **Co-op (2–4 players)** | Not in M1/M2; all systems must be replication-ready from day one |

### Plugin Stack

**Enable immediately in Project Settings:**
| Plugin | Purpose |
|---|---|
| Enhanced Input | Modern input mapping; co-op controller support; remappable keys |
| **Gameplay Ability System (GAS)** | Filter drain, breath-hold, exposure, boss abilities, status effects — everything interactive |
| Niagara | Miasma VFX — fog particles, crystals, Living Miasma tendrils |
| MetaSounds | Procedural breath audio, Miasma ambient voice, filter-degradation soundscape |
| PCG (Procedural Content Generation) | Miasma spread patterns, biome decoration |
| World Partition | Large open-world level streaming |
| Gameplay Message Router | Decoupled event bus between subsystems (Miasma ↔ Audio ↔ UI) |
| Modular Gameplay | Composable components for player and boss abilities |

**Add when multiplayer work begins (M5+):**
| Plugin | Purpose |
|---|---|
| Online Subsystem Steam | Steam co-op sessions |
| Epic Online Services (EOS) | Lobby / crossplay (optional) |

### Key Architecture Decisions

1. **UWorldSubsystem for Miasma** — one authoritative grid; all actors query it. Never let actors query each other for air quality.
2. **GAS for all interactive state** — filter drain, exposure damage, hold-breath, boss abilities are all GAS GameplayEffects and Attributes. This gives network replication for free.
3. **Component-driven player character** — `UMiasmaFilterComponent`, `UAirExposureComponent`, `UBreathComponent`, `UInventoryComponent`. No monolith APawn.
4. **DataTables / DataAssets for balance** — filter tiers, crafting recipes, boss stats, Miasma density tables. Nothing hardcoded in C++.
5. **Replication-first from day one** — mark every gameplay variable with UPROPERTY(Replicated) or use GAS. Retrofitting network replication after the fact is extremely costly.
6. **Interfaces over inheritance** — `IInvestigatable`, `IAirSealable`, `IMiasmaReactive`. Prefer them to deep UObject hierarchies.

### Networking Model (Co-op)
- **Server-authoritative**
- Player movement: `UCharacterMovementComponent` built-in replication
- Filter/exposure state: GAS `AttributeSet` (replicated automatically)
- Miasma simulation grid: server-owned; clients receive updates via `OnRep_` notifies
- Building integrity: server-authoritative; cosmetic damage on all clients
- Journal/investigation: per-player client-side, synced at session join

---

## Coding Conventions

### UE5 Naming Prefixes (strictly follow)
| Prefix | Type | Example |
|---|---|---|
| `A` | Actor subclass | `APlayerCharacter`, `ABossGardener` |
| `U` | UObject / Component | `UMiasmaFilterComponent`, `UAirQualitySubsystem` |
| `F` | Struct | `FFilterData`, `FMiasmaZoneParams` |
| `E` | Enum | `EMiasmaState`, `EFilterQuality`, `EMaskType` |
| `I` | Interface | `IInvestigatable`, `IAirSealable` |
| `T` | Template | `TArray`, `TMap` |
| `G` | GameInstance / singleton | `GMiasmaGameInstance` |

### General Rules
- **No `std::` types** — Use `TArray`, `TMap`, `TSet`, `FString`, `FName`, `FText` always.
- **No raw UObject pointers** — `TObjectPtr<>` for hard refs; `TWeakObjectPtr<>` for weak refs; never bare `*` for UObjects.
- **UPROPERTY on all UObject members** — Required to prevent garbage collection crashes.
- **Blueprint exposure** — Use `UPROPERTY(EditAnywhere, BlueprintReadWrite, Category="Miasma")` for designer-tweakable values.
- **One class per file** — One `.h` + `.cpp` pair per class, no exceptions.
- **Const-correctness** — Every function that doesn't mutate state gets `const`.
- **Comments only for non-obvious WHY** — One line max. Never comment what the code already says.
- **Category tags on all UPROPERTY/UFUNCTION** — Keeps the Details panel readable.

### Blueprint / C++ Split Rule
| Use C++ for | Use Blueprints for |
|---|---|
| Core simulation (Miasma grid math, filter degradation) | Polish (VFX trigger wiring, UI animations) |
| GAS Attributes, Effects, Abilities | Level-specific scripting and event sequences |
| Replication logic | Cutscenes and dialogue flow |
| Performance-critical loops | Rapid iteration on game feel |

**Workflow:** Prototype new systems in Blueprints → prove concept → rewrite in C++ if it's a hot path or needs replication.

### File Layout
```
Source/MIASMA/
└── SystemName/
    ├── AActorClass.h / .cpp
    ├── UComponentClass.h / .cpp
    └── FStructName.h          (header-only for simple data structs)
```

---

## Current Development Phase

**Phase 0 — Project Setup** *(active)*

- [ ] UE5.7 project created (`MIASMA.uproject`)
- [ ] Recommended plugins enabled in Project Settings
- [ ] `.gitignore` configured for UE5
- [ ] Git LFS set up for `.uasset`, `.umap`, `.fbx`
- [ ] GitHub repository initialised and first commit pushed
- [ ] VS Code workspace configured for UE5 C++ IntelliSense
- [ ] Folder structure committed with `.gitkeep` files

**Upcoming:** M1 — Core Loop

---

## Active Tasks

*(Keep this section current — add tasks when work begins, check off immediately when done)*

- None yet. Phase 0 setup pending.

---

## How to Update This File

1. **After completing a Phase 0 task:** Check it off above.
2. **After completing a milestone:** Move it to "Completed" in DEVELOPMENT_ROADMAP.md; update Current Phase here.
3. **After any architecture decision:** Add it to the Architecture section with a one-line rationale.
4. **When changing a coding convention:** Update the table above; note why.
5. **When beginning work on a boss:** Add an implementation status note under that boss in the GDD table.
6. **Keep Active Tasks current.** It is the most important section for session continuity.
