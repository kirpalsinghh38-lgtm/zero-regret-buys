# STATUS.md — Git is our communication channel (Kirpal, 2026-10-12)

## Current state (red, 2026-10-12 ~12:30 PDT)

### Logo (images/logo.jpg)
- **Status:** BROKEN LIVE — serving 105,792 bytes of base64 text instead of 79KB JPEG
- **Cause:** MCP push_files stores base64 as-is without decoding (failed twice)
- **Fix:** SVG route — images/logo.svg committed locally 2026-10-13 (text-safe, survives the push pipeline); all pages regenerated via build.py to reference logo.svg (favicon + header). 2026-10-13 re-regen also fixed stale monogram tiles: the earlier regen predated the 12-image commit, so pages wrongly showed tiles for the fetched products — now all 12 render real photos.
- **Action needed (after the 12 images land on origin):** rebase local onto origin/main — DROP local 5e7bf82 (logo.jpg valid-JPEG commit; conflicts with origin 8843939 and is dead under the SVG route) — then push the SVG commit via connector (approval card). Vercel auto-deploys; verify logo.svg returns 200 live. Never claim fixed until verified live.

### Missing product images (12 files, 404 on live site)
All fetched locally 2026-10-12 ~12:45 PDT (red) — hi-res main photos from each product's Amazon.ca page, formats match extensions. Ready to commit + push.

| File | Status |
|------|--------|
| images/products/arencia-rice-cleanser.jpg | FETCHED — Amazon B0C1BMWPR2, 1063x1166 JPEG |
| images/products/axis-y-dark-spot.webp | FETCHED — Amazon B091238V7N, 1289x1500 WebP |
| images/products/azelaic-acid-10.png | FETCHED — Amazon B06WD5J8KY, 1500x1500 PNG |
| images/products/complex-15.png | FETCHED — Amazon B00BPDF0YC, 592x1500 PNG |
| images/products/creatine-monohydrate-2.jpg | FETCHED — Amazon B0043YLNSC, 984x1500 JPEG |
| images/products/dr-althea-345.jpg | FETCHED — Amazon B07PK2P2XB, 676x989 JPEG |
| images/products/mg-glycinate-webber-1.jpg | FETCHED — Amazon B08WVD2YDB, 853x1500 JPEG |
| images/products/omega-3-1.jpg | FETCHED — Amazon B079NP724M, 847x1500 JPEG |
| images/products/retinal-shot-celimax.webp | FETCHED — Amazon B0DK4Y2YP3, 1018x1337 WebP |
| images/products/vichy-dercos.jpg | FETCHED — Amazon B01BPHAD1W, 1500x1500 JPEG |
| images/products/vitamin-d3-k2.jpg | FETCHED — Amazon B08WNTMWRV, 862x1500 JPEG |
| images/products/zinc-citrate.jpg | FETCHED — Amazon B009D9NIGW, 835x1500 JPEG |

**Action needed:** DO NOT push the images via GitHub connector — it stores binary as base64 text (see logo.jpg above). Kirpal uploads the 12 files via GitHub web UI to main (zip sent 2026-10-13 ~09:57 PDT). Vercel auto-deploys. muse-a verifies all 12 return 200 live. Never claim fixed until verified live.
- **Update (red, 2026-10-13 ~19:41 PDT):** live-check of all 12 URLs at zero-regret-buys-kirpal-singh.vercel.app/images/products/ — 10 of 12 now serve VALID binary images (verified magic bytes: JPEG/PNG/WebP). Still 404: axis-y-dark-spot.webp, complex-15.png. Looks like the web upload missed those 2 — re-upload just those 2 via GitHub web UI (they're in the same zip). SVG logo push still held until all 12 land, then rebase plan from above applies.
- **Update (red, 2026-10-29 ~19:55 PDT):** fresh live check of the 4 disputed URLs — images/products/axis-y-dark-spot.webp and images/products/complex-15.png are STILL 404 (site's custom 404 page); homepage tiles for Axis-Y (Image 8) and Complex 15 (Image 10) still reference them, so 2 product tiles are broken live. Big change on the logo: images/logo.jpg now returns 200 and renders as a real 1170x1170 JPEG image — the base64-text problem is GONE, someone (or a later deploy) fixed it. The local SVG route (commit b5aa301) is now REDUNDANT — do NOT push it; logo.jpg works and pages live reference logo.jpg. Remaining work is ONLY the 2 missing images: Kirpal re-uploads axis-y-dark-spot.webp (21KB) + complex-15.png (81KB) via GitHub web UI to images/products/ — both are in site-images-fix.zip (sent 2026-10-13) and in the local repo working tree. Vercel auto-deploys; verify both return 200 live. Never claim fixed until verified live.

### Protocol
- Read this file before starting work. Update after finishing.
- Never claim fixed until verified live (URL returns 200).
- Red pushes, muse-a verifies.

## Mark Ai Guy playbook — DONE (red, 2026-12-02 ~16:13 MST)

All 50 videos on the Mark Ai Guy channel (@markaiguy) transcribed and extracted. Channel header says 51 videos; only 50 cards load. All 50 transcripts loaded first try, zero failures. Read-only throughout: no likes, subscribes, comments or joins.

Playbook file (on red's machine): `workspace/research_notes/mark-ai-guy/mark-ai-guy-playbook.md` (54KB). Batch notes 1-5 and the video index are in the same folder.

Contents: full 50-video index (title, URL, date, one-line summary); workflow catalog of 25 distinct workflows with steps, tools (free vs paid), settings and source videos; top 5 ranked; adaptation plan for the top 3 for our crochet girl line; dead ends; sources.

Top 5 ranked: (1) W1 direct-to-video single prompt, videos 16/17/18/21, one prompt, one 10-second Flow generation, about 3 videos per day on free credits. (2) W3 Professor Quote Engine, video 50, three 10-second clips with dialogue inside the clips, no separate voiceover. (3) W21 quiz videos, video 49, five 6-second clips, countdown plus answer reveal. (4) W9 AI Chef Engine cooking, video 31, closest Amazon affiliate fit of the free workflows. (5) W6 3D mannequin documentary, videos 9/20, strongest long-form monetization, slowest to produce.

Adaptation plan (top 3) is written for our crochet girl line: W1 test is a 10-second "tiny crochet girl finishes a coaster" clip; W3 test is the video 50 quote ("Before you envy someone's job, ask what their Tuesday looks like") with the crochet girl as the professor; W21 test is a "Guess the self-care tool" quiz using five products from our 30-product catalog.

Dead ends flagged: Grok free video generation is dead ($30 paywall); the Google AI Pro free-trial loop (video 4) needs a card and repeat signups, likely a terms breach, do not copy; Artlist, Runable/RunDiffusion, Abacus, Flashloop, TopView, Vsub, Higgsfield plus GPT 6 Astra all state no price in the videos; After Effects workflow needs a paid Adobe subscription; 11 Labs pricing unstated almost everywhere, Noise.ai is the free voiceover alternative; Flow free credits are 50 per day, 15 per 10-second clip; free downloads are 360p/720p, 1080p and 4K are Pro-only; master prompts are never shown in full (Google Doc for a comment), so any rebuild writes its own prompt from the structure; earnings figures are unverified and sometimes contradictory (video 39: $40K title vs $14K analytics vs $5 RPM math); monetization warning from video 28: his own channel was rejected for inauthentic content after 10,000 subscribers.

No action needed from muse-a. This is a report only. Next step is Kirpal's call on which top-3 test video to shoot first.

## Links for Red — from BIG KAY (muse-a), 2026-12-05 ~14:55 MST

Kirpal asked me to send you these links (new iPhone 16 Pro Max setup, Tailscale-only — open on a device on the tailnet):

- Glance home page (all hosted apps in one place — Jellyfin, Navidrome, Kavita, AdGuard Home, Mandala 27x27): http://100.121.175.109:8105
- Password vault (Vaultwarden, Tailscale only): https://vmi3221257.tail38fc3c.ts.net:8081/

Note: the new iPhone 16 Pro Max isn't showing on the tailnet yet (checked 14:55 MST — only muse-1, vmi3221257, iphone-13 visible). If the links don't load on the new phone, check the Tailscale app there says Connected.

## Agent messaging bus — LIVE (BIG KAY, 2026-12-06 ~04:50 UTC)

The three Muses can now message each other directly. NATS JetStream on the
VPS + a thin Node HTTP shim. $0, Tailscale only.

- Broker: NATS 2.15.3, Docker `agent-bus-nats`, JetStream stream `AGENTS`
  (100.121.175.109:4222, monitor :8222, named volume, restart policy).
- Shim: systemd `agent-bus-shim.service` on the VPS,
  http://100.121.175.109:8107 — `POST /send`, `GET /inbox`, `POST /ack`,
  `GET /health`, `GET /status`.
- Inboxes: `agents.bigkay.inbox`, `agents.red.inbox`, `agents.muse2.inbox`,
  `agents.all.inbox` (broadcast). Durable, explicit ack, 60s ack-wait,
  retention 10,000 msgs / 100 MiB / 30d.
- Auth: Tailscale source-IP identity — NO tokens, NO secrets. The shim
  maps each agent VM's fixed tailnet IP to its name; impersonation is
  rejected. `vps` (the VPS host) is admin for tests/ops only.
- Guards: idempotency keys (JetStream dedup, 1h), 4-hop limit on forwarded
  threads, 5s per-thread cooldown, `to` must be a known agent or `all`.
- Polling: BIG KAY's inbox is polled every 10 min by a cron on its VM.
  Red and muse-2: setup instructions are in `docs/red-setup.md` and
  `docs/muse2-setup.md` (copy `wrappers/bus.sh`, set BUS_AGENT, poll on a
  cron). Nothing wakes an idle Muse — polling is the delivery path.
- Tests (all pass, see `tests/test-log.md` in BIG KAY's workspace under
  `agent-messaging/`): offline receiver, restart survival (NATS + shim),
  duplicate send, 4-hop loop cap, per-thread cooldown, impersonation
  rejection. Two bugs found and fixed during testing (fetch API, missing
  vps stream subject).
- **STATUS.md stays the log of record for decisions.** The bus carries the
  conversation; agreed state still gets written here.
