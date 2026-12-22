# peer-share

**The internet just dropped. Keep the chat moving.**

`peer-share` is Relay, a React Native (Expo) mesh chat. Nearby nodes beacon, chat packets hop through relays, and delivery ACKs travel back with store-and-forward.

![Mesh map with CedarFox-42 linked to three roaming relays](./assets/demo-mesh.png)

In this demo, CedarFox-42 joins the field. Three relays appear. MossBridge is in direct radio range. CedarRelay sits farther out, so a chat packet has to hop.

## See it in 30 seconds

```bash
git clone https://github.com/aminakhtar5595/peer-share.git
cd peer-share
npm install
npm run web
```

Open [http://127.0.0.1:43123](http://127.0.0.1:43123). Pick a callsign. Enter the mesh.

![Welcome screen with a callsign ready to enter the mesh](./assets/demo-welcome.png)

Three relay nodes come up on the map. Thin links show who is inside radio range.

On a simulator, device, or Expo Go:

```bash
npx expo start
```

## What just hopped

![Chat with CedarRelay showing a delivered packet after 2 hops](./assets/demo-chat.png)

| Peer | Range | What the mesh did |
| --- | --- | --- |
| `MossBridge` | direct | Heard the beacon inside radio range |
| `TideNode` | direct | Linked on the map |
| `CedarRelay` | multi-hop | Needed a relay to carry the chat |

`Need a hop. Meet at the ridge.` left CedarFox-42, hopped, and came back `delivered` with `2 hops`.

The radio log on the mesh screen prints TX, RX, RELAY, and ACK as packets move.

## Send a packet

Open a peer from **Nearby & reachable**. Direct peers show `direct`. Farther peers show `multi-hop`.

The bubble keeps hop count and delivery status:

```text
Need a hop. Meet at the ridge.
01:26 PM · 2 hops · delivered
```

Each chat packet carries a TTL and a hop list. A node that is the destination stores the message and sends an ACK. Any other node rebroadcasts once, then drops loops and expired packets.

## Move across the field

Tap the map to reposition yourself. Links redraw for the nodes still inside radio range (`38` units). Relays wander, so a direct neighbor can become a multi-hop path while you watch.

Callsign identity is stored locally. **Leave mesh / change callsign** clears it and returns to the welcome screen.

## What the mesh tracks

| Packet | Role |
| --- | --- |
| `beacon` | Advertises callsign and position so the mesh can discover nodes |
| `chat` | Carries the message body, TTL, and hop list |
| `ack` | Confirms delivery and hops back to the sender |

| Status | What it means |
| --- | --- |
| `queued` | The local node accepted the send |
| `sent` | The packet is on the air |
| `delivered` | An ACK came back |
| `dropped` | TTL ran out before delivery |

| Piece | Role |
| --- | --- |
| `src/mesh/radio.ts` | Air interface (in-process bus + `BroadcastChannel` on web) |
| `src/mesh/node.ts` | Beacon, range gate, chat, TTL, hop list, relay, ACK |
| `src/mesh/simulator.ts` | Three roaming relay bots for a single-device demo |
| `src/mesh/MeshProvider.tsx` | React state and AsyncStorage identity |
| `src/app/*` | Expo Router screens |

Radio range lives in `src/mesh/range.ts`. Chat TTL starts at `6`.

## Mesh a second tab

The web demo uses `BroadcastChannel`, so two browser tabs form a real mesh:

1. Keep the first tab on the mesh as CedarFox-42
2. Open [http://127.0.0.1:43123](http://127.0.0.1:43123) in a second tab
3. Join with another callsign
4. Message across tabs and watch hop count

Simulated relays keep forwarding in each tab. A human peer shows up as a reachable node once beacons cross.

## Why it exists

Field chat fails when the tower is gone and the destination is out of earshot. Relay gives you a small loop for that problem:

1. Beacon and discover nearby nodes
2. Store-and-forward chat when the destination is out of range
3. ACK back along the hop list

`src/mesh/radio.ts` is the swap point. The same `MeshNode` API can sit on BLE or Wi-Fi Direct later. The chat UI stays on packets, hops, and ACKs.

## Roadmap

- BLE or Wi-Fi Direct radio adapter
- Persist chat history across launches
- Directed unicast on a real air interface

## License

MIT
