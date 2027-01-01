# Car Park Simulator

Play: https://lesterppo.github.io/car-park-simulator/

Golden-hour parking game in a single HTML file. Assets: NVIDIA SimReady (CC-BY-4.0), Poly Haven (CC0), Hunyuan3D-2 generated cars.

Build: **v3.1-relay-20270101** (also shown on the start screen).

## Modes

- **Parking** — 5 bays, plus free drive.
- **Race** — 3 laps. On the start screen pick **humans (1–6)** and **AI cars (0–7)**, max 8 cars total. 1 human = solo vs AI; 2+ humans opens an online room.
- **Online room** — create a room, share the 6-character code or the `?room=CODE` invite link (add `&name=YourName` to prefill/auto-join). Lobby shows players, ready toggles, and host settings: mode (Race / Car Park Battle), max humans 2–6, race AI 0–7 (humans + AI ≤ 8). Host starts with 2+ humans; a labelled solo-test start lets the host test alone with AI. There is no lobby timeout.
- **Car Park Battle** — every human spawns at a different location, all the same distance (30.0 m, spread < 0.01 m) from the **same** target bay, with parked cars/cones cleared near spawns. First valid park (fully in the bay, stopped in P) wins; live ranking by distance/alignment; others may continue for 2nd/3rd, or the host ends it. Same shared seed = identical layout on every client.

## How rooms work / limits

- **Relay + direct P2P, raced per guest (v3.1).** v3.0 was WebRTC-only and failed phone-to-phone on mobile CGNAT/strict NAT (host created a room, guest stuck at ICE `checking` for 15 s — PeerJS's default TURN hostnames do not resolve). Now the host always opens a relay presence (retained MQTT message + 2 s live beacon) on every public MQTT-over-WSS broker it can reach and listens for relay joins from room creation, while also offering direct WebRTC. The guest scans the same ordered broker list and races relay against WebRTC with the same player id (host dedupes by id); first welcome wins, so guests normally land in the lobby in a few seconds with no 15 s ICE wait. Rooms are mixed-transport: one guest can be on relay while another is direct P2P. The lobby shows the transport plainly — **"Connected via relay"**, **"Direct P2P"**, or **"Connecting… (relay + direct)"** — and errors distinguish a bad code (brokers reachable, no host presence for that code) from a transport failure (no broker reachable and direct P2P failed); a transport failure is never reported as a wrong code. Force one path with `?transport=relay` or `?transport=webrtc` (e.g. `?room=CODE&name=You&transport=relay`).
- Relay brokers, tried in this identical order by host and guest: `wss://public.cloud.shiftr.io:443/mqtt` (the public demo namespace, username/password `public`/`public` by design — not a secret), then `wss://iot.coreflux.cloud:443/mqtt` (anonymous), then `wss://broker.emqx.io:8084/mqtt` (anonymous, last resort: measured ~58 msg/s delivery cap and unreliable retained messages, so state rate drops to 8 Hz/player if a room lands there; the host's 2 s beacon covers presence). These are free public brokers with no SLA; the ordered list plus host multi-homing (presence on all reachable brokers) is the mitigation. State is QoS 0, control/presence QoS 1, keepalive 30 s with a last-will that clears presence. The MQTT client is hand-rolled in `index.html` (no new CDN dependency).
- **Relay privacy, plainly:** topics are `cps/v1/<room-code>/…` because the 6-character code is all a guest knows, so on a public broker anyone can wildcard-subscribe and list live relay rooms, then join one without knowing its code. Presence payloads contain no code and no names (host id, flags, player count, timestamp only), rooms are short-lived, no personal data is sent, and the host remains judge of the game — but do not treat a relay room as private, and share codes only with your players. Sender identity on relay is topic-bound and checked against joined players; clients are still trusted (no anti-cheat).
- Direct path: WebRTC peer-to-peer via the public PeerJS broker (`0.peerjs.com`; self-hosted PeerServer supported via `?peerHost=&peerPort=&peerPath=&peerSecure=1`; strict-NAT TURN override via `?turn=turn:host:3478&turnUser=&turnCred=` (add `&ice=relay` to force TURN relay, `?stun=` for a custom STUN)); PeerJS (vendored `peerjs.min.js`, CDN fallback) loads only when you create/join a room, so solo modes work fully offline/if every broker is down (you get a plain error in the lobby instead, and solo still works).
- Host-authoritative lobby, countdown, seed/config, AI cars, target bay and winner. Each client simulates its own car and broadcasts state ~15 Hz; remote cars are interpolated with nameplates, minimap dots and simple collision presence. No anti-cheat — clients are trusted.
- A disconnected guest's car is removed and the race continues; if the host disconnects the room ends plainly for everyone. Peers ping every 2 s and are pruned after 15 s of silence; host/guest send graceful leaving notices (no host migration).
- Direct WebRTC still needs a reachable ICE path and strict NATs/firewalls can block some pairs — that is exactly what the relay path covers; the lobby/`__cps` surface transport + ICE state so the failure stage is diagnosable. No accounts, no server-side state; room codes are short-lived and guessable in principle — share them only with your players.

## Controls

Press-and-turn wheel (±540°), analogue pedals (brake wins), gated P-R-N-D selector (hold brake to shift). Keyboard: A/D steer, W/S gas/brake, E/Q shift, 1–4 = P/R/N/D, Space park brake, C camera, R reset, Esc pause (solo only).

## Test hook

`window.__cps` is a small, harmless evidence hook: `state()` returns build, room code/role/ICE state, transport (`webrtc`/`relay`/`webrtc+relay`), relay connection/broker/presence, message counters (`msgTx`/`msgRx`, `relayTx`/`relayRx`), per-link kind/broker, state rate and measured relay loss, player list, own + remote + AI positions/headings/speeds, position tower, target bay, battle spawns with distances/spread, and winner/results. Helpers mirror UI actions: `createRoom(name, transport?)`, `joinRoom(code, name, transport?)`, `hostStart(soloTest)`, `setReady(bool)`, `forceStartRace(ai)`, `forceStartBattle(seed)`, `forcePark()`, `forceFinishRace()`, `endBattle()`, `returnToLobby()`, `leaveRoom()`.

## Credits

Multiplayer v3.0 was built in two independent agent legs (Muse + Gemini Task) and merged best-of-both: the Gemini leg contributed the render-tier policy cross-check, the Android/low-tier halation (gradePass) gate, ping/prune + host-leaving teardown, and the battle contested/hold-judge design (1.0 s hold, host-confirmed). v3.1 adds the MQTT-over-WSS relay transport after v3.0's phone-to-phone ICE failure.
