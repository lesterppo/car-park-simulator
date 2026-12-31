# Car Park Simulator

Play: https://lesterppo.github.io/car-park-simulator/

Golden-hour parking game in a single HTML file. Assets: NVIDIA SimReady (CC-BY-4.0), Poly Haven (CC0), Hunyuan3D-2 generated cars.

Build: **v3.0-multiplayer-20270101** (also shown on the start screen).

## Modes

- **Parking** — 5 bays, plus free drive.
- **Race** — 3 laps. On the start screen pick **humans (1–6)** and **AI cars (0–7)**, max 8 cars total. 1 human = solo vs AI; 2+ humans opens an online room.
- **Online room** — create a room, share the 6-character code or the `?room=CODE` invite link (add `&name=YourName` to prefill/auto-join). Lobby shows players, ready toggles, and host settings: mode (Race / Car Park Battle), max humans 2–6, race AI 0–7 (humans + AI ≤ 8). Host starts with 2+ humans; a labelled solo-test start lets the host test alone with AI. There is no lobby timeout.
- **Car Park Battle** — every human spawns at a different location, all the same distance (30.0 m, spread < 0.01 m) from the **same** target bay, with parked cars/cones cleared near spawns. First valid park (fully in the bay, stopped in P) wins; live ranking by distance/alignment; others may continue for 2nd/3rd, or the host ends it. Same shared seed = identical layout on every client.

## How rooms work / limits

- WebRTC peer-to-peer via the public PeerJS broker (`0.peerjs.com`; self-hosted PeerServer supported via `?peerHost=&peerPort=&peerPath=&peerSecure=1`; strict-NAT TURN override via `?turn=turn:host:3478&turnUser=&turnCred=` (add `&ice=relay` to force relay, `?stun=` for a custom STUN)); PeerJS (vendored `peerjs.min.js`, CDN fallback) loads only when you create/join a room, so solo modes work fully offline/if the broker is down (you get a plain error in the lobby instead).
- Host-authoritative lobby, countdown, seed/config, AI cars, target bay and winner. Each client simulates its own car and broadcasts state ~15 Hz; remote cars are interpolated with nameplates, minimap dots and simple collision presence. No anti-cheat — clients are trusted.
- A disconnected guest's car is removed and the race continues; if the host disconnects the room ends plainly for everyone. Peers ping every 2 s and are pruned after 15 s of silence; host/guest send graceful leaving notices (no host migration).
- WebRTC needs a reachable ICE path: PeerJS's default STUN/TURN is used, but strict NATs/firewalls can still block some pairs (the lobby/`__cps` surface the ICE state so the failure stage is diagnosable). No accounts, no server-side state; room codes are short-lived and guessable in principle — share them only with your players.

## Controls

Press-and-turn wheel (±540°), analogue pedals (brake wins), gated P-R-N-D selector (hold brake to shift). Keyboard: A/D steer, W/S gas/brake, E/Q shift, 1–4 = P/R/N/D, Space park brake, C camera, R reset, Esc pause (solo only).

## Test hook

`window.__cps` is a small, harmless evidence hook: `state()` returns build, room code/role/ICE state, player list, own + remote + AI positions/headings/speeds, position tower, target bay, battle spawns with distances/spread, and winner/results. Helpers mirror UI actions: `createRoom(name)`, `joinRoom(code, name)`, `hostStart(soloTest)`, `setReady(bool)`, `forceStartRace(ai)`, `forceStartBattle(seed)`, `forcePark()`, `forceFinishRace()`, `endBattle()`, `returnToLobby()`, `leaveRoom()`.

## Credits

Multiplayer v3.0 was built in two independent agent legs (Muse + Gemini Task) and merged best-of-both: the Gemini leg contributed the render-tier policy cross-check, the Android/low-tier halation (gradePass) gate, ping/prune + host-leaving teardown, and the battle contested/hold-judge design (1.0 s hold, host-confirmed).
