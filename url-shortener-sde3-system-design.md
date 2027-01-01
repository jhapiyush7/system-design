# URL Shortener (TinyURL): SDE-3 System Design, Told as a Story

> Generated from `06-full-systems/prompt.md`. Depth: SDE-3 / Senior. Interview length: 45–60 min. Target companies: open.

### How to read this

Picture a whiteboard. We are going to design a URL shortener together, starting from nothing. We begin with why short links exist at all, ask the questions an interviewer expects, work out how big the system is, and then build it up one version at a time. Each chapter opens with a concrete problem, tries the obvious idea, shows where it breaks, and then fixes it. By Chapter 17 you will have the whole picture, and Chapters 18–21 turn it into interview practice.

You will meet a few characters along the way. Priya is a marketer. She shortens `https://shop.example.com/collections/summer-2027/sale?utm_source=twitter&utm_campaign=launch...` into `https://short.example/aB3xK9q` and posts it. It goes viral. We will follow her link through creation, a traffic storm, analytics and even a takedown. Clickers, abusers and the Trust & Safety team show up when we need them.

Read the chapters in order the first time. Later, use the table of contents to jump to a topic, and use Chapters 19–21 as drills.

### Related notes

These notes overlap with this one. Here we cover the overlap only briefly; follow the links for the detail.

- [URL shortener case study (ByteByteGo + senior depth)](../02-system-design/case-studies/05-url-shortener.md): 301 vs 302 basics, hash+collision vs base62 table, the book's flows.
- [Unique ID generator](../02-system-design/case-studies/04-unique-id-generator.md): Snowflake bit layout, clock rollback, sequence exhaustion, machine-id assignment.
- [Consistent hashing](../02-system-design/case-studies/02-consistent-hashing.md): ring, virtual nodes, rebalancing math.
- Earlier own design + background: [url-shortener-sde3/design.md](../02-system-design/url-shortener-sde3/design.md), [md5-and-code-length.md](../02-system-design/url-shortener-sde3/md5-and-code-length.md) (MD5, base62, birthday bound from first principles).

### Labels used throughout

Some sentences end with a small label in brackets. The label tells you how much to trust the sentence and where it came from.

| Label | Meaning |
|---|---|
| **[Fact]** | Documented behavior of a technology. Linked in References where possible. |
| **[Assumption]** | A number or premise chosen for this exercise. Change it and the math changes. |
| **[Choice]** | A design decision. Alternatives are listed with it. |
| **[Inferred]** | My reasoning, not taken from a source. Defensible, but verify before stating as fact. |

Vendor prices and limits change. Anything with a dollar figure or a hard limit is flagged "verify". Throughput figures for specific products (for example, "Redis does X ops/s per node") depend on the implementation and the hardware. Treat them as order-of-magnitude planning numbers and load-test before relying on them.

### Table of contents

- [Chapter 1: Why short links exist](#chapter-1-why-short-links-exist)
- [Chapter 2: Asking the right questions](#chapter-2-asking-the-right-questions)
- [Chapter 3: How big is this thing?](#chapter-3-how-big-is-this-thing)
- [Chapter 4: The contract: APIs](#chapter-4-the-contract-apis)
- [Chapter 5: Version 1: one server, one database](#chapter-5-version-1-one-server-one-database)
- [Chapter 6: The heart of the problem: making short codes](#chapter-6-the-heart-of-the-problem-making-short-codes)
- [Chapter 7: Custom aliases and duplicate URLs](#chapter-7-custom-aliases-and-duplicate-urls)
- [Chapter 8: The redirect itself: 301 or 302?](#chapter-8-the-redirect-itself-301-or-302)
- [Chapter 9: Making redirects fast: caching layers](#chapter-9-making-redirects-fast-caching-layers)
- [Chapter 10: Outgrowing one database](#chapter-10-outgrowing-one-database)
- [Chapter 11: Counting clicks without slowing anyone down](#chapter-11-counting-clicks-without-slowing-anyone-down)
- [Chapter 12: Links that die: expiry, deletion, takedown](#chapter-12-links-that-die-expiry-deletion-takedown)
- [Chapter 13: Bad actors](#chapter-13-bad-actors)
- [Chapter 14: When things break](#chapter-14-when-things-break)
- [Chapter 15: Going global](#chapter-15-going-global)
- [Chapter 16: Running it in production](#chapter-16-running-it-in-production)
- [Chapter 17: The whole picture](#chapter-17-the-whole-picture)
- [Chapter 18: Telling this story in a 45-minute interview](#chapter-18-telling-this-story-in-a-45-minute-interview)
- [Chapter 19: Follow-up questions](#chapter-19-follow-up-questions)
- [Chapter 20: The grilling round](#chapter-20-the-grilling-round)
- [Chapter 21: Self-check: what to study and what to be able to answer](#chapter-21-self-check-what-to-study-and-what-to-be-able-to-answer)
- [Appendix A: Code you should be able to explain](#appendix-a-code-you-should-be-able-to-explain)
- [References](#references)
- [Q&A log](#qa-log)

---

## Chapter 1: Why short links exist

Priya has a problem. Her summer sale page lives at `https://shop.example.com/collections/summer-2027/sale?utm_source=twitter&utm_campaign=launch...`, and she wants to put it in a tweet, an SMS blast, a printed flyer and a QR code. In the tweet it eats most of the character limit. In the SMS it wraps onto three lines. On the flyer nobody will type it. She needs something short.

### What a URL shortener does

A URL shortener maps a short, opaque code to a long URL. When someone opens `https://short.example/aB3xK9q`, the service looks up `aB3xK9q` and answers `GET /{code}` with an HTTP redirect that sends the browser to the long URL. That is the whole product at its core: a lookup table and a redirect.

Why does anyone want this? There are three reasons, and each one shapes the design later.

- **Long URLs break in many places.** They break in SMS, in print, in QR codes, in tweets with character limits, and in email clients that wrap long lines.
- **Marketing wants branded links and numbers.** People like Priya want memorable links such as `short.example/summer-sale`, and they want click analytics per link.
- **Indirection lets the owner change their mind.** Because the short link points at our service, the owner can later change or kill the destination without reprinting the link. This only works if we design for it. Chapter 8 shows how the choice between a 301 and a 302 redirect decides whether this is still possible.

### Who touches the system

Before drawing boxes, let's list who uses this thing. The list matters because the different actors pull the design in different directions. The clicker side is about 100 times bigger than the creator side, and some actors are hostile.

- **Anonymous creator.** Shortens a URL on the website. We give them tight rate limits and a CAPTCHA.
- **Registered user.** Creates, lists and disables links, uses custom aliases, and sees click stats. Priya is one of these.
- **API client or tenant.** Does bulk creation through an API key. Think marketing tools and SMS platforms.
- **Clicker.** Any browser, app or bot following the short link. This is the 100x side of the traffic.
- **Link-preview bots and crawlers.** Slack and Twitter unfurlers, search crawlers. They inflate click counts.
- **Trust & Safety or moderator.** Reviews reports, blocks links, and handles legal takedowns.
- **Abuser.** Launders phishing and malware links, scans the keyspace, and creates spam.

Here is the same list in one place.

| Actor | Interaction |
|---|---|
| Anonymous creator | Shortens a URL on the website; tight rate limits, CAPTCHA |
| Registered user | Creates, lists, disables links; custom aliases; sees click stats |
| API client / tenant | Bulk creation via API key (marketing tools, SMS platforms) |
| Clicker | Any browser, app, or bot following the short link (the 100x side) |
| Link-preview bots / crawlers | Slack/Twitter unfurlers, search crawlers; inflate clicks |
| Trust & Safety / moderator | Reviews reports, blocks links, handles legal takedowns |
| Abuser | Phishing/malware laundering, scanning the keyspace, spam creation |

> **Interviewer might ask:** "Why list the abuser as an actor?" Because a free redirect service is a perfect tool for hiding phishing links, and that shapes validation, rate limits and takedown. Chapter 13 covers it.

### Where we are now

- We know the product: a code-to-URL lookup plus an HTTP redirect.
- We know why it exists: short links survive SMS, print and tweets, carry branding and analytics, and let the owner change or kill the destination later.
- We know the cast, including the clickers who dominate traffic and the abusers who will try to misuse us.

Knowing what the product does is not enough to design it. Next we have to pin down exactly what we are building, and the questions we ask the interviewer will decide most of the architecture.

---

## Chapter 2: Asking the right questions

The interviewer says, "Design TinyURL," and stops talking. The tempting move is to start drawing a load balancer. Don't. Two minutes of questions now decide whether we need a CDN, whether codes can be sequential, and whether caching is even allowed. A senior candidate spends those minutes on purpose and writes the answers down where everyone can see them.

### What the product must do

Let's start with features, ranked by priority. The obvious ones are creating a link and following it. Everything else is a "should", "could" or "won't", and saying so out loud keeps the scope honest.

- **F1 (Must):** create a short link for a long URL (http or https), at most 2 KB long.
- **F2 (Must):** redirect `GET /{code}` to the long URL.
- **F3 (Should):** optional custom alias such as `/summer-sale`, for registered users.
- **F4 (Should):** optional expiry at an absolute time.
- **F5 (Should):** the owner can disable or delete a link.
- **F6 (Should):** click analytics: total, per day, referrer, country.
- **F7 (Should):** list my links, paginated.
- **F8 (Could):** edit the destination of an existing link. This is out of scope for V1, because it changes how caching works. We come back to why at the end of this chapter.
- **F9 (Won't, this round):** QR codes, link-in-bio pages, A/B destinations.

| # | Requirement | Priority |
|---|---|---|
| F1 | Create a short link for a long URL (http/https), ≤ 2 KB | Must |
| F2 | Redirect `GET /{code}` to the long URL | Must |
| F3 | Optional custom alias (`/summer-sale`) for registered users | Should |
| F4 | Optional expiry (absolute time) | Should |
| F5 | Owner can disable/delete a link | Should |
| F6 | Click analytics: total, per day, referrer, country | Should |
| F7 | List my links (paginated) | Should |
| F8 | Edit destination of an existing link | Could (out of scope for V1; changes caching, see the end of this chapter) |
| F9 | QR codes, link-in-bio pages, A/B destinations | Won't (this round) |

### How well it must do it

Features say what. Non-functional requirements say how well, and for a URL shortener they matter more than the features. Think about Priya's flyer. Ten thousand copies are printed with `short.example/aB3xK9q` on them. If our redirect is down, her campaign is broken and there is nothing she can do. That is why redirect availability gets a stricter target than creation.

All targets below are [Assumption].

- **Redirect availability: 99.99 % monthly**, which is about 4.3 minutes of downtime a month. Links are printed and embedded everywhere, so a dead redirect breaks someone else's product.
- **Create availability: 99.9 %.** Users can retry, so writes are allowed to degrade first.
- **Redirect latency: p99 under 50 ms server-side, under 20 ms on a CDN hit.** The redirect is an extra hop before the real page even starts loading.
- **Create latency: p99 under 300 ms**, because it is interactive.
- **Durability: an acknowledged mapping is never lost.** A lost mapping means a permanently broken printed link.
- **Consistency:** the mapping is immutable once created. The creator gets read-your-writes. Revocation is visible everywhere within a bounded window of 60 s or less. Takedowns and expiry are promises we make, so they need a bound.
- **Uniqueness: one code maps to exactly one target, forever.** `abc → bank.com` must never become `abc → phish.com`.
- **Non-enumerability:** nobody can walk the keyspace to discover other people's links. Unlisted links often carry private documents.
- **Cost:** cents per million redirects at the origin. This target is inferred; it reflects free-tier economics.

Here is the whole list as a summary.

| NFR | Target [Assumption] | Why it matters |
|---|---|---|
| Redirect availability | 99.99 % monthly (~4.3 min/month downtime) | Links are printed and embedded everywhere; a dead redirect breaks someone else's product |
| Create availability | 99.9 % | Users can retry; writes may degrade first |
| Redirect latency | p99 < 50 ms server-side; < 20 ms on CDN hit | Redirect is an extra hop before the real page loads |
| Create latency | p99 < 300 ms | Interactive |
| Durability | An acknowledged mapping is never lost | A lost mapping = a permanently broken printed link |
| Consistency | Mapping is immutable once created. Creator gets read-your-writes. Revocation visible everywhere within a bounded window (≤ 60 s) | Takedowns and expiry are promises |
| Uniqueness | One code → exactly one target, forever | `abc → bank.com` must never become `abc → phish.com` |
| Non-enumerability | Cannot walk the keyspace to discover others' links | Unlisted links often carry private docs |
| Cost | Cents per million redirects at the origin (inferred target) | Free tier economics |

> **Interviewer might ask:** "Why is create allowed to be less available than redirect?" A creator who sees an error can retry in a minute. A clicker holding a printed flyer cannot. We protect the side that has no recovery path.

### What we are explicitly not building

Saying what is out of scope is as useful as saying what is in. It stops the interviewer from wondering whether you forgot something.

- **Editing destinations [Choice].** Links are write-once. Editing would turn every cache into an invalidation problem. The end of this chapter explains the consequence, and Grilling Q14 in Chapter 20 drills it.
- **Real-time dashboards** beyond minute-level aggregates.
- **User management, billing and SSO.** We assume an auth service exists.
- **Link previews or unfurling that we generate ourselves.** We only mention these when we talk about SSRF.

### What we assume

Numbers have to come from somewhere, so we state them as assumptions the interviewer can change.

- **100 M new links a day, and a read:write ratio of 100:1.** ByteByteGo uses 10:1. We pick 100:1 because it is a more conservative read load [Assumption].
- **The average long URL is about 100–200 bytes**, with a hard cap of 2 KB.
- **Retention:** links live 10 years by default unless they expire or are deleted.
- **Popularity is Zipf-like.** A small fraction of links take most of the clicks, and most clicks happen within days of creation [Inferred]. Priya's link is the kind that sits at the very top of that curve for a few days.

### The constraints we work within

A few constraints come from the problem itself rather than from the interviewer.

- **Code length:** aim for 7 characters, short enough for SMS and print.
- **Characters:** codes must be URL-safe without percent-encoding, so we use `[0-9A-Za-z]` (Base62). The characters `-` and `_` are allowed in custom aliases only.
- **Destination URLs are untrusted input.** Anyone can submit anything.
- **Clicks come from the whole world.** Latency is dominated by distance unless we serve at the edge.

### The questions to ask out loud

Now the clarifying questions. Each one matters because the answer moves a real piece of the architecture. Notice that every question in the table comes with the part of the design it changes. That pairing is what makes the question sound senior instead of like a checklist.

For example, "Must codes be unguessable?" If the answer is no, a plain counter is fine. If the answer is yes, we need a permutation or randomness and slightly longer codes. Or "Can the destination be edited?" If no, we can cache aggressively. If yes, we are forced into short TTLs and purges.

| Question | Why it changes the design |
|---|---|
| Expected creates/day and read ratio? | Drives sharding, cache size, CDN need |
| Must codes be unguessable? | Sequential IDs are fine for public-only links; unguessable needs permutation or randomness and longer codes |
| Same long URL → same short code? | Dedup needs an index on `hash(longUrl)`; per-user analytics/expiry usually want distinct codes |
| Can the destination be edited? | Write-once lets us cache aggressively; mutable forces short TTLs + purge |
| Custom aliases? | Adds a namespace collision problem, especially multi-region |
| Analytics granularity and freshness? | 302 vs 301, streaming pipeline, OLAP store |
| Expiry precision? | Read-time check vs lazy TTL deletion |
| Global users? Data residency? | Multi-region, edge redirects |
| Takedown SLA (legal)? | Max cache TTL, purge API |

### Which requirements actually shape the architecture

Most requirements are nice to have. A handful of them decide the shape of the whole system, and a good way to prove you understand them is to say what would change if they were different. Let's walk through them.

- **100:1 read-heavy, tiny records.** This gives us a multi-layer cache and a CDN, with the database sized only for cache misses. If the ratio were 1:1 (for example, one-time links), caching would be useless and the database write path would dominate.
- **Write-once mapping.** This allows long cache TTLs, and replica lag becomes harmless: the worst case is a brief 404. If links were editable, we would need versioned values, a purge on every edit, and TTLs of a few seconds at most.
- **Click analytics.** This pushes us to a 302 (or a short-TTL 301) and an async event pipeline. With no analytics and no need for revocation, we would use a 301 with a long max-age and the CDN would do almost everything.
- **Non-enumerable codes.** This needs a permuted counter or random codes. If all links were public, a plain counter plus Base62 would be acceptable.
- **7-character codes.** That is a 3.52 T keyspace, and we must check how full it gets over 10 years. 6 characters (56.8 B codes) would fill in about 1.5 years at 100 M a day, which is infeasible. Chapter 3 works this out.
- **Revocation within 60 s.** Cache TTLs at the edge must be 60 s or less, and we need a purge path. A legal SLA of 5 s would mean no edge caching of redirects at all, or event-driven purges everywhere.
- **Global, 99.99 %.** This means multi-region active-active reads. If users were in a single country, one region with multiple AZs would do.

Here is the same reasoning in one table.

| Requirement | Architectural consequence | If it changed… |
|---|---|---|
| 100:1 read-heavy, tiny records | Multi-layer cache + CDN; DB sized for misses only | 1:1 (e.g. one-time links) → caching useless, DB write path dominates |
| Write-once mapping | Long cache TTLs; replica lag is harmless (worst case brief 404) | Editable → versioned values, purge on edit, TTL ≤ seconds |
| Click analytics needed | 302 (or short-TTL 301); async event pipeline | No analytics, no revocation → 301 with long max-age, CDN does almost everything |
| Non-enumerable codes | Permuted counter or random codes | Public-only → plain counter + Base62 is acceptable |
| 7-char codes | 3.52 T keyspace; must check fill over 10 years | 6 chars (56.8 B) would fill in ~1.5 years at 100 M/day → infeasible |
| Revocation within 60 s | Cache TTLs ≤ 60 s at the edge; purge path | Legal SLA of 5 s → no edge caching of redirects, or event-driven purge everywhere |
| Global, 99.99 % | Multi-region active-active reads | Single country → one region, multi-AZ |

> **Interviewer might ask:** "What if I tell you links must be editable?" Then the mapping is no longer immutable, so every cache layer needs either very short TTLs or a purge on each edit, and we version the cached value. See Grilling Q14 in Chapter 20.

### Where we are now

- We have a ranked feature list, with editing destinations deliberately left out.
- We have targets: 99.99 % redirect availability, p99 under 50 ms, revocation within 60 s, codes that are unique forever and not enumerable.
- We know which requirements drive the architecture and what would change if they moved.

We said "100 M links a day" and "100:1" almost casually. Next we turn those two numbers into requests per second, terabytes and cache sizes, and find out which of them really force our hand.

---

## Chapter 3: How big is this thing?

We step up to the whiteboard with two numbers: 100 M new links a day and 100 reads for every write. That's all we have. In the next ten minutes we will turn them into requests per second, storage, bandwidth, cache size and machine counts. The exact values matter less than the method, and at the end we will circle the few numbers that actually change the design.

All numbers in this chapter are [Assumption] unless marked otherwise. One rule of thumb makes the arithmetic easy: a day has 86,400 seconds, which is roughly 10^5.

### Traffic: writes first

Start with creates. 100 M links a day divided by 86,400 seconds is about **1,160 writes a second** on average. Traffic is never flat, so we assume peaks run at 3 times the average: 1,160 × 3 is about **3,500 writes a second at peak**. There is also a nastier case. A bulk API tenant (an SMS platform shortening a whole campaign) can push 10 times the average for a few minutes, which is 1,160 × 10, about 11,600 writes a second.

### Traffic: reads

Now the redirects. With a 100:1 ratio, 100 M creates a day means 100 M × 100 = 10 B redirects a day. Divide by 86,400 and we get about **116,000 reads a second** on average. With the same 3× peak factor, that is about **350,000 reads a second at peak**.

What about users? We might have around 50 M creators and API keys a month, and around 1 B distinct clickers a month. Clickers are mostly anonymous, so we never need to track them as accounts. User counts are not what drives this design. QPS is.

Here is the whole traffic calculation in one table.

| Item | Assumption | Working | Result |
|---|---|---|---|
| New links/day | 100 M | — | 100 M/day |
| Average write QPS | — | 100 M / 86,400 | **≈ 1,160/s** |
| Peak write QPS | 3× average | 1,160 × 3 | **≈ 3,500/s** |
| Burst (bulk API tenant) | 10× average for minutes | 1,160 × 10 | ≈ 11,600/s |
| Read:write | 100:1 | — | — |
| Redirects/day | — | 100 M × 100 | 10 B/day |
| Average read QPS | — | 10 B / 86,400 | **≈ 116,000/s** |
| Peak read QPS | 3× average | 116k × 3 | **≈ 350,000/s** |
| DAU / MAU | ~50 M creators+API keys monthly, ~1 B distinct clickers/month | Clickers are mostly anonymous | Not design-driving; QPS is |

### Where the read load actually lands

350,000 reads a second sounds scary, but not all of it reaches the database. We will put caching layers in front (Chapter 9 builds them), so let's estimate how much each layer absorbs. These hit ratios are assumptions; in production you measure them.

- **CDN / edge: 60 % hit ratio.** Of 350k peak redirects, 60 % are answered at the edge, so 140k a second reach our origin.
- **L1 in-process cache plus L2 Redis: 95 % hit ratio on what reaches the origin.** 5 % of 140k is 7k, so 7k a second reach the database.
- **Database reads: about 7,000 a second at peak**, plus negative lookups from scanners trying random codes.

| Layer | Hit ratio assumed | Peak QPS reaching the layer |
|---|---|---|
| CDN / edge | 60 % of all redirects | 350k total → 140k reach origin |
| L1 in-process + L2 Redis | 95 % of origin requests | 140k → 7k reach the DB |
| DB reads | — | **≈ 7,000/s peak** (plus negative lookups from scanners) |

Why only 60 % at the CDN, when static assets often get much higher? Because our edge TTL is short (60 s, to keep revocation within the bound from Chapter 2) and the long tail of rarely clicked links is huge [Inferred]. And if we turn the CDN off, for example to count every single click at the origin, the origin must absorb all 350k a second.

> **Interviewer might ask:** "Where does the 60 % come from?" It is an assumption, deliberately low because of the 60 s edge TTL and the long tail. Say you would measure it and size the origin for the CDN-off case as a worst case.

### Storage for the link mappings

Next, how many bytes does one link take? Let's add up the fields of a row.

- `code`: 7 bytes.
- `long_url`: 150 bytes on average, capped at 2,048.
- `owner_id`: 16 bytes.
- `created_at` and `expire_at`: 16 bytes together.
- `status` and flags: 2 bytes.
- Store overhead (key metadata, row headers): about 100 bytes, depending on the implementation.

That adds up to roughly 291, which we round to **about 300 bytes per row**.

| Field | Bytes (approx.) |
|---|---|
| `code` | 7 |
| `long_url` | 150 average (cap 2,048) |
| `owner_id` | 16 |
| `created_at`, `expire_at` | 16 |
| `status`, flags | 2 |
| Store overhead (key metadata, row headers) | ~100 (implementation-dependent) |
| **Total per row** | **≈ 300 B** |

Now multiply by time. One day is 100 M rows × 300 B = 30 GB, or 90 GB with 3 replicas. One year is 365 days × 100 M = 36.5 B rows, about 11 TB raw and 33 TB replicated. Five years is 182.5 B rows, about 55 TB raw and 164 TB replicated. Ten years is 365 B rows, about 110 TB raw and 330 TB replicated.

| Horizon | Rows | Raw size | ×3 replicas |
|---|---|---|---|
| 1 day | 100 M | 30 GB | 90 GB |
| 1 year | 36.5 B | ≈ 11 TB | ≈ 33 TB |
| 5 years | 182.5 B | ≈ 55 TB | ≈ 164 TB |
| 10 years | 365 B | ≈ 110 TB | ≈ 330 TB |

There is one more index to count. "List my links" needs an owner index (`owner_id, created_at → code`) at about 50 bytes an entry. Over 10 years that is 365 B × 50 B ≈ 18 TB, or about 55 TB with 3 replicas. Only owned links need it; anonymous links skip it.

Look at what this tells us. At 5 years and beyond, the mapping table does not fit comfortably on one machine. **Storage, not QPS, is what forces sharding** [Inferred]. Hold on to that; it is the reason for Chapter 10.

### Keyspace fill: deciding the code length

How many characters do our codes need? Each Base62 character has 62 possible values, so n characters give 62^n codes. We fill the space at 100 M codes a day, which is 36.5 B a year.

- **6 characters:** 62^6 is 56.8 B codes. 56.8 B ÷ 36.5 B a year is about 1.6 years to fill. Over 10 years we would need 640 % of the space. Infeasible.
- **7 characters:** 62^7 is 3.52 T codes. 3.52 T ÷ 36.5 B is about 96 years to fill. After 10 years the space is only about 10.4 % full.
- **8 characters:** 62^8 is 218 T codes, which would take about 5,970 years to fill. After 10 years it is 0.17 % full.

| Code length | Codes (62^n) | Years to fill at 100 M/day | 10-year fill |
|---|---|---|---|
| 6 | 56.8 B | ≈ 1.6 | 640 % (infeasible) |
| **7** | **3.52 T** | **≈ 96** | **≈ 10.4 %** |
| 8 | 218 T | ≈ 5,970 | 0.17 % |

So **7 characters is the shortest length that lasts the 10-year horizon with headroom.** The fill level also matters for how we generate codes. With random codes at 10 % fill, each new insert has a 10 % chance of hitting an existing code and needing one retry. A counter or permutation scheme has zero collisions by construction. Chapter 6 picks between them.

> **Interviewer might ask:** "Why not just use 8 characters to be safe?" Every character makes the link longer in SMS and print, and 7 already lasts about 96 years at our rate. We would move to 8 only under the 10× scenario below.

### Analytics storage

Every redirect is also a click event that Priya will want to see in her stats. How big is that stream? A click event carries the code, a timestamp, an IP prefix, the country, the referrer, the user-agent family and a request id. That is about 200 bytes raw.

At 10 B clicks a day, 10 B × 200 B is about **2 TB of raw events a day**. A columnar store compresses this well; assume about 10× [Assumption], so 2 TB ÷ 10 is about 200 GB a day, or about 73 TB a year. We keep raw events for 90 days and then only daily aggregates, so the raw data settles at about 18 TB compressed (90 × 200 GB). The daily aggregates are small: 200 M active links × 50 B is about 10 GB a day.

| Item | Working | Result |
|---|---|---|
| Click event size | code, ts, IP prefix, country, referrer, UA family, request id | ≈ 200 B raw |
| Raw events/day | 10 B × 200 B | ≈ 2 TB/day |
| Columnar compressed (≈ 10× [Assumption]) | 2 TB / 10 | ≈ 200 GB/day ≈ 73 TB/year |
| Retention | raw 90 days, then daily aggregates only | raw ≈ 18 TB compressed steady state |
| Daily aggregates | 200 M active links × 50 B | ≈ 10 GB/day |

Compare that with the link table: 11 TB a year raw for links versus 73 TB a year compressed for clicks. **Analytics data outgrows the link table within a year**, so it belongs in a separate, cheaper store. Chapter 11 builds that pipeline.

### Network bandwidth

Let's check the pipes, mostly to confirm they are not a problem.

- **Create ingress:** 1,160 requests a second × about 1 KB each is about 1.2 MB/s on average, 3.5 MB/s at peak.
- **Redirect egress across all layers:** a redirect response is about 0.5 KB (status line, `Location` header, other headers). 116k a second × 0.5 KB is about 58 MB/s, which is about 0.46 Gbps (multiply bytes by 8). At peak that is about 1.4 Gbps.
- **Redirect egress at the origin:** only the 40 % that miss the CDN, so about 0.19 Gbps on average and 0.56 Gbps at peak.
- **Click events into the stream:** 116k a second × 200 B is about 23 MB/s. The stream replicates each message 3 times across brokers, so about 70 MB/s, and about 210 MB/s replicated at peak.

| Flow | Working | Avg | Peak (3×) |
|---|---|---|---|
| Create ingress | 1,160/s × ~1 KB request | ≈ 1.2 MB/s | ≈ 3.5 MB/s |
| Redirect egress (all layers) | 116k/s × ~0.5 KB (status line, `Location`, headers) | ≈ 58 MB/s ≈ 0.46 Gbps | ≈ 1.4 Gbps |
| Redirect egress at origin | 40 % of the above | ≈ 0.19 Gbps | ≈ 0.56 Gbps |
| Click events to the stream | 116k/s × 200 B | ≈ 23 MB/s (×3 broker replication ≈ 70 MB/s) | ≈ 210 MB/s replicated |

**Bandwidth is not a bottleneck.** Request count and tail latency are.

### Memory and cache sizing

How much RAM does the cache need? The hot set is the links clicked in the last 24 hours. Assume 200 M distinct links a day. A Redis entry is about 150 B of URL, 7 B of key, and about 100 B of per-key overhead (implementation-dependent), so call it about 300 B.

200 M × 300 B is about **60 GB**. With 2× headroom for growth and fragmentation, plan for about 120 GB. If each node has about 25 GB usable, that is **5–6 primaries, each with 1 replica**.

Does throughput change that count? We need about 140k ops a second at peak (everything that reaches the origin). A single Redis primary handles roughly 100k simple ops a second on typical hardware (**verify**, implementation-dependent), so 5–6 primaries have plenty of throughput. **Memory sets the node count, not throughput.**

The L1 in-process cache is tiny by comparison. The top ~100k links × 300 B is about 30 MB per instance. That layer exists to absorb hot keys like Priya's viral link, not to add capacity.

### Compute and database sizing

Now the machines. Each number is the load divided by what one unit can handle.

- **Redirect instances:** 140k a second at the origin peak ÷ about 5k requests a second per instance ([Assumption], load-test it) is 28. Add N+1 per AZ across 3 AZs, and we land at about **36–40 instances**.
- **Link Service instances:** 3.5k a second at peak (11.6k in a burst) ÷ about 1k a second per instance, since each create does validation and a threat check. That gives about **12–15 instances**.
- **Database reads:** 7k a second at peak plus scanner misses. Easy for any distributed KV store.
- **Database writes:** 3.5k a second at peak, 11.6k in a burst. Easy for a distributed KV store. One Postgres primary is near its comfort limit at the burst [Inferred].
- **Database disk (self-managed wide-column store):** 164 TB at 5 years ÷ about 2 TB per node (common guidance; verify) is about **80+ nodes**.

| Tier | Working | Result |
|---|---|---|
| Redirect instances | 140k/s origin peak ÷ ~5k rps/instance ([Assumption], load-test) | 28 + N+1 per AZ across 3 AZs ≈ **36–40** |
| Link Service instances | 3.5k/s peak (11.6k burst) ÷ ~1k/s/instance (validation + threat check) | ≈ 12–15 |
| DB reads | 7k/s peak + scanner misses | Easy for any distributed KV |
| DB writes | 3.5k/s peak, 11.6k burst | Easy for a distributed KV; one Postgres primary is near its comfort limit at the burst **[Inferred]** |
| DB disk (wide-column, self-managed) | 164 TB at 5 y ÷ ~2 TB per node (common guidance; verify) | ≈ 80+ nodes |

### Load on the ID-range coordinator

Chapter 6 will hand out codes in leased blocks of IDs, so let's check that the thing handing out blocks is not a bottleneck. Say each block holds 100,000 codes. The fleet creates 3.5k links a second at peak, so it needs 3,500 ÷ 100,000 ≈ **0.035 block leases a second**, which is one lease about every 29 seconds. Per instance, with 15 instances, each does about 230 creates a second, so one block lasts about 7 minutes.

The cost of blocks is waste. Every restart throws away the unused rest of a block. With 15 instances and 2 deploys a day, the worst case is 15 × 2 × 100k ≈ 3 M codes a day. Over 10 years that is about 11 B codes, roughly 0.3 % of the 7-character keyspace. That is acceptable [Inferred].

### What if the numbers are wrong?

An interviewer will often push: "What if traffic is 10 times bigger?" A senior answer names what breaks first and what we change. Let's go through the scenarios.

- **10× traffic** (1 B creates a day, 3.5 M redirects a second at peak). The keyspace breaks first: 7 characters reach about 100 % fill in 10 years. Redis grows to about 600 GB, and the origin sees 1.4 M a second if the CDN ratio holds. We move to 8 characters for new codes (old codes stay valid), add Redis shards, and the CDN becomes essential. Writes at 35k a second are still trivial for range leasing; we just use bigger blocks.
- **100× traffic** (10 B creates a day, 35 M redirects a second at peak). Writes average 115k a second, the 7-character space fills in under a year, and analytics hits 200 TB a day raw. We use 8 characters (about 60 years at this rate), per-region coordinators, and we sample click events (for example 1 in 10 for hot links) or pre-aggregate at the edge. Storage tiering becomes mandatory.
- **Reads dominate even more** (1000:1). Origin and Redis QPS break, not storage. We push more to the CDN (longer edge TTL for links that don't need analytics) and grow L1. The database is unchanged.
- **One tenant makes 50 % of creates.** That tenant's owner-index partition takes 50 M rows a day on one key, about 580 writes a second sustained, and quota fairness suffers. We add per-tenant rate limits, shard the owner index key as `owner_id#bucket(0..N)`, and give very large tenants dedicated capacity or a separate table.
- **One link goes viral** (500k requests a second on one code, like Priya's). One Redis shard and one database partition take all the misses. The CDN and L1 absorb it, with request coalescing and key replication (`code#i`). Chapter 9 covers this.

| Scenario | What breaks first | Change |
|---|---|---|
| **10× traffic** (1 B creates/day, 3.5 M redirects/s peak) | Keyspace: 7 chars hits ~100 % in 10 years. Redis ~600 GB. Origin 1.4 M/s if CDN ratio holds. | Move to 8 chars for new codes (old codes stay valid). More Redis shards. CDN essential. Writes at 35k/s still trivial for range leasing (bigger blocks). |
| **100× traffic** (10 B creates/day, 35 M redirects/s peak) | Writes 115k/s avg; 7-char space fills in < 1 year; analytics 200 TB/day raw | 8 chars (≈ 60 years at this rate). Per-region coordinators. Sample click events (e.g. 1 in 10 for hot links) or pre-aggregate at the edge. Storage tiering mandatory. |
| **Reads dominate further** (1000:1) | Origin and Redis QPS, not storage | Push more to CDN (longer edge TTL for links without analytics), larger L1. DB unchanged. |
| **One tenant = 50 % of creates** | Owner-index partition for that tenant (50 M rows/day on one key ≈ 580 writes/s sustained); quota fairness | Per-tenant rate limits; shard the owner index key as `owner_id#bucket(0..N)`; dedicated capacity or separate table for very large tenants |
| **One link goes viral** (500k rps on one code) | One Redis shard, one DB partition on misses | CDN + L1 absorb it; request coalescing; key replication (`code#i`). See Chapter 9. |

### The numbers that actually change the design

We produced a lot of numbers. Only five of them change what we draw on the board, so let's circle those.

- **350k peak reads a second** forces a CDN and a two-level cache. The database is not on the hot path.
- **110 TB over 10 years** forces a partitioned store. Postgres is fine only for V1.
- **A 3.52 T keyspace at 10 % fill** says 7 characters is enough. Random codes would need retries; counters would not.
- **2 TB a day of click events** forces a separate analytics pipeline and store. Clicks never go into the link database.
- **A 60 GB hot set** means a small Redis cluster. We don't need a disk-backed cache.

| Estimate | Decision it forces |
|---|---|
| 350k peak reads/s | CDN + 2-level cache; DB is not on the hot path |
| 110 TB over 10 years | Partitioned store; Postgres only for V1 |
| 3.52 T keyspace, 10 % fill | 7 chars is enough; random codes need retries; counters do not |
| 2 TB/day click events | Separate analytics pipeline and store; never write clicks to the link DB |
| 60 GB hot set | Small Redis cluster; no need for a disk-backed cache |

### Where we are now

- Writes are modest (about 3,500 a second at peak); reads are huge (about 350,000 a second at peak), but caching leaves only about 7,000 a second for the database.
- Storage (110 TB over 10 years) is what eventually forces sharding, and 7-character codes last the horizon with about 10 % fill.
- Click analytics is its own big-data problem and needs its own store. Bandwidth is not a concern.

We know the size of the system. Before building anything, we need to agree with our callers on exactly what they send and what they get back. That contract comes next.

---

## Chapter 4: The contract: APIs

Two very different requests hit our system in the same second. Priya, logged in, sends a JSON request to create a link. Meanwhile a stranger on a phone taps her link, and their browser sends a bare `GET /aB3xK9q` with no account, no cookies and no patience. The obvious first idea is one API on one hostname for both. Let's see why we split them instead.

### Two surfaces, two hostnames

The two kinds of traffic have nothing in common except the database [Choice].

- **Redirect surface,** `GET https://short.example/{code}`: unauthenticated, ultra-hot, cacheable, no JSON.
- **Management API,** `https://api.short.example/v1/*`: authenticated, low QPS, JSON, versioned.

Putting them on separate hostnames lets us apply different WAF rules, rate limits, CDN behaviors and deploy cadences to each. It also keeps cookies off the redirect domain, so the redirect response stays small and cacheable.

### The whole API at a glance

Here are all the endpoints. We will walk through the important ones below; the table is the summary.

| API | Method + path | Auth | Idempotent? | Rate limit [Assumption] |
|---|---|---|---|---|
| Create link | `POST /v1/links` | API key / OAuth bearer; anonymous via website with CAPTCHA | With `Idempotency-Key` | Anonymous 10/h/IP; free 1k/day/user; paid per contract |
| Redirect | `GET /{code}` (also `HEAD`) | None | Yes (safe) | Per-IP only for 404 bursts (scanner defense) |
| Get link | `GET /v1/links/{code}` | Owner | Yes | 100/s/key |
| List my links | `GET /v1/links?cursor=&limit=` | Owner | Yes | 20/s/key |
| Disable / delete | `PATCH /v1/links/{code}` `{status}` / `DELETE /v1/links/{code}` | Owner or T&S | Yes (state-setting) | 20/s/key |
| Stats | `GET /v1/links/{code}/stats?from=&to=&granularity=day` | Owner | Yes | 20/s/key |
| Report abuse | `POST /v1/reports` | None (CAPTCHA) | Dedup by (code, reporter IP) | 10/h/IP |

Notice the redirect has no rate limit except for bursts of 404s. Legitimate clicks are never throttled; only scanners guessing codes are.

### Creating a link

Here is a create request with a custom alias and an expiry. Priya's request looks the same, just with her sale URL and no alias.

```http
POST /v1/links
Authorization: Bearer <token>
Idempotency-Key: 7f1c2e9a-5b0d-4c1e-9e33-0b8a4d2f6c11
Content-Type: application/json

{
  "long_url": "https://www.example.com/products/shoes?color=red&utm_source=sms",
  "custom_alias": "red-shoes",
  "expire_at": "2027-12-31T23:59:59Z"
}
```

```http
HTTP/1.1 201 Created
Location: https://api.short.example/v1/links/red-shoes

{
  "code": "red-shoes",
  "short_url": "https://short.example/red-shoes",
  "long_url": "https://www.example.com/products/shoes?color=red&utm_source=sms",
  "created_at": "2027-03-01T10:15:00Z",
  "expire_at": "2027-12-31T23:59:59Z",
  "status": "ACTIVE"
}
```

Each status code tells the client something specific it can act on.

| Status | When |
|---|---|
| 201 | Created |
| 200 | Idempotent replay of an earlier successful request (same key, same body) → same response |
| 400 | Malformed URL, not http/https, > 2 KB, alias charset/length invalid, `expire_at` in the past |
| 401 / 403 | Missing/invalid credentials; feature not allowed for plan (custom alias) |
| 409 | `custom_alias` already taken; or same `Idempotency-Key` with a different body |
| 422 | URL rejected by policy (known malicious, points to our own domain, private IP) |
| 429 | Rate limited; `Retry-After` header |
| 503 | Dependency down (ID allocator exhausted and coordinator unreachable, DB throttling); safe to retry with the same key |

#### Validating the URL

The destination URL is untrusted input, so we never store it as typed. We parse it with a strict URL parser and normalize it: lowercase the scheme and host, convert the host to IDNA punycode, and drop the default port. Then we reject the dangerous cases: `javascript:`, `data:` and `file:` schemes, credentials embedded in the URL (`user:pass@`), our own host (which would create redirect loops), and literal private or loopback IPs.

#### Making retries safe with an idempotency key

Picture Priya's marketing tool sending a create request. The server creates the link, but the response times out on the way back. The tool retries. Without protection, we now have two codes for one intent. That is harmless for correctness, but it doubles the tenant's quota use and confuses their records.

The fix is the `Idempotency-Key` header. We store `(owner_id, key) → (request_hash, response)` for 24 hours. A retry with the same key and the same body replays the stored response. The same key with a different body gets a 409, because that is a client bug.

> **Interviewer might ask:** "If the same long URL is submitted twice with different keys, do you return the same code?" That is a separate product question called dedup. Default: no global dedup. Chapter 7 discusses it.

### The redirect

The redirect is the request that happens 350,000 times a second, so it is deliberately tiny.

```http
GET /aB3xK9q HTTP/1.1
Host: short.example
```

```http
HTTP/1.1 302 Found
Location: https://www.example.com/products/shoes?color=red&utm_source=sms
Cache-Control: public, max-age=60
Referrer-Policy: unsafe-url
```

The `max-age=60` matches our 60 s revocation bound from Chapter 2. The status code depends on the state of the link.

- **302** for an active link [Choice]. 307 is equivalent for GET and preserves the method for other verbs.
- **301 / 308** only for links whose owner opts out of analytics and revocation. Chapter 8 explains the trade-off.
- **404** for an unknown code. We negative-cache this for about 30–60 s.
- **410 Gone** for expired, disabled or deleted links. Cacheable briefly.
- **200 interstitial** for a link flagged as suspicious: a "You are leaving short.example for …" page.
- **429** for a client that exceeds the 404-rate limits, which is what a scanner looks like.

| Status | When |
|---|---|
| 302 | Active link **[Choice]**; 307 is equivalent for GET and preserves the method for others |
| 301 / 308 | Only for links whose owner opts out of analytics and revocation needs (see Chapter 8) |
| 404 | Unknown code (negative-cached ~30–60 s) |
| 410 Gone | Expired, disabled or deleted; cacheable briefly |
| 200 interstitial | Link flagged as suspicious: "You are leaving short.example for …" page |
| 429 | Client exceeds 404-rate limits (scanner) |

A few details catch people out.

- **Codes are case-sensitive,** because Base62 uses both cases. `aB3xK9q` is not `ab3xk9q`. Custom aliases, however, are lowercased on create so users can't register look-alike variants [Choice].
- **`HEAD` must behave like `GET` without a body.** Link-preview bots use it.
- **No auth, no cookies, no JSON.** The response is a few hundred bytes.

### Listing my links

Priya has created thousands of links over the years and wants to page through them, newest first.

```http
GET /v1/links?limit=50&cursor=eyJjIjoiMjAyNy0wMy0wMVQxMDoxNTowMFoiLCJrIjoiYUIzeEs5cSJ9
```

```json
{
  "items": [
    {"code": "aB3xK9q", "short_url": "https://short.example/aB3xK9q", "created_at": "2027-03-01T10:15:00Z", "status": "ACTIVE"}
  ],
  "next_cursor": "eyJjIjoiMjAyNy0wMi0yOFQwOTowMDowMFoiLCJrIjoiWnE4bk0xcCJ9"
}
```

The obvious approach is offset pagination: `?page=2000`. It breaks on deep pages, because `OFFSET 100000` makes the database walk and discard 100k rows before returning anything. So we use a **cursor instead of an offset [Choice]**. The cursor encodes `(created_at, code)` of the last item returned, and the next page is one index seek from there (keyset pagination). The cursor is opaque to the client: base64 of JSON, ideally HMAC-signed so clients can't forge it.

One caveat: results are eventually consistent. The owner index may be a GSI that lags by about a second [Fact for DynamoDB GSIs: eventually consistent only].

### Disable, delete and stats

The rest of the management API is small, but each endpoint carries a decision.

- **Disable:** `PATCH /v1/links/{code}` with `{"status":"DISABLED"}` returns 200. It triggers a cache delete and a CDN purge, asynchronously, visible within 60 s.
- **Delete is a soft delete [Choice].** It sets `status=DELETED` and keeps a tombstone. The code is never reissued, and Trust & Safety keeps an audit trail. Remember the uniqueness promise: `abc → bank.com` must never become `abc → phish.com`, and reissuing a deleted code would break exactly that.
- **Stats:** `GET /v1/links/{code}/stats?from=2027-03-01&to=2027-03-07&granularity=day` returns a time series of clicks, top referrers and top countries. Freshness is about 1–5 minutes behind, and we document that.
- **Authorization:** `owner_id` always comes from the auth token, never from the request body. A non-owner gets a **404 rather than a 403** for private metadata, so we don't confirm that the code exists [Choice]. The redirect itself is public anyway.

### Decisions that cut across every endpoint

A few rules apply to the whole API. The most important one is about versioning: the management API lives under `/v1/`, but the redirect path is **never versioned**. Priya's flyer says `short.example/aB3xK9q`, and it has to work forever.

- **Backward compatibility.** Within v1 we make additive changes only: new optional fields, and new enum values that clients must tolerate. A breaking change means `/v2` running side by side, with v1 sunset after notice.
- **Sync vs async.** Create is synchronous, because the user needs the code now. Threat scanning, analytics and CDN purge are async. Bulk create (10k URLs) is async too: `POST /v1/link-batches` returns 202 and a job id, and the client polls or gets a webhook.
- **Timeouts.** Client to API: 5 s. Link Service to the database: 200 ms per attempt. Redirect to Redis: 20–50 ms; to the database: 100 ms. The overall redirect budget is about 50 ms p99.
- **Retries.** Clients retry 429, 503 and timeouts with exponential backoff plus full jitter, reusing the same `Idempotency-Key`. Servers retry at most once per dependency call, inside a retry budget (for example, retries at most 10 % of requests) to avoid retry storms.
- **Errors.** JSON like `{"error": {"code": "ALIAS_TAKEN", "message": "Alias already in use", "request_id": "req_8f2c"}}`. The machine-readable code is stable across versions.

| Topic | Decision |
|---|---|
| Versioning | Path version `/v1/` for the management API. The redirect path is **never versioned**: printed links must work forever. |
| Backward compatibility | Additive changes only within v1 (new optional fields, new enum values clients must tolerate). Breaking change → `/v2` running side by side, v1 sunset with notice. |
| Sync vs async | Create is synchronous (user needs the code now). Threat scanning, analytics and CDN purge are async. Bulk create (10k URLs) is async: `POST /v1/link-batches` → 202 + job id → poll or webhook. |
| Timeouts | Client → API: 5 s. Link Service → DB: 200 ms per attempt. Redirect → Redis: 20–50 ms; → DB: 100 ms; overall redirect budget ~50 ms p99. |
| Retries | Clients: retry 429/503/timeouts with exponential backoff + full jitter, same `Idempotency-Key`. Servers: at most 1 retry per dependency call, inside a retry budget (e.g. retries ≤ 10 % of requests) to avoid retry storms. |
| Errors | JSON `{"error": {"code": "ALIAS_TAKEN", "message": "Alias already in use", "request_id": "req_8f2c"}}`. Machine-readable code, stable across versions. |

### Trade-off: one service or two?

Earlier we split the hostnames. Should the code behind them be one service or two? One service is simpler at V1, and that is what Chapter 5 builds. Splitting pays off once redirect QPS is about 100 times create QPS. At that point the two scale, cache and fail differently, and a bad management-API deploy should not break every link on the internet [Inferred].

> **Interviewer might ask:** "Why not version the redirect path too, like `/v1/{code}`?" Because printed and embedded links can never be updated. Any version in the path becomes a promise to serve it forever, so we keep the redirect path bare.

### Where we are now

- We have two surfaces: a bare, cacheable, unauthenticated redirect and an authenticated, versioned JSON management API, on separate hostnames.
- Creates are safe to retry with an idempotency key, URLs are validated and normalized, and lists use keyset cursors.
- Deletes are soft, codes are never reissued, and the redirect path is never versioned.

We have a contract. Now let's build the simplest system that honors it: one service and one database.

---

## Chapter 5: Version 1: one server, one database

It's launch week. We don't have 100 M links a day yet; we have a few thousand users and maybe 1 M links a day if things go well. The temptation is to build the Chapter 3 system on day one: Kafka, a Redis cluster, a sharded KV store. Let's resist that and build the simplest thing that works, then let the numbers tell us when it stops working.

### The V1 architecture

Here is the whole system on one slide.

```mermaid
flowchart LR
    C["Clients"] --> LB["Load balancer"]
    LB --> APP["App service: create and redirect"]
    APP --> PG[("Postgres primary")]
    PG --> REP[("Postgres replica")]
    APP --> REP
```

One service handles both create and redirect. Behind it is one Postgres database with a primary and a replica. The flows are simple.

- **Create** writes to the primary. The unique constraint on `code` guarantees we never store two links under the same code.
- **Redirect** reads from the replica. Replica lag is harmless here because the mapping never changes once written; the worst case is a brief 404 for a link created a moment ago.
- **Click counts** come from a nightly job over the access logs. No streaming pipeline yet.

### Where codes come from, for now

When Priya clicks Create, the service needs a code. For now we take the simplest route: an auto-increment id from a Postgres `SEQUENCE`, encoded in Base62. Id 1 becomes `1`, id 62 becomes `10`, and so on, so codes are short and never collide because the sequence never repeats.

There is a catch. Plain sequential codes are guessable: if Priya gets `aB3xK9q`, someone can try the next value and find another person's link. That breaks the non-enumerability requirement from Chapter 2. So the real V1 passes the sequence value through a permutation before encoding it, or takes ids from an `id_ranges` table in small blocks. Chapter 6 explains why we replace the plain counter and how the permutation works.

### Why V1 is the right first version

At 1 M links a day, 1 M ÷ 86,400 is about 12 writes a second. With the 100:1 ratio, reads are about 1.2k a second. Both fit easily in one database. We have one deployable, and nobody gets paged for Kafka.

> **Interviewer might ask:** "Isn't this too simple for a senior interview?" Starting here shows you size to the load. The senior part is saying exactly when it breaks: storage past several TB a year, read QPS beyond what replicas can serve, and a single primary for creates. Chapter 10 picks up from there.

### What we store: the entities

Even a simple system needs a clear data model. Let's name the things we store and who owns them.

- **`Link`**, keyed by `code`. It holds `long_url`, an optional `owner_id`, `created_at`, an optional `expire_at`, `status`, `is_custom`, `redirect_type` and `url_hash`. This is the hot entity. It is write-once, except for `status`.
- **`User` / `ApiKey`**, keyed by `user_id` and `key_id`, with plan, quotas and a hashed key. The auth service owns these; we only reference them.
- **`IdRange`**, keyed by `range_name` (for example `region-a/generated`), holding `next_value`. A tiny table with one row per region or pool.
- **`IdempotencyRecord`**, keyed by `(owner_id, idem_key)`, holding `request_hash`, `response` and `expires_at`. TTL 24 hours. This backs the idempotency key from Chapter 4.
- **`ClickEvent`**, with no key (append-only): `code`, `ts`, `country`, `referrer_host`, `ua_family`, `ip_prefix`, `is_bot`. It lives in the analytics store.
- **`ClickAggregate`**, keyed by `(code, day)`, with `clicks`, `uniques_hll` and top referrers. This serves `/stats`.
- **`Report` / `Moderation`**, keyed by `report_id`, with `code`, reason, decision, actor and timestamp. This is the audit trail.

| Entity | Key | Main attributes | Notes |
|---|---|---|---|
| `Link` | `code` (PK) | `long_url`, `owner_id?`, `created_at`, `expire_at?`, `status`, `is_custom`, `redirect_type`, `url_hash` | The hot entity. Write-once except `status`. |
| `User` / `ApiKey` | `user_id`, `key_id` | plan, quotas, hashed key | Owned by auth service; referenced only |
| `IdRange` | `range_name` (`region-a/generated`) | `next_value` | Tiny table, one row per region/pool |
| `IdempotencyRecord` | `(owner_id, idem_key)` | `request_hash`, `response`, `expires_at` | TTL 24 h |
| `ClickEvent` | none (append-only) | `code`, `ts`, `country`, `referrer_host`, `ua_family`, `ip_prefix`, `is_bot` | Lives in the analytics store |
| `ClickAggregate` | `(code, day)` | `clicks`, `uniques_hll`, top referrers | Serves `/stats` |
| `Report` / `Moderation` | `report_id` | `code`, reason, decision, actor, ts | Audit trail |

The relationships are simple. `User 1—N Link`, and the link side is optional because anonymous links have no owner. `Link 1—N ClickEvent`. No joins are on the hot path.

### How we read and write: access patterns

The schema should follow from how we access the data, not the other way round. So before writing any DDL, let's list every access pattern with its frequency and the consistency it needs.

- **A1: get link by code** (the redirect). 350k a second at peak, of which 7k a second reach the database. Keyed by `code`. Eventual consistency is fine because the value is immutable.
- **A2: insert link if the code is absent.** 3.5k a second at peak. Keyed by `code`. This one must be **conditional or atomic**, because two creates must never claim the same code.
- **A3: list links by owner, newest first.** Low volume. Keyed by `owner_id, created_at`. Eventual is fine.
- **A4: update status** (disable or block). Very low volume. Keyed by `code`. The write must be strong; propagation to caches is bounded.
- **A5: find a code by long URL,** for optional dedup. Same volume as creates if enabled. Keyed by `url_hash` (plus `owner_id`). Needs a unique constraint.
- **A6: lease the next ID block.** About 0.04 a second. Keyed by `range_name`. Needs a **linearizable** increment.
- **A7: click stats by code and time.** Low volume. Keyed by `code, day`. Minutes of staleness is fine.
- **A8: find expired links for cleanup.** Batch. Keyed by `expire_at`.

| # | Pattern | Frequency | Key | Consistency needed |
|---|---|---|---|---|
| A1 | Get link by code (redirect) | 350k/s peak (7k/s at DB) | `code` | Eventual OK (immutable value) |
| A2 | Insert link if code absent | 3.5k/s peak | `code` | **Conditional / atomic** |
| A3 | List links by owner, newest first | low | `owner_id, created_at` | Eventual OK |
| A4 | Update status (disable/block) | very low | `code` | Strong on the write; propagation bounded |
| A5 | Find code by long URL (optional dedup) | = creates if enabled | `url_hash` (+ `owner_id`) | Unique constraint |
| A6 | Lease next ID block | ~0.04/s | `range_name` | **Linearizable** increment |
| A7 | Click stats by code and time | low | `code, day` | Minutes stale OK |
| A8 | Find expired links for cleanup | batch | `expire_at` | n/a |

Look at A1 and A2. They carry almost all the traffic, and both are single-key point operations on `code`. That is the strongest argument for a key-value store once we outgrow Postgres. For V1, Postgres handles them well.

### The V1 schema in Postgres

Now we can write the tables. Each column maps to a field from the `Link` entity, and each index maps to an access pattern.

```sql
CREATE TABLE links (
  code          VARCHAR(16) COLLATE "C" PRIMARY KEY,  -- case-sensitive collation
  long_url      VARCHAR(2048) NOT NULL,
  url_hash      BYTEA         NOT NULL,               -- sha256(normalized long_url)
  owner_id      UUID,
  is_custom     BOOLEAN       NOT NULL DEFAULT FALSE,
  redirect_type SMALLINT      NOT NULL DEFAULT 302,
  status        SMALLINT      NOT NULL DEFAULT 0,     -- 0 ACTIVE, 1 DISABLED, 2 BLOCKED, 3 DELETED
  created_at    TIMESTAMPTZ   NOT NULL DEFAULT now(),
  expire_at     TIMESTAMPTZ
);
CREATE INDEX links_owner_created ON links (owner_id, created_at DESC) WHERE owner_id IS NOT NULL;
CREATE INDEX links_expire ON links (expire_at) WHERE expire_at IS NOT NULL AND status = 0;
-- Only if per-owner dedup is a product requirement:
-- CREATE UNIQUE INDEX links_owner_url ON links (owner_id, url_hash) WHERE is_custom = FALSE;

CREATE TABLE id_ranges (
  range_name VARCHAR(64) PRIMARY KEY,
  next_value BIGINT      NOT NULL
);
```

Let's map it back. The primary key on `code` serves A1 and gives A2 its uniqueness for free. `links_owner_created` serves A3, and it is partial (`WHERE owner_id IS NOT NULL`) so anonymous links don't bloat it. `links_expire` serves A8 and only covers active links that have an expiry. The commented-out unique index serves A5, and we turn it on only if per-owner dedup becomes a product requirement. `id_ranges` serves A6.

Two details in this schema are easy to get wrong.

- **The collation trap.** Our codes are case-sensitive, so `aB3` and `ab3` are different links. MySQL's default collations are case-insensitive, so those two would collide on a unique index. Use a binary collation (`utf8mb4_bin` / `ascii_bin`) in MySQL or `COLLATE "C"` in Postgres [Fact: MySQL default collations are case-insensitive].
- **Index `url_hash`, not `long_url`.** A 2 KB B-tree key is wasteful, and some engines cap index key length. A fixed-size `sha256(normalized long_url)` is cheap to index and compare.

> **Interviewer might ask:** "Why is `status` a small integer with four values instead of a `deleted` boolean?" Because we have four distinct states (active, disabled by the owner, blocked by Trust & Safety, deleted) and soft delete keeps the row as a tombstone. Chapter 12 uses all four.

### Where this schema is heading

V1 runs on Postgres, but Chapter 3 already told us that 110 TB over 10 years will not fit one machine. When we outgrow it, the `links` table moves to a key-value store. Chapter 10 explains why and how; here is what the data will look like when it gets there, so the shape is familiar.

In a DynamoDB-style KV store, each link becomes one item:

```json
{
  "code": "aB3xK9q",
  "long_url": "https://www.example.com/products/shoes?color=red",
  "owner_id": "u_7d3f0c",
  "created_at": 1804000500,
  "expire_at": 1835536500,
  "ttl": 1838128500,
  "status": "ACTIVE",
  "is_custom": false,
  "redirect_type": 302,
  "v": 1
}
```

- **Partition key `code`, no sort key.** Every A1 and A2 call is a single-item operation.
- **`ttl` is `expire_at` plus a 30-day grace period** for physical deletion. We still check logical expiry on every read, because native TTL deletion is lazy. DynamoDB documents deletion "within a few days" of expiry (**verify current wording**).
- **A GSI on `owner_id + created_at`** serves A3. It is sparse: anonymous links have no `owner_id`, so they never enter the index.
- **`v` is the schema version,** used for lazy migrations.

If we pick Cassandra instead, the same model needs two tables:

```sql
CREATE TABLE links (
  code text PRIMARY KEY,
  long_url text, owner_id uuid, created_at timestamp,
  expire_at timestamp, status tinyint, is_custom boolean
) WITH compaction = {'class': 'LeveledCompactionStrategy'};

CREATE TABLE links_by_owner (
  owner_id uuid, bucket smallint, created_at timestamp, code text,
  PRIMARY KEY ((owner_id, bucket), created_at, code)
) WITH CLUSTERING ORDER BY (created_at DESC, code ASC);
```

- **Leveled compaction** suits read-heavy workloads, because each read touches fewer SSTables. The cost is more write amplification [Fact: documented trade-off]. Our workload is 100:1 reads, so that is the right side of the trade.
- **`links_by_owner` is a separate, denormalized table,** because Cassandra's secondary indexes fit high-cardinality keys poorly. The `bucket` column spreads a huge tenant across several partitions, which is the `owner_id#bucket(0..N)` fix from the one-tenant scenario in Chapter 3.

### Where we are now

- V1 is one service, one Postgres primary with a replica, a nightly click-count job, and codes from a sequence encoded in Base62 (soon permuted).
- It comfortably serves about 12 writes and 1.2k reads a second at 1 M links a day, and the unique constraint on `code` guarantees correctness.
- The data model follows the access patterns. The two hot ones, A1 and A2, are single-key operations on `code`, which points toward a KV store later.

V1 works, but its code generator is a plain counter that anyone can walk, and the moment we run more than one database or region, a single sequence becomes a bottleneck. Making short codes properly is the heart of this problem, and it is the next chapter.


---

## Chapter 6: The heart of the problem: making short codes

At the end of Chapter 5, Version 1 makes codes the easy way. Postgres hands out an auto-increment id, we write that id in Base62, and the result is the short code. Priya clicks Create, row 125 is inserted, and she gets back `short.example/21`. This works, and for a small service it is the right answer.

Now picture the interviewer leaning forward and asking, "Is that how you'd do it at 100 M links a day?" This is the decision interviewers probe hardest, so we will slow down and build it up properly. Each new link needs a code that is:

- **(a) unique forever.** Two links can never share a code.
- **(b) short.** We target 7 characters.
- **(c) URL-safe.** No characters that need escaping.
- **(d) not enumerable.** Nobody should be able to walk from one code to the next and scrape every link.
- **(e) fast to generate.** We need 3.5k per second at peak and 11.6k per second in a burst, without a single bottleneck.

Version 1 already meets (a), (b) and (c). It fails (d) and, as we grow, (e). Before we fix it, let's make sure we understand the part we are keeping.

### Base62 from first principles

Base62 writes an integer using 62 symbols, `0-9 A-Z a-z`, the same way decimal writes it using 10. In decimal, the digit `i` places from the right is worth 10^i. In Base62 it is worth 62^i.

To encode a number, we repeatedly take `n % 62` to get the next symbol from the right, then set `n //= 62`, and stop when `n` reaches zero. Then we reverse the symbols. Take 125: 125 = 2×62 + 1, so the digits are (2, 1), and the code is `"21"`. Decoding runs the other way: 2×62 + 1 = 125. The code is in Appendix A.1.

How much room do 7 characters give us? 62^7 = 3,521,614,606,208, about 3.52 trillion values. Compare that with other integer sizes:

- A 64-bit integer needs up to 11 characters. 62^10 ≈ 8.4×10^17 is smaller than 2^64 ≈ 1.8×10^19, which is smaller than 62^11 ≈ 5.2×10^19, so 10 characters are not enough and 11 always are.
- A 128-bit UUID needs 22 characters.

The key insight is that Base62 is an **encoding**, not an ID scheme. It turns a number into a short string, and that's all it does. The real question of this chapter is where the integer comes from. The full derivations of these lengths are in [md5-and-code-length.md](../02-system-design/url-shortener-sde3/md5-and-code-length.md).

So let's go through the candidates for "where the number comes from", starting with the one most people reach for first.

### Idea 1: hash the long URL

The obvious idea is to skip the counter entirely. Take Priya's long URL, run it through MD5 (or SHA-256), and keep a piece of the result: `base62(MD5(url))[:7]`, or the first 42 bits of SHA-256. No coordination, no counter, and a nice side effect: the same URL always gives the same code, so we get deduplication for free. If two different URLs land on the same code, we append a salt or a counter to the URL and hash again.

That "if" is where this idea breaks. A hash truncated to 7 Base62 characters behaves like a random code, and random codes collide much sooner than intuition says. This is the birthday problem.

Let N be the number of possible codes and n the number we have already issued. A new random code collides with an existing one with probability n/N. The chance of at least one collision somewhere among n random codes is about 1 − e^(−n²/2N). Let's put our numbers in:

- N = 62^7 ≈ 3.52 × 10^12, so √N ≈ 1.88 × 10^6.
- Setting 1 − e^(−n²/2N) = 0.5 and solving gives n = √(2 ln 2 × N) ≈ 1.177 √N. That is about **2.2 M links** before we have a 50 % chance of some collision.
- At our average of 1,160 creates per second, 2.2 M links take about 1,900 seconds, roughly **32 minutes**.

So collisions are not a rare edge case we can ignore. They start within the first half hour and keep happening, which means every write needs a check. Later on it gets worse. After 10 years we hold 365 B links (100 M a day × 3,650 days). A new random code then collides with probability 365 B / 3.52 T ≈ **10.4 %**, so about one create in ten has to retry.

Hashing also costs a read or a conditional write on every create, plus retries, so the write path is bound by the database. Keep the free dedup in mind, though. Chapter 7 asks whether we even want it.

> **Interviewer might ask:** "Why not just use MD5 and take 7 characters?" Because by the birthday bound a collision is a coin flip after about 2.2 M links, about 32 minutes of traffic, so you still need a collision check and retry on every write.

### Idea 2: random 7 characters and a conditional put

If collisions are going to happen anyway, we can stop pretending the hash buys us anything and just pick 7 random symbols. We draw them from a cryptographically secure random generator (CSPRNG). Then we write with a condition that says "only insert if this code does not exist", for example DynamoDB's `PutItem … ConditionExpression attribute_not_exists(code)`. If the condition fails, we draw again. The conditional put is the same atomic insert we'll meet again in Appendix A.4.

This is a strong design. There is no coordinator at all, codes are not enumerable, and a 10 % retry rate at year 10 is acceptable. The cost is one conditional write per create, with extra retries as the keyspace fills, so throughput is still bound by the database.

There is one trap in the details: **modulo bias**. The natural way to turn a random byte into a symbol is `byte % 62`. But a byte has 256 values and 256 = 4×62 + 8. The symbols for remainders 0 to 7 each get 5 chances out of 256 while the other 54 symbols get 4, so the first 8 symbols are over-weighted and codes become slightly predictable. The fix is rejection sampling: throw away bytes that fall in the uneven tail (bytes 248 and up) and draw again [Inferred for the 248 cut-off].

We will come back to random codes as the simplest strong alternative. First, let's see what happens if we keep the counter from Version 1 and make it scale.

### Idea 3: keep the counter, then give it its own server

Version 1's approach is **DB auto-increment + Base62**. Inside the database, `BIGSERIAL` (Postgres) or `AUTO_INCREMENT` (MySQL) is a counter held on one primary, protected by a lock or latch and persisted through the write-ahead log (WAL). The code is `base62(id)`.

It has real strengths. Codes are 6–7 characters, unique by construction, the write path is a single DB write, and operations are trivial. It is the cheapest option. The weaknesses come from that single primary. Every write coordinates on it, it is a single point of failure (SPOF), and its throughput ceiling is one primary, roughly low thousands of writes per second [Inferred]. Our burst target of 11.6k per second is above that.

The next step people take is the **ticket server**, which Flickr made famous. We pull ID generation out into dedicated databases whose only job is to hand out IDs. For availability we run two of them with odd and even offsets (`auto_increment_increment=2`), so one issues 1, 3, 5... and the other 2, 4, 6..., and either can keep working if the other dies. This removes ID generation from the link database, but we still make a network call to a ticket server on every single create.

### Idea 4: leased ranges

Here is the step that changes everything: a server does not need one ID at a time. It can take a hundred thousand at once.

This is **leased ranges**, also called segment allocation. A coordinator table holds one row per range with a `next_value`. When a Link Service instance needs IDs, it runs:

```sql
UPDATE id_ranges SET next_value = next_value + 100000 WHERE range_name = ? RETURNING next_value
```

That one statement reserves a block of 100,000 IDs for this instance. The instance then hands them out from memory, with no network call per create. When only 20 % of the block remains, it prefetches the next block in the background, so a create almost never waits on the coordinator. The code is in Appendix A.2.

Look at what this does to coordination. Instead of one call per link, we make one call per 100k links. At our peak of 3.5k creates per second, that is 3,500 / 100,000 ≈ 0.04 leases per second, about one lease every 30 seconds across the whole fleet. The coordinator is still a single point of failure, but the blocks already leased keep every instance serving IDs, so a short coordinator outage is buffered. Throughput is very high, ops are low, cost is low, and codes stay 6–7 characters and unique by construction.

> **Interviewer might ask:** "Your coordinator's DB fails over and loses the last write. What happens?" Two instances could be handed the same block. See Grilling Q3 in Chapter 20, and "What could go wrong" below.

### Idea 5: Snowflake and UUID, no coordinator at all

If one call every 30 seconds still bothers us, can we drop the coordinator completely? Two well-known schemes do.

**Snowflake-style IDs** pack a 64-bit number as a 41-bit millisecond timestamp, a 10-bit machine id and a 12-bit sequence. Each machine mints IDs locally, so there is no coordination at write time, although machine ids must be assigned somehow. Uniqueness holds as long as clocks and machine ids are sane, which means clock discipline and NTP alarms in operations. The full treatment is in the [ID generator note](../02-system-design/case-studies/04-unique-id-generator.md).

**UUIDs** need no coordination at all. UUID v4 is 122 random bits from a CSPRNG. UUID v7 is a 48-bit Unix-millisecond timestamp followed by random bits (RFC 9562) [Fact]. Uniqueness is probabilistic, but at 122 bits it is effectively certain.

Both have the same problem for us: **length**. A 64-bit Snowflake needs 11 Base62 characters, and a 128-bit UUID needs 22. Our product is a 7-character code, so both are too long. Snowflake is also partly enumerable, because the timestamp is predictable and the low bits carry little entropy.

> **Interviewer might ask:** "Why not Snowflake?" Because 64 bits means 11 characters, and we only need about 42 bits of space. See follow-up ID-2 in Chapter 19.

### Idea 6: a pre-generated key pool

Another classic answer is a **Key Generation Service (KGS)**. An offline job generates random unused 7-character codes and stores them in a "free" table. Servers pop codes in batches, and each code is marked used when it is taken. Codes are short, random and unique by construction, provided the bookkeeping is right.

The cost is a new stateful service with two tables (free and used), extra storage for codes nobody has asked for yet, and a pool service that is itself a single point of failure. Throughput is bound by the pool. It solves the problem, but with more moving parts than we need, as the next idea shows.

### The catch with counters: anyone can count

Leased ranges look like the winner. They are short, unique, fast and cheap. But go back to requirement (d). Priya's link is `base62(5,000,000)`. The next link created is `base62(5,000,001)`. Anyone who sees one code can compute the next one, and the one after that. A scraper does not need to guess; it just counts, and it can walk the entire keyspace and read every link we have ever stored, including ones their owners thought were private. Counters are **enumerable**: the next code is +1.

Random codes, hashes, UUIDs and the key pool don't have this problem, but each of them pays for it with collisions, length or an extra service. What we want is the counter's guarantees with the randomness of a random code. Is there a way to scramble the counter so that the output looks random but distinct inputs still always give distinct outputs?

### Idea 7: shuffle the counter with a secret key

There is. Think of the 3.52 trillion possible codes as a deck of cards laid out in order: 0, 1, 2, and so on. Now shuffle the deck using a secret key. Every card still appears exactly once, nothing is lost and nothing is duplicated, but the order looks random. Counter value 5,000,000 now maps to some card far away, and 5,000,001 maps to another card far away from that. Without the key, you can't tell where the next one is. With the key, you can undo the shuffle.

In math terms we need a **bijection** on [0, 62^7): a function that maps every value in the range to exactly one value in the same range, with no two inputs sharing an output. Because it is a bijection, distinct counters always give distinct codes, so we keep "unique by construction". Encryption that keeps the output in the same format as the input is called format-preserving encryption, and the standard way to build one is a **Feistel network**.

#### How a Feistel network works

A Feistel network splits the input number into two halves, L (left) and R (right). Each round does this:

```text
L, R = R, L XOR F(R, key_i)
```

The right half moves to the left unchanged. The new right half is the old left half mixed with a scrambled version of the old right half. F is any keyed pseudo-random function, for example a truncated HMAC, and each round uses its own round key `key_i`.

The clever part is that this is always reversible, no matter what F is. After a round we hold (L', R') = (R, L XOR F(R)). We can read R straight off, since it is L'. Then we recompute F(R) ourselves, because we know R and the key, and XOR it away: L = R' XOR F(L'). F itself never needs to be inverted. So the structure is a permutation regardless of F [Fact]. Three to four rounds give good mixing, and four or more are needed for pseudo-random-permutation strength in theory, by the Luby–Rackoff result [Fact].

#### Fitting the domain: cycle-walking

There is one wrinkle. A Feistel network works on bits, so its natural domain is a power of two. 62^7 is not a power of two. The smallest power of two that covers it is 2^42 ≈ 4.40 T, which is just above 62^7 ≈ 3.52 T. So we run the Feistel on 42 bits (two 21-bit halves [Inferred]).

Some outputs will land in the gap between 3.52 T and 4.40 T, which is not a valid 7-character code. The fix is **cycle-walking**: if the output is ≥ 62^7, apply the permutation again to that output, and keep going until the result lands inside [0, 62^7). Picture walking along the cycle of the shuffle until you step onto a valid card. Because the original is a permutation, this walk always ends, and the result is still a bijection on the smaller domain. The expected number of iterations is 2^42 / 62^7 ≈ 1.25, so on average it costs a quarter of an extra pass through the Feistel network. The pseudocode is in Appendix A.3.

#### Homegrown or standard?

NIST FF1 and FF3-1 are standardized format-preserving encryption modes built on Feistel [Fact]. For an obfuscation-grade use like ours, a homegrown 4-round Feistel with HMAC is common. If codes must resist a motivated attacker, a vetted FPE library is better [Inferred].

### The final choice

Put the pieces together and we have our design: **leased counter ranges + keyed permutation + Base62** [Choice].

1. The instance takes the next value from its leased block (Idea 4).
2. It runs that value through the keyed Feistel permutation with cycle-walking.
3. It writes the result in Base62 as a 7-character code.

This gives us everything on the list. Codes are short (7 characters) and unique by construction. There is no read-before-write and no retries. There is no hot DB row on the write path, because the coordinator is touched once per 100k IDs. And codes are not enumerable, because walking the counter requires the secret key.

#### The honest caveat: rotating the key

An interviewer who knows this design will ask what happens when we rotate the permutation key. The mapping `code → url` is **stored**, never decoded, so rotating the key does not break any existing link. Redirects just look up the code.

But a new key is a different bijection. New codes are **not** guaranteed to be disjoint from codes issued under the old key, so a new code could equal an old one. There are two fixes [Inferred]:

- Keep the conditional put as a safety net. A collision then becomes a rare retry instead of an overwrite.
- Never rotate within a pool. Instead start a new pool whose codes are disjoint by construction, for example by reserving a leading symbol for each pool.

State this honestly if asked. It is a real gap, and saying so earns more credit than pretending the permutation is perfect.

#### The simplest strong alternative

If the interviewer wants minimal moving parts, pick **random + conditional put** (Idea 2). It needs no coordinator at all, and a 10 % retry rate at year 10 is acceptable. Pick the permuted counter if they push on retries, write cost or determinism.

#### When to choose differently

- **Links are public-only and secrecy doesn't matter.** Use leased ranges without the permutation. It's the simplest.
- **Codes can be long**, as with secret sharing links. Use UUIDv4 (22 characters) or 10+ random characters.
- **Dedup is a hard requirement.** Use the hash approach, or keep the permuted counter and add a `url_hash` index. Chapter 7 discusses dedup.
- **No central store is acceptable**, as when codes are generated at the edge. Use Snowflake or random codes.

#### What could go wrong

- **The coordinator returns the same block twice.** This can happen through a non-atomic update or a failover to a stale replica, and it produces duplicate codes. Mitigate with a linearizable increment on the primary only, the conditional put as a second guard, and an alarm on any conditional-put failure for a generated code. The race itself is walked through in "Putting it together" below.
- **The permutation key leaks.** Codes become predictable again, because an attacker can invert the permutation and enumerate. Mitigate by keeping the key in a KMS or secret manager, with per-pool keys.
- **Modulo bias**, if we use random codes. As we saw in Idea 2, `byte % 62` over-weights the first 8 symbols because 256 = 4×62 + 8, which makes codes slightly predictable. Use rejection sampling.
- **Profanity.** Random or permuted codes can spell words (`fUcK…`). Mitigate by skipping codes that match a small denylist. It costs a few counter values.
- **A generated code equals an existing custom alias.** The conditional put fails, and we retry with the next counter value. This is rare, but it must be handled. Chapter 7 shows how syntax rules make it impossible by construction.

> **Interviewer might ask:** "Can't an attacker just decode your codes back to counter values?" Only with the secret key. That is why the key lives in a KMS, and why a leaked key means starting a new pool under a new key [Inferred].

### How long, which alphabet, and how guessable?

We have been assuming 7 Base62 characters. That assumption deserves its own look, because the length of the code is the product. Too short and the keyspace fills up or becomes easy to guess. Too long and we are back to ugly links. Here are the options:

| Option | Space | Pros | Cons |
|---|---|---|---|
| Base62, 7 chars | 3.52 T | Short, URL-safe, case-sensitive | Case-sensitivity confuses humans reading codes aloud |
| Base62, 8 chars | 218 T | 60× headroom, harder to guess | One more char |
| Base58 (no `0 O I l`) | 58^7 ≈ 2.2 T | Fewer misreads | Slightly smaller space |
| Base36 (case-insensitive) | 36^7 ≈ 78 B | Survives case-folding systems (some SMS, voice) | 7 chars fills in ~2 years at 100 M/day → needs 8–9 |
| Variable length | grows | Short early | Length leaks age; harder to reason about |

The Base36 row is worth one calculation. 78 B codes divided by 100 M a day is 780 days, a little over two years, so Base36 would need 8 or 9 characters to last.

Our choice is Base62 with 7 characters for generated codes, and up to 32 characters of `[a-z0-9-_]` for custom aliases [Choice]. At 365 B links after 10 years we are about 10 % full, so we have room. We revisit at 50 % fill, and we set an alarm on the fill ratio so that day doesn't surprise us.

#### Non-enumerable is not the same as unguessable

Here is a subtle point that catches people. The permutation stops attackers from **walking** the keyspace. It does nothing about **sampling** it. At 10 % fill, a random guess hits a real link 10 % of the time. A scanner sending 1,000 random guesses finds about 100 real links [Inferred]. So 7-character codes protect against walking the keyspace, not against sampling it.

If links may point to sensitive content, offer an "unlisted" option that uses 10–12 random characters (random codes from Idea 2), or require auth on the destination itself.

#### What could go wrong with the alphabet

Some downstream systems lowercase URLs: some email gateways, SMS shorteners, and case-insensitive file systems in logs. They break case-sensitive codes, because `aB3xK9q` and `ab3xk9q` are different links.

> **Interviewer might ask:** "A partner lowercases all URLs. What now?" Offer a Base36 namespace for that partner, or 8-character Base36 codes.

### The whole comparison in one place

We walked through nine approaches. Here they are side by side, first how each works, then how they compare.

| # | Approach | How it works internally |
|---|---|---|
| A | **DB auto-increment + Base62** | `BIGSERIAL`/`AUTO_INCREMENT` on one primary; the DB holds a counter protected by a lock/latch, persisted via WAL. Code = base62(id). |
| B | **Ticket server** (Flickr-style) | Dedicated DB(s) that only issue IDs; two servers with odd/even offsets (`auto_increment_increment=2`) for availability. |
| C | **Leased ranges (segment allocation)** | Coordinator row `next_value`; a node does `UPDATE id_ranges SET next_value = next_value + 100000 WHERE range_name = ? RETURNING next_value` and serves the block from memory. Prefetch the next block at 20 % remaining. |
| D | **Snowflake-style** | 64-bit = 41-bit ms timestamp + 10-bit machine id + 12-bit sequence; minted locally. See [ID generator note](../02-system-design/case-studies/04-unique-id-generator.md). |
| E | **UUID v4 / v7** | v4: 122 random bits from a CSPRNG. v7: 48-bit Unix-ms timestamp + random bits (RFC 9562 [Fact]). |
| F | **Hash of long URL, truncated** | `base62(MD5(url))[:7]` or first 42 bits of SHA-256. Collision → append salt/counter and retry. |
| G | **Random 7 chars + conditional put** | 7 symbols from a CSPRNG (rejection-sample bytes to avoid modulo bias); `PutItem … ConditionExpression attribute_not_exists(code)`; retry on conflict. |
| H | **Pre-generated key pool (KGS)** | Offline job generates random unused codes into a "free" table; servers pop batches; mark used. |
| I | **Counter + keyed permutation** | Counter from C, then a format-preserving bijection (keyed Feistel network over 2^42 with cycle-walking into [0, 62^7)) before Base62. |

| Dimension | A auto-inc | C ranges | D Snowflake | E UUID | F hash | G random | H KGS | **I ranges + permute** |
|---|---|---|---|---|---|---|---|---|
| Length | 6–7 | 6–7 | 11 | 22 | 7 | 7 | 7 | **7** |
| Unique by construction | Yes | Yes | Yes (if clocks/IDs sane) | Probabilistically | No | No | Yes (if bookkeeping right) | **Yes** |
| Write path cost | 1 DB write | 1 write | 1 write | 1 write | read/conditional write + retries | conditional write; ~10 % retry at year 10 | pop + write | **1 conditional write, no retries** |
| Enumerable | Yes (next = +1) | Yes | Partly (time + low entropy) | No | No | No | No | **No (secret key)** |
| Coordination | Every write | 1 call / 100k IDs | None (needs machine-id assignment) | None | None | None | Pool service | **1 call / 100k IDs** |
| SPOF | Yes | Coordinator, but blocks buffer outages | No | No | No | No | KGS | **Coordinator, buffered** |
| Throughput ceiling | One primary (low thousands/s, inferred) | Very high | Very high | Very high | DB-bound | DB-bound | Pool-bound | **Very high** |
| Natural dedup | No | No | No | No | Yes (same URL → same code) | No | No | No |
| Ops | Trivial | Low | Clock discipline, NTP alarms | Trivial | Low | Low | Stateful service + 2 tables | Low + key management |
| Cost | Lowest | Low | Low | Low | Extra reads | Extra conditional-write retries | Extra storage (pre-generated codes) | Low |

Read the bold column top to bottom and you can see why it wins: it is the only one that is short, unique by construction, free of retries and not enumerable all at once.

### Putting it together: two instances lease at the same time

Our design leans on one small piece of shared state: the `id_ranges` row. Every Link Service instance leases blocks from it. What happens if two instances run low at the same moment and both ask for a block?

If the lease is written as a naive read-modify-write, this happens:

```text
A: SELECT next_value -> 5,000,000
B: SELECT next_value -> 5,000,000
A: UPDATE next_value = 5,100,000
B: UPDATE next_value = 5,100,000   -> both serve 5,000,000..5,099,999 (lost update)
```

Both instances now hand out the same 100,000 IDs, so we issue 100,000 duplicate codes. This is the classic lost update. There are three ways to fix it:

- **Atomic update.** Do the read and the write in one statement: `UPDATE id_ranges SET next_value = next_value + 100000 WHERE range_name = $1 RETURNING next_value - 100000 AS start;`. The row lock serializes the two instances, and each gets a distinct block. This is what we use, and it is the code in Appendix A.2.
- **Optimistic CAS (compare-and-swap).** Read `(next_value, version)`, then write `next_value+100000, version+1 WHERE version = :read_version`. If someone else got there first, the version no longer matches, the write fails, and we re-read and retry. This suits KV stores that support conditional writes.
- **Pessimistic locking.** `SELECT … FOR UPDATE` works too. It has the same effect, but it holds the lock across a round trip.

How much contention is there in practice? About 0.04 leases per second under load, as we computed in Idea 4, so contention is negligible. And even if a failover did hand out a block twice, the conditional put on the link store catches the duplicate code and the alarm fires.

### Putting it together: the create flow

Now we can follow Priya's click on Create all the way through, step by step.

1. **Ingestion.** Her request `POST /v1/links` arrives at the edge, then the API gateway, which does authentication, enforces the per-key quota, and rejects bodies over 8 KB.
2. **Validation.** The Link Service parses and normalizes her URL, checks the scheme against an allowlist, checks the length, and rejects our own domain and private IPs. It also checks the URL synchronously against a **local** denylist snapshot of known-bad domains. That check is fast because there is no network call. Chapter 13 covers abuse in depth.
3. **Idempotency.** It looks up `(owner_id, Idempotency-Key)`. If this is a retry of a request we have already completed, it replays the earlier response. Chapter 7 explains why.
4. **Business logic.**
   - For a custom alias, it validates the charset, reserved words and profanity, then does a conditional insert `IF NOT EXISTS`. On conflict it returns 409. Chapter 7 covers this path.
   - For a generated code, it takes the next counter value from its local leased block, permutes it, Base62-encodes it, and does a conditional insert. That condition should never fail. If it does, it is a bug or an alias collision, so we retry with the next value and raise an alarm.
5. **Data access.** It writes to the link store with a quorum or strong write (Chapter 10). Then it writes through to Redis, so that when Priya clicks her own link a second later, it hits the cache. That gives her read-your-writes. Chapter 9 covers the caches.
6. **Async.** It emits a `LinkCreated` event. The Safety Scanner picks it up and does a deeper check (reputation APIs, optionally a sandboxed fetch of the page), and may flip the link to `BLOCKED`.
7. **Response.** It returns 201 with `short_url`, and Priya gets `https://short.example/aB3xK9q`.

The code for the conditional insert is in Appendix A.4. Here is the same flow as a sequence diagram:

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API gateway
    participant LS as Link Service
    participant A as ID allocator
    participant DB as Link store
    participant R as Redis
    participant Q as Event stream
    C->>GW: POST /v1/links with Idempotency-Key
    GW->>LS: authenticated request
    LS->>LS: validate, normalize, local denylist
    LS->>DB: get idempotency record
    opt local block running low
        LS->>A: lease next block
        A-->>LS: start and end of block
    end
    LS->>LS: next id, permute, base62
    LS->>DB: PutItem if code not exists
    DB-->>LS: ok
    LS->>R: SET link:code, write-through
    LS->>DB: store idempotency record
    LS--)Q: LinkCreated event
    LS-->>C: 201 short_url
```

The diagram shows the block lease inside the request for clarity. In practice it is asynchronous, because we prefetch at about 20 % remaining, so it is almost never on the request path.

### Where we are now

- Codes are 7 Base62 characters made from leased counter ranges and a keyed Feistel permutation: unique by construction, no retries, not enumerable.
- The coordinator is touched about 0.04 times a second, and an atomic update keeps two instances from getting the same block.
- We know the honest gaps: key rotation needs the conditional put or a new pool, and a non-enumerable code can still be sampled at 10 % fill.
- The create path is laid out end to end, from gateway to `LinkCreated` event.

But Priya doesn't want `aB3xK9q` for her summer sale. She wants `short.example/summer-sale`, and so might somebody else, at the same instant. That is the next chapter.

---

## Chapter 7: Custom aliases and duplicate URLs

Priya opens the create form and types `summer-sale` into the "custom alias" box. She wants `short.example/summer-sale`, a link people can read off a billboard. At the same moment, a marketer at another shop types the same word. Meanwhile, Priya's own laptop has a flaky Wi-Fi connection, her request times out, and her browser quietly sends it again.

These are three different "duplicate" problems, and they are easy to confuse. Two people want the **same code**. The same long URL might be submitted **twice by different people**. And the **same request** might arrive twice because of a retry. This chapter takes them one at a time.

### Custom aliases: where do they live?

Users want codes like `short.example/summer-sale`. The trouble is that aliases share the namespace with generated codes, and they are chosen by humans. Humans pick the same nice words, so aliases collide, get contested, and can be abusive.

The first design question is where aliases are stored. There are three options.

The obvious one is to put them in **the same table** as generated codes and insert with a condition: `PutItem IF NOT EXISTS` on `code=alias`. That keeps one namespace and one lookup on the redirect path, which matters because redirects are the 100x side of our traffic. The catch is the one we saw at the end of Chapter 6: a generated code could equal an existing alias, so the generated-code path has to tolerate alias collisions.

The second option is a **separate alias table**, with the redirect checking both. That avoids mixing the two kinds of code, but it costs two lookups (or a combined cache) on the hot path for every click.

The third option is **distinct syntax**. Make aliases contain a `-` or be at least 8 characters, and make sure generated codes never do. Then a generated code and a custom alias can never collide, by construction [Choice, inferred].

Here is the comparison in one place:

| Approach | How | Trade-off |
|---|---|---|
| Same table, conditional insert | `PutItem IF NOT EXISTS` on `code=alias` | One namespace, one lookup on redirect. Needs the generated-code path to tolerate alias collisions. |
| Separate alias table, redirect checks both | Two lookups or a combined cache | More reads on the hot path; avoids mixing |
| Distinct syntax | Aliases contain `-` or are ≥ 8 chars; generated codes never do | Generated and custom can never collide by construction **[Choice, inferred]** |

We combine the first and third [Choice]. Aliases go in the same table with a conditional insert, and syntax rules keep the two kinds apart:

- **Generated codes** are exactly 7 Base62 characters, with no `-` or `_`.
- **Aliases** are lowercase, 4–32 characters, and must include a non-Base62 character or be at least 8 characters long.

So `summer-sale` is a valid alias (it has a `-`), and it can never be produced by the generator. On top of the syntax rules we keep a reserved-word list (`api`, `login`, `admin`, `static`, `health`, and brand names) plus profanity and trademark filters. Nobody gets to register `short.example/login` and point it at a phishing page.

In a multi-region deployment, all alias claims go to one home region. Chapter 15 explains why, and the race below shows what goes wrong without it.

### The race: two people, one alias

Now back to Priya and the other marketer, both claiming `summer-sale` at the same instant. Suppose we write the code the obvious way: check whether the alias is taken, and if it isn't, insert it. Here is the timeline, using the alias `sale` for short:

```text
T1: SELECT code='sale' -> not found
T2: SELECT code='sale' -> not found
T1: INSERT 'sale' -> user A
T2: INSERT 'sale' -> user B   (overwrites A in a KV store with plain PUT)
```

Both checks run before either insert, so both see "not found". Both insert. In a KV store with a plain PUT, the second write silently overwrites the first. User A was told "your link is ready", and their link now points at user B's page. This is the check-then-insert race, and it exists in every system that reads before it writes.

The fix is to **not read before writing at all**. We use one atomic **conditional insert** and let the database decide:

- SQL: a unique constraint, or `INSERT … ON CONFLICT DO NOTHING RETURNING`.
- DynamoDB: `attribute_not_exists(code)`.
- Cassandra: `IF NOT EXISTS`.

Exactly one of the two inserts succeeds. The other gets a conflict, and we return 409 to that user so they can pick a different alias. The code is in Appendix A.4.

There is one more layer. Across regions, the conditional put only protects us inside one region's database. If Priya's request goes to one region and the other marketer's goes to another, both local conditional puts succeed, and replication later picks one by last-writer-wins (LWW). One of them silently loses their alias. That's why alias claims are routed to the alias's home region (Chapter 15).

> **Interviewer might ask:** "Two users claim the same alias in two regions at the same instant." Route alias claims to one home region so a single conditional put decides. See Grilling Q7 in Chapter 20.

### What could go wrong with aliases

- **Alias squatting.** Bots register every dictionary word so they can sell or abuse them. Mitigate with per-account alias quotas and a paid tier.
- **Homoglyphs.** Someone registers `paypa1`, which looks like `paypal`. Mitigate by normalizing and reviewing high-value brand terms.

### Same long URL, different people: should we deduplicate?

Now a different question. Priya shortens her sale page. An hour later her colleague shortens exactly the same URL. Should the colleague get back the same code as Priya?

It sounds efficient. We would store fewer rows. But it couples two unrelated users to one link. Let's look at the options.

**No dedup.** Every create makes a new code. Each link has its own owner, expiry, analytics and disable switch, all independent. The cost is more rows, and rows are cheap at 300 B each.

**Global dedup.** Put a unique index on `url_hash`, and on conflict return the existing code. That gives fewer rows and makes creates idempotent by content. But now user B's link dies when user A disables theirs. It also leaks information: if you get back an old code, you learn that someone else shortened this URL. And every create pays for an extra index write.

**Per-owner dedup.** Make `(owner_id, url_hash)` unique. A tenant's retries then don't create duplicates for that tenant, but it costs an extra index, and it is still separate from idempotency keys.

**Hash-based codes.** Make the code a hash of the URL (Idea 1 in Chapter 6). That gives dedup with no index, but it brings along all the collision problems we worked through there.

| Approach | How | Pros | Cons |
|---|---|---|---|
| No dedup | Every create → new code | Per-link owner, expiry, analytics, disable all independent | More rows (cheap: 300 B each) |
| Global dedup | Unique index on `url_hash`; on conflict return existing code | Fewer rows; idempotent by content | User B's link dies when user A disables theirs; leaks that someone else shortened this URL; extra index write on every create |
| Per-owner dedup | Unique `(owner_id, url_hash)` | Tenant retries don't create duplicates | Extra index; still separate from idempotency keys |
| Hash-based codes (Chapter 6, Idea 1) | Code = hash(url) | Dedup with no index | All collision problems of hashing |

Our choice is no global dedup, with optional per-owner dedup as a tenant setting [Choice]. Retries are handled by `Idempotency-Key`, covered next, because that is the right tool for "same request twice". Dedup answers a different question: "same content twice".

#### Does dedup even save storage?

Let's check with numbers [Inferred]. Suppose 30 % of creates were duplicates. Dedup would save 30 % × 110 TB ≈ 33 TB over 10 years. But the unique index it needs has 365 B entries, each at least a 32 B hash plus the code, which comes to about 15 TB. On top of that, every create pays a read-before-write or a conditional write. Saving 33 TB at the cost of 15 TB of index and extra work on every write is not worth it by default.

#### What could go wrong with "same URL"

"Same URL" is fuzzier than it looks. `?a=1&b=2` and `?b=2&a=1`, a trailing slash, and tracking parameters all make two URLs that might or might not be the same page. Don't reorder query parameters to normalize them, because servers may treat their order as meaningful.

> **Interviewer might ask:** "How do you guarantee a retried create doesn't create two links?" With idempotency keys, which is the next section. See follow-up API-1 in Chapter 19.

### Same request twice: retries and idempotency

Back to Priya's flaky Wi-Fi. Her browser sends the create. Our server commits the link. The response is lost on the way back. Her client times out and retries. Without protection, the retry creates a second link with a second code, and Priya now has two links for one click.

The fix is an `Idempotency-Key`: a unique value the client generates once per logical request and sends with every retry of it. Here is how the server uses it:

1. **Before doing any work**, store `(owner_id, key)` with a conditional put, in state `IN_PROGRESS`.
2. Do the work: create the link.
3. On completion, update the record to `DONE`, together with the response.

Now consider the two kinds of duplicate. A **concurrent** duplicate, one that arrives while the first is still running, finds `IN_PROGRESS`. It gets 409 "retry later", or waits briefly. A **later** duplicate finds `DONE` and simply replays the stored response, so Priya gets the same `short_url` back.

There is still one gap. If the server crashes after creating the link but before storing `DONE`, the retry creates a second link [Inferred]. To make it exactly-once, write the link and the idempotency record in one transaction: a Postgres transaction, or DynamoDB `TransactWriteItems`. We do this for the paid API [Choice for paid API].

This is exactly the step 3 we saw in the create flow in Chapter 6, where the Link Service looks up `(owner_id, Idempotency-Key)` before generating anything.

> **Interviewer might ask:** "A client times out on create and retries. How many links exist?" One, if the client sends an idempotency key and the link and the key are written in one transaction. See follow-up API-1 in Chapter 19.

### Where we are now

- Custom aliases share one table with generated codes, and syntax rules (generated = 7 Base62 characters, alias = contains a non-Base62 character or is 8+ characters) make them unable to collide.
- The check-then-insert race is gone, because one atomic conditional insert decides who gets an alias. Across regions, alias claims go to a home region.
- We deliberately don't deduplicate identical long URLs globally: it couples users, leaks information, and doesn't pay for itself.
- Retries are handled by idempotency keys, written in the same transaction as the link for exactly-once.

Priya now has her links, `short.example/aB3xK9q` for the tweet and `short.example/summer-sale` for the billboard, and they are about to be clicked. What should the server actually send back when someone clicks it? A 301 or a 302 looks like a minor detail, but it decides whether Priya can ever change or kill her link. That is Chapter 8.

---


---

## Chapter 8: The redirect itself: 301 or 302?

Priya now has her link. Whether `aB3xK9q` came from the counter or she claimed a custom alias in Chapter 7, the create path is done and the row is safely stored. She posts `https://short.example/aB3xK9q` on Twitter at 9 a.m. By 9:05 it has been retweeted a few thousand times, and every one of those clicks lands on a single line of our code: the one that answers "where does this code go?"

That answer is an HTTP response, and the most important part of it is one small number, the status code. It looks like a detail. It decides who is allowed to remember the answer and for how long, and that in turn decides how much traffic reaches our servers, whether Priya's click counts are complete, and whether we can ever take the link down.

### What happens in the browser on a redirect

Walk through one click. A browser sends `GET /aB3xK9q` to `short.example`. We reply with a 3xx status and a `Location` header holding Priya's long URL. The browser reads `Location`, makes a second request to `shop.example.com`, and the user lands on the sale page. Our job ends after the first response.

The interesting question is what happens on the *second* click from the same browser, or the next click through the same CDN edge. If the browser or the CDN has kept our answer, it skips us entirely and goes straight to the shop. That is great for load and terrible for anything that needs us to see the click or change the answer.

### The obvious idea: 301, because the link never changes

Our mappings are immutable. `aB3xK9q` will point to the summer sale forever, so "Moved Permanently" sounds exactly right. Send a 301 and let everyone cache it.

Here is what that buys and what it costs. Browsers cache a 301 by default, and they often keep it with no expiry unless headers say otherwise [Fact, RFC 9110]. After the first click, that user's clicks never reach us. Load is as low as it can possibly be.

### Where 301 breaks

Now imagine two things happen to Priya's link.

First, she opens her dashboard and asks how many people clicked. Every repeat click from a browser that cached the 301 went straight to the shop. We never saw it, so her numbers are short, and we can't say by how much.

Second, at 3 p.m. Trust & Safety learns that an attacker has created a lookalike link pointing at a phishing page, and they block it. For every browser that already cached the 301, the block does nothing. **Revocation is impossible for that client.** We can't reach into a user's browser cache and delete an entry.

So the status code is really a policy choice about caching, and caching collides with two requirements we promised in Chapter 2: analytics and takedown.

### The four redirect codes

HTTP has four redirect codes that matter here. They differ on two axes: permanent versus temporary, and whether the browser may change the request method to GET.

- **301 Moved Permanently.** Permanent, and the method may change to GET. Cacheable by default; browsers often cache with no expiry unless headers say otherwise. Lowest load, but clicks after the first never reach us and revocation is impossible for that client.
- **308 Permanent Redirect.** Permanent, and the method is preserved. Caching behaves the same as 301, so the effect is the same.
- **302 Found.** Temporary. Not cached unless `Cache-Control` or `Expires` allow it. Every click (or every edge TTL) comes back to us.
- **307 Temporary Redirect.** Temporary, and the method is preserved. Same caching as 302, same effect.

Here's the whole comparison in one place.

| Code | Semantics [Fact, RFC 9110] | Browser/CDN behavior | Effect |
|---|---|---|---|
| 301 Moved Permanently | Permanent; method may change to GET | Cacheable by default; browsers often cache with no expiry unless headers say otherwise | Lowest load; clicks after the first never reach you; revocation impossible for that client |
| 308 Permanent Redirect | Permanent; method preserved | Same as 301 | Same |
| 302 Found | Temporary | Not cached unless `Cache-Control`/`Expires` allow | Every click (or every edge TTL) comes back |
| 307 Temporary Redirect | Temporary; method preserved | Same as 302 | Same |

The basics are in the [case study](../02-system-design/case-studies/05-url-shortener.md). What follows is what differs at the senior level.

### The real knob is `Cache-Control`

A junior answer stops at "302, because analytics." A senior answer notices that the status code only sets the default. **The real knob is `Cache-Control`.** A response of `302` with `Cache-Control: public, max-age=60` lets the CDN serve Priya's hot link for 60 seconds, and it still gives us a 60-second bound on revocation. We get most of the load benefit of 301 and keep control.

Let's check the cost of that choice in three places.

- **Performance.** A 302 costs origin requests. With a 60 s edge TTL, a viral link costs at most 1 origin request per edge PoP per minute. Even with hundreds of PoPs, that is negligible next to 350k a second.
- **Analytics.** Clicks served from the edge are invisible to the origin. To count them, use CDN logs (Chapter 11), or set `max-age=0` for links where every click must be seen at origin.
- **SEO.** Search engines treat a 301 as passing ranking to the target, so marketing customers sometimes ask for 301 [Inferred, implementation-dependent]. Offer it per link as an opt-in, with a warning that the link then cannot be revoked.

### The decision

**Recommendation [Choice]:** 302 with `Cache-Control: public, max-age=60` by default. Use `private, no-store` for links under investigation, so no cache anywhere keeps them. Offer 301 as a per-link opt-in.

#### What could go wrong

A CDN can be configured to ignore the origin's `Cache-Control` and cache 302s for hours. Then a takedown fails silently: we block the link, our origin says 410, and the edge keeps serving the old 302. Test the CDN configuration rather than trusting it.

> **Interviewer might ask:** "Legal requires takedown within 5 seconds globally." A 60 s TTL can't meet that; you need active CDN purge or no edge caching for those links. Full answer in Grilling Q12 (Chapter 20).

### Where we are now

- Redirects return 302 with `Cache-Control: public, max-age=60`, so browsers and CDNs can help with load for at most a minute.
- Takedown is bounded at 60 seconds, links under investigation are never cached, and 301 is an opt-in with a warning.
- We know that every edge hit is a click the origin never sees, which Chapter 11 has to handle.

Priya's link is now at 100,000 clicks a second and climbing, and a 60-second edge cache can't save us on the first click at every PoP or on the millions of other links people are clicking. Our single database is about to melt. Chapter 9 builds the caching layers that keep it alive.

---

## Chapter 9: Making redirects fast: caching layers

It's 9:20 a.m. Priya's link is on the front page of a news aggregator. Across all links we are at peak: 350,000 redirects a second (Chapter 3). In Version 1 every one of them is a database read. One Postgres primary with a replica was sized for 12 writes and about 1,200 reads a second. It is now being asked for nearly 300 times that read load, and on top of that one row, `aB3xK9q`, is taking 100,000+ requests a second by itself. Meanwhile a scanner bot is requesting random codes that don't exist, and each one is also a database read.

So we have three separate problems: total read volume, a single hot key, and lookups for keys that aren't there. We'll fix them by adding layers in front of the database one at a time, and watching what each layer buys.

### First principles: how a cache can sit next to a database

Before adding any layer, decide how the cache and the database relate. There are five standard patterns, and they differ in who fills the cache and when.

**Cache-aside (lazy loading)** is the simplest. The app reads the cache; on a miss it reads the database and fills the cache. On writes, the app writes the database and then deletes or updates the cache entry. This fits redirects well, and it has a nice failure property: if the cache dies, we just fall back to database reads. **Read-through** behaves the same, except a cache library loads from the database on a miss. That works too, but it ties us to a cache product that knows how to talk to our database.

On the write side, **write-through** writes the database and the cache synchronously. We want this on create, so Priya's own first click is a cache hit and she sees her link working immediately (read-your-writes). **Write-back (write-behind)** writes the cache and flushes to the database later. We reject it: if the cache node dies before the flush, we lose a mapping we already acknowledged, which breaks durability. **Write-around** writes only the database and lets the cache fill on first read. That is fine for bulk imports, because most bulk links are never clicked and caching them would waste memory.

Here's the whole comparison in one place.

| Pattern | Read | Write | Fit here |
|---|---|---|---|
| **Cache-aside** (lazy loading) | App reads cache; on miss reads DB and fills cache | App writes DB, then deletes/updates cache | **Yes, for redirects.** Simple; cache failure degrades to DB reads |
| Read-through | Cache library loads from DB on miss | — | Equivalent behavior; ties you to a cache product that knows your DB |
| **Write-through** | — | Write DB and cache synchronously | **Yes, on create** so the creator's first click is a hit (read-your-writes) |
| Write-back (write-behind) | — | Write cache, flush DB later | **No.** Risks losing an acknowledged mapping, violating durability |
| Write-around | — | Write DB only; cache fills on first read | Fine for bulk imports (most bulk links are never clicked) |

### Layer 1: Redis in front of the database (L2)

The first layer we add is a Redis cluster, used cache-aside. The value under `link:{code}` is `{long_url, status, expire_at}`. Chapter 3 sized the hot set at about 60 GB, which fits easily in a small cluster.

How long should an entry live? Mappings never change, so we can afford a long TTL: **24 hours**. We add **±10 % jitter** so that keys written together (say, a bulk import) don't all expire at the same instant. With the CDN and in-process layers we're about to add in front of it, Redis plus L1 absorb about 95 % of what reaches the origin (Chapter 3), which drops the database from 140k reads a second to about 7k.

Redis has finite memory, so we need an eviction policy. The two classic choices behave differently on our traffic.

- **LRU** evicts the least recently used key. It suits recency-skewed traffic like ours. Its weakness: a one-time scan, such as a bulk link-preview bot, touches thousands of cold keys and can flush the genuinely hot ones.
- **LFU** keeps frequently used keys. It suits stable popularity, but it is slow to forget yesterday's viral link.

Redis offers `maxmemory-policy allkeys-lru` or `allkeys-lfu`, both approximated by sampling [Fact]. With long TTLs, we pick `allkeys-lfu` for L2 [Choice, inferred], so a scan doesn't wipe out Priya's link.

### Layer 2: the CDN in front of everything

Redis helps the database, but every redirect still crosses the internet to our region and back. Chapter 8 already set `Cache-Control: public, max-age=60`, so we let the CDN act on it. The edge keeps each 302 for **60 seconds**, sized and managed by the provider. It gives us global latency, absorbs viral keys, and soaks up DDoS traffic before it reaches us. Chapter 3 assumed it answers about 60 % of all redirects.

The browser itself is a cache layer too. With `max-age=60`, repeat clicks by the same user within a minute never leave their machine.

### Layer 3: a tiny in-process cache (L1)

Why add a third cache when we already have Redis? Two reasons. A hot key at Redis is still one shard doing all the work, and a Redis blip would send everything to the database. So each Redirect Service instance gets a tiny in-process cache: about **100k entries, roughly 30 MB, with a 1–5 s TTL**. It serves the hottest keys from local memory and survives short Redis outages.

For eviction, L1 uses **W-TinyLFU** (the Caffeine library's policy). A small LRU admission window catches new keys, and a frequency sketch decides whether a new key is worth admitting over an existing one. That resists scans and still adapts when popularity shifts [Fact: Caffeine's documented policy].

Here is the stack we've built, top to bottom.

| Layer | TTL | Size | Purpose |
|---|---|---|---|
| Browser | `max-age=60` | — | Repeat clicks by the same user |
| CDN edge | 60 s | Provider-managed | Global latency, viral keys, DDoS soak |
| L1 in-process | 1–5 s | ~100k entries, ~30 MB | Hot keys; survives Redis blips |
| L2 Redis | 24 h ± 10 % jitter for positives; 60 s for negatives | ~60 GB | Hit ratio for the warm set |
| DB | — | 110 TB | Truth |

### Keeping caches correct: invalidation

The usual nightmare with caches is stale data. We have an easy version of the problem, because **mappings are immutable**. `aB3xK9q` will never point anywhere else. The only things that change are status and expiry.

- **Status change** (for example, a block). Delete the Redis key and send a CDN purge. A purge worker handles this, and Chapter 15 covers doing it across regions.
- **Expiry.** The cached value carries `expire_at`, and the Redirect Service checks it on every hit. So a cached entry can never serve an expired link, even if it is still in cache. We also set the Redis TTL to min(24 h, `expire_at` − now) so the entry doesn't outlive the link by much.

> **Interviewer might ask:** "What if Priya could edit where her link points?" Then immutability is gone and stale caches serve the old destination. See the consistency discussion in Chapter 10 and Grilling Q14 (Chapter 20).

### The hot key: one viral link, one shard

Now back to Priya. Her link peaks at 500,000 requests a second. In Redis Cluster one key maps to one hash slot, which lives on one shard, so all 500k would land on one node. No single node handles that comfortably. We defend in four steps, and each step shrinks what the next one sees.

1. **The CDN absorbs most of it.** With a 60 s TTL, each edge PoP sends at most 1 origin request per minute for her code.
2. **L1 catches what gets through.** With a 1–5 s TTL, 40 Redirect Service instances each ask Redis once per 5 seconds: 40 × 1 per 5 s = **8 Redis reads a second** for that key, down from hundreds of thousands.
3. **Detect hot keys and replicate them.** Find hot keys by sampling the top-K codes inside the Redirect Service, or with Redis `--hotkeys` under an LFU policy [Fact]. Then store copies as `link:{code}#0..7` and read a random suffix, which spreads the key over up to 8 slots.
4. **Redis client-side caching** (`CLIENT TRACKING`, Redis 6+ [Fact]) is an alternative to our own L1. The server pushes invalidations to the client, so we don't rely on a short TTL.

### The miss stampede

There's a nastier moment than steady hot traffic: the instant a popular key expires. Thousands of concurrent requests all miss together, and every one of them goes to the database for the same row. Picture 10,000 requests missing on `aB3xK9q` in the same millisecond. That's 10,000 identical database reads for one value.

The first fix is **request coalescing**, often called singleflight. Each process keeps a map from `code` to an in-flight future. The first request to miss becomes the leader and reads the database; everyone else waits on the leader's result. This only works within a process, so 40 processes still means 40 database reads. That is fine. With singleflight plus stale-while-revalidate (below), the worst case for a 10k-request miss storm is 40 database reads.

There are other tools, and each solves a slightly different piece.

- **Distributed lock on refill.** `SET lock:{code} NX PX 2000`; the losers wait or serve stale. It works across processes, but it adds a Redis round-trip and lock-failure handling.
- **TTL jitter.** TTL = base × (1 ± 0.1). This stops keys written together (a bulk import) from expiring together.
- **Probabilistic early refresh (XFetch).** Refresh before expiry, with a probability that rises as expiry approaches: refresh if `now − δ·β·ln(rand()) ≥ expiry`. No locks, and only a little extra load.
- **Stale-while-revalidate.** Serve the expired value and refresh it in the background. This is safe for us because values are immutable; status changes go through explicit purge, not TTL.

Here's the whole comparison in one place.

| Fix | How | Trade-off |
|---|---|---|
| Request coalescing (singleflight) | Per-process map `code → in-flight future`; followers wait on the leader's result | Only per process; 40 processes = 40 DB reads. Fine. |
| Distributed lock on refill | `SET lock:{code} NX PX 2000`; losers wait or serve stale | Cross-process; adds a Redis round-trip and lock-failure handling |
| TTL jitter | TTL = base × (1 ± 0.1) | Stops synchronized expiry of keys written together (bulk import) |
| Probabilistic early refresh (XFetch) | Refresh early with probability that rises as expiry nears: refresh if `now − δ·β·ln(rand()) ≥ expiry` | No locks; small extra load |
| Stale-while-revalidate | Serve the expired value, refresh in background | Safe here because values are immutable; status changes go through explicit purge |

Note that the distributed lock here is only an optimization. If a process loses the lock, the worst outcome is one extra database read. Nothing in this design relies on a lock for correctness (Chapter 14 returns to this).

### The scanner: caching "not found"

Now the bot requesting random codes. Typos and scanners ask for codes that don't exist, and with cache-aside every unknown code is a guaranteed miss and a database read. The fix is **negative caching**: store `link:{code} = NONE` for 60 seconds.

Is that safe? The risk is a link created right after a negative lookup for the same code, which would 404 for up to 60 seconds. Generated codes can't be looked up before they exist, because they are unpredictable. And the create path deletes any negative entry as part of its write-through. So the only real exposure is cross-region replication lag (Chapter 15).

> **Interviewer might ask:** "Why not a Bloom filter of all codes?" [Inferred] It would let us reject unknown codes without a database read. But at 365 B keys and a 1 % false-positive rate it needs about 9.6 bits per key, which is about 440 GB. That's too big to keep in every instance, and a Redis-hosted filter adds a round-trip that negative caching already covers. Skip it; rate-limit 404s instead.

### The caching decision

**Recommendation [Choice]:** CDN 60 s + L1 W-TinyLFU 5 s + Redis cache-aside (`allkeys-lfu`, 24 h ± jitter) + write-through on create + negative caching 60 s + singleflight + stale-while-revalidate.

#### What could go wrong

- **The whole Redis cluster is lost.** The database suddenly sees 140k reads a second instead of 7k, which is 20 times its normal load. Chapter 14 covers how we survive that.
- **Cache poisoning.** A bug writes the wrong URL for a code. Because values are immutable, the bad value would persist for 24 hours. Mitigate by including a checksum or version in the cached value, and by having a purge-all-for-code tool.

> **Interviewer might ask:** "Redis is down. Does the DB survive?" See Grilling Q5 (Chapter 20).

### One click, end to end

With every layer in place, let's follow a single click on Priya's link from the browser to the shop. This is the hot path, and it should touch as little as possible.

1. **Ingestion.** DNS returns the nearest edge, and the edge terminates TLS. If the edge holds a cached 302 for `/{code}` that is less than 60 s old, it returns it and we're done. That's about 60 % of traffic.
2. **Validation.** On an edge miss, the request goes to the origin load balancer and then the Redirect Service. We check that `code` matches `^[0-9A-Za-z_-]{1,32}$`. If not, we return 404 immediately, without touching the cache or the database.
3. **Cache.** Look in L1, then L2 with Redis `GET link:{code}`. A hit returns `{long_url, status, expire_at}` or a negative entry.
4. **Data access on a miss.** Concurrent misses for the same code are coalesced (singleflight). One caller reads the database with an eventually consistent read and fills L2 (TTL 24 h ± jitter), or writes a negative entry (TTL 60 s).
5. **Business logic.** If `status != ACTIVE`, return 410. If `expire_at < now`, return 410. If the link is flagged, show an interstitial warning page. Otherwise return 302.
6. **Async.** Push a click event into a bounded in-memory buffer. A background thread batches events to the event stream. If the buffer is full, drop the event and count the drop. **The redirect never waits on analytics.**
7. **Response.** `302 Location: …` with `Cache-Control: public, max-age=60`, or `private, max-age=0` for links with strict revocation needs.

Here is the same flow as a sequence diagram.

```mermaid
sequenceDiagram
    participant B as Browser
    participant E as CDN edge
    participant RS as Redirect Service
    participant L2 as Redis
    participant DB as Link store
    participant Q as Event stream
    B->>E: GET /aB3xK9q
    alt edge hit
        E-->>B: 302 cached
    else edge miss
        E->>RS: GET /aB3xK9q
        RS->>L2: GET link:aB3xK9q
        alt cache miss
            RS->>DB: GetItem code=aB3xK9q
            DB-->>RS: long_url, status, expire_at
            RS->>L2: SET link:aB3xK9q with TTL plus jitter
        end
        RS--)Q: click event, async batch
        RS-->>E: 302 Location long_url, max-age 60
        E-->>B: 302
    end
    B->>B: follows Location to destination
```

Notice the edge-hit branch: it produces no origin click event at all. Chapter 11 explains how analytics handles that.

### How fast is a miss? The latency budget

Our target is 50 ms p99 for a redirect. Let's add up what a request costs once it reaches the origin [Inferred]. The load balancer and TLS, on a connection the edge reuses, cost about 1 ms at p50 and 3 ms at p99. The L1 lookup is under 0.1 ms. A Redis GET in the same availability zone is about 0.5 ms (2 ms at p99). Only on a full miss do we pay a database point read: 3–5 ms at p50, 15–20 ms at p99. Emitting the click event is an in-memory enqueue, under 0.1 ms.

| Step | p50 | p99 |
|---|---|---|
| LB + TLS (reused connection from edge) | 1 ms | 3 ms |
| L1 lookup | < 0.1 ms | < 0.1 ms |
| Redis GET (same AZ) | 0.5 ms | 2 ms |
| DB point read on miss | 3–5 ms | 15–20 ms |
| Emit event (in-memory enqueue) | < 0.1 ms | < 0.1 ms |
| **Total** | **~2 ms (hit) / ~7 ms (miss)** | **~5 ms / ~25 ms** |

So a hit costs about 2 ms and a miss about 7 ms at p50, and about 5 ms and 25 ms at p99. That's well inside the 50 ms p99 target. The real latency users feel is network distance, and the CDN is what fixes that.

### The scaling toolbox we've used

Step back and look at which general scaling techniques this design now uses, and why each one is there. Most of them we've met in this chapter; a few belong to later chapters.

| Technique | Where | Why |
|---|---|---|
| Stateless services, horizontal scaling | Redirect, Link Service | Add instances behind LB; autoscale on CPU + p99 |
| Vertical scaling | V1 Postgres | Cheapest until ~a few TB |
| Sharding | Link store by `code`; Redis by slot | 110 TB and 140k ops/s |
| Read replicas | V1/V2 Postgres | Redirect misses |
| Caching + CDN | This chapter | 98 %+ of reads never touch the DB |
| Async processing | Analytics, scanning, purge | Keep the redirect path to one cache read |
| Batching | Click producer batches (`linger.ms`, `batch.size`); stream processor writes aggregates per minute | Fewer, larger writes |
| Connection pooling | Redirect → Redis/DB | TCP+TLS setup per request would dominate a 1 ms cache read |
| Data locality | Per-region stores and caches | Avoid cross-region RTT (~60–150 ms) on misses |
| Query optimization | Point gets only; cursor pagination; projected GSI attributes | No scans on hot paths |
| Load shedding / rate limiting | Edge WAF, API gateway, per-IP 404 limits | Protect origin |
| Adaptive concurrency | Concurrency limiter on DB calls (e.g. gradient/AIMD limit) | When DB latency rises, shed excess instead of queueing |

Two of these deserve a sentence. Connection pooling matters because a fresh TCP and TLS handshake per request would cost far more than the 1 ms cache read it wraps. Adaptive concurrency matters because when the database slows down, queueing more requests makes it worse; a limiter (gradient or AIMD style) sheds the excess instead.

### What breaks next: the bottleneck chain

Every fix moves the bottleneck somewhere else. A senior engineer can name the chain: what breaks first, how you'd see it coming, what you'd do, and what breaks after that. Let's walk it in order.

The first thing to break is the **single Postgres primary from Version 1**. As writes and storage grow, vacuum and index bloat get worse, and failover takes longer as the database grows. You see it in write latency, replication lag and disk usage. The fix is to move to a key-value store partitioned by `code`, which is what Chapter 10 does. After that, the pressure moves to Redis memory and throughput.

**A hot Redis shard** appears when a viral link, or a handful of heavy codes, sits in one slot. Per-shard CPU skew and `hotkeys` reveal it. L1, key replication and the CDN fix it, and the next pain is bursts of edge cache misses. **Redis memory** itself grows with the number of distinct links clicked per day. Watch `used_memory`, the eviction rate and a dropping hit ratio. Add shards, lower the TTL for the long tail, and use LFU; after that, database miss traffic is the limit.

**Negative lookups** from scanners requesting random codes show up as a high 404 rate and database reads for missing keys. Negative caching, per-IP 404 limits and the WAF handle them, and the next constraint is edge bandwidth and cost. The **ID allocator** only becomes a bottleneck if blocks are too small or the coordinator is slow; watch lease latency and blocks remaining, and fix it with bigger blocks or per-region pools. Nothing realistic comes after it.

Further downstream, on the analytics side, a viral link concentrates its click events on one **stream partition**. Per-partition consumer lag shows it; salted keys for hot codes and more partitions fix it. Then **OLAP ingest** at 2 TB a day of raw events becomes the limit, visible as ingest lag and merge backlog, fixed by pre-aggregating in the stream and sampling at 100×. After that, storage cost dominates. Finally, a burst of creates can exhaust the **threat-intel API quota**, which returns 429s; a leaky-bucket queue and per-domain verdict caching fix that, and the leftover cost is scan lag. Chapters 11 and 13 cover those pieces.

Here's the whole chain in one place.

| Bottleneck | How it emerges | Detect | Mitigate | Next bottleneck |
|---|---|---|---|---|
| Single Postgres primary (V1) | Writes + storage grow; vacuum and index bloat; failover time grows with size | Write latency, replication lag, disk % | Move to KV store partitioned by `code` | Redis memory/throughput |
| Hot Redis shard | Viral link or a few heavy codes in one slot | Per-shard CPU skew, `hotkeys` | L1, key replication, CDN | Edge cache-miss bursts |
| Redis memory | Hot set grows with daily distinct clicks | `used_memory`, eviction rate, hit ratio drop | Add shards; lower TTL for long-tail; LFU | DB miss traffic |
| DB on negative lookups | Scanners requesting random codes | 404 rate, DB reads for missing keys | Negative cache, per-IP 404 limits, WAF | Edge bandwidth/cost |
| ID allocator | Only if block size too small or coordinator slow | Lease latency, blocks remaining | Bigger blocks; per-region pools | None realistic |
| Click stream partitions | Viral link concentrates on one partition | Consumer lag per partition | Salted keys for hot codes; more partitions | OLAP ingest |
| OLAP ingest | 2 TB/day raw | Ingest lag, merge backlog | Pre-aggregate in the stream; sampling at 100× | Storage cost |
| Threat-intel API quota | Burst creates | 429s from provider | Leaky-bucket queue; cache verdicts per domain | Scan lag |

### At 10× and 100×

The interviewer will push: "Now make it ten times bigger. Now a hundred." The raw numbers are in Chapter 3; here is what changes in the design.

- **At 10×**, the architecture stays the same. Redis grows to more shards (a hot set of about 600 GB), the database needs more capacity, and the CDN becomes essential. We switch new codes to 8 characters well before the 7-character space reaches 50 % fill. Pre-aggregating analytics stops being optional.
- **At 100×**, everything goes per region: allocators, stream clusters, OLAP. We sample clicks for top links, tier storage aggressively, and run redirects at the edge (Workers or Lambda@Edge style, reading a replicated edge KV store), so most redirects never reach a region at all [Inferred]. Cost becomes the main thing driving the design.

### Where we are now

- Four cache layers (browser, CDN, L1, Redis) keep 98 %+ of reads off the database; it sees about 7k reads a second instead of 350k.
- Priya's viral link costs Redis about 8 reads a second, thanks to the CDN, L1 and key replication; a miss storm costs at most 40 database reads, thanks to singleflight and stale-while-revalidate.
- Scanners hit a 60 s negative cache, not the database, and a redirect costs about 2 ms on a hit and 7 ms on a miss at origin.

Reads are under control. Writes and storage are not: at 100 M links a day, one Postgres primary is heading for 110 TB, and the bottleneck chain says it breaks first. Chapter 10 replaces it.

---

## Chapter 10: Outgrowing one database

Six months after launch, Priya's agency moves all its campaigns to us, and so do thousands of other teams. We're at about 100 M new links a day. The Version 1 database, which was perfect at 1 M a day, is now the weakest part of the system. Let's be precise about why, because "it doesn't scale" is not an answer an interviewer accepts.

### Why Version 1 stops working

Version 1 handled 12 writes a second and about 1,200 reads a second on one Postgres primary. At 100 M links a day, four things go wrong at once.

- **Storage.** We add several TB a year, heading for 110 TB over 10 years (Chapter 3). One primary can't hold that comfortably.
- **Read QPS.** About 116k reads a second on average is far beyond what read replicas can serve without caching. Chapter 9 fixed this part.
- **Click counting.** A nightly job over access logs is too slow for customers who want minute-level numbers. Chapter 11 fixes this.
- **Availability.** A single primary is a single point of failure for every create.

This chapter deals with storage and writes, and with the availability of the components that hand out codes.

### Choosing the store from first principles

Before naming a product, recall what the link table actually does. Its two main access patterns (A1 and A2 from Chapter 5) are both single-key point operations by `code`: "insert this code if absent" and "get the row for this code." That is the strongest argument for a key-value store.

We can shortlist quickly. Graph databases, search indexes and time-series databases aren't relevant to the link mapping. A search index would only matter if we supported searching link titles, which is out of scope. That leaves three families.

**Relational (Postgres or MySQL)** fits Version 1 links, the `IdRange` row that hands out ID blocks, and idempotency records. Its strengths are ACID transactions, unique constraints, `UPDATE … RETURNING` for allocating ranges, and the fact that everyone can operate it. Reads are a B-tree index seek, scaled with replicas. Writes go to a WAL plus a B-tree update on one primary, and that is the weakness: a single-primary write ceiling, manual sharding past a few TB, and resharding as a project of its own. It is strongly consistent on the primary, with async replicas. It scales vertically plus read replicas, or by sharding in the app or with Vitess or Citus. Operations are easy at small scale and hard once sharded.

**Key-value or wide-column (DynamoDB, Cassandra, ScyllaDB)** fits Version 2 and 3 links at 100+ TB. It does exactly our operations well: point reads and writes by key, horizontal scale, built-in replication and TTL, and conditional writes. A read hashes the partition key to find the owning nodes, typically in single-digit milliseconds (verify per product). Cassandra and Scylla write through an LSM tree (a commit log plus a memtable), so appends are fast. Consistency is a per-request choice: DynamoDB offers strong or eventual per read [Fact], and Cassandra is tunable per query (`ONE`, `QUORUM`, `LOCAL_QUORUM`) [Fact]. Transactions are limited to conditional single-item writes plus limited multi-item transactions: DynamoDB `TransactWriteItems` [Fact], and Cassandra lightweight transactions via Paxos, which are slower [Fact]. Scaling is automatic partitioning (DynamoDB) or a consistent-hash ring with vnodes (Cassandra). The costs are no joins, limited secondary indexes, and the need to know query patterns up front. Managed, it's low-ops; self-run Cassandra is high-ops (repair, compaction, tombstones).

**Columnar OLAP (ClickHouse, Druid, BigQuery-style)** fits click events and aggregates. It is built for scans and aggregations over billions of rows, with high compression, and prefers batch inserts. It is poor at point lookups and single-row updates, its consistency is eventual (ingest lag), it has essentially no transactions, and it scales with shards and replicas at medium operational cost.

Here's the whole comparison in one place.

| Dimension | Relational (Postgres/MySQL) | Key-value / wide-column (DynamoDB, Cassandra, ScyllaDB) | Columnar OLAP (ClickHouse, Druid, BigQuery-style) |
|---|---|---|---|
| Fits | V1 links; `IdRange` row; idempotency | V2/V3 links at 100+ TB | Click events and aggregates |
| Why | ACID, unique constraints, `UPDATE … RETURNING` for ranges, everyone can operate it | Point reads/writes by key, horizontal scale, built-in replication and TTL, conditional writes | Scans and aggregations over billions of rows, high compression |
| Why not | Single-primary write ceiling; manual sharding past a few TB; resharding is a project | No joins, limited secondary indexes, query patterns must be known upfront | Poor at point lookups and single-row updates |
| Reads | B-tree index seek; replicas for scale | Partition-key hash → owning nodes; single-digit ms typical (verify per product) | Column scans |
| Writes | WAL + B-tree update on one primary | LSM tree (Cassandra/Scylla): commit log + memtable, fast appends | Batch inserts preferred |
| Consistency | Strong on primary; replicas async | DynamoDB: strong or eventual per read [Fact]. Cassandra: tunable per query (`ONE`, `QUORUM`, `LOCAL_QUORUM`) [Fact] | Eventual (ingest lag) |
| Transactions | Full | Conditional single-item writes; limited multi-item transactions (DynamoDB `TransactWriteItems` [Fact]; Cassandra lightweight transactions via Paxos, slower [Fact]) | Essentially none |
| Scaling | Vertical + read replicas; sharding by app or Vitess/Citus | Automatic partitioning (DynamoDB) or consistent-hash ring with vnodes (Cassandra) | Shards + replicas |
| Ops | Low at small scale, high when sharded | Managed: low. Self-run Cassandra: high (repair, compaction, tombstones) | Medium |

#### The decision

**Recommendation [Choice]:**

- **Version 1:** one Postgres, primary plus replica. The unique constraint on `code` gives correctness for free. It's fine up to a few TB and a few thousand writes a second [Inferred].
- **Version 2 and 3:** a managed KV store (DynamoDB-style) or Cassandra/ScyllaDB for `links`, with partition key `code`. Keep `IdRange` in a small, strongly consistent store: Postgres, a DynamoDB item with a conditional update, or etcd.
- **Analytics:** columnar OLAP. Never the link database.
- **When to choose sharded Postgres (Vitess or Citus) instead:** when the team already runs it well and wants SQL for ad-hoc operational queries. The access pattern doesn't need it, but operational familiarity is a legitimate reason.

In short: Postgres at Version 1, KV or wide-column from Version 2, because A1 and A2 are point operations by `code`, the data reaches 110 TB, and conditional writes give us uniqueness.

#### What could go wrong

Two traps catch people who pick Cassandra. First, the product later needs "list my links by date," which needs a second table. Second, deletes leave tombstones, and a build-up of tombstones slows reads.

> **Interviewer might ask:** "Why not just Postgres with read replicas?" Replicas scale reads, which the cache already handles; they don't lift the single-primary write and storage ceiling. Full answer in follow-up DB-1 (Chapter 19).

### Choosing the partition key

A KV store spreads data by partition key, so the key decides whether load spreads evenly. We have four candidates. Let's try each.

- **Hash of `code`.** Every key hashes to a random-looking spot, so data spreads uniformly and every redirect read hits exactly one partition. This is the one we pick.
- **Range on `code`.** If codes were sequential, all new writes would land in the last range: a hot shard. Our codes are permuted (Chapter 6), so the spread would actually be uniform, but range splits are still manual work. No.
- **`owner_id`.** "List my links" becomes local, but a redirect would need a code-to-owner lookup first, and big tenants become hot partitions. No, not for the main table.
- **`created_at`.** Every write lands on the newest partition. No.

| Option | Effect | Verdict |
|---|---|---|
| Hash(`code`) | Uniform spread; every read hits exactly one partition | **Pick** |
| Range on `code` | If codes were sequential, all new writes hit the last range (hot shard). With permuted codes the spread is uniform, but range splits are still manual. | No |
| `owner_id` | "List my links" is local, but redirects need a code→owner lookup first; big tenants become hot | No for the main table |
| `created_at` | All writes land on the newest partition | No |

**Hot partitions.** Writes are uniform because codes are permuted or random. Reads are not: they skew by popularity, and Priya's viral code is one partition. We don't make the database absorb that. The cache layers in Chapter 9 do.

**Rebalancing.** DynamoDB splits partitions automatically. Cassandra uses consistent hashing with vnodes, so adding a node moves about 1/N of the data ([consistent hashing note](../02-system-design/case-studies/02-consistent-hashing.md)). Sharded Postgres needs either a resharding tool (Vitess resharding workflows) or pre-split logical shards, for example 4,096 logical shards mapped onto 16 hosts, moving logical shards later [Choice].

### The distributed-systems ideas we actually need

Once the data lives on many machines, an interviewer will start pulling on distributed-systems threads. It helps to know which ones this design truly depends on and which it doesn't. Several common topics don't apply here, and saying why shows judgment:

- **Two-phase commit and sagas.** There is no multi-service transaction; a create touches one row.
- **Event sourcing or CQRS as a full pattern.** The link table *is* the state. The click stream is a log, but it isn't the source of truth for links.
- **Vector clocks.** Values are write-once, so there are no concurrent versions to reconcile, except custom aliases, and those are routed to one decision point (Chapter 7).
- **Merkle trees.** Cassandra uses them internally for anti-entropy repair; our logic doesn't.

What we do need are partitioning, replication with quorums, and consensus for the ID allocator. Let's take them in that order.

### Partitioning with consistent hashing

Start with the obvious way to spread keys over N nodes: `hash(code) mod N`. It works until N changes. Add one cache or database node, and almost every key now maps to a different node, so nearly everything is invalidated at once.

**Consistent hashing** fixes this. Picture a ring. Both nodes and keys are hashed onto it, and a key belongs to the next node clockwise. Each physical node owns many virtual nodes (vnodes) spread around the ring, which evens out the load. When we add a node, only the keys between it and its neighbor move, about 1/N of the keys. The full treatment is in the [consistent hashing note](../02-system-design/case-studies/02-consistent-hashing.md).

Where does this show up in our system? The Cassandra token ring, and client-side sharding over Memcached if we used it. Two common products work differently, and interviewers like to check:

- **Redis Cluster does not use a ring.** It uses 16,384 fixed hash slots, `CRC16(key) mod 16384`, assigned to primaries; resharding moves slots [Fact].
- **DynamoDB** partitions by a hash of the partition key and splits partitions automatically [Fact].

There is also an alternative to the ring: **rendezvous (HRW) hashing**. For each key, score every node with `hash(key, node)` and pick the highest score. There's no ring and no vnodes, and movement on membership change is perfectly minimal. The cost is O(N) work per lookup, which is fine for tens of nodes. It's useful for choosing which L1-cache replica or which edge PoP handles a key [Inferred].

**Failure.** When a node dies, its ranges are served by replicas, the next nodes on the ring. Recovery is hinted handoff first, then repair.

### Replication and quorums

Each piece of data lives on several machines so we survive failures. There are two broad ways to keep those copies in step, and our system uses both.

#### Leader-based replication

Postgres, MySQL and the `id_ranges` store use one primary that takes writes and ships its WAL to replicas. Async replicas can lag. On failover, writes that weren't shipped yet are lost.

That loss matters a lot for us, in one specific place. Suppose the `id_ranges` primary acknowledges "block 5,000,000–5,099,999" to a Link Service instance and then fails before replicating. The promoted replica still thinks that block is free and hands it out again. Two instances now issue the same codes: **duplicate codes**. The fix is synchronous replication (or a consensus store) for `id_ranges`, with the conditional put on the link table as a backstop. This table gets about 0.04 writes a second, so synchronous replication costs nothing.

#### Leaderless quorums

Dynamo-style stores such as Cassandra work differently. Each key has RF replicas. A write succeeds after W replicas acknowledge it, and a read consults R replicas. If **R + W > RF**, every read set overlaps every write set, so a read sees the latest acknowledged write [Fact, with caveats: sloppy quorums and hinted handoff weaken it].

With RF = 3, `QUORUM` writes (W = 2) plus `QUORUM` reads (R = 2) overlap, because 2 + 2 > 3. `ONE`/`ONE` is fast but may read stale data.

Here's how we set it for our workload:

- **Writes at `LOCAL_QUORUM`**, so they are durable within the region.
- **Redirect reads at `ONE` or `LOCAL_ONE`.** This is safe because a stale read can only miss a brand-new row. It can never return a wrong value, since values are immutable.
- **Creator read-your-writes** uses `LOCAL_QUORUM` reads for very new codes.

Uniqueness needs care in Cassandra. A conditional insert (`INSERT … IF NOT EXISTS`) is a lightweight transaction that uses Paxos, costing about 4 round trips, much slower than a normal write [Fact]. That's fine for custom aliases, which are rare. For generated codes, uniqueness already comes from the allocator, so a plain write suffices [Choice].

Replicas drift apart over time, so stores run **anti-entropy**: read repair fixes divergent replicas when they are read, and scheduled repair uses Merkle trees to find differences and stream them.

> **Interviewer might ask:** "Your redirect reads at consistency ONE. Can a user get the wrong URL?" No. The worst case is a brief "not found" for a row that hasn't replicated yet, because a code's value never changes and codes are never reused.

### Consensus for the ID allocator

The allocator has one job that must never fail: never hand out the same block twice, even across a failover. Formally, that's a **linearizable compare-and-swap** on one counter. There are three reasonable ways to get it.

- **A single SQL row** updated with `UPDATE … RETURNING` on a synchronously replicated primary.
- **A DynamoDB item** updated with a condition (`next_value = :expected`), which is a CAS [Fact: conditional writes are atomic per item].
- **etcd or ZooKeeper**, which use Raft or ZAB to replicate a log to a majority before committing. A majority (2 of 3, or 3 of 5) must agree, so a minority partition cannot issue blocks, and there is no split brain [Fact].

How does Raft guarantee this? In one paragraph: nodes elect a leader for a numbered **term**, which needs a majority vote. The leader appends entries to its log and replicates them; an entry is committed once a majority has it. A new leader must have all committed entries, because voters refuse candidates whose logs are less up to date. So a committed "block 5M issued" survives the failure of any minority of nodes.

> **Interviewer might ask:** "Paxos or Raft?" Same safety goal: agreement on a sequence of values by majority. Raft is structured for understandability, with a strong leader and explicit log matching. Don't claim one is faster in general.

**Fencing tokens.** If allocator leadership used a lease or a lock, a paused old leader could wake up and hand out a block it no longer owns. Fencing means every grant carries a monotonically increasing token (for example the Raft term or a version), and the store rejects writes with an older token. With a CAS on the counter itself, we get this for free: the counter value *is* the fence, and a stale node's CAS simply fails.

**Recovery.** If the allocator is unavailable, Link Service nodes keep serving from their current block plus the prefetched one, which is about 2 × 7 minutes at peak per instance. Alarm long before that runs out.

### The consistency model, one operation at a time

Sooner or later the interviewer asks, "Is this AP or CP?" That is the wrong question. Different operations need different guarantees, so we choose per operation (the same conclusion as the Q&A in [design.md](../02-system-design/url-shortener-sde3/design.md)). Walk through Priya's day.

When Priya creates a link, **assigning the code** must be linearizably unique. We get that from disjoint leased blocks plus a conditional put (a CAS on absence). If she **claims a custom alias**, that is also linearizable, with a single decision point: a conditional put in the alias's home region.

When her followers click, the **redirect read** is only eventually consistent. The worst case is "not found yet," a brief 404, never a wrong target. That holds because values are immutable and codes are never reused. **Priya's own first click** needs read-your-writes, so we write through to the cache on create, and on a miss for a code less than 10 seconds old we do a strongly consistent read (an inferred heuristic).

When Trust & Safety **blocks a link**, the write is strong, and propagation is bounded at 60 seconds by purge plus TTLs. Her **stats** are eventual, with a delay of minutes, from stream processing.

Here's the whole model in one place.

| Operation | Guarantee | Mechanism |
|---|---|---|
| Assign a code | **Linearizable uniqueness** | Disjoint leased blocks + conditional put (CAS on absence) |
| Claim a custom alias | Linearizable, single decision point | Conditional put in the alias's home region |
| Redirect read | **Eventual**; worst case is "not found yet" (brief 404), never a wrong target | Immutable values + never reusing codes |
| Creator's first click | Read-your-writes | Write-through to cache; on miss for a code < 10 s old, strongly consistent read (inferred heuristic) |
| Status change (block) | Strong on write; propagation bounded ≤ 60 s | Purge + TTLs |
| Stats | Eventual, minutes | Stream processing |

How does this map onto the famous theorems?

- **CAP** only bites during a network partition. A partitioned region can keep serving redirects (choosing A), because it can't serve a *wrong* answer, only a stale "missing" one. Alias claims choose C: they fail if the alias's home region is unreachable.
- **PACELC** covers the normal case too: even with no partition, we choose latency over consistency on reads. There are no quorum reads on the redirect path.

#### What could go wrong

If we ever allow destination edits (requirement F8 from Chapter 2), "never a wrong target" breaks. A stale cache would then serve the old destination.

> **Interviewer might ask:** "Customers want to change where a link points. What changes?" See Grilling Q14 (Chapter 20).

### Living with the data: indexes, retention, migrations

Choosing a store is the start. Running it for 10 years raises four more questions.

**Index cost.** Every extra index adds write amplification. We keep exactly the primary key, the owner index, and either an expiry index or native TTL. We skip the dedup index unless the product needs it (Chapter 7).

**Retention.** The default is 10 years. Expired and deleted links keep a tombstone (code plus status), so the code is never reissued and the redirect returns 410 Gone instead of 404.

**Archival and tiering** [Inferred]. Links with no clicks for 12+ months can move to a cheaper tier: an object store plus a compact index, or the KV store's infrequent-access storage class (verify availability and pricing). The first click on an archived link is slower, and we promote it back on access.

**Schema migrations.** Use expand, migrate, contract. Add the new attribute as optional, write both old and new, backfill in throttled batches, switch reads, then remove the old one. In a KV store, carry a version attribute `v` and upgrade rows on read ("lazy migration"), plus a background backfill.

**Rebalancing a self-run cluster.** Add nodes, stream data, run repair. Throttle streaming so redirect p99 doesn't move.

### How the data model changes with scale

Putting the versions side by side shows that the model evolves in steps, each forced by a number.

- **Version 1 (up to about 1 TB):** one Postgres table, a sequence or range table, and all indexes in one database.
- **Version 2 (tens of TB):** a KV table partitioned by `code`; the owner index as a GSI or a denormalized table; analytics moved out.
- **Version 3 (100+ TB, multi-region):** a multi-region replicated table, per-region `IdRange` pools, alias ownership with a home region, and a cold tier for dormant links (Chapter 15).

| Scale | Model |
|---|---|
| V1 (≤ 1 TB) | One Postgres table, sequence or range table, all indexes in one DB |
| V2 (tens of TB) | KV table partitioned by `code`; owner index as GSI or denormalized table; analytics moved out |
| V3 (100+ TB, multi-region) | Multi-region replicated table; per-region `IdRange` pools; alias ownership with a home region; cold tier for dormant links |

### Version 2: the shape of the system

Let's draw what we have. Compared with Version 1, there are now six new pieces, each removing a specific bottleneck and each adding some complexity.

```mermaid
flowchart LR
    C["Clients"] --> CDN["CDN"]
    CDN --> LB["Load balancer"]
    LB --> RS["Redirect Service"]
    LB --> LS["Link Service"]
    RS --> R["Redis cluster"]
    RS --> KV[("KV store partitioned by code")]
    LS --> KV
    LS --> ID["ID allocator"]
    RS -.-> K["Event stream"]
    KV -.->|"CDC"| K
    K --> SP["Stream processor"]
    SP --> OLAP[("OLAP")]
    K --> W["Scanner and purge workers"]
```

- **CDN plus Redis** remove the database read QPS and latency problem. They add invalidation, a purge path, and cache races (Chapter 12).
- **Splitting the Redirect and Link services** removes shared failure and shared scaling. It adds a second deployable.
- **A KV store partitioned by `code`** removes the single-primary storage and write ceiling. It adds no joins, an owner index as a GSI or second table, and new operational skills.
- **An ID allocator with leased blocks** replaces a sequence on one database. It adds a small, strongly consistent component.
- **An event stream plus OLAP** handle click analytics. They add stream operations, consumer lag and schema management.
- **CDC-driven workers** (fed by change data capture from the store) close dual-write gaps. They add at-least-once handling.

| New component | Bottleneck it removes | Complexity added |
|---|---|---|
| CDN + Redis | DB read QPS, latency | Invalidation, purge path, cache races (Chapter 12) |
| Split Redirect/Link services | Shared failure and scaling | Two deployables |
| KV store partitioned by `code` | Single-primary storage/write ceiling | No joins; owner index as GSI/second table; new ops skills |
| ID allocator with leased blocks | Sequence on one DB | A small strongly consistent component |
| Event stream + OLAP | Click analytics | Stream ops, consumer lag, schema management |
| CDC-driven workers | Dual-write gaps | At-least-once handling |

### Everything we have built so far

Now let's zoom in from the Version 2 sketch to the full component list. Each component is here because a specific requirement put it here, and it's worth being able to say which one.

Start where a click starts. **DNS** with latency or geo routing (anycast at Version 3) sends clickers to the nearest healthy region or edge, because clickers are global and we promised 99.99 %. The **CDN edge** caches 302 responses for about 60 seconds, absorbs viral keys, terminates TLS near users, and runs the WAF and DDoS protection; that's for the 350k/s peak, hot keys and abuse. An **L7 load balancer** health-checks instances and spreads requests across them and across availability zones, which is what makes stateless horizontal scaling work. The **API gateway**, used only for the management API, handles authentication (API keys or OAuth), per-key quotas and request size limits, because the API is multi-tenant.

Behind them sit the two services. The **Redirect Service** owns the hot path: `code → long_url`, the status and expiry check, emitting the click event, and returning the 302. It is separate so it can scale on its own. The **Link Service** owns the write and management path: validate, allocate a code, conditional insert, aliases, disable and delete, and list. The **ID allocator** hands out ID blocks with `UPDATE … RETURNING` on `id_ranges`, which gives unique codes without coordinating on every write.

Then the data. The **L1 in-process cache** is tiny, with a 1–5 s TTL, for hot keys and viral links. The **L2 Redis cluster** holds `code → {long_url, status, expire_at}` with a long TTL to keep the database off the hot path. The **link store**, a KV store partitioned by `code`, is the source of truth, there for durability and 110 TB.

Finally the asynchronous side. The **event stream** (Kafka or Kinesis style) carries click events and link-lifecycle events, so analytics, purge and scanning are decoupled from the request path. The **stream processor** filters bots, aggregates, and writes to OLAP for the analytics requirement F6. The **OLAP store** holds raw events for 90 days plus aggregates, and serves `/stats`. **Safety Scanner workers** check URLs against threat intel at create time and re-scan periodically, setting `BLOCKED` when needed. The **purge worker** reacts to status changes by deleting the Redis key and calling the CDN purge API, which is how revocation stays within 60 seconds. An optional **expiry sweeper** does physical cleanup if the store has no native TTL.

Here's the whole list in one place.

| Component | Responsibility | Justified by |
|---|---|---|
| DNS (latency/geo routing, anycast at V3) | Send clickers to the nearest healthy region/edge | Global clickers, 99.99 % |
| CDN / edge | Cache 302 responses for ~60 s; absorb viral keys; TLS termination near users; WAF/DDoS | 350k/s peak, hot keys, abuse |
| L7 load balancer | Health checks, spread across instances and AZs | Stateless horizontal scale |
| API gateway (management API only) | AuthN (API keys/OAuth), per-key quotas, request size limits | Multi-tenant API |
| **Redirect Service** | `code → long_url`, status/expiry check, emit click event, return 302 | Hot path, separate scaling |
| **Link Service** | Validate, allocate code, conditional insert, aliases, disable/delete, list | Write/manage path |
| ID allocator | Hands out ID blocks (`UPDATE … RETURNING` on `id_ranges`) | Unique codes without per-write coordination |
| L1 cache (in-process) | Tiny, 1–5 s TTL, hot keys | Viral links |
| L2 cache (Redis cluster) | `code → {long_url, status, expire_at}` with long TTL | Keep DB off the hot path |
| Link store (KV, partitioned by `code`) | Source of truth | Durability, 110 TB |
| Event stream (Kafka/Kinesis-style) | Click events, link-lifecycle events | Decouple analytics, purge, scanning |
| Stream processor | Bot filtering, aggregation, writes to OLAP | Analytics F6 |
| OLAP store | Raw events (90 d) + aggregates | `/stats` |
| Safety Scanner workers | Threat-intel check at create + periodic re-scan; set `BLOCKED` | Abuse |
| Purge worker | On status change: delete Redis key, CDN purge API | Revocation ≤ 60 s |
| Expiry sweeper | Optional; physical cleanup if no native TTL | Retention |

Some things are left out on purpose. There's no object storage, because records are 300 bytes. There's no search index, because there's no search requirement. There's no workflow engine, because there are no multi-step transactions.

And here is the whole architecture as one diagram.

```mermaid
flowchart LR
    U["Clicker browser or bot"] --> DNS["DNS geo routing"]
    C["Creator or API client"] --> DNS
    DNS --> CDN["CDN edge with WAF"]
    CDN -->|"miss on GET /code"| LB["L7 load balancer"]
    CDN -->|"api.short.example"| GW["API gateway auth and quotas"]
    LB --> RS["Redirect Service"]
    GW --> LS["Link Service"]
    RS --> L1["L1 in-process cache"]
    RS --> R["Redis cluster L2"]
    RS --> DB[("Link store KV partitioned by code")]
    RS -.->|"async click event"| K["Event stream"]
    LS --> IDA["ID allocator"]
    IDA --> RNG[("id_ranges table")]
    LS --> DB
    LS --> R
    LS -.->|"link created or status changed"| K
    K --> SP["Stream processor"]
    SP --> OLAP[("OLAP store")]
    K --> SS["Safety scanner"]
    SS --> TI["Threat intel feeds"]
    SS --> DB
    K --> PW["Purge worker"]
    PW --> R
    PW --> CDN
    LS --> OLAP
```

The `LS → OLAP` edge is the `/stats` read path. In production, a small Stats Service may sit in front of the OLAP store.

### Where we are now

- Links live in a KV store partitioned by hash of `code`, with consistent hashing or automatic splits for rebalancing; Postgres remains only where it fits (V1, `id_ranges`).
- The ID allocator is a linearizable CAS on a synchronously replicated or consensus-backed counter, so a failover can't issue the same block twice.
- Consistency is chosen per operation: linearizable for code and alias assignment, eventual for redirects (never a wrong target), read-your-writes for the creator.
- We have the full Version 2 architecture, and every component is tied to a requirement.

One box in that diagram is still a black box: the dotted arrow from the Redirect Service to the event stream. Priya wants to know, minute by minute, how many people clicked, from where, and which of them were bots, and we must answer that at 350,000 clicks a second without adding a millisecond to the redirect. Chapter 11 builds that pipeline.

---


---

## Chapter 11: Counting clicks without slowing anyone down

Priya's link has been live for an hour and it's everywhere. She opens her dashboard and asks the obvious question: "How many people clicked? From which countries? And how many of those were real people, not bots?" She wants the answer minute by minute, because she's deciding whether to boost the post.

That question sounds small. At our scale it's a firehose: 116,000 clicks a second on average and 350,000 a second at peak. And there's a hard rule from Chapter 2. The redirect must stay fast and must never fail because of analytics. So the real problem is this: how do we record every click without slowing down or endangering the redirect that produced it?

### The obvious idea: add one to a counter in the link row

The simplest thing is to keep a `clicks` column on the link and bump it on every redirect:

```sql
UPDATE links SET clicks = clicks + 1 WHERE code = 'aB3xK9q';
```

Walk through what this does to the system. Until now the redirect was a pure read, served mostly from caches (Chapter 9). This one line turns every redirect into a database write. Our 116,000 reads a second become 116,000 writes a second on a store we sized for about 1,160 writes a second.

It gets worse for Priya's link specifically. A viral link is one row on one partition. Every click on it now fights for the same row lock, so the hot key from Chapter 9 becomes a hot *write* key, and the caches can't absorb writes. Contention on that one row slows every redirect for that link, which is exactly the link we most need to be fast. Verdict: no.

### Second try: Redis `INCR` per click, flushed later

A better idea moves the counter into memory. Each redirect sends `INCR clicks:aB3xK9q` to Redis, which is atomic and fast, and a background job flushes totals to durable storage every so often.

This works for one number: total clicks. It breaks down on two fronts. First, Redis is a cache in our design; on a failover, increments that hadn't been replicated or flushed are simply gone. Second, Priya asked for countries, referrers and bot versus human. A single counter has no dimensions, and creating a counter for every combination of link, minute, country and device quickly turns Redis into a badly designed database. So this is fine for total counts only.

### The idea that works: write the click down and count it later

Step back and notice what Priya actually needs. She doesn't need the count *inside* the redirect request. She needs it on a dashboard, a few seconds or a minute later. That gap is our freedom. The redirect can drop a small note, "someone clicked `aB3xK9q` at 10:41:07 from India on mobile," into a buffer and move on. Something else, off the hot path, reads those notes and does the counting.

That "something" is a log-style event stream, Kafka being the well-known example. This is the pick, because it gives us a durable buffer, the ability to replay events, and multiple independent consumers reading the same clicks (stats today, fraud and billing tomorrow).

```mermaid
flowchart LR
    RS["Redirect Service"] -.->|"fire and forget click event"| K["Event stream partitioned by code"]
    CDN["CDN real-time logs"] -.-> K
    K --> SP["Stream processor"]
    SP --> OLAP[("OLAP store")]
    SP --> HLL["Redis HyperLogLog uniques"]
    K --> DLQ["Dead-letter topic"]
    LS["Link Service /stats"] --> OLAP
```

#### How a Kafka-style log works, from first principles

A **topic** is a named stream, say `clicks`. It's split into **partitions**, and each partition is an append-only, ordered log, like a file you only ever add lines to. Each partition is copied to `replication.factor` brokers, so losing one machine doesn't lose data.

A **producer** (our Redirect Service) picks a partition by hashing a key. **Consumers** join a **consumer group**, and the group splits the partitions among its members, so ten partitions and five consumers means two partitions each. Every consumer remembers an **offset** per partition, which is just "I've processed up to line 48,213." If a consumer crashes, another one picks up from the last saved offset. Ordering is guaranteed only within a partition, never across the whole topic [Fact].

#### Choosing the partition key

We key click events on `code`. That puts all of Priya's clicks in one partition, so the consumer that owns that partition sees every click for her link and can aggregate locally, without coordinating with other consumers.

You've probably spotted the catch, because it's the hot key again. A viral link makes a hot partition, and one consumer falls behind while the rest sit idle. The mitigation: when we detect a hot code, key it on `code + random(0..7)` instead. That spreads its clicks over eight partitions, and a downstream step merges the eight partial counts into one.

#### Delivery guarantees: what "every click" really means

Three places can lose or duplicate an event, and we decide each one deliberately.

- **Producer to broker.** The producer uses `acks=all`, which waits until all in-sync replicas have the event, and turns on the idempotent producer so a retried send doesn't create a duplicate [Fact: Kafka config].
- **Broker to consumer.** Consumers are at-least-once. If a consumer processes a batch and crashes before saving its offset, the next consumer reprocesses that batch. So the aggregation either dedups by `event_id` within a window, or accepts a small ± error on counts.
- **Malformed events.** An event that can't be parsed goes to a dead-letter topic (DLQ) for someone to inspect. It does not get retried forever, because one poison message must not block a partition.

The exact producer, topic and consumer settings are in Appendix A.7.

#### Backpressure: the redirect wins

What if the stream is slow or down? The Redirect Service holds events in a producer buffer before sending them. That buffer is bounded. When it fills, we drop events and increment a `click_events_dropped` metric. We never block the redirect to wait for the buffer, because redirect correctness beats analytics completeness [Choice]. The metric tells us how much we lost, so the numbers are honest about their own gaps.

> **Interviewer might ask:** "Customers are now billed per click. Analytics must be exact." Then dropping is no longer acceptable for those links, and you have to define what "exact" means. See Grilling Q11 (Chapter 20).

#### Queue or log?

A natural question is why not a plain queue such as SQS or RabbitMQ. A queue acks each message and deletes it once consumed. That model is fine for task work, like "scan this URL" or "purge this cache key." It's a weaker fit for a replayable, high-volume event log, where we want several consumers to read the same events and want to re-run last Tuesday's events after fixing a bug.

### Filtering out the bots

Priya asked how many *people* clicked. A large share of "clicks" aren't people. When she pastes the link into a chat app, the app fetches it to build a preview card. Crawlers fetch it. Scripts hammer it.

The stream processor tags these events and excludes them from "human clicks," but counts them separately so nothing disappears. Three signals catch most of them:

- known preview bots, identified from user-agent lists;
- requests from datacenter IP ranges;
- `HEAD` requests, which fetch headers without following the link.

### Counting unique clickers

"How many clicks" and "how many different people" are different questions. Storing every visitor ID per link per day to count distinct visitors exactly costs far too much memory.

A HyperLogLog (HLL) answers it approximately. It's a small sketch that estimates how many distinct items it has seen. In Redis, one HLL per `(code, day)` takes about 12 KB and has a standard error of about 0.81 % [Fact: Redis HLL]. We keep these only for links that have stats enabled. The Redis commands are in Appendix A.6.

### Counters under concurrency

Wherever we do keep a counter, whether in Redis, the KV store or the OLAP sink, one rule holds: never do `read count → add 1 → write count`. Two consumers doing that at once both read 100, both write 101, and one click vanishes. This is the classic lost update.

Use an atomic increment instead: `INCRBY` in Redis, or an `ADD` update expression in DynamoDB. Better still, let the stream processor aggregate in memory and write a total per minute. That turns one write per click into one write per link per minute, which is both cheaper and free of contention.

### The clicks we never see: edge-served redirects

Here's a gap that's easy to miss. In Chapter 9 the CDN serves about 60 % of redirects straight from the edge. Those requests never reach our Redirect Service, so it only sees 40 % of clicks. If we count only what the origin sees, Priya's numbers are off by more than half.

We have three options:

1. **Ingest the CDN's real-time logs into the same stream.** Complete counts, but more cost.
2. **Send `max-age=0` for analytics-enabled links**, so every click reaches the origin. Accurate, but more origin load.
3. **Report "origin clicks" only.** Cheapest, but misleading unless clearly labeled.

The recommendation is option 1 for paid links and option 3, clearly labeled, for free links [Choice]. CDN logs are needed anyway for edge-served clicks.

### The messaging decision in one place

Here's the whole comparison, now that each option has been walked through.

| Approach | How | Verdict |
|---|---|---|
| Increment a counter in the link row | `UPDATE links SET clicks = clicks + 1` per click | **No.** Turns a read path into a write path; hot rows on viral links; contention |
| Redis `INCR` per click, flush periodically | Atomic in-memory counters | OK for total counts only; loses data on Redis failover; no dimensions |
| **Log/stream (Kafka-style)** | Append events to a partitioned, replicated log; consumers aggregate | **Pick.** Durable buffer, replay, multiple consumers (stats, fraud, billing) |
| Queue (SQS/RabbitMQ-style) | Per-message ack, delete on consume | Fine for task work (scanning, purge); weaker fit for replayable high-volume event logs |
| CDN logs | Edge writes access logs to object storage or a real-time log stream | Needed anyway for edge-served clicks |

#### What could go wrong

- **Consumer lag.** If consumers fall behind, Priya's stats go stale. Alert on lag.
- **Schema changes.** A changed event format can break consumers. Use a schema registry and allow only additive changes.
- **PII in events.** Raw IP addresses are personal data. Truncate IPs to /24 (IPv4) or /48 (IPv6) before they enter the stream.

### The other events: link created, status changed

Clicks aren't the only thing on the stream. When the Link Service creates a link it must emit `LinkCreated`, so the safety scanner looks at it. When a status changes it must emit `LinkStatusChanged`, so the purge worker clears caches. These events are safety-critical, and they raise a problem that click events don't have.

The obvious code writes the row to the database, then publishes the event. Those are two separate writes to two separate systems, and either can fail on its own. If the DB write succeeds and the publish fails, we get a link that is never scanned, or a block that is never purged. Retrying in a loop doesn't fix this, because the process can crash between the two writes. This is the dual-write problem.

There are two standard fixes.

**The outbox pattern.** In the *same* database transaction that writes the link row, also insert the event into an `outbox` table. Either both rows commit or neither does. A separate relay reads unsent outbox rows, publishes them to the stream, and marks them sent. If the relay crashes after publishing but before marking, it publishes again, so delivery is at-least-once and consumers must be idempotent.

**Change data capture (CDC).** Skip the extra table and read the database's own change log, then publish that. Examples are Postgres logical replication via Debezium, DynamoDB Streams, and Cassandra CDC. There's no dual write at all, and ordering per key is preserved [Fact: DynamoDB Streams orders changes per item].

Our choice is CDC from the link table at Version 2 and beyond (DynamoDB Streams-style), and the outbox at Version 1 on Postgres [Choice]. Either way, the purge and scan consumers are idempotent, which is easy here: deleting a cache key twice is harmless.

> **Interviewer might ask:** "The event stream is down for 2 hours. What's broken besides analytics?" Scanning and purges stop too, so takedowns rely on TTLs. See Grilling Q22 (Chapter 20).

### Where we are now

- Clicks leave the redirect as fire-and-forget events on a partitioned, replicated log keyed by `code`, with hot codes salted across eight partitions.
- A stream processor filters bots, dedups at-least-once delivery, aggregates per minute with atomic writes, estimates uniques with HyperLogLog, and writes to an OLAP store; CDN logs fill the edge gap for paid links.
- When the stream is overloaded, we drop events and count the drops; the redirect never waits.
- Link changes reach the stream without dual writes: outbox at Version 1, CDC at Version 2.

Priya's dashboard now shows the campaign climbing. But her sale ends Sunday at midnight, and on Monday morning that link should stop working. Chapter 12 is about links that die, whether they expire, get deleted, or get taken down for phishing.

---

## Chapter 12: Links that die: expiry, deletion, takedown

Sunday, 23:59:59. Priya created `aB3xK9q` with `expire_at` set to the end of her sale. At midnight one second later, a shopper in Mumbai clicks it from an old tweet. What should happen? The shopper should get a `410 Gone`, not a redirect to a sale that no longer exists. And the code `aB3xK9q` should never, ever point anywhere else.

This chapter covers three ways a link dies. It can expire on schedule, its owner can delete or disable it, or Trust & Safety (T&S) can block it because it turned out to be phishing. They look similar, but the third one has a deadline measured in seconds, and that's where the interesting races live.

### Expiry: who notices that midnight passed?

The obvious idea is to let the database delete expired rows for us. DynamoDB has native TTL, Cassandra has `USING TTL`. Set the TTL to `expire_at` and walk away.

The problem is timing. Native TTL deletion is lazy. DynamoDB deletes expired items in the background, and that can take days (verify current wording). For those days the row is still there, and a redirect that only asks "does this row exist?" happily sends the Mumbai shopper to the dead sale. Caches make it worse: Redis may hold the entry for up to 24 hours regardless of what the database did.

So the source of truth has to be a **read-time check**. Every read path, whether it's an L1 hit, a Redis hit or a database read, compares `expire_at` with the current time and returns 410 if it has passed. This is exact and costs nothing, because `expire_at` is already in the cached value. The one discipline it demands is that it must be on *every* path; a single code path that forgets the check serves expired links.

Physical cleanup is then a separate, unhurried job. We have two ways to do it:

- **Native TTL**, set to `expire_at` plus a 30-day grace period, so the store removes old rows in the background.
- **A sweeper job** that scans an index on `expire_at < now` in batches. It gives us control over the delete rate, but needs that index (access pattern A8 in Chapter 5).

We also align Redis TTLs: when we cache a link, its cache TTL is no longer than the time left until it expires. That avoids serving it from cache past expiry, but the read-time check is still needed, because clocks and TTLs are approximate.

> **Interviewer might ask:** "Your Redirect Service checks `expire_at < now`. Servers' clocks differ by 2 seconds. Problem?" For expiry itself, 2 seconds rarely matters; the hidden dependency is in last-writer-wins replication. See Grilling Q13 (Chapter 20).

#### Why we never reuse a code

Once `aB3xK9q` expires, couldn't we hand it to the next person who creates a link? We could, and we shouldn't. We **tombstone the code forever** [Choice].

The reason [Inferred]: a reused code inherits everything that still points at the old one. Some browsers may hold a cached 301 for it. People have bookmarked it. Priya's code might be printed on a QR code on a poster in a shop window, and search engines have indexed it. If we reassign it, all of those now silently lead to a new, unrelated destination, possibly a malicious one. And we don't need the space: Chapter 3 showed that after 10 years the keyspace is only about 10 % full, so reuse buys us nothing.

#### What could go wrong: the midnight tombstone pile-up

Campaigns end at round times. Imagine millions of links all expiring at exactly midnight on a Cassandra-backed store. In Cassandra, a TTL expiry doesn't remove data immediately; it creates a tombstone, a marker that reads must scan past until compaction purges it. Millions of tombstones appearing at once means read latency spikes on the affected partitions.

The mitigations are to spread the TTLs (add jitter so they don't all land on the same second) and to tune `gc_grace_seconds` together with the repair cadence. Grilling Q15 (Chapter 20) takes this further.

#### The expiry decision in one place

| Approach | How | Trade-off |
|---|---|---|
| Read-time check | Compare `expire_at` on every read (cache hit or DB) | Exact; costs nothing; must be on every path |
| Native TTL (DynamoDB TTL, Cassandra `USING TTL`) | Store deletes in the background | Lazy (DynamoDB: days; verify) and Cassandra TTL creates tombstones |
| Sweeper job | Scan `expire_at < now` index in batches | Control over rate; needs an index |
| Redis TTL alignment | Cache TTL ≤ time to expiry | Avoids serving from cache past expiry, but read check still needed |

**Recommendation [Choice]:** the read-time check is the source of truth; native TTL (expiry + 30-day grace) or a throttled sweeper does the physical cleanup; and the code is tombstoned forever.

### Deletion and disabling: the owner changes their mind

Now suppose Priya made a second link with a typo in the destination. She wants it gone. Chapter 4 already decided that delete is a soft delete: the row stays with `status = DELETED`, the redirect returns 410, and the code is never reissued, for the same reasons as expiry.

She might also just *pause* a link, setting `status = DISABLED`, and turn it back on later. Disable and delete use the same machinery as a takedown, which we look at next. The only differences are who is allowed to do it and how fast it must take effect.

### Takedown: a phishing link must die in seconds

Here's the scene that drives this chapter's hardest design. Someone uses our service to shorten `evil.example/login`, a fake bank login page, and mass-emails it. Our domain is trusted, so the emails get through. People are typing their passwords in right now. A T&S analyst gets the report and blocks the link. Every second it keeps redirecting, more people are phished.

Remember how many places a redirect can be answered from (Chapter 9): the browser's cache, the CDN edge, the L1 in-process cache, Redis, and finally the database. Blocking the link in the database changes only the last of those. The takedown flow has to reach all of them.

1. T&S (or the owner) calls `PATCH status=BLOCKED`.
2. The Link Service conditionally updates `status` in the database. This is a strong write.
3. The database change emits `LinkStatusChanged` onto the stream (via CDC or the outbox, Chapter 11).
4. The purge worker deletes `link:{code}` in Redis and calls the CDN purge API for `/{code}`.
5. L1 caches expire on their own within 5 seconds or less. The worst-case visibility is max(CDN TTL, L1 TTL, purge pipeline lag). That's about 60 seconds if the purge fails, and seconds if it succeeds.
6. Browsers that cached the 302 (only if `max-age` allowed it) may still redirect for up to 60 seconds. A 301 would be cached indefinitely by some browsers, which is why the default is 302 (Chapter 8).

```mermaid
sequenceDiagram
    participant TS as T and S analyst
    participant LS as Link Service
    participant DB as Link store
    participant K as Event stream
    participant PW as Purge worker
    participant R as Redis
    participant CDN as CDN edge
    TS->>LS: PATCH status=BLOCKED
    LS->>DB: conditional update status
    DB-->>K: LinkStatusChanged
    K->>PW: consume event
    PW->>R: delete Redis key for code
    PW->>CDN: purge /code
    Note over R,CDN: L1 expires within 5 s and browsers within max-age
```

> **Interviewer might ask:** "Legal requires takedowns visible globally within 5 seconds." Purge alone can't promise that. Separate caching the mapping from checking revocation. See Grilling Q12 (Chapter 20).

> **Interviewer might ask:** "The stream is down. Does the takedown still work?" Not if purge rides only on the stream. T&S blocks should also call the purge worker synchronously, with the stream as the backup. See Grilling Q22 (Chapter 20).

That flow looks complete, but two races hide inside it.

### Race 1: the stale cache refill

Here's a timeline that actually happens. A redirect request, call it R1, arrives for the phishing code `aB3` just as T&S blocks it.

```text
t0 Redirect R1: cache miss for 'aB3' -> reads replica (lagging): status ACTIVE
t1 T&S: DB status=BLOCKED; purge worker deletes Redis key
t2 R1: SET link:aB3 = ACTIVE  (stale value written after the purge)
```

Walk through it slowly. At t0, R1 misses Redis and reads from a replica that hasn't caught up yet, so it sees `ACTIVE`. At t1, the block commits and the purge worker dutifully deletes the Redis key. At t2, R1 finishes and does what cache-aside always does on a miss: it writes what it read back into the cache. The purge already happened, so nothing will remove this stale entry. The stale `ACTIVE` value now lives for up to 24 hours, and the phishing link keeps working.

This is the classic cache-aside race. Our links are immutable, so for most fields it can't happen; it only matters for status changes. That's why the window is acceptable in general, but it must still be closed for takedowns. There are three fixes.

**Fix A: versioned values [Choice].** Each row carries a `version` number, and the cache stores it alongside the value. Refills go through a Lua script that says "SET only if the key is absent, or the cached version is older than the one I'm writing." The purge no longer deletes the key. It writes a tombstone with the new version, for example `BLOCKED v=2` with a short TTL. Now replay the timeline: at t2, R1 tries to write `ACTIVE v=1`, the script sees `v=2` already there, and the late refill loses.

**Fix B: delayed double delete.** Delete the key, then delete it again after about one replica lag, say 2 seconds. Most stale refills land inside that window and get wiped by the second delete. It's cheaper, but probabilistic: a refill slower than 2 seconds still wins.

**Fix C: refill only from strongly consistent reads.** If a cache miss always reads the leader, it can never see a stale status. The cost is about 2× read units on misses (DynamoDB pricing; verify).

We pick Fix A, because it closes the race deterministically and costs only a version field and a short script. The Redis commands for versioned entries are in Appendix A.6, and the conditional write is in Appendix A.4.

### Race 2: the owner versus Trust & Safety

The second race is between two people who both have the right to change `status`. Suppose Priya's link had been flagged. Priya sets her link to `DISABLED` while, at the same moment, T&S sets it to `BLOCKED`. Later Priya clicks "re-enable." If re-enabling simply writes `ACTIVE`, she has just undone a T&S block, without even knowing it was there.

The fix is to treat `status` as a small state machine with precedence, and to enforce the allowed transitions in the write itself. `BLOCKED` can only be cleared by T&S. The owner's re-enable is a conditional update that only succeeds from the state the owner controls:

```sql
SET status = ACTIVE WHERE status = DISABLED   -- owner path
```

If T&S got there first, the row is `BLOCKED`, the condition fails, and Priya's request is rejected. Optimistic concurrency via `version` covers the remaining cases, where two writers race on the same starting state.

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> DISABLED: owner disables
    DISABLED --> ACTIVE: owner re-enables
    ACTIVE --> BLOCKED: T and S or scanner
    DISABLED --> BLOCKED: T and S or scanner
    BLOCKED --> ACTIVE: T and S appeal approved
    ACTIVE --> EXPIRED: expire_at passed
    DISABLED --> EXPIRED: expire_at passed
    ACTIVE --> DELETED: owner deletes
    DISABLED --> DELETED: owner deletes
    EXPIRED --> [*]
    DELETED --> [*]
```

Two details in that diagram matter. `EXPIRED` is computed at read time from `expire_at`, so it isn't necessarily stored. `DELETED` keeps a tombstone, and the code is never reissued.

### Catching the phishing link before anyone reports it

So far T&S found the phishing link because someone reported it. Better to catch it ourselves. Where should that check run?

The obvious place is on create: when someone submits `evil.example/login`, call an external URL-reputation API and refuse if it's bad. Walk through the cost. That call adds 50–300 ms to every create, depending on the provider. Worse, when the provider is down, creates fail. And the check is only as good as the moment it runs. A site that's clean at create can be compromised next week, or can start redirecting onward to something malicious.

So we split abuse checking by what each layer is good at:

- **A local denylist snapshot, synced every few minutes, checked synchronously on every create.** It costs microseconds and catches known-bad domains only. Sync, always.
- **An external reputation API on create**, only with a short timeout and failing open to the async path. Good coverage at creation time, but we never let it block creates for long.
- **An async deep scan right after create.** It adds nothing to create latency and can afford the expensive tools: reputation APIs, a sandboxed fetch of the page, ML. It's triggered by the `LinkCreated` event from Chapter 11. Async, always.
- **Periodic re-scans of active links**, prioritized by click volume. These catch URLs that turn malicious later (compromised sites, redirect chains). Yes, and Priya's viral link gets re-scanned more often than a link with three clicks.
- **A click-time check**, which is the freshest of all but sits on the hot path. We do it only by reading the cached status flag, never with a live API call.

Every one of these layers enforces through the same mechanism: it sets `status` or a flag on the link, and the redirect path reads it. That's why the takedown flow above matters so much; it's the enforcement path for all of them.

Here's the comparison in one place.

| Approach | Latency | Coverage | Verdict |
|---|---|---|---|
| Synchronous call to an external reputation API on create | +50–300 ms (provider-dependent); create fails when provider is down | Good at creation time | Use only with a short timeout + fail-open-to-async |
| Local denylist snapshot (synced every few minutes) | ~µs | Known-bad domains only | **Sync, always** |
| Async deep scan after create | 0 on create | Reputation APIs, sandboxed fetch, ML | **Async, always** |
| Periodic re-scan of active links | 0 | Catches URLs that turn malicious later (compromised sites, redirect chains) | **Yes, prioritized by click volume** |
| Click-time check | +latency on hot path | Freshest | Only via the cached status flag, never a live API call |

**Recommendation [Choice]:** a sync local denylist, plus an async deep scan, plus periodic re-scans, with enforcement via `status` and flags read on the redirect path. Chapter 13 covers the attackers this defends against.

### Where we are now

- Expiry is a read-time check on every path; physical cleanup is lazy (native TTL with a 30-day grace, or a throttled sweeper); codes are tombstoned and never reused.
- Takedown reaches every cache layer through a status change, a stream event and a purge worker; worst case about 60 seconds if purge fails, seconds if it succeeds.
- Versioned cache values with a tombstone on purge defeat the stale-refill race; a status state machine with conditional updates keeps an owner from undoing a T&S block.
- Abuse checks are split: a microsecond denylist on create, deep scans and click-weighted re-scans off the hot path.

The scanner caught one phishing link. But the person behind it won't stop at one, and they aren't the only adversary. Some will scan our keyspace for private links, some will create millions of spam links, and some will aim our own scanner at our internal network. Chapter 13 meets them one at a time.

---

## Chapter 13: Bad actors

Up to now our users have been friendly: Priya creating links, shoppers clicking them. A URL shortener also attracts people who want to misuse exactly the properties that make it useful. Our domain is trusted, our codes are short, creation is cheap, and our scanner fetches any URL we're given. Each of those is an attack surface.

We'll meet the attackers as characters, see which part of the design each one exploits, and build the defense. Then we'll look at the rate limiting that several of the defenses rely on, and finish with the baseline controls every service like this needs.

### The phisher: laundering a bad URL through a good domain

We met this one in Chapter 12. The phisher shortens `evil.example/login` and emails it out. The trick is that email filters and users trust `short.example`, so the short link carries our reputation, not the attacker's. We become the laundering step.

The defense is the layered scanning from Chapter 12: a sync denylist, an async reputation scan, and re-scans. Links that look suspicious but aren't confirmed bad get an interstitial warning page instead of a direct redirect. Confirmed bad links get a fast takedown, 60 seconds or less. A report button lets anyone flag a link, and we share our block signals with the threat-intel provider feeds, so other services learn from what we catch.

#### The patient phisher: clean today, malicious tomorrow

A smarter phisher knows we scan at create. So they shorten a page that is genuinely clean, wait for it to pass, and then swap the page's content, or make it redirect onward to the real attack. This is a time-of-check versus time-of-use attack: the thing we checked isn't the thing users get.

The defenses: periodic re-scans weighted by clicks, so a link that suddenly gets popular gets looked at again; a sandboxed scanner that follows redirect chains to their end instead of trusting the first hop; and the click-time check of the cached status, so a block takes effect on the very next click.

#### The loop builder

A related trick chains short links: `short/a → short/b → short/a`, or a chain through several other shorteners to hide the final destination. We reject our own domain as a destination at create time, and the scanner limits chain depth and blocks loops.

#### The OAuth hop

Some attackers use a trusted short domain as a hop in an OAuth `redirect_uri`, hoping a sloppy identity provider allowlists it. We document that our domain is not a safe redirect target, and show an interstitial for links pointing at OAuth endpoints [Inferred].

### The scanner: hunting for private links

The second character doesn't create anything. They run a bot that requests random codes, `short.example/Qz81mPa`, `short.example/Lk02nVb`, and so on, and keeps the ones that don't 404. Some people shorten links to shared documents or private pages and assume nobody can find them. This is keyspace scanning.

Think about the numbers from Chapter 3. At 10 % fill, one random 7-character guess in ten hits a real link. That's a lot of discovered links for a bot sending thousands of requests a second. Negative caching from Chapter 9 barely helps, because random codes are mostly unique and each one is asked once.

The defenses stack:

- Codes are non-enumerable, so there's no "next code" to walk to (Chapter 6).
- 404s are rate-limited per IP, using a sliding window (explained below).
- After N 404s, the CDN's WAF challenges the client with a CAPTCHA.
- For genuinely sensitive links, an "unlisted" option issues long codes.

> **Interviewer might ask:** "A botnet sends 50k rps of random 7-char codes. What breaks?" See Grilling Q8 (Chapter 20), including what to do when the botnet spreads across a million residential IPs.

#### The volume spy: enumeration through creation

A competitor creates two links a minute apart and compares the codes. With a plain counter, `aB3xK9q` and `aB3xK9s` would reveal how many links we created in between, and predict the next code. Our permutation (Chapter 6) hides the order, so codes reveal nothing about time or count.

> **Interviewer might ask:** "Your permutation key leaked in a public repo. Impact and response?" See Grilling Q9 (Chapter 20).

### The spammer: millions of links from a bot farm

The third character wants volume. Bot farms create millions of links, to spread spam, to exhaust our create capacity, or just to burn our quotas. The defenses are about making creation cost something for unknown creators: per-IP and per-account limits, CAPTCHA, email verification, reputation scoring of creators, and bulk create only for verified tenants.

Two cousins of the spammer target other things:

- **The squatter.** They register aliases like `paypal-login` or `apple-support` to impersonate brands. We keep a reserved and trademark list, send brand-like aliases to manual review, and normalize homoglyphs, so `pаypal` with a Cyrillic "а" counts as `paypal`.
- **The click fraudster.** They run bots that click links to inflate stats, perhaps to make a campaign look successful. Chapter 11's bot filtering handles this: we keep human and bot counts separate and run anomaly detection on click patterns.

### The SSRF attacker: turning our scanner against us

This one is the most dangerous, because it targets the one component that does something risky on purpose. Our scanner fetches attacker-chosen URLs. So the attacker submits `http://169.254.169.254/…`, the cloud metadata endpoint, hoping our scanner fetches it from inside our network and leaks credentials. Or they use a public DNS name that resolves to an internal IP, which slips past a check on the hostname. This is server-side request forgery (SSRF).

The cleverest version is DNS rebinding. The name resolves to a public IP when we validate it, and to an internal IP a moment later when we connect. That's why the defenses are:

- The scanner runs in an isolated network with egress only to the internet.
- It resolves DNS itself and blocks private ranges **at connect time**, on the IP it's actually connecting to. Checking at connect time is what defeats DNS rebinding.
- No credentials exist in the scanner's environment, so even a successful SSRF finds nothing to steal.

Treat the scanner like untrusted code. Isolate it accordingly.

### The quieter web attacks

Three more attacks target the HTTP layer rather than our business logic.

- **Cache poisoning.** Host-header tricks or unkeyed headers make the CDN cache a wrong response, which then gets served to everyone. Make the cache key host + path only, strip the query from the key unless it's needed, normalize the host, and don't vary on untrusted headers.
- **Header injection.** A URL containing CR/LF characters can inject extra headers into our `Location` response. Reject control characters at create, and serialize `Location` with a proper HTTP library instead of string concatenation.
- **XSS on the interstitial or preview page.** We render the destination URL and its title on our own pages. Escape all output and set a strict CSP on our pages.

### All the attacks in one place

| Attack | How it exploits the design | Mitigation |
|---|---|---|
| **Phishing / malware laundering** | Attacker hides `evil.example/login` behind our trusted domain; email filters trust the short domain | Sync denylist + async reputation scan + re-scan; interstitial for suspicious; fast takedown (≤ 60 s); report button; share block signals with provider feeds |
| **Time-of-check vs time-of-use** | Destination is clean at create, turns malicious later (or redirects onward) | Periodic re-scan weighted by clicks; follow redirect chains in the sandboxed scanner; click-time check of cached status |
| **Keyspace scanning** | Bots request random codes to discover private links | Non-enumerable codes; 404-rate limits; CAPTCHA/WAF challenge after N 404s; unlisted option with long codes |
| **Enumeration through creation** | Create two links, compare codes to infer volume or next code | Permutation hides order; codes reveal nothing about time or count |
| **Redirect loops / chains** | `short/a → short/b → short/a` or chains through other shorteners | Reject own domain at create; scanner limits chain depth and blocks loops |
| **SSRF via preview/scanner** | Destination `http://169.254.169.254/…` or a public DNS name that resolves to an internal IP | Scanner runs in an isolated network with egress only to the internet; resolve DNS and block private ranges **at connect time** (defeats DNS rebinding); no credentials in the scanner environment |
| **Open redirect abuse in OAuth flows** | Attackers use a trusted short domain as a `redirect_uri` hop | Document that our domain is not a safe redirect target; interstitial for links pointing at OAuth endpoints [Inferred] |
| **Spam creation / quota exhaustion** | Bot farms create millions of links | Per-IP/account limits, CAPTCHA, email verification, reputation scoring of creators, bulk-create only for verified tenants |
| **Alias squatting / brand impersonation** | Register `paypal-login`, `apple-support` | Reserved and trademark list; manual review for brand-like aliases; homoglyph normalization |
| **Click fraud / analytics inflation** | Bots click to inflate stats | Bot filtering, separate human vs bot counts, anomaly detection |
| **Cache poisoning** | Host-header tricks or unkeyed headers make the CDN cache a wrong response | Cache key = host + path only; strip query from key unless needed; normalize host; don't vary on untrusted headers |
| **Header injection** | URL with CR/LF injected into `Location` | Reject control characters; serialize `Location` with a proper HTTP library |
| **XSS on interstitial/preview** | Destination URL or title rendered unescaped | Escape output; strict CSP on our pages |

### Rate limiting, from first principles

Several defenses above say "rate-limit it": creates per API key, creates per IP, 404s per IP, and our own outbound calls to threat-intel APIs. Those are different jobs, and they want different algorithms. The [rate limiter case](../02-system-design/case-studies/01-rate-limiter.md) covers this topic in full; here we cover only what matters for a URL shortener.

#### Fixed window: the obvious idea

Count requests per client per minute bucket. If the count for 10:41 passes the limit, reject until 10:42. It's one counter and one expiry.

Where it breaks is at the window edges. Take a limit of 100 a minute, as an example. A client sends 100 requests at 10:41:59 and another 100 at 10:42:00. Both windows are within the limit, yet the client sent 200 requests in two seconds, double the intended rate. Fixed windows are too bursty at window edges.

#### Sliding window counter: smoothing the edge

The sliding window counter fixes that cheaply. Keep the counts for the current window and the previous one, and weight the previous count by how much of it still overlaps the last 60 seconds. Fifteen seconds into the current minute, the estimate is the current count plus 75 % of the previous minute's count. The burst at the edge now counts against both windows, and we still store only two numbers per client.

This is what we use for the 404-rate limit per IP on the redirect path, our scanner defense. It's smooth enough that a scanner can't game window boundaries, and cheap enough to run on every 404.

#### Token bucket: allowing honest bursts

For the create API, smoothness is the wrong goal. A bulk tenant might legitimately upload, say, 500 links at once and then goes quiet. A token bucket fits that shape. Picture a bucket of capacity B that refills at r tokens a second. Each request takes one token; if the bucket is empty, the request is rejected with 429. A full bucket allows a burst of up to B requests, while the refill rate caps the sustained rate at r.

We use it for the create API, per API key: short bursts for bulk tenants, with a sustained cap.

#### Leaky bucket: smoothing what we send

The last case is outbound. Threat-intel APIs that our scanner calls have strict quotas, and exceeding them gets us throttled or cut off. A leaky bucket puts requests in a queue that drains at a constant rate, however bursty the arrivals. That's exactly what we want for smoothing outbound calls to threat-intel APIs.

#### Running a limiter across 40 instances

A limit per API key has to hold across every instance of the service, not per instance. There are two ways to do it:

- **Shared counters in Redis**, using `INCR` + `EXPIRE` for window counters, or a Lua script for a token bucket so the read-refill-take step is atomic. See Appendix A.6.
- **A local approximate limiter per instance**, where each instance enforces the limit divided by the instance count. Use it when exactness doesn't matter and Redis latency does [Inferred].

Here's the summary.

| Algorithm | Mechanism | Use here |
|---|---|---|
| Token bucket | Bucket of capacity B refills at r tokens/s; request takes 1 token | Create API per key: allows short bursts (bulk tenant) with a sustained cap |
| Leaky bucket | Queue drains at constant rate | Smoothing outbound calls to threat-intel APIs that have strict quotas |
| Fixed window | Count per minute bucket | Too bursty at window edges |
| Sliding window counter | Weighted current + previous window | 404-rate limit per IP on the redirect path (scanner defense) |

### The baseline every service needs

The attacks above are specific to URL shorteners. Underneath them sits a set of standard controls that any production service needs, and an interviewer expects you to name them briefly.

**Who are you, and what may you do?** The management API authenticates with API keys or OAuth tokens. API keys are hashed at rest, prefix-identifiable so a leaked key can be traced, and rotatable. The redirect itself is public. Authorization is owner-only for get, list, disable and stats; only the T&S role can block or unblock. The owner id always comes from the token, never from the request body, and we return 404 for someone else's private metadata, so we don't confirm that it exists.

**Protecting data.** TLS everywhere, HSTS on both domains, and TLS between services too. At rest, use the store's native encryption with KMS-managed keys, and a separate key for the permutation secret. Secrets (the permutation key, the API key pepper, provider API keys) live in a secret manager, get rotated, and never appear in logs.

**Validating input.** Parse URLs strictly. Allow only the http and https schemes, cap length at 2 KB, and apply IDNA handling. Reject credentials embedded in the URL, our own domain, and private, loopback and link-local IPs.

**Absorbing floods.** Rate limits as above: a token bucket per API key, limits per IP for anonymous creates, and a sliding window on 404s per IP. For DDoS, the CDN and WAF absorb L3, L4 and L7 floods, and the origin accepts traffic only from CDN IP ranges, so nobody can go around the edge.

**Accountability and fairness.** Every status change and alias claim goes into an audit log: actor, time, before and after, and reason, in an immutable store. Tenants are isolated with per-tenant quotas and owner index buckets, so a noisy tenant can't exhaust the shared create capacity.

**Privacy.** IPs are truncated before analytics (Chapter 11), raw events have retention limits, and a data-deletion request removes the analytics for that user's links and can disable the links.

> **Interviewer might ask:** "A user requests deletion of all their data under GDPR. Their links are printed on 10,000 flyers." See Grilling Q19 (Chapter 20).

Here's the same list as a table.

| Area | Control |
|---|---|
| Authentication | API keys (hashed at rest, prefix-identifiable, rotatable) or OAuth tokens for the management API. Redirect is public. |
| Authorization | Owner-only for get/list/disable/stats; T&S role for block/unblock; owner id from token only; return 404 for others' private metadata |
| Encryption in transit | TLS everywhere; HSTS on both domains; TLS between services |
| Encryption at rest | Store-native encryption with KMS-managed keys; separate key for permutation secret |
| Secrets | Permutation key, API key pepper, provider API keys in a secret manager; rotated; never in logs |
| Input validation | Strict URL parse; scheme allowlist (http/https); length ≤ 2 KB; IDNA; reject credentials in URL, own domain, private/loopback/link-local IPs |
| Rate limiting | Token bucket per API key; per IP for anonymous create; sliding window on 404s per IP |
| DDoS | CDN/WAF absorbs L3/L4/L7 floods; origin accepts traffic only from CDN IP ranges |
| Audit logs | Every status change and alias claim: actor, time, before/after, reason; immutable store |
| Tenant isolation | Per-tenant quotas; owner index buckets; noisy tenants can't exhaust shared create capacity |
| Privacy | IPs truncated before analytics; retention limits on raw events; data-deletion requests remove a user's links' analytics and can disable links |

### Two things to say out loud in the interview

First, **obscurity is not authorization.** An unguessable code does not make a link private. Codes leak through logs, referrers and screenshots [Inferred]. If content must be private, the destination must authenticate.

Second, **the scanner is the most dangerous component**, because it fetches attacker-chosen URLs. Isolate it like untrusted code.

### Where we are now

- Each attacker maps to a defense: layered scanning and fast takedown for phishers, non-enumerable codes and 404 limits for scanners, creation friction for spammers, and an isolated scanner with connect-time IP checks against SSRF.
- Rate limiting uses the right algorithm per job: token bucket for creates, sliding window for 404s, leaky bucket for outbound threat-intel calls, shared in Redis or approximated per instance.
- Baseline controls cover authentication, authorization, encryption, secrets, input validation, DDoS, audit, tenant isolation and privacy.

So far, every failure we've designed for came from a person: a racing writer, a phisher, a bot farm. The harder failures come from the system itself. A Redis cluster disappears at peak, an ID allocator fails over, a whole region goes dark. Chapter 14 is about what happens when things break.

---



---

## Chapter 14: When things break

It is 8:55 p.m. on the last day of Priya's summer sale. Her link `https://short.example/aB3xK9q` is doing its peak traffic, an influencer has just reposted it, and the whole system is running near the ~350k redirects a second we planned for in Chapter 3. Then the pager goes off: the Redis cluster that holds our L2 cache has stopped answering.

Everything we built in Chapters 5 through 13 assumed the pieces were up. This chapter asks the question an on-call engineer lives with: what happens when each piece is not? We'll walk through the failures one scene at a time. For each one we want four answers: how we notice (detection), what users feel (impact), how we get back (recovery), and what we still promise while it is broken (guarantees kept). There is also always a trade-off, a price we paid in advance to make the failure survivable.

### The obvious idea: retry until it works

The first instinct when a dependency fails is to retry. Redis timed out, so try again. The database is slow, so try again. Clients do the same thing to us.

Walk that forward. Redis is down, so every redirect falls through to the database. The database slows down under the extra load, so requests time out, so callers retry, so the database sees two or three times the traffic it was already failing to serve. Each retry makes the outage worse. That is a **retry storm**, and it turns a partial failure into a total one. So before the scenes, we need three tools that stop one failure from spreading.

### Three tools that contain a failure

**Circuit breaker.** Once the error rate to a dependency crosses a threshold, stop calling it for a cool-down period. After the cool-down, let a few probe requests through (the "half-open" state). If they succeed, close the breaker and resume; if not, open it again. In our system this shows up in two places:

- **Redirect → Redis.** When the breaker opens, the Redirect Service goes straight to the database, **with a concurrency limit**, so a Redis outage can't flood the DB.
- **Link Service → threat-intel API.** When the breaker opens, the Link Service skips the synchronous check at create time and relies on the asynchronous scan from Chapter 13.

**Bulkheads.** A ship has watertight compartments so one leak does not sink it. We do the same with separate thread pools and connection pools per dependency. A slow analytics producer or a slow DB then can't consume every thread and starve the cache-hit redirects, which need neither.

**Backpressure.** Every queue is bounded: the click buffer, the DB connection pool, everything. When a queue is full, we reject or drop fast (load shedding) instead of queueing without limit and letting every request time out. A fast "no" to 5 % of users beats a slow "no" to 100 % of them.

> **Interviewer might ask:** "How do you stop retries from making things worse?" Retry budgets, jittered exponential backoff, circuit breakers, and a `Retry-After` header so clients back off. The retry-storm scene below covers it.

With those in hand, let's go through the bad nights.

### Scene 1: a database node dies

One node of the link store goes down, or one partition loses a replica. Because we store every row with replication factor 3 (Chapter 10), the other replicas keep serving, and quorum writes still succeed with 2 of 3 replicas.

- **Detection:** node health checks, and error rate and latency per partition.
- **User impact:** none for cache hits; a slight p99 rise on cache misses.
- **Recovery:** replace the node and run repair.
- **Guarantees kept:** uniqueness and durability.
- **Trade-off:** the cost of storing everything three times.

### Scene 2: the database is down for the whole region

Now it's worse: the link store is unavailable region-wide. Cache misses fail and creates fail. But look at what still works. At least 95 % of redirects are cache hits (Chapter 9), and those still redirect. Only new or uncached links fail.

- **Detection:** error rate on DB calls.
- **Recovery:** fail the region over to another region through DNS.
- **Guarantees kept:** durability, through the cross-region replica.
- **Trade-off:** serving only cached links is graceful degradation. It's worse than normal, far better than a blank page.

### Scene 3: Redis goes down at peak

This is our opening scene. With Redis gone, every origin read falls to the database. Normally the DB sees about 7k reads a second (the L2 misses); now it sees about 140k a second, which is 20 times its normal load.

- **Detection:** Redis error rate climbs and the circuit breaker opens.
- **User impact:** if the DB can't absorb 20×, p99 rises and we start shedding, so some users get 503s.
- **Recovery:** the breaker plus the DB concurrency limit protect the database; L1 (in-process) and the CDN still absorb most traffic. Then restore Redis and warm it before trusting it again.
- **Guarantees kept:** correctness. A cache outage costs latency, never data.
- **Trade-off:** either provision the DB for N times normal miss load, or accept shedding during a Redis outage. That is a cost decision, and you should say which you'd choose.

A smaller version happens more often: **a single Redis shard dies.** Its replica is promoted within seconds. We see a cluster failover event and a brief miss spike for 1/6 of the keys (one shard of six), and recovery is automatic. Writes made during the failover window may be lost from the cache, which is harmless, because it is a cache.

### Scene 4: the event stream goes down

Kafka (or whichever log we use) stops accepting writes. The click buffers in the Redirect Service fill, and once full they drop events. The `LinkCreated` and `StatusChanged` change-data-capture (CDC) feeds also stop moving.

- **Detection:** producer errors and the `dropped_events` metric.
- **User impact:** redirects are unaffected. Priya's stats get a gap, and abuse scans and cache purges are delayed.
- **Recovery:** when the stream recovers, CDC resumes from its checkpoint, so there is no loss for CDC. Dropped click events are gone.
- **Guarantees kept:** link data is intact.
- **Trade-off:** we chose losing some clicks over blocking redirects (Chapter 11).

### Scene 5: an instance, an AZ, or the network between AZs

**A Redirect instance crashes.** The load balancer's health check removes it. Requests in flight on that instance fail, and clients or the edge retry them. Autoscaling replaces the instance.

**An availability zone goes out.** One third of our instances, cache nodes and DB replicas vanish together. Users see a short p99 bump, detected through AZ health and the LB. We survive because we run N+1 capacity per AZ and keep Redis replicas in other AZs, so every guarantee holds. The trade-off is 33–50 % capacity headroom we pay for every day.

**The network splits between AZs.** The DB quorum may be lost on the minority side, and we see quorum errors. The minority side can't write, but reads at consistency level ONE continue. Quorum means there are no split-brain writes. The trade-off is that writes are unavailable on the minority side until the partition heals.

### Scene 6: a whole region disappears

Synthetic probes running from outside the region detect it. Geo-DNS or anycast routes users to other regions, which takes about one DNS TTL (~60 s). Links created in the last ~1 s before the outage may be missing elsewhere until the region returns and replication replays.

- **Guarantees kept:** RPO (recovery point objective, how much recent data we can lose) is about the replication lag, ~1 s (verify for your store).
- **Trade-off:** async replication buys low write latency at the price of that small RPO. Chapter 15 builds the multi-region setup this depends on.

### Scene 7: the ID allocator is down

The Link Service gets its counter values from leased blocks (Chapter 6). If the allocator is down, instances keep serving from their current block and the prefetched next one.

- **Detection:** lease errors and the `blocks_remaining` metric.
- **User impact:** none for ~10+ minutes.
- **Recovery:** restore the allocator; increase block size if the runway felt too short.
- **Guarantees kept:** uniqueness.
- **Trade-off:** bigger blocks waste more codes when an instance dies holding one.

### Scene 8: slow is worse than down

A dead database fails fast. A slow one is more dangerous: threads pile up waiting on it, pools saturate, and timeouts cascade into callers that were otherwise healthy. We detect it through p99 latency and pool saturation. The defenses are tight timeouts (100 ms), bulkheads, adaptive concurrency limits, and serving stale cache entries. Some requests fail fast, which is the point.

The same thinking applies when the **threat-intel provider is down**. The sync check times out and the breaker opens. Users feel nothing, because we fail open to the async scan and re-scan once the provider is back. The trade-off is real: abuse coverage is temporarily reduced, and there is a window where a bad link is live.

### Scene 9: a traffic spike, and a retry storm

**A viral spike or a DDoS** mostly hits the edge, which absorbs it; origin sees only misses. We watch edge RPS, origin RPS and the 404 rate. Users mostly feel nothing. Our levers are WAF rules, rate limits (Chapter 13) and autoscaling. The trade-off: legitimate users behind a blocked IP range may be hit.

**A retry storm** is the failure from the start of this chapter. Clients and services retry a struggling dependency and amplify the outage. We detect it with a retry-rate metric, and contain it with retry budgets, jittered backoff, breakers and `Retry-After`.

### Scene 10: the worst one, wrong answers

Every scene so far was about being slow or unavailable. This one is about being *wrong*. A bad deploy writes the wrong long URL for new links, so `aB3xK9q`-style codes created in the last hour send people to the wrong destination. That is severe: a wrong redirect is worse than a 404.

- **Detection:** synthetic canary links checked every minute, and checksum mismatches.
- **Recovery:** roll back; repair the rows from CDC or backup; purge caches for the affected codes.
- **Guarantees kept:** point-in-time recovery.
- **Trade-off:** we need PITR plus an audit log of writes, both of which cost money every day to be useful one day.

A related, milder case is a **deploy that breaks redirects** with errors. Canary metrics and synthetic probes catch it, the blast radius is one cell or AZ, and rollback is automatic. The price is slower deploys (Chapter 16).

### Scene 11: events that arrive twice, or never

Clicks are delivered at least once, so some arrive twice. We count duplicate `event_id`s, see a slight overcount, and dedup in the stream processor's window, paying memory for that window. Some events are lost when a buffer drops or a producer crashes. We detect that by comparing producer and consumer counts, accept the undercount, and reconcile with CDN logs for paid links.

### All the scenes in one place

Here's the full failure-mode analysis as a reference table.

| Failure | What happens | Detection | User impact | Recovery | Guarantees kept | Trade-off |
|---|---|---|---|---|---|---|
| **Link DB partition/node down** | Replicas serve (RF=3); quorum writes still succeed with 2/3 | Node health, error/latency per partition | None for cache hits; slight p99 rise on misses | Replace node, repair | Uniqueness, durability | Cost of RF=3 |
| **Link DB region-wide outage** | Misses fail; creates fail | Error rate on DB calls | Cache hits (≥ 95 %) still redirect; new/uncached links fail | Fail region over (DNS) to another region | Durability via cross-region replica | Serving only cached links is graceful degradation |
| **Redis cluster down** | All origin reads fall to DB: 140k/s instead of 7k/s (20×) | Redis error rate, breaker opens | If DB can't absorb: p99 rises, shedding → some 503s | Breaker + DB concurrency limit + L1 + CDN; restore Redis; warm it | Correctness | Provision DB for N× normal miss load, or accept shedding |
| **Single Redis shard down** | Replica promoted (seconds) | Cluster failover event | Brief miss spike for 1/6 of keys | Automatic | — | Writes during failover window may be lost from cache (harmless: cache) |
| **Event stream down** | Click buffers fill, events dropped; LinkCreated/StatusChanged CDC lags | Producer errors, `dropped_events` | Redirects unaffected; stats gap; scans and purges delayed | Stream recovers; CDC resumes from its checkpoint (no loss for CDC) | Link data intact | Losing some clicks vs blocking redirects (we choose losing clicks) |
| **Redirect instance crash** | LB health check removes it | LB health checks | In-flight requests fail; clients/edge retry | Autoscaling replaces | — | — |
| **AZ outage** | 1/3 of instances, cache nodes, DB replicas gone | AZ health, LB | Short p99 bump | N+1 capacity per AZ; Redis replicas in other AZs | All | 33–50 % headroom cost |
| **Network partition between AZs** | DB quorum may be lost on the minority side | Quorum errors | Minority side can't write; reads at ONE continue | Heal | No split-brain writes with quorum | Writes unavailable on minority |
| **Region outage** | Region gone | Synthetic probes from outside | Users routed to other regions (DNS TTL ~60 s); links created in last ~1 s may be missing until region returns | DNS/anycast failover; replay on return | RPO ≈ replication lag (~1 s, verify) | Async replication = small RPO |
| **ID allocator down** | Instances serve current + prefetched block | Lease errors, `blocks_remaining` | None for ~10+ minutes | Restore; increase block size | Uniqueness | Waste from bigger blocks |
| **Slow DB (not down)** | Threads pile up waiting | p99 latency, pool saturation | Cascading timeouts | Timeouts (100 ms), bulkheads, adaptive concurrency, serve stale | — | Some requests fail fast |
| **Threat-intel provider down** | Sync check times out | Breaker | None (fail-open to async scan) | Async re-scan when back | Abuse coverage temporarily reduced | Window where a bad link is live |
| **Traffic spike (viral or DDoS)** | Edge absorbs; origin sees misses | Edge RPS, origin RPS, 404 rate | Mostly none | WAF rules, rate limits, autoscale | — | Legit users behind a blocked IP range may be hit |
| **Data corruption (bad deploy writes wrong URL)** | Wrong redirects for new links | Synthetic canary links checked every minute; checksum mismatch | Wrong destination (severe) | Roll back; repair from CDC/backup; purge caches for affected codes | Point-in-time recovery | Need PITR + audit log of writes |
| **Duplicate events** | At-least-once delivery | Duplicate `event_id` count | Slight overcount | Dedup in stream processor window | — | Memory for dedup window |
| **Lost events** | Dropped buffer, producer crash | Producer vs consumer counts | Undercount | Accept; reconcile with CDN logs for paid links | — | — |
| **Retry storm** | Clients and services retry a struggling dependency | Retry rate metric | Amplifies outage | Retry budgets, jittered backoff, breakers, `Retry-After` | — | — |
| **Deploy breaks redirect** | Errors after rollout | Canary metrics, synthetic probes | Small blast radius in one cell/AZ | Automatic rollback | — | Slower deploys |

### Deciding in advance what to give up

Notice a pattern across the scenes. Each time something broke, we gave up something cheap to protect something precious. Redirects for existing links are the most precious thing we run; Priya's printed posters depend on them. So we write down the order in which we shed features, before the bad night, instead of improvising it at 9 p.m.

**Graceful degradation ladder [Choice]:**

1. Drop analytics.
2. Skip the sync threat check.
3. Serve stale cache beyond its TTL.
4. Refuse creates (503) while redirects continue.
5. Serve only cached redirects.

Each step down the ladder hurts more people a little, so we climb down only as far as the outage forces us.

### Health checks that don't cause outages

A health check sounds harmless, but a badly chosen one can take down the whole fleet. Suppose the load balancer removes any instance whose health check fails, and the check reads a canary key from Redis and the DB. A 10-second DB blip now fails every instance's check at once, and the LB removes every instance at once. We turned a blip into a full outage.

So we use two kinds. **Shallow** checks (is the process alive?) drive LB removal. **Deep** checks (can I read a canary key from Redis and the DB?) gate deployments. Don't use deep checks for LB removal.

### How many regions, and how active?

Scene 6 assumed we had another region to fail over to. How much of a second region we run is a topology choice, measured by two numbers. **RTO** (recovery time objective) is how long until we serve again. **RPO** (recovery point objective) is how much recent data we can lose.

- **Single region, multi-AZ** costs 1×. A region outage means hours of RTO, because we restore elsewhere, and RPO is whatever our backups give, minutes to hours. Fine for V1 and a single market.
- **Active-passive (warm standby)** costs about 1.5–2×. RTO is minutes (promote the standby, update DNS), and RPO is the replication lag. Use it for strong-write needs with low traffic.
- **Active-active reads** costs about 2–3×. RTO is about one DNS TTL (≈ 1 min), and RPO is ~1 s for creates. This is V3, for global 99.99 %.

| Topology | RTO | RPO | Cost | Use when |
|---|---|---|---|---|
| Single region, multi-AZ | Region outage = hours (restore elsewhere) | Backups: minutes–hours | 1× | V1, single market |
| Active-passive (warm standby) | Minutes (promote + DNS) | Replication lag | ~1.5–2× | Strong-write needs, low traffic |
| **Active-active reads** | ~DNS TTL (≈ 1 min) | ~1 s for creates | ~2–3× | V3, global 99.99 % |

Why pay 2–3×? Our **redirect availability target is 99.99 %**. A single region's own availability target is often around that number, so you need two regions to exceed it [Inferred]. Chapter 15 works out how two active regions avoid fighting over writes.

> **Interviewer might ask:** "You replicate to three replicas and two regions. Why do you still need backups?" Because replication copies bugs and deletes faithfully. See the next section.

### Disaster recovery: protection from ourselves

Replication protects against machines failing. It does not protect against a bad actor or a bug that deletes data, because replication will happily replicate the delete to every copy. So we keep **point-in-time recovery** on the link store (for example, 35 days) and **daily snapshots exported to another account or region**. Scene 10, the wrong-URL deploy, is exactly the case this pays for.

### Recap: every race in the system, and where we solved it

Failures are one kind of "two things at once" problem. The other kind is concurrency: two correct operations that interleave badly. We solved each race in the chapter where it came up. Here they are together, because an interviewer may ask "what are the concurrent operations in your system?" and you want the full list ready.

| Operation | Concurrency source | Where we solved it |
|---|---|---|
| Two users claim the same alias | Independent clients, possibly different regions | Chapter 7 (conditional insert); Chapter 15 (home region across regions) |
| Two instances lease ID blocks | All Link Service instances share `id_ranges` | Chapter 6 (single-statement atomic `UPDATE … RETURNING` on the allocator row) |
| Client retries a create after timeout | Network/timeouts | Chapter 7 (idempotency keys) |
| Disable vs. cache refill | Purge worker deletes cache while a Redirect instance refills from a lagging replica | Chapter 12 |
| Many misses for a hot key | Thousands of concurrent redirects | Chapter 9 (request coalescing) |
| Owner disables while T&S blocks | Two status writers | Chapter 12 |
| Click counters | 100k+ events/s per viral link | Chapter 11 (stream aggregation, no row updates) |

### A note on transaction isolation

One trap deserves its own warning. In V1 we use Postgres, and its default isolation level is READ COMMITTED [Fact]. Under READ COMMITTED, two concurrent "`SELECT` to check the alias is free, then `INSERT`" transactions can both pass the check. The unique constraint is what saves you, because the second `INSERT` fails. So don't rely on isolation level for uniqueness; rely on constraints and atomic statements.

The same reasoning rules out a popular idea. Distributed locks (Redis `SET NX PX`, Redlock) are **not** needed for correctness anywhere in this design. Uniqueness comes from conditional writes in the database of record. We use locks only as an optional stampede optimization (Chapter 9), where losing a lock is harmless [Choice].

### Where we are now

- Every component has a known failure story: how we detect it, what users feel, how we recover, and what we still guarantee.
- Circuit breakers, bulkheads, backpressure and retry budgets stop one failure from spreading, and a written degradation ladder protects redirects above everything else.
- We chose a topology by RTO, RPO and cost, and keep PITR plus independent snapshots because replication copies mistakes.
- Every race is solved by constraints and conditional writes, not locks or isolation levels.

So far "another region" has been a place to fail over to. Next, Priya's customers turn out to be everywhere, and some of them have laws about where their data may live. Chapter 15 makes the regions active.

---

## Chapter 15: Going global

Priya's sale did well enough that the shop is launching in Europe and Asia. Now her link is clicked in Mumbai, Frankfurt and São Paulo. Our V2 design (Chapter 10) runs in one region with three AZs and a global CDN in front. On a CDN hit, everyone is fast. On a CDN miss, a user in Frankfurt crosses an ocean to reach our region and back, and pays 100+ ms on every miss. Then the shop's legal team sends a question: can the European customers' data stay in Europe?

### Why V2 stops working

Four separate pressures push us past one region:

- **Availability.** One region can't meet 99.99 % on its own. As Chapter 14 showed, a single region's own target is often around that number, so we need two to exceed it.
- **Latency.** Far users pay 100+ ms on every CDN miss.
- **Regulation.** Regulatory and data-residency requests require some data to live in specific places.
- **Cost.** Analytics volume dominates cost at this scale.

### The options for running in many regions

There are four ways to arrange regions. Let's go through them in order of ambition.

**Single region, multi-AZ.** Three AZs, CDN globally. It's simple and strong consistency is easy. But a region outage is a total outage, and far users pay latency on CDN misses. That's V2 as it stands.

**Active-passive.** A primary region serves; a standby replica is promoted on failure. Writes stay simple. But failover takes minutes, the standby's capacity sits idle, and RPO equals the replication lag.

**Active-active with multi-master last-writer-wins for everything.** Put the links in a global table, let every region accept every write, and resolve conflicts by last-writer-wins (LWW). Writes become as easy as they can be. We'll see in a moment why this breaks our most basic promise.

**Active-active reads, regional writes for generated codes, home-region alias claims.** Each region reads locally. Generated codes come from region-disjoint ID pools. Custom aliases are claimed in the alias's home region. Replication between regions is asynchronous. We get local latency, tolerance to losing a region, and no write conflicts for generated codes. The costs: replication lag causes a brief 404 in other regions, and alias claims fail if the alias's home region is down.

### How cross-region replication works

Managed stores such as DynamoDB global tables and Cassandra multi-DC replicate asynchronously. A write commits locally, then ships to the other regions, typically within ~1 s (verify per product and load). When two regions write the same key, the conflict resolves by **last-writer-wins** on timestamps [Fact for DynamoDB global tables (2019 version)].

### Where last-writer-wins breaks

Here's the scene. At the same moment, Priya in Mumbai and a shop owner in Frankfurt both ask for the custom alias `sale`. Each region checks locally, finds `sale` free, and accepts the write. Both users get a success response. Then replication catches up, LWW compares timestamps, and silently keeps one row. The loser has already printed `short.example/sale` on flyers, and those flyers now redirect to someone else's page.

That violates uniqueness, the one guarantee Chapter 7 said we never trade away. So the multi-master LWW option is out.

### The fix: make conflicts impossible, or give them one judge

We handle the two kinds of codes differently, because they have different sources of conflict [Choice].

**Generated codes can't conflict, if regions never draw from the same pool.** We make the ID pools region-disjoint, for example by putting the region id in the top bits of the counter before the Feistel permutation (Chapter 6). Region A's counter values and region B's can never overlap, so their permuted codes can never collide. No coordination needed.

**Custom aliases are chosen by humans, so two regions can genuinely want the same one.** Here we need one decision point per alias: a **single home region per alias**, computed as `home = regions[hash(alias) mod R]`, a stable mapping. A claim for `sale` is forwarded to its home region, which runs the same conditional insert from Chapter 7. If the home region is down, alias creation for that alias fails. That is CP for this one operation: we give up availability to keep uniqueness. Generated-code creation continues everywhere.

> **Interviewer might ask:** "What if the alias's home region is down?" Creating that alias fails until it returns; generated codes still work in every region. We choose correctness for human-chosen names.

**A newer option.** Some managed stores now offer multi-region strong consistency, for example DynamoDB global tables multi-region strong consistency, announced 2024–2025 (verify availability and latency cost). That would remove the home-region routing, at the cost of cross-region write latency.

### The brief 404 after a create

Replication lag leaves one gap. Priya creates a link in region A, and a friend in region B clicks it within a second. Region B's store hasn't received the row yet, so B would return 404.

The fix [Inferred]: if region B misses a code that region A created less than 2 s ago, B can fall back to a read in the code's origin region before returning 404. B knows the origin region because the region id is derivable from the ID pool. This happens only on a DB miss, so it costs nothing in the common case.

Here's the whole comparison of topologies in one place.

| Option | How | Pros | Cons |
|---|---|---|---|
| Single region, multi-AZ | 3 AZs, CDN globally | Simple; strong consistency easy | Region outage = total outage; far users pay latency on CDN misses |
| Active-passive | Primary region serves; standby replica promoted on failure | Simple writes | Failover takes minutes; standby capacity idle; RPO = replication lag |
| **Active-active reads, regional writes for generated codes, home-region alias claims** | Each region reads locally; generated codes from region-disjoint ID pools; aliases claimed in the alias's home region; async replication | Local latency, region-loss tolerant, no write conflicts for generated codes | Replication lag → brief 404 in other regions; alias claims fail if home region down |
| Active-active with multi-master LWW for everything | Global table, last-writer-wins | Easiest writes | Two users can get the same alias; one silently loses → violates uniqueness |

**Recommendation [Choice]:** the third option. Chapter 10 covers the per-operation consistency it relies on, and Chapter 14 covers how it behaves when a region fails.

### Version 3: the architecture

Putting it together gives Version 3, for large scale and multi-region (1B+/day, or 99.99 % global). Global users hit geo DNS or anycast, which sends them to a CDN that can answer many redirects at the edge. Misses go to the nearest region's full stack. The regions replicate to each other asynchronously, each one is the alias home for a slice of the alias hash range, and each has its own ID pool.

```mermaid
flowchart TB
    U["Global users"] --> GDNS["Geo DNS or anycast"]
    GDNS --> EDGE["CDN with edge KV redirects"]
    EDGE --> RA["Region A stack"]
    EDGE --> RB["Region B stack"]
    RA ---|"async replication both ways"| RB
    RA --> AA["Alias home for hash range A"]
    RB --> AB["Alias home for hash range B"]
    RA --> PA["ID pool region A"]
    RB --> PB["ID pool region B"]
```

Each addition in V3 exists for a reason and brings its own complexity:

- **Active-active regions with an async replicated link store** give region-loss tolerance and local latency, at the cost of replication lag (brief cross-region 404s) and conflict rules.
- **Region-disjoint ID pools** mean no generated-code conflicts without coordination, at the cost of pool management per region.
- **Alias home regions** give a single decision point for human-chosen names, but alias creation depends on one region.
- **Edge KV / edge compute redirects** [Inferred] mean most redirects never reach a region. The edge becomes another replication target, consistency at the edge is eventual, and purge semantics differ by provider, which matters for takedown (Chapter 12).
- **Storage tiering for dormant links** saves cost, at the price of a slower first hit and two read paths.
- **Click sampling or pre-aggregation at the edge** keeps analytics affordable at 10B+/day. Stats become approximate, and you have to communicate that to customers like Priya.
- **Cell-based architecture** (shards of the whole stack) limits the blast radius of bad deploys and poison keys, at the cost of a routing layer and per-cell capacity planning.

| Addition | Why | Complexity |
|---|---|---|
| Active-active regions with async replicated link store | Region loss tolerance, local latency | Replication lag (brief cross-region 404s), conflict rules |
| Region-disjoint ID pools | No generated-code conflicts without coordination | Pool management per region |
| Alias home regions | Single decision point for human-chosen names | Alias creation depends on one region |
| Edge KV / edge compute redirects [Inferred] | Most redirects never reach a region | Another replication target; eventual consistency at the edge; purge semantics differ by provider |
| Storage tiering for dormant links | Cost | Slower first hit; two read paths |
| Click sampling/pre-aggregation at edge | Analytics cost at 10B+/day | Approximate stats; communicate it |
| Cell-based architecture (shards of the whole stack) | Blast radius of bad deploys and poison keys | Routing layer, per-cell capacity planning |

**Interview guidance:** present V2 as the main design for 100M/day, mention V1 as where you'd start, and reach for V3 only when the interviewer asks for global or 99.99 %+ [Inferred].

### Where we are now

- Reads are served locally in every region, and losing a region costs about one DNS TTL.
- Generated codes never conflict across regions because the pools are disjoint; custom aliases have one home region, so uniqueness survives replication.
- A brief cross-region 404 after create is covered by an origin-region fallback read on miss.
- V3 adds edge redirects, tiering, edge sampling and cells, each justified by a specific scale or availability need.

We now have a system that runs in many places at once. Someone has to know, at 3 a.m., whether it is healthy. Chapter 16 looks at it through the on-call engineer's eyes.

---

## Chapter 16: Running it in production

Meet Sam, this week's on-call engineer. It's 3 a.m., Sam's phone is on the nightstand, and the only question that matters is: should it ring? Ring too often and Sam starts ignoring it. Ring too rarely and Priya finds out about an outage from her customers. Everything in this chapter is about answering "is the system healthy, and if not, what do I do?" with numbers instead of guesses.

### The obvious idea: alert on everything

The first dashboard most teams build alerts on CPU, memory, error counts and any metric that looks unusual. Sam gets paged when CPU hits 80 % on one instance at 3 a.m., even though no user noticed. After a week of that, Sam mutes the channel, and the one real page gets missed.

The fix is to start from what users feel and work backwards. We define a few **SLIs** (service level indicators, measurements of user experience) and set an **SLO** (service level objective, the target) on each. The gap between 100 % and the SLO is the **error budget**: the amount of failure we're allowed before users have reason to complain.

### What users feel: SLIs and SLOs [Assumption]

- **Redirect availability.** Non-5xx responses divided by valid requests, measured at the edge and by synthetic probes. SLO 99.99 %. Over 30 days that leaves an error budget of about 4.3 minutes equivalent, because 0.01 % of 43,200 minutes is 4.32 minutes.
- **Redirect latency.** Server-side p99 at origin under 50 ms.
- **Create availability.** Non-5xx creates divided by all creates, 99.9 %. That's a 30-day budget of ~43 minutes, ten times looser than redirects, because a failed create can be retried while a failed redirect loses a visitor [Inferred].
- **Create latency.** p99 under 300 ms.
- **Takedown propagation.** Time from the `BLOCKED` write to the first edge 410, p99 under 60 s. This is the promise from Chapter 12 turned into a measurement.
- **Stats freshness.** Now minus the latest aggregated minute, under 5 min.

| SLI | Definition | SLO | Error budget (30 d) |
|---|---|---|---|
| Redirect availability | Non-5xx responses / valid requests, measured at the edge and by synthetic probes | 99.99 % | ~4.3 min equivalent |
| Redirect latency | Server-side p99 at origin | < 50 ms | — |
| Create availability | Non-5xx creates / creates | 99.9 % | ~43 min |
| Create latency | p99 | < 300 ms | — |
| Takedown propagation | Time from BLOCKED write to first edge 410 | p99 < 60 s | — |
| Stats freshness | Now − latest aggregated minute | < 5 min | — |

### When to wake Sam: burn-rate alerts

A raw "error rate above X" alert is either too twitchy or too slow. Instead we alert on how fast we're spending the error budget. Page when the 1-hour burn rate is above 14.4× budget, which means spending 2 % of the 30-day budget in a single hour, **and** the 5-minute rate confirms it is still happening. Open a ticket (not a page) at 6× over 6 hours. This is the multi-window approach from the Google SRE workbook [Fact]. The long window stops one noisy minute from paging; the short window stops a page for a problem that has already ended.

### What Sam looks at: metrics

When the page comes, Sam opens dashboards grouped by layer, from the business down to the stream:

- **Business:** links created/day (by tier), redirects/day, active links, % of links clicked within 24 h, blocked links/day, takedown count.
- **Redirect:** RPS, p50/p99, status code mix (302/404/410/5xx), interstitial rate.
- **Cache:** CDN hit ratio, L1 hit ratio, Redis hit ratio, evictions/s, memory, hot-key top-K, negative-cache hits.
- **DB:** read/write latency, throttles, partition heat, cross-region replication lag, and conditional-put failures for **generated** codes, which must be 0. A generated code should never collide (Chapter 6), so even one failure means the allocator handed out a duplicate.
- **Allocator:** blocks remaining per instance, lease latency, lease errors.
- **Keyspace:** fill ratio per pool, with an alarm at 50 %.
- **Stream:** producer drop count, consumer lag per partition, DLQ size.
- **Abuse:** scan queue lag, provider errors, 404 rate by IP/ASN, CAPTCHA solve rate.

| Category | Metrics |
|---|---|
| Business | Links created/day (by tier), redirects/day, active links, % links clicked within 24 h, blocked links/day, takedown count |
| Redirect | RPS, p50/p99, status code mix (302/404/410/5xx), interstitial rate |
| Cache | CDN hit ratio, L1 hit ratio, Redis hit ratio, evictions/s, memory, hot-key top-K, negative-cache hits |
| DB | Read/write latency, throttles, partition heat, replication lag (cross-region), conditional-put failures for **generated** codes (must be 0) |
| Allocator | Blocks remaining per instance, lease latency, lease errors |
| Keyspace | Fill ratio per pool (alarm at 50 %) |
| Stream | Producer drop count, consumer lag per partition, DLQ size |
| Abuse | Scan queue lag, provider errors, 404-rate by IP/ASN, CAPTCHA solve rate |

### The alerts, with thresholds

Here are the concrete alerts. Notice which ones page and which open a ticket: we page for things users feel now, or for correctness, and ticket for things that will hurt later.

| Alert | Threshold [Assumption] | Action |
|---|---|---|
| Redirect 5xx rate | > 0.05 % for 5 min (burn-rate based) | Page |
| Redirect p99 | > 50 ms for 10 min | Page |
| Synthetic canary link wrong destination | Any | Page, high severity (correctness) |
| Generated-code conditional-put failures | > 0 | Page (allocator duplicate) |
| Redis hit ratio drop | < 90 % for 10 min | Ticket; page if DB latency rising |
| Blocks remaining | Any instance < 1 block and lease failing | Page |
| Consumer lag | > 5 min | Ticket |
| Takedown propagation p99 | > 60 s | Page T&S on-call |
| 404 rate spike | > 5× baseline | Investigate scanner; tune WAF |

The canary alert is the one from Chapter 14's wrong-destination scene. It has no threshold, because a single wrong redirect is a correctness bug, and those outrank latency.

### Finding the one bad request: logs and tracing

Metrics tell Sam *that* something is wrong. Logs and traces tell Sam *which* requests and *why*.

- **Structured logs** carry `request_id`, `code`, the outcome, and which cache layer served the request. At 350k redirects a second we can't log them all, so we sample 1 % of successful redirects, but log 100 % of errors and all management-API calls.
- **Distributed tracing** (OpenTelemetry) runs on the create path and on sampled redirect misses. We propagate the trace context into click events, so a strange stat can be traced back to the request that produced it.

### Changing the system without breaking it

Many outages are caused by our own changes [Inferred]. Chapter 14's "deploy breaks redirect" scene is one of them, so the way we ship matters as much as what we ship.

- **Deployment.** Roll out cell by cell or AZ by AZ. Canary at 1 % → 10 % → 100 %, with automated rollback on SLO regression. Warm L1 with shadow traffic before an instance takes load. The Redirect and Link services deploy independently.
- **Rollbacks.** Stateless services roll back instantly. Schema changes are expand/contract, so the previous binary can still read the data.
- **Config changes.** CDN TTLs and WAF rules go through the same canary process, because a bad CDN rule is a global outage.
- **Capacity planning.** A monthly review of hot-set size, DB storage growth, keyspace fill and CDN hit ratio. Load test with Zipf-distributed codes, not uniform ones, because real traffic piles onto a few hot links.

> **Interviewer might ask:** "Why is a CDN config change risky?" The CDN sits in front of every region, so one bad rule breaks every redirect at once. Canary it like code.

### When it goes wrong anyway: incidents

Sam doesn't improvise at 3 a.m. There are runbooks for the failures we already know about:

- Redis loss.
- Allocator failure.
- Takedown not propagating.
- Wrong-destination bug: stop writes, identify the affected codes from CDC, repair them, then purge caches.
- Region failover.

After each incident, a post-incident review produces action items, so the same page doesn't wake the next on-call engineer.

### Where we are now

- Six SLIs with SLOs describe what users feel, and burn-rate alerts page only when the error budget is really draining.
- Metrics cover every layer, with two zero-tolerance correctness signals: wrong canary destinations and generated-code put failures.
- Sampled structured logs and tracing explain individual failures.
- Canary deploys, expand/contract schemas, canaried config, Zipf load tests and runbooks keep our own changes from becoming outages.

We've built the system piece by piece over sixteen chapters. Chapter 17 steps back to see it whole.

---

## Chapter 17: The whole picture

Imagine the whiteboard after sixteen chapters. It's covered: boxes for services, arrows for streams, scribbled numbers for QPS and storage, a crossed-out 301, a Feistel diagram in the corner. If an interviewer walked in now and said "summarize it in one minute," could you? This chapter is that minute, then the three versions, then the mistakes that weaker answers make.

### The one-minute version

**What it does.** Users submit a long URL and get a short one, like Priya's `https://short.example/aB3xK9q`. Anyone opening the short URL is redirected to the long one.

**The shape of the problem [Inferred].** It is extremely read-heavy (~100:1), the records are tiny, and the mapping is written once. Five things make it hard:

1. Generating short, unique, non-enumerable codes without a coordination bottleneck (Chapter 6).
2. Serving ~350k redirects/s at peak with p99 < 50 ms, including viral hot keys (Chapter 9).
3. Keeping revocation (takedown, expiry, disable) possible despite heavy caching (Chapters 8 and 12).
4. Counting clicks without slowing the redirect (Chapter 11).
5. Abuse: phishing laundering, scanners and SSRF (Chapter 13).

**How we solved each part.** Walk the design from the request inward.

- **Services.** A **Redirect Service** (stateless, the read path) and a **Link Service** (stateless, the write and manage path) sit behind an L7 load balancer, with a CDN in front of redirects.
- **Codes [Choice].** Seven Base62 characters give 62^7 ≈ 3.52 T codes. We take a counter value from a **leased ID range**, pass it through a **keyed Feistel permutation** (cycle-walking into [0, 62^7)), and Base62-encode the result. Codes are unique by construction, need no per-write existence check, and are not enumerable. The fallback or alternative is a CSPRNG random code plus a conditional put.
- **Storage [Choice].** A KV or wide-column store partitioned by `code` (DynamoDB- or Cassandra-style), with 3 replicas. V1 is a single Postgres.
- **Caching.** The CDN caches the **302** for ~60 s. Behind it sit an L1 in-process cache (~5 s) and an L2 Redis cluster (cache-aside, long TTL plus jitter). Negative caching handles 404s, and request coalescing handles misses.
- **302, not 301 [Choice].** A 302 keeps takedown, expiry and click counting possible. Staleness is bounded by the maximum cache TTL.
- **Analytics.** The redirect emits a fire-and-forget click event into a log or stream (Kafka-style), a stream processor aggregates it, and the results land in a columnar OLAP store. Analytics is never on the redirect's critical path.
- **Expiry.** Checked on every read; physical deletion happens by native TTL or a sweeper. Codes are never reused.
- **Abuse.** URL validation, a threat-intel check at create plus periodic re-scans, per-key and per-IP rate limits, and `status=BLOCKED` with a cache and CDN purge for takedown.
- **Multi-region (V3).** Active-active reads with async replication; generated codes are region-disjoint; custom aliases are claimed in a single home region (Chapter 15).

### Three versions, three reasons to grow

We didn't draw that design on the first day. Each version exists because a number forced it.

**Version 1 (Chapter 5).** Up to about 1M links a day in one region: one service and one Postgres (primary plus replica). Codes come from a Postgres `SEQUENCE` through the permutation, a unique constraint guarantees no duplicates, and a nightly job counts clicks from access logs. At 12 writes/s and ~1.2k reads/s it fits one database, and nobody gets paged for Kafka.

**Version 2 (Chapter 10).** The main design for ~100M links a day, built because V1's storage, read QPS, log-based click counting and single primary all ran out. The services split into Redirect and Link, the store becomes a KV partitioned by `code`, the CDN and Redis absorb reads, an ID allocator leases blocks, and clicks flow through a stream into OLAP, with CDC-driven workers for scans and purges.

**Version 3 (Chapter 15).** For 1B+/day or 99.99 % globally. Active-active regions with async replication, region-disjoint ID pools, alias home regions, plus edge redirects, storage tiering, edge sampling and cells. Reach for it only when the interviewer asks for global scale or 99.99 %+.

### Pairs that people mix up

Several ideas in this design come in pairs that sound alike and mean different things. Interviewers like to probe exactly these, so let's separate them clearly.

**Unique vs unguessable.** A counter gives unique codes, but they are guessable. Random codes are unguessable, but they need collision handling. Permuted counters (Chapter 6) give both. Even so, at 10 % keyspace fill a random guess still hits a real link 10 % of the time, so unguessable never means private.

**Idempotency vs dedup.** Idempotency means the same *request* sent twice produces one effect. Dedup means the same *content* arriving in different requests produces a shared result. Chapter 7 uses both and keeps them separate.

**Durability vs availability.** Durable means an acknowledged mapping survives failures. Available means we can answer right now. Losing Redis hurts availability (latency), not durability, as Scene 3 in Chapter 14 showed.

**Consistent hashing vs Redis hash slots.** One is a ring with virtual nodes; the other is a fixed set of 16,384 slots. Both move only a fraction of keys when the cluster resizes.

**Quorum vs consensus.** A quorum with R+W>N gives overlapping reads and writes per key, not agreement on order. Consensus (Raft) gives a single agreed sequence. The ID allocator needs consensus-grade compare-and-set (Chapter 10).

**At-least-once plus an idempotent consumer vs exactly-once.** Kafka's "exactly-once" covers read-process-write inside Kafka transactions. Side effects outside Kafka, such as a CDN purge, still need idempotency [Fact].

**Ordering vs exactly-once.** Per-partition order says nothing about duplicates after a retry.

**301 vs cache.** The status code is semantics. `Cache-Control` decides who caches and for how long (Chapter 8).

| Pair | Difference |
|---|---|
| Unique vs unguessable | Counter codes are unique but guessable; random codes are unguessable but need collision handling. Permuted counters give both, but at 10 % fill a random guess still hits a real link 10 % of the time. |
| Idempotency vs dedup | Idempotency: same *request* twice → one effect. Dedup: same *content* from different requests → shared result. |
| Durability vs availability | Durable: an acknowledged mapping survives failures. Available: we can answer right now. Losing Redis hurts availability (latency), not durability. |
| Consistent hashing vs Redis hash slots | Ring with vnodes vs fixed 16,384 slots; both move a fraction of keys on resize. |
| Quorum vs consensus | Quorum R+W>N gives overlapping reads/writes per key, not agreement on order; consensus (Raft) gives a single agreed sequence. The allocator needs consensus-grade CAS. |
| At-least-once + idempotent consumer vs exactly-once | Kafka "exactly-once" covers read-process-write inside Kafka transactions; side effects outside (a CDN purge) still need idempotency **[Fact]**. |
| Ordering vs exactly-once | Per-partition order says nothing about duplicates after a retry. |
| 301 vs cache | Status code is semantics; `Cache-Control` decides who caches and for how long. |

### How weaker answers go wrong, and how to fix them

Now picture three other candidates answering the same question. Each one makes mistakes that are easy to spot once you've been through this design. Seeing them is the fastest way to check your own answer.

#### Mistakes about codes and uniqueness

- **"MD5 the URL, take 7 chars," with no collision plan** (typical of junior answers). The birthday bound gives a ~50 % chance of a collision after only ~2.2 M links. Better: show the math, then either handle collisions (conditional put plus retry) or use a counter-based scheme (Chapter 6).
- **Base62 of an auto-increment ID, with no mention of enumeration** (junior/mid). The codes are sequential, so anyone can walk all links and infer your volume. Better: permute the counter or use random codes, and state that obscurity is not authorization.
- **Check-then-insert for aliases** (mid). Two requests both pass the check. Better: an atomic conditional insert or unique constraint (Chapter 7).
- **A distributed lock (Redlock) for uniqueness** (mid). Locks can expire under GC pauses, and correctness should come from the DB's conditional write. Better: conditional writes, with fencing if a lease is unavoidable (Chapter 14).
- **Pre-generated key pool as the default** (over-complex). It needs two tables plus used/unused bookkeeping for what a permuted counter does statelessly. Better: mention a key generation service as an alternative and explain why not (Chapter 6).
- **Reusing expired codes to save keyspace** (mid). Old printed links and caches would point to new destinations. Better: tombstone forever; the keyspace is ample (Chapter 12).

#### Mistakes about the read path

- **301 "because it's faster"** (mid). It kills analytics and revocation forever for cached clients. Better: 302 plus `Cache-Control`, with 301 as an opt-in (Chapter 8).
- **Writing click counts to the link row on each redirect** (mid). This turns reads into hot writes. Better: an async stream plus aggregates (Chapter 11).
- **A Bloom filter for every lookup** (premature optimization). At 365 B keys and 1 % false-positive rate it needs 440 GB, and negative caching does the job. Better: negative caching plus 404 rate limits (Chapter 9).
- **Ignoring the cold cache after a deploy or Redis restart** (ignoring ops). The thundering herd lands on the DB. Better: warm-up, slow start and top-K preload (Chapters 9 and 14).

#### Mistakes about storage and consistency

- **"Use Cassandra because it scales"** (mid). No reason tied to the access pattern, and it ignores lightweight-transaction cost, tombstones and operations. Better: derive the choice from the A1/A2 point-access patterns (Chapter 5) and the 110 TB of data, and mention managed KV and sharded SQL as options (Chapter 10).
- **"It's AP," with no detail** (mid). This hides the uniqueness requirement. Better: give per-operation guarantees (Chapter 10).
- **Quoting CAP to justify eventual consistency on creates** (unjustified CAP). CAP applies during partitions, and creates need uniqueness regardless. Better: linearizable assignment with eventually consistent reads.
- **Global multi-master LWW for everything** (mid/senior). Two users can get the same alias and one silently loses. Better: a single decision point for aliases and disjoint pools for generated codes (Chapter 15).
- **"Replication means we don't need backups"** (confusing availability with durability). Replication copies bugs and deletes. Better: PITR plus independent snapshots (Chapter 14).
- **"Kafka is ordered so we get exactly-once counts"** (confusing ordering with exactly-once). Order says nothing about duplicates on retry. Better: at-least-once plus an idempotent consumer keyed by `event_id` (Chapter 11).

#### Mistakes about scope, security and operations

- **Kafka, microservices and multi-region in the first 10 minutes** (overengineering). No requirement has justified them yet. Better: start with V1/V2 and add complexity when a number demands it.
- **Treating the scanner as a simple HTTP fetch** (security gap). It opens SSRF into the internal network. Better: isolated egress, IP pinning and private-range blocks (Chapter 13).
- **A uniform-random load test** (ops gap). Real traffic is Zipf, so the test misses hot-key problems. Better: Zipf load tests (Chapter 16).

Here's the full list in one table.

| Mistake | Typical of | Why it's wrong | Better answer |
|---|---|---|---|
| "MD5 the URL, take 7 chars" with no collision plan | Junior | Birthday bound: ~50 % chance of a collision after ~2.2 M links | Show the math; either handle collisions (conditional put + retry) or use a counter-based scheme |
| Base62 of an auto-increment ID, no mention of enumeration | Junior/mid | Codes are sequential; anyone can walk all links and infer volume | Permute the counter or use random codes; state obscurity ≠ authorization |
| Check-then-insert for aliases | Mid | Race: both pass the check | Atomic conditional insert / unique constraint |
| 301 "because it's faster" | Mid | Kills analytics and revocation forever for cached clients | 302 + `Cache-Control`; 301 opt-in |
| Writing click counts to the link row on each redirect | Mid | Turns reads into hot writes | Async stream + aggregates |
| "Use Cassandra because it scales" | Mid | No reason tied to access pattern; ignores LWT cost, tombstones, ops | Derive from A1/A2 point access + 110 TB; mention managed KV and sharded SQL as options |
| "It's AP" with no detail | Mid | Hides the uniqueness requirement | Per-operation guarantees (Chapter 10) |
| Global multi-master LWW for everything | Mid/senior | Two users can get the same alias; one silently loses | Single decision point for aliases; disjoint pools for generated codes |
| Distributed lock (Redlock) for uniqueness | Mid | Locks can expire under GC pauses; correctness should come from the DB's conditional write | Conditional writes; fencing if a lease is unavoidable |
| Kafka + microservices + multi-region in the first 10 minutes | Overengineering | No requirement justified it yet | Start V1/V2; add complexity when a number demands it |
| Bloom filter for every lookup | Premature optimization | 440 GB at 365 B keys, 1 % FPR; negative cache does the job | Negative caching + 404 rate limits |
| Pre-generated key pool as the default | Over-complex | Two tables + used/unused bookkeeping for what a permuted counter does statelessly | Mention KGS as an alternative, explain why not |
| "Replication means we don't need backups" | Confusing availability with durability | Replication copies bugs and deletes | PITR + independent snapshots |
| "Kafka is ordered so we get exactly-once counts" | Confusing ordering with exactly-once | Order says nothing about duplicates on retry | At-least-once + idempotent consumer keyed by `event_id` |
| Quoting CAP to justify eventual consistency on creates | Unjustified CAP | CAP applies during partitions; creates need uniqueness regardless | Linearizable assignment, eventually consistent reads |
| Ignoring the cold cache after deploy or Redis restart | Ignoring ops | Thundering herd on DB | Warm-up, slow start, top-K preload |
| Treating the scanner as a simple HTTP fetch | Security gap | SSRF into internal network | Isolated egress, IP pinning, private-range blocks |
| Reusing expired codes to save keyspace | Mid | Old printed links and caches point to new destinations | Tombstone forever; keyspace is ample |
| Uniform-random load test | Ops gap | Real traffic is Zipf; misses hot-key problems | Zipf load tests |

Every fix above has the same shape, and it's the habit that separates a senior answer. **How to improve every answer:** state the requirement it serves, the number behind it, one alternative and why not, and what breaks it.

### Where we are now

- The whole design fits in one minute: two stateless services, permuted counter codes, a replicated KV store, three cache layers behind a 302, an async click stream, expiry on read, layered abuse defenses, and region-disjoint multi-region.
- V1 → V2 → V3 each grew because a specific number demanded it.
- You can separate the commonly confused pairs and spot the common mistakes, each with a better answer.

Knowing the design is half the job. The other half is delivering it in 45 minutes to someone who keeps interrupting. Chapter 18 shows how to tell this story in an interview, minute by minute.


---

## Chapter 18: Telling this story in a 45-minute interview

You now know the whole system, from Version 1 on a single database to an active-active design across regions. That is more material than any interviewer has time to hear. The interview is a different skill: you have 45 minutes, a whiteboard, and someone who will interrupt. This chapter is coaching on how to tell the story of Chapters 1 to 17 in that window, so the interviewer sees the senior signals (numbers driving decisions, alternatives weighed, failure modes named) without you running out of time halfway through the read path.

### How to spend the minutes

The most common failure is spending 20 minutes on requirements and boxes and leaving 5 minutes for the deep dives, which is where the senior signal lives. So plan the clock before you walk in. Requirements and estimation together should take about 7 minutes in a 45-minute round. The API and data model take 5. The high-level diagram takes 10. That leaves 18 minutes for deep dives, which is the biggest block on purpose, and 5 minutes to wrap up.

Here is the plan for both common interview lengths, with what should be on the board at the end of each phase:

| Phase | 45 min | 60 min | Output on the board |
|---|---|---|---|
| Clarify requirements | 4 | 5 | FR list, NFR table, out-of-scope line |
| Estimation | 3 | 5 | 1.2k/3.5k writes, 116k/350k reads, 110 TB, 7 chars, 60 GB cache |
| API + data model | 5 | 6 | 3 endpoints, `links` schema, partition key |
| High-level design | 10 | 12 | The V2 architecture diagram from Chapter 10 |
| Deep dives | 18 | 25 | Code generation → 302 + caching + hot keys → consistency/multi-region → abuse |
| Wrap-up | 5 | 7 | Bottlenecks, failure modes, evolution, what I'd do next |

Notice the order of the deep dives. Code generation comes first because it is the decision interviewers probe hardest (Chapter 6). Then the redirect and caching story (Chapters 8 and 9), then consistency and multi-region (Chapters 10 and 15), then abuse (Chapter 13). If you run short, you drop from the end of that list, not the start.

### What to draw first

Draw the read path first, because the read path is the product. Every user of a URL shortener is either a clicker or a creator, and clickers outnumber creators 100 to 1. So your first line on the board is: Client → CDN → LB → Redirect Service → Redis → DB.

Once that is up, add the create path with the ID allocator next to it. Last, add the asynchronous side (the event stream, analytics, the scanner and the purge worker) as dashed lines. The dashes tell the interviewer, without words, that these paths are off the critical path of a click. That ordering also keeps you honest: if you find yourself drawing Kafka before the CDN, you are drawing complexity before the thing that carries 60 % of the traffic.

### What a strong walkthrough sounds like

It helps to hear the story spoken once. Below is how a strong senior candidate might open, covering scope, numbers and the two biggest decisions in about four minutes. Notice that every number leads straight to a consequence, and every decision names its alternative.

> "Before I draw anything, let me pin down scope. I'm assuming we need create, redirect, optional custom aliases and expiry, and basic click stats, and that links are immutable once created. Is editing the destination in scope? … OK, not for now. I'll note that it changes the caching story, and I can come back to it.
>
> Let me do the numbers. 100 million creates a day is about 1,200 a second on average, and I'll say 3,500 at peak. At 100 reads per write, that's 116k redirects a second, 350k at peak. A row is about 300 bytes, so that's 30 GB a day and roughly 110 TB over ten years. Two things follow from that. The read path has to be served from cache and CDN, and the storage size forces a partitioned store. For code length, 62 to the 7th is about 3.5 trillion. Ten years uses about 10 % of that, so 7 characters works.
>
> The key design decision is how we generate codes. I'll use leased counter blocks so each server allocates locally, pass the counter through a keyed permutation so codes aren't sequential, then Base62-encode it. That gives uniqueness by construction, with no retries. The simpler alternative is random codes with a conditional put. I'd accept that too, and here's when I'd switch…
>
> For redirects I'll return a 302 with a 60-second cache header rather than a 301, because once a 301 is cached, takedowns and analytics become impossible for that client. That gives us a bounded 60-second revocation window…"

### What not to over-explain

Time spent on things the interviewer already knows is time taken from the deep dives. Keep these short:

- **Base62 arithmetic.** State the result ("7 characters gives 3.5 trillion codes") and offer to derive it. Don't do long division on the board unless asked.
- **Generic load balancer mechanics.** Everyone knows what a load balancer does.
- **Every Kafka knob.** Mention the partitioning key and the delivery semantics only. The full config lives in Appendix A.7 if they want it.
- **Multi-region details,** unless the interviewer asks or the requirements say the service is global.

### Decisions to defend before you're asked

A senior candidate doesn't wait to be challenged on the big choices. Raise these yourself, each with the alternative you rejected:

- The code generation scheme, and the alternative you rejected (Chapter 6).
- 302 versus 301, and the cache TTL that bounds revocation (Chapter 8).
- Why reads can be eventually consistent: links are immutable and codes are never reused (Chapter 10).
- Hot-key handling for viral links (Chapter 9).
- Abuse. Phishing laundering is the real-world failure mode of URL shorteners, so bring it up even if the interviewer doesn't (Chapter 13).

### When to ask questions

Questions are part of the signal, but they need to be well-timed. At the start, ask about scale, read ratio, mutability, aliases, analytics and whether the service is global. Before the deep dives, steer politely: "I'd like to go deep on code generation and caching. Is there an area you'd prefer?" And whenever a choice depends on the product rather than on engineering, ask instead of guessing. The three that come up most in this problem are deduplication, whether 301 should be an opt-in, and editable links.

### When you don't know something

You will hit a number you don't remember. Say what you do know, reason from first principles, and flag the gap out loud. For example: "I don't remember the exact purge latency of that CDN. I'd design for minutes and verify, and here's how I'd measure it." Never invent a number with false confidence. Give an order of magnitude and label it as an estimate. Interviewers trust a candidate who marks their uncertainty far more than one who is confidently wrong.

### When the requirements change mid-interview

Staff-level interviewers like to change a constraint halfway through to see whether you can adapt. Handle it in three steps. First, restate the change. Second, name which earlier assumption it breaks. Third, update only the components that depended on that assumption, and leave the rest alone. Chapter 20 has several of these drills: editable links (Q14), a 5-second takedown SLA (Q12), 6-character codes at 1 B links a day (Q10) and exact click counts for billing (Q11).

### The 30-second close

End with a summary the interviewer can write down. Practice saying it in one breath:

> "Stateless redirect and link services. Codes come from leased counters through a permutation, as 7-character Base62. A KV store partitioned by code. CDN, in-process and Redis caching, with 302s and a 60-second revocation bound. Analytics and abuse scanning run asynchronously through CDC and a log. The biggest risks are hot keys, cache loss and abuse, and I've covered each. At 10× the next steps would be 8-character codes and more serving at the edge."

### Where we are now

- You have a minute-by-minute plan for 45 and 60 minutes, with deep dives getting the largest share.
- You know to draw the read path first and the async side last, as dashed lines.
- You have an opening walkthrough and a closing summary to rehearse out loud.
- The interviewer's next move is to start pushing on your choices, so Chapter 19 collects the follow-up questions you should expect, topic by topic.

---

## Chapter 19: Follow-up questions

Once your diagram is on the board, the interviewer starts probing. These follow-ups are not traps. Each one checks whether you understand why a piece of your design is there and what would make you change it. This chapter groups the questions by topic and keeps the IDs (REQ-1, CAP-1, ID-2 and so on) so you can track which ones you've practiced.

Each question is written as a short exchange. First the interviewer's question, then one line on what they are really testing, then the answer as you would say it out loud. After that comes the pushback you should expect, your defense, and the deeper follow-up a strong interviewer asks next. Practice by covering the answer and speaking yours first.

### Requirements

Requirement questions test whether you know which assumptions your design rests on. In this design the load-bearing one is immutability: links never change destination once created. Change that, or make links private, and large parts of the caching story change with it.

#### REQ-1. Editable destinations

> **Interviewer:** "Why did you assume links are immutable? Product now wants editable destinations."

*What they're testing:* do you know which requirement your caching depends on?

**Your answer.** "Immutability is what makes our 24-hour Redis TTLs, 60-second edge TTLs and replica lag harmless. If a cache is stale today, the worst case is a miss, never a wrong answer. With edits, a stale cache serves the *old* destination, and that is a correctness bug. So I'd add a `version` to each link, purge Redis and the CDN on every edit, cut the edge TTL for editable links to about 5 to 10 seconds, and use versioned cache writes so a late refill can't bring back the old value (the refill race from Chapter 12). I'd offer editing only on paid tiers, with a documented propagation delay."

**Pushback:** "Just purge. Why cut the TTLs too?"
**Your defense:** "Purge is best-effort. Purge API calls fail, they get rate-limited, and browser caches never hear about them. The TTL is the upper bound on staleness when the purge fails."

**Going deeper:** "How do you prevent a phisher from creating a clean link, passing the scan, then editing it to point at malware?" → Every edit goes back through the scan pipeline, and an edit to a new domain shows an interstitial warning page until the scan finishes.

#### REQ-2. Private links

> **Interviewer:** "What happens to your design if links must be private, so only the creator's org can follow them?"

*What they're testing:* can you separate obscurity from authorization?

**Your answer.** "The redirect becomes an authenticated request. That means no shared CDN caching, since responses must be `private`. We need a cookie or SSO on the short domain, and an authorization check on every click against org membership. In practice it's a different product mode, and I'd give it its own domain."

**Pushback:** "Can't we just use long random codes?"
**Your defense:** "That gives you 'unlisted', not private. Links leak through logs, referrer headers and screenshots, and anyone holding the code can follow it."

**Going deeper:** "How do you keep the public path fast if both modes share the service?" → Separate domain, separate cache rules and separate rate limits, so the private mode's per-click auth never touches the public path.

### Capacity estimation

Estimation follow-ups check that your numbers lead to decisions. Interviewers don't care that you can multiply. They care that you can go from "100 M a day" to "this many Redis nodes" or "7 characters", and say when the answer would change (the math is in Chapter 3).

#### CAP-1. From creates to Redis nodes

> **Interviewer:** "Walk me from 100 M creates a day to the number of Redis nodes."

*What they're testing:* estimation that ends in a decision.

**Your answer.** "The cache needs to hold the hot set, which is roughly the links clicked on a given day. I'll assume 200 M of those. At about 300 bytes each, that's 60 GB. With 2× headroom it's 120 GB. A node gives about 25 GB usable, so that's 5 to 6 primaries, plus replicas. Throughput isn't the constraint: 140k requests a second at origin is well within what that many nodes can serve. So memory drives the node count."

**Pushback:** "Why not cache everything?"
**Your defense:** "Everything is 110 TB. The long tail has close to zero chance of being clicked again, so we'd pay for memory that never serves a hit."

**Going deeper:** "What hit ratio do you need for the DB to survive?" → Divide DB capacity by origin QPS. With 7k/s provisioned and 140k/s at origin, the cache needs at least a 95 % hit ratio.

#### CAP-2. Why 7 characters

> **Interviewer:** "Why 7 characters? Prove it."

*What they're testing:* keyspace math and growth.

**Your answer.** "62 to the 7th is about 3.52 trillion. At 100 M a day for 3,650 days we use 365 billion, which is 10.4 % of the space. Six characters would give 56.8 billion, which lasts only about 1.6 years. I'd revisit the length at 50 % fill or if traffic grows 10×."

**Pushback:** "What about random codes at 10 % fill?"
**Your defense:** "With random codes, a 10 % fill means about a 10 % retry rate on creates. With counter plus permutation, the retry rate is zero."

**Going deeper:** "What's the guess probability for a scanner?" → At year 10, each random guess hits a real link 10 % of the time. Enumeration-resistant is not the same as guess-resistant.

### APIs

API follow-ups test HTTP semantics and what happens when clients misbehave. The two favorites are retries on create (idempotency, Chapter 4) and the choice of status code for a dead link (Chapter 12).

#### API-1. Retried creates

> **Interviewer:** "A client times out on create and retries. How many links exist?"

*What they're testing:* idempotency semantics.

**Your answer.** "With an `Idempotency-Key` header, exactly one. The server stores `(owner, key)` moving from `IN_PROGRESS` to `DONE(response)`, written with a conditional put, and a retry replays the stored response. If the same key comes with a different body, we return 409. The window is 24 hours. For true exactly-once, the link and the idempotency record have to be written in one transaction."

**Pushback:** "Just dedup by long URL."
**Your defense:** "That confuses intent. Two campaigns may legitimately want two different links to the same URL, for example to track them separately."

**Going deeper:** "Where do you store idempotency records at 3.5k/s?" → In the same KV store with a TTL, partitioned by owner plus key.

#### API-2. 410 versus 404

> **Interviewer:** "Why does your redirect return 410 for expired links instead of 404?"

*What they're testing:* HTTP semantics and operability.

**Your answer.** "410 tells crawlers and clients the resource is gone for good, so they stop retrying. It also separates 'expired' from 'never existed' in our metrics, which matters because a spike in 404s is our signal that someone is scanning."

**Pushback:** "It leaks that the code existed."
**Your defense:** "For public links that's acceptable. For the unlisted mode I'd return 404 for both."

**Going deeper:** "Should expired links redirect to a landing page?" → That's a product choice. Even then, return a non-3xx response so nothing caches it as a redirect.

### Data model and database selection

Database questions check that you chose your store from the access pattern, not from fashion. Every redirect is a point lookup by `code`, and the data grows to over 100 TB. Those two facts (Chapter 10) should drive your answer here.

#### DB-1. Postgres forever?

> **Interviewer:** "Why not Postgres with read replicas forever?"

*What they're testing:* do you know when a relational DB stops fitting?

**Your answer.** "Postgres works until storage and write availability bite. We're heading to tens of terabytes, replicated, and a single primary is a single point of failure for writes. Reads aren't the problem, because the cache handles them. Resharding Postgres by hand is a multi-quarter project, while a KV store partitions natively. That said, if the team already runs Vitess or Citus well, sharded SQL is fine."

**Pushback:** "Postgres is cheaper and you get SQL."
**Your defense:** "True at V1, and I'd start there. The question is what the system looks like in five years."

**Going deeper:** "How do you migrate 50 TB from Postgres to the KV store with no downtime?" → That's Grilling Q16 in Chapter 20.

#### DB-2. Partition key and hot partitions

> **Interviewer:** "What's your partition key, and what's the worst-case hot partition?"

*What they're testing:* awareness of skew.

**Your answer.** "The partition key is `code`. Writes are spread evenly because the codes are permuted. Reads are skewed: one viral code lives on one partition. The caches absorb that, so the DB sees at most one read per service instance per refill window."

**Pushback:** "DynamoDB has per-partition limits."
**Your defense:** "Yes, on the order of 3,000 RCU per second per partition (verify). After L1 and L2 caching, our DB traffic for one hot key is tens of reads per second."

**Going deeper:** "And the owner index?" → A mega-tenant with millions of links makes one huge partition there. The fix is bucketed owner keys.

### Caching

Caching carries 98 % of reads in this design (Chapter 9), so interviewers push on how it fails. The two classic questions are the stampede when a hot key expires and making sure a blocked link stops redirecting.

#### CACHE-1. Stampede on a viral key

> **Interviewer:** "You chose cache-aside. How do you stop a stampede when a viral key expires?"

*What they're testing:* cache failure modes.

**Your answer.** "Several layers. Per-process singleflight, so one instance sends only one DB read per key. Stale-while-revalidate, which is safe here because values are immutable. TTL jitter so keys don't expire together. Probabilistic early refresh for the top-K keys. And in practice, L1 and the CDN mean that the Redis key expiring rarely matters for a viral link."

**Pushback:** "Why not a distributed lock?"
**Your defense:** "It adds a round trip and a new failure mode. Per-process coalescing already caps DB reads at the number of instances, which is tiny."

**Going deeper:** "How do you find hot keys in real time?" → Each instance keeps a sampled count-min sketch or top-K structure, and we aggregate across instances.

#### CACHE-2. Blocked links in cache

> **Interviewer:** "How do you make sure a blocked link doesn't keep redirecting from cache?"

*What they're testing:* the invalidation path and its bounds.

**Your answer.** "The block is written to the DB. CDC picks it up and feeds the purge worker, which writes a versioned tombstone into Redis and calls the CDN purge. L1 has a 5-second TTL, and the 60-second edge TTL is the backstop. We track propagation time as an SLI."

**Pushback:** "What if the purge API fails?"
**Your defense:** "We retry with backoff, the TTL bounds how stale it can get, and we alarm if propagation takes over 60 seconds."

**Going deeper:** The refill race, where a late cache fill resurrects the old value after the purge. That's covered in Chapter 12.

### ID generation

ID questions go back to the heart of the problem (Chapter 6). The interviewer wants to see that your allocator can never hand out the same block twice, and that you can explain why you didn't pick the famous alternative.

#### ID-1. Duplicate blocks

> **Interviewer:** "Your ID allocator: what if two instances get the same block?"

*What they're testing:* atomicity and failover semantics.

**Your answer.** "Leasing is a single atomic `UPDATE … RETURNING`, or a compare-and-swap, so two leases can't overlap on a healthy primary. The allocator table uses synchronous replication so a failover can't reissue a block. As a second guard, the link write is a conditional put, and any conflict on a generated code raises an alarm."

**Pushback:** "Synchronous replication hurts latency."
**Your defense:** "This table sees about 0.04 writes a second. Latency is irrelevant here."

**Going deeper:** "An instance pauses for GC for 30 seconds with a block in memory. Any risk?" → No. The block belongs only to that instance, so the pause just delays when those IDs get used.

#### ID-2. Why not Snowflake?

> **Interviewer:** "Why not Snowflake?"

*What they're testing:* matching tools to requirements.

**Your answer.** "Snowflake IDs are 64 bits, which is 11 Base62 characters, and we want 7. They're time-ordered, so they're partly predictable. There's a clock-rollback risk, and we'd have to manage machine IDs. Its strengths, sortable and coordination-free, aren't requirements here."

**Pushback:** "Truncate the timestamp bits."
**Your defense:** "Shrinking it to 42 bits leaves you either millisecond resolution with a tiny sequence space, or a short epoch lifetime. You end up reinventing a counter."

**Going deeper:** "The clock moves back 2 seconds on a Snowflake node?" → Wait it out or refuse to issue IDs, with a logical-clock fallback. More in the [ID note](../02-system-design/case-studies/04-unique-id-generator.md).

### Consistency

"Is it AP or CP?" is a slogan question, and the senior answer refuses the slogan. Answer per operation, the way Chapter 10 does.

#### CONS-1. AP or CP?

> **Interviewer:** "Is your system AP or CP?"

*What they're testing:* nuance beyond slogans.

**Your answer.** "It depends on the operation. Code assignment is linearizable. Redirects are eventually consistent, but they can't return a wrong target, because values are immutable and codes are never reused. Alias claims are CP, decided in the alias's home region."

**Pushback:** "So it's AP."
**Your defense:** "Reads are. Uniqueness isn't negotiable, and I pay for it only on the write path."

**Going deeper:** "The creator clicks the link in another region 200 ms after creating it." → On a cross-region miss, fall back to reading from the origin region.

### Concurrency

Concurrency questions test whether you reach for an atomic conditional write or for the broken check-then-insert pattern (Chapter 7).

#### CONC-1. Same alias, same millisecond

> **Interviewer:** "Two users claim alias `sale` at the same millisecond in the same region."

*What they're testing:* atomic conditional writes.

**Your answer.** "Both send a conditional insert. Exactly one succeeds, and the other gets a condition failure, which we return as 409. There's no read before the write, so there's no window for a race."

**Pushback:** "What about Cassandra?"
**Your defense:** "Cassandra has lightweight transactions, `IF NOT EXISTS`, which run Paxos. They're slower but correct, and aliases are rare enough that the cost doesn't matter."

**Going deeper:** Across regions, this gets much harder. That's Grilling Q7 in Chapter 20.

### Partitioning and replication

These questions move from design to operations. Adding nodes and losing a region are routine events at this scale, and the interviewer wants to hear what users actually experience while they happen (Chapters 10 and 15).

#### PART-1. Adding Cassandra nodes

> **Interviewer:** "You add 10 Cassandra nodes to a 60-node cluster. What happens to redirects?"

*What they're testing:* operational awareness of rebalancing.

**Your answer.** "About 1/7 of the token ranges stream to the new nodes. That streaming competes for disk and network with live traffic, so I'd throttle it, add nodes one at a time, and run cleanup afterwards. Reads keep going from the existing replicas, and the cache shields most of the traffic anyway."

**Pushback:** "Just use DynamoDB."
**Your defense:** "That's fine. Then the question becomes partition splits and throttling during traffic spikes, which DynamoDB handles automatically."

**Going deeper:** "Why vnodes?" → They give a smoother data distribution and faster rebuilds, because many nodes stream in parallel.

#### REPL-1. Losing a region right after an ack

> **Interviewer:** "Region A dies 300 ms after acknowledging a create. Is the link lost?"

*What they're testing:* honesty about RPO.

**Your answer.** "Possibly, if async replication hadn't shipped it yet. Our RPO is roughly the replication lag. Because the code is never reused, when region A recovers the row replicates and the link starts working. For stronger guarantees, we could offer a synchronous cross-region write for paid tiers, at the cost of more latency, or use multi-region strong consistency where the store supports it."

**Pushback:** "That's unacceptable for printed links."
**Your defense:** "The window is about one second and only affects links created in that second. Where it matters, offer the synchronous mode."

**Going deeper:** "How would the creator know?" → Let the create request ask for it, for example `durable=global`, and only return after the cross-region acknowledgment.

### Messaging

Messaging questions check that you picked the click pipeline's tool for its properties (Chapter 11), and that you know what "exactly-once" really covers.

#### MSG-1. Kafka versus SQS

> **Interviewer:** "Why Kafka instead of SQS for clicks?"

*What they're testing:* tool fit.

**Your answer.** "Clicks are a high-volume log we want to replay, with several consumers reading it: stats, fraud and billing. Kafka-style logs retain events and let consumers replay them, and partitions give per-link ordering and locality. SQS fits task queues better, like scan jobs and purges, where we want per-message acks and dead-letter queues. If we want AWS-native, Kinesis is the managed log alternative."

**Pushback:** "Kafka is heavy to operate."
**Your defense:** "Use a managed offering. At 23 MB/s, it's a modest cluster."

**Going deeper:** "Exactly-once counts?" → Kafka's idempotent producer plus transactional consume-produce gives exactly-once inside Kafka. Writes to an external sink still need idempotent upserts keyed by (code, minute).

### Failure handling

Failure questions want a timeline with numbers, not "we have replicas" (Chapter 14). Walk through the seconds after the failure and say what users see.

#### FAIL-1. Redis disappears at peak

> **Interviewer:** "The Redis cluster disappears at peak. Walk me through the next 60 seconds."

*What they're testing:* graceful degradation under real numbers.

**Your answer.** "The circuit breaker opens in about a second. L1 still serves hot keys, and the CDN still serves its 60 %. DB load jumps from 7k/s toward 140k/s. Adaptive concurrency limits cap the DB calls and shed the rest as retryable 503s. Autoscaled DB capacity, like an on-demand mode, or pre-provisioned headroom absorbs part of it. Then we restore Redis and warm it up gradually."

**Pushback:** "Why not provision the DB for 140k/s all the time?"
**Your defense:** "Cost. It's a deliberate trade-off, and on-demand capacity modes soften it."

**Going deeper:** The 10-minute version of this outage is Grilling Q5 in Chapter 20.

### Multi-region

The multi-region favorite is uniqueness without coordination (Chapter 15). The trick is to split the keyspace so regions never need to talk to each other to stay unique.

#### MR-1. Unique codes across regions

> **Interviewer:** "How do generated codes stay unique across regions without coordination?"

*What they're testing:* partitioning the keyspace.

**Your answer.** "Each region owns a disjoint counter pool, either with the region id in the high bits before the permutation or with disjoint ranges. The permutation is a bijection, so disjoint inputs always give disjoint codes."

**Pushback:** "What about regions added later?"
**Your defense:** "Reserve region bits up front. Four bits gives 16 regions."

**Going deeper:** "Does that shrink the keyspace per region?" → Yes. Each region gets 1/16 of 3.52 T, which is 220 B. At 100 M a day per region that lasts about 6 years, so plan for 8 characters or rebalance the pools.

### Security

The scanner that checks submitted URLs for phishing is itself an attack surface (Chapter 13). This question checks that you know about SSRF.

#### SEC-1. Abusing the scanner

> **Interviewer:** "How would an attacker abuse your scanner?"

*What they're testing:* SSRF awareness.

**Your answer.** "They'd submit URLs that resolve to internal addresses or cloud metadata endpoints, or use DNS rebinding. So the scanner runs in an isolated network. It resolves the hostname and pins the IP, blocks private ranges at connect time, holds no credentials, and has strict timeouts and size caps."

**Pushback:** "Just validate the URL string."
**Your defense:** "Strings lie. DNS can return a different answer between the check and the connect."

**Going deeper:** "Redirect chains that end at internal IPs?" → Re-validate every hop.

### Cost

Cost questions test whether you know where the money goes and what each cut costs users (Chapter 16). These numbers are inferred, so say so.

#### COST-1. What dominates cost

> **Interviewer:** "What dominates cost at 100 M a day, and how do you cut it?"

*What they're testing:* cost awareness.

**Your answer.** [Inferred, verify prices] "First, CDN requests and origin compute for 10 B redirects a day. Then analytics storage, about 73 TB a year compressed. Then link storage, about 33 TB a year replicated. To cut it: raise the edge hit ratio, sample or pre-aggregate clicks, keep raw events for 90 days only, and tier dormant links to cheaper storage."

**Pushback:** "Drop the CDN to save money."
**Your defense:** "Then origin needs about 2.5× the capacity, and global latency suffers. The CDN is usually cheaper per request than origin compute, but I'd verify that with real pricing."

**Going deeper:** "What about free-tier abuse costs?" → Quotas, CAPTCHA and account reputation.

### Operations

The last group is the one candidates forget: a redirect can be up and still wrong (Chapter 16).

#### OPS-1. Correct, not just available

> **Interviewer:** "How do you know redirects are correct, not just available?"

*What they're testing:* correctness monitoring.

**Your answer.** "Synthetic canary links in every region, checked every minute for the exact `Location` header. A checksum of `long_url` stored with the row and verified on read. An alarm on any conditional-put failure for a generated code. And an audit trail of writes."

**Pushback:** "Isn't the 5xx rate enough?"
**Your defense:** "A wrong-destination bug returns a 302, which looks perfectly healthy."

**Going deeper:** "A bad deploy wrote wrong URLs for 10 minutes." → Identify the affected codes through CDC, restore from point-in-time recovery (PITR), and purge the caches for those codes. Grilling Q20 in Chapter 20 goes further.

### Where we are now

- You have an answer, a defense and a deeper follow-up for every common probe, from requirements to operations.
- The recurring pattern is: tie the answer to a requirement, give the number, name the alternative.
- Chapter 20 turns up the pressure: an interviewer who keeps changing the constraints until your design has to change.

---

## Chapter 20: The grilling round

Picture a Staff engineer across the table who is not satisfied with your design and keeps changing the constraints. The traffic ratio was wrong. The cache just died. Legal wants takedowns in five seconds. Several of these questions are built so that your current design cannot survive them, and the point is to watch you change it calmly.

Answer each question out loud before you read the answer. For every question you get: why the interviewer asks it, what a good answer must contain, what a weak answer sounds like, the strong answer, the follow-up they ask next, and what makes the strong answer senior (SDE-3) level.

### Pushing on your core assumptions

The first two questions attack the foundations: the read/write ratio you estimated and the code generation scheme you chose. The senior move is to re-derive from the new numbers, and to concede gracefully when the alternative is genuinely good.

#### Q1. The ratio was wrong

> "You assumed 100:1. Data says it's 10:1 for most tenants and 100,000:1 for a few. Redo your design."

**Why they ask.** Do you know which numbers your design rests on?

**What they expect.** An average ratio hides skew, so design for the distribution.

**Weak answer.** "Caching handles it."

**Strong answer.** A 10:1 ratio lowers read QPS to about 35k/s at peak and makes the CDN less valuable for most links. But storage and writes don't change, so the sharded store stays. The 100,000:1 tenants are the hot keys. Their links live in L1 and the CDN, perhaps with longer edge TTLs if they don't need analytics. Per-tenant metrics become essential: hit ratio and QPS per tenant, not only global numbers.

**Next-level follow-up.** "Those heavy tenants want exact per-click analytics, so no edge caching." → Then origin has to absorb their full rate. Isolate them in their own cell or capacity pool.

**What makes it SDE-3.** You re-derive the bottleneck from the new numbers instead of defending the old design.

#### Q2. Is the permutation worth it?

> "Random codes with a conditional put are simpler. Convince me your permutation is worth it."

**Why they ask.** They're pushing back on complexity.

**What they expect.** An honest comparison. Either choice can be right.

**Weak answer.** "Random codes collide."

**Strong answer.** Random codes with a conditional put need no coordinator and cost about 10 % retries at year 10. That's fine. The permutation wins on three points. Write cost is deterministic: exactly one write, no retries. It doesn't depend on conditional-write semantics in every store, and in Cassandra a lightweight transaction is Paxos, about 4 round trips. And it makes multi-region disjointness easy, by putting region bits in the counter. If the store is DynamoDB and we're in a single region, I'd happily take random codes. Either way I'd pick one and keep the conditional put as a guard.

**Next-level follow-up.** "At what fill does random become bad?" → The retry probability equals the fill. At 50 % fill the expected number of attempts is 2, so plan the code-length growth before then.

**What makes it SDE-3.** You concede when the alternative is good and name the condition that would flip the choice.

### When parts of the system fail

Questions Q3 to Q6 break things: the allocator database, the cache, and the deploy itself. Each one tests whether you see second-order effects, such as a cold cache after a "zero-downtime" deploy.

#### Q3. Allocator failover loses a lease

> "Your ID allocator's DB fails over and the new primary is missing the last committed block lease. What happens?"

**Why they ask.** Replication semantics under failover.

**What they expect.** Duplicate blocks lead to duplicate codes unless you prevent them.

**Weak answer.** "The DB is replicated, so it's fine."

**Strong answer.** With async replication, the promoted replica may return a `next_value` from before the last lease, so the next lessee gets a block that was already issued. Prevention: use synchronous replication or a consensus store (etcd/Raft, or a DynamoDB conditional item) for this one tiny table. Detection: a conditional put on a link fails for a generated code, and that fires an alarm, because the metric must always be 0. Recovery: on failover, bump `next_value` by a safety margin, for example +10 blocks, before resuming. That wastes a negligible slice of the keyspace.

**Next-level follow-up.** "Why not rely on the conditional put alone and skip all that?" → You could. Then every collision costs a retry, and you've built random-code semantics on top of a counter. Prevention is cheap here.

**What makes it SDE-3.** Defense in depth with a concrete detection metric, plus the "bump on failover" trick.

#### Q4. The Super Bowl QR code

> "A Super Bowl ad shows a QR code. 2 million requests a second for one code, for 3 minutes. Walk me through it."

**Why they ask.** An extreme hot key.

**What they expect.** Layered absorption, with numbers at each layer.

**Weak answer.** "Redis can handle it."

**Strong answer.** One key is one Redis slot, which is one shard, good for around 100k ops a second (verify). So Redis alone fails. At the CDN, with a 60-second TTL each PoP fetches the link once a minute, so 2 M rps becomes (number of PoPs) requests per minute at origin. If the CDN is bypassed because analytics are wanted, L1 with 40+ instances and a 1-second TTL turns it into about 40 Redis reads a second. But 2 M rps of compute at origin needs about 400 instances at 5k rps each, so we pre-scale for known events. For clicks, salt the stream partition key for this code. And tell the customer in advance: for this event, edge caching is on, and analytics come from CDN logs.

**Next-level follow-up.** "It's not announced. It goes viral organically in 30 seconds." → Autoscaling is too slow. The CDN is your only real defense, which is exactly why the default is an edge-cacheable 302.

**What makes it SDE-3.** You quantify each layer and propose an operational playbook, not only technology.

#### Q5. Redis gone for 10 minutes

> "Redis is gone for 10 minutes at peak. Does the DB survive?"

**Why they ask.** The cache is a load-bearing dependency.

**What they expect.** Losing the cache means about 20× the DB read load, and you need a plan for it.

**Weak answer.** "We have Redis replicas."

**Strong answer.** Origin peak is 140k/s, and normal DB reads are 7k/s. Without Redis, L1 with its 5-second TTL still catches hot keys, perhaps 30 to 50 % of origin traffic [Inferred], so the DB sees roughly 70 to 100k/s. The options: provision DB headroom (an on-demand capacity mode scales, but has its own ramp limits, verify); put adaptive concurrency limits on DB calls with fast 503s for the excess; and temporarily raise the L1 TTL to 60 seconds with a runtime flag, which is safe because values are immutable. Accept degraded availability for long-tail links rather than a total collapse.

**Next-level follow-up.** "Redis comes back empty. Now what?" → Warm it from a list of top keys, taken from the stream processor's top-K, and ramp traffic gradually. A cold cache is a second outage.

**What makes it SDE-3.** You treat the cache as a dependency with a capacity contract, and you mention warm-up.

#### Q6. Deploying the Redirect Service

> "What happens during a deployment of the Redirect Service?"

**Why they ask.** Operational maturity.

**What they expect.** Rolling, canaried and aware of the cache.

**Weak answer.** "Blue/green, zero downtime."

**Strong answer.** Roll out by AZ or cell, with a canary first. New instances start with an empty L1, so a full blue/green swap would shift all the hot-key load onto Redis at once. Use connection draining, slow start on the load balancer, and warm L1 from shadow traffic or a top-K list. Roll back automatically on p99 latency, 5xx rate, or canary-link correctness. Config changes, like CDN TTLs or WAF rules, go through the same canary process.

**Next-level follow-up.** "The new version has a bug that encodes Base62 differently." → Existing codes are stored, not decoded, so redirects keep working. New codes would still be valid but differ from what you expect. Property tests in CI catch this: an encode/decode round trip and a check that the permutation is a bijection.

**What makes it SDE-3.** You see the second-order effect (cold caches) of a routine operation.

### Conflicts and attackers

Q7 to Q9 bring in adversaries, both accidental and deliberate: two users racing across regions, a botnet guessing codes, and a leaked secret. Each asks you to say exactly which invariant is at risk.

#### Q7. One alias, two regions

> "Two users in two regions claim alias `blackfriday` within the same 100 ms. What happens?"

**Why they ask.** Multi-region conflict handling.

**What they expect.** Last-writer-wins (LWW) is wrong here, and you need a single decision point.

**Weak answer.** "The conditional put prevents it."

**Strong answer.** A conditional put is only atomic within one region's replica set. With async multi-region replication, both regions accept the claim. Later, LWW silently overwrites one user, whose link now points at someone else's page. The fix: each alias has a home region, chosen by `hash(alias) mod R` through a stable table, and claims are forwarded there, so exactly one conditional put decides. The cost is that alias creation needs the home region to be up and adds about 100 ms of cross-region latency. Generated codes don't need any of this.

**Next-level follow-up.** "The home region is down for an hour." → Alias creation fails for that hash range. That's acceptable because aliases are rare and can be retried. Or fail over alias ownership with a fenced handover, accepting the extra complexity.

**What makes it SDE-3.** You find the exact place where LWW breaks an invariant and scope the fix to just that.

#### Q8. A botnet guessing codes

> "A botnet sends 50k rps of random 7-character codes. What breaks?"

**Why they ask.** Negative traffic.

**What they expect.** Misses bypass the caches, so you must protect the DB and recognize that real links get discovered.

**Weak answer.** "Negative caching."

**Strong answer.** Random codes are mostly unique, so negative caching barely helps: each code is asked for once. At 10 % fill, 5k of those requests a second *hit* real links, so the scanner discovers about 5k links a second. Defenses: WAF rate limits on 404s per IP and per ASN, challenges after N 404s, and bot scoring at the edge. The DB reads for those misses are point reads, so the issue is capacity, 50k/s extra. For sensitive links, offer long unlisted codes. Monitor the 404 rate as a security signal.

**Next-level follow-up.** "It's distributed across 1 M residential IPs at 1 request a second each." → Per-IP limits fail. Use anomaly detection on the global 404 rate and edge bot management, and accept some discovery. True privacy needs authentication.

**What makes it SDE-3.** You realize negative caching doesn't help against random probes, and you quantify the discovery rate.

#### Q9. The permutation key leaked

> "Your permutation key leaked in a public repo. Impact and response?"

**Why they ask.** Secrets and blast radius.

**What they expect.** With the key, codes become invertible and so enumerable.

**Weak answer.** "Rotate the key."

**Strong answer.** With the key, an attacker inverts codes back to counters and walks the neighboring counters to enumerate every link in that pool. Existing links keep working, since codes are stored. The response: start a new pool with a new key and a disjoint code space for new links, because rotating the key within a pool risks collisions (Chapter 6). Tighten 404 and scan limits, notify customers who have unlisted links, and audit how the key leaked. Existing codes can't be "un-leaked" without reissuing the links.

**Next-level follow-up.** "Could you have designed it so a leak doesn't matter?" → Random codes, which have no key. Or per-pool keys held in a KMS that the service calls instead of holding the key itself.

**What makes it SDE-3.** You understand what the secret actually protects, and that old links stay exposed.

### The requirements change

Q10 to Q14 are the design-change questions. Each new requirement breaks one assumption from earlier chapters: 7 characters, best-effort analytics, a 60-second revocation window, clock-free correctness, or immutable links. Use the three-step method from Chapter 18: restate, name the broken assumption, change only what depends on it.

#### Q10. One billion links a day in 6 characters

> "New partner: 1 billion links a day, and codes must be 6 characters. Make it work."

**Why they ask.** A requirement change that breaks the math.

**What they expect.** Show that it's infeasible as stated, then negotiate.

**Weak answer.** "Use 6 characters."

**Strong answer.** 62^6 is 56.8 B codes. At 1 B a day, that's 57 days. The options are:

- **(a)** A partner-specific domain (`p.example/abc123`), so their 6 characters are a separate namespace, plus a short expiry (for example 30 days) and code reuse after a quarantine. Reuse is safe only with 302s, no long caching, and expiry strictly enforced.
- **(b)** 6 characters from a larger alphabet. The URL-safe 64-symbol alphabet gives 68.7 B, which barely helps.
- **(c)** Push back to 7 or 8 characters.

I'd recommend (a), with a reuse quarantine of at least the maximum cache TTL times a safety factor, plus clear product terms.

**Next-level follow-up.** "What breaks when you reuse codes?" → Old SMS messages now open a different user's link. That's acceptable only if the partner agrees the links are ephemeral.

**What makes it SDE-3.** You do the arithmetic first and turn an impossible requirement into negotiated options.

#### Q11. Billing per click

> "Customers will now be billed per click. Analytics must be exact."

**Why they ask.** Changing consistency and delivery requirements.

**What they expect.** At-least-once delivery plus dedup plus reconciliation, and an answer for clicks served at the edge.

**Weak answer.** "Kafka exactly-once."

**Strong answer.** First, "exact" has to be defined. Human clicks only? Bots excluded? Then: every click needs an event, so either billable links get no edge caching, or CDN logs become a billing source. Events carry a unique `event_id` (the request id). The producer uses `acks=all` with idempotence. The consumer dedups by `event_id` and writes idempotent upserts per (code, minute). For billable links the redirect must not drop events under pressure, so instead of dropping we use a bounded local spool on disk. A daily reconciliation compares edge logs, origin logs and the aggregates.

**Next-level follow-up.** "The spool disk fills during a stream outage." → Shed non-billable events first, alarm, and put a billing tolerance in the contract.

**What makes it SDE-3.** You ask what "exact" means, and you change the drop policy only where it matters.

#### Q12. Takedowns in 5 seconds

> "Legal requires takedowns visible globally within 5 seconds."

**Why they ask.** It forces a cache redesign.

**What they expect.** TTL-based bounds are no longer enough.

**Weak answer.** "We purge the CDN."

**Strong answer.** Purge propagation time depends on the provider, anywhere from seconds to minutes (verify), so a 5-second target can't rely on purge alone. The options are:

- **(a)** Don't edge-cache redirects at all (`no-store`), use a 1-second L1 TTL, and invalidate Redis through pub/sub or client tracking. That costs about 2.5× the origin capacity.
- **(b)** Edge compute that checks a replicated blocklist on every request, while still caching the mapping. The blocklist is small and replicates fast.
- **(c)** Apply the strict mode only to links flagged as risky.

I'd propose (b) plus (c): the mapping cache stays, and revocation becomes a fast-propagating denylist check. One more trap: browsers that cached a 302 with `max-age` still redirect. So set `max-age=0` for browsers and cache only at the edge, using `s-maxage`.

**Next-level follow-up.** "Prove the 5-second SLO." → A synthetic test: block a canary link, probe it from every region and PoP, and measure the p99 time until it returns 410.

**What makes it SDE-3.** You separate "cache the mapping" from "check revocation," and you distinguish `max-age` from `s-maxage`.

#### Q13. Clocks that disagree

> "Your Redirect Service checks `expire_at < now`. Servers' clocks differ by 2 seconds. Problem?"

**Why they ask.** Clock assumptions.

**What they expect.** Small skew is fine for expiry semantics, and you know where clocks do matter.

**Weak answer.** "We use NTP, so clocks are synced."

**Strong answer.** A link may keep working 2 seconds longer on one server than another. For expiry that's acceptable, as long as we document that expiry is precise to within seconds. Clocks would matter more if we used them for ordering, as in LWW conflict resolution or Snowflake IDs. We avoid that: uniqueness doesn't depend on time, and status precedence uses versions, not timestamps. We monitor clock offset and alert above 100 ms [Inferred threshold].

**Next-level follow-up.** "Where does LWW use clocks in your design?" → In cross-region replication of status changes. A block in region A and an owner's re-enable in region B could resolve the wrong way. Fix it by routing status changes for a code to its origin region, or by making BLOCKED always win by rule, a CRDT-like precedence.

**What makes it SDE-3.** You find the hidden clock dependency in LWW replication.

#### Q14. Editable destinations

> "Product now allows editing a link's destination. What in your design breaks?"

**Why they ask.** Immutability was a load-bearing assumption.

**What they expect.** Caches, replica reads, the consistency claim, and abuse.

**Weak answer.** "Update the DB and invalidate the cache."

**Strong answer.** Everything that relied on "stale means missing, never wrong" breaks: the 24-hour Redis TTL, the 60-second CDN TTL, the 5-second L1, replica reads, and browser `max-age`. The changes: add a `version` to each link, and have edits write `version+1`. Use versioned cache writes (Chapter 12) so a late refill can't resurrect the old destination. Purge the CDN on edit, use a shorter edge TTL for editable links, and give the editor read-your-writes. For abuse, every edit is re-scanned, and an edit to a new domain shows an interstitial until the scan completes. The consistency statement changes to "edits are visible within T seconds."

**Next-level follow-up.** "Two editors update concurrently." → Optimistic concurrency: `UPDATE … WHERE version = :v`. The loser gets a 409 with the current state.

**What makes it SDE-3.** You enumerate every cache layer and name the new consistency contract.

### Storage internals and long-term evolution

Q15 to Q17 test what happens years into the system's life: storage engines under mass expiry, moving 50 TB to a new store, and running out of keyspace. The common thread is that we store codes instead of deriving them, which makes most of these changes cheaper than they first look.

#### Q15. Mass expiry at midnight

> "A campaign's 50 M links all expire at midnight. Your Cassandra cluster's read latency spikes. Why?"

**Why they ask.** Storage engine internals.

**What they expect.** Tombstones.

**Weak answer.** "Too much traffic at midnight."

**Strong answer.** TTL expiry in Cassandra creates tombstones, and reads have to scan past them until compaction purges them after `gc_grace_seconds`. A mass expiry concentrates tombstones. For single-row partitions keyed by `code`, the effect on each read is small, but compaction load goes up, and the owner table suffers because its wide partitions hold many expired rows. Mitigations: don't use TTL on the main table (use logical expiry plus a sweeper that deletes slowly), jitter physical deletion, use time-bucketed owner partitions, and tune compaction. DynamoDB TTL deletes in the background with no read impact, which is a point in its favor.

**Next-level follow-up.** "Why not lower `gc_grace_seconds` to 0?" → Deleted data can come back to life if a replica missed the delete and repair hasn't run.

**What makes it SDE-3.** You know how tombstones interact with repair, not just "TTL deletes rows."

#### Q16. Migrating 50 TB live

> "Migrate 50 TB from Postgres to the KV store with no downtime and no lost links."

**Why they ask.** Live migrations.

**What they expect.** Dual write or CDC, backfill, verification, cut-over, and a rollback plan.

**Weak answer.** "Export and import over a weekend."

**Strong answer.** Six steps:

1. Run CDC from Postgres (logical replication) into the KV store, continuously.
2. Backfill historical rows in throttled batches with idempotent upserts. When a CDC event and a backfill row disagree, the CDC event wins by version.
3. Verify with row counts per code range plus sampled checksums, and with shadow reads: read both stores, compare, and log differences.
4. Switch redirect reads to the KV store, one percentage of traffic at a time.
5. Switch writes. The allocator stays the same, and creates become conditional puts on the KV store. Keep reverse CDC back into Postgres for a few weeks so you can roll back.
6. Decommission Postgres.

Codes are never reused during the migration, and the allocator stays the single source of new IDs throughout.

**Next-level follow-up.** "What about writes during the cut-over second?" → A brief write freeze of a few seconds for creates only, or route by code range. Redirects are unaffected.

**What makes it SDE-3.** Shadow reads, a reversible cut-over, and the allocator as the keeper of the invariant.

#### Q17. Moving to 8 characters

> "You're at 50 % keyspace fill. Move to 8 characters. What's the plan?"

**Why they ask.** Schema and format evolution.

**What they expect.** Old codes stay valid, and a new pool issues 8-character codes.

**Weak answer.** "Change the length constant."

**Strong answer.** Codes are stored, not decoded, so 7-character links keep working. Create a new allocator pool and a permutation over [0, 62^8): a Feistel network over 48 bits with cycle-walking, where 2^48 / 62^8 ≈ 1.29 expected iterations. The validation regex accepts both lengths. An 8-character code can't collide with a 7-character one, because they're strings of different lengths. Downstream: customers who validated the length need to be told, and aliases of length 8 must stay distinguishable through the syntax rules.

**Next-level follow-up.** "Why wait until 50 %?" → Random schemes degrade as the space fills. With counters, waiting only costs guess-resistance, since the fill is the hit rate for guessers. I'd move earlier if the links are sensitive.

**What makes it SDE-3.** You see that storing codes makes format changes cheap.

### Cost, privacy, corruption and hidden dependencies

The last five questions are about running the business: cutting cost, honoring deletion requests, repairing bad data, defending the service split, and finding what else quietly depends on the event stream. They reward candidates who think like owners.

#### Q18. Cut cost by half

> "Finance wants a 50 % cost cut next quarter. Where?"

**Why they ask.** Cost trade-offs with numbers.

**What they expect.** Go after the biggest line items, and note the user impact of each.

**Weak answer.** "Use spot instances."

**Strong answer.** [Inferred; verify against the actual bill] The order of attack:

1. Analytics, the biggest storage line: cut raw retention from 90 days to 30, sample clicks for the free tier, and pre-aggregate in the stream.
2. Raise the edge hit ratio with longer `s-maxage` for links without analytics, which means fewer origin instances.
3. Tier dormant links to cheap storage.
4. Right-size Redis by the measured hot set.
5. Buy reserved or committed capacity for the steady baseline.

Each comes with an impact to state: less precise free-tier stats, and a slower first click on dormant links.

**Next-level follow-up.** "What would you refuse to cut?" → The replication factor, PITR backups and abuse scanning. They protect durability, correctness and reputation.

**What makes it SDE-3.** You prioritize by share of cost and name what is non-negotiable.

#### Q19. GDPR deletion vs. printed flyers

> "A user requests deletion of all their data under GDPR. Their links are printed on 10,000 flyers."

**Why they ask.** Privacy versus other users' expectations.

**What they expect.** Delete the personal data, let the links stop working, and keep a tombstone without PII.

**Weak answer.** "Delete the rows."

**Strong answer.** Delete or anonymize the personal data: the owner association, the account, and IP-derived analytics. The link itself, a URL the user created, is their content, so the deletion request disables it and it returns 410. Keep a PII-free tombstone (code plus DELETED) so the code is never reused. Purge it from caches and analytics stores, including raw events still within retention. Backups expire on their own schedule, which we document. Legal decides the edge cases.

**Next-level follow-up.** "What about analytics events in Kafka with 7-day retention?" → They age out on their own. Or use crypto-shredding: encrypt per-user fields with a per-user key, and delete the key.

**What makes it SDE-3.** You separate PII from link content, keep the no-reuse invariant, and know crypto-shredding.

#### Q20. Bad writes replicated everywhere

> "A bug in region A wrote wrong `long_url` values for 10 minutes. It replicated globally. Fix it."

**Why they ask.** Data corruption that replication can't protect against.

**What they expect.** Replication spreads bugs, so you need history.

**Weak answer.** "Restore the backup."

**Strong answer.** First, stop the bad writer with a rollback or a feature flag. Identify the affected codes from the CDC stream or audit log for that window: the codes created by region A's pool in that interval. The correct values come from the original requests (idempotency records or request logs) or from a PITR snapshot taken before the window. Repair with versioned writes, then purge Redis and the CDN for those codes, and notify affected customers. To prevent it next time: canary-link correctness checks, and a checksum of `long_url` computed at the API edge and verified at write time.

**Next-level follow-up.** "Why not a full PITR restore instead?" → It would also roll back every *correct* write made after the window. A surgical repair is better.

**What makes it SDE-3.** You know replication is not backup, and you plan a surgical repair.

#### Q21. Is the service split overengineering?

> "Splitting the Redirect and Link services is overengineering. Defend it or drop it."

**Why they ask.** Pushback on complexity.

**What they expect.** It depends on context.

**Weak answer.** "Microservices are best practice."

**Strong answer.** At V1 I'd keep one service. At a 100× read/write ratio, the two paths differ in four ways. Scaling: 36+ instances versus about 12. Dependencies: redirect needs only the cache and DB, while create needs the allocator, the scanner and idempotency. Deploy risk: a bad change to the create path shouldn't break every link. Security surface: one is public and unauthenticated, the other authenticated. The cost is one extra deployable that shares a data-model library. It's worth it at V2.

**Next-level follow-up.** "They share the schema. How do you change it safely?" → Expand/contract migrations, with the redirect path tolerating unknown fields.

**What makes it SDE-3.** You agree it's premature at small scale and give concrete reasons it pays off later.

#### Q22. The event stream is down

> "The event stream is down for 2 hours. What's broken besides analytics?"

**Why they ask.** Hidden dependencies on async paths.

**What they expect.** Takedown purges and scans ride on the stream too.

**Weak answer.** "Only analytics. Redirects still work."

**Strong answer.** The CDC-driven purge and scan consumers stall. Blocked links stay cached until their TTLs expire, which is up to 24 hours in Redis, far too long. New links aren't deep-scanned. The fix: the takedown path must not depend only on the stream. Trust & Safety blocks call the purge worker synchronously (a direct Redis delete plus the CDN purge API), with the stream as the reliable backup. For scans, fail closed for anonymous creates during the outage, showing an interstitial until the link is scanned. CDC resumes from its checkpoint, so no events are lost within stream retention, only delayed.

**Next-level follow-up.** "Stream retention is 24 hours and the outage lasted 30." → The CDC source loses changes (DynamoDB Streams keeps 24 hours [Fact, verify]). Reconcile by scanning the table for status changes in that window, using an `updated_at` index.

**What makes it SDE-3.** You trace safety-critical work through async paths and add a synchronous fallback.

### Where we are now

- You've practiced 22 questions where the interviewer changes the constraints, and seen the strong answer for each.
- The pattern across all of them: re-derive from the new numbers, name the invariant at risk, change only what depends on it, and state what you'd measure.
- Chapter 21 turns all of this into a checklist, so you can see what you still need to study.

---

## Chapter 21: Self-check: what to study and what to be able to answer

You've followed the whole story, but following is not the same as reproducing it under pressure. This chapter is your honest test. First comes a table of the concepts underneath the design, ranked by how much they matter, so you know what to study next. Then comes a checklist you can tick off, and finally three short lists: the 10 questions you must be able to answer, the 5 hardest ones, and the 5 concepts you must be able to draw on a whiteboard.

### Must-study concepts

Each row says why the concept matters for this design, what to study, the questions you should be able to answer, and what you need to know first. Start with the rows marked **Critical**. They come up in almost every URL shortener interview.

| Concept | Why it matters here | What to study | Questions I should be able to answer | Prerequisites | Priority |
|---|---|---|---|---|---|
| Base62 and code length math | The core of the product | Positional encoding, 62^n, padding, alphabet choices (Base58/36/64url) | Why 7 chars? How many chars for a 64-bit ID? | Number bases, logarithms | **Critical** |
| Hash functions and collision probability | Rejecting/justifying hash-based codes | MD5/SHA properties, truncation, birthday bound `≈1.177√N` for 50 % | When does `md5[:7]` hit 50 % collision odds? Why is MD5 fine for this but not for security? | Probability basics | **Critical** |
| Distributed ID generation | Code allocation | Ticket servers, segment/range leasing, Snowflake, UUIDv4/v7, KGS | Trade-offs; clock rollback; node-id assignment; [ID note](../02-system-design/case-studies/04-unique-id-generator.md) | Replication basics | **Critical** |
| Format-preserving permutation (Feistel, FF1) | Non-enumerable codes from a counter | Feistel structure, Luby–Rackoff, cycle-walking, NIST SP 800-38G | Why is a Feistel network invertible for any round function? Expected cycle-walk iterations? | XOR, PRFs | High |
| Caching patterns and failure modes | 98 % of reads | Cache-aside vs read/write-through vs write-back; stampede fixes; negative caching; versioned invalidation | Stale refill race after purge? How does XFetch work? | Redis basics | **Critical** |
| Eviction algorithms | Hit ratio per GB | LRU, LFU, W-TinyLFU, Redis approximated LRU/LFU | Why does a scan pollute LRU? How does TinyLFU's admission filter work? | Hashing, sketches | High |
| Hot-key mitigation | Viral links | Edge caching, L1, key replication, request coalescing, top-K detection (count-min sketch) | 2M rps on one key: what happens at each layer? | Caching | **Critical** |
| HTTP redirect semantics and caching headers | 301/302, revocation | RFC 9110 section 15.4, RFC 9111 (`max-age`, `s-maxage`, `no-store`), CDN purge models | Difference between `max-age` and `s-maxage`? 307 vs 302? | HTTP basics | **Critical** |
| CDN internals | 60 % of traffic | PoPs, cache keys, tiered caching/origin shield, purge propagation, edge compute | How long does a purge take? What's in the cache key? | HTTP caching | High |
| Partitioning and consistent hashing | Store and cache scale | Hash vs range partitioning, ring + vnodes, rendezvous hashing, Redis hash slots | What moves when a node is added? [Consistent hashing note](../02-system-design/case-studies/02-consistent-hashing.md) | Hashing | High |
| Quorum replication (Dynamo/Cassandra) | Store consistency | R + W > N, sloppy quorums, hinted handoff, read repair, LWT/Paxos cost | Is `QUORUM` linearizable? Why are LWTs slow? | Replication | High |
| Consensus (Raft) and fencing | Allocator correctness | Leader election, log replication, commit rule, terms as fencing tokens | Why can't a minority partition issue blocks? | Replication | High |
| Multi-region replication and conflict resolution | V3 | Async replication, LWW, home-region ownership, CRDT-like precedence | Where does LWW break an invariant in this design? | Quorums, clocks | High |
| CDC and outbox | Purge/scan reliability | Debezium/logical decoding, DynamoDB Streams, outbox relay | Why not dual-write DB + Kafka? | Transactions | Medium |
| Log-based messaging (Kafka/Kinesis) | Click pipeline | Partitions, consumer groups, offsets, acks, idempotent producer, EOS scope | What does Kafka exactly-once actually cover? | Messaging basics | High |
| Probabilistic data structures | Analytics and filters | HyperLogLog, count-min sketch, Bloom filters (sizing formula `m = −n ln p / (ln 2)^2`) | Why no Bloom filter for 365 B codes? HLL error rate? | Hashing, probability | Medium |
| Rate limiting algorithms | Abuse and fairness | Token/leaky bucket, sliding window log vs counter, distributed limits | Which algorithm for 404 limits and why? [Rate limiter note](../02-system-design/case-studies/01-rate-limiter.md) | Redis | Medium |
| LSM trees, compaction, tombstones | Cassandra/Scylla behavior | Memtable/SSTable, size-tiered vs leveled, `gc_grace_seconds`, repair | Why do mass expiries hurt reads? | Storage engines | Medium |
| SSRF and URL parsing pitfalls | Scanner safety | Parser differentials, DNS rebinding, IP pinning, metadata endpoints | How does DNS rebinding bypass a URL check? | Networking | High |
| SLOs and burn-rate alerting | Operations | SLI selection, error budgets, multi-window burn rates | Why page on burn rate instead of raw error rate? | Monitoring | Medium |
| Live data migration | Grilling Q16 in Chapter 20 | CDC backfill, shadow reads, expand/contract, reversible cut-over | How do you prove no rows were lost? | CDC | Medium |
| Cell-based architecture | V3 blast radius | Cells, routing layer, shuffle sharding | How does shuffle sharding limit a noisy tenant? | Partitioning | Low |

### The checklist

Go through this list without the notes open. Tick a box only when you can do the thing out loud, at interview speed. Anything you can't tick points back to a chapter to reread.

#### Requirements
- [ ] I can list FRs, NFRs and out-of-scope in under 3 minutes.
- [ ] I can name the requirements that drive the architecture (read ratio, immutability, analytics, non-enumerability, revocation SLA).
- [ ] I can explain how editable links or private links change the design.

#### Capacity estimation
- [ ] I can derive write/read QPS, storage over 10 years, cache size and keyspace fill without notes.
- [ ] I can say which estimate forces sharding (storage) and which forces caching (reads).
- [ ] I can redo the math for 10× and 100×.

#### Architecture
- [ ] I can draw the V2 diagram and explain every box.
- [ ] I can walk the redirect, create and takedown flows step by step.
- [ ] I can present V1 → V2 → V3 and what triggers each step.

#### API design
- [ ] I can write the create request/response and error codes from memory.
- [ ] I can explain `Idempotency-Key` semantics including the in-progress state.
- [ ] I can justify 302 + `Cache-Control` and when to offer 301.

#### Data modeling
- [ ] I can write the `links` schema, partition key and owner index.
- [ ] I can explain the case-sensitivity collation trap.
- [ ] I can justify KV vs relational vs OLAP for each data set.

#### Distributed systems
- [ ] I can explain leased ranges, Feistel permutation and cycle-walking.
- [ ] I can explain R + W > N, LWT cost and why the allocator needs consensus-grade CAS.
- [ ] I can explain why LWW breaks alias uniqueness across regions and the home-region fix.

#### Scalability
- [ ] I can handle a 2M rps hot key layer by layer.
- [ ] I can list bottlenecks in order and what comes next after each.

#### Reliability
- [ ] I can walk through Redis loss, region loss, allocator loss and stream loss with user impact.
- [ ] I can state RPO/RTO for the active-active design.

#### Security
- [ ] I can list shortener-specific abuse (phishing, scanning, SSRF, loops, squatting) and mitigations.
- [ ] I can explain why obscurity is not authorization.

#### Trade-offs
- [ ] For every decision in Chapters 6 to 15 I can name one alternative and the condition that would make me switch.

#### Follow-up questions
- [ ] I've answered every Chapter 19 question out loud without reading.

#### Grilling questions
- [ ] I've answered every Chapter 20 question out loud, including the design-change ones (Q10, Q11, Q12, Q14).

### 10 must-answer questions

If you can answer only ten questions well, make it these. Each maps to a chapter you can reread.

1. Why 7 characters? Show the math. (Chapter 3, Chapter 6)
2. Hash-and-truncate vs counter + Base62 vs random: which and why? (Chapter 6)
3. How do you make codes non-enumerable? (Chapter 6)
4. 301 or 302, and what does `Cache-Control` change? (Chapter 8)
5. How do two users claiming the same alias get resolved? (Chapter 7)
6. How do you size the cache, and what hit ratio does the DB need? (Chapter 9, CAP-1 in Chapter 19)
7. What happens when a link goes viral? (Chapter 9)
8. How do you take down a phishing link, and how fast is it effective? (Chapter 12, Chapter 13)
9. How do you count clicks without slowing redirects? (Chapter 11)
10. Is the system AP or CP? Answer per operation. (Chapter 10)

### 5 hardest questions

These are the ones that separate a senior answer from a good one. Practice them last, once the basics are solid.

1. Allocator failover returns a stale `next_value` (Q3).
2. Aliases in active-active multi-region (Q7).
3. 5-second global takedown SLA (Q12).
4. Editable destinations: which caches break and how to fix the refill race (Q14, Chapter 12).
5. Zero-downtime migration from Postgres to a KV store (Q16).

### 5 concepts I must be able to explain on a whiteboard

You should be able to draw each of these from a blank board in a few minutes, with no notes.

1. Base62 encoding and the birthday bound for truncated hashes.
2. Leased ID blocks + Feistel permutation with cycle-walking.
3. Layered caching (CDN, L1, Redis) with stampede and stale-refill fixes.
4. Quorum replication (R + W > N) vs consensus for the allocator.
5. Multi-region topology: disjoint ID pools and alias home regions.

### Where we are now

- You have a ranked study list, a checklist to tick, and short lists of the questions that matter most.
- What remains is the code itself. Appendix A collects the small pieces of code you should be able to explain line by line.

---

## Appendix A: Code you should be able to explain

Interviewers sometimes ask you to write or read a small piece of the system: "Show me the encode function," or "What does your allocator do when the block runs out?" The snippets below are short and illustrative, in Python unless noted. For each one, the paragraph before it says which chapter it belongs to, what it does, and what to notice.

### A.1 Base62 encode/decode

This is the encoding from Chapter 6. `encode` repeatedly takes the remainder mod 62 to get the next symbol from the right, then reverses the result. `decode` runs the other way, multiplying by 62 and adding each symbol's index. Notice the `width` parameter: the output is always padded to 7 characters, so every code has the same length.

```python
ALPHABET = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
INDEX = {c: i for i, c in enumerate(ALPHABET)}

def encode(n: int, width: int = 7) -> str:
    if n < 0:
        raise ValueError("negative")
    out = []
    while n:
        n, r = divmod(n, 62)
        out.append(ALPHABET[r])
    s = "".join(reversed(out)) or "0"
    return s.rjust(width, "0")  # fixed width so every code is 7 chars

def decode(s: str) -> int:
    n = 0
    for c in s:
        n = n * 62 + INDEX[c]
    return n
```

Fixed width with left padding means small numbers still produce 7-character codes (`0000001`). With the permutation in A.3, values are spread across the whole range anyway, so padding rarely shows.

### A.2 Leased ID block with prefetch

This is the allocator from Chapter 6. Each service instance leases a block of 100,000 IDs from the database with one atomic `UPDATE … RETURNING` (the SQL is in the `_lease` comment and in A.8), then hands out IDs from memory. What to notice: when only 20 % of the block is left, a background task leases the next block ahead of time, so a request almost never waits on the database. If that prefetch failed or hasn't finished, `next_id` falls back to leasing inline. The lock makes `next_id` safe across threads.

```python
class IdBlockAllocator:
    BLOCK = 100_000
    PREFETCH_AT = 0.2

    def __init__(self, store, pool):
        self.store, self.pool = store, pool
        self.cur, self.end = self._lease()
        self.next_block = None                    # filled by a background prefetch
        self.lock = threading.Lock()

    def _lease(self):
        # SQL: UPDATE id_ranges SET next_value = next_value + :block
        #      WHERE range_name = :pool RETURNING next_value - :block, next_value
        return self.store.lease(self.pool, self.BLOCK)

    def next_id(self) -> int:
        with self.lock:
            if self.cur >= self.end:
                if self.next_block is None:      # prefetch failed or not done: lease inline
                    self.next_block = self._lease()
                self.cur, self.end = self.next_block
                self.next_block = None
            remaining = (self.end - self.cur) / self.BLOCK
            if remaining < self.PREFETCH_AT and self.next_block is None:
                schedule_background(self._prefetch)
            v = self.cur
            self.cur += 1
            return v

    def _prefetch(self):
        blk = self._lease()
        with self.lock:
            if self.next_block is None:
                self.next_block = blk
```

### A.3 Keyed Feistel permutation with cycle-walking

This is the permutation from Chapter 6 that makes counter-based codes non-enumerable. A 4-round Feistel network scrambles a 42-bit number using HMAC-SHA256 with a secret key as the round function. Because 2^42 is a little larger than 62^7, some outputs fall outside the code space, and the `while` loop "cycle-walks": it applies the permutation again until the result lands inside. What to notice: `new_code` at the bottom ties A.2, A.3 and A.1 together into one line.

```python
import hmac, hashlib

DOMAIN = 62 ** 7          # 3,521,614,606,208
HALF_BITS = 21            # 42-bit Feistel: 2^42 >= DOMAIN
MASK = (1 << HALF_BITS) - 1

def _round(r: int, key: bytes, i: int) -> int:
    d = hmac.new(key, f"{i}:{r}".encode(), hashlib.sha256).digest()
    return int.from_bytes(d[:4], "big") & MASK

def _feistel42(x: int, key: bytes, rounds: int = 4) -> int:
    left, right = x >> HALF_BITS, x & MASK
    for i in range(rounds):
        left, right = right, left ^ _round(right, key, i)
    return (left << HALF_BITS) | right

def permute(counter: int, key: bytes) -> int:
    assert 0 <= counter < DOMAIN
    y = _feistel42(counter, key)
    while y >= DOMAIN:      # cycle-walk: stays a bijection on [0, DOMAIN)
        y = _feistel42(y, key)
    return y

def new_code(alloc, key) -> str:
    return encode(permute(alloc.next_id(), key))
```

Three things to be able to say about it:

- **Why it's a bijection.** Each Feistel round is invertible: given the output `(L', R')`, recover `R = L'` and `L = R' XOR F(L')`. So the 42-bit function is a permutation, and cycle-walking a permutation restricted to a subset yields a permutation of that subset [Fact: standard FPE result].
- **How to test it.** A property test that `permute` is injective over a sample, and an inverse function that round-trips.
- **Its limit.** This is obfuscation-grade. For adversarial resistance, use a vetted FPE implementation such as FF1 [Inferred].

### A.4 Create with conditional put (DynamoDB-style)

This is the create path from Chapters 6 and 7. It validates the URL, then takes either the normalized custom alias or a newly generated code, and writes the item with `attribute_not_exists(code)` so the write fails if the code is already taken. What to notice is how the two failure cases differ. A taken alias is a normal user error and returns `ALIAS_TAKEN` (409). A conflict on a generated code should never happen, so it bumps a metric that pages someone, then retries once with the next counter. After a successful write, the item goes straight into the cache (write-through).

```python
def create_link(req, owner_id):
    validate_url(req.long_url)                    # scheme, length, IDNA, private IP, own domain
    if req.custom_alias:
        code = normalize_alias(req.custom_alias)  # lowercase, charset, reserved words
    else:
        code = new_code(allocator, perm_key)
    item = {"code": code, "long_url": req.long_url, "owner_id": owner_id,
            "created_at": now(), "status": "ACTIVE", "v": 1}
    try:
        table.put_item(Item=item, ConditionExpression="attribute_not_exists(code)")
    except ConditionalCheckFailed:
        if req.custom_alias:
            raise Conflict("ALIAS_TAKEN")
        metrics.incr("generated_code_conflict")   # should be 0: page someone
        return create_link(req, owner_id)          # one retry with the next counter
    cache.set(f"link:{code}", serialize(item), ttl=ttl_for(item))  # write-through
    return item
```

### A.5 Redirect handler

This is the hot path from Chapters 8 and 9, the code that runs for every click on Priya's link. It rejects malformed codes before touching any cache, looks in L1 and then Redis (with singleflight so a miss sends only one DB read), and returns 404 for unknown codes and 410 for blocked or expired ones. What to notice: the click event is offered to a buffer without blocking and is dropped if the buffer is full (Chapter 11), so analytics can never slow a redirect. The response is a 302 with a 60-second cache header (Chapter 8).

```python
def redirect(code):
    if not CODE_RE.fullmatch(code):
        return 404
    entry = l1.get(code) or l2_get_with_singleflight(code)   # fills from DB on miss
    if entry is NEGATIVE:
        return 404
    if entry.status != "ACTIVE" or (entry.expire_at and entry.expire_at <= now()):
        return 410
    click_buffer.offer(ClickEvent(code, now(), request))     # non-blocking; drop if full
    return Response(302, headers={"Location": entry.long_url,
                                  "Cache-Control": "public, max-age=60"})
```

### A.6 Redis commands

These are the Redis operations behind Chapters 9, 11, 12 and 13. A link is cached as a hash holding a version `v` and a payload `p`, with a 24-hour TTL plus jitter (84,211 seconds here rather than exactly 86,400). A missing code gets a negative entry with version 0 and a short 60-second TTL. The rest are an optional stampede lock, a simple fixed-window rate limit counter, and a HyperLogLog for unique clickers per day.

```text
# Positive entry as a hash (v = row version, p = payload), 24 h with jitter
HSET link:aB3xK9q v 1 p '{"u":"https://www.example.com/products/shoes","s":"A","e":0}'
EXPIRE link:aB3xK9q 84211

# Negative entry (version 0 so any real row's refill wins)
HSET link:zzzzzz9 v 0 p NONE
EXPIRE link:zzzzzz9 60

# Stampede lock (optional)
SET lock:link:aB3xK9q <owner-token> NX PX 2000

# Token bucket / fixed-window rate limit (simplified)
INCR rl:create:key_123:202703011015
EXPIRE rl:create:key_123:202703011015 60

# Unique clickers per link per day
PFADD uv:aB3xK9q:20270301 <hashed-ip-ua>
PFCOUNT uv:aB3xK9q:20270301
```

The script below is the fix for the refill race in Chapter 12. A cache fill writes only if the cached version is older than the one it carries, so a slow refill holding the old row can never overwrite a newer tombstone. It runs as a Lua script so the read and the write happen atomically on the shard.

```lua
-- KEYS[1] = link:{code}; ARGV[1] = new version; ARGV[2] = payload; ARGV[3] = ttl seconds
local cur = redis.call('HGET', KEYS[1], 'v')
if (not cur) or tonumber(cur) < tonumber(ARGV[1]) then
  redis.call('HSET', KEYS[1], 'v', ARGV[1], 'p', ARGV[2])
  redis.call('EXPIRE', KEYS[1], ARGV[3])
  return 1
end
return 0
```

### A.7 Kafka-style configuration (illustrative; verify names for your client)

This is the click pipeline from Chapter 11. The producer settings favor durability (`acks=all`, idempotence) and batching (`linger.ms`, `batch.size`, compression). What to notice: `buffer.memory` is bounded and `max.block.ms=0`, so when the buffer is full the Redirect Service drops events instead of blocking a redirect. The topic has 256 partitions, 3 replicas and 7-day retention. The consumer commits offsets only after it has written the aggregate, so a crash replays events rather than losing them.

```properties
# Producer in the Redirect Service
acks=all
enable.idempotence=true
linger.ms=20
batch.size=65536
compression.type=lz4
buffer.memory=33554432        # bounded: when full, drop events instead of blocking
max.block.ms=0

# Topic
clicks.partitions=256
replication.factor=3
min.insync.replicas=2
retention.ms=604800000         # 7 days

# Consumer (stream processor)
enable.auto.commit=false       # commit offsets after the aggregate write
isolation.level=read_committed
```

### A.8 Useful queries

These four queries come from Chapters 6, 7, 10 and 11. The first leases an ID block in one atomic statement, the SQL behind A.2. The second claims an alias with `ON CONFLICT DO NOTHING`, so a taken alias returns no row and the API answers 409 (Chapter 7). The third lists a user's links with keyset pagination, which stays fast on deep pages because it seeks from the last `(created_at, code)` instead of using `OFFSET` [Inferred]. The last is a daily clicks report in ClickHouse-style SQL that excludes bots and counts unique visitors (Chapter 11).

```sql
-- Lease a block (Postgres)
UPDATE id_ranges SET next_value = next_value + 100000
WHERE range_name = 'us-east/generated'
RETURNING next_value - 100000 AS block_start, next_value AS block_end;

-- Alias claim (Postgres)
INSERT INTO links (code, long_url, url_hash, owner_id, is_custom)
VALUES ($1, $2, $3, $4, TRUE)
ON CONFLICT (code) DO NOTHING
RETURNING code;               -- no row returned => 409

-- List my links (keyset pagination)
SELECT code, long_url, created_at, status FROM links
WHERE owner_id = $1 AND (created_at, code) < ($2, $3)
ORDER BY created_at DESC, code DESC
LIMIT 50;

-- Daily clicks (ClickHouse-style)
SELECT toDate(ts) AS day, count() AS clicks, uniqExact(visitor_hash) AS uniques
FROM clicks WHERE code = 'aB3xK9q' AND ts >= now() - INTERVAL 7 DAY AND NOT is_bot
GROUP BY day ORDER BY day;
```

---

## References

Verify current versions and wording; vendor documentation changes.

**HTTP and standards**
- RFC 9110, HTTP Semantics (redirect status codes 301/302/307/308): https://www.rfc-editor.org/rfc/rfc9110#section-15.4
- RFC 9111, HTTP Caching (`max-age`, `s-maxage`, `no-store`): https://www.rfc-editor.org/rfc/rfc9111
- RFC 9562, UUIDs including v7: https://www.rfc-editor.org/rfc/rfc9562
- NIST SP 800-38G, format-preserving encryption (FF1, FF3-1): https://csrc.nist.gov/pubs/sp/800/38/g/r1/final

**ID generation**
- Twitter, "Announcing Snowflake" (2010): https://blog.x.com/engineering/en_us/a/2010/announcing-snowflake
- Flickr, "Ticket Servers: Distributed Unique Primary Keys on the Cheap" (2010): https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/
- Instagram, "Sharding & IDs at Instagram": https://instagram-engineering.com/sharding-ids-at-instagram-1cf5a71e5a5c
- Luby and Rackoff, "How to Construct Pseudorandom Permutations from Pseudorandom Functions" (SIAM J. Computing, 1988).

**Storage and replication**
- DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007): https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf
- Lakshman and Malik, "Cassandra: A Decentralized Structured Storage System" (2010).
- Apache Cassandra docs (compaction, tombstones, lightweight transactions): https://cassandra.apache.org/doc/latest/
- Amazon DynamoDB developer guide (conditional writes, TTL, global tables, partitions): https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/
- Ongaro and Ousterhout, "In Search of an Understandable Consensus Algorithm" (Raft, USENIX ATC 2014): https://raft.github.io/raft.pdf
- Martin Kleppmann, *Designing Data-Intensive Applications* (O'Reilly, 2017), chapters 5–9.

**Caching**
- Redis docs: eviction policies, Cluster hash slots, client-side caching, HyperLogLog: https://redis.io/docs/latest/
- Einziger, Friedman and Manes, "TinyLFU: A Highly Efficient Cache Admission Policy" (ACM ToS 2017); Caffeine wiki: https://github.com/ben-manes/caffeine/wiki
- Vattani, Chierichetti and Lowenstein, "Optimal Probabilistic Cache Stampede Prevention" (VLDB 2015).
- Nishtala et al., "Scaling Memcache at Facebook" (NSDI 2013): https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala

**Messaging and CDC**
- Apache Kafka documentation (producer configs, idempotence, transactions): https://kafka.apache.org/documentation/
- Debezium documentation (CDC): https://debezium.io/documentation/

**Operations and security**
- Google SRE Workbook, "Alerting on SLOs" (multi-window burn rates): https://sre.google/workbook/alerting-on-slos/
- OWASP SSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP Unvalidated Redirects and Forwards Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html
- Google Safe Browsing API: https://developers.google.com/safe-browsing

**Books/courses (my notes, not copied)**
- Alex Xu, *System Design Interview* Vol. 1, chapter "Design a URL Shortener" → [05-url-shortener.md](../02-system-design/case-studies/05-url-shortener.md).
- Grokking the System Design Interview, TinyURL → [09-tinyurl.md](../02-system-design/grokking/case-studies/09-tinyurl.md).

---

## Q&A log

<!-- Append new questions here, newest at the bottom, with a date. -->

**2026-12-27: Chapter 2 says "Redirect availability: 99.99 % monthly". What does that mean for consistency, given CAP?**

- 99.99 % monthly is about 4.3 minutes of failed redirects in 30 days, counted on requests (Chapter 16 SLI), not host uptime.
- CAP forces a choice only during a partition, when a node can't reach the leader or the other replicas:

| Choice | During a partition | Effect on the 4.3 min budget |
|---|---|---|
| CP | Refuse the redirect until the latest value is confirmed | Every partition spends budget |
| AP | Answer from the local replica or cache, possibly stale | Redirects keep working |

- AP is safe here because mappings are write-once and codes are never reused. A stale read can only be "not found yet" (brief 404), never a different target (Chapter 10, consistency model).
- Remaining staleness cases: a just-created code (fixed by write-through plus a strong read on a miss for a code under 10 s old) and a blocked link (bounded at 60 s by purge plus TTLs, Chapter 12).
- The choice is per operation. Code assignment and alias claims stay CP (leased blocks, conditional put in the home region).
- PACELC: with no partition, redirects still choose latency over consistency. There are no quorum reads on the click path.
- Interview line: "Redirects are AP because the mapping is immutable, so stale means missing, never wrong. Code assignment is linearizable."

**2026-12-27: Chapter 2 asks "Same long URL → same short code?" and says dedup needs an index on `hash(longUrl)` while per-user analytics and expiry want distinct codes. What does that mean?**

Dedup means: on create, check whether this long URL already has a code and return it instead of making a new one. The full decision is in Chapter 7. The two halves of the table row:

- **Why an index on `hash(longUrl)`.** To find "does this URL already have a code?" you need a lookup by URL, but the table's key is `code`. URLs run to 2 KB, so you index a fixed 32 B SHA-256 instead. On a hit, compare the stored URL, because two URLs can share a hash. That index is ~15 TB at 365 B rows, and every create pays an extra conditional write (Chapter 7 math).
- **Why per-user features want distinct codes.** A code carries its own owner, expiry, stats and disable switch. Shared codes couple users:

| Per-code attribute | If two users share one code |
|---|---|
| Disable or delete | A disables it and B's link dies |
| Expiry | A's 7-day expiry kills B's permanent link |
| Click stats | A and B see each other's clicks |
| Campaigns | One code per channel (email, SMS, ads) for the same URL becomes impossible |
| Privacy | Getting back an old code reveals someone else shortened this URL |

- Race to handle if you do dedup: two concurrent creates both miss the index. Make the hash key unique (conditional put); the loser reads the winner's code.
- "Same URL" is fuzzy (case, trailing slash, `utm_*`). Normalize conservatively; don't reorder query params (Chapter 7).
- Middle ground used here: no global dedup, optional per-owner dedup on `(owner_id, url_hash)`. Retries are a different problem, solved by `Idempotency-Key`.
- Interview line: "Dedup answers 'same content twice', idempotency answers 'same request twice'. I skip global dedup because it couples users and leaks information, and the index costs about half the storage it saves."

**2026-12-27: Chapter 3 says "L1 in-process cache plus L2 Redis: 95 % hit ratio on what reaches the origin." What does that mean?**

Of the redirects that get past the CDN to the Redirect Service, at least 95 % are answered by L1 or L2. Only 5 % reach the database.

- "What reaches the origin" = traffic left after the CDN. The CDN answers ~60 % of 350k peak, so 140k/s reach origin. The 95 % is measured on that 140k, not on all 350k, so the CDN's share doesn't inflate it.
- 5 % × 140k = 7k reads/s at the DB. That number sizes the database (Chapter 19, CAP-1: required hit ratio = 1 − DB capacity / origin QPS).
- Combined hit ratio = L1 + (1 − L1) × L2. Example split [Inferred]: L1 70 %, L2 83 % of the rest → 70 % + 25 % = 95 %.

| Layer (Chapter 9) | TTL | Size | Why it's there |
|---|---|---|---|
| L1 in-process, W-TinyLFU | 1–5 s | ~100k entries, ~30 MB per instance | No network hop; absorbs hot keys; survives Redis blips |
| L2 Redis, `allkeys-lfu` | 24 h ± 10 % | ~60 GB, shared | Long tail of the warm set |

- Why both: Redis alone puts a viral link on one shard (hash slot) and adds a hop to every click. L1 alone is small, cold on every new instance, and duplicated across 40 instances.
- If either misses its share, the DB sees more than 7k/s. Watch per-layer hit ratios as metrics (Chapter 16), and lean on singleflight, TTL jitter and negative caching to keep misses low (Chapter 9).
- Interview line: "The DB is sized for misses only. 60 % at the edge and 95 % in L1 plus Redis turn 350k peak redirects into about 7k DB reads a second."


**2026-12-27: What is a Base62 character?**

One of 62 symbols: digits `0-9` (10), uppercase `A-Z` (26), lowercase `a-z` (26). In this design's alphabet order (Appendix A.1), `0-9` = 0–9, `A-Z` = 10–35, `a-z` = 36–61.

- Why these 62: all are URL-safe in a path with no percent-encoding. Base64 adds `+`, `/` and `=`, which are not.
- Encoding works like decimal with 62 values per position: 125 = 2×62 + 1 → `"21"` (Chapter 6). 7 characters give 62^7 ≈ 3.52 T codes (Chapter 3).
- Base62 is only an encoding of an integer. Where the integer comes from (leased blocks plus permutation) is the real design choice (Chapter 6).
- Generated codes are exactly 7 Base62 characters. Aliases must contain a non-Base62 character such as `-`, or be 8+ characters, so the two never collide (Chapter 7).

**2026-12-27: Explain the network bandwidth part of Chapter 3.**

Bandwidth = requests/s × bytes per request. Multiply bytes by 8 for bits; network links are rated in Gbps. The point of the section is to prove it is *not* a constraint, then move on.

- **Why a redirect is tiny.** We send only a status line plus headers (`Location` ≈ 100–200 B URL, `Cache-Control`, date), with an empty body: about 0.5 KB. The browser downloads the actual page from `shop.example.com`, not from us.
- **Create ingress, 1,160/s × ~1 KB ≈ 1.2 MB/s.** JSON body with a URL of up to 2 KB, plus auth headers. Negligible.
- **Redirect egress, 116k/s × 0.5 KB ≈ 58 MB/s ≈ 0.46 Gbps; peak ×3 ≈ 1.4 Gbps.** That's the total across all layers, mostly served by the CDN.
- **At origin, 40 % (CDN misses) ≈ 0.56 Gbps peak.** Spread over 40 Redirect Service instances that is ~14 Mbps each [Inferred], against NICs of 10+ Gbps.
- **Click events, 116k/s × 200 B ≈ 23 MB/s, ×3 replication ≈ 70 MB/s.** The largest internal flow, because a log stream writes every message to 3 brokers. Size broker disks and NICs for the replicated number.

Internal flows the chapter skips, all small [Inferred]:

| Flow | Working (peak) | Result |
|---|---|---|
| L1 miss → Redis | ~30 % of 140k = 42k/s × ~300 B | ≈ 13 MB/s ≈ 0.1 Gbps |
| Redis miss → DB | 7k/s × ~300 B | ≈ 2 MB/s |
| Cross-region create replication | 3.5k/s × ~300 B | ≈ 1 MB/s per region pair |

- **What is a constraint instead:** request count (QPS sizes Redis, DB and instance counts) and tail latency. CDN cost here is driven by request count more than GB, since each response is tiny [Inferred, verify pricing].
- **When bandwidth would matter:** serving content instead of redirecting (QR images, link-preview pages, a pastebin-style body), or DDoS traffic. The CDN absorbs the last one.
- Interview line: "A redirect is about half a kilobyte, so even 350k/s is about 1.4 Gbps, mostly at the edge. Bandwidth isn't the bottleneck; QPS and p99 are."

**2026-12-27: Chapter 3 sizes Redis as "200 M × 300 B ≈ 60 GB, ×2 headroom ≈ 120 GB, ~25 GB usable per node → 5–6 primaries, each with 1 replica". Where do I read about Redis nodes, memory use and node sizes?**

What each number rests on:

| Number | Where it comes from | Read |
|---|---|---|
| ~300 B per entry | ~100–200 B URL + status/expiry + per-key overhead (key object, hash-table entry, allocator rounding) [Inferred] | Redis memory optimization doc; measure with `MEMORY USAGE link:{code}` and `INFO memory` |
| 2× headroom | Growth plus fragmentation (`mem_fragmentation_ratio` in `INFO memory`) | Redis memory optimization doc (memory allocation section) |
| ~25 GB per node | Matches a `cache.r6g.xlarge`/`r7g.xlarge` at 26.32 GiB advertised [Fact, ElastiCache node types] | ElastiCache supported node types |
| Usable is less than advertised | ElastiCache reserves 25 % by default for replica output buffers, fragmentation and fork copy-on-write during snapshots; `maxmemory` = advertised − reserve [Fact] | ElastiCache reserved memory doc |
| Primaries + 1 replica each | Redis Cluster: 16,384 hash slots split across primaries; each replica takes over on primary failure | Redis Cluster spec and scaling tutorial |

- **Correction to the chapter's math [Inferred]:** with the 25 % reserve, a 26.32 GiB node gives ~19.7 GiB `maxmemory`, so 120 GB needs ~6 primaries (12 nodes with replicas), not 5. Part of the 2× headroom already covers fragmentation, so 5–6 is a fair range; say "about 6" in the interview.
- Memory rarely decides node count here. Throughput and hot-key spread do (Chapter 3, Chapter 9).

Reading order for someone new to Redis:
1. Data types and commands: https://redis.io/docs/latest/develop/data-types/
2. Memory optimization: https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/
3. Eviction policies (`allkeys-lru`/`allkeys-lfu`): https://redis.io/docs/latest/develop/reference/eviction/
4. Scaling with Redis Cluster (hands-on): https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/
5. Cluster spec (hash slots, failover): https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
6. Persistence (RDB fork, AOF), why snapshots need spare memory: https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
7. ElastiCache node types (memory, bandwidth per node): https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/CacheNodes.SupportedTypes.html
8. ElastiCache reserved memory: https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/redis-memory-management.html
9. Free courses: Redis University, https://university.redis.io/ (start with the Redis fundamentals course).

- Hands-on in ~30 min [Inferred]: run Redis locally, load 1M `link:*` keys with a script, then compare `INFO memory` `used_memory` / 1M against the 300 B estimate.
- Interview line: "About 300 B per cached link, 200 M hot links is 60 GB. Double it for growth and fragmentation, and on 26 GB nodes with a 25 % reserve that's about 6 primaries with one replica each, 12 nodes total."

**2026-12-27: Chapter 4's API table says "Redirect: `GET /{code}` (also `HEAD`)". What is HEAD?**

`HEAD` is an HTTP method that asks for the same response as `GET`, but with headers only and no body [Fact, RFC 9110]. The client learns the status and headers without downloading content.

- For us: `HEAD /aB3xK9q` returns the same `302`, `Location` and `Cache-Control` as `GET`, with an empty body. Our `GET` body is already empty, so the two responses are almost identical.
- Who sends it: link-preview bots and unfurlers, link checkers, SEO crawlers and uptime monitors. They want "where does this go, and is it alive?" without following the link.
- "Also HEAD" means the redirect endpoint must support it. Many frameworks only route `GET` unless told otherwise. A `405 Method Not Allowed` on `HEAD` makes checkers report the link as broken.

| Rule | Why |
|---|---|
| Same status and headers as `GET` (Chapter 4) | RFC requires it; a checker that sees 405 or 404 flags a working link |
| Same status rules: 404 unknown, 410 blocked or expired | A blocked link must not look alive to a checker |
| Do not count as a click (Chapter 11 bot filter) | `HEAD` is a machine asking about the link, not a person following it |
| Same rate limits and cache path | Scanners can use `HEAD` to probe codes cheaply, so it gets the 404-burst limits too |

- `HEAD` is a safe, idempotent method, like `GET`: it must not change state. That is why it is also fine for CDNs to cache it.
- Interview line: "The redirect answers both GET and HEAD with the same status and headers. HEAD comes from bots and link checkers, so it's excluded from click counts but subject to the same scanner limits."

**2026-12-27: What does the response to `GET /{code}` look like? With a 302, do we get JSON, or does the browser redirect automatically?**

No JSON. The browser redirects automatically. The response is a status line plus headers, with an empty body (Chapter 4, "The redirect"):

```http
HTTP/1.1 302 Found
Location: https://www.example.com/products/shoes?color=red&utm_source=sms
Cache-Control: public, max-age=60
Content-Length: 0
```

- The instruction is the status code plus the `Location` header. A browser that sees a 3xx with `Location` immediately sends a new `GET` to that URL [Fact, RFC 9110]. The user only sees the final page, and the address bar shows the long URL.
- Who follows it automatically, and who doesn't:

| Client | Behavior on 302 |
|---|---|
| Browser (clicked link, typed URL, QR scan) | Follows automatically, no user action |
| `fetch()` / XHR in JavaScript | Follows by default (`redirect: "follow"`); the code gets the final page, not the 302 |
| `curl` | Does **not** follow; prints the 302 and headers. Use `curl -L` to follow, `curl -I` to see headers only |
| Server HTTP clients (Python `requests`, Java `HttpClient`) | Usually follow by default, configurable |
| Bots and link checkers | Often read `Location` without following (see the HEAD entry above) |

- Why no JSON: the client is a browser following a link, not an app calling an API. A JSON body `{ "longUrl": ... }` would just be shown as text; the browser would not navigate. It would also add bytes to a 350k/s path.
- Only the management API returns JSON: `POST /v1/links` → `201 {shortUrl, ...}`, stats, listing (Chapter 4). Those live on the API hostname, not the short domain.
- Exceptions on the short domain: 404/410 return a small HTML error page, and a flagged link returns a `200` HTML interstitial ("You are leaving short.example for …") that the user must click through. Neither is JSON.
- Some servers add a tiny HTML body with a link ("Redirecting to …") for ancient clients. Optional; browsers ignore it.
- Interview line: "The redirect is headers only: 302 with Location and Cache-Control. The browser follows it itself. JSON belongs to the management API, not the click path."


**2026-12-27: Postman shows google.com's HTML directly. How do I see the actual 302?**

Postman follows redirects by default, like a browser, so it shows the final page. Turn that off, or use a tool that doesn't follow.

| Tool | How to see the 302 |
|---|---|
| Postman, one request | Request's **Settings** tab → turn off **Automatically follow redirects** → Send. The response shows `302 Found`; open the **Headers** tab for `Location` |
| Postman, all requests | **Settings** (gear) → **General** → turn off **Automatically follow redirects** |
| Postman Console | View → Show Postman Console (bottom bar). Even with following on, it lists each hop, including the 302 |
| curl | `curl -i https://short.example/aB3xK9q` (status + headers + body, no follow); `curl -I` for headers only (sends HEAD); `curl -v` for the full exchange |
| Browser DevTools | Network tab → tick **Preserve log** → open the short link. The first row is the 302; click it to see `Location` |

- Try it on a real redirect, e.g. `curl -I http://google.com` (Google 301-redirects to `www.google.com`).
- What you should see: status `301`/`302`, a `Location` header and a tiny or empty body. That is the whole redirect response.


**2026-12-27: Chapter 5 says "Id 1 becomes `1`, id 62 becomes `10`, and so on". What does that mean?**

V1 takes the next number from a Postgres `SEQUENCE` (1, 2, 3, …) and writes it in Base62 to get the code. Base62 counts like decimal but has 62 digits per position (`0-9`, `A-Z`, `a-z`), so a position "rolls over" at 62 instead of 10.

| Id (decimal) | Working | Code |
|---|---|---|
| 1 | 1 | `1` |
| 9 | 9 | `9` |
| 10 | 10th symbol | `A` |
| 35 | | `Z` |
| 36 | | `a` |
| 61 | last single symbol | `z` |
| 62 | 1×62 + 0 | `10` |
| 63 | 1×62 + 1 | `11` |
| 125 | 2×62 + 1 | `21` |
| 3,844 | 1×62² + 0 + 0 | `100` |
| 3.52 T (62^7) | | 8 chars; 7 chars cover up to 62^7 − 1 |

- `10` in Base62 means "one 62 and zero ones", just as `10` in decimal means "one ten and zero ones".
- Why "never collide": the sequence never returns the same number twice, and each number has exactly one Base62 form. So no uniqueness check is needed on create.
- Codes stay short because they grow one character per ×62: 3 chars reach 238 k links, 7 chars reach 3.52 T.
- The catch, and why V1 doesn't last (Chapter 6, "anyone can count"): sequential codes are enumerable. Seeing `aB3xK9q` tells you `aB3xK9r` exists, and the code reveals how many links exist. Chapter 6 fixes this with a keyed permutation before encoding. Appendix A.1 pads codes to a fixed 7 characters (e.g. `0000010`).
