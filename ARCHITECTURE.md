# Krikbuzz Live architecture

```mermaid
flowchart LR
  Browser[Mobile web client] <-->|HTTP API and WebSocket| Node[Single Node service]
  Sim[2.5 second ball simulator] --> Node
  Node --> Store[(Persistent JSON file)]
  Node -. optional async commentary and chat moderation .-> Groq[Groq API]
```

## Data model

- `users`: id, email, display name, role, scrypt salt and password hash.
- `balls`: global monotonic sequence, innings, over, legal ball number, bat and total runs, extra, wicket, batter, bowler, timestamp, commentary.
- `predictions`: user, innings, over, chosen bucket, points and scoring status.
- `chat`: message id, display name, text and timestamp.

## Delivery and reconnect

The simulator appends each delivery before broadcasting. A client reconnects with its most recently received `seq`; the server replays stored deliveries with a greater sequence in ascending order. A single Node process owns both the sequence and WebSocket hub, so local ordering is consistent. At higher fan counts, keep sequence allocation and storage in Postgres and fan-out through Redis pub/sub across horizontally scaled WebSocket processes.

## Trade-offs

The single-process JSON store keeps this demo simple to deploy and inspect. It is appropriate for a single persistent host instance, not multi-instance writes or high availability. File writes are debounced. For production, use transactional Postgres storage, a durable event log/outbox, Redis fan-out, structured logs, provider-backed moderation, and load tests. Vercel serverless functions are not a fit for the current persistent WebSocket process.

## AI use

Without `GROQ_API_KEY`, commentary is a deterministic line generated from the delivery record and chat uses a local blocklist fallback. With the key, commentary is refined asynchronously from delivery fields only and chat messages are sent to Groq for moderation (with timeout and local fallback). Ask the match currently answers supported questions through deterministic aggregation of stored delivery data; unsupported questions receive a limited-scope answer.
