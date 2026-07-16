# GoonMax Live v2

Free, **no-login**, **straight-only** adult goon platform:

- Global lobby (Socket.io)
- P2P cam / mic (PeerJS WebRTC)
- MediaPipe **hand tracking** stroke counter (+ optical fallback)
- Live competition leaderboard (strokes · edge time · SPM)
- NSFW room themes
- Chat · privileges · invite codes

18+ only.

---

## Quick start (local)

```bash
cd goonmax-live
npm install
npm start
```

Open **http://localhost:8080**

> Cam/mic need `localhost` or HTTPS.

### Two-device test

1. Host: Create Room → copy code (e.g. `GM4K2P`)
2. Guest: same site URL → paste code → Join
3. Allow camera; show hand motion; watch leaderboard

---

## Architecture

| Layer | Tech | Role |
|--------|------|------|
| Lobby / presence / chat / stats | Express + Socket.io | Worldwide room list |
| Cam + mic | PeerJS (WebRTC) | Peer-to-peer A/V |
| Stroke sensor | MediaPipe Hand Landmarker | Counts rhythmic hand motion |
| Fallback sensor | Frame differencing | If Hands model fails |

```
public/          static frontend
  css/styles.css themes + UI
  js/app.js      UI controller
  js/motion.js   hand / optical sensor
  js/network.js  socket + peer mesh
server/index.js  lobby API + sockets
```

---

## NSFW themes

| ID | Vibe |
|----|------|
| `neon-sin` | Hot pink / electric (default) |
| `pink-goon` | Candy sticky |
| `blackout` | Pitch-dark edge |
| `motel-red` | Cheap red-light room |
| `locker` | Sweaty teal / gold |
| `chrome-edge` | Cold metal blue |

Pick on landing or when creating a room.

---

## Deploy free (Render)

Static hosts (Netlify / Cloudflare Pages) **cannot** run the Socket.io lobby. Use a Node host:

### Render.com (recommended free tier)

1. Push this folder to a GitHub repo  
2. [Render](https://render.com) → **New Web Service** → connect repo  
3. **Build:** `npm install`  
4. **Start:** `npm start`  
5. Plan: **Free**  
6. After deploy, open `https://YOUR-APP.onrender.com`

Or use the included `render.yaml` Blueprint.

### Railway / Fly.io

Same: Node 18+, `npm start`, expose `PORT`.

### Note on free tiers

Render free services **sleep** after idle. First load may take ~30s. PeerJS public cloud is used for WebRTC signaling; for production scale, host your own PeerServer later.

---

## API

- `GET /api/health` — server status  
- `GET /api/lobby` — public rooms + online count  
- Socket.io events: `room:create`, `room:join`, `room:chat`, `room:stats`, `lobby:update`, …

---

## Privacy & rules

- No accounts, no payments  
- Streams are peer-to-peer (not stored by this server)  
- Lobby only stores ephemeral room metadata in memory  
- Straight-focused, consensual, 18+

---

## License

Personal / experimental use. You own the deploy.
