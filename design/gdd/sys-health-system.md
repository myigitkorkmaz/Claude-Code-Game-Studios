# Health System

**Game**: Lifeguard.io
**System**: sys-health-system
**Engine**: Unity 6.3 LTS
**Last Updated**: 2026-04-20

---

## 1. Overview

The Health System tracks hit points for all damageable entities — primarily player boats, but also certain environmental entities (e.g., krakens have HP pools). It receives damage events from hazard and combat sources, applies them to the correct entity's HP pool, enforces server authority, and fires the death event when HP reaches zero. Clients receive HP updates and render visual feedback (damage flash, health bar), but all damage arithmetic happens on the server. No HP regeneration occurs unless a player has purchased the relevant upgrade.

## 2. Player Fantasy

Getting hit feels immediate and punishing — the boat shudders, the health bar drops visibly. Low HP creates dread: the ocean looks more dangerous, every nearby enemy is a threat. Death is dramatic: the boat breaks apart, survivors scatter into the water. The 3-second invincibility after respawn gives just enough room to breathe and reorient before diving back in.

## 3. Detailed Rules

- **HP pools**: Each boat entity has a `current_hp` and `max_hp`. Starting HP equals `max_hp` (configurable per boat type; see Tuning Knobs). HP is an integer.
- **Damage sources and their base damage values**:
  - Sea Mine detonation: 40 damage
  - Sea Crag collision: 15 damage per second of contact (applied every 0.5 s as 7–8 damage ticks)
  - Linear Shark bite: 10 damage per bite (bite rate: once per 1.5 s while in contact)
  - Area Shark/Kraken: 20 damage per pulse (pulse rate: once per 2.0 s while entity is in zone)
  - Rival missile hit: 30 damage
  - Rival mine detonation: 35 damage
- **Server authority**: The server receives collision/hit events, looks up the target EntityId in the HP registry, subtracts damage, and broadcasts `HpUpdateMsg` to all clients. Clients do not modify HP locally.
- **Death trigger**: When `current_hp <= 0` after damage is applied, the server fires `EntityDeathEvent(EntityId)`. The Health System does not handle death consequences — it only fires the event. The Entity Manager and Scoring System respond to it.
- **No regen by default**: `current_hp` does not increase over time unless the Regen Upgrade is active (not in Alpha scope — flag for future).
- **Invincibility frames (iframes)**: After a boat respawns, it has `IFRAME_DURATION_S` = 3.0 seconds of invincibility. During iframes, all incoming damage is discarded on the server. Clients render a visual indicator (blinking boat sprite) for the duration.
- **Damage cap per tick**: No single damage event can reduce HP by more than 50 in one server tick (prevents simultaneous multi-source instakills from feeling unfair). If combined damage in one tick exceeds 50, excess is queued and applied next tick.

## 4. Formulas

```
-- Damage application
new_hp = max(0, current_hp - damage_amount)

-- Damage cap per tick
tick_damage_budget = 50
if incoming_damage > tick_damage_budget:
    applied_damage = tick_damage_budget
    deferred_damage = incoming_damage - tick_damage_budget
else:
    applied_damage = incoming_damage
    deferred_damage = 0

-- Death check
if new_hp <= 0:
    fire EntityDeathEvent(entity_id)

-- Iframe check
is_invincible = (current_time - respawn_time) < IFRAME_DURATION_S
if is_invincible:
    discard damage event
```

## 5. Edge Cases

- **Simultaneous damage from multiple sources**: Both events arrive at the server in the same tick. The tick damage cap (50) applies. Excess is deferred to the next tick. Death can still occur if deferred damage reduces HP to 0 on the next tick.
- **Damage event for a dead entity**: If a `DamageEvent` arrives for an entity whose `State == Dead`, it is silently discarded. No double-death can occur.
- **Damage during iframes**: Discarded on the server. A misfired `HpUpdateMsg` is not sent — the client's HP display does not change, maintaining the invincibility illusion.
- **Crag sustained contact**: A boat sitting still in a crag takes damage every 0.5 s. If the player moves away mid-tick, the next damage tick is cancelled when the exit collision event clears the contact flag.
- **HP upgrade applied mid-session**: The Upgrade System fires `MaxHpChangedEvent`. The Health System increases `max_hp` by the upgrade delta and increases `current_hp` by the same delta (current HP scales with max HP on upgrade).
- **Session end with HP at 0**: Entity death event fires normally; session end events fire immediately after. Results are computed with pre-death score state.

## 6. Dependencies

- **Entity Manager** (`sys-entity-manager`) — provides the entity registry; Health System registers and deregisters HP pools as entities spawn/despawn
- **Hazard System** (`sys-hazards`) — source of mine, crag, shark, and kraken damage events
- **Combat System** (`sys-combat`) — source of missile and mine damage events from rival players
- **Upgrade System** (`sys-upgrades`) — fires `MaxHpChangedEvent` when Health or Regen upgrades are purchased
- **Scoring System** (`sys-scoring`) — listens for `EntityDeathEvent` to trigger score scatter and currency drop
- **HUD System** (`sys-hud`) — receives `HpUpdateMsg` to update the health bar display
- **Network Layer** (`sys-network`) — routes `HpUpdateMsg` and `EntityDeathEvent` to clients

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `BASE_MAX_HP_TANK` | 150 | 100–300 | Tank boat starting HP |
| `BASE_MAX_HP_SPEEDBOAT` | 75 | 50–150 | Speedboat starting HP |
| `BASE_MAX_HP_COLLECTOR` | 100 | 75–200 | Collector starting HP |
| `IFRAME_DURATION_S` | 3.0 | 1.0–5.0 | Invincibility window post-respawn |
| `TICK_DAMAGE_CAP` | 50 | 20–100 | Max damage in one server tick |
| `MINE_DAMAGE` | 40 | 10–80 | Sea mine and rival mine detonation |
| `CRAG_DAMAGE_PER_TICK` | 7–8 | 5–20 | Crag contact (applied every 0.5 s) |
| `SHARK_BITE_DAMAGE` | 10 | 5–25 | Linear shark bite |
| `AREA_HAZARD_PULSE_DAMAGE` | 20 | 10–40 | Area shark / kraken pulse |
| `MISSILE_DAMAGE` | 30 | 15–60 | Rival missile direct hit |

## 8. Acceptance Criteria

- [ ] A boat receiving mine damage is reduced by exactly 40 HP on the server, with `HpUpdateMsg` broadcast within one server tick (unit test)
- [ ] `EntityDeathEvent` fires when HP reaches exactly 0 or below — not before, not for negative HP inputs on an already-dead entity (unit test)
- [ ] During the 3-second iframe window, damage events from all sources are discarded and HP does not change (integration test: spawn, deal damage at t=1s, verify HP unchanged)
- [ ] Simultaneous damage events totaling more than 50 in one tick are capped to 50 applied, remainder deferred (unit test with two simultaneous damage events)
- [ ] Clients display the correct HP value within 100 ms of a `HpUpdateMsg` being sent from the server
- [ ] Blinking iframe visual plays for exactly 3.0 seconds on the local client after respawn
- [ ] Crag sustained contact applies damage every 0.5 seconds while contact is maintained; damage stops on exit (integration test with stationary boat in crag collider)
- [ ] HP upgrade correctly increases both `max_hp` and `current_hp` by the upgrade delta (unit test)
