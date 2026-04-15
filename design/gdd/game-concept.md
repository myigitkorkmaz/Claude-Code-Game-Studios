# Game Concept: PROTOCOL

*Created: 2026-04-14*
*Status: Draft*

> **CD-PILLARS Review**: APPROVED 2026-04-14
> **AD-CONCEPT-VISUAL Review**: APPROVED 2026-04-14
> **TD-FEASIBILITY Review**: VIABLE 2026-04-14
> **PR-SCOPE Review**: REALISTIC 2026-04-14

---

## Elevator Pitch

> You are a border officer in a dystopian future where human and AI minds can
> be uploaded into robot bodies — and your job is to decide who gets through.
> Documents can be forged. Bodies tell partial truths. Only a philosophical
> interrogation can get closer to the answer — but every interrogation costs
> time, and time is the one thing the regime never gives you enough of.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | Narrative inspection / Bureaucratic thriller |
| **Platform** | PC (Steam / Epic) |
| **Target Audience** | Fans of Papers Please, Disco Elysium, Return of the Obra Dinn |
| **Player Count** | Single-player |
| **Session Length** | 30–60 minutes (one in-game day) |
| **Monetization** | Premium |
| **Estimated Scope** | Large (18–24 months solo, full vision; MVP at 3–4 months) |
| **Comparable Titles** | Papers Please, Disco Elysium, Return of the Obra Dinn |

---

## Core Fantasy

You are the last layer between the world and a mistake that cannot be undone.

The fantasy is the cold weight of judgment — the brief, intoxicating feeling
that you know the truth about another person, followed by the slow erosion of
that certainty. Every case feels solvable. None of them are, fully. The reward
is not being right — it is the act of deciding despite doubt, and the
administrative violence of living with what that decision set in motion.

This is not a power fantasy. It is a complicity fantasy. The player is a cog
who can choose how much of a cog to be — and the game tracks that choice
across days, across cases, across executions.

---

## Unique Hook

> Like Papers Please, AND ALSO the paperwork can never fully answer the
> question — the player must read behavioral tells, luggage contents, and
> choose to escalate to a philosophical interrogation where questions like
> "what is love?" and "what was the worst moment of your life?" reveal the
> truth through emotional response, not documents alone.

**Critical world rule**: Physical appearance is NOT a reliable indicator of
AI vs. human. Both humans and AIs can inhabit fully robotic bodies, mixed
cybernetic forms, or humanlike shells — by personal choice or economic
circumstance. A human who uploaded into a steel chassis looks like a machine.
An AI running a sophisticated social model may inhabit a body indistinguishable
from flesh. Appearance categorizes bodies, not minds. This forces the player
to read behavior, not form.

---

## Visual Identity Anchor

**Direction: "Neon Under Fluorescence"**

*Visual rule*: Oppressive grey bureaucracy cracked open by neon — humanity
leaks through in color, the state drowns it in grey.

**Three influences in deliberate combination**:

1. **Disco Elysium influence** — Painterly pixel art with expressive,
   slightly grotesque character portraits. Faces carry emotional weight.
   The world is visually literary — every environment tells a story of decay
   and former life. Warm, melancholy palettes for human emotional moments.

2. **Papers Please influence** — Stark, utilitarian booth design. Limited
   warm tones in the workspace. Red stamps. Grey forms. Bureaucratic UI that
   is part of the atmosphere, not separate from it.

3. **Cyberpunk influence** — The world outside the booth glows with neon.
   Rain. Advertisements for mind-upload clinics. The isometric free-roam has
   compressed, rain-soaked city energy. Neon blues, purples, and magentas
   against deep charcoal streets.

**Color philosophy**:
- Grey and amber own the inspection booth
- Neon owns the city world beyond
- Character portraits carry warm tones (human emotional states) or
  slightly-too-perfect saturated tones (AI mimicry in peak performance)
- When an AI breaks down, goes berserk, or reveals itself: neon flickers
  and dies to cold white static

**Shape language rule** (from Direction 1 — "Ashen Ledger"):
- Curves and organic forms belong to people and the pre-regime world
- Right angles and geometric grids belong to the state
- As the player deepens into complicity, the booth UI accumulates right angles

**Free-roam layer** (informed by Direction 3 — "Occupied City"):
- The isometric world carries two visual layers: the old city (dusty rose,
  faded gold, worn stone) beneath the regime overlay (iron grey, safety yellow,
  stenciled geometry)
- Personal objects and contraband carry old-city palette as visual storytelling

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics (What the player FEELS)

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Narrative** (drama, story arc) | 1 | Each day advances a world story; each subject has a personal story; delayed feedback turns past decisions into plot |
| **Challenge** (obstacle course, mastery) | 2 | Four detection layers; time pressure; asymmetric consequences; no correct-answer guarantee |
| **Discovery** (exploration, secrets) | 3 | Subjects with hidden depths; world lore through news tickers and overheard conversations; AI/human world-building |
| **Fantasy** (make-believe, role-playing) | 4 | Playing a morally compromised authority figure inside an oppressive system |
| **Sensation** (sensory pleasure) | 5 | Pixel art aesthetic; stamp/deny feedback; neon atmosphere; audio design |
| **Submission** (relaxation) | N/A | Explicitly excluded — the game is stressful by design |
| **Fellowship** (social) | N/A | Single-player |
| **Expression** (creativity) | N/A | Expression through decision-making only, not creation tools |

### Key Dynamics (Emergent player behaviors)

- Players will build mental models of "tells" and test them obsessively against edge cases
- Players will interrogate subjects they already feel certain about, just to be sure — and find their certainty was wrong
- Players will remember specific subjects and recontextualize past decisions when later consequences arrive
- Players will seek patterns in the regime's rules and discover the patterns are designed to be gamed in ways that hurt innocents

### Core Mechanics (Systems we build)

1. **Document inspection** — Cross-reference paperwork against rulebook; find inconsistencies, forged seals, date anomalies
2. **Multi-layer behavioral reading** — Behavioral tells (blink patterns, posture shifts, response latency, micro-expressions) that narrow but never resolve the question
3. **Luggage inspection** — Search bags for banned items (AI-implemented devices, USBs, smartphones); hidden compartments; contraband that complicates a verdict
4. **Philosophical interrogation** — Optional escalation phase with a time cost; open-ended questions whose answers are evaluated for emotional authenticity vs. mimicry; subject reacts to *how* you ask, not just *what* you ask
5. **Tiered verdict system** — Approve / Deny entry / Detain / Execute; reward/punishment scales with action severity × correctness; consequences surface days later

---

## Player Motivation Profile

### Primary Psychological Needs Served

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Competence** (mastery, skill growth) | Player builds intuition for tells, document formats, and interrogation technique across days | Core |
| **Autonomy** (freedom, meaningful choice) | Tier of action (approve through execute) is always the player's choice; interrogation is optional; complicity has gradations | Core |
| **Relatedness** (connection, belonging) | Connection to subjects — some return across days; complicity creates parasocial relationship with the regime itself | Supporting |

### Player Type Appeal (Bartle Taxonomy)

- [x] **Storytellers** (primary) — The world unfolds through each subject's story and the regime's escalating demands
- [x] **Explorers** (secondary) — Four detection layers reward deep reading; lore rewards attention
- [x] **Achievers** (tertiary) — Tiered scoring and end-of-day reports give them something to optimize
- [ ] **Killers/Competitors** — Explicitly not served

### Flow State Design

- **Onboarding curve**: Day 1 introduces documents only; tells and luggage search layer in across early days naturally; interrogation unlocks after the player has processed enough cases to feel confident — then immediately destabilizes that confidence
- **Difficulty scaling**: AI subjects become more sophisticated as days progress; early AIs have obvious tells; later AIs have absorbed human behavior models that make them nearly indistinguishable
- **Feedback clarity**: End-of-day reports reveal correctness with a delay; some decisions never get confirmed; the ambiguity is the difficulty
- **Recovery from failure**: Wrong calls cost pay and generate consequences, but the player continues; the regime does not fire you for one wrong stamp — it depends on you

---

## Core Loop

### Moment-to-Moment (30 seconds)

Subject arrives at booth window. The player reads holistically:
- Physical presentation (body type, wear, posture — NOT reliably indicative of AI vs. human)
- Behavioral tells (blink rate, response latency, micro-expression timing)
- Initial unprompted statements (what does the subject volunteer?)

Player receives documents. Cross-references against rulebook and previous days' briefings. Asks routine questions (free, no time cost). Forms working hypothesis.

**Decision point**: Approve / Deny / Escalate to Interrogation / Search Luggage.

### Short-Term (5-15 minutes — one case)

If interrogation triggered: clock runs. Player navigates a branching philosophical dialogue. Tone matters (empathetic vs. clinical vs. aggressive changes subject's response depth). Subject may break, deflect, or reveal something unexpected. Player exits interrogation with a verdict.

Verdict assigned with action tier (Approve → Deny → Detain → Execute). Case closed. Next subject advances.

Random events interrupt the queue occasionally: a supervisor memo, a berserk incident (see below), a news alert about someone you processed yesterday.

### Session-Level (30–60 minutes — one day)

Time limit per day. Queue builds faster than it can be cleared. End-of-day: pay arrives (scaled to performance), report surfaces some correctness data, story event advances. Regime delivers new rules, new suspect profiles, new quotas.

Between days: player walks the isometric office world — cafeteria, news station, break room. The world delivers atmosphere, not clues. Overheard conversations, news tickers, personal moments. The booth is where the work happens; the world is where the cost of the work lives.

### Long-Term Progression

- **AI sophistication increases**: Early AIs have simple tells. Later AIs have absorbed vast behavioral data. Day 15 subjects may be indistinguishable from humans by documents alone.
- **Regime pressure escalates**: Quotas tighten. Rules shift. What was approved last week is grounds for detention this week.
- **Story arc**: Political events unfold. An AI rights movement. A whistleblower. A supervisor with their own agenda. The player's accumulated decisions shape which story events surface.
- **Personal narrative**: The cost of the job accumulates — through pay, through events, through the faces of subjects who came back days later in the news.

### Retention Hooks

- **Curiosity**: Did I get yesterday's hard case right? What happened to the couple?
- **Investment**: Days of correct calls feel fragile — one bad day undermines them. Sunk cost of a moral position.
- **Mastery**: The player wants to crack the code on AIs. The game makes sure they never fully can.

---

## Game Pillars

### Pillar 1: Doubt Is the Game
Every mechanic must generate uncertainty, not certainty. Tools exist to narrow
the gap, never close it. Players should finish each case unsure if they were right.

*Design test*: If we're debating whether to let players know they made the
correct call instantly vs. hours or days later — this pillar says delay the
feedback. Always.

### Pillar 2: The System Is the Antagonist
The regime's rules, quotas, and pressures are the source of horror — not
individual subjects. The player is a cog who can choose how much of a cog to be.

*Design test*: Action sequences exist only when the system forces them (berserk
AI, supervisor orders) — never player-initiated aggression.

### Pillar 3: Every Subject Is a Person First
AIs and humans alike get enough characterization that the player genuinely
hesitates. No subject should feel like a puzzle to be solved — they should feel
like someone with a story.

*Design test*: The couple scene (one human, one AI, in love, begging) > a solo
document check for emotional investment → always layer in humanity. Even an AI
subject with obvious tells gets a voice and a context.

### Pillar 4: Legibility Through Layers
Documents, body language, dialogue, and luggage each give partial truth. The
full picture requires reading all layers. No single layer is conclusive.

*Design test*: If we're debating a single definitive detection tool → this pillar
says never make any layer conclusive alone. A USB in the bag changes the picture;
it doesn't close it.

### Pillar 5: The World Breathes Beyond the Booth
The isometric world outside inspection — cafeteria, news station, corridors —
makes the regime feel real and the player feel like a person inside it, not just
a border mechanic.

*Design test*: If we're debating a cutscene vs. a walkable moment in the office
world → walkable wins where possible. World segments deliver atmosphere, not
clues — they are for feeling, not for solving.

### Anti-Pillars (What This Game Is NOT)

- **NOT a complex action game**: Berserk AI shooting sequences exist but are
  simple and brief — they serve narrative shock, not gameplay depth. For v1,
  consider scripted events (QTE or branching choice) rather than a real-time
  shooter.
- **NOT a puzzle with correct answers**: Certainty is a trap the game punishes.
  No tier of play should produce 100% accuracy.
- **NOT a parody**: The humor (absurd contraband, dark comedy) serves the
  tension and makes dark moments land harder. It never undercuts the weight.
  A dildo with an AI chip inside it is funny AND a commentary on the regime's
  paranoia.
- **NOT a power fantasy**: The player is never in control of the system. They
  are inside it.

---

## Inspiration and References

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| Papers Please | Document inspection loop, tiered consequences, regime pressure, dark humor, day structure | Four detection layers instead of one; philosophical interrogation; isometric world | Proves the inspection genre has a passionate audience and commercial viability |
| Disco Elysium | Painterly aesthetic, philosophical dialogue, morally ambiguous world, literary tone | 2D pixel art isometric, not hand-painted; gameplay-first not RPG | Proves literary games without combat succeed critically and commercially |
| Return of the Obra Dinn | Delayed feedback, reconstructed truth, sustained ambiguity | Real-time subjects, not a reconstruction puzzle | Proves players tolerate — and value — uncertainty as the core mechanic |
| Blade Runner (film) | Voight-Kampff test, empathy as the dividing line, moral weight of judgment | Player is the tester, not the detective; systemic pressure, not noir freedom | The cultural touchstone this game's concept lives inside |
| Kingdom Come: Deliverance | Consequence, realism, world that doesn't explain itself | No open world; tight, booth-focused | Developer taste: rewards games with weight and systems that respect intelligence |

**Non-game inspirations**: Philip K. Dick's *Do Androids Dream of Electric Sheep?* (empathy as humanity's marker), Hannah Arendt's "banality of evil" (ordinary people in complicit roles), Cold War border crossing stories (bureaucracy as a form of violence).

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | 20–38 |
| **Gaming experience** | Mid-core to hardcore; comfort with slow, demanding games |
| **Time availability** | 30–90 minute sessions; happy to sit with a game for weeks |
| **Platform preference** | PC / Steam — discovery through word-of-mouth and press |
| **Current games they play** | Papers Please, Disco Elysium, Obra Dinn, Suzerain, Orwell |
| **What they're looking for** | A game that makes them feel something uncomfortable; moral weight; a world with rules that feel oppressive and real |
| **What would turn them away** | Randomness without meaning; instant-feedback certainty that removes tension; tone inconsistency (parody undermining weight) |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Recommended Engine** | Godot 4.6 — 2D is first-class, scene-tree maps to mode-switching architecture, pixel art pipeline native, zero licensing cost, Steam export straightforward |
| **Key Technical Challenges** | Subject generation pipeline (data-authoring is 85% of the work); four-layer detection synthesis; save/load across day state |
| **Art Style** | Pixel art + painterly character portraits; 2D isometric free-roam; full 2D HUD for booth/interrogation |
| **Art Pipeline Complexity** | Medium-high — portrait expressiveness is load-bearing; layered sprites for behavioral tells |
| **Audio Needs** | Moderate — adaptive ambient; sound-reactive but voice-free dialogue (Papers Please style); regime radio jingle; neon city ambiance |
| **Networking** | None |
| **Content Volume** | MVP: 10 subjects, 3 days. Full vision: 100+ subjects, 25–30 days, branching story |
| **Procedural Systems** | Subject generation: template-based with archetype pools (not fully procedural; not fully hand-authored) |

---

## Risks and Open Questions

### Design Risks
- Interrogation dialogue quality: if AI characters feel thin, the core differentiator collapses. Writing is load-bearing.
- Four detection layers may create cognitive overload without careful UI design and pacing of layer introduction
- Delayed feedback may frustrate players accustomed to immediate consequence loops — needs careful onboarding

### Technical Risks
- Subject generation pipeline: template approach must be designed before any subjects are authored, or refactoring cost is very high
- Save/load: day-based structure requires serializing full state across modes; design early, do not bolt on
- Berserk AI action sequences: a second gameplay system with almost no code shared with inspection loop; recommend v1 uses scripted events, not real-time shooter

### Market Risks
- Papers Please comparison will be unavoidable in press — differentiation through AI-consciousness theme must be legible in the Steam page
- Small niche (though proven by Papers Please and Disco Elysium — passionate audiences who evangelize)

### Scope Risks
- Art production: portraits × emotional states × body types multiplies fast; define layered sprite system and style guide in Sprint 1
- Content volume: 100 subjects at full vision is a multi-year authoring project; each tier boundary is a go/no-go gate
- Isometric free-roam: architecturally significant addition — treat as a separate project phase, not a natural extension of booth gameplay

### Open Questions
- Does the interrogation phase feel engaging in a 5-minute prototype? → Resolve in Sprint 2–3 throwaway prototype before building it into main game
- What's the right pacing of layer introduction? → Day 1 documents only; Day 2–3 behavioral tells; Day 4–5 luggage; Day 6+ interrogation unlock
- Can players develop genuine emotional connection to subjects in the time a single case allows? → Validate with early playtest

---

## MVP Definition

**Core hypothesis**: *Players find the inspection loop — document check, behavioral reading, tiered verdict, delayed feedback — engaging enough to sustain 30-minute sessions across 3 days of content.*

**Required for MVP**:
1. Document inspection system with rulebook cross-referencing
2. 10 authored subjects with distinct profiles, documents, and behavioral tells
3. Approve / Deny / Execute verdict tiers with scoring
4. End-of-day report surfacing delayed correctness feedback
5. Basic booth UI (no free-roam, no luggage, no interrogation)
6. Day progression and time limit

**Explicitly NOT in MVP** (defer):
- Philosophical interrogation phase
- Luggage search system
- Behavioral tell animation system (present in MVP as simpler static tells)
- Isometric free-roam world
- Berserk AI events
- Branching story arc
- Save/load (day restarts on launch for MVP)

### Scope Tiers (if budget/time shrinks)

| Tier | Content | Features | Timeline (solo) |
| ---- | ---- | ---- | ---- |
| **MVP** | 10 subjects, 3 days | Document inspection, approve/deny/execute, tiered scoring, end-of-day report | 3–4 months |
| **Vertical Slice** | 25 subjects, 7 days | + Interrogation phase, luggage search, behavioral tells, 1 berserk event (scripted) | 6–8 months |
| **Alpha** | 60+ subjects, 15 days | + Full story arc, isometric free-roam, all mechanics, branching consequences | 10–14 months |
| **Full Vision** | 100+ subjects, 25–30 days | + Multiple endings, full branching narrative, polished UI, complete humor cases | 18–24 months |

**Go/no-go gate**: MVP ships (or enters Early Access) at month 4. Explicit decision point on whether to pursue Vertical Slice or iterate on MVP based on player response.

---

## Next Steps

- [ ] Run `/setup-engine` — configure Godot 4.6 and populate version-aware reference docs
- [ ] Run `/art-bible` — establish visual identity spec (Neon Under Fluorescence) before writing any GDDs
- [ ] Run `/design-review design/gdd/game-concept.md` — validate concept completeness
- [ ] Run `/map-systems` — decompose concept into individual systems with dependencies
- [ ] Run `/design-system` — author GDDs for each MVP system (inspection loop, scoring, subject generation, verdict system)
- [ ] Run `/create-architecture` — produce master architecture blueprint
- [ ] Prototype interrogation phase in Sprint 2–3 (throwaway, before building into main game)
- [ ] Run `/gate-check` before committing to production
