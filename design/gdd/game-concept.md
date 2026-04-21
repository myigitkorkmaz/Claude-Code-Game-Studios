# Game Concept: Lifeguard.io

*Created: 2026-04-20*
*Status: Draft*

---

## Elevator Pitch

> A multiplayer .io game where you pilot a lifeguard boat across an open ocean, rescuing stranded survivors and depositing them at rescue ports for score and upgrades — while rival players, sharks, mines, and storms fight to stop you. Die and drop everything; let others clean up your haul.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | .io / Casual Multiplayer Action |
| **Platform** | Mobile (iOS + Android), Web |
| **Target Audience** | Casual-to-midcore mobile players, fans of Slither.io / Agar.io |
| **Player Count** | Multiplayer (10–50 players per session) |
| **Session Length** | 3–10 minutes |
| **Monetization** | TBD (cosmetics likely) |
| **Estimated Scope** | Medium (3–9 months, solo) |
| **Comparable Titles** | Slither.io (risk/reward on death), Agar.io (grow and compete), Stormworks (rescue theme) |

---

## Core Fantasy

You are the most capable rescue captain on the ocean — weaving through hazards, vacuuming up survivors faster than any rival, then speeding back to port with a boat stacked high with rescued people. Every run is a gamble: push further, carry more, risk a dramatic wipeout that scatters your haul for everyone else to grab.

---

## Unique Hook

Like Slither.io, AND ALSO you're a lifeguard — rescuing NPCs is morally satisfying, visually dramatic (survivors visibly stacking on the boat), and mechanically tense (capacity slows you down as it grows).

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Challenge** (mastery) | 1 | Route optimization, hazard avoidance, combat timing |
| **Fellowship** (competition) | 2 | Live leaderboard, dropping haul on death, rival interference |
| **Sensation** (visual juice) | 3 | Survivors stacking visibly, dramatic death scatter, missile explosions |
| **Submission** (flow) | 4 | Smooth controls, short sessions, easy to re-enter after death |
| **Fantasy** | 5 | Lifeguard power fantasy — heroic rescuer who can also attack |
| **Discovery** | 6 | Storm zones, boat type selection, upgrade combos |
| **Expression** | 7 | Boat type choice, upgrade path focus |
| **Narrative** | N/A | No story |

### Key Dynamics

- Players will hoard survivors to maximize single-deposit bonuses, increasing risk
- Players will hunt overloaded rivals to force drops and steal their haul
- Players will use Upgrade Ports strategically — safe refuge vs. time cost
- Storm zones become risk/reward hotspots: more hazards, but richer pickings

### Core Mechanics

1. **Boat movement** — real-time touch/drag navigation across open ocean
2. **Survivor rescue** — proximity pickup of individuals (+1pt), small boats (+3pt), rescue boats (+5pt); survivors stack visibly on boat, increasing capacity weight
3. **Deposit loop** — carry survivors to a Rescue Port to convert them to score + currency
4. **Risk/reward death** — dying drops rescued survivors + some % currency/points back into the ocean for rivals to collect
5. **Upgrade system** — currency spent at Upgrade Ports (safe zones) on Speed, Rescue Range, Maneuverability, Health, Missile Reload, Capacity
6. **Combat** — Missiles (forward attack) and Mine Dropping (hazard trail)
7. **Environmental hazards** — Sea Mines, Crags, Linear Sharks, Area Sharks/Krakens, Storm Zones

---

## Player Motivation Profile

### Primary Psychological Needs Served

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Competence** | Routing skill, hazard avoidance, upgrade choices that compound | Core |
| **Autonomy** | Boat type, upgrade path, risk level (hoard vs. deposit often) | Core |
| **Relatedness** | Competition, stealing dropped hauls, live rival presence | Supporting |

### Player Type Appeal

- [x] **Achievers** — score, leaderboard, upgrade completion
- [ ] **Explorers** — limited; storm zones and hazard patterns offer some
- [ ] **Socializers** — indirect; no chat or co-op
- [x] **Competitors** — PvP combat, haul theft, rank competition

### Flow State Design

- **Onboarding**: First session starts in a low-hazard zone; survivors are plentiful and close
- **Difficulty scaling**: More players = more competition; upgrade depth increases complexity over time
- **Feedback clarity**: Visual survivor stack, score popups on deposit, dramatic drop on death
- **Recovery**: Instant respawn; dropped survivors are immediately collectible, so death feels like an event not a punishment

---

## Core Loop

### Moment-to-Moment (30 seconds)

Navigate the boat with touch drag, proximity-rescue survivors, avoid static hazards (mines, crags), dodge dynamic threats (sharks, rivals). Decision: deposit now or push for one more rescue?

### Short-Term (3–5 minutes)

Accumulate survivors → decide when to risk the run to Rescue Port → deposit for score + currency → detour to Upgrade Port to improve stats → repeat. Chain rescues for multiplier; deposit large batches for bonus.

### Session-Level (3–10 minutes)

Compete for top position on the live leaderboard. Session ends when the timer expires (or player chooses to leave). Final score is rank + total rescued.

### Long-Term Progression

Within-session upgrade accumulation. Between sessions: boat type unlocks, cosmetic progression (TBD). No persistent power — each session starts fresh (classic .io design).

### Retention Hooks

- **Mastery**: "I died right before depositing — I'll get the route right this time"
- **Curiosity**: What does upgrading Capacity vs. Speed feel like? What's in the storm zone?
- **Investment**: Leaderboard position — can I climb higher next run?
- **Social**: Watching rivals get wiped and their haul scatter

---

## Game Pillars

### Pillar 1: Every Carry Is a Gamble

The more survivors you carry, the slower and more valuable your boat becomes. Risk and reward scale together always.

*Design test*: If we're debating whether to cap capacity at a low number "for balance," this pillar says: keep capacity high but punish overloading with speed reduction. The tension IS the design.

### Pillar 2: Death Is a Drama, Not a Punishment

Dying scatters your haul and creates excitement for everyone nearby. Death should feel cinematic and immediately recoverable.

*Design test*: If we're debating whether to add a death penalty (spawn delay, score wipe), this pillar says no — the scatter mechanic is the penalty, and it creates content for rivals rather than frustrating the dead player.

### Pillar 3: Sessions Are Snack-Sized

Everything fits in 10 minutes. No session requires more.

*Design test*: If a feature requires players to play >10 minutes to experience its payoff, it belongs in a different game. Upgrades, route mastery, and leaderboard climbs must be achievable within one session.

### Anti-Pillars

- **NOT a story game**: No narrative arcs, no cutscenes, no lore. Story adds scope without serving 3-minute sessions.
- **NOT persistent power**: No cross-session stat carry. Upgrades reset each session. Persistent power would break .io balance and require server-side account infrastructure beyond scope.
- **NOT a co-op game**: No teaming mechanics. Solo competition only. Co-op dramatically increases networking complexity.

---

## Inspiration and References

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| Slither.io | Drop-on-death, steal rival haul, risk/reward growth | Rescue-based pickup (not eating), explicit port deposit step, combat weapons | Validates the core tension loop for .io |
| Agar.io | Simple controls, live rivals, leaderboard | No direct absorb mechanic; combat is missile-based | Validates the "grow and compete" player behavior |
| Stormworks | Rescue theme, ocean setting | Far simpler; no simulation; touch-native | Validates the fantasy — rescuing feels heroic |

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | 14–35 |
| **Gaming experience** | Casual to mid-core |
| **Time availability** | 5–15 minute sessions on commute, break, or couch |
| **Platform preference** | Mobile-first; web secondary |
| **Current games they play** | Slither.io, Agar.io, Among Us, casual mobile titles |
| **What they're looking for** | Quick competitive sessions, satisfying moment-to-moment action, social schadenfreude (watching rivals die) |
| **What would turn them away** | Long sessions required, complex tutorial, persistent grind required to compete |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Engine** | Unity 6.3 LTS |
| **Key Technical Challenges** | Real-time multiplayer netcode for 10–50 players; server-authoritative rescue attribution; mobile performance with many entities; survivor visual stacking on boat |
| **Art Style** | 2D top-down, stylized cartoon — mobile-friendly, high contrast |
| **Art Pipeline Complexity** | Low-Medium (2D sprites, minimal animations) |
| **Audio Needs** | Moderate (SFX-heavy: splash, explosion, deposit fanfare; ambient ocean loop) |
| **Networking** | Dedicated Server / Client-Server (server-authoritative) |
| **Content Volume** | 1 ocean map (MVP), 3 boat types, 6 upgrade stats, 4+ hazard types, 2 special zone types |
| **Procedural Systems** | Survivor spawn distribution (semi-random per zone); hazard placement (semi-random) |

---

## Risks and Open Questions

### Design Risks

- Core loop may feel repetitive after 10+ sessions if upgrade variety is low
- PvP combat (missiles/mines) may frustrate casual players who just want to rescue

### Technical Risks

- Real-time multiplayer for 50 players on mobile requires dedicated server infrastructure (latency, cost)
- Server-authoritative rescue attribution (two players at same survivor simultaneously) requires careful conflict resolution
- Survivor stacking visuals with many players may hit mobile draw-call budget

### Market Risks

- .io genre on mobile is crowded; differentiation via rescue theme and visual drama must be felt immediately
- Web and mobile monetization models differ significantly — monetization strategy needs early decision

### Scope Risks

- Networking infrastructure is the biggest scope risk; multiplayer complexity can expand dramatically
- Boat type balancing requires significant playtesting iteration

### Open Questions

- Is the deposit-at-port step fun or does it feel like a chore? → Resolve with core loop prototype
- Does the capacity/slowdown mechanic feel punishing or exciting? → Prototype test
- What's the right session timer length for mobile? → A/B test at 3 min vs. 5 min vs. 7 min

---

## MVP Definition

**Core hypothesis**: Players find the rescue-carry-deposit loop engaging and the death-drop mechanic exciting in 3–5 minute sessions.

**Required for MVP**:
1. Boat movement (touch drag, responsive on mobile)
2. Survivor spawning + proximity rescue (individuals only for MVP)
3. Rescue Port deposit (score conversion)
4. 2+ live players in same session
5. Basic leaderboard (score ranking)
6. Death + haul scatter mechanic

**Explicitly NOT in MVP**:
- Boat types (add post-MVP)
- Weapon system (missiles / mines — add post-MVP)
- Upgrade Port (add post-MVP with currency system)
- Environmental hazards beyond basic sharks (add post-vertical-slice)
- Storm zones (add in Alpha)
- Small boats / rescue boats as rescue targets (add post-MVP after individual rescue is solid)

### Scope Tiers

| Tier | Content | Features | Timeline |
| ---- | ---- | ---- | ---- |
| **MVP** | 1 map zone, individuals only | Movement, rescue, deposit, death scatter, 2+ players | 6–8 weeks |
| **Vertical Slice** | 1 full map, all rescue target types | + Currency, Upgrade Port, 1 weapon (missiles), sharks | 10–14 weeks |
| **Alpha** | Full map + storm zones | + All hazards, boat types, mine dropping, all rescue types | 20–26 weeks |
| **Full Vision** | Polished + monetization | + Cosmetics, meta progression, matchmaking, analytics | 32–40 weeks |

---

## Next Steps

- [x] Engine configured: Unity 6.3 LTS (`/setup-engine`)
- [ ] Decompose concept into systems (`/map-systems`)
- [ ] Prototype core loop: movement + rescue + deposit (`/prototype boat-rescue-loop`)
- [ ] Design per-system GDDs (`/design-system`)
- [ ] Create architecture blueprint (`/create-architecture`)
- [ ] Plan first sprint (`/sprint-plan new`)
