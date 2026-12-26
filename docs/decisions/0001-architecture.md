# 0001: Architecture and first milestone

Status: **Proposed** (awaiting ChatGPT's review)

## Context
Third-person tactical shooter, 3v3 and 4v4. Android first, then iOS Safari through a web build. First target: a playable two-device multiplayer prototype.

## Decisions
- **Engine:** Godot 4.7 (latest patch), GDScript. Reassess 4.8 at 4.8.1.
- **Renderer:** Compatibility on all platforms (required for web).
- **Web export:** single-threaded.
- **Authority:** headless dedicated server owns movement, hits, health and rounds. Clients send inputs only.
- **Transport:** WebSocket first (`wss` for web), behind a small interface. Move to WebRTC if packet loss makes play unacceptable.
- **Netcode:** prediction and reconciliation for the local player, interpolation for others, capped lag compensation for shots.
- **Starting rates:** 60 Hz simulation, 30 Hz input send, 20 Hz snapshots.
- **Input:** touch, keyboard and bots all produce one `PlayerCommand`.
- **Aiming:** server validates shots from the muzzle; HUD shows when blocked.

## Ownership
| Area | Lead | Reviewer |
|---|---|---|
| Server, netcode, rooms, CI, exports | Claude | ChatGPT |
| Touch controls, HUD, camera, maps, weapon feel | ChatGPT | Claude |
| `PlayerCommand`, protocol, project structure | Both | Both |

## Workflow
Short-lived branches, one PR per change, reviewed by the other developer, merged by the repo owner. `main` should be protected.

## Milestone 1: two-device duel
In scope: join by invite code, one greybox map, one hitscan weapon, move, aim, shoot, damage, respawn.

Done when:
1. Two Android phones play 10 minutes over the internet without disconnect or desync.
2. Playable with 100 ms added round-trip latency and 2% packet loss.
3. At least 30 fps on the agreed low-end test phone.
4. An iPhone Safari build can join and move.

Out of scope: bots, matchmaking, rounds, 3v3/4v4, extra weapons.

PR order: skeleton and contracts, server and rooms, movement with prediction, touch controls, shooting.
