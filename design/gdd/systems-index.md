# Systems Index — Lifeguard.io

*Created: 2026-04-20*
*Status: Active*
*Total Systems: 29 | MVP: 14 | Vertical Slice: 7 | Alpha: 8*

---

## High-Risk Systems (Bottlenecks)

> Design and prototype these first — many other systems depend on them.

| System | Why High-Risk |
|--------|---------------|
| **Entity Manager** | 11 systems depend on it; drives all survivor, hazard, and boat lifecycle |
| **Session Manager** | 8 systems depend on it; drives timer, join/leave, results |
| **Player State Sync** | Core of multiplayer — wrong approach here cascades everywhere |
| **Rescue Attribution** | Server-side conflict resolution is technically hard and affects core fairness |

---

## Systems Enumeration

### Core Gameplay

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 1 | Boat Movement | Real-time touch-drag navigation; speed modified by capacity load | Explicit | MVP | Done |
| 2 | Survivor Spawning | NPC survivors appear across map in semi-random distribution by zone | Explicit | MVP | Done |
| 3 | Rescue Pickup | Proximity-based collection of survivors; stacks on boat up to capacity | Explicit | MVP | Done |
| 4 | Rescue Port / Deposit | Special zone where stored survivors convert to score + currency | Explicit | MVP | Done |
| 9 | Death & Haul Scatter | On death: drop % currency, lose % points, scatter all carried survivors into ocean | Explicit | MVP | Done |
| 19 | Health System | HP tracking, damage application, death trigger for all entities | Implicit | MVP | Done |
| 20 | Capacity & Weight | Tracks carried survivors; penalizes movement speed as capacity fills | Implicit | MVP | Done |
| 5 | Upgrade Port / Safe Zone | Safe zone; no damage taken; allows stat upgrades and weapon switch | Explicit | Vertical Slice | Not Started |
| 6 | Upgrade System | Currency → stat upgrades (Speed, Rescue Range, Maneuverability, Health, Missile Reload, Capacity) | Explicit | Vertical Slice | Not Started |
| 10 | Combat — Missiles | Forward-firing projectile weapon; damages rival boats and enemies | Explicit | Vertical Slice | Not Started |
| 11 | Combat — Mine Dropping | Drops hazard mines behind boat; damages anything that passes through | Explicit | Alpha | Not Started |

### Economy

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 7 | Currency System | In-session currency earned from deposits; spent at Upgrade Port | Explicit | Vertical Slice | Not Started |
| 25 | Multiplier & Bonus System | Chain-rescue multiplier; large-batch deposit bonus | Implicit | Vertical Slice | Not Started |

### Progression

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 17 | Boat Types | Tank (high HP/slow), Speedboat (fast/low capacity), Collector (huge rescue range) | Explicit | Alpha | Not Started |

### Environment

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 12 | Hazard — Sea Mines | Static high-damage hazard placed across map | Explicit | Alpha | Not Started |
| 13 | Hazard — Sea Crags | Static low-damage rocks/obstacles | Explicit | Alpha | Not Started |
| 14 | Hazard — Linear Sharks | AI moving in straight paths; damages anything in their line | Explicit | Vertical Slice | Not Started |
| 15 | Hazard — Area Creatures | Shark/Kraken with radius area-of-effect damage | Explicit | Alpha | Not Started |
| 16 | Storm Zones | Special danger zones: increased hazard density, reduced field of view | Explicit | Alpha | Not Started |

### Infrastructure

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 18 | Multiplayer Networking | Full client-server infra: 10–50 players, matchmaking, server auth | Explicit | Alpha | Not Started |
| 21 | Entity Manager | Lifecycle management for all session entities (spawn, despawn, sync) | Implicit | MVP | Done |
| 22 | Session Manager | Session start/end, timer, player join/leave, results | Implicit | MVP | Done |
| 23 | Player State Sync | Syncs position, health, capacity, score across all clients | Implicit | MVP | Done |
| 24 | Rescue Attribution | Server resolves simultaneous pickup by multiple players | Implicit | MVP | Done |
| 29 | Input System | Touch drag (mobile) + mouse fallback (web); abstracted via Unity Input System | Implicit | MVP | Done |

### Meta

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 8 | Scoring & Leaderboard | Live score tracking, session leaderboard, end-of-session results | Explicit | MVP | Done |

### UI

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 26 | HUD | Leaderboard strip, capacity indicator, health bar, score, port compass | Implicit | MVP | Done |

### Presentation

| # | System | Description | Source | Tier | GDD Status |
|---|---------|-------------|--------|------|------------|
| 27 | Boat Visual Stacking | Rescued survivors visibly stack on boat — count displayed as art | Implicit | Vertical Slice | Not Started |
| 28 | Audio System | SFX (splash, explosion, deposit fanfare, hit); ambient ocean loop | Implicit | Vertical Slice | Not Started |

---

## Dependency Map

```
Layer 1 — Foundation (no dependencies)
  ├── Input System (#29)
  ├── Health System (#19)
  ├── Currency System (#7)
  ├── Capacity & Weight (#20)
  ├── Entity Manager (#21)       ← BOTTLENECK (11 dependents)
  ├── Session Manager (#22)      ← BOTTLENECK (8 dependents)
  └── Audio System (#28)

Layer 2 — Core (depends on Foundation)
  ├── Boat Movement (#1)              → Input, Capacity & Weight, Health
  ├── Survivor Spawning (#2)          → Entity Manager, Session Manager
  ├── Hazard — Linear Sharks (#14)    → Entity Manager, Health
  ├── Hazard — Sea Mines (#12)        → Entity Manager, Health
  ├── Hazard — Sea Crags (#13)        → Entity Manager
  ├── Hazard — Area Creatures (#15)   → Entity Manager, Health
  ├── Player State Sync (#23)         → Session Manager, Entity Manager  ← BOTTLENECK
  └── Rescue Attribution (#24)        → Player State Sync, Entity Manager ← BOTTLENECK

Layer 3 — Feature (depends on Core)
  ├── Rescue Pickup (#3)          → Boat Movement, Survivor Spawning, Rescue Attribution, Capacity & Weight
  ├── Death & Haul Scatter (#9)   → Health, Rescue Pickup, Entity Manager
  ├── Combat — Missiles (#10)     → Boat Movement, Health, Entity Manager
  ├── Combat — Mines (#11)        → Boat Movement, Hazard-Sea Mines, Entity Manager
  ├── Storm Zones (#16)           → Entity Manager, Hazard systems
  ├── Rescue Port / Deposit (#4)  → Rescue Pickup, Currency, Scoring
  ├── Upgrade System (#6)         → Currency, Boat Movement, Capacity & Weight
  └── Multiplier & Bonus (#25)    → Rescue Pickup, Scoring (#8)

Layer 4 — Presentation
  ├── HUD (#26)                   → Scoring, Health, Capacity & Weight, Session Manager
  ├── Boat Visual Stacking (#27)  → Rescue Pickup, Capacity & Weight
  └── Scoring & Leaderboard (#8) → Session Manager, Multiplier & Bonus

Layer 5 — Polish / Extended
  ├── Upgrade Port / Safe Zone (#5) → Upgrade System, Damage systems
  ├── Boat Types (#17)              → Boat Movement, Upgrade System, all stat systems
  └── Multiplayer Networking (#18) → wraps Player State Sync + Rescue Attribution
```

---

## Recommended Design Order

Design GDDs in this order (dependency-sorted × priority-weighted):

**MVP block (design first):**
1. Input System (#29)
2. Entity Manager (#21)
3. Session Manager (#22)
4. Health System (#19)
5. Capacity & Weight (#20)
6. Boat Movement (#1)
7. Survivor Spawning (#2)
8. Player State Sync (#23)
9. Rescue Attribution (#24)
10. Rescue Pickup (#3)
11. Rescue Port / Deposit (#4)
12. Death & Haul Scatter (#9)
13. Scoring & Leaderboard (#8)
14. HUD (#26)

**Vertical Slice block:**
15. Currency System (#7)
16. Hazard — Linear Sharks (#14)
17. Combat — Missiles (#10)
18. Upgrade System (#6)
19. Upgrade Port / Safe Zone (#5)
20. Multiplier & Bonus System (#25)
21. Boat Visual Stacking (#27)
22. Audio System (#28)

**Alpha block:**
23. Hazard — Sea Mines (#12)
24. Hazard — Sea Crags (#13)
25. Hazard — Area Creatures (#15)
26. Combat — Mines (#11)
27. Storm Zones (#16)
28. Boat Types (#17)
29. Multiplayer Networking / full infra (#18)

---

## Progress Tracker

| Tier | Designed | In Progress | Not Started | Total |
|------|----------|-------------|-------------|-------|
| MVP | 14 | 0 | 0 | 14 |
| Vertical Slice | 0 | 0 | 8 | 8 |
| Alpha | 0 | 0 | 7 | 7 |
| **Total** | **14** | **0** | **15** | **29** |

*Update this table as GDDs are authored. Mark each system in the enumeration tables above as: Not Started / In Progress / Done.*
