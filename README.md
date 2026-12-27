# Krikbuzz Live

A mobile first live cricket match centre with an always running demo innings. One Node process serves the client, HTTP API, simulator and WebSocket feed.

## Run

```sh
npm install
npm start
```

Open `http://localhost:3000`. The simulator starts on boot and emits a delivery every 2.5 seconds. It stores its sequence and match history in `data.json` (ignored by git). Set `PORT`, `DATA_FILE` and `JWT_SECRET` for deployment. Set `ADMIN_EMAIL` before the first signup to provision that email as an admin. Optional `GROQ_API_KEY` enables asynchronous LLM commentary; `GROQ_MODEL` selects the model. Use a host with a persistent writable disk; ephemeral serverless filesystems will reset match history. Keep one app instance unless a shared event bus and shared database are added.

## API contract

- `GET /api/health`
- `POST /api/auth/signup` with `{email,password,name}` and `POST /api/auth/login` with `{email,password}`. Both return `{token,user}`. Passwords use scrypt and the bearer token is a signed, expiring HMAC token.
- `GET /api/matches`
- `GET /api/matches/demo/balls?since=0` returns stored deliveries with `seq > since`.
- `ws://host/ws?matchId=demo&since=0` replays all later `type: ball` events in order and then sends live balls.
- `POST /api/matches/demo/predictions` with `{innings,over,bucket}`; buckets are `0-5`, `6-10`, `11+`.
- `GET /api/matches/demo/leaderboard`
- `GET /api/matches/demo/chat`, `POST /api/matches/demo/chat` with `{text}`.
- `POST /api/matches/demo/ask` with `{question}`.
- `POST /api/matches/demo/simulate` requires a bearer token for a user whose role is `admin`.

## Walkthrough notes

The client keeps its last sequence number. On reconnect, the server sends persisted deliveries after that sequence in ascending order; subsequent live deliveries continue from the same global sequence. In a multi process deployment, move durable match state to Postgres and publish events through Redis. The current single process design is intended for a small demo deployment and does not claim 100k fan capacity.

Score is recomputed from stored ball data. Extras add runs but do not increment the legal ball count. Predictions are unique per fan and over and lock when that over starts; the score is awarded at the end of the over (10 exact, 3 adjacent). Chat uses a 5 per 10 second per user limit and a basic abusive language block. Ask the match uses explicit question patterns and aggregates only stored deliveries; unsupported questions get a scope limited response instead of a guessed statistic.

The demo always emits a deterministic, ball-data-derived commentary line immediately. When `GROQ_API_KEY` is configured, a separate asynchronous Groq request can replace that line using only delivery facts; it never blocks the live delivery. Chat moderation uses Groq to classify messages when configured, with an 1.8 second timeout and a local abusive language blocklist fallback. Ask the match uses explicit question patterns and aggregates only stored deliveries; unsupported questions get a scope limited response instead of a guessed statistic.

## Important deployment settings

Use HTTPS (the WebSocket upgrades to WSS automatically), set a long random `JWT_SECRET`, configure your platform to keep the process alive, and attach persistent storage for `data.json`. Configure the host's health check at `/api/health`.
