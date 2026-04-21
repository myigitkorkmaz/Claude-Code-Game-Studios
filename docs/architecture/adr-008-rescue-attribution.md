# ADR-008: Rescue Attribution Server Protocol

## Status
Accepted

## Date
2026-04-21

## Last Verified
2026-04-21

## Decision Makers
Technical Director / Solo Developer

## Summary
When two players attempt to rescue the same survivor simultaneously, the server must resolve the conflict fairly. We will use a first-received-wins protocol with a 50ms tie-break window resolved by server-recorded proximity, and deterministic fallback to lower `clientId`. Anti-cheat: server validates client position is within 0.5m of server-recorded position before accepting any pickup request.

## Engine Compatibility

| Field | Value |
|-------|-------|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Networking |
| **Knowledge Risk** | HIGH — depends on NGO `[ServerRpc]` timing guarantees in Unity 6.3 |
| **References Consulted** | `docs/engine-reference/unity/current-best-practices.md` |
| **Post-Cutoff APIs Used** | `[ServerRpc(RequireOwnership = false)]` — available in NGO Unity 6.x |
| **Verification Required** | Confirm `[ServerRpc(RequireOwnership = false)]` allows any client to call pickup on any survivor |

## ADR Dependencies

| Field | Value |
|-------|-------|
| **Depends On** | ADR-001 (NGO), ADR-004 (EntityManager for survivor despawn) |
| **Enables** | RescuePickup feature implementation |
| **Blocks** | RescuePickup system — cannot be built without this protocol |
| **Ordering Note** | Implement alongside EntityManager; both needed before SurvivorSpawning can be tested end-to-end |

## Context

### Problem Statement
Two players within pickup range of the same survivor will both fire pickup requests within milliseconds of each other. Without server-side resolution, both clients would get the survivor (duplication exploit) or neither gets it (race condition). This is the highest-fairness-risk system in the game.

### Constraints
- Server tick rate: 20 Hz (50ms window naturally aligns with one tick)
- Mobile network latency: expect 30–150ms variance between clients
- No split-rescue: one survivor, one winner, always
- Loser receives no feedback (prevents griefing psychology from knowing they "lost" a pickup)

### Requirements
- Server-authoritative: no client can self-attribute a survivor
- Fair tie-break: closest player wins within 50ms window
- Anti-cheat: validate client-reported position against server-known position
- Zero duplication: a survivor can only be attributed once

## Decision

Client detects proximity locally and calls `[ServerRpc] RequestPickupServerRpc(survivorNetworkObjectId)`. Server validates range, registers the request in a pending queue keyed by `survivorNetworkObjectId`, waits 50ms for any competing requests, then resolves.

### Architecture

```
Client (proximity detected)
  └── RequestPickupServerRpc(survivorId) → Server

Server: PendingPickups Dictionary<ulong, List<PickupRequest>>
  PickupRequest { clientId, clientPosition, receiptTime }

  On first request for survivorId:
    - Validate: survivor exists + unclaimed + client in range
    - Add to pending queue
    - Start 50ms resolution timer (coroutine)

  On timer expiry (or 2nd request within window):
    - Sort pending by: distance ASC, then clientId ASC (deterministic)
    - Winner: DespawnSurvivor + AddToCapacity + broadcast claimed
    - Losers: silently ignored

Anti-cheat validation:
  serverKnownPos = EntityManager.GetPosition(clientId)
  if (|serverKnownPos - request.clientPosition| > 0.5m) → reject silently
```

### Key Interfaces

```csharp
// On player's NetworkBehaviour
[ServerRpc(RequireOwnership = false)]
public void RequestPickupServerRpc(ulong survivorNetId, Vector2 clientPosition,
    ServerRpcParams rpcParams = default)
{
    ulong callerId = rpcParams.Receive.SenderClientId;
    // validate + enqueue + resolve
}

// Resolution result broadcast
[ClientRpc]
private void SurvivorClaimedClientRpc(ulong survivorNetId, ulong winnerClientId);
```

### Implementation Guidelines
1. Use `StartCoroutine(ResolvePickupAfterWindow(survivorId))` on server — 50ms window.
2. If only one request arrives before window expires, resolve immediately (no need to wait full 50ms).
3. Despawn the survivor entity via `EntityManager.DespawnEntity()` *before* broadcasting the winner — prevents any late request seeing it as available.
4. Mark survivor `isClaimed = true` atomically on first valid request to block duplicates even during the window.
5. Never send "you lost the pickup" feedback to the losing client.

## Alternatives Considered

### Alternative 1: First-come-first-served, no window
- **Pros**: Simplest implementation; lower latency
- **Cons**: Heavily favors low-latency (proximity to server) players; feels unfair to mobile players with 100ms ping
- **Rejection Reason**: Unfair for a game where physical proximity should determine winner

### Alternative 2: Client-authoritative pickup (trust client)
- **Pros**: Zero latency — instant pickup feedback
- **Cons**: Trivially exploitable; any packet manipulation duplicates survivors
- **Rejection Reason**: .io games are prime exploit targets; must be server-authoritative

## Consequences

### Positive
- Provably fair: closest player always wins a contested pickup
- No duplicate survivors
- Anti-cheat validates positions without exposing why a request was rejected

### Negative
- 50ms window adds perceived latency to pickup feedback on low-contention pickups (most pickups)
- Mitigation: play optimistic pickup audio on client immediately; revert if server denies (rare)

### Neutral
- Loser receives no feedback — reduces frustration but also reduces clarity

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| 50ms coroutine overhead at high entity counts | Low | Low | Pool coroutines; max ~10 contested pickups simultaneously at 50 players |
| Anti-cheat false positives rejecting legitimate pickups (high-lag client) | Medium | Medium | Increase validation threshold to 1.5m for clients with RTT > 200ms |

## Performance Implications

| Metric | Before | Expected After | Budget |
|--------|--------|---------------|--------|
| Server CPU per contested pickup | N/A | <0.1ms | <1ms |
| Pending queue memory | N/A | ~1KB peak | Negligible |

## Migration Plan
N/A — greenfield.

**Rollback plan**: Replace with first-come-first-served (remove 50ms window). One-line change in `ResolvePickupAfterWindow`.

## Validation Criteria

- [ ] Two simultaneous pickup requests for same survivor: exactly one client receives it
- [ ] Closer client wins in tie-break scenario (measurable via server-side distance logging)
- [ ] Teleport cheat (spoofed position >0.5m from server record) is silently rejected
- [ ] Optimistic audio plays on client; no revert sound when uncontested (happy path)

## GDD Requirements Addressed

| GDD Document | System | Requirement | How This ADR Satisfies It |
|-------------|--------|-------------|--------------------------|
| `design/gdd/sys-rescue-attribution.md` | Rescue Attribution | First pickup packet wins; 50ms tie-break by distance | 50ms window + distance sort implemented server-side |
| `design/gdd/sys-rescue-attribution.md` | Rescue Attribution | Server validates pickup range before attribution | Anti-cheat position check + range check in `RequestPickupServerRpc` |
| `design/gdd/sys-rescue-pickup.md` | Rescue Pickup | Proximity trigger sends request to server | `RequestPickupServerRpc` called from client proximity trigger |

## Related
- ADR-001 — NGO `[ServerRpc]` mechanism
- ADR-004 — EntityManager used to despawn claimed survivor
