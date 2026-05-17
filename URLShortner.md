# How URL Shorteners Actually Work

You've used bit.ly. You've used tinyurl. You probably never thought about what happens when you click one of those links.

Turns out, the whole thing is way simpler than you'd expect — and also way harder once you try to scale it. This is the exact system asked in Google, Meta, and Amazon system design interviews, so it's worth actually understanding.

## The problem

You have a URL like this:

```
https://www.example.com/products/electronics/smartphones/iphone-15-pro-max?color=blue&storage=256gb&ref=homepage_banner_summer_sale_2024
```

142 characters. Ugly. Doesn't fit in a tweet. Looks suspicious.

You want this instead:

```
https://kr.co/x7Kq9
```

22 characters. Clean. Clickable.

That's it. That's the whole product.

## What the system needs to do

Just two things:

1. **Shorten** — take a long URL, give back a short one
2. **Redirect** — when someone visits the short one, send them to the long one

Sounds trivial. The interesting part is that people click shortened links roughly 100 times more often than they create them. So the read path matters way more than the write path. This single fact shapes every decision in the design.

## The architecture

```
Client
   ↓
Load Balancer
   ↓
API Server  ←→  ID Counter (Snowflake)
   ↓      ↓
Redis    PostgreSQL
```

Six components. Each does exactly one thing. Let me walk through what happens on a real request.

## Flow 1: Creating a short URL

Someone hits `POST /api/shorten` with a long URL in the body.

**Step 1 — Load balancer picks a server.** You can't run this on one machine. The load balancer (nginx, HAProxy, whatever) spreads traffic across N API servers. If one dies, the others keep going.

**Step 2 — Get a unique ID.** The API server asks the ID counter for a fresh number, like `847293`. Why a counter and not just a random string? Because two people could shorten URLs at the exact same millisecond, and you absolutely cannot give them the same code. A counter guarantees uniqueness.

In production this is usually a **Snowflake ID** — a 64-bit number packed with `[timestamp][machine_id][sequence]`. Twitter invented it. Every server can generate IDs independently without talking to anyone else. No coordination, no collisions.

**Step 3 — Convert the number to a short code.** This is the trick. You take `847293` and encode it in base62 (`0-9` + `a-z` + `A-Z`):

```
847293 → "x7Kq9"
```

Why base62? Math:
- 6 characters gives you 62^6 = 56 billion unique URLs
- 7 characters gives you 62^7 = 3.5 trillion unique URLs

bit.ly has been running for over a decade and they're still using short codes. Now you know why.

**Step 4 — Save it to PostgreSQL.**

```sql
INSERT INTO urls (code, long_url, created_at, user_id)
VALUES ('x7Kq9', 'https://example.com/...', NOW(), 42);
```

This is the source of truth. Durable, permanent, survives restarts.

**Step 5 — Also save it to Redis.**

```
SET x7Kq9 "https://example.com/..." EX 86400
```

Same data, different store. Postgres takes 10-50ms to read. Redis takes less than 1ms. We're optimizing for the next step.

**Step 6 — Return the short URL.** Done. Total time around 20ms.

## Flow 2: The redirect (this is the hot path)

Someone clicks `https://kr.co/x7Kq9`.

**Step 1 — Request hits the API server** (via load balancer, same as before).

**Step 2 — Check Redis first.**

```
GET x7Kq9
```

Two things can happen:

**Cache hit (95% of the time).** Redis returns the long URL instantly. Total response time: under 1ms. This is why the system feels fast.

**Cache miss (rare — old or unpopular URL).** Redis returns nothing. Fall back to Postgres:

```sql
SELECT long_url FROM urls WHERE code = 'x7Kq9';
```

Got it. Now write it back to Redis so the next click is fast. Total response time: 20-50ms, but only the first time.

**Step 3 — Return a 301 redirect.**

```
HTTP/1.1 301 Moved Permanently
Location: https://example.com/very/long/path
```

The browser follows the Location header automatically. User doesn't see any intermediate page.

Quick note on 301 vs 302: use 301 if the mapping never changes (browsers cache it, your servers get fewer hits). Use 302 if you want to track every single click for analytics. Most shorteners use 302 for this reason.

## Why each component exists

| Component | What breaks without it |
|-----------|------------------------|
| Load Balancer | Single server = single point of failure |
| API Server | Nowhere to run the encode/decode logic |
| ID Counter | Two users get the same code, collision |
| Redis | Every click hits the database, dies under load |
| PostgreSQL | Lose all your data on restart |

The whole design exists because of one number: 95% of reads never touch the database. Redis absorbs the storm.

## Real numbers from bit.ly

Just to put scale in perspective:

- ~500 million redirects per day
- ~5,800 requests per second on average (way more at peak)
- ~58 new URLs created per second
- ~95% cache hit ratio
- Average redirect latency: under 5ms
- Storage for 10 billion URLs: roughly 500GB

A single Redis instance can handle this. The complexity isn't in the core logic, it's in what happens when you 10x the traffic.

## What breaks at 1 billion requests a day

This is where interviewers actually want to see you think.

**The counter becomes a bottleneck.** Every API server is waiting in line for the next ID. Fix: switch to Snowflake, each server generates IDs locally using timestamp + machine ID + sequence. No coordination needed.

**Single Postgres can't handle the writes.** Fix: shard the database. Split by the first character of the code, `a*` goes to DB1, `b*` to DB2, and so on. Now 26 databases share the load.

**Users in Tokyo see 200ms latency** because your servers are in us-east-1. Fix: deploy Redis caches in every region. Tokyo user hits Tokyo cache, sub-5ms response.

**Click analytics overwhelm the database.** If every redirect synchronously writes a row to track the click, Postgres dies. Fix: push click events to Kafka instead. A separate analytics service consumes the stream and aggregates later. The redirect itself stays fast.

## Why this is the most asked interview question

A URL shortener looks like a toy problem but it touches every fundamental:

- Load balancing
- Caching strategy (cache-aside pattern)
- Choosing the right database
- Sharding
- Distributed unique ID generation
- Read/write optimization
- HTTP semantics
- Async processing with message queues

You can spend 30 minutes on it in an interview and never run out of follow-ups. That's why it shows up so often.

## What to dig into next

If you want to go deeper, the most interesting rabbit holes are:

- **Custom short URLs** (`bit.ly/my-link`) — how do you handle collisions when users pick their own codes?
- **Cache-aside vs write-through** — when do you write to cache, and what happens on failure?
- **Snowflake ID structure** — the bit layout matters more than you'd think
- **Database sharding strategies** — range vs hash vs consistent hashing, each with tradeoffs

I'll cover these in upcoming shorts. Star the repo if you want to catch them.
